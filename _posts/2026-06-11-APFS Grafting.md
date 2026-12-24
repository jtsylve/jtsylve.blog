---
layout: post
title: Volume Grafting
series: "APFS Internals"
series_part: 22
categories: [file-systems, apfs]
tags: [apfs, grafting, cryptex]
last_modified_at: 2026-12-22
---

Volume grafting is a mechanism introduced in macOS 13 that mounts a disk image's APFS contents as a subdirectory of an existing volume. This is the technology behind _Cryptexes_, the cryptographically sealed, graftable disk images used for Rapid Security Responses and system extensions. This post covers the graft lifecycle, constraints, and on-disk metadata.

## Overview

A graft takes an APFS-formatted disk image file that resides on a host volume and mounts its file system tree under a designated directory on that same volume. To applications, the grafted content appears as ordinary files and directories within the host volume's namespace. Up to 65,471 grafts can be active on a single volume simultaneously in macOS 27 (macOS 26 allows 255).

The kernel builds a _blockmap LUT_ (lookup table) that maps logical block addresses within the graft image to physical blocks on the host volume's storage. This allows the grafted file system to be read using the same block I/O path as the host volume.

## Graft Constraints

- Maximum 65,471 grafts per volume in macOS 27 (255 in macOS 26)
- The graft file must be a regular file with nonzero size
- The graft file must not have [hard links](/post/2026/06/05/APFS-Siblings) (`nlink` must be less than 2)
- The graft file must not be [compressed](/post/2026/06/08/APFS-DECMPFS)
- Grafts cannot be nested: the graft file must not reside inside another graft
- The graft directory must be an existing, non-deleted directory that is not already a graft point
- The host volume must not itself be a graft
- On hardware-encrypted volumes, the file must use [protection class](/post/2022/12/21/APFS-Keybags) C or D and must never have been cloned
- Volumes encrypted in software cannot graft, whether or not an encryption change is in progress. In containers without hardware encryption, an unencrypted Data volume cannot graft either.

## Graft Extended Attributes

Three extended attributes on the graft file's inode record the J-object ID reservation:

{: style="margin-left: 0"}
Name | Size | Description
-----|------|------------
`com.apple.fs.graft-vol-uuid` | 16 bytes | UUID of the host volume at graft time
`com.apple.fs.graft-jobj-id-base` | 8 bytes | Base (start) of the reserved J-object ID range
`com.apple.fs.graft-jobj-id-len` | 8 bytes | Length (count) of the reserved J-object ID range

These attributes are file-system-owned (`XATTR_FILE_SYSTEM_OWNED`) and persist after ungraft, allowing subsequent grafts of the same file to reclaim the same ID range. The recorded range is reused only if the UUID matches the host volume and the range is still free and large enough; otherwise a new one is allocated. If the host volume is mounted read-only, the attributes are not written unless the volume is remounted read-write while the graft is still active.

## Graft Lifecycle

### Phase 1: Validation

The kernel verifies that all constraints are met: the file exists, is not compressed, has no hard links, the directory is valid, and the volume has capacity for another graft.

### Phase 2: Encryption

On encrypted volumes, the graft file's encryption key is unwrapped and retained for later I/O translation.

### Phase 3: Blockmap LUT Construction

The kernel iterates all data extents of the graft file and builds an in-memory B-Tree (subtype `OBJECT_TYPE_GRAFT_BLOCKMAP_LUT_TREE`) that maps logical blocks within the image to physical blocks on the host volume. If the file is a clone of an already-grafted file, the existing blockmap is shared.

### Phase 4: Container and Volume Mount

The APFS container embedded in the graft image is mounted using the blockmap LUT for I/O translation. The first volume within the grafted container is then mounted.

### Phase 5: Metadata LUT Enhancement

The entries of the blockmap that contain metadata (container superblock, checkpoint areas, object maps, and B-Tree nodes) are marked by setting bit 31 in the LUT key.

### Phase 6: Image4 Authentication

For sealed graft images (Cryptexes), the Image4 payload and manifest are validated before the graft begins. Once the volume is mounted, its root hash is compared with the one from the payload. Authentication volume types include:

{: style="margin-left: 0"}
Type | Name | Description
-----|------|------------
4 | RSR Graft | Rapid Security Response (authentication required, except skipped on internal builds)
5 | Strict Graft | Authentication failure is fatal: the mount is refused unconditionally and never degrades to an unauthenticated mount

### Phase 7: J-Object ID Range Reservation

A range of object identifiers is reserved from the host volume's ID space for the grafted content. This ensures grafted inodes do not collide with host volume inodes. The reservation is persisted in the graft extended attributes.

### Phase 8: State Registration

The graft state is registered, a synthetic device ID is generated, and grafted file-system vnodes are loaded. An IOKit `AppleAPFSGraft` service node is published.

## Ungraft

The ungraft operation reverses the graft:

1. Remove graft state and decrement the volume's graft count
2. Wait for all concurrent readers to drain
3. Revoke vnodes belonging to the graft
4. Detach the IOKit service node
5. Unmount the grafted volume and container
6. Clear the in-memory state that marks the directory as a graft point and the file as a graft image
7. Release crypto state if present

The ungraft ioctl supports flags for ungrafting all grafts on a volume (bit 0) and for refusing to ungraft while files of the graft are in use (bit 1). Without bit 1, open files are revoked.

## Forensic Considerations

- An active graft leaves no flag in the inode records of the host file, the graft directory, or the grafted files. The driver tracks grafts only in memory, so whether a graft was active at the time of acquisition cannot be determined from the inode records of a disk image.
- The graft extended attributes (`com.apple.fs.graft-*`) on a file indicate it was used as a graft image, even if no graft is currently active.
- A `graft-vol-uuid` that differs from the UUID of the volume it is found on shows that the attributes were written while the file belonged to a volume with a different UUID.
- The absence of the attributes does not prove that a file was never grafted: grafts on a volume that is mounted read-only leave no trace on it unless the volume is remounted read-write while they are active.
- The reserved J-object ID range translates between the two sets of inode numbers. The inode number that applications see for a grafted file is `graft-jobj-id-base` plus the inode number inside of the image; the image's root directory (inode 2) appears with the inode number of the graft directory itself. The length of the range is the value of `apfs_next_obj_id` in the image's volume superblock at graft time.
- On [sealed system volumes](/post/2022/12/20/APFS-Sealed-Volumes), grafts (Cryptexes) provide the mechanism for Rapid Security Responses: security patches can be applied without modifying the sealed system volume itself.
- The blockmap LUT is memory-only; it is not persisted on disk. Forensic analysis of grafted content requires parsing the graft image file's extents to reconstruct the logical-to-physical mapping.

## Conclusion

Volume grafting extends APFS's capabilities by allowing sealed disk images to be mounted as subdirectories. Combined with Image4 authentication, this provides a secure mechanism for distributing system extensions and security updates (Cryptexes) without breaking the sealed system volume's integrity guarantees.
