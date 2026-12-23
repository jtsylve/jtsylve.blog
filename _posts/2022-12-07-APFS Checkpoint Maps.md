---
layout: post
title: Checkpoint Maps and Ephemeral Objects
series: "APFS Internals"
series_part: 5
categories: [file-systems, apfs]
tags: [apfs, checkpoints, ephemeral]
last_modified_at: 2026-12-22
---

In our [last post](/post/2022/12/06/APFS-NX-Superblock), we discussed _NX Superblock Objects_ and how they can be used to locate the _Checkpoint Descriptor Area_ in which they are stored.  Today, we will discuss the other type of objects that are stored in the descriptor area, _Checkpoint Maps_, and how they can be used to find persistent, ephemeral objects on disk. 

## On-Disk Structures

Each _Checkpoint Mapping_ structure gives information about a single ephemeral object that is stored in the _Checkpoint Data Area_.

```cpp
typedef struct checkpoint_mapping {
    uint32_t cpm_type;     // 0x00
    uint32_t cpm_subtype;  // 0x04
    uint32_t cpm_size;     // 0x08
    uint32_t cpm_pad;      // 0x0C
    oid_t cpm_fs_oid;      // 0x10
    oid_t cpm_oid;         // 0x18
    oid_t cpm_paddr;       // 0x20
} checkpoint_mapping_t;    // 0x28
```

- `cpm_type`: The type of the mapped object
- `cpm_subtype`: The (optional) subtype of the mapped object
- `cpm_size`: The size (in-bytes) of the mapped object
- `cpm_pad`: _reserved padding_
- `cpm_fs_oid`: The _virtual_ object identifier of the file system that owns the ephemeral object, or zero if it belongs to the container itself
- `cpm_oid`: The _object identifier_ of the mapped object
- `cpm_paddr`: The physical address of the start of the object

_Checkpoint Map Objects_ contain a simple array of `checkpoint_mapping_t` structures.  Each entry in the map corresponds to an ephemeral object stored in the _Checkpoint Data Area_.  If there are more mappings than can fit into a single Checkpoint Map Object, additional map objects are added to the _Checkpoint Descriptor Area_.  A Checkpoint's final Checkpoint Map Object is marked with the `CHECKPOINT_MAP_LAST` flag.

```cpp
#define CHECKPOINT_MAP_LAST 0x00000001

typedef struct checkpoint_map_phys {
    obj_phys_t cpm_o;               // 0x00
    uint32_t cpm_flags;             // 0x20
    uint32_t cpm_count;             // 0x24
    checkpoint_mapping_t cpm_map[]; // 0x28
} checkpoint_map_phys_t;
```

- `cpm_o`: The [object header](/post/2022/12/01/Anatomy-of-an-APFS-Object)
- `cpm_flags`: A set of bit-flags.  Currently, only `CHECKPOINT_MAP_LAST` is defined
- `cpm_count`: The number of mappings stored in this Checkpoint Map
- `cpm_map`: An array of `cpm_count` Checkpoint Mappings


## Locating Ephemeral Objects

Once you've identified the location of the Checkpoint Data Area, enumeration of on-disk ephemeral objects is simple.  _NOTE: You cannot rely on the block-zero NX Superblock copy.  You must locate the NX Superblock that belongs to the Checkpoint you're examining._

Because there are relatively few persistent, ephemeral objects, [linear time](https://en.wikipedia.org/wiki/Time_complexity#Linear_time) enumeration of all of a checkpoint's mappings is practical.  This means that there aren't any complex data structures that get in between us and the objects that we're looking for.

1. The `nx_xp_desc_index` member of the Checkpoint's `nx_superblock_t` stores a zero-based block index into the Checkpoint Descriptor Area.  This is the location of the first Checkpoint Map Object.  Locate this object and validate it using the checksum stored in its object header.

2. Read the `cpm_count` member of the Checkpoint Map.  This contains the number of Checkpoint Mappings stored in the current map.

3. Enumerate the mappings stored in the `cpm_map` array.  These mappings each contain information about an on-disk ephemeral object, including the physical block address in which it is stored.

4. Once all mappings have been enumerated, read the `cpm_flags` member.  If the bit defined in `CHECKPOINT_MAP_LAST` is set, you've reached the end of your journey; otherwise, there are more ephemeral objects to enumerate.

5. The next Checkpoint Map Object should follow the current map object, but it is important to remember that the Checkpoint Descriptor Area acts as a [circular buffer](https://en.wikipedia.org/wiki/Circular_buffer).  You can determine the number of blocks in the Checkpoint Descriptor Area, by reading the `nx_xp_desc_blocks` member of the NX Superblock and ignoring the _most-significant bit_.  If the current map is stored in the last block of the descriptor area, then the next map will be stored in the first.

```c++
// calculating the next index in the circular buffer
next_index = current_index + 1;
if (next_index == (nx_xp_desc_blocks & 0x7FFFFFFF)) {
    next_index = 0;
}

// alternatively...
next_index = (current_index + 1) % (nx_xp_desc_blocks & 0x7FFFFFFF);
```

## Checkpoint Validation

When loading a checkpoint, each mapping block and its entries must be validated before the ephemeral objects they reference can be trusted:

**Mapping block validation:**
- `o_type` must be `OBJECT_TYPE_CHECKPOINT_MAP` with the physical flag set (`0x4000000C`)
- `o_subtype` must be zero
- `o_xid` must match the checkpoint superblock's `o_xid`
- `o_oid` must equal the physical block address where the mapping block is stored
- `cpm_count` must be nonzero and must not exceed `(block_size - 40) / 40` (each `checkpoint_mapping_t` is 40 bytes, and the fixed header is 40 bytes)
- The last mapping block must have `CHECKPOINT_MAP_LAST` set; earlier blocks must not

**Per-entry validation:**
- The two storage bits of `cpm_type` must be exactly `OBJ_EPHEMERAL` (`(cpm_type & 0xC0000000) == 0x80000000`), and the low 16-bit type must be one of: `OBJECT_TYPE_BTREE` (2), `OBJECT_TYPE_BTREE_NODE` (3), `OBJECT_TYPE_SPACEMAN` (5), `OBJECT_TYPE_NX_REAPER` (0x11), or `OBJECT_TYPE_NX_REAP_LIST` (0x12)
- `cpm_subtype` must not have `OBJ_PHYSICAL` or `OBJ_EPHEMERAL` set, and its low 16 bits must be one of: zero, `OBJECT_TYPE_SPACEMAN_FREE_QUEUE` (0x09), `OBJECT_TYPE_OMAP` (0x0B), `OBJECT_TYPE_FSTREE` (0x0E), `OBJECT_TYPE_BLOCKREFTREE` (0x0F), `OBJECT_TYPE_SNAPMETATREE` (0x10), `OBJECT_TYPE_OMAP_SNAPSHOT` (0x13), `OBJECT_TYPE_SECONDARY_FSROOT_TREE` (0x24), or the reserved `OBJECT_TYPE_TEST` (0xFF). Other B-Tree subtypes are not accepted.
- `cpm_oid` must be nonzero
- `cpm_paddr` must fall within the part of the checkpoint data area that belongs to this checkpoint: the `nx_xp_data_len` blocks that start at `nx_xp_data_index` (wrapping at the end of the area)
- `cpm_size` must be nonzero, block-aligned, and fit within that same window

The ephemeral objects of a checkpoint are stored back to back, in the same order as their mappings. The first one starts at `nx_xp_data_index`, and each `cpm_paddr` must be the block that follows the end of the previous object. Like the descriptor area, the data area is a circular buffer, so an object that is larger than one block can start at the end of the area and continue at its beginning. If the data area is fragmented, an object may also be split between two physical extents. Do not assume that `cpm_size` bytes can always be read contiguously from `cpm_paddr`.

When reading ephemeral objects from the data area, verify each object's checksum, confirm that its `o_type`, `o_subtype`, and `o_oid` match the corresponding mapping entry, and confirm that its `o_xid` equals the `o_xid` of the checkpoint superblock. If any ephemeral object is malformed or metadata ranges overlap, the entire checkpoint is invalid; the mount procedure must fall back to an older checkpoint from the descriptor area.

## Recovery from Invalid Checkpoints

If a checkpoint's mapping blocks or ephemeral objects fail validation, APFS does not give up. It falls back to scanning the checkpoint descriptor area for an older valid checkpoint with a lower transaction identifier. This is why the descriptor area is a circular buffer: it retains multiple checkpoints, and the mount procedure can walk backward to find one that is fully consistent.

On untrusted storage (external or removable media), additional consistency checks are performed on recently-changed container structures. If these checks also fail, the mount procedure continues scanning backward. This ensures that even after a crash that corrupted the most recent checkpoint, the container can recover to a consistent state.

After falling back, the container continues from the checkpoint that was loaded: the next transaction is numbered one higher than that checkpoint, not one higher than the newest one found on disk. Blocks left over from the abandoned checkpoints can therefore carry the same `xid` values as newer, unrelated transactions. When carving, do not assume that two objects with the same `xid` belong to the same transaction.

## Conclusion

Compared to other kinds of objects in APFS, each checkpoint only maintains a relatively small number of on-disk ephemeral objects. Due to their nature, these objects are likely all read into memory at once when the Checkpoint is mounted. Thanks to these facts, ephemeral objects are stored on disk in a way that is relatively simple for us to find and enumerate. Proper validation of both the mapping blocks and the ephemeral objects they reference is essential for ensuring that the checkpoint represents a consistent state.

If only it were always that simple... Next up in this series we will discuss B-Trees, APFS's method of choice for referencing potentially large sets of data on disk.

