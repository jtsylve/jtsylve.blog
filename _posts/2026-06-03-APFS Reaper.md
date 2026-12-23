---
layout: post
title: The Reaper
series: "APFS Internals"
series_part: 10
categories: [file-systems, apfs]
tags: [apfs, reaper, garbage-collection]
last_modified_at: 2026-12-22
---

In our [post on Containers](/post/2022/12/05/APFS-Containers), we introduced the Reaper as the subsystem responsible for garbage collection in APFS. The Reaper handles deletions that are too large to complete within a single transaction, such as deleting an entire volume or cleaning up after a snapshot deletion. In this post, we will examine the Reaper's on-disk structures and its multi-phase state machine.

## Overview

Each APFS container has exactly one Reaper, stored as an ephemeral object in the checkpoint data area. Its object identifier is recorded in the `nx_reaper_oid` field of the [NX Superblock](/post/2022/12/06/APFS-NX-Superblock). The Reaper runs in a dedicated kernel thread with a passive I/O policy, processing entries from a linked list of _reap list blocks_. When a handler cannot complete its work within a single transaction, it saves its progress in a state buffer and resumes in a new transaction.

## nx_reaper_phys_t

The top-level Reaper structure.

```cpp
typedef struct nx_reaper_phys {
    obj_phys_t nr_o;              // 0x00
    uint64_t nr_next_reap_id;    // 0x20
    uint64_t nr_completed_id;    // 0x28
    oid_t nr_head;               // 0x30
    oid_t nr_tail;               // 0x38
    uint32_t nr_flags;           // 0x40
    uint32_t nr_rlcount;         // 0x44
    uint32_t nr_type;            // 0x48
    uint32_t nr_size;            // 0x4C
    oid_t nr_fs_oid;             // 0x50
    oid_t nr_oid;                // 0x58
    xid_t nr_xid;                // 0x60
    uint32_t nr_nrle_flags;      // 0x68
    uint32_t nr_state_buffer_size; // 0x6C
    uint8_t nr_state_buffer[];   // 0x70
} nx_reaper_phys_t;
```
- `nr_o`: The object header (type `OBJECT_TYPE_NX_REAPER`, ephemeral)
- `nr_next_reap_id`: The identifier to assign to the next reap operation (initialized to 1)
- `nr_completed_id`: The identifier of the most recently completed reap operation
- `nr_head`: Object identifier of the first reap list block (zero if the Reaper has never been used)
- `nr_tail`: Object identifier of the last reap list block. The last block stays allocated after it is drained, so check `nrl_count` to tell whether anything is pending
- `nr_flags`: Reaper state flags (see below)
- `nr_rlcount`: Number of reap list blocks in the chain
- `nr_type`: The object type currently being reaped, including its storage flags
- `nr_size`: The size in bytes of the object being reaped
- `nr_fs_oid`: The volume object identifier associated with the current reap
- `nr_oid`: Object identifier of the object being reaped (zero when idle)
- `nr_xid`: Transaction identifier for the current operation
- `nr_nrle_flags`: Flags from the reap list entry being processed
- `nr_state_buffer_size`: Size of the state buffer in bytes
- `nr_state_buffer`: Variable-length buffer for handler progress state

The state buffer allows reap handlers to save their position across transaction boundaries. For a 4096-byte block, this buffer is 3984 bytes.

#### Reaper Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
NR_BHM_FLAG | 0x00000001 | Set when the Reaper is created
NR_CONTINUE | 0x00000002 | An object is partially reaped and requires continued processing

## Reap Lists

Reap list blocks form a singly linked list from `nr_head` to `nr_tail`. Each block contains an array of entries describing objects to be reaped.

```cpp
typedef struct nx_reap_list_phys {
    obj_phys_t nrl_o;                // 0x00
    oid_t nrl_next;                  // 0x20
    uint32_t nrl_flags;              // 0x28
    uint32_t nrl_max;                // 0x2C
    uint32_t nrl_count;              // 0x30
    uint32_t nrl_first;             // 0x34
    uint32_t nrl_last;              // 0x38
    uint32_t nrl_free;              // 0x3C
    nx_reap_list_entry_t nrl_entries[]; // 0x40
} nx_reap_list_phys_t;
```
- `nrl_o`: The object header (type `OBJECT_TYPE_NX_REAP_LIST`, ephemeral)
- `nrl_next`: Object identifier of the next reap list block in the chain, or zero
- `nrl_flags`: Reserved
- `nrl_max`: Maximum number of entries (calculated as `(block_size - 64) / 40`)
- `nrl_count`: Number of active entries
- `nrl_first`: Index of the first active entry, or `0xFFFFFFFF` if empty
- `nrl_last`: Index of the last active entry, or `0xFFFFFFFF` if empty
- `nrl_free`: Index of the first free entry slot, or `0xFFFFFFFF` if full

Within each block, two linked lists are threaded through the entry array using index chains: an active list of entries awaiting processing and a free list of available slots.

### nx_reap_list_entry_t

Each entry describes a single object to be reaped.

```cpp
typedef struct nx_reap_list_entry {
    uint32_t nrle_next;   // 0x00
    uint32_t nrle_flags;  // 0x04
    uint32_t nrle_type;   // 0x08
    uint32_t nrle_size;   // 0x0C
    oid_t nrle_fs_oid;    // 0x10
    oid_t nrle_oid;       // 0x18
    xid_t nrle_xid;       // 0x20
} nx_reap_list_entry_t;   // 0x28
```
- `nrle_next`: Index of the next entry in the chain, or `0xFFFFFFFF`
- `nrle_flags`: Entry flags (see below)
- `nrle_type`: The object type to reap, including its storage flags (the type itself is in the lower 16 bits)
- `nrle_size`: The size of the object in bytes
- `nrle_fs_oid`: Object identifier of the volume that owns the object (zero for container-level objects, and for a volume that is itself being deleted)
- `nrle_oid`: Object identifier of the object to reap
- `nrle_xid`: Transaction or reap identifier

#### Reap List Entry Flags

{: style="margin-left: 0"}
Name | Value | Description
-----|-------|------------
NRLE_VALID | 0x00000001 | The entry contains valid data
NRLE_REAP_ID_RECORD | 0x00000002 | Triggers a completion notification (updates `nr_completed_id`)
NRLE_CALL | 0x00000004 | Triggers the reap handler for the specified object
NRLE_COMPLETION | 0x00000008 | Marks the entry as a post-reap completion callback
NRLE_CLEANUP | 0x00000010 | The entry is for an object map that stays in use: remove the mappings of deleted snapshots instead of destroying the map

When an object is added to the Reaper, two entries are appended at the tail: a _call entry_ (`NRLE_VALID | NRLE_CALL`) that triggers the type-specific handler, and a _completion entry_ (`NRLE_VALID | NRLE_REAP_ID_RECORD`) that updates `nr_completed_id` when processed. For a volume, the completion entry also has `NRLE_CALL | NRLE_COMPLETION` set, which calls the volume's handler a final time to free the superblock. For snapshot cleanup, both entries also have `NRLE_CLEANUP` set.

A handler can queue further objects, such as a volume's object map or a B-Tree that the handler deletes. These sub-objects get a single call entry at the head of the list, so they are processed after the handler that queued them finishes and before its completion entry.

## Volume Deletion Phases

The most complex reap operation is deleting an entire volume. This proceeds through a sequence of phases (beginning at `APFS_REAP_PHASE_START` = 0, which transitions immediately to the snapshot phase), tracked in an `apfs_reap_state_t` stored in `nr_state_buffer`:

```cpp
typedef struct apfs_reap_state {
    uint64_t last_pbn;    // 0x00
    xid_t cur_snap_xid;   // 0x08
    uint32_t phase;       // 0x10
} __attribute__((packed)) apfs_reap_state_t;     // 0x14 (packed, no padding)
```
- `last_pbn`: Physical block number where extent reaping last paused
- `cur_snap_xid`: Transaction identifier of the snapshot currently being reaped
- `phase`: Current deletion phase (0-4)

### Phase 1: APFS_REAP_PHASE_SNAPSHOTS

All snapshots belonging to the volume are reaped, oldest first. For each one, the Reaper walks the extent reference tree, frees the physical extents recorded there, and deletes the tree, followed by the snapshot's file extent and per-file key rotation trees (if any) and its copy of the volume superblock. `cur_snap_xid` records the snapshot being processed and `last_pbn` the position in its extent reference tree. Unlike normal [snapshot deletion](/post/2022/12/28/APFS-Snapshot-Metadata), nothing is merged into a neighboring snapshot, because the whole volume is going away. When no snapshots remain, the snapshot metadata tree is deleted.

### Phase 2: APFS_REAP_PHASE_ACTIVE_FS

After all snapshots are gone, the active file system's extents are freed. The Reaper walks the volume's extent reference tree and frees all data extents owned by the volume. Progress is tracked by `last_pbn`. Supplemental trees are also destroyed: the sealed volume's file extent tree (`apfs_fext_tree_oid`, present when `APFS_INCOMPAT_SEALED_VOLUME` is set) and the per-file key upgrade/rotation tree (`apfs_pfkur_tree_oid`, present when `APFS_INCOMPAT_PFK_UPGRADE_ROTATION` is set).

### Phase 3: APFS_REAP_PHASE_DESTROY_OMAP

The volume's [Object Map](/post/2022/12/12/APFS-OMAP) is queued for destruction as a sub-object of the Reaper, with its own state tracking (`omap_reap_state_t`). The object map is not reaped yet. In the same transaction, the Reaper destroys the volume's metadata encryption state, drops its cached keys, and sets the object map, root tree, extent reference tree, snapshot metadata tree, and related identifiers in the volume superblock to zero. The object map itself is processed after this phase ends.

```cpp
typedef struct omap_reap_state {
    uint32_t omr_phase;  // 0x00
    uint32_t omr_pad;    // 0x04
    omap_key_t omr_ok;   // 0x08
} omap_reap_state_t;     // 0x18
```
- `omr_phase`: Current phase (`OMAP_REAP_PHASE_MAP_TREE` = 1, `OMAP_REAP_PHASE_SNAPSHOT_TREE` = 2)
- `omr_ok`: The last freed key, used to resume iteration after a transaction boundary

When a reap list entry has `NRLE_CLEANUP` set, the object map is not being destroyed. It is being cleaned after a snapshot deletion or revert, and the state buffer holds a different structure:

```cpp
typedef struct omap_cleanup_state {
    uint32_t omc_cleaning; // 0x00
    uint32_t omc_omsflags; // 0x04
    xid_t omc_sxidprev;    // 0x08
    xid_t omc_sxidstart;   // 0x10
    xid_t omc_sxidend;     // 0x18
    xid_t omc_sxidnext;    // 0x20
    omap_key_t omc_curkey; // 0x28
} omap_cleanup_state_t;    // 0x38
```
- `omc_cleaning`: Nonzero when the rest of the structure is valid
- `omc_omsflags`: The flags of the snapshots being removed
- `omc_sxidprev`, `omc_sxidnext`: The transaction identifiers of the snapshots before and after the range, or 0 and `0xFFFFFFFFFFFFFFFF` respectively if there is none
- `omc_sxidstart`, `omc_sxidend`: The range of snapshots being removed
- `omc_curkey`: The object map key where cleanup resumes

### Phase 4: APFS_REAP_PHASE_DONE

The volume's own handler is finished, but the deletion is not. The Reaper next processes the queued object map, which frees the blocks of every virtual object it maps, including the nodes of the file system tree. It then frees the nodes of the B-Trees that were queued in the earlier phases. Last, the completion entry frees the volume superblock and updates `nr_completed_id`.

## Crash Recovery

The Reaper's design guarantees crash-safe resumption. If the system crashes mid-reap:

1. The Reaper's ephemeral object is restored from the checkpoint. A nonzero `nr_oid` tells the Reaper that an object was in progress, and `NR_CONTINUE` in `nr_flags` tells it that the saved state in `nr_state_buffer` is valid.
2. On the next mount, the Reaper thread starts and enters a transaction.
3. Since `nr_oid` is already set, it skips entry dequeue and goes directly to handler dispatch.
4. The handler reads its saved state from `nr_state_buffer` and resumes where it left off.

This ensures that even multi-transaction deletions spanning many checkpoints will always complete, regardless of how many crashes occur during the process.

## Forensic Considerations

The Reaper is forensically significant because:

- **Partially reaped volumes** may still contain recoverable data. Check `nr_type` first, because it determines how to read `nr_state_buffer`. If it is the volume (`OBJECT_TYPE_FS`), the `phase` field shows how far deletion has progressed. If it is an object map (`OBJECT_TYPE_OMAP`) whose `nr_fs_oid` is the volume and `NRLE_CLEANUP` is not set in `nr_nrle_flags`, the volume's own phases are over. What remains is the object map, the objects it maps, the B-Trees that the earlier phases queued (such as the extent reference and snapshot metadata trees), and the volume superblock. Compare only the lower 16 bits of `nr_type`, because the field also holds the storage flags: the type of an object map is recorded as `0x4000000B`.
- **Deletion order** favors names over content. The Reaper frees file extents first and never walks the file system tree; the tree's nodes are freed only when the object map is reaped at the end. Inode and directory records can therefore remain readable after the file extents have been freed. Once phase 3 has run, the current volume superblock no longer points to its trees, so an older copy of the superblock is needed to find them, and on an encrypted volume the keys are needed as well.
- **The reap list** reveals which objects are pending deletion. A deleted volume's slot in `nx_fs_oid` is zeroed in the same transaction that queues it, but its identifier is still in the queue. The completion entry keeps it in `nrle_oid` (with `nrle_fs_oid` set to zero) until the whole deletion has finished; `nr_oid` holds it only while the volume's own handler is running.
- **The `nr_completed_id` and `nr_next_reap_id` fields** show how many top-level reap operations have been completed and queued. Sub-objects are not counted.
- **Free queue entries** from reaper-freed blocks retain their transaction identifiers, indicating when deletion occurred.

## Conclusion

The Reaper provides crash-safe, multi-transaction garbage collection for APFS. Its state machine design allows arbitrarily large deletions (entire volumes, snapshot cleanup, object map destruction) to proceed incrementally across as many transactions as needed, with guaranteed resumption after crashes. Combined with the [Space Manager's](/post/2026/06/02/APFS-Space-Manager) free queues, it ensures that block deallocation is always consistent and recoverable.
