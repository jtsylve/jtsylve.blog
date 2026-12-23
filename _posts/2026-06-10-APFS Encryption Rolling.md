---
layout: post
title: Encryption Rolling
series: "APFS Internals"
series_part: 23
categories: [file-systems, apfs]
tags: [apfs, encryption, rolling]
last_modified_at: 2026-12-22
---

In our posts on [Keybags](/post/2022/12/21/APFS-Keybags), [Wrapped Keys](/post/2022/12/22/APFS-Wrapped-Keys), and [Decryption](/post/2022/12/26/APFS-Decryption), we covered the static encryption architecture of APFS: how keys are stored, unwrapped, and used to decrypt data. This post covers _encryption rolling_, the background process that encrypts or decrypts an entire volume's data while the system continues operating.

## Overview

Encryption rolling is triggered when a volume transitions between encryption states: from unencrypted to encrypted, or from encrypted to unencrypted. (The format also has a flag for changing from one key to another, but this is not implemented.) Because a volume may contain terabytes of data, this operation cannot complete in a single transaction. Instead, APFS maintains an `er_state_phys_t` object that tracks progress across transactions, allowing the operation to resume after crashes or reboots.

The encryption rolling state object is referenced by the `apfs_er_state_oid` field of the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock).

## Phases

Encryption rolling proceeds through three phases. Bits 12-13 of `ersb_flags` record the last phase that was _completed_, not the one in progress (extract via `ERSB_FLAG_ER_PHASE_MASK` `0x3000` and `ERSB_FLAG_ER_PHASE_SHIFT` `12`). A volume whose file data is being rolled therefore has `ER_PHASE_OMAP_ROLL` (`0x1000`) on disk.

{: style="margin-left: 0"}
Phase | Value | Meaning when stored
------|-------|------------
_(none)_ | 0 | The objects referenced by the volume's Object Map are still being rolled
ER_PHASE_OMAP_ROLL | 1 | The Object Map phase is complete; the file data of the live volume is being rolled
ER_PHASE_DATA_ROLL | 2 | The live file data is complete; data that belongs only to snapshots is being rolled
ER_PHASE_SNAP_ROLL | 3 | All phases are complete

The first phase rewrites the virtual objects that the Object Map references, such as File System Tree nodes, including the versions that snapshots still need. The Object Map itself is never encrypted. While this phase runs, the `OMAP_VAL_ENCRYPTED` flag of each mapping tells whether that object is encrypted. The two data phases process file extents in windows of at most 1 MiB.

## er_state_phys_t

The on-disk encryption rolling state (version 2, 128 bytes total).

```cpp
#define ER_MAGIC 0x464C4142 // 'FLAB'

typedef struct er_state_phys_header {
    obj_phys_t ersb_o;     // 0x00
    uint32_t ersb_magic;   // 0x20
    uint32_t ersb_version; // 0x24
} er_state_phys_header_t;  // 0x28

typedef struct er_state_phys {
    er_state_phys_header_t ersb_header;        // 0x00
    uint64_t ersb_flags;                       // 0x28
    uint64_t ersb_snap_xid;                    // 0x30
    uint64_t ersb_current_fext_obj_id;         // 0x38
    uint64_t ersb_file_offset;                 // 0x40
    uint64_t ersb_progress;                    // 0x48
    uint64_t ersb_total_blk_to_encrypt;        // 0x50
    oid_t ersb_blockmap_oid;                   // 0x58
    uint64_t ersb_tidemark_obj_id;             // 0x60
    uint64_t ersb_recovery_extents_count;      // 0x68
    oid_t ersb_recovery_list_oid;              // 0x70
    uint64_t ersb_recovery_length;             // 0x78
} er_state_phys_t;                             // 0x80
```
- `ersb_header`: Object header with magic (`'FLAB'`) and version (1 or 2)
- `ersb_flags`: Operation type, phase, checksum block size, and status flags
- `ersb_snap_xid`: Transaction identifier of the last snapshot whose data has been completely rolled, or zero if none has
- `ersb_current_fext_obj_id`: Object identifier of the file extent currently being processed
- `ersb_file_offset`: Byte offset within the current file
- `ersb_progress`: Number of device blocks of file data processed so far (the Object Map phase is not counted)
- `ersb_total_blk_to_encrypt`: Number of device blocks allocated to the volume when the roll started. This is an estimate for progress reporting: it includes metadata, so the two values need not meet
- `ersb_blockmap_oid`: Object identifier of the rolling block map
- `ersb_tidemark_obj_id`: The value of the volume's `apfs_next_obj_id` when the roll started (updated once, when the roll first reaches it). Objects with higher identifiers were created during the roll, already in the new encryption state, so the roll stops there
- `ersb_recovery_extents_count`: Number of recovery extents for crash recovery
- `ersb_recovery_list_oid`: Object identifier of the recovery extent list
- `ersb_recovery_length`: Total length of the recovery data in bytes

Version 1 of this structure has the same fields up to `ersb_file_offset`, but they are followed by the extent's physical block number (0x48), the number of the first physical block of the window (0x50), and then `ersb_progress` (0x58), `ersb_total_blk_to_encrypt` (0x60), and `ersb_blockmap_oid` (0x68). In version 1, these block numbers and both counters are in container blocks, not device blocks. It has no recovery list: the window is a single run of blocks, and its checksums are stored in the object itself, starting at offset 0x80. The low 16 bits of the 32-bit value at 0x70 are the number of checksums, and the 64-bit value at 0x78 is the block number from which the extent's tweaks are computed. Check `ersb_version` before reading any field at or after 0x48.

## Encryption Rolling Flags

```cpp
#define ERSB_FLAG_ENCRYPTING       0x00000001
#define ERSB_FLAG_DECRYPTING       0x00000002
#define ERSB_FLAG_KEYROLLING       0x00000004
#define ERSB_FLAG_PAUSED           0x00000008
#define ERSB_FLAG_FAILED           0x00000010
#define ERSB_FLAG_CID_IS_TWEAK     0x00000020
#define ERSB_FLAG_CM_BLOCK_SIZE_MASK  0x00000F00
#define ERSB_FLAG_CM_BLOCK_SIZE_SHIFT 8
#define ERSB_FLAG_ER_PHASE_MASK    0x00003000
#define ERSB_FLAG_ER_PHASE_SHIFT   12
#define ERSB_FLAG_FROM_ONEKEY      0x00004000
```

The operation type is one of `ENCRYPTING`, `DECRYPTING`, or `KEYROLLING` (key rolling is not supported in the current implementation). The last completed phase is extracted from bits 12-13. The checksum block size (bits 8-11) encodes the hardware encryption block size used for integrity checks.

## Rolling Window Algorithm

The rolling process operates on a window of file extents at a time:

### Pre-Roll Phase
1. Enter a transaction.
2. Lock file extents for the current window.
3. For encryption, update the live file extent records with their `crypto_id` and set `FEXT_CRYPTO_ID_IS_TWEAK`. This happens before the data is written, so during a roll these fields do not show whether an extent's data is already encrypted; only the bitmap does.
4. For each extent, compute AES-XTS tweaks and read the unrolled data.
5. Compute SHA-256 checksums for each checksum-block-sized chunk and store truncated hashes in a recovery buffer.
6. Write recovery data to disk so the operation can resume after a crash.
7. Commit the transaction.

### Data Roll Phase
1. Encrypt (or decrypt) each extent's data in-place using XTS-AES.
2. Write the rolled data back to its physical location.
3. If a write fails for lack of memory, retry up to 30 times with a 1-second sleep between attempts, then stop the roll so that it can be resumed later. Any other write error stops the roll immediately and sets `ERSB_FLAG_FAILED`.

### Post-Roll Phase
1. Enter a new transaction.
2. Update the block map to record the new encryption state.
3. For decryption, update file extent records to remove the crypto association.
4. Delete recovery data.
5. Update progress counters.
6. Commit.

## Recovery Blocks

Recovery blocks store data needed for crash recovery during the data roll phase. If the system crashes after writing encrypted data but before committing the post-roll transaction, the recovery data allows the operation to be verified and resumed.

```cpp
typedef struct er_recovery_block_phys {
    obj_phys_t erb_o;       // 0x00
    uint64_t erb_offset;    // 0x20
    oid_t erb_next_oid;     // 0x28
    uint8_t erb_data[];     // 0x30
} er_recovery_block_phys_t;
```
- `erb_o`: The object's header
- `erb_offset`: Byte offset into the recovery data stream
- `erb_next_oid`: Object identifier of the next recovery block, or zero
- `erb_data`: This block's part of the recovery data

Joined in list order, the recovery data starts with `ersb_recovery_extents_count` records that describe the window being rolled:

```cpp
typedef struct er_recovery_extent {
    uint64_t pbn;         // 0x00
    uint64_t len;         // 0x08
    uint64_t dstream_id;  // 0x10
    uint64_t fext_pbn;    // 0x18
    uint64_t fext_laddr;  // 0x20
    uint64_t fext_cid;    // 0x28
} er_recovery_extent_t;   // 0x30
```
- `pbn`: The first device block of the run
- `len`: The length of the run in device blocks
- `dstream_id`: The identifier of the data stream that owns the extent
- `fext_pbn`: The `phys_block_num` of the file extent
- `fext_laddr`: The logical address of the file extent
- `fext_cid`: The block number used to compute the extent's tweaks, if `ERSB_FLAG_CID_IS_TWEAK` is set: the extent's `crypto_id`, or its `phys_block_num` if the extent has no tweak of its own. If the flag is clear, the tweaks are computed from `fext_laddr` instead

The records are followed by one 8-byte checksum (the first 8 bytes of a SHA-256 hash) for each checksum block, in the same order as the extents. The checksums cover the decrypted contents. After a crash, each checksum block is read in both ways, once with the old encryption state and once with the new one; whichever result matches the checksum shows whether that block had been rolled.

## General-Purpose Bitmaps

A _general-purpose bitmap_ tracks per-block rolling state, indicating which blocks have been processed and which remain.

```cpp
typedef struct gbitmap_phys {
    obj_phys_t bm_o;       // 0x00
    oid_t bm_tree_oid;     // 0x20
    uint64_t bm_bit_count; // 0x28
    uint64_t bm_flags;     // 0x30
} gbitmap_phys_t;          // 0x38
```
- `bm_o`: The object's header
- `bm_tree_oid`: Object identifier of the B-Tree storing bitmap blocks
- `bm_bit_count`: Total number of bits in the bitmap
- `bm_flags`: Reserved (zero)

The bitmap blocks themselves are stored as `gbitmap_block_phys_t` objects containing the raw bitmap data. The bitmap covers the whole container, not just the volume, and each bit represents one block of the underlying device; a set bit indicates that the contents of the device block are in the new state, either because the block was rolled or because new file data was allocated or written there during the roll. The device block size can be smaller than the container's block size. The number of bits per container block is `bm_bit_count / nx_block_count`, so the first bit for a physical block is its block number multiplied by that ratio.

The B-Tree maps a 64-bit bitmap block index to a 64-bit block address. Each bitmap block starts with an `obj_phys_t` header, so it holds `(block_size - 32) * 8` bits. To test bit `n`, look up index `n / bits_per_block`, then read bit `n % bits_per_block` from the array of 64-bit words after the header, least significant bit first. If the index is not in the tree, or if bit 63 of the value is set (space is reserved but the block was never written), all bits in that block are zero.

## Per-File Key Upgrades

Volumes that use per-file keys have a separate, much smaller rolling mechanism. Files without a key of their own share the volume's key. When such a file is moved to a higher [protection class](/post/2022/12/21/APFS-Keybags) that requires its own key, its existing data has to be re-encrypted in the background. While a file is waiting for this or being processed, its inode has the `INODE_PROT_CLASS_UPGRADE_ROLLIP` flag set, and the _per-file key upgrade tree_ (`apfs_pfkur_tree_oid` in the Volume Superblock, subtype `OBJECT_TYPE_PFKUR_TREE`) holds a record of its progress. The tree is used on volumes that have the `APFS_INCOMPAT_PFK_UPGRADE_ROTATION` feature and do not have the read-only compatible feature 0x02.

The key of each record is the file's inode number, stored as a `uint64_t`. The value has the following structure:

```cpp
typedef struct pfkur_tree_val {
    uint32_t version;        // 0x00
    uint32_t flags;          // 0x04
    uint64_t current_offset; // 0x08
    uint64_t rsrc_offset;    // 0x10
} pfkur_tree_val_t;          // 0x18
```
- `version`: The version of the record. It is always 0 in macOS 26.5.1. Starting with macOS 27, it is 1 on volumes with the `APFS_FEATURE_EXTENDED_VEK_PROTECTION_CLASSES` feature and 0 on all others
- `flags`: 0x1 = the file has no data to process, 0x2 = the file has no resource fork to process, 0x4 = the file's data is finished
- `current_offset`: The offset (in bytes) of the next part of the file's data to process. Ignore this field if flag 0x1 or 0x4 is set: if processing of the resource fork is interrupted, the resource fork's offset is stored in both fields
- `rsrc_offset`: The offset (in bytes) of the next part of the resource fork to process

When a file is finished, its record is removed and the inode flag is cleared in the same transaction. A record in this tree therefore identifies a file whose protection class was changed and whose data may still be encrypted partly with the volume's key and partly with its own.

The file's extent records show which key applies: extents with the `FEXT_CRYPTO_ID_IS_TWEAK` flag use the volume's key, and extents without it use the file's own key. The data is not re-encrypted in place. It is written to newly allocated blocks, so the old ciphertext can remain in free space.

## Forensic Considerations

Encryption rolling state reveals important information:

- A non-zero `apfs_er_state_oid` in the Volume Superblock indicates an encryption transition was in progress (or interrupted).
- The `ersb_progress` and `ersb_total_blk_to_encrypt` fields reveal how far the operation had progressed.
- The `ERSB_FLAG_FAILED` or `ERSB_FLAG_PAUSED` flags indicate an interrupted or failed transition.
- During a partial roll, some blocks are encrypted and others are not. The general-purpose bitmap identifies which blocks have been processed, enabling correct decryption of mixed-state volumes.
- The `ERSB_FLAG_FROM_ONEKEY` flag indicates the volume was previously encrypted with a per-volume key, which affects tweak computation for unrolled blocks.
- The encryption flags in `apfs_fs_flags` change when the roll starts, not when it ends: a volume that is being encrypted already has `APFS_FS_ONEKEY` set, and a volume that is being decrypted already has `APFS_FS_UNENCRYPTED` set.
- When a roll finishes, its state object and bitmap are deleted and `apfs_er_state_oid` is set to zero. The `APFS_INCOMPAT_ENC_ROLLED` flag, set in `apfs_incompatible_features` when the roll starts, remains, so it shows that a volume's encryption state was changed at some point.

## Conclusion

Encryption rolling provides crash-safe, incremental encryption state transitions for APFS volumes. Its multi-phase design (OMAP, data, snapshots) ensures all volume data is processed, while recovery blocks and general-purpose bitmaps enable correct resumption after interruptions. Understanding this mechanism is essential for forensic analysis of volumes in transitional encryption states.
