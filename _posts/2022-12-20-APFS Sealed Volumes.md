---
layout: post
title: Sealed Volumes
series: "APFS Internals"
series_part: 21
categories: [file-systems, apfs]
tags: [apfs, sealed-volumes, integrity]
last_modified_at: 2026-12-22
---

With the release of macOS 11, Apple added a security feature to APFS called _sealed volumes_.  Sealed volumes can be used to cryptographically verify the contents of the read-only _system_ volume as an additional layer of protection against rootkits and other malware that may attempt to replace critical components of the operating system.  Sealed volumes have subtle differences from some of the properties of file systems that we've discussed so far.

## Identifying a Sealed Volume

Sealed volumes can be identified by checking for the `APFS_INCOMPAT_SEALED_VOLUME` flag in the `apfs_incompatible_features` field of their [_Volume Superblock_](/post/2022/12/13/APFS-Volume-Superblock).  In addition, the `apfs_integrity_meta_oid` and `apfs_fext_tree_oid` fields must have non-zero values.

An _Integrity Metadata Object_ stores information about the sealed volume.  This is a virtual object that is owned by the volume's [_Object Map_](/post/2022/12/12/APFS-OMAP) and whose _object identifier_ can be found in the `apfs_integrity_meta_oid` field of the Volume Superblock.  On disk, it is stored as an `integrity_meta_phys_t` structure.

```cpp
typedef struct integrity_meta_phys {
    obj_phys_t im_o;               // 0x00
    uint32_t im_version;           // 0x20
    uint32_t im_flags;             // 0x24
    apfs_hash_type_t im_hash_type; // 0x28
    uint32_t im_root_hash_offset;  // 0x2C
    xid_t im_broken_xid;           // 0x30
    uint64_t im_reserved[9];       // 0x38
} integrity_meta_phys_t;           // 0x80
```
- `im_o`: The object's header
- `im_version`: The version of the data structure
- `im_flags`: The configuration flags
- `im_hash_type`: The hash algorithm that is used
- `im_root_hash_offset`: The offset (in bytes) of the root hash relative to the start of the object
- `im_broken_xid`: The identifier of the transaction that broke the seal (zero if the seal is intact; _only in version 2 or above_)
- `im_reserved`: _reserved_ (_only in version 2 or above_)

#### Integrity Metadata Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
APFS_SEAL_BROKEN | 0x00000001 | The seal is broken because the volume was mounted read-write after being sealed (see [below](#seal-breaking))

#### Hash Types

{: style="margin-left: 0"}
Name | Value | Digest Size | Description
-----|-------|-------------|------------
APFS_HASH_INVALID | 0 | n/a | An invalid hash algorithm
APFS_HASH_SHA256 | 0x1 | 32 bytes | SHA-256 (default)
APFS_HASH_SHA512_256_DEPRECATED | 0x2 | 32 bytes | SHA-512/256 (deprecated; use type 0x5 instead)
APFS_HASH_SHA384 | 0x3 | 48 bytes | SHA-384
APFS_HASH_SHA512 | 0x4 | 64 bytes | SHA-512
APFS_HASH_SHA512_256 | 0x5 | 32 bytes | SHA-512/256 (replacement for deprecated type 0x2)
APFS_HASH_SHA3_256 | 0x6 | 32 bytes | SHA3-256
APFS_HASH_SHA3_384 | 0x7 | 48 bytes | SHA3-384
APFS_HASH_SHA3_512 | 0x8 | 64 bytes | SHA3-512

Hash type 0x2 (`SHA512_256`) is deprecated and rejected during validation. The validation check `(hash_type & 0xFD) != 0` rejects both type 0 (invalid) and type 2 (deprecated).

Only the low byte of `im_hash_type` selects the algorithm. Bits 8 and 9 select how data is fed to it: `0x100` divides the data into 4 KiB chunks and `0x200` into 16 KiB chunks. When one of these bits is set and the data is larger than a chunk, the hash is the digest of the concatenated digests of the chunks. This applies to B-Tree nodes and to file data.

## File System Tree

_Sealed Volumes_ verify integrity by hashing the contents of their [_File System Trees_](/post/2022/12/15/APFS-FSTrees).  This hashing necessitates some slight differences to the B-Tree. These modified B-Trees can be identified by the `BTREE_HASHED` and `BTREE_NOHEADER` flags being set in their [_B-Tree Info_](/post/2022/12/08/APFS-BTrees).

In standard B-Trees, _non-leaf nodes_ store the object identifier of their children in the value-half of their entries.  "Hashed" B-Trees instead use `btn_index_node_val_t` structures for this purpose, which store the cryptographic hash of the child node's contents along with its identifier.  Hashed nodes are also stored as _headerless_ objects, with their 32-byte header being zeroed out.

```cpp
#define BTREE_NODE_HASH_SIZE_MAX 64

typedef struct btn_index_node_val {
    oid_t binv_child_oid;                              // 0x00
    uint8_t binv_child_hash[BTREE_NODE_HASH_SIZE_MAX]; // 0x08
} btn_index_node_val_t;                                // up to 0x48
```
- `binv_child_oid`: The _object identifier_ of the child node, stored relative to the root node of the tree. Add the object identifier of the tree's root node (`apfs_root_tree_oid`) to this value to get the child's virtual object identifier, then resolve it through the volume's Object Map.
- `binv_child_hash`: The hash of the child node. Only as many bytes as the digest needs are stored on disk, so with SHA-256 the whole value is 40 (0x28) bytes long, not 0x48.

## Data Stream Extents

As we discussed in an earlier post, [_Data Streams_](/post/2022/12/19/APFS-Data-Streams) store their extents as _file system records_ in the File System Tree.  Sealed Volumes store extents in a separate _File Extent Tree_, whose _physical object identifier_ is stored in the `apfs_fext_tree_oid` of the Volume Superblock.

The key-half of the File Extent Tree entries are `fext_tree_key_t` structures and are sorted first by `private_id` and then by `logical_addr`.

```cpp
typedef struct fext_tree_key {
    uint64_t private_id;   // 0x00
    uint64_t logical_addr; // 0x08
} fext_tree_key_t;         // 0x10
```
- `private_id`: The identifier of the _data stream_ (for a file's contents, the inode's `private_id`), not the inode number
- `logical_addr`: The offset (in bytes) within the file's data for the data stored in this extent

The value-half takes the form of a `fext_tree_val_t` structure.  Its fields are interpreted in the same way as the `j_file_extent_val` fields.  There is no `crypto_id` because sealed system volumes are never encrypted.

```cpp
typedef struct fext_tree_val {
    uint64_t len_and_flags;  // 0x00
    uint64_t phys_block_num; // 0x08
} fext_tree_val_t;           // 0x10
```
- `len_and_flags`: A bit field that contains the length of the extent and its flags
- `phys_block_num`: The starting physical block address of the extent

## Root Hash Verification

At mount time, the sealed volume's integrity is verified by comparing the on-disk root hash against a known-good value supplied by the boot chain:

1. The system checks whether root hash authentication is required based on the volume role and system configuration.
2. If the seal is broken (`APFS_SEAL_BROKEN` is set in `im_flags`), the mount is rejected with `EAUTH` (error 80) when authentication is required.
3. The root hash payload is a 208-byte structure that begins with a version, a hash type, and a hash size, which must match those of the integrity metadata object. Three block-size-specific root hashes follow in 64-byte slots: 8 KiB blocks use offset +80, 16 KiB blocks use offset +144, and all other sizes (including 4 KiB) use offset +16.
4. The selected hash is compared against the on-disk root hash stored at `im_root_hash_offset` within the integrity metadata object. This offset must be at least 0x30 (48 bytes) and is typically set to 0x80 (128 bytes).
5. If the hashes match, the volume is verified. If they do not match and authentication is required, the mount fails with `EAUTH`; when the volume is needed to boot, the system restarts into recovery mode.

Because the hashed B-Tree functions as a Merkle tree, the root hash transitively verifies every node in the File System Tree. Modifying any leaf node changes its hash, which propagates up through every ancestor node to the root.

Each hash covers the complete node, including the zeroed header area, and the root hash is the hash of the root node itself. The File Extent Tree is not hashed. File contents are protected by the data hashes in the file info records described below, which are part of the hashed File System Tree: an altered extent mapping is detected because the data it leads to no longer matches.

## Seal Breaking

The seal is broken as soon as a sealed volume becomes writable: when it is mounted read-write, or when a read-only mount is upgraded to read-write. This happens in a transaction of its own, before anything else on the volume has been modified:

1. `APFS_SEAL_BROKEN` (bit 0) is set in `im_flags`.
2. If `im_version` is 2 or above, that transaction's identifier is stored in `im_broken_xid`.

A set flag therefore proves only that the volume was writable, not that its contents changed. With `im_version` 2, compare `im_broken_xid` with the transaction identifiers that the volume's Object Map records for the nodes of the File System Tree: only nodes with an equal or higher identifier were written after the seal was broken.

When the volume is unmounted, the seal is restored if `im_version` is 2 or above and the root node of the File System Tree has not been written since (its transaction identifier is less than `im_broken_xid`). In that case `APFS_SEAL_BROKEN` is cleared and `im_broken_xid` is zeroed.

## File Info Records

_File info records_ (type `APFS_TYPE_FILE_INFO`) store hashes of file data and attribution tags. On sealed volumes the data hashes extend the protection of the hashed File System Tree to file contents, which live outside of the tree. [Attribution tags](/post/2026/12/22/APFS-Attribution-Tags) are not specific to sealed volumes; they are found on User, Data, and Enterprise volumes.

```cpp
typedef struct j_file_info_key {
    j_key_t hdr;           // 0x00
    uint64_t info_and_lba; // 0x08
} j_file_info_key_t;       // 0x10
```
- `hdr`: The record's header (type `APFS_TYPE_FILE_INFO`). For data hashes, the object identifier is the identifier of the _data stream_ (the inode's `private_id`, or the resource fork's stream identifier for a compressed file), not the inode number. For attribution tags it is always 9.
- `info_and_lba`: The record type (upper 8 bits) and a type-specific value (lower 56 bits). For data hashes, the value is the logical offset (in bytes) of the hashed segment within the data stream. For attribution tags, it is the hash that identifies the tag.

Two record types exist:

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
APFS_FILE_INFO_DATA_HASH | 1 | A hash of a segment of a file's data
APFS_FILE_INFO_ATTRIBUTION_TAG | 2 | A code-signing attribution tag

Data hash values store the hash of a segment of file data:

```cpp
typedef struct j_file_data_hash_val {
    uint16_t hashed_len; // 0x00
    uint8_t hash_size;   // 0x02
    uint8_t hash[];      // 0x03
} j_file_data_hash_val_t;
```
- `hashed_len`: The length of the hashed data segment, in blocks
- `hash_size`: The length of the hash in bytes (must match the digest size for `im_hash_type`)
- `hash`: The hash data

Attribution tag values keep a running total for all files that were attributed to the same code-signing identity:

```cpp
typedef struct j_file_attribution_tag_val {
    uint64_t refcnt;          // 0x00
    uint64_t physical_size;   // 0x08
    uint64_t full_clone_size; // 0x10
    uint16_t flags;           // 0x18
    uint8_t xfields[];        // 0x1A
} j_file_attribution_tag_val_t;
```
- `refcnt`: The number of files that carry this tag
- `physical_size`: The total physical size of those files in bytes
- `full_clone_size`: The part of that size that belongs to full clones
- `flags`: Record flags
- `xfields`: Extended fields. Type 1 is the signing identifier as a string.

## Conclusion

Sealed Volumes in APFS provide an extra layer of security by allowing macOS to verify its system volume cryptographically. The Merkle-tree-like hashed B-Tree structure, combined with root hash verification at mount time and per-extent data hashes, ensures that any modification to the system volume is detectable. Understanding seal breaking, hash verification, and the additional file info records is essential for analyzing sealed system volumes. In the next post, we will look at [Volume Grafting](/post/2026/06/11/APFS-Grafting), which allows Apple to deliver security updates without modifying the sealed system volume.

