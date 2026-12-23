---
layout: post
title: Transparent Compression (DECMPFS)
series: "APFS Internals"
series_part: 18
categories: [file-systems, apfs]
tags: [apfs, compression, decmpfs]
last_modified_at: 2026-12-22
---

APFS supports transparent file compression through the DECMPFS (Decompression File System) framework, shared with HFS+. Compressed files appear normal to applications but store their data in a compressed form on disk, significantly reducing space usage on system volumes. This post covers the on-disk format, compression types, and how to parse compressed files.

## Overview

A compressed file is identified by the `UF_COMPRESSED` BSD flag set in its [inode record](/post/2022/12/16/APFS-Inode-and-Directory-Records). When this flag is present, the file's actual data is stored in either an [extended attribute](/post/2022/12/19/APFS-Data-Streams) named `com.apple.decmpfs` (for small files) or in the file's resource fork (for larger files). The kernel transparently decompresses data on read, so applications never see the compressed form.

## The decmpfs_disk_header

The `com.apple.decmpfs` extended attribute begins with a fixed header:

```cpp
#define DECMPFS_MAGIC 0x636d7066 // 'cmpf'

typedef struct {
    uint32_t compression_magic;  // 0x00
    uint32_t compression_type;   // 0x04
    uint64_t uncompressed_size;  // 0x08
    uint8_t attr_bytes[];        // 0x10
} decmpfs_disk_header;
```
- `compression_magic`: Must equal `DECMPFS_MAGIC` (`0x636d7066`). All fields are little-endian. The literal `0x636d7066` spells `'cmpf'` as a big-endian integer, but stored little-endian it appears on disk as the byte sequence `66 70 6d 63` (`'f'`,`'p'`,`'m'`,`'c'`).
- `compression_type`: Identifies the compression algorithm and data location (see below)
- `uncompressed_size`: The original uncompressed file size in bytes (for `DATALESS_PKG_CMPFS_TYPE` this field is reinterpreted: the low 40 bits hold the package size and the upper bits hold a child-entry count)
- `attr_bytes`: Inline compressed data (for xattr-stored types), or empty for resource fork types

The maximum size of the entire `com.apple.decmpfs` extended attribute is 3802 bytes. If the compressed data exceeds this limit, it must be stored in the resource fork.

## Compression Types

{: style="margin-left: 0"}
Type | Algorithm | Location | Notes
-----|-----------|----------|------
1 | None | xattr | Small files stored uncompressed inline
3 | zlib | xattr | Small zlib-compressed files
4 | zlib | resource fork | Larger zlib-compressed files
5 | Dataless | none | Data supplied by the local document-versions daemon (`revisiond`); not a cloud placeholder
7 | LZVN | xattr | Fast LZ77 variant (macOS 10.9+)
8 | LZVN | resource fork | Larger LZVN files
9 | None | xattr | Uncompressed data stored inline after a `0xCC` marker byte
10 | None | resource fork | 64KB chunks, uncompressed
11 | LZFSE | xattr | High-efficiency entropy-coded (macOS 10.11+)
12 | LZFSE | resource fork | Larger LZFSE files
13 | LZBITMAP | xattr | Block bitmap compression
14 | LZBITMAP | resource fork | Larger LZBITMAP files
15 | LZ4 | xattr | Small LZ4-compressed files (supported by macOS 27.2, but not by macOS 15.7)
16 | LZ4 | resource fork | Larger LZ4 files (supported by macOS 27.2, but not by macOS 15.7)

Apart from types 1 and 5, odd-numbered types (3, 7, 9, 11, 13, 15) store data inline in the extended attribute, and even-numbered types (4, 8, 10, 12, 14, 16) store data in the resource fork.

### Dataless Files

Special compression types represent files whose content is not stored locally:

```cpp
#define DATALESS_CMPFS_TYPE     0x80000001
#define DATALESS_PKG_CMPFS_TYPE 0x80000002
```

These are placeholders for iCloud-synced or network-mounted content. The metadata (size, permissions) exists locally, but the data is fetched on demand.

Directories can be dataless too. For a dataless directory, `uncompressed_size` holds the number of entries instead of a size. For `DATALESS_PKG_CMPFS_TYPE`, a directory that is presented as a single package, the low 40 bits hold the total size and the upper 24 bits hold the number of entries.

## Parsing a Compressed File

1. Check the `UF_COMPRESSED` flag (bit 5 of `bsd_flags` in `j_inode_val_t`).
2. Read the `com.apple.decmpfs` extended attribute from the File System Tree.
3. Verify `compression_magic` equals `DECMPFS_MAGIC`.
4. Read `compression_type` to determine the algorithm and data location.
5. Locate the compressed data:
   - **Inline (types 1, 3, 7, 9, 11, 13, 15):** Data follows the header in `attr_bytes`. For every type but 1 it is a single chunk and may begin with a stored-chunk marker (see below).
   - **Resource fork (types 4, 8, 10, 12, 14, 16):** Data is in the `com.apple.ResourceFork` extended attribute.
6. Decompress using the appropriate algorithm.

## Resource Fork Chunking

Resource fork compression types split data into 65,536-byte (64 KB) chunks, each compressed independently. The number of chunks is `ceil(uncompressed_size / 65536)`. Two chunking schemes exist, selected by `compression_type` alone (not by any field in the resource fork):

### Fixed-offset scheme (Type 4, zlib)

The resource fork begins with a 256-byte classic HFS+ resource-fork header whose big-endian `data_offset` equals `0x100`. At `0x100` a big-endian `uint32_t` gives the length of the resource data that follows. At fixed resource-fork offset `0x104` a little-endian `uint32_t` chunk count is stored, and at `0x108` a chunk table follows (`struct decmpfs_rsrc_chunk_table_fixed`): one 8-byte entry per chunk, each a `[offset, length]` pair of little-endian `uint32_t`s. Each chunk's `offset` is relative to `0x104`, so chunk `i`'s compressed bytes start at resource-fork byte `0x104 + offset[i]` and run for `length[i]` bytes. The resource fork ends with a constant 50-byte HFS+ resource-map trailer.

### Absolute-offset scheme (Types 8, 10, 12, 14, 16)

There is no resource-fork header, no stored chunk count, and no `cmpf` resource map. At resource-fork byte `0`, an array of `num_chunks + 1` little-endian 4-byte absolute offsets begins (`struct decmpfs_rsrc_chunk_table_abs`), where `num_chunks = ceil(uncompressed_size / 65536)`. Read `offsets[i]` at byte `4 * i`. Chunk `i` spans `[offsets[i], offsets[i+1])`, so its compressed length is `offsets[i+1] - offsets[i]`. The final entry `offsets[num_chunks]` equals the total resource-fork size.

### Stored chunks

A chunk that would not shrink under compression is stored uncompressed, flagged by a marker as its first byte. This applies to both resource fork schemes and to the single chunk of an inline type. When a chunk's first byte equals the algorithm's marker, skip that byte and copy the remaining `length - 1` bytes verbatim; otherwise decompress with the type's algorithm. The markers are zlib/LZFSE/LZBITMAP/LZ4 = `0xFF`, LZVN = `0x06`, and none (types 9 and 10) = `0xCC`. Chunks of types 9 and 10 always begin with the marker.

## Interaction with APFS

By default, the kernel hides the extended attributes that hold compression data from userland:
- `com.apple.decmpfs` is hidden on compressed files, and on [purgeable files](/post/2026/12/22/APFS-Purgeable-Files) even when they are not compressed
- `com.apple.ResourceFork` is hidden on compressed files

Tools that parse raw APFS structures always see these attributes. Tools that go through the VFS layer see them only if they pass the `XATTR_SHOWCOMPRESSION` option to `getxattr` and `listxattr`. The `INODE_HAS_UNCOMPRESSED_SIZE` flag (0x40000) in `internal_flags` indicates the inode's `uncompressed_size` field is valid.

On [sealed volumes](/post/2022/12/20/APFS-Sealed-Volumes), compressed data integrity is verified through the sealed volume's hash tree. The `apfs_verify_uncompressed_data` function checks decompressed blocks against expected hashes.

## Forensic Considerations

- Transparent compression is extremely common on macOS system volumes. Most files in `/System` and `/usr` are compressed.
- The size reported to applications is the _uncompressed_ size. It is stored in the decmpfs header and, when `INODE_HAS_UNCOMPRESSED_SIZE` is set, in the inode's fixed `uncompressed_size` field. The _compressed_ size has to be taken from the resource fork's data stream or from the length of the `com.apple.decmpfs` attribute; do not expect the inode's own data stream field to describe the content.
- Tools that read raw disk data must handle decompression to access file contents.
- The compression type indicates the earliest macOS version that could have created the file: LZVN (10.9+), LZFSE (10.11+), LZBITMAP (macOS 11+).
- Dataless files (types 0x80000001, 0x80000002) indicate cloud-synced content whose data was never stored locally or has been evicted.

## Conclusion

DECMPFS provides transparent, per-file compression that is deeply integrated into APFS through extended attributes and resource forks. Understanding the compression types and chunking schemes is essential for any tool that needs to access file contents on APFS volumes, particularly system volumes where compression is the default.
