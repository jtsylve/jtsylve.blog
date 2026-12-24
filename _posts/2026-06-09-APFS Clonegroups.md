---
layout: post
title: Clonegroups
series: "APFS Internals"
series_part: 19
categories: [file-systems, apfs]
tags: [apfs, clonegroups, copy-on-write]
last_modified_at: 2026-12-23
---

In our [post on Data Streams](/post/2022/12/19/APFS-Data-Streams), we discussed how APFS implements file cloning through shared extents and reference counting. While `j_phys_ext_val_t` reference counts and `j_dstream_id_val_t` track sharing at the extent level, APFS also maintains a higher-level grouping mechanism called _clonegroups_ that tracks which inodes share physical data. This post covers the clonegroup tree and its role in managing cloned files.

## Overview

The _clonegroup tree_ tracks groups of files that share physical data extents, usually because one was cloned from another (e.g., `cp -c` or the `clonefile` syscall). It is a [B-Tree](/post/2022/12/08/APFS-BTrees) with subtype `OBJECT_TYPE_CLONEGROUP_TREE`, referenced by the `apfs_clonegroup_tree_oid` field in the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock).

Members of a clone group are either _full clones_ or _partial clones_. A full clone still shares its entire data stream (the same `private_id`) with at least one other member; right after a file is cloned, both the source and the new file are full clones. A partial clone has a data stream of its own, but may still share some physical extents with other members. Usually it is a clone that was modified, but system software can also share a range of data between two existing files, and that makes both of them partial clones. No member owns the shared extents: their lifetime is governed by the reference counts of the physical extent records. When an inode has an `INO_EXT_TYPE_CLONEGROUP_ID` (type 21) extended field set, it belongs to the clone group identified by that field's value.

## Record Types

The clonegroup tree contains two types of records, distinguished by a `record_type` field in the key:

{: style="margin-left: 0"}
Type | Name | Description
-----|------|------------
1 | Mapping | Maps an inode to a clone group. One record per member inode.
2 | Cookie | Inserted when only one member remains, signaling the group can be cleaned up.

## On-Disk Structures

### Mapping Records (record_type = 1)

Mapping records track which inodes belong to a clone group.

```cpp
typedef struct clonegroup_mapping_key {
    uint64_t group_id;     // 0x00
    uint8_t record_type;   // 0x08 (always 1)
    uint64_t private_id;   // 0x09
    uint64_t inode_id;     // 0x11
} clonegroup_mapping_key_t; // 0x19 (25 bytes, packed)
```
- `group_id`: The clone group identifier
- `record_type`: Always 1 for mapping records
- `private_id`: The member's data stream identifier (`private_id` from `j_inode_val_t`)
- `inode_id`: The inode number of the group member

Keys are sorted by `group_id`, then `record_type`, then `private_id`, then `inode_id`. Members that still share the same data stream are therefore adjacent in the tree.

```cpp
#define CLONEGROUP_FLAG_FULL_CLONE     0x10
#define CLONEGROUP_FLAG_PURGEABLE_MASK 0x0F

typedef struct clonegroup_val {
    uint64_t physical_size; // 0x00
    uint32_t flags;         // 0x08
    uint8_t xfields[];      // 0x0C
} clonegroup_val_t;
```
- `physical_size`: The physical size in bytes of the member's data when the record was last written (sparse ranges excluded; for compressed files, the size of the compressed data). It is recorded for full and partial clones alike, so check the flag before using it as an amount of shared data.
- `flags`: Bit 4 (`CLONEGROUP_FLAG_FULL_CLONE`) indicates that this inode's whole data stream is shared with another member. Bits 0-3 hold the urgency of a [purgeable file](/post/2026/12/22/APFS-Purgeable-Files): bit 0 is low (purge flag `0x200`), bit 1 is medium (`0x400`), bit 2 is high (`0x800`), and bit 3 is the highest level (`0x8000`).
- `xfields`: Optional extended fields (same format as inode extended fields, but with their own type numbers). Type 1 is a copy of the inode's directory statistics key and type 2 is a copy of its [attribution tag](/post/2026/12/22/APFS-Attribution-Tags) hash; both are 8 bytes long.

### Cookie Records (record_type = 2)

Cookie records signal that a clone group has been reduced to a single member and can be cleaned up.

```cpp
typedef struct clonegroup_cookie_key {
    uint64_t group_id;    // 0x00 (always 1)
    uint8_t record_type;  // 0x08 (always 2)
    uint64_t cookie;      // 0x09 (the group to clean up)
} clonegroup_cookie_key_t; // 0x11 (17 bytes, packed)
```

All cookie records are stored under the reserved group identifier 1, which is never assigned to a real group. The `cookie` field holds the identifier of the group that has been reduced to a single member. The cookie record's _value_ is a single byte set to 0. The record's presence triggers the solo-group cleanup path.

## Lifecycle

### Group Creation

When a file that is not yet in a clone group is cloned (macOS 27 skips files that contain no data):

1. A new group identifier is allocated, and a mapping record is inserted for the source inode with `CLONEGROUP_FLAG_FULL_CLONE` set.
2. `INO_EXT_TYPE_CLONEGROUP_ID` is set on the source inode.
3. A mapping record is inserted for the clone, also with `CLONEGROUP_FLAG_FULL_CLONE` set. It carries the same `private_id` as the source because both inodes share one data stream.
4. `INO_EXT_TYPE_CLONEGROUP_ID` is set on the clone.

### Adding Members

Each subsequent clone of any group member gets its own mapping record as a full clone. The group grows without any data being physically copied. If the member being cloned was a partial clone, it becomes a full clone again, because its data stream now has a second user.

### Full Clone Promotion and Demotion

As clones diverge through copy-on-write, their relationship to the shared data changes:

- When a full clone is modified, it receives a data stream of its own. Its mapping record is re-keyed to the new `private_id` and loses `CLONEGROUP_FLAG_FULL_CLONE`. It stays in the group as a partial clone.
- If this leaves only one full clone on the old data stream, that member no longer shares its whole stream with anyone, so its flag is cleared as well.

### Deletion

When a group member is deleted:

1. If the deleted inode was a full clone and only one other full clone of the same data stream remains, that member's flag is cleared.
2. The deleted inode's mapping record is removed from the clonegroup tree.
3. If only one member remains, a cookie record is inserted to mark the group for cleanup.

### Solo Group Cleanup

When a group is reduced to a single member, the clone group tracking overhead is no longer needed. The cleanup process removes the remaining mapping record, the cookie record, and the `INO_EXT_TYPE_CLONEGROUP_ID` extended field from the surviving inode.

## Clone Mapping Records

Volumes with the `APFS_ROCOMPAT_CLONE_MAPPING` read-only compatible feature that do not have clone group tracking enabled use a simpler mechanism: one [expanded record](/post/2022/12/15/APFS-FSTrees) with the subtype 19 for each file that shares a data stream. All of these records use the object identifier 9.

```cpp
typedef struct j_clone_mapping_key {
    j_expanded_key_t hdr; // 0x00
    uint64_t private_id;  // 0x0C
    uint64_t file_id;     // 0x14
} j_clone_mapping_key_t;  // 0x1C (packed)

typedef struct j_clone_mapping_val {
    uint64_t len_and_flags; // 0x00
    uint8_t xfields[];      // 0x08
} j_clone_mapping_val_t;
```
- `private_id`: The identifier of the shared data stream
- `file_id`: The inode number of a file that uses it
- `len_and_flags`: The physical size of the file's data in the lower 56 bits and flags in the upper 8 bits (0x01 = the file is purgeable)
- `xfields`: Optional extended fields, 8 bytes each. Type 1 is a copy of the inode's attribution tag hash and type 2 is a copy of its directory statistics key (the reverse of the numbering used in the clonegroup tree).

Because the records are sorted by `private_id`, a single range scan lists every file that shares a data stream. When a file is modified and moves to a data stream of its own, its record is removed. Unlike clonegroups, these records therefore keep no trace of clones that have since diverged.

## Forensic Considerations

The clonegroup tree provides insight into file relationships that cannot be derived from extent records alone:

- It reveals which files are related by cloning, even after copy-on-write has caused their extents to partially or fully diverge. For partial clones, keep in mind that sharing a range of data between two existing files creates the same records.
- The `physical_size` field of full clones indicates how much data is shared, which is important for accurate disk space accounting.
- Cookie records reveal clone groups that are in the process of being dissolved.
- The `group_id` links related files that may be spread across different directories, enabling reconstruction of clone relationships.

## Conclusion

Clonegroups provide the bookkeeping layer above APFS's extent-level reference counting. While physical extents track shared blocks, clonegroups track shared _relationships_ between files. This enables efficient space accounting and cleanup when clone groups dissolve.
