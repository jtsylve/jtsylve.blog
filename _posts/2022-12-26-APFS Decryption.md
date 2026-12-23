---
layout: post
title: Decryption
series: "APFS Internals"
series_part: 22
categories: [file-systems, apfs]
tags: [apfs, decryption, encryption]
last_modified_at: 2026-12-22
---

Now that we know how to parse the [File System Tree](/post/2022/12/15/APFS-FSTrees), [analyze keybags](/post/2022/12/21/APFS-Keybags), and [unwrap decryption keys](/post/2022/12/22/APFS-Wrapped-Keys), it's time to put it all together and learn how to decrypt file system metadata and file data on encrypted volumes in APFS.

## Volume Encryption Modes

Before attempting decryption, verify the volume's encryption mode. Exactly one of these flags must be set in the `apfs_fs_flags` field of the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock):

{: style="margin-left: 0"}
Flag | Value | Description
-----|-------|------------
APFS_FS_UNENCRYPTED | 0x01 | Volume is not encrypted
APFS_FS_ONEKEY | 0x08 | Single per-volume encryption key (software encryption)
APFS_FS_SCALEABLE_PFK | 0x100 | Per-file keys with separate crypto state records

If `APFS_FS_UNENCRYPTED` is set, no decryption is needed. If `APFS_FS_ONEKEY` is set, the single Volume Encryption Key (VEK) obtained from the [keybag](/post/2022/12/21/APFS-Keybags) is used for all data. If per-file keys are in use, files that need their own key have an encryption state stored in an `APFS_TYPE_CRYPTO_STATE` record, and all other files are encrypted with the volume's key.

If the `apfs_er_state_oid` field of the volume superblock is not zero, the volume is in the middle of being encrypted or decrypted, and these flags describe the state it is changing to. Its file data is then a mix of encrypted and unencrypted blocks; see [Encryption Rolling](/post/2026/06/10/APFS-Encryption-Rolling).

## Per-File Crypto State

On volumes with per-file encryption, a file normally gets its own key only if its [protection class](/post/2022/12/21/APFS-Keybags) is A, B, or F, or if its inode has the `INODE_PROT_CLASS_EXPLICIT` flag set. A request for class D is stored as class C. Other files, including those in the default class C, share the volume's key: their `default_crypto_id` is `CRYPTO_SW_ID` (4), and their extents have the `FEXT_CRYPTO_ID_IS_TWEAK` flag set. For a file with its own key, the encryption state is stored in a `j_crypto_val_t` record:

```cpp
typedef struct j_crypto_val {
    uint32_t refcnt;                    // 0x00
    wrapped_crypto_state_t state;       // 0x04
} j_crypto_val_t;
```
- `refcnt`: Reference count (how many data streams and file extents use this crypto state)
- `state`: The wrapped encryption state including the protection class and wrapped key

The `wrapped_crypto_state_t` contains the file's protection class, key revision, OS version that created the key, and the actual wrapped key data. The `default_crypto_id` field in a file's `j_dstream_t` references this crypto state record.

On single-key volumes (`APFS_FS_ONEKEY`), the `crypto_id` in a file extent record does not reference a crypto state record. It holds the block number from which the extent's AES-XTS tweaks are computed (see [Encrypted Extents](#encrypted-extents)). The placeholder constant `CRYPTO_SW_ID` (4) is used for the `default_crypto_id` on these volumes.

## Tweaks

All encryption in APFS is based on the [XTS-AES-128](https://en.wikipedia.org/wiki/Disk_encryption_theory#XEX-based_tweaked-codebook_mode_with_ciphertext_stealing_(XTS)) cipher, which uses a 256-bit key and a 64-bit ["tweak"](https://en.wikipedia.org/wiki/Block_cipher#Tweakable_block_ciphers) value.  This _tweak_ value is position dependent.  It allows the same _plaintext_ to be encrypted and stored in different locations on disk and have drastically different _ciphertext_ while using the same AES key.  Every 512 bytes of encrypted data uses a tweak based on the container offset of the block's initial storage.  

Knowledge of the AES key alone is not always enough for successful decryption.  If the encrypted block is ever relocated on disk, the data is not guaranteed to be re-encrypted with a new tweak.  In these cases, the tweak can not be inferred based on the block's on-disk location, so we must learn the original tweak value used for encryption.  

## Identifying Encrypted Blocks

There are primarily two sets of data protected with the APFS _Volume Encryption Key_: [_File System Tree Nodes_](/post/2022/12/15/APFS-FSTrees) and [_File Extents_](/post/2022/12/19/APFS-Data-Streams).  As we've discussed, _File System Tree Nodes_ store the _File System Records_ that contain the file system's metadata, and _File Extents_ contain the bulk of the data stored in a file's _Data Streams_.

### Encrypted FS-Tree Nodes

A volume's _Object Map_ is never encrypted, but its referenced _virtual objects_ may be, as is the case with FS-Tree Nodes on encrypted volumes.

Let's revisit the value half of an _Object Map entry_.

```cpp
typedef struct omap_val {
  uint32_t ov_flags; // 0x00
  uint32_t ov_size;  // 0x04
  paddr_t ov_paddr;  // 0x08
} omap_val_t;        // 0x10
```

If the `ov_flags` bit-field member has the `OMAP_VAL_ENCRYPTED` flag set, then the virtual object located at `ov_paddr` is encrypted. On software-encrypted volumes, these objects are never relocated without being re-encrypted, so the tweak of the first 512 bytes of data can be determined by the physical location of the data using the following logic, with the following tweak values incremented for each subsequent 512 bytes of data:

```cpp
uint64_t tweak0 = (ov_paddr * block_size) / 512;
```

Bits 8-10 of `ov_flags` hold a tweak type. The logic above applies to type 0. Encrypted volumes with the `APFS_INCOMPAT_SECONDARY_FSROOT` feature use type 1 for all of their virtual objects, where the tweak is derived from the node's object and transaction identifiers instead of its location (see [Object Maps](/post/2022/12/12/APFS-OMAP)).

### Encrypted Extents

Extent data can be relocated on disk and is not guaranteed to be re-encrypted.  Due to this, the block number that was used to compute the tweaks is stored in the `crypto_id` field of the `j_file_extent_val_t` file system record:

```cpp
typedef struct j_file_extent_val {
  uint64_t len_and_flags;  // 0x00
  uint64_t phys_block_num; // 0x08
  uint64_t crypto_id;      // 0x10
} j_file_extent_val_t;     // 0x18
```

When the extent's `FEXT_CRYPTO_ID_IS_TWEAK` (0x01) flag is set, `crypto_id` is the physical block number at which the data was first encrypted. Like the physical address of a tree node, it must be converted to 512-byte units. If the flag is clear on a single-key volume, use `phys_block_num` instead.

```cpp
uint64_t base = (flags & FEXT_CRYPTO_ID_IS_TWEAK) ? crypto_id : phys_block_num;
uint64_t tweak0 = (base * block_size) / 512;
```

The tweak is incremented for each subsequent 512 bytes of the extent.

## Complete Decryption Chain

Putting the pieces from our previous posts together, here is the full chain for accessing data on a software-encrypted volume:

1. Locate the container keybag using the `nx_keylocker` field of the [NX Superblock](/post/2022/12/06/APFS-NX-Superblock).
2. Decrypt the container keybag using the container’s UUID concatenated with itself as a 256-bit XTS-AES-128 key.
3. Find the `KB_TAG_VOLUME_KEY` entry matching the volume’s UUID. This contains the wrapped VEK.
4. Find the `KB_TAG_VOLUME_UNLOCK_RECORDS` entry matching the volume’s UUID. This `prange_t` locates the volume keybag.
5. Decrypt the volume keybag using the volume’s UUID concatenated with itself.
6. Find the `KB_TAG_VOLUME_UNLOCK_RECORDS` entry matching the user’s UUID. This contains the [wrapped KEK](/post/2022/12/22/APFS-Wrapped-Keys).
7. Unwrap the KEK using the user’s password (via PBKDF2), then unwrap the VEK using the KEK (via RFC 3394).
8. Decrypt FS-Tree nodes with position-based tweaks.
9. Decrypt file extents with tweaks computed from the block number in `crypto_id`.

Two distinct operations are at play in steps 2 and 5. The keybag bytes are first decrypted (AES-XTS with a UUID-derived key, as described above) to expose the keybag's entries; the individual wrapped keys held inside those entries (the VEK and KEK) are then unwrapped per RFC 3394.

The unwrapped VEK is used directly as the AES-XTS key: for a 256-bit VEK, the first 16 bytes are the data key and the last 16 bytes are the tweak key. The one exception is a 128-bit VEK migrated from Core Storage, whose second half is derived as described in [Wrapped Keys](/post/2022/12/22/APFS-Wrapped-Keys). The volume UUID is not an input to the data key. It protects the volume keybag, so anyone who already holds the VEK can decrypt the volume without it. (An earlier version of this post stated otherwise.)

## Secure Erasure

On software-encrypted volumes, APFS keybags are encrypted using their owning UUID (container or volume). This enables _crypto-erasure_: once the wrapped keys can no longer be read, all encrypted data is inaccessible without needing to overwrite every block. For a volume, erasing the volume superblock is not sufficient, because the volume's UUID is also stored in the `ke_uuid` field of its entries in the container keybag. When APFS deletes a volume, it wipes the volume keybag and removes the volume's `KB_TAG_VOLUME_KEY` and `KB_TAG_VOLUME_UNLOCK_RECORDS` entries from the container keybag. For a container, all copies of the container superblock must be destroyed: both the checkpoint copies in the descriptor area and the copy at block zero.

## Conclusion

We’ve now discussed all of the information needed to access data on software-encrypted APFS volumes. This decryption requires the knowledge of the password of any user on the system or one of the various recovery keys. While APFS hardware encryption works in largely the same manner, the encryption also depends on keys that are stored within the specific security chip on a given system. There are currently no known methods of extracting these chip-specific keys; therefore, the data on hardware-encrypted devices must be decrypted at acquisition time on the device itself. The only software that I am aware of that is capable of this is [Cellebrite’s Digital Collector](https://cellebrite.com/en/digital-collector/).

_Full disclosure: I previously worked for Cellebrite and helped develop these capabilities. I do not directly profit from the sales of Digital Collector but felt it appropriate to disclose my association when linking to a commercial product. I am not trying to sell you anything. Unfortunately, I am also not at liberty to discuss the methodology used to facilitate this decryption._

