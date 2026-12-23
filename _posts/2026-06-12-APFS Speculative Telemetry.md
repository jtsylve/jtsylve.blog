---
layout: post
title: Speculative Telemetry
series: "APFS Internals"
series_part: 29
categories: [file-systems, apfs]
tags: [apfs, telemetry, cloud]
last_modified_at: 2026-12-22
---

Speculative telemetry is an APFS feature that tracks the lifecycle of speculatively downloaded files: content fetched to local storage before the user explicitly requests it, such as files prefetched by iCloud or the App Store. This post covers the on-disk structures and state machine that enable this tracking.

## Overview

On eligible volumes (Data, Enterprise, or User role), APFS records what becomes of speculatively downloaded files: whether they have been used since they were downloaded, and how they were removed. This information helps the system optimize its prefetch decisions by understanding which speculative downloads were actually useful.

In macOS 26, tracking is off unless it is enabled with the `apfs_spec_telemetry` boot-arg (a bit mask in which bit 0 turns it on), and it applies only to volumes that are mounted read-write. The APFS driver of macOS 27.2 no longer has this setting and rejects requests to track a directory hierarchy. It can still read and remove existing telemetry, but it does not appear to start tracking anything new, so expect these structures mainly on volumes that were used with earlier versions.

## Inode Flag

One flag in the `internal_flags` of the [inode record](/post/2022/12/16/APFS-Inode-and-Directory-Records) marks participation:

```cpp
#define INODE_SPECULATIVE_TELEMETRY_ACTIVE 0x40000000  // bit 30
```

`INODE_SPECULATIVE_TELEMETRY_ACTIVE` is set on files and directories that belong to a tracked hierarchy. The telemetry extended attribute is only kept while the flag is set: clearing the flag removes the attribute. In macOS 26, moving an item sets or clears the flag depending on whether the destination directory is tracked. In macOS 27.2, any rename or move clears it.

The neighboring bit 29 (`0x20000000`) is easily mistaken for a telemetry flag because it is inherited from the parent directory. (An earlier version of this post made that mistake.) It belongs to _space attribution_, the mechanism that charges disk usage to applications, and on its own says nothing about speculative downloads. In macOS 26, however, only items that have both flags are tracked.

## Extended Attribute

Telemetry data is stored in a file-system-owned, embedded extended attribute:

```cpp
#define SPECULATIVE_TELEMETRY_EA_NAME "com.apple.system.fs.speculative_telemetry"

typedef struct spec_telemetry_xattr {
    uint8_t version;      // 0x00 (must be 0)
    uint8_t use_state;    // 0x01
    uint16_t flags;       // 0x02
    uint64_t timestamp;   // 0x04
} spec_telemetry_xattr_t; // 0x0C (12 bytes)
```
- `version`: Must be 0 (future versions are rejected)
- `use_state`: How the item was removed, if it was (see below)
- `flags`: Bit 0 = the item has not been used since it was downloaded; bits 2-5 = residency reason; bit 6 = like bit 0, but for processes that are not allowed to trigger downloads of dataless files (macOS 27.2). Only the low 8 bits are meaningful in macOS 27.2, and only the low 6 bits in earlier versions.
- `timestamp`: APFS timestamp (nanoseconds since epoch) of when the item was marked as freshly downloaded. Later use or removal does not update it.

This attribute is always 12 bytes and cannot be set from userland.

## Use States

{: style="margin-left: 0"}
Value | Description
------|------------
0 | No removal recorded. Reading, writing, or mapping the file does not change this value.
1 | Removed by the system, for example when purgeable space was reclaimed
2 | Removed explicitly, or purged as a single file
3-5 | Other reasons supplied by the component that requested the purge
6 | Not stored: used internally when an item stops being purgeable

Whether an item was ever used is recorded in `flags`, not here: once it has been used, bit 0 is clear.

## Residency Reasons

The `flags` field (bits 2-5) encodes why the file was speculatively downloaded. This allows the system to distinguish between different prefetch strategies and measure their effectiveness. APFS validates the range (0-6) but does not interpret the value; the semantic meanings are defined by the FileProvider framework:

{: style="margin-left: 0"}
Value | Name | Description
------|------|------------
1 | `recents` | Appeared in the user's recent-documents set
2 | `speculativeUpdates` | Background prefetch by the speculative-downloads subsystem
3 | `createdLocallyOrUserRequestedOnOlderBuild` | Legacy ambiguous reason from older builds
4 | `providerRequested` | The cloud provider extension requested materialization
5 | `createdLocally` | Created on this device (not downloaded)
6 | `userRequested` | The user explicitly triggered the download

## Lifecycle

1. **Tracking**: Files and directories in a tracked hierarchy carry `INODE_SPECULATIVE_TELEMETRY_ACTIVE`.

2. **Download**: When speculative content has been downloaded, the extended attribute is created with `use_state = 0`, the residency reason, the current timestamp, and bit 0 of `flags` set (not used yet).

3. **First use**: When the item is first used, bit 0 of `flags` is cleared (in macOS 27.2, bit 6 instead if the process is not allowed to trigger downloads). This is the key metric: speculative downloads that are used were useful.

4. **Removal**: When the item is purged or deleted, `use_state` records how, and both "not used yet" bits are cleared. If the item is deleted, the attribute goes with it. If a [purgeable item](/post/2026/12/22/APFS-Purgeable-Files) is only evicted, so that a dataless placeholder stays behind, the placeholder keeps the attribute, and `use_state` shows how the content was removed until it is downloaded again.

## Directory Integration

For directories with `INODE_MAINTAIN_DIR_STATS`, telemetry participation is tracked at the directory level in the `flags` of the expanded directory-statistics record (`j_dir_stats_expanded_val_t`): `0x1000` and `0x2000` (the latter new in macOS 27.2) appear to correspond to bits 0 and 6 of the extended attribute's `flags`, and mark a hierarchy in which nothing has been used yet. The 8-byte field at offset `0x18` of the same record is not a telemetry counter: it is the inode number of the directory that the statistics belong to. (Note that `0x100` in the directory-statistics flag set is also unrelated to telemetry: it marks a record whose totals are out of date and need to be recalculated.)

## Inode Extended Fields

Two legacy extended field types support telemetry:

{: style="margin-left: 0"}
Type | Value | Description
-----|-------|------------
INO_EXT_TYPE_SPEC_TELEMETRY_STATE | 20 | Legacy 2-byte field (read and immediately removed; superseded by the extended attribute)
INO_EXT_TYPE_SPEC_TELEMETRY_TRIGGER | 22 | 8-byte directory statistics key. Older versions add it to a purged directory that is waiting to be deleted, so that its contents can still be charged to the right statistics record (not used by the macOS 27.2 driver)

## Forensic Considerations

- The `com.apple.system.fs.speculative_telemetry` extended attribute reveals which files were speculatively downloaded and whether they were ever used.
- The timestamp gives the time of the download, not of the last access.
- The residency reason identifies the prefetch strategy that triggered the download.
- Items whose attribute still has bit 0 of `flags` set were downloaded but never used.

## Conclusion

Speculative telemetry gives APFS visibility into the effectiveness of speculative downloads. By recording whether an item was used before it was removed, the system can make informed decisions about which content to prefetch. For forensic analysis, these records can show which files were fetched on the user's behalf, when they arrived, and whether anything ever used them.
