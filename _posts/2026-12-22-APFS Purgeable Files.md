---
layout: post
title: Purgeable Files
series: "APFS Internals"
series_part: 27
categories: [file-systems, apfs]
tags: [apfs, purgeable, dataless]
last_modified_at: 2026-12-23
---

macOS reports some of the used space on a volume as _purgeable_: space that the system can take back without asking. Part of it belongs to ordinary files that have been marked as safe to delete, such as caches and local copies of cloud documents. APFS keeps an index of these files on disk, ordered by when they were last used. This post covers that index, what happens to a file when it is purged, and the traces that are left behind.

## Overview

A purgeable file is a normal file in every other respect. Three things distinguish it on disk:

1. The `INODE_IS_PURGEABLE` flag (`0x00080000`) in the `internal_flags` of its [inode](/post/2022/12/16/APFS-Inode-and-Directory-Records)
2. A _purgeable record_ in the [File System Tree](/post/2022/12/15/APFS-FSTrees), which stores the file's last access time, size, owner, and purge flags
3. If an attribution tag, a clone, or directory statistics are involved, copies of the purgeable state in those records

Purgeable records come in two formats. Volumes with the `APFS_INCOMPAT_EXPANDED_RECORDS` feature (`0x200`) use a dedicated record type. All other volumes use specially named directory records. The feature is chosen when a volume is created and the driver does not add it to existing volumes, so expect to see both formats in practice.

## Purgeable Records

On volumes with expanded records, each purgeable file has a record of type `APFS_TYPE_EXPANDED` with subtype 16. The object identifier is always `PURGEABLE_DIR_INO_NUM` (7).

```cpp
typedef struct j_purgeable_key {
    j_key_t hdr;       // 0x00
    uint32_t subtype;  // 0x08
    uint64_t atime;    // 0x0C
    uint64_t file_id;  // 0x14
} __attribute__((packed)) j_purgeable_key_t; // 0x1C
```
- `hdr`: The record's header (object identifier 7, type `APFS_TYPE_EXPANDED`)
- `subtype`: 16
- `atime`: The file's last access time, in nanoseconds since January 1, 1970 at 0:00 UTC
- `file_id`: The inode number of the file

```cpp
typedef struct j_purgeable_val {
    uint64_t size;        // 0x00
    uint64_t private_id;  // 0x08
    uint32_t flags;       // 0x10
    uint32_t uid;         // 0x14
    uint8_t xfields[];    // 0x18
} __attribute__((packed)) j_purgeable_val_t;
```
- `size`: The allocated size of the file in bytes. For a [compressed file](/post/2026/06/08/APFS-DECMPFS), this is the allocated size of its resource fork.
- `private_id`: The identifier of the file's [data stream](/post/2022/12/19/APFS-Data-Streams)
- `flags`: The record's flags (see below)
- `uid`: The owner of the file. The value 99 means that the owner is unknown, which is common on external volumes where ownership is ignored.
- `xfields`: Optional extended fields (same format as inode extended fields, but with their own type numbers). Type 1 is the generation count of a purgeable directory and type 2 is the time from which the file may be purged. Both are 8 bytes long.

Because the access time comes first in the key, the records are sorted from the least to the most recently used file. When the access time changes, the record is deleted and inserted again at its new position.

On encrypted volumes that have a [secondary file system tree](/post/2022/12/15/APFS-FSTrees), purgeable records are stored in that tree.

### Volumes Without Expanded Records

Without the feature, the index is a set of directory records whose parent is directory 7. No inode with that number exists, so these entries never appear in a directory listing. Each entry's name contains most of the information:

```
0x<size>-0x<file id>:<uid>
```

For example, `0x16000-0x11:501` is a file with inode number 17 that occupies 90,112 bytes and belongs to user 501. In the value of the directory record:

- `file_id` is the inode number of the file
- `date_added` is the file's last access time, not the time at which it was marked
- `flags` holds the lower 16 bits of the purge flags in place of the usual directory entry type
- Extended field 2 (`DREC_EXT_TYPE_DIR_GEN_COUNT`) holds the generation count if the item is a directory

These records are ordered by a hash of the name, not by access time. They cannot store a start time, and compressed files cannot be marked.

### Purge Flags

{: style="margin-left: 0"}
Flag | Description
-----|------------
0x000000FF | The type of purgeable content. Values 1 to 12 are in use; APFS does not interpret them, but a purge can be limited to one type.
0x00000100 | Remove only the file's contents and leave a dataless file behind
0x00000200 | Low urgency: purge this file first. This is the default if no urgency is given.
0x00000400 | Medium urgency
0x00000800 | High urgency
0x00001000 | Ignore this record because the file has more than one hard link
0x00004000 | Other files share this file's data stream
0x00008000 | Highest urgency: purge this file last (Apple's name for this level is not known)
0x00080000 | The record has a start time (extended field 2)
0x00100000 | The file is compressed
0x00800000 | The file has an [attribution tag](/post/2026/12/22/APFS-Attribution-Tags)

The last three flags need expanded records. Older versions do not store `0x00800000`, even if the file has a tag; `apfs_fixup_flags` bit `0x4` in the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock) shows that existing records have been updated.

## Hard Links, Directories, and Clones

**Hard links.** Deleting one of several names would not free any space, so a file with more than one [hard link](/post/2026/06/05/APFS-Siblings) cannot be purged. It gets the `INODE_WANTS_TO_BE_PURGEABLE` flag (`0x00100000`), and its purge flags are kept in the `INO_EXT_TYPE_PURGEABLE_FLAGS` extended field (type 15) of the inode, combined with `0x10000`. Once only one link is left, the file becomes purgeable. The same flag is used for a new file that should become purgeable as soon as it is no longer in use. While it waits, it may still have a purgeable record with flag `0x1000`; older versions delete the record if a link is added to a file that was already purgeable.

**Directories.** A directory can be purgeable as a unit. Its record then describes the whole hierarchy, and extended field 1 holds the generation count from its directory statistics, so that APFS notices if anything below it has changed since. Separately, `INODE_PURGEABLE_MARK_CHILDREN` (`0x02000000`) on a directory makes regular files purgeable when they are created in it, moved into it, or cloned into it.

**Clones.** Purging a file whose data is shared with a clone frees little or nothing, so the record of the original gets flag `0x4000` when it is cloned. The clone itself is not purgeable. It gets the `INODE_HAS_SOURCE_PURGE_ID` flag (`0x04000000`) and the `INO_EXT_TYPE_SOURCE_PURGE_ID` extended field (type 18), which holds the `private_id` of the purgeable file that it was cloned from.

## When a File Stops Being Purgeable

Writing to a purgeable file or truncating it ends its purgeable state: the inode flag is cleared, the record is deleted, and the access time is set to the current time. Reading it, renaming it, moving it, or changing its permissions or extended attributes does not. The application that marked a file can also clear the mark.

## How Files Are Selected

A purge request usually names an urgency and an amount of space to free. The urgency decides which files qualify:

{: style="margin-left: 0"}
Request | Files that qualify
--------|-------------------
Low | Low urgency files that were not used for 14 days
Medium | Low and medium urgency files that were not used for 5 days
High | Low, medium, and high urgency files, regardless of age
_none_ | All purgeable files, regardless of age

Files that are marked only with the highest urgency (`0x8000`) do not qualify for any of the three named requests. (An earlier version of this post stated that a request with high urgency selects all purgeable files.)

If that does not free enough space, APFS repeats the search with shorter ages, and finally with none. It also shortens them while a purge is running if the volume gets closer to being full.

Only files that belong to the requesting user or to the unknown user (99) are considered. Files that are in use (open or mapped into memory) are skipped, as are files whose start time is still in the future. So are files whose access time in the inode differs from the one in the record, because they were used after the search. The remaining candidates are purged by size class, largest first.

## What a Purge Leaves Behind

**Ordinary files** are deleted like any other file. The directory entry and the purgeable record are removed, and the inode is moved to the volume's private directory until its extents have been freed. The deletion is reported to FSEvents.

**Files with flag `0x100`** become _dataless_. The directory entry and the inode number stay the same, but:

- The old data stream is moved to a temporary inode named `tmp-ino-purging-0x<id>`, which is then deleted
- The inode gets a new `private_id` and an empty data stream
- A `com.apple.decmpfs` attribute is added unless the file already has one. It holds the original logical size (see [Transparent Compression](/post/2026/06/08/APFS-DECMPFS))
- The BSD flags `UF_COMPRESSED` and `SF_DATALESS` are set
- The purgeable, clone, and sparse flags of the inode are cleared

An attribution tag stays in place, and so does a [speculative telemetry](/post/2026/06/12/APFS-Speculative-Telemetry) attribute, which then records how the contents were removed. When the file is opened later, the system asks the responsible file provider to download the contents again.

**Directories** that are made dataless are replaced: the new directory has the same name but a different inode number. Its `com.apple.decmpfs` attribute holds the former size and number of children.

## Offline Purges and Tombstones

APFS can also purge files on a volume that is not mounted. This is limited to volumes that have expanded records and that do not have the Data role. Files with flag `0x100` or a start time in the future are skipped.

An offline purge does as little work as possible. For each file, it replaces the purgeable record with a _tombstone_ and frees the file's extents, unless the data stream is shared. The inode and the directory entry stay where they are.

```cpp
typedef struct j_purgeable_tombstone_key {
    j_key_t hdr;       // 0x00
    uint32_t subtype;  // 0x08
    uint64_t file_id;  // 0x0C
} __attribute__((packed)) j_purgeable_tombstone_key_t; // 0x14

typedef struct j_purgeable_tombstone_val {
    uint64_t private_id; // 0x00
} __attribute__((packed)) j_purgeable_tombstone_val_t; // 0x08
```
- `hdr`: The record's header (object identifier 7, type `APFS_TYPE_EXPANDED`)
- `subtype`: 17
- `file_id`: The inode number of the purged file
- `private_id`: The identifier of its data stream

The volume also gets the `APFS_FS_PENDING_OFFLINE_PURGE_CLEANUP` flag (`0x400`). At the next mount, a background thread deletes the inode and directory entry of every file that has a tombstone, then the tombstones, and finally clears the flag.

## Forensic Considerations

- The index is a ready-made list of files that the system may delete at any time. On a live system, low disk space alone can trigger that, so acquire these files early and avoid filling the volume.
- A missing purgeable file does not imply that the user deleted it. Consider a purge as an alternative explanation.
- The access time in the record is the one in the inode, so it is not independent evidence. It is also not necessarily the last time that the file was read: unless a volume is mounted with `strictatime`, macOS skips some access time updates.
- The size, owner, and access time of files that no longer exist can sometimes be recovered from purgeable records in older checkpoints, snapshots, and unused B-Tree space. With the older format, the name of the directory record is easy to search for.
- `INO_EXT_TYPE_SOURCE_PURGE_ID` ties a clone to the purgeable file that it was made from, even after that file has been purged.
- A dataless file shows that the contents were not on the device at the time of acquisition. The directory entry, timestamps, original size, and attribution tag may still be present.
- If `APFS_FS_PENDING_OFFLINE_PURGE_CLEANUP` is set, look for tombstones. The files that they name still have an inode and a directory entry, but usually no extents. A tool that does not know about tombstones will show them as intact files without contents.

## Conclusion

Purgeable files let macOS trade local copies for free space without involving the user. For an examiner, the purgeable records explain why files disappear without anyone deleting them, and they help to distinguish the work of the system from the actions of a person. In the next post, we will look at attribution tags, which connect files to the programs that used them.
