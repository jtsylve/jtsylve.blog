---
layout: post
title: B-Trees (Part 2)
series: "APFS Internals"
series_part: 7
categories: [file-systems, apfs]
tags: [apfs, btrees, indexing]
last_modified_at: 2026-12-22
---

Mastering the skill of B-Tree traversal is essential in parsing information from APFS. Our [last post](/post/2022/12/08/APFS-BTrees) gave an overview of APFS B-Trees, their layout, and on-disk node structures.  Today, we will discuss applying that knowledge to perform enumeration and fast lookups of referenced objects.  

## Overview

Traversal of APFS B-Trees always starts at the _root node_, which can be identified by having the `BTNODE_ROOT` bit-flag set in the `btn_flags` field of its `btree_node_phys_t` header. Each B-Tree can only have a single root node. Root nodes only differ from the other nodes in that their storage space is slightly more limited to make room for the `btree_info_t` structure, which stores information about the entire tree.

You can visualize an APFS B-Tree as a root node on the highest level, branching downward for each generation of children. The nodes at the lowest level (level-zero) are called _leaf nodes_ and have the `BTNODE_LEAF` bit-flag in their header. Single-level B-Trees consist of a solitary node that is both a root and leaf node. Two-level B-Trees have a single root node whose immediate children are leaf nodes. B-Trees with more than two levels will have intermediary nodes that are neither root nor leaf nodes.

Unique, sortable keys reference each value in a B-Tree. The _key/value pairs_ (k/v) are kept sorted in a manner that is specific to how the tree is used. A new tree is a single node that is both the root and a leaf. When a node becomes full, it is split, and its parent references each child by storing a copy of the first key in the child, which is mapped to the child node’s _object identifier_ (`oid`). When the root node itself becomes full, its entries are moved to a new child node and the tree gains a level. The root always remains the same object. Nodes are not necessarily full or evenly filled.

## Enumerating B-Trees

APFS B-Tree nodes have three storage areas: the _table space_, the _key area_, and the _value area_.  The table space contains the table of contents, which stores the location of each key-value pair within the node. If the `BTNODE_FIXED_KV_SIZE` flag is set in the node’s header flags, the table of contents only stores offsets for keys and values. Otherwise, it also stores their lengths.

Identify the location of the table space within the node by reading the `btn_table_space` member of the node's header.  This table space begins at `btn_table_space.off` bytes after the node's header and is `btn_table_space.len` bytes in length.  The remaining storage space in the node is used for the key and value areas.  We will refer to this space collectively as the _k/v area_.  

_Remember: The k/v area is 0x28 bytes smaller in root nodes due to the btree info stored at the end._

The table of contents is an array of either type `kvoff_t` (for fixed-size k/v pairs) or `kvloc_t` elements.  Read the size of this array from the `btn_nkeys` field of the node header.  Each array element corresponds to a k/v pair.  Key offsets are relative to the beginning of the k/v area and value offsets from the end.  Enumerating through this array allows you to locate the data associated with each key and value in the node.

_NOTE: B-Trees with the `BTREE_ALLOW_GHOSTS` flag can sparsely populate values.  The value 0xFFFF stored in the offset field of an entry in the table of contents indicates that there is no associated value for a given key stored in the node._

Leaf nodes give direct access to values, so no further effort is required in these cases. For non-leaf nodes, the stored value is interpreted differently depending on whether the tree is hashed:

- **Standard (non-hashed) trees:** The value is a plain object identifier (`oid_t`) pointing to the child node.
- **Hashed trees** (used by [sealed volumes](/post/2022/12/20/APFS-Sealed-Volumes)): The value is a `btn_index_node_val_t` structure containing both a reference to the child node and a cryptographic hash of the child node's contents. The `binv_child_oid` stored in a hashed node is _relative_: add the object identifier of the tree's root node to it to get the child's actual object identifier. Only the bytes of the hash that are in use are stored, so the value is 8 bytes plus the size of the hash (40 bytes for SHA-256). During traversal of hashed trees, verify that the child's computed hash matches the stored hash to detect corruption or tampering.

The btree info may contain either the `BTREE_EPHEMERAL` or `BTREE_PHYSICAL` flags or neither. This indicates whether non-root nodes are _physical_, _ephemeral_, or _virtual objects_. Physical nodes can be directly addressed by their object identifiers. Ephemeral nodes need to be looked up using [Checkpoint Maps](/post/2022/12/07/APFS-Checkpoint-Maps). Virtual nodes require querying Object Maps (discussed in the next post). In all cases, locate each child node using the appropriate method and continue the enumeration process.

## Faster Lookups of Specific Values

We could use enumeration to look up a value by its key as with Checkpoint Maps, but that would require _linear time_. We can use the copies of the key information stored in non-leaf nodes for much faster _logarithmic-time_ lookups. When analyzing a non-leaf node, identify the key closest to, but not ordered after, the desired key. We can then continue the search by analyzing a specific child node without enumerating the rest of the node’s children. Because APFS B-Tree Nodes are optimized for minimal depth, we can identify a particular k/v pair with minimal enumeration.

## Headerless Nodes

Nodes in trees with the `BTREE_NOHEADER` flag have their 32-byte `obj_phys_t` header zeroed out. This is used in hashed trees (sealed volumes) where the header bytes would interfere with hash computation. When parsing these nodes, skip the header validation (checksum, type, oid) and rely instead on the parent node's stored hash for integrity verification.

## Sequential Insert Optimization

The `BTREE_SEQUENTIAL_INSERT` flag is a hint that new keys are usually added at the end of the tree. It changes how full nodes are split. Normally, a split divides the entries between the old and new nodes. When this flag is set and the new key belongs at the end of a full node, the existing entries stay where they are and only the new entry is placed in the new node. This keeps the nodes of trees with increasing keys densely packed. The flag has no effect on how a tree is parsed.

## Conclusion

Understanding the structure and traversal of APFS B-Trees is essential for effectively parsing information from this file system. We discussed methods for enumerating all values in linear time, performing faster logarithmic-time lookups, and the differences between standard and hashed tree traversal.

B-Trees are used in many ways in APFS. In the next post, we will discuss _Object Map_ B-Trees and how they can be used to access virtual objects.
