---
layout: post
title: Snapshot Delta Streams
series: "APFS Internals"
series_part: 31
categories: [file-systems, apfs]
tags: [apfs, snapshots, replication, asr]
---

APFS can copy a snapshot from one volume to another without copying blocks one by one. The driver turns the snapshot, or the difference between two snapshots, into a stream of operations, and a second volume is rebuilt by carrying them out. Apple's `asr` tool uses this to restore volumes. This post describes the format of the stream, what it contains and leaves out, and how a restored volume can be recognized.

## Overview

A stream describes one snapshot, called the _target_. There are two kinds:

- A **full** stream describes the whole target snapshot and is restored onto an empty volume.
- A **delta** stream contains the changes from an older snapshot, the _base_, to the target. It can only be restored onto a volume that already has the base snapshot.

The source of the data can also be the current state of a volume that is not mounted, instead of a snapshot.

In `asr`, a full stream corresponds to the option `--toSnapshot`, and a delta stream to `--fromSnapshot` together with `--toSnapshot`. Its manual describes no way to save such a stream to a file (the multicast streams that it mentions are disk images), so you should not expect to find one on an ordinary system.

Apple does not document this format. This description is based on my analysis of the driver and the framework in macOS 27.3.1. I checked it against streams that the driver of macOS 15.7 created from small disk images: full streams of a live file system, of a snapshot, and of an encrypted volume, and a delta stream. I also restored a full and a delta stream, and the volume restored from the delta had the same contents as its source. Sealed volumes, volumes with per-file keys, and the doc_id operation were not part of these tests. The names of the structures and of their fields are my own.

## Stream Format

A stream is a sequence of operations with nothing between them. The first byte of each operation is its type. All values are little-endian and packed, without alignment.

{: style="margin-left: 0"}
Type | Name | Size in bytes | Description
-----|------|---------------|------------
0 | _none_ | 1 | Padding
1 | _ignore_ | Variable | Skipped by the reader. The driver never writes it.
2 | doc_id | 18 | Adds or removes a document identifier
3 | crypto_rewrap | 25 | Creates a crypto state that has the same key as another one
4 | crypto | 17 | Selects the crypto state for the data that follows
5 | begin | 1024 | Always the first operation
6 | end | 141 | Always the last operation
7 | insert | 5 + key + value | Adds or replaces a file system record
8 | delete | 3 + key | Removes a file system record
9 | write | 21 + data | Writes data to a data stream
10 | free | 25 | Removes a range from a data stream
11 | clone | 41 | Copies a range from another data stream. The driver never writes it.
12 | hole | 25 | Marks a range of a data stream as sparse
13 | node | 13 + block size | A node of a sealed volume's file system tree
14 | integrity | 5 + block size | The integrity metadata of a sealed volume

### The First Operation

```cpp
typedef struct delta_op_begin {
    uint8_t type;            // 0x000
    uint32_t magic;          // 0x001
    uint64_t flags;          // 0x005
    uint64_t stream_flags;   // 0x00D
    uint32_t block_size;     // 0x015
    uuid_t base_uuid;        // 0x019
    uuid_t target_uuid;      // 0x029
    char target_name[256];   // 0x039
    uint8_t reserved[267];   // 0x139
    delta_vol_info_t info;   // 0x244
} __attribute__((packed)) delta_op_begin_t; // 0x400
```
- `type`: 5
- `magic`: `0x3B7C312C`. A stream therefore starts with the bytes `05 2C 31 7C 3B`.
- `flags`: `0x1` if the source is a [sealed volume](/post/2022/12/20/APFS-Sealed-Volumes)
- `stream_flags`: See below
- `block_size`: The block size (always 4096)
- `base_uuid`: The UUID of the base snapshot, or zero for a full stream
- `target_uuid`: The UUID of the target snapshot
- `target_name`: The name of the target snapshot
- `info`: Information from the Volume Superblock of the source

If the source is a live file system, `target_uuid` is random and `target_name` is `live_` followed by that UUID.

{: style="margin-left: 0"}
Stream flag | Description
------------|------------
0x1 | The stream has no checksum
0x2 | Full stream (not set for sealed volumes)
0x4 | The source is a live file system
0x8 | Full stream of a volume with per-file keys

```cpp
typedef struct delta_vol_info {
    uint64_t features;                     // 0x000
    uint64_t readonly_compatible_features; // 0x008
    uint64_t incompatible_features;        // 0x010
    uint64_t fs_flags;                     // 0x018
    uint64_t num_files;                    // 0x020
    uint64_t num_directories;              // 0x028
    uint64_t num_symlinks;                 // 0x030
    uint64_t num_other_fsobjects;          // 0x038
    uuid_t vol_uuid;                       // 0x040
    uint8_t volname[256];                  // 0x050
    uint64_t next_obj_id;                  // 0x150
    uint64_t reserved1;                    // 0x158
    uint32_t next_doc_id;                  // 0x160
    uint64_t last_mod_time;                // 0x164
    uint64_t fs_reserve_block_count;       // 0x16C
    uint64_t fs_quota_block_count;         // 0x174
    uint16_t role;                         // 0x17C
    uint8_t reserved2[62];                 // 0x17E
} __attribute__((packed)) delta_vol_info_t; // 0x1BC
```

These fields have the same meaning as the fields of the same names in the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock). The UUID, role, reserve, and quota are taken from the current superblock, and everything else from the superblock of the snapshot. Three flags are removed from `incompatible_features`: `APFS_INCOMPAT_DATALESS_SNAPS`, `APFS_INCOMPAT_ENC_ROLLED`, and `APFS_INCOMPAT_PFK_UPGRADE_ROTATION`.

### Records

```cpp
typedef struct delta_op_insert {
    uint8_t type;            // 0x00
    uint16_t key_len;        // 0x01
    uint16_t val_len;        // 0x03
    uint8_t data[];          // 0x05
} __attribute__((packed)) delta_op_insert_t;

typedef struct delta_op_delete {
    uint8_t type;            // 0x00
    uint16_t key_len;        // 0x01
    uint8_t key[];           // 0x03
} __attribute__((packed)) delta_op_delete_t;
```

Keys and values have the same format as on disk. In an insert operation, the value directly follows the key. The following record types occur:

{: style="margin-left: 0"}
Type | Record
-----|-------
3 | [Inode](/post/2022/12/16/APFS-Inode-and-Directory-Records)
4 | Extended attribute
5 | [Sibling link](/post/2026/06/05/APFS-Siblings)
6 | [Data stream identifier](/post/2022/12/19/APFS-Data-Streams)
9 | Directory record
10 | Directory statistics
12 | Sibling map

File extents (type 8) are not copied as records because physical addresses have no meaning on another volume. They are replaced by the data operations. Crypto states (type 7) and expanded records (type 14) are left out.

File info records (type 13) are not supported either. On a volume that is not sealed, these are the records of [attribution tags](/post/2026/12/22/APFS-Attribution-Tags). From my analysis, the driver stops with an error if it has to copy one, so it should not be possible to turn a snapshot that contains attribution tags into a full stream. I did not test this.

### Data

```cpp
typedef struct delta_op_write {
    uint8_t type;            // 0x00
    uint64_t id;             // 0x01
    uint64_t logical_addr;   // 0x09
    uint32_t len;            // 0x11
    uint8_t data[];          // 0x15
} __attribute__((packed)) delta_op_write_t;

// Used by free and hole
typedef struct delta_op_free {
    uint8_t type;            // 0x00
    uint64_t id;             // 0x01
    uint64_t logical_addr;   // 0x09
    uint64_t len;            // 0x11
} __attribute__((packed)) delta_op_free_t; // 0x19
```
- `id`: The identifier of the data stream (for the contents of a file, the inode's `private_id`)
- `logical_addr`: The offset in the data stream, in bytes
- `len`: The number of bytes. For the free and hole operations, it is a multiple of 4096. A write operation contains at most 1 MiB.

Data is copied in whole blocks. The end of the last block of a file, after the file's logical size, is therefore part of the stream.

An encrypted volume with the `APFS_INCOMPAT_SECONDARY_FSROOT` flag stores its file extents in a second tree, which the driver does not read here. The stream of such a volume should therefore contain the names and inodes but no file data. I did not test this either.

### Other Operations

```cpp
typedef struct delta_op_doc_id {
    uint8_t type;            // 0x00
    uint32_t size;           // 0x01
    uint8_t subtype;         // 0x05
    uint32_t doc_id;         // 0x06
    uint64_t obj_id;         // 0x0A
} __attribute__((packed)) delta_op_doc_id_t; // 0x12

typedef struct delta_op_crypto_rewrap {
    uint8_t type;              // 0x00
    uint32_t size;             // 0x01
    uint64_t src_id;           // 0x05
    uint64_t dst_id;           // 0x0D
    uint32_t protection_class; // 0x15
} __attribute__((packed)) delta_op_crypto_rewrap_t; // 0x19

typedef struct delta_op_crypto {
    uint8_t type;              // 0x00
    uint32_t size;             // 0x01
    uint64_t crypto_id;        // 0x05
    uint32_t protection_class; // 0x0D
} __attribute__((packed)) delta_op_crypto_t; // 0x11

typedef struct delta_op_node {
    uint8_t type;            // 0x00
    uint64_t index;          // 0x01
    uint32_t len;            // 0x09
    uint8_t data[];          // 0x0D
} __attribute__((packed)) delta_op_node_t;

typedef struct delta_op_integrity {
    uint8_t type;            // 0x00
    uint32_t len;            // 0x01
    uint8_t data[];          // 0x05
} __attribute__((packed)) delta_op_integrity_t;
```
- `size`: The size of the whole operation. The operation with type 1 starts with the same two fields.
- `subtype`: 0 to add the document identifier, 1 to remove it
- `obj_id`: The inode number that the document identifier belongs to, or 0 if the identifier is removed
- `crypto_id`, `src_id`, `dst_id`: Identifiers of [crypto states](/post/2022/12/22/APFS-Wrapped-Keys)
- `index`: The number of the node, starting at 0

### The Last Operation

```cpp
typedef struct delta_op_end {
    uint8_t type;            // 0x00
    uint8_t reserved[128];   // 0x01
    uint64_t len;            // 0x81
    uint32_t crc;            // 0x89
} __attribute__((packed)) delta_op_end_t; // 0x8D
```
- `type`: 6
- `len`: The length of the stream, including this operation
- `crc`: The CRC-32C of all bytes before this field, or 0 if the stream has no checksum

The CRC uses the common parameters (initial value `0xFFFFFFFF`, result inverted). Zero bytes may follow the last operation.

## Creating a Stream

For a volume that is not sealed, the operations have the following order:

1. The begin operation
2. For a full stream of a volume with per-file keys, crypto and crypto_rewrap operations for all crypto states
3. The file system records in the order of their keys, mixed with the data of the files
4. The document identifiers (those of a live file system are left out)
5. The end operation

For a delta stream, the driver walks the file system trees of both snapshots side by side. Records that exist only in the target or that have a different value become insert operations with the target's version. Records that exist only in the base become delete operations. When the first different file extent of a data stream is found, the driver compares all extents of that data stream. Two ranges are the same if they are stored in the same physical block. The contents are not compared, so a file that was overwritten with identical data is sent again.

Files that share a data stream are sent once. A clone that has its own data stream is sent completely, even if all of its blocks are shared with the original.

A sealed volume can only be sent as a full stream, and only if its seal is not broken. Its stream contains the integrity metadata, the nodes of the file system tree, and the file data, instead of single records.

## Encryption

File data is read through the encryption keys of the source, so the volume has to be unlocked. **The stream itself contains the decrypted data**, even if the source and the destination are encrypted. It contains no keys, only the identifiers and protection classes of crypto states.

On volumes with per-file keys, files in protection class F are a special case. Their keys are never stored, and the driver sends zeros instead of their contents.

The destination encrypts the data with its own keys. The restored inodes are changed to match: on a volume that is not encrypted, `default_crypto_id` is set to 0, and on a volume with a single key, to the value that stands for the volume key.

## Restoring a Stream

**Full streams** are restored onto an empty volume. The driver sets `APFS_INCOMPAT_INCOMPLETE_RESTORE` (`0x10`) before it carries out the operations, and a volume with this flag cannot be mounted. If the restore is cut short, for example by a loss of power, the flag stays set, and the driver deletes the volume the next time that it opens the container for writing. This is based on my analysis of the driver. I could not confirm it, because the flag does not reach the disk right away: in a test, it was still missing after 280 MiB had been restored.

**Delta streams** need the base snapshot, which is identified by its UUID. The driver first reverts the volume to the base snapshot, which discards everything that was changed since. The fields `apfs_revert_to_xid` and `apfs_revert_to_sblock_oid` keep pointing to the base until the end. If the restore is cut short, the next read-write mount should [revert the volume to the base](/post/2022/12/28/APFS-Snapshot-Metadata).

In the last step, the following values are copied from the stream to the Volume Superblock of the destination: the numbers of files, directories, symbolic links, and other objects, the volume name, the role, the next object and document identifiers, and some feature flags. The volume's UUID, reserve, and quota are not copied. `apfs_last_mod_time` is not preserved either: after a restore, it contains the time of the restore. The driver then normally creates a snapshot with the name and the UUID from the stream, and clears the flags and fields described above.

## Forensic Considerations

- **A restored volume looks older than it is.** Inode numbers, file timestamps, extended attributes, and the volume name come from the source. The volume UUID, the time of the last modification of the volume, and the creation and modification history in the superblock (`apfs_formatted_by`, `apfs_modified_by`) belong to the destination.
- The snapshot that is created at the end of a restore keeps the UUID of the original. Two volumes that have a snapshot with the same UUID are related: one was restored from the other, or both from the same source. The `create_time` of the snapshot is the time of the restore on the destination, not the time at which the original was made.
- A restore transfers only what the snapshot contains. Older snapshots, deleted files, and unallocated space of the source are not included. If they matter, acquire the source.
- Expanded records are not part of a stream. If the source uses them, its clone mappings, expanded directory statistics, [purgeable records](/post/2026/12/22/APFS-Purgeable-Files), and tombstones do not reach the destination. Neither does its [clonegroup tree](/post/2026/06/09/APFS-Clonegroups), for which there is no operation. Volumes without expanded records store the purgeable records as directory records, which are copied.
- A volume with `APFS_INCOMPAT_INCOMPLETE_RESTORE` is the result of a full restore that was cut short. It can still contain a large part of the source's files. **Do not let macOS open the container for writing.** Mounting another volume of the same container read-write should be enough for the driver to delete the incomplete one. Work on a read-only copy.
- If you find a stream, for example in captured network traffic or in memory, treat it like an unencrypted image. File contents and names are readable without a key. The delete operations of a delta stream also contain the names of files that were removed between the two snapshots.
- The bytes `05 2C 31 7C 3B` are a useful signature for carving. The checksum in the last operation shows whether a stream is complete.

## Conclusion

A snapshot delta stream is a portable description of a volume at one point in time. It drops everything that depends on the physical layout of the source and keeps the identifiers that tie the copy to the original. These identifiers make it possible to recognize restored volumes and to find out where they came from.
