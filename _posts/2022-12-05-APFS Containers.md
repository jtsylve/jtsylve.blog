---
layout: post
title: Containers
series: "APFS Internals"
series_part: 3
categories: [file-systems, apfs]
tags: [apfs, containers]
last_modified_at: 2026-12-22
---

APFS is a _pooled storage_, _transactional_, _copy-on-write_ file system. Its design relies on a core management layer known as the _Container_. APFS containers consist of a collection of several specialized components: The _Space Manager_, the _Checkpoint Areas_, and the _Reaper_. In today's post, we will give an overview of APFS containers and these components, including the mount procedure, transaction lifecycle, and container resize mechanisms.

## History

Prior to the introduction of APFS, Apple's primary file system of choice was [HFS+](https://en.wikipedia.org/wiki/HFS_Plus). HFS+ is a _journaling file system_ that was introduced by Apple in 1998 as an improvement over its legacy HFS file system.

Like most file systems of its era, each HFS+ volume can only manage the space of a single physical disk partition. While it is possible to have more than one HFS+ volume on a disk, the limitation of "one volume per partition" requires that the storage space for each volume be fixed and pre-allocated. This means that HFS+ volumes that are low on storage space cannot make use of any available free space elsewhere on disk.

In 2012, Apple introduced its hybrid [Fusion Drives](https://en.wikipedia.org/wiki/Fusion_Drive), which consist of a larger _hard disk drive (HDD)_ combined with a smaller, but faster _solid state drive (SSD)_ in a single package. The HDD is intended to be used as the primary storage device, providing the baseline storage capacity, and the SSD provides faster access to the most recently accessed data by acting as a cache.

This caching logic is not built into the fusion drive hardware. The two drives are presented to the operating system as separate storage devices. HFS+ does not have the ability to span a volume across multiple partitions, and it was not designed to support the desired caching mechanisms.

Rather than massively overhauling HFS+ to support these new capabilities, Apple decided instead to add an additional storage layer, called [Core Storage](https://en.wikipedia.org/wiki/Core_Storage). Core Storage acts as a _logical volume manager_ that has the ability to pool the storage of multiple devices on the same drive into a single, logical volume. It also implements a _tiered storage model_ that allows blocks to be duplicated and cached on Fusion drives. Incidentally, Core Storage also provides the mechanism for the volume-level encryption facilities of _File Vault_ on HFS+ systems. Because HFS+ only sees a single logical volume, these complexities are completely transparent to the file system's implementation.

Apple introduced APFS in 2017. The design of APFS takes many lessons from both HFS+ and Core Storage, and eliminates the need for both of them.


## Space Manager

APFS containers provide pooled and tiered storage capabilities, without the need for a Core Storage layer. It presents one logical view of storage, whose blocks can be shared among multiple volumes without the need for pre-partitioning and pre-allocation of space. As volumes' storage requirements change over time, blocks are allocated or returned to the container. This allows for quite a bit of flexibility, as you can now have multiple volumes that serve different _roles_ without having to figure out their space requirements ahead of time. For example, you can now have more than one _system_ volume with different versions of macOS installed that can share the same user _data_ volume.

It supports storage devices as small as 1 MiB in size (APFS on a 1.44 MiB HD floppy, anyone?) and has an upper limit that is unlikely to matter in practice (roughly 10 PiB with the default 4 KiB block size, imposed by the size of the space manager's own metadata). It supports the sharing of blocks among as many as 100 volumes (with some limitations). This maximum is stored in the `nx_max_file_systems` field of the NX Superblock, which can never exceed the hard-coded ceiling of `NX_MAX_FILE_SYSTEMS` (100). When a container is created without an explicit value, `nx_max_file_systems` defaults to `min(ceil(container_size_bytes / 512 MiB), 100)`, so by default there is roughly one volume per 512 MiB of storage space. A caller may set the field explicitly up to the 100 cap. If the field still holds the default when the container is resized, it is recalculated for the new size; an explicitly chosen value is kept. This default helps limit storage contention and reduces the amount of space needed to maintain file system metadata on-disk.

The Space Manager keeps track of which blocks across storage tiers are in-use. It is also responsible for the allocation and freeing of blocks for volumes on-demand.

## Checkpoint Areas

As mentioned in [last Friday's post](/post/2022/12/02/Kinds-of-APFS-Objects), APFS provides fault tolerance by batching together copies of updated objects and committing them to disk in transactions known as _checkpoints_. This transactional, copy-on-write strategy ensures that there is always at least one valid and complete set of APFS objects on disk. The latest checkpoint may be used as the authoritative source of information and since checkpoints aren't immediately invalidated, the entire state of APFS can be reverted to an earlier point in time.

APFS containers maintain two distinct checkpoint areas. The _Checkpoint Data Area_, which is reserved for storage of _ephemeral_ objects, and the _Checkpoint Descriptor Area_.

The Checkpoint Descriptor Area provides a logically (but not necessarily physically) contiguous area on disk that is reserved to act as a [circular buffer](https://en.wikipedia.org/wiki/Circular_buffer) to store two types of objects that are used to store information about checkpoints: _Checkpoint Map Objects_ and _NX Superblock Objects_.

When a checkpoint is flushed to disk, both types of objects are written to the descriptor area. The Checkpoint Map Objects provide a list of all ephemeral objects, their types, and their storage location within the checkpoint data area. A NX Superblock object is written to the descriptor area buffer after the map objects. This superblock is the root object of APFS and serves as the initial source of information about the state of the container in each checkpoint. All other valid objects in APFS are either directly or indirectly reachable from the NX superblock object.

Both checkpoint areas normally occupy contiguous ranges of blocks on disk, but can be _fragmented_ when contiguous space is unavailable. When fragmented, bit 31 is set in the `nx_xp_desc_blocks` or `nx_xp_data_blocks` fields of the [NX Superblock](/post/2022/12/06/APFS-NX-Superblock), and the corresponding `_base` field becomes the object identifier of a _Metadata Fragmented Extent List Tree_ rather than a direct base address. This tree maps logical offsets within the metadata region to physical block ranges, allowing the checkpoint areas to span non-contiguous regions.

## Reaper

The Reaper deletes objects that are too large to remove in a single transaction, such as a volume or an object map. It tracks the deletion state across multiple transactions, saving its progress when a deletion cannot finish in one transaction and resuming in the next, which keeps the container consistent after every commit. Routine freeing of superseded blocks during normal checkpoint activity is handled by the space manager (via its free queues), not the Reaper.

## Mounting a Container

Mounting an APFS container involves locating the most recent valid checkpoint and using it to bootstrap access to all other structures. The procedure follows these steps:

1. **Read block zero.** This block contains a copy of the container superblock (`nx_superblock_t`). It may be the latest version or an older one, depending on whether the drive was unmounted cleanly. Validate that `nx_magic` equals `NX_MAGIC` (`'BSXN'`), the block size is valid, and the checksum is correct.

2. **Locate the checkpoint descriptor area** using the `nx_xp_desc_base` field.

3. **Find the latest valid checkpoint.** Two paths exist:
   - **Clean-unmount fast path:** If `NX_CLEAN_UNMOUNT` (`0x2`) is set in `nx_flags`, the storage is trusted, and both `nx_xp_desc_len` and `nx_xp_data_len` are nonzero, read the superblock directly at the index `(nx_xp_desc_index + nx_xp_desc_len - 1) % (nx_xp_desc_blocks & 0x7FFFFFFF)`. Recent versions of the driver still honor this flag but do not appear to set it, so expect the full scan to be the normal path, and do not treat a missing flag as evidence of an unclean unmount. A better indicator is the block-zero copy itself: it is rewritten at unmount, so if its `o_xid` is lower than that of the newest valid checkpoint, the container was not cleanly unmounted (or was still mounted when it was imaged).
   - **Full scan:** Scan all blocks in the checkpoint descriptor area to find the superblock with the highest valid transaction identifier (`o_xid`). Walk backward from that point, validating each candidate superblock's checksum, feature flags, UUID consistency, and self-reported position. On untrusted storage (external or removable media), perform additional consistency checks on recently-changed container structures.

4. **Validate checkpoint mappings.** Read the `nx_xp_desc_len - 1` checkpoint mapping blocks that precede the superblock in the descriptor area. Verify each mapping block's type, transaction ID, and entry count. The final mapping block has `CHECKPOINT_MAP_LAST` set.

5. **Load ephemeral objects.** Read each object listed in the checkpoint mappings from the checkpoint data area. Verify checksums, types, and transaction IDs.

6. **Locate the container object map** using `nx_omap_oid`.

7. **Mount volumes.** Read the volume list from `nx_fs_oid`, look up each volume's superblock via the container object map, and access each volume's file system tree.

The fallback to an older checkpoint covers steps 3 through 5, and it also applies if the container object map, the reaper, or any of the volume superblocks cannot be read. It does not cover everything: a damaged block zero fails the mount outright, an unsupported incompatible feature fails the mount without trying older checkpoints, and a problem found later while mounting an individual volume does not cause the container to go back to an older checkpoint. Forensic tools can be more lenient: the descriptor area can still be located by other means and searched if block zero is damaged.

## Transaction Lifecycle

A transaction groups a set of object modifications that are committed atomically by a single checkpoint write. Only one transaction accepts modifications at a time, and only one is being flushed at a time. Each transaction progresses through these states:

1. **Open:** The transaction is assigned the next transaction identifier. Participants (volume operations, space manager updates) enter the transaction and increment its active reference count. New modifications are made within this transaction.

2. **Closing:** When conditions are met (an explicit flush request, enough accumulated changes, or too many freed blocks waiting in the space manager's free queues), the transaction transitions to closing. On removable media, a transaction is also closed after about one second. No new participants may enter. Once the last participant leaves, the transaction is closed.

3. **Preparing and flushing:** Space is reserved in both checkpoint areas and the new superblock is laid out. The modified objects, the ephemeral objects, and the checkpoint mapping blocks are then written, a storage barrier is issued, and the new superblock is written as the commit point.

4. **Written:** The superblock has been written, but it is not known to be on stable storage until the next storage barrier completes. After that, the transaction is recycled, and the checkpoint area space used by older checkpoints may be overwritten.

A new transaction can open while a previous one is still flushing, so up to three can exist at once: one open, one flushing, and one written but waiting for a barrier. If an error occurs during a flush, the transaction is not discarded: the flush is attempted again. Until its superblock is written, the previous checkpoint remains the latest valid one on disk.

### Checkpoint Write Sequence

The commit process writes a checkpoint in a carefully ordered sequence:

1. **Write modified objects:** The physical and virtual objects changed by the transaction (B-Tree nodes, object maps, volume superblocks) are written to newly allocated blocks.

2. **Write the ephemeral objects and their mappings:** _Every_ persistent ephemeral object (the space manager, its free queue trees, the reaper, and its reap lists) is written to the checkpoint data area ring buffer, whether or not it changed. `checkpoint_map_phys_t` blocks recording the type, location, and size of each one are written to the descriptor area as they fill up. The last mapping block is marked with `CHECKPOINT_MAP_LAST`. Each checkpoint therefore holds a complete set of ephemeral objects, and a parser never has to consult an older checkpoint to find one.

3. **Storage barrier:** A barrier ensures that everything written so far becomes persistent before the superblock does. On devices that support barriers, this only enforces the order of the writes; on other devices, it is a full cache flush.

4. **Write superblock:** The NX Superblock is written with updated `nx_xp_desc_index`, `nx_xp_desc_len`, `nx_xp_data_index`, `nx_xp_data_len`, and the current transaction's `o_xid`. This is the atomic commit point: once persisted, the checkpoint is valid.

The ordering guarantees that if a crash occurs before the superblock is persisted, the previous checkpoint remains valid. The superblock is the single point of atomicity for each transaction.

## Container Resize

A container can be grown or shrunk while mounted. This modifies all statically allocated metadata areas (checkpoint descriptor area, checkpoint data area, space manager internal pool, and internal pool bitmaps) to fit the new container size.

### Growing

Growing a container extends `nx_block_count` to cover additional space on the device. The metadata areas are recreated at sizes that suit the new container. They are placed in existing free space where possible, and in the newly added region only when there is not enough contiguous room elsewhere, so they can end up anywhere in the container. The old metadata blocks are freed, and the space manager is updated to reflect the larger free pool.

### Shrinking

Shrinking is more complex because data may occupy the blocks being removed:

1. **Block-out phase:** A physical range at the tail of the container is blocked out. It covers the blocks being removed and also enough space just below the new end of the container to hold the new metadata areas. Any data in this range is relocated to free space elsewhere in the container using the block-out mechanism (`nx_blocked_out_prange` in the NX Superblock). This eviction uses the _evict-mapping tree_ (`nx_evict_mapping_tree_oid`) to track where file data blocks were moved to. The block-out may span multiple transactions.

2. **Metadata relocation:** Transactions are frozen and new metadata areas are allocated within the reduced container bounds. The space manager, checkpoint areas, and internal pool are recreated at their new locations.

3. **Persist:** The superblock is switched to the new size and the new areas, and the old metadata blocks are freed, all in a single transaction. Once that checkpoint is committed, block zero is rewritten so that it points to the new checkpoint areas.

If the shrink fails due to insufficient space, APFS computes and reports the minimum achievable container size based on currently occupied data blocks and required metadata overhead.

### Traces of a Resize

A resize leaves traces that are useful to an examiner. The new checkpoint descriptor area is filled with zeros before use, so it holds no history from before the resize. The old checkpoint areas are freed rather than erased, so earlier checkpoints may be recoverable from them until their blocks are reused or trimmed. A nonzero `nx_blocked_out_prange` indicates that a block-out was in progress or was interrupted; it is undone the next time that the container is mounted for writing.

## Conclusion

Containers provide the core management layer of APFS using several specialized subsystems. The mount procedure ensures crash recovery by always having access to at least one valid checkpoint. The transaction lifecycle provides atomic commits through carefully ordered writes with storage barriers. Container resize enables live storage management without unmounting. Future posts in this series will discuss each of these subsystems in more detail, including the Space Manager's allocation algorithms and the Reaper's multi-transaction deletion of large objects.
