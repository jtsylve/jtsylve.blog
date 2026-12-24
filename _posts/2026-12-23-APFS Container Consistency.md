---
layout: post
title: Container Consistency
series: "APFS Internals"
series_part: 30
categories: [file-systems, apfs]
tags: [apfs, consistency, validation]
---

The earlier posts in this series describe each structure of an APFS container by itself. Many of their fields depend on each other: the same quantity is stored in one place and can be computed from another. This post collects those relations. They are useful for testing a parser, for judging whether a damaged container can be trusted, and for noticing that a container was changed by something other than APFS.

## Overview

The rules in this post come from Apple. The private `APFS.framework` of macOS 27.3.1 contains a container checker (`nx_check` and `btree_check`) that the kernel driver does not have. It walks the space manager, the reaper, all object maps, and the B-Trees of every volume, and reports each violation that it finds.

Two things should be kept in mind:

- **The checker does not run in practice.** It is part of the framework's own code for opening a container, but the functions in macOS 27.3.1 that open one all ask to skip it. I read it as a specification written by the people who wrote the file system, not as something that every Mac has verified. The rules below state what the code intends to check.
- **`fsck_apfs` is a separate program** with its own, more extensive checks.

What the kernel driver does is much more limited. When it mounts a container on external storage, it reads the chunk info blocks and those objects that were written by the last few transactions: unencrypted objects that are listed in the object maps, and nodes of the extent reference and snapshot metadata trees. If one of them cannot be read or has a bad checksum, the driver tries an older checkpoint.

All rules apply to a single [checkpoint](/post/2022/12/07/APFS-Checkpoint-Maps). Read the space manager, the reaper, and the free queues from the ephemeral objects that belong to the superblock you are checking, not from the newest copies on disk.

I tested the rules on a small container that was created and used by macOS 15.7, and it violated none of them. That container had one chunk info block, no snapshots, no encryption, and nothing waiting in the reaper, so the rules for chunk address blocks, reap lists, and deleted object map entries did not come into play.

## Transaction Identifiers

The space manager is written with every checkpoint, so its `o_xid` is an upper limit. The object headers of the chunk info blocks, chunk address blocks, object maps, and B-Trees must not contain a larger transaction identifier. The same limit applies to the entries of the free queues and to the mappings in the object maps. An object or entry with a larger one was written by a transaction that is not part of this checkpoint.

## Space Manager

The [space manager](/post/2026/06/02/APFS-Space-Manager) has the largest number of derived values. Divisions marked with ⌈ ⌉ are rounded up.

{: style="margin-left: 0"}
Field | Expected value
------|---------------
`sm_block_size` | `nx_block_size`
`sm_blocks_per_chunk` | 8 × block size (one bit per block in a bitmap of one block)
`sm_chunks_per_cib` | (block size − 40) / 32
`sm_cibs_per_cab` | (block size − 40) / 8
`sm_block_count` (main device) | `nx_block_count`
`sm_chunk_count` | ⌈block count / blocks per chunk⌉
`sm_cib_count` | ⌈chunk count / chunks per CIB⌉
`sm_cab_count` | ⌈CIB count / CIBs per CAB⌉, but 0 if the result is 1
`sm_free_count` | At most the block count

With 4096-byte blocks, this gives 32,768 blocks per chunk, 126 chunks per chunk info block (CIB), and 507 CIBs per chunk address block (CAB).

### Chunks

- The `cib_index` of each CIB and the `cab_index` of each CAB equal its position in the list. All of them are full except for the last one.
- `ci_addr` is the index of the chunk in the container multiplied by the blocks per chunk. `ci_block_count` equals the blocks per chunk, except in the last chunk. (Only the lower 20 bits of `ci_block_count` and `ci_free_count` hold the count.)
- `ci_xid` is not larger than the `o_xid` of the CIB that contains it.
- `ci_free_count` equals the number of zero bits in the chunk's bitmap. If `ci_bitmap_addr` is zero, the chunk has no bitmap and all of its blocks are free.
- The sum of all `ci_free_count` values equals `sm_free_count`. If `nx_blocked_out_prange` is set, free blocks inside that range are not counted.

Blocks in a free queue are still marked as used in the bitmaps, so they are not part of the free count.

### Internal Pool

The CIBs, CABs, and bitmaps are stored in the [internal pool](/post/2026/06/02/APFS-Space-Manager). Let U be the number of chunks, CIBs, and CABs added together, which is the number of blocks needed if every chunk has a bitmap.

- `sm_ip_block_count` is 3 × U. (Ignore the most significant bit of this field.)
- `sm_ip_bm_size_in_blocks` is the number of blocks needed for a bitmap with one bit per pool block, rounded up to a multiple of 64 bits.
- `sm_ip_bm_tx_multiplier` is at least 4.
- `sm_ip_bm_block_count` is `sm_ip_bm_tx_multiplier` × `sm_ip_bm_size_in_blocks`. (Ignore the most significant bit of this field.) It is limited to `0xFFFE` for very large containers.
- Every CIB and every chunk bitmap has an address inside the pool.
- The pool's own bitmaps use `sm_ip_bm_size_in_blocks` blocks of the bitmap area. The remaining blocks form the free list that starts at `sm_ip_bm_free_head`. Following the list must reach all of them exactly once and end at `sm_ip_bm_free_tail`, with `0xFFFF` as the last link. (The checker does not compare the end of the list with the tail. That part follows from the format.)

One relation connects the pool's bitmap to everything stored in it. The zero bits in the bitmap, plus the blocks in the pool's free queue, equal 2 × U plus the number of chunks without a bitmap. In other words, apart from the blocks that wait in the free queue, the pool contains one copy of each block that the space manager needs, and nothing else.

For example, the test container had 24 chunks, one CIB, and no CAB, so U is 25 and the pool has 75 blocks. The bitmap had 55 zero bits, and 16 blocks were in the free queue. 21 of the 24 chunks had no bitmap, and 55 + 16 = 2 × 25 + 21.

### Free Queues

- `sfq_count` equals the sum of the lengths of all entries in the queue's tree. An entry without a value has a length of 1.
- Entries with the same transaction identifier do not overlap.
- Entries of the internal pool's queue are entirely inside the pool. Entries of the main queue are inside the container and never include block 0.

## Reaper

- `nr_completed_id` is smaller than `nr_next_reap_id`.
- `nr_flags` contains `NR_BHM_FLAG`, which is always set. (The checker's message for a missing flag is "reaper needs more cowbell".)
- If `nr_head` is zero, so is `nr_tail`. Otherwise, following `nrl_next` from `nr_head` ends at `nr_tail`.
- If `nr_rlcount` is not zero, it is the number of reap list blocks.
- In each reap list block, `nrl_max` is (block size − 64) / 40 and `nrl_count` is not larger than that. `nrl_first`, `nrl_last`, and `nrl_free` are smaller than `nrl_max` or `0xFFFFFFFF`.

The structures are described in the post on the [Reaper](/post/2026/06/03/APFS-Reaper).

## Object Maps

These rules apply to the [object map](/post/2022/12/12/APFS-OMAP) of the container and to that of each volume:

- `om_tree_type` and `om_snapshot_tree_type` are `0x40000002` (a physical B-Tree). The checker also accepts `0x80000002` (an ephemeral one). The type of the snapshot tree only matters if `om_snapshot_tree_oid` is not zero.
- Mappings are sorted by object identifier, then by transaction identifier, and no key appears twice.
- `ov_size` is smaller than 1 MiB, and the range that starts at `ov_paddr` is inside the container.
- `ov_flags` contains no unknown bits.
- A mapping with `OMAP_VAL_DELETED` is never the first one of an object, and it is always the last one. An object identifier is not used again after it was deleted.
- `om_snap_count` is the number of records in the snapshot tree.

## B-Trees

All of the rules in this section apply to every tree. The structures are described in the post on [B-Trees](/post/2022/12/08/APFS-BTrees).

**The tree**

- `bt_key_count` is the number of entries in all leaf nodes, and `bt_node_count` is the number of nodes, including the root.
- In the leaf nodes, no key is longer than `bt_longest_key`, and no value is longer than `bt_longest_val`. The entries of index nodes do not count.

**Levels and order**

- Leaf nodes have level 0, and a child's level is always one less than that of its parent.
- Keys are in strictly ascending order in each node.
- The key of an index entry is equal to the first key of the child that it points to. All keys of the child are smaller than the next key in the parent.
- An index node has at least one entry, and the object identifiers of its children are not zero.

**The space inside a node**

- `btn_table_space.off` is 0. The table of contents has room for at least `btn_nkeys` entries. In nodes without `BTNODE_FIXED_KV_SIZE`, it has room for at least 8.
- The table of contents, the keys, the free space, and the values are inside the node and in this order. In the root node, the last 40 bytes belong to `btree_info_t`.
- Keys, values, free space, and the entries of the two free lists do not overlap.
- Each entry of a free list is at least 4 bytes long, because it has to hold the link to the next one. The entries together are not longer than the `len` of the list.
- Entries with a value offset of `0xFFFF` or `0xFFFE` have no value in the node.

The checker applies these rules to the free queues, to the object maps, and to the extent reference, snapshot metadata, and document identifier trees of each volume. It also checks the [file system tree](/post/2022/12/15/APFS-FSTrees), but only on volumes that are not encrypted. It does not look at what the records of a volume mean. It will not notice, for example, a directory entry without an inode.

## Forensic Considerations

- The Fletcher-64 checksum of an object only shows that the object was written completely. Anyone who edits a container can calculate a new checksum. The relations between objects take more work to preserve. Someone who marks a single block as free, for example, also has to change the free count of its chunk and the total in the space manager.
- A violation is not proof of tampering. Bugs, failing hardware, and third-party tools can cause them too. Check whether older checkpoints have the same problem to find out when it appeared.
- A larger transaction identifier than that of the space manager is a sign that data from different points in time was mixed, for example because the image was taken while the volume was in use.
- A parser that recovers data from damaged containers should not insist on these rules. It should record which ones were violated, so that the examiner knows how far the results can be trusted.
- The same rules show where to look for deleted records. Any part of a B-Tree node that does not belong to the header, the table of contents, a key, a value, or `btree_info_t` is unused and may contain old data.

## Conclusion

An APFS container describes itself more than once. Comparing these descriptions is a simple way to find errors in a parser and to detect damage that checksums do not reveal. In the next post, we will look at how APFS copies whole snapshots from one volume to another.
