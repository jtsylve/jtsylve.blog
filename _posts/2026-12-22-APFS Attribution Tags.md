---
layout: post
title: File Attribution Tags
series: "APFS Internals"
series_part: 29
categories: [file-systems, apfs]
tags: [apfs, attribution, code-signing]
---

Which program is responsible for a file? File systems traditionally record a file's owner but not the application that used it. On volumes where _attribution tags_ are enabled, APFS stores the code-signing identifier of a program with the files that it touches. The system uses the tags to add up how much space each application occupies. This post covers where the tags are stored, when they are set, and what they do and do not prove.

## Overview

A tag consists of two parts:

1. An extended field in the file's [inode](/post/2022/12/16/APFS-Inode-and-Directory-Records), which holds a 53-bit hash of the program's identifier
2. One record per identifier in the [File System Tree](/post/2022/12/15/APFS-FSTrees), which holds the identifier as text, the number of files that carry the tag, and their total size

Both parts are needed: the inode does not contain the name of the program, and the record does not list its files.

## Is Tagging Enabled?

Two bits in the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock) control the feature:

{: style="margin-left: 0"}
Field | Name | Value | Description
------|------|-------|------------
`apfs_readonly_compatible_features` | APFS_ROCOMPAT_ATTRIBUTION_TAGS | 0x08 | The volume supports attribution tags
`apfs_fs_flags` | APFS_FS_ATTRIBUTION_TAGS_ENABLED | 0x800 | Files are currently being tagged

Support is chosen when the volume is created. Tagging can then be turned on and off, but only on volumes with the User, Data, or Enterprise role. If it is turned off, existing tags stay in place and their totals are still maintained, so look for tags even if the second bit is not set.

## The Tag in the Inode

A tagged inode has the `INODE_HAS_ATTRIBUTION_TAG` flag (`0x10000000`) in its `internal_flags` and the `INO_EXT_TYPE_ATTRIBUTION_TAG_HASH` extended field (type 19), a `uint64_t`.

The hash is calculated as follows:

1. Take the program's identifier without a terminating null byte.
2. Calculate its SHA-256 digest.
3. Read the last 8 bytes of the digest as a little-endian integer.
4. Keep the lower 53 bits.

```python
import hashlib

def attribution_tag_hash(identifier: str) -> int:
    digest = hashlib.sha256(identifier.encode()).digest()
    return int.from_bytes(digest[-8:], "little") & ((1 << 53) - 1)
```

{: style="margin-left: 0"}
Identifier | Hash
-----------|-----
`com.apple.Safari` | `0x9852abee84754`
`com.apple.finder` | `0xeb6213c05da82`
`com.apple.cp` | `0x136c6d29c3e804`

The hash is not salted and is the same on every volume, so you can calculate it for a program of interest and search for it directly.

## The Tag Record

The identifier itself is stored in a [file info record](/post/2022/12/20/APFS-Sealed-Volumes), the record type that sealed volumes use for data hashes. In the key, the object identifier is always 9. The upper 8 bits of `info_and_lba` are 2 (`APFS_FILE_INFO_ATTRIBUTION_TAG`), and the rest is the tag's hash. Since all of these records share one object identifier, they are stored next to each other, and a single range scan lists every program that has a tag on the volume. They are always in the main File System Tree, even if the volume has a secondary one.

The value is a `j_file_attribution_tag_val_t`, whose layout is described in the [Sealed Volumes](/post/2022/12/20/APFS-Sealed-Volumes) post:

- `refcnt`: The number of files that carry this tag
- `physical_size`: Their total allocated size, including resource forks
- `full_clone_size`: The part of that size that belongs to full clones
- `xfields`: Extended field 1 is the identifier as a null-terminated string

The record is created with the first file that gets the tag and deleted with the last one. The identifier has at most 254 characters.

Here is an example from a test volume, after `cp` had made a copy of one file and a clone of another:

```
hash 0x136c6d29c3e804, refcnt 2, physical_size 102400, full_clone_size 40960, "com.apple.cp"
```

Copies of the hash are also found in [clone mapping records and the clonegroup tree](/post/2026/06/09/APFS-Clonegroups), and a flag in the [purgeable record](/post/2026/12/22/APFS-Purgeable-Files) shows that a file has a tag.

## When a File Is Tagged

A file is eligible if all of these are true:

- It is a regular file
- It does not have a tag yet
- More than 16 KiB are allocated to it
- It does not belong to a directory whose size is tracked for space attribution (`INODE_DIR_STATS_SPACE_ATTRIBUTION`), because its space is already accounted for

An eligible file is tagged by the next program that reads it, writes to it, truncates it, or renames it. When two files are swapped atomically, both are considered. A clone does not inherit the tag of the original: it gets the tag of the program that cloned it. Looking at a file's metadata or changing its extended attributes does not tag it.

**The first tag wins.** Later access by other programs does not change it. The exception is privileged system software, which can replace or remove a tag explicitly and can choose any identifier.

A tag is removed when the file is deleted or when it moves into a directory that is tracked for space attribution.

### Which Identifier Is Used

APFS prefers the process that originated the activity over the process that carried it out. If a system service writes a file on behalf of an application, the tag should therefore name the application. The identifier is the one in the program's code signature. A program without one is recorded by its process name.

The identifier is not verified against a developer or a certificate: the tag stores neither a team identifier nor a path. Ad hoc signed programs can use any identifier, and unrelated programs can share one. In tests, a Python interpreter whose signature had the identifier `-` was recorded with exactly that name.

## Forensic Considerations

An attribution tag can place a program on a system and connect it to a specific file, even if the program has since been removed. It needs careful wording, though:

- **It does not prove who created the file.** The tag names the first program that accessed the file while it was eligible. If a browser downloads a file of 10 KiB and an editor later enlarges it, the tag names the editor. If tagging was enabled after a file was created, the tag names whichever program happened to open it next. In tests, reading an untagged file with `cat` was enough for it to be attributed to `com.apple.cat`.
- **It does not say when.** Neither the inode nor the record stores the time of tagging.
- **It does not prove a modification.** Reading is enough.
- **Command-line tools count.** Files that were copied or moved in a terminal can carry identifiers such as `com.apple.cp` or `com.apple.mv`. The latter is notable, because renaming a file usually leaves little trace of the program that did it.
- **A missing tag means little.** The file may be too small, may not have been used since tagging was enabled, or may be in a directory that is tracked for space attribution.
- **Examination can alter evidence.** On a volume that is mounted read-write with tagging enabled, reading an untagged file tags it with the name of the examiner's tool. Always work on a read-only copy.

To list the files of a program, calculate the hash and search the inodes for extended field 19. To go the other way, look up the hash from an inode among the file info records with object identifier 9. If `refcnt` is higher than the number of matching inodes that you found, your tool has probably missed some files.

Deleted tag records may survive in older checkpoints, snapshots, and unused B-Tree space. They are easy to recognize by their readable identifiers, and show that the program once had files on the volume.

## Conclusion

Attribution tags were designed for storage accounting, but they answer a question that few file systems can: which program used this file? Read with their limits in mind (the first program to access an eligible file, at an unknown time), they are a useful addition to the evidence that APFS provides.
