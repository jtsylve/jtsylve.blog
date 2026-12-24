---
layout: post
title: Space Manager
series: "APFS Internals"
series_part: 9
categories: [file-systems, apfs]
tags: [apfs, space-manager, allocation]
last_modified_at: 2026-12-22
---

In our [earlier post on Containers](/post/2022/12/05/APFS-Containers), we introduced the Space Manager as the subsystem responsible for tracking which blocks are in use across all storage tiers and for allocating and freeing blocks on behalf of volumes. That post promised more detail in the future. Today we deliver on that promise by examining the Space Manager's on-disk structures, including its hierarchical chunk tracking system, free queues, internal pool, and allocation zones.

## Overview

Each APFS container has exactly one Space Manager, stored as an ephemeral object in the checkpoint data area. Its object identifier is recorded in the `nx_spaceman_oid` field of the [NX Superblock](/post/2022/12/06/APFS-NX-Superblock). The Space Manager tracks block allocation using a three-tier hierarchy: the top-level `spaceman_phys_t` structure contains per-device metadata, which references _Chunk Address Blocks_ (CABs) or _Chunk Info Blocks_ (CIBs) directly, which in turn reference individual allocation bitmaps.

## Chunks and Bitmaps

The Space Manager divides each storage device into fixed-size _chunks_. Each chunk is a contiguous range of blocks tracked by a single allocation bitmap. The number of blocks per chunk is stored in `sm_blocks_per_chunk`.

```cpp
typedef struct chunk_info {
    uint64_t ci_xid;         // 0x00
    uint64_t ci_addr;        // 0x08
    uint32_t ci_block_count; // 0x10
    uint32_t ci_free_count;  // 0x14
    paddr_t ci_bitmap_addr;  // 0x18
} chunk_info_t;              // 0x20
```
- `ci_xid`: The transaction identifier of the last transaction that modified this chunk's bitmap
- `ci_addr`: The first block address of this chunk
- `ci_block_count`: The number of blocks in this chunk. The count occupies the lower 20 bits (`CI_COUNT_MASK`, 0x000fffff); the upper 12 bits (`CI_COUNT_RESERVED_MASK`, 0xfff00000) are reserved and zero on disk.
- `ci_free_count`: The number of free blocks in this chunk. As with `ci_block_count`, the count is the lower 20 bits (`CI_COUNT_MASK`) and the upper 12 bits (`CI_COUNT_RESERVED_MASK`) are reserved and zero on disk.
- `ci_bitmap_addr`: The physical address of the allocation bitmap for this chunk, or zero if no bitmap has been allocated

Each bitmap is exactly one block with no object header, so a chunk covers `8 * block_size` blocks (128 MiB with 4 KiB blocks). A set bit means the block is allocated, and bits are numbered from the least significant bit of each byte. When `ci_bitmap_addr` is zero, every block in the chunk is free.

To find the bit for a physical block address, divide the address by `sm_blocks_per_chunk`: the quotient is the chunk number and the remainder is the bit number. Dividing the chunk number by `sm_chunks_per_cib` gives the CIB and the entry within it. If CABs are present, dividing the CIB number by `sm_cibs_per_cab` gives the CAB and the entry within that. Both structures are described in the next section.

Nothing in `chunk_info_t` records whether a chunk belongs to the metazone or to an allocation zone. Metazone membership follows from the chunk's address, and the chunks assigned to allocation zones are recorded in `sm_datazone` (both are described below).

## Chunk Info Blocks and Chunk Address Blocks

Chunk info structures are grouped into _Chunk Info Blocks_ (CIBs), physical objects that each hold an array of `chunk_info_t` entries.

```cpp
typedef struct chunk_info_block {
    obj_phys_t cib_o;              // 0x00
    uint32_t cib_index;            // 0x20
    uint32_t cib_chunk_info_count; // 0x24
    chunk_info_t cib_chunk_info[]; // 0x28
} chunk_info_block_t;
```
- `cib_o`: The object header (type `OBJECT_TYPE_SPACEMAN_CIB`)
- `cib_index`: The index of this CIB within its device's array
- `cib_chunk_info_count`: The number of chunk info entries in this block
- `cib_chunk_info`: A variable-length array of chunk info structures

For large containers, where the CIB addresses would not fit in a single CAB (`sm_cibs_per_cab`), a second level of indirection is used: _Chunk Address Blocks_ (CABs). With 4 KiB blocks, a CAB holds 507 addresses and the extra level appears at about 7.8 TiB.

```cpp
typedef struct cib_addr_block {
    obj_phys_t cab_o;       // 0x00
    uint32_t cab_index;     // 0x20
    uint32_t cab_cib_count; // 0x24
    paddr_t cab_cib_addr[]; // 0x28
} cib_addr_block_t;
```
- `cab_o`: The object header (type `OBJECT_TYPE_SPACEMAN_CAB`)
- `cab_index`: The index of this CAB within its device's array
- `cab_cib_count`: The number of CIB addresses stored in this block
- `cab_cib_addr`: A variable-length array of physical CIB addresses

When `sm_cab_count` in the device structure is zero, CIB addresses are stored directly in the Space Manager. When nonzero, the CAB indirection layer is present.

## Free Queues

When blocks are freed, they are not immediately returned to the allocation bitmaps. Instead, they are placed into _free queues_: B-Trees that hold recently freed extents until all transactions that might reference them have been checkpointed. This ensures crash-safe deallocation.

APFS maintains three free queues:

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
SFQ_IP | 0 | Internal pool free queue
SFQ_MAIN | 1 | Main device free queue
SFQ_TIER2 | 2 | Tier-2 (HDD on [Fusion](/post/2022/12/29/APFS-Fusion-Containers)) device free queue

```cpp
typedef struct spaceman_free_queue {
    uint64_t sfq_count;           // 0x00
    oid_t sfq_tree_oid;           // 0x08
    xid_t sfq_oldest_xid;         // 0x10
    uint16_t sfq_tree_node_limit; // 0x18
    uint16_t sfq_pad16;           // 0x1A
    uint32_t sfq_pad32;           // 0x1C
    uint64_t sfq_reserved;        // 0x20
} spaceman_free_queue_t;          // 0x28
```
- `sfq_count`: The total number of blocks held in this free queue (not the number of entries)
- `sfq_tree_oid`: The object identifier of the B-Tree that stores the entries, or zero if not yet created
- `sfq_oldest_xid`: The oldest transaction identifier among all entries. It keeps its last value when the queue becomes empty, so check `sfq_count` first
- `sfq_tree_node_limit`: The intended maximum node count of the B-Tree. Draining starts when the tree passes three quarters of this limit and continues until it is down to half

### Free Queue Entries

Free queue entries use a key that sorts first by transaction identifier, then by physical address:

```cpp
typedef struct spaceman_free_queue_key {
    xid_t sfqk_xid;          // 0x00
    paddr_t sfqk_paddr;      // 0x08
} spaceman_free_queue_key_t; // 0x10
```

The value is a `uint64_t` block count. Single-block extents store a zero-length value in the B-Tree to save space (the count of 1 is implied).

When inserting entries, the implementation coalesces adjacent extents that share the same transaction identifier, reducing B-Tree size and improving drain efficiency.

### When Blocks Are Released

While an extent is in a free queue, its bits in the chunk bitmap are still set and its blocks are not included in `sm_free_count`. The extent is released only after the transaction that freed it is part of a durable checkpoint, and normally a few transactions later than that. At that point the bits are cleared and, on storage that supports it, the blocks are trimmed. A tool that lists free space from the bitmaps alone will therefore miss the most recently freed blocks, which are also the ones most likely to still hold their old contents.

## Internal Pool

The _Internal Pool_ (IP) is a dedicated set of blocks that holds the Space Manager's own physical structures: CABs, CIBs, and the per-chunk allocation bitmaps. These structures are copied to a new block the first time a transaction changes them, so they need a source of free blocks that does not depend on the bitmaps being updated. The pool contains three times as many blocks as there are chunks, CIBs, and CABs combined, and it is tracked by its own bitmaps, separate from the per-chunk bitmaps. B-Tree nodes and other metadata objects are not allocated from the internal pool; they come from the main device's chunks, normally from the metazone described below.

Key fields in `spaceman_phys_t`:
- `sm_ip_base`: The physical base address of the internal pool blocks
- `sm_ip_block_count`: The total number of blocks in the pool (bit 63 is a fragmentation flag)
- `sm_ip_bm_base`: The physical base address of the IP bitmap blocks
- `sm_ip_bm_block_count`: The number of IP bitmap blocks (bit 31 is a fragmentation flag)
- `sm_ip_bm_size_in_blocks`: The number of bitmap blocks needed to cover the pool
- `sm_ip_bm_tx_multiplier`: How many block slots are set aside for each IP bitmap (16 by default, at least 4). A changed bitmap is written to a free slot, so `sm_ip_bm_block_count` is normally this value times `sm_ip_bm_size_in_blocks`

When the fragmentation flag is set (bit 63 of `sm_ip_block_count` or bit 31 of `sm_ip_bm_block_count`), the pool blocks or bitmaps are not contiguous. In that case the base field holds the physical object identifier of a _Metadata Fragmented Extent List Tree_ instead of a block address. Its keys are `uint64_t` logical block indexes and its values are `prange_t` physical ranges. To translate an index, find the entry with the largest key that is not greater than the index.

## Allocation Zones

APFS uses _allocation zones_ to keep small file data allocations from breaking up large runs of free space. A zone is one chunk set aside for data allocations of one exact size: zone 1 serves single-block requests, zone 2 two-block requests, and so on up to four blocks. Larger data allocations avoid these chunks while other space is available. The on-disk structure has 8 slots per device (`SM_DATAZONE_ALLOCZONE_COUNT`), but only four are used, and only for the main device. Current versions of APFS maintain the zones only on solid-state storage. Identify a slot by its `saz_zone_id`, not by its position in the array.

```cpp
typedef struct spaceman_allocation_zone_info_phys {
    spaceman_allocation_zone_boundaries_t saz_current_boundaries;
    spaceman_allocation_zone_boundaries_t saz_previous_boundaries[7];
    uint16_t saz_zone_id;
    uint16_t saz_previous_boundary_index;
    uint32_t saz_reserved;
} spaceman_allocation_zone_info_phys_t;
```
- `saz_current_boundaries`: The current start and end block addresses of this zone
- `saz_previous_boundaries`: A circular buffer of the 7 most recent previous chunk assignments
- `saz_zone_id`: The allocation size this zone serves, in blocks (1-4), or 0 if the slot is unused
- `saz_previous_boundary_index`: Index of the oldest entry in the circular buffer, which is the next one to be replaced

Each allocation zone boundary is a simple range:

```cpp
typedef struct spaceman_allocation_zone_boundaries {
    uint64_t saz_zone_start; // 0x00
    uint64_t saz_zone_end;   // 0x08
} spaceman_allocation_zone_boundaries_t;
```

A zone moves when its current chunk has no free run long enough for the size it serves. The allocator first tries to return to one of the zone's previous chunks, and otherwise picks a new one. In macOS 26 the new chunk is the one with the most free blocks. The allocator was rewritten for macOS 27 and now favors chunks that are already partly used, taking a completely free chunk only as a last resort. The boundaries always cover one whole chunk. The old boundaries are added to the history, normally in place of the oldest entry. If the new chunk was already in the history, its entry is dropped instead. Unused entries have a `saz_zone_end` of zero.

## Metazone

The _metazone_ is a contiguous region at the beginning of the main device that the allocator prefers for metadata such as B-Tree nodes and object maps. The first half is used for encrypted metadata and the second half for unencrypted metadata. File data is normally kept out of it, but the separation is a preference and not a guarantee: when the allocator cannot find space for data elsewhere, it searches the metazone as well. Finding file content inside the metazone is therefore possible, particularly on a container that has been nearly full. Containers whose backing store is sparse, such as a sparse disk image, have no metazone. On internal rotating disks, the last 1/16 of the metazone (at most 128 MiB) is set aside for object maps.

The metazone size scales with device capacity:
- Devices smaller than 6 GiB have no metazone
- Devices smaller than 16 GiB use a 512 MiB metazone
- Larger devices use the sum of 1/32 of the first 64 GiB, 1/40 of the next 64 GiB, 1/128 of the next 128 GiB, and 1/160 of the rest

These figures are for 4 KiB blocks. For larger blocks, multiply the 6 GiB limit and the resulting metazone size by `block_size / 4096`. The result is never more than one quarter of the device and is rounded down to whole blocks. A 1 TiB container with 4 KiB blocks, for example, has a metazone of about 9.4 GiB.

Metazone membership is derived from the device geometry. It is not recorded in `chunk_info_t` or anywhere else on disk, so a parser has to compute the boundary from the container size.

## spaceman_phys_t

The top-level structure tying everything together:

```cpp
typedef struct spaceman_phys {
    obj_phys_t sm_o;
    uint32_t sm_block_size;
    uint32_t sm_blocks_per_chunk;
    uint32_t sm_chunks_per_cib;
    uint32_t sm_cibs_per_cab;
    spaceman_device_t sm_dev[SD_COUNT];
    uint32_t sm_flags;
    uint32_t sm_ip_bm_tx_multiplier;
    uint64_t sm_ip_block_count;
    uint32_t sm_ip_bm_size_in_blocks;
    uint32_t sm_ip_bm_block_count;
    paddr_t sm_ip_bm_base;
    paddr_t sm_ip_base;
    uint64_t sm_fs_reserve_block_count;
    uint64_t sm_fs_reserve_alloc_count;
    spaceman_free_queue_t sm_fq[SFQ_COUNT];
    uint16_t sm_ip_bm_free_head;
    uint16_t sm_ip_bm_free_tail;
    uint32_t sm_ip_bm_xid_offset;
    uint32_t sm_ip_bitmap_offset;
    uint32_t sm_ip_bm_free_next_offset;
    uint32_t sm_version;
    uint32_t sm_struct_size;
    spaceman_datazone_info_phys_t sm_datazone;
    // Variable-length arrays follow...
} spaceman_phys_t;
```

The structure is followed by variable-length arrays, located by the byte offsets in the fixed fields:

- `sm_ip_bm_xid_offset`: The transaction identifier of each current IP bitmap
- `sm_ip_bitmap_offset`: The index of the block that holds each current IP bitmap
- `sm_ip_bm_free_next_offset`: The free list of IP bitmap blocks
- `sm_addr_offset` (in each device structure): The CIB or CAB addresses of that device

The object is not limited to one block. Its size is rounded up to a whole number of blocks, and with 4 KiB blocks it needs a second block once a container reaches roughly 2.8 TiB. Always use the size recorded in the object's [checkpoint mapping](/post/2022/12/07/APFS-Checkpoint-Maps) (`cpm_size`) when reading it, or the end of the address array may be lost.

Bit 0 of `sm_flags` indicates that `sm_version`, `sm_struct_size`, and `sm_datazone` are present. In Space Managers written by older versions of APFS the bit is clear and the arrays begin at offset 0x150, where `sm_version` would otherwise be, so always locate the arrays through the offset fields.

Each device is described by a `spaceman_device_t`:

```cpp
typedef struct spaceman_device {
    uint64_t sm_block_count;  // 0x00
    uint64_t sm_chunk_count;  // 0x08
    uint32_t sm_cib_count;    // 0x10
    uint32_t sm_cab_count;    // 0x14
    uint64_t sm_free_count;   // 0x18
    uint32_t sm_addr_offset;  // 0x20
    uint32_t sm_reserved;     // 0x24
    uint64_t sm_reserved2;    // 0x28
} spaceman_device_t;          // 0x30
```
- `sm_block_count`: Total blocks on this device
- `sm_chunk_count`: Number of chunks
- `sm_cib_count`: Number of CIBs
- `sm_cab_count`: Number of CABs (zero if CIBs are stored directly)
- `sm_free_count`: Total free blocks on this device
- `sm_addr_offset`: Byte offset within `spaceman_phys_t` where the CIB/CAB address array begins

## Forensic Considerations

The Space Manager is particularly valuable for forensic analysis:

- **Free queue entries** identify blocks that were recently freed but may still contain recoverable data. The transaction identifier on each entry indicates when the block was freed.
- **Allocation bitmaps** reveal which blocks are currently in use versus free, which can be cross-referenced against file extent records to find orphaned data.
- **Chunk info transaction identifiers** (`ci_xid`) indicate when each chunk's allocation state last changed, providing a coarse timeline of write activity across the disk. Resizing the container rebuilds this information, so no value is older than the last resize.
- **Allocation zones** show which chunks recently received small (one to four block) data allocations. The previous boundaries extend that history by up to seven chunks per size.
- **Derived values**, such as the free counts, can be compared with each other to find damage or changes that were not made by APFS. The post on [Container Consistency](/post/2026/12/23/APFS-Container-Consistency) lists these relations.

## Conclusion

The Space Manager implements a sophisticated hierarchical allocation system that balances performance, fragmentation avoidance, and crash safety. Its three-tier structure (CABs, CIBs, bitmaps) scales from tiny containers to multi-terabyte devices. Free queues ensure safe deallocation across transactions, while allocation zones and the metazone organize blocks for optimal access patterns.
