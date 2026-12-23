---
layout: post
title: Snapshot Metadata
series: "APFS Internals"
series_part: 24
categories: [file-systems, apfs]
tags: [apfs, snapshots]
last_modified_at: 2026-12-22
---

Earlier in this series, we covered how [_Object Maps_](/post/2022/12/12/APFS-OMAP) facilitate the implementation of point-in-time _Snapshots_ of APFS file systems by preserving [_File System Tree Nodes_](/post/2022/12/15/APFS-FSTrees) from earlier transactions. In that discussion, I outlined the on-disk structure of the _Object Map Snapshot Tree_ and how it can be used to enumerate the transaction identifiers of each Volume Snapshot. Today, we will briefly discuss two other sources of information that store additional metadata about each Snapshot.

## Snapshot Metadata Tree

The _Snapshot Metadata Tree_ is a [B-Tree](/post/2022/12/08/APFS-BTrees) whose physical address can be located by reading the `apfs_snap_meta_tree_oid` field of the [_Volume Superblock_](/post/2022/12/13/APFS-Volume-Superblock).  It stores two types of objects, structured as [_File System Records_](/post/2022/12/15/APFS-FSTrees).

### Snapshot Metadata Records

_Snapshot Metadata Records_ store the bulk of metadata about Volume Snapshots.  The key-half is a `j_snap_metadata_key` structure with an encoded type of `APFS_TYPE_SNAP_METADATA`.

```cpp
typedef struct j_snap_metadata_key {
  j_key_t hdr;           // 0x00
} j_snap_metadata_key_t; // 0x08
```
- `hdr`: The record's header.  The object identifier in the header is the snapshot's transaction identifier. 

The value-half of the record is a `j_snap_metadata_val_t` structure and is immediately followed by the UTF-8 encoded name of the snapshot.

```cpp
typedef struct j_snap_metadata_val {
  oid_t extentref_tree_oid;       // 0x00
  oid_t sblock_oid;               // 0x08
  uint64_t create_time;           // 0x10
  uint64_t change_time;           // 0x18
  uint64_t inum;                  // 0x20
  uint32_t extentref_tree_type;   // 0x28
  uint32_t flags;                 // 0x2C
  uint16_t name_len;              // 0x30
  uint8_t name[0];                // 0x32
} j_snap_metadata_val_t;
```
- `extentref_tree_oid`: The _physical object identifier_ of the B-Tree that stores extent references for the snapshot.
- `sblock_oid`: The _physical object identifier_ of a backup of the snapshot's Volume Superblock
- `create_time`: The time when the snapshot was created
- `change_time`: The time that this snapshot was last modified
- `inum`: The inode number that is reported for the snapshot when snapshots are listed. It is allocated from the volume's `apfs_next_obj_id` when the snapshot is created, and no inode record exists for it. File system objects with a lower identifier were created before the snapshot
- `extentref_tree_type`: The type of the _Extent Reference Tree_
- `flags`: A bit field that contains additional information about a snapshot metadata record
- `name_len`: The length of the null-terminated name that follows this structure, in bytes (including the null terminator)

The backup superblock is not a complete copy. Its `apfs_omap_oid`, `apfs_extentref_tree_oid`, `apfs_snap_meta_tree_oid`, `apfs_revert_to_xid`, and `apfs_revert_to_sblock_oid` fields are set to zero. To read the file system of a snapshot, use the Object Map of the live Volume Superblock and ignore mappings that are newer than the snapshot. The snapshot's Extent Reference Tree is found through its metadata record.

#### Snapshot Metadata Record Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
SNAP_META_PENDING_DATALESS | 0x00000001 | The snapshot is waiting to be made _dataless_. The flag is cleared when that work finishes; a snapshot that is already dataless is identified by an `extentref_tree_oid` of zero
SNAP_META_MERGE_IN_PROGRESS | 0x00000002 | The extents of an older snapshot that is being deleted or made dataless are being merged with this snapshot's

### Snapshot Name Records

_Snapshot Name Records_ are used to map snapshot names to their _transaction identifiers_.  The key-half of the record is a `j_snap_name_key_t` structure with an encoded type of `APFS_TYPE_SNAP_NAME`.  It is followed by the UTF-8 encoded name of the snapshot.

```cpp
typedef struct j_snap_name_key {
  j_key_t hdr;        // 0x00
  uint16_t name_len;  // 0x08
  uint8_t name[0];    // 0x0A
} j_snap_name_key_t;
```
- `hdr`: The record's header.  The object identifier is always the largest 60-bit value, `0x0FFFFFFFFFFFFFFF`. With the type in the upper four bits, the raw `obj_id_and_type` field is `0xBFFFFFFFFFFFFFFF`.
- `name_len`: The length of the null-terminated name, in bytes (including the null terminator)
- `name`: The start of the UTF-8 encoded name

The value-half is a `j_snap_name_val_t` structure.

```cpp
typedef struct j_snap_name_val {
  xid_t snap_xid;    // 0x00
} j_snap_name_val_t; // 0x08
```
- `snap_xid`: The _transaction identifier_ of the snapshot

## Snapshot Extended Metadata Object

Snapshots can have a _virtual_ _Snapshot Extended Metadata Object_ in the volume's _Object Map_. Current versions of APFS create one for each new snapshot, but it can be missing for older ones. The _virtual object identifier_ of this object is stored in the `apfs_snap_meta_ext_oid` field of the Volume Superblock. There are multiple versions of this object whose _transaction identifiers_ correspond to each snapshot.

```cpp
typedef struct snap_meta_ext_obj_phys {
  obj_phys_t smeop_o;        // 0x00
  snap_meta_ext_t smeop_sme; // 0x20
} snap_meta_ext_obj_phys_t;  // 0x48
```
- `smeop_o`: The object's header
- `smeop_sme`: The snapshot's extended metadata

```cpp
typedef struct snap_meta_ext {
  uint32_t sme_version; // 0x00
  uint32_t sme_flags;   // 0x04
  xid_t sme_snap_xid;   // 0x08
  uuid_t sme_uuid;      // 0x10
  uint64_t sme_token;   // 0x20
} snap_meta_ext_t;      // 0x28
```
- `sme_version`: The version of this structure (currently 1)
- `sme_flags`: A bitfield of flags (none are currently defined)
- `sme_snap_xid`: The transaction identifier of the snapshot
- `sme_uuid`: The unique identifier of the snapshot. When extended metadata does not yet exist, the implementation synthesizes a default UUID by XOR-ing the first eight bytes of the volume's UUID with the snapshot's transaction identifier.
- `sme_token`: An opaque token (_reserved_)

## Snapshot Deletion

Deleting a snapshot is a multi-step background process that merges physical extent records into a neighboring tree before removing the metadata:

1. The snapshot is renamed to `com.apple.apfs.purgatory.<xid>` (where `<xid>` is the transaction identifier in lowercase hexadecimal) and a background _purgatory cleaner_ thread is woken. The thread processes pending snapshots from newest to oldest.

2. The purgatory cleaner locates the next newer snapshot that still has an _Extent Reference Tree_ (dataless snapshots are skipped). If there is none, the live volume's tree is used.

3. The two trees are merged in batches of up to 2048 blocks per transaction; an extent that does not fit in a batch is split. If there isn't enough free space for a full batch, the batch size is halved until it succeeds. Extents whose combined reference count drops to zero are freed. The thread yields between batches to allow other work to proceed.

4. The key counts of the two trees decide the merge direction. If the next snapshot's tree has at least as many keys, the deleted snapshot's tree is merged into it (forward merge). Otherwise, the next snapshot's tree is merged into the deleted snapshot's tree (backward merge), and the next snapshot takes over the result. Merges with the live volume always go into the live volume's tree.

5. After the merge completes, the emptied tree, the snapshot's backup superblock, its metadata and name records, and the [Object Map snapshot entry](/post/2022/12/12/APFS-OMAP) are deleted.

Renaming a snapshot updates its `change_time`, so the `change_time` of a snapshot with a purgatory name is the time that it was deleted. The one exception is a snapshot that has a metadata record but no entry in the Object Map's snapshot tree. Such a snapshot is treated as orphaned and is moved to the purgatory the next time the volume is mounted read-write.

While the merge is running, `SNAP_META_MERGE_IN_PROGRESS` is set on the next snapshot's metadata record, not on the record of the snapshot being deleted. It keeps the next snapshot from being deleted before the merge is finished, and it is not used when merging into the live volume. If the merge is interrupted by a crash, the purgatory name is what causes it to resume: the cleaner looks for these names after the volume is mounted again. Invalid entries (such as a zero physical block or an address beyond the end of the container) are logged and skipped rather than failing the entire merge.

## Snapshot Revert

Reverting a volume to a snapshot replaces the live file system state with the snapshot's state. A revert is requested first and carried out later:

1. The request only records the target in the Volume Superblock: `apfs_revert_to_xid` is set to the snapshot's transaction identifier and `apfs_revert_to_sblock_oid` to the address of its backup superblock. If these fields are nonzero, the revert has not happened yet, and the live file system on disk is still in its newer state.

2. The next time the volume is mounted read-write (or when a read-only mount that was made after the request is upgraded to read-write), the revert is performed in a single transaction:
   - Every snapshot newer than the target is removed: the extents allocated for it are freed, and its backup superblock, metadata record, and name record are deleted.
   - The extents allocated since the last snapshot are freed, and the live volume starts over with an empty Extent Reference Tree.
   - Selected fields of the snapshot's superblock are copied into the current one: the file, directory, symbolic link, and other object counts, `apfs_last_mod_time`, `apfs_unmount_time`, the document identifier index and fixup fields, and the incompatible feature flags. For sealed volumes, the root tree and integrity metadata object identifiers are copied too, and the File Extent Tree is replaced with a new copy of the snapshot's. The snapshot count is reduced by the number of removed snapshots, and the two revert fields are set to zero. Most other fields, such as the volume name and `apfs_next_obj_id`, keep their current values.
   - The [Object Map is reverted](/post/2022/12/12/APFS-OMAP), which sets `om_pending_revert_min` and `om_pending_revert_max` to hide all entries from the reverted range.

3. The Reaper removes the hidden object map entries, and the mount waits for it to finish. If the system crashes before then, the pending revert range stays in the object map, and lookups must continue to honor it.

If the volume is mounted read-only while a revert is pending, nothing is changed on disk. The implementation presents the snapshot's state instead of the live state.

## Dataless Snapshots

A _dataless_ snapshot has had its physical extent data removed but retains its metadata and Volume Superblock backup. This preserves the snapshot timeline (for audit and restoration purposes) without consuming space for extent data.

Making a snapshot dataless follows the same merge path as full deletion, except that metadata and name records are preserved afterward. The `SNAP_META_PENDING_DATALESS` flag is set, the purgatory cleaner merges the extentref tree into the adjacent snapshot, and upon completion `extentref_tree_oid` is set to zero and the flag is cleared.

Constraints on making a snapshot dataless:
- The volume must not be sealed (`APFS_INCOMPAT_SEALED_VOLUME` must not be set in the snapshot's superblock)
- The live file system must not contain copy-on-write exempt files
- The snapshot must not be currently mounted

`APFS_INCOMPAT_DATALESS_SNAPS` is set in the Volume Superblock when the first request is made. A volume can't be reverted to a dataless snapshot. The file system tree of a dataless snapshot can still be read, but blocks that its file extents point to may have been freed and reused, so file contents recovered through it can't be trusted.

## Conclusion

Snapshot metadata in APFS is distributed across multiple structures: the Snapshot Metadata Tree stores per-snapshot records and name mappings, the Snapshot Extended Metadata Object provides UUIDs and versioning, and the Extent Reference Trees track which physical extents each snapshot owns. Deletion and revert are multi-phase processes that leverage the Reaper and the Object Map's revert mechanism to maintain consistency across transactions.
