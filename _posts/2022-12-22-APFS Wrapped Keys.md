---
layout: post
title: Wrapped Keys
series: "APFS Internals"
series_part: 21
categories: [file-systems, apfs]
tags: [apfs, wrapped-keys, encryption]
last_modified_at: 2026-12-22
---

In our last post, we discussed both [Volume and Container Keybags](/post/2022/12/21/APFS-Keybags) and how they protect wrapped _Volume Encryption_ and _Key Encryption Keys_. Depending on whether the encrypted volume was migrated from an HFS+ encrypted [Core Storage](https://en.wikipedia.org/wiki/Core_Storage) volume, there are subtle differences in how these keys are used. In this post, we will discuss the structure of these wrapped keys and how they can be used to access the raw _Volume Encryption Keys_ that encrypt data on the file system.

## Key Encryption Key Blobs

Each _Key Encryption Key_ (`KEK`) is encoded in a binary [DER](https://en.wikipedia.org/wiki/X.690#DER_encoding) blob with the following structure:

```asn1
KEKBLOB ::= SEQUENCE {
    version [0] INTEGER -- always 0
    hmac    [1] OCTET STRING
    salt    [2] OCTET STRING
    keyblob [3] SEQUENCE {
        version     [0] INTEGER -- always 0
        uuid        [1] OCTET STRING 
        flags       [2] OCTET STRING -- 8 bytes, see below
        wrapped_key [3] OCTET STRING
        iterations  [4] INTEGER
        salt        [5] OCTET STRING
    }
}
```

The keys begin with a header that contains an `HMAC-SHA256` hash of the _key blob_ data. The HMAC key is generated from the `SHA-256` hash of a magic value concatenated with the given salt.

```go
hmac_key := SHA256("\x01\x16\x20\x17\x15\x05" + salt)
```

The _key blob_ encodes the wrapped `KEK` and additional information needed for unwrapping. The `flags` field is a string of 8 raw bytes rather than a DER integer. The first four bytes are a little-endian set of bit-flags. The fifth byte is the type of the key (1 for a `VEK`, 2 for a `KEK`). In a `KEK`, the sixth byte is 0 if the key is protected by a passphrase; only those blobs contain the `iterations` and `salt` fields.

#### KEK Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
KEK_FLAG_CORESTORAGE | 0x00000002 | Key is a legacy CoreStorage `KEK`

If the `KEK_FLAG_CORESTORAGE` flag is set, then the wrapped KEK was migrated from a Core Storage encrypted HFS+ volume and used a 128-bit key to encrypt the KEK; otherwise, a 256-bit key is used.

Generate a key using the `PBKDF2-HMAC-SHA256` algorithm, the user's password, the provided salt, and the number of iterations.

```go
// Calculate size of wrapping key (in bytes)
key_size := (flags & KEK_FLAG_CORESTORAGE) ? 16 : 32

// Generate unwrapping key from user's password
key := pbkdf2_hmac_sha256(password, salt, iterations, key_size)

// Unwrap the encrypted KEK
kek := rfc3394_unwrap(key, wrapped_key);
```

If the encrypted volume was migrated from Core Storage and the user changed their password afterward, it's possible to have a non-Core-Storage wrapped `KEK` containing only a 128-bit key. In these instances, the last 128 bits of the unwrapped `KEK` will be zeros and should be ignored.

```go
// Shorten the KEK if needed
if is_zeroed(kek[16:]) {
    kek = kek[:16];
}
```

## Volume Encryption Key Blobs

_Volume Encryption Key_ (`VEK`) blobs have a very similar structure to the `KEK` blobs that we just discussed. Depending on whether they were migrated from Core Storage, they can also be 128-bit or 256-bit keys.

```asn1
VEKBLOB ::= SEQUENCE {
    version [0] INTEGER -- always 0
    hmac    [1] OCTET STRING
    salt    [2] OCTET STRING
    keyblob [3] SEQUENCE {
        version     [0] INTEGER -- always 0
        uuid        [1] OCTET STRING
        flags       [2] OCTET STRING -- 8 bytes, see below
        wrapped_key [3] OCTET STRING
    }
}
```

#### VEK Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
VEK_FLAG_CORESTORAGE | 0x00000002 | Key is a legacy CoreStorage `VEK`

Use the `KEK` to unwrap the `VEK` using the `RFC3394` key wrapping algorithm. If the wrapped `VEK` is a 128-bit Core Storage `VEK`, then only the first 128-bits of the `KEK` are used.

```cpp
// Calculate size of wrapping key (in bytes)
vek_size = (flags & VEK_FLAG_CORESTORAGE) ? 16 : 32;

if (vek_size == 16) {
    kek = kek[:16];
}

// Unwrap the VEK
vek = rfc3394_unwrap(kek, wrapped_key)
```

128-bit Core Storage `VEKs` must be extended to 256-bit encryption keys. This is accomplished by using the first 128 bits of the `SHA256` hash of the `VEK` and its UUID as the second half of the key.

```go
// 128-bit veks need to be combined with the first 128-bits of a hash
if vek_size == 16 {
    vek = append(vek, SHA256(vek + uuid)[:16])
}
```

## RFC 3394 Key Unwrapping

Both KEK and VEK unwrapping use the [RFC 3394](https://www.rfc-editor.org/rfc/rfc3394) AES Key Wrap algorithm. This algorithm provides authenticated key transport: if the wrapping key is wrong or the wrapped data is corrupted, the unwrap will fail with a detectable integrity error.

The algorithm operates on 64-bit blocks:
1. The wrapped key is split into `n` 64-bit blocks. The first block is the _integrity check value_ (ICV) and the remaining blocks are the key material.
2. Over 6 rounds (each iterating through all key blocks), the algorithm applies AES decryption with XOR operations that mix a round counter into the data.
3. After all rounds, the ICV must equal `0xA6A6A6A6A6A6A6A6`. If it does not, the wrapping key was incorrect or the data is corrupted.

The wrapped key is always 8 bytes longer than the unwrapped key (the ICV overhead). So a 256-bit (32-byte) key becomes 40 bytes when wrapped, and a 128-bit (16-byte) key becomes 24 bytes. The `wrapped_key` field is 40 bytes long in both cases: for a 128-bit key, only the first 24 bytes hold the wrapped key and the rest are zero, so pass only those 24 bytes to the unwrap function.

## Per-File Encryption State

On volumes that use per-file key encryption (`APFS_FS_SCALEABLE_PFK`), the encryption state of a file that has its own key is stored in a `wrapped_crypto_state_t` structure within an `APFS_TYPE_CRYPTO_STATE` record in the [File System Tree](/post/2022/12/15/APFS-FSTrees), or in the secondary file-system tree if the volume has the `APFS_INCOMPAT_SECONDARY_FSROOT` feature. Note that per-file key encryption requires hardware encryption; the software decryption path described here applies to single-key (`APFS_FS_ONEKEY`) volumes:

```cpp
typedef struct wrapped_crypto_state {
    uint16_t major_version;             // 0x00
    uint16_t minor_version;             // 0x02
    uint32_t cpflags;                   // 0x04
    uint32_t persistent_class;          // 0x08
    uint32_t key_os_version;            // 0x0C
    uint16_t key_revision;              // 0x10
    uint16_t key_len;                   // 0x12
    uint8_t persistent_key[];           // 0x14
} wrapped_crypto_state_t;
```
- `major_version`: 5 for a record with a single wrapped key, or 6 for the scalable per-file keys used on `APFS_FS_SCALEABLE_PFK` volumes
- `minor_version`: Currently 0
- `cpflags`: Crypto flags (`CP_RAW_KEY_WRAPPEDKEY` = 0x01 indicates a SEP-wrapped hardware key)
- `persistent_class`: The file's [protection class](/post/2022/12/21/APFS-Keybags). For a file, the valid stored class is 1-7; class 0 is the directory inherit-from-parent default and is rejected for a file, and class 5 is undefined
- `key_os_version`: The OS build that created this key, in packed form (see below)
- `key_revision`: Key revision (1 in new version 5 records, 0 in version 6 records). It does not appear to change when the key is re-wrapped
- `key_len`: In a version 5 record, the length of the wrapped key data in bytes. In a version 6 record, two lengths packed into one field: the low byte is the length of the first wrapped key and the high byte is the length of the second. Either can be zero, and the total length of the key data is their sum
- `persistent_key`: The wrapped per-file key. In a version 6 record, two wrapped keys are stored one after the other: the first is a key-wrapping key, and the second is the file's key, wrapped with the first

The `persistent_class` determines when the key is available for unwrapping (see [Protection Classes](/post/2022/12/21/APFS-Keybags)). The `key_os_version` is a packed form of the OS build number: `(major << 24) | (letter << 16) | number`, where `letter` is the ASCII code of the build letter. For example, build 18A391 is stored as `0x12410187`.

On single-key volumes (`APFS_FS_ONEKEY`), per-file crypto state objects are absent. A single placeholder `APFS_TYPE_CRYPTO_STATE` record still exists with the identifier `CRYPTO_SW_ID` (4); its `refcnt` is 1 and all fields of its `state` are zero. The same placeholder exists on per-file-key volumes, where it stands for the files that use the volume's key. Instead of per-file keys, all files on a single-key volume are decrypted with the volume-level VEK as an AES-XTS key, using tweaks computed from the block number in the `crypto_id` of each `APFS_TYPE_FILE_EXTENT` record (`j_file_extent_val_t`).

The `apfs_meta_crypto` field of the [Volume Superblock](/post/2022/12/13/APFS-Volume-Superblock) uses a related structure that has no room for a key:

```cpp
typedef struct wrapped_meta_crypto_state {
    uint16_t major_version;    // 0x00
    uint16_t minor_version;    // 0x02
    uint32_t cpflags;          // 0x04
    uint32_t persistent_class; // 0x08
    uint32_t key_os_version;   // 0x0C
    uint16_t key_revision;     // 0x10
    uint16_t unused;           // 0x12
} wrapped_meta_crypto_state_t; // 0x14
```

## Conclusion

In this post, we discussed using the wrapped keys stored in APFS Keybags to gain access to the _Volume Encryption Key_ that protects a user's data in APFS. The RFC 3394 algorithm provides authenticated unwrapping, while the `wrapped_crypto_state_t` structure enables per-file encryption with individual protection classes. In the next post in this series, we will continue our discussion about APFS encryption by describing how to identify and decrypt protected information using these keys.

