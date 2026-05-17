# Q45 — XArray / Radix Tree: Store, Load, and Find

**Difficulty:** Hard
**Source:** Linux `lib/xarray.c` — `xa_store()`, `xa_load()`, `xa_find()`; replaced `lib/radix-tree.c` in Linux 4.20+
**Topic:** Radix tree, sparse array, page cache, tagged pointers, XArray

---

## 1. Problem Statement

Implement a simplified radix tree with **4-entry nodes** (2-bit stride per level) supporting:

```
xa_store(tree, index, value)  → insert or overwrite value at index;
                                 grow the tree height if needed
xa_load(tree, index)          → return value at index, or NULL if absent
xa_find(tree, start_index)    → return (index, value) of the first
                                 non-NULL slot with index >= start_index
```

### Constraints

- Nodes have exactly 4 slots (indices 0–3), addressed by 2 bits of the key per level.
- The tree grows upward automatically: when an index exceeds the current tree's addressable range, a new root node is allocated and the old root becomes its child.
- `xa_load` and `xa_find` must handle a sparse tree (most slots NULL).
- Demonstrate: store values at indices `[0, 3, 17, 255]`, then call `xa_find(start=10)`.
- Explain **tagged pointers**: how Linux encodes `internal node`, `direct value`, and `exceptional entry` in the low 2 bits of a pointer.
- Explain how the Linux **page cache** uses XArray: `mapping->i_pages` keyed by `(file_offset >> PAGE_SHIFT)`.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                 ┌──────────────────────────────────────┐
                 │   XArray / Radix Tree (operations)   │
                 └────────────────┬─────────────────────┘
                                  ▼
        ┌─────────────────────────────────────────────────┐
        │  XArray { head: *XANode | tagged-value | NULL,  │
        │           height: int }                         │
        └────────┬─────────────┬──────────────────┬───────┘
                 │             │                  │
        xa_store │    xa_load  │       xa_find    │
                 ▼             ▼                  ▼
        ┌────────────┐  ┌────────────┐  ┌─────────────────┐
        │ 1. compute │  │ descend    │  │ descend toward  │
        │    needed  │  │ from root: │  │ start_index;    │
        │    height  │  │ extract 2- │  │ on NULL slot,   │
        │ 2. grow    │  │ bit slot   │  │ advance to next │
        │    tree    │  │ index per  │  │ sibling subtree │
        │    (push   │  │ level;     │  │ (skipping NULL  │
        │    old root│  │ stop on    │  │ branches) until │
        │    as ch.0)│  │ NULL or    │  │ leaf with       │
        │ 3. descend,│  │ leaf       │  │ value found     │
        │    alloc   │  └────────────┘  └─────────────────┘
        │    missing │
        │    nodes   │
        │ 4. write   │
        │    leaf    │
        └────────────┘

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ Radix-tree height is O(log_F N) where F=fanout (4   │
  │ in this problem, 64 in Linux). Two keys at indices  │
  │ 0 and 10^9 share only the root path -- sparse keys  │
  │ pay ~zero memory for the unused subtrees.           │
  └─────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ The tree GROWS UPWARD: a new index outside the      │
  │ current addressable range causes a new root to be   │
  │ allocated with the OLD root as its slot[0]. The     │
  │ old subtree's interpretation is preserved by the    │
  │ height-relative bit decoding.                        │
  └─────────────────────────────────────────────────────┘
```

### What Is a Radix Tree?

A radix tree is a **trie on the binary (or n-ary) representation of integer keys**. Each level of the tree consumes a fixed number of bits (`SHIFT` bits) of the key, top-down. With 4-entry nodes (SHIFT=2) and a 64-bit key:

```
height 1 covers indices 0 .. 3          (2 bits)
height 2 covers indices 0 .. 15         (4 bits)
height 3 covers indices 0 .. 63         (6 bits)
height 4 covers indices 0 .. 255        (8 bits)
...
height k covers indices 0 .. 4^k - 1   (2k bits)
```

Linux's actual XArray uses **64-entry nodes** (6-bit strides), giving O(log₆₄ N) = O(N/6) height. This problem uses 4-entry nodes (2-bit strides) for clarity.

### Why a Radix Tree Instead of a Hash Map?

| Property           | Hash Map         | Radix Tree              |
|--------------------|------------------|-------------------------|
| Ordered iteration  | No               | Yes (in-order)          |
| Sparse storage     | Good             | Good                    |
| xa_find (next key) | O(n) scan        | O(log n) tree descent   |
| Range marks        | External bitmap  | Per-node bitmaps built-in |
| Worst-case lookup  | O(n) (collision) | O(log n) always         |

The page cache needs `xa_find` to locate the next dirty page in a range — that requires ordered traversal, which a hash map cannot provide efficiently.

### Tagged Pointers in Linux XArray

Every pointer stored in an XArray node slot carries metadata in its **low 2 bits** (always zero in a naturally aligned kernel pointer):

```
Low 2 bits = 0b00  → pointer to an internal xa_node (internal node)
Low 2 bits = 0b10  → direct value (small integer stored without allocation)
Low 2 bits = 0b11  → exceptional entry (e.g. swap entry, sibling pointer)
NULL (0x0)         → empty slot
```

The `xa_head` field of the XArray itself uses the same encoding:

```
xa_head = NULL              → tree is empty
xa_head & 0x2 == 0x2        → tree holds a single direct value at index 0
xa_head & 0x3 == 0b00       → pointer to root xa_node
```

### Page Cache Use of XArray

```
struct address_space {
    struct xarray  i_pages;   /* XArray of struct page* */
    ...
};

Key   = file_offset >> PAGE_SHIFT  (page index within file)
Value = struct page *              (pointer to the physical page frame)
```

Reading page at file offset `off`:
1. Compute `index = off >> PAGE_SHIFT`.
2. `xa_load(&mapping->i_pages, index)` — O(log N) walk.
3. If NULL: page fault; allocate page, read from disk, `xa_store`.
4. If non-NULL: page is in cache; map into user address space.

`xa_find` is used by `writeback_single_inode` to find the next dirty page in a given range without scanning all indices.

---

## 3. Visual Walkthrough

### Tree After Storing [0, 3, 17, 255]

With SHIFT=2 (4-entry nodes), height 4 covers 0..255.

```
Height 4 root (covers bits 7:6)
  slot[0] → node_A  (bits 5:4 = 0b00, covers 0..63)
  slot[1] → node_B  (bits 5:4 = 0b01, covers 64..127)   [NULL - not needed]
  slot[2] → node_C  (bits 5:4 = 0b10, covers 128..191)  [NULL - not needed]
  slot[3] → node_D  (bits 5:4 = 0b11, covers 192..255)

node_A (covers 0..63, bits 5:4):
  slot[0] → node_A0  (bits 3:2, covers 0..15)
  slot[1] → node_A1  (bits 3:2, covers 16..31)
  slot[2] → NULL
  slot[3] → NULL

node_A0 (covers 0..15, bits 3:2):
  slot[0] → node_A00 (bits 1:0, covers 0..3)
  slot[1] → NULL
  slot[2] → NULL
  slot[3] → NULL

node_A00 (leaf, bits 1:0):
  slot[0] → "val_0"   ← index 0
  slot[1] → NULL
  slot[2] → NULL
  slot[3] → "val_3"   ← index 3

node_A1 (covers 16..31, bits 3:2):
  slot[0] → node_A10 (bits 1:0, covers 16..19)
  slot[1..3] → NULL

node_A10 (leaf, bits 1:0):
  slot[0] → NULL
  slot[1] → "val_17"  ← index 17
  slot[2] → NULL
  slot[3] → NULL

node_D (covers 192..255, bits 5:4):
  slot[3] → node_D3   (bits 3:2, covers 252..255)
  slot[0..2] → NULL

node_D3 (bits 3:2):
  slot[3] → node_D33  (bits 1:0, covers 252..255)
  slot[0..2] → NULL

node_D33 (leaf, bits 1:0):
  slot[3] → "val_255" ← index 255
  slot[0..2] → NULL
```

### Bit Decomposition of Index 17 (binary 0b00010001)

```
Index 17 = 0b 00 01 00 01
                ^^ ^^ ^^ ^^
                L4 L3 L2 L1
                0  1  0  1

Level 4 (bits 7:6): slot[0]  → node_A
Level 3 (bits 5:4): slot[1]  → node_A1
Level 2 (bits 3:2): slot[0]  → node_A10
Level 1 (bits 1:0): slot[1]  → "val_17"
```

### xa_find(start=10): Walk to Find First Non-NULL >= 10

```
10 = 0b 00 00 10 10
          L4 L3 L2 L1

Start descent:
  Root slot[0] (L4=0) → node_A
  node_A slot[0] (L3=0) → node_A0
  node_A0 slot[2] (L2=2) → NULL  ← dead end at index 10..11

  Backtrack to node_A0: try slot[3] → NULL  ← dead end (12..15)
  Backtrack to node_A:  try slot[1] → node_A1  ← covers 16..31
  node_A1 slot[0] → node_A10
  node_A10 slot[0] → NULL  (index 16)
  node_A10 slot[1] → "val_17"  ← found!

Result: (index=17, value="val_17")
```

### State-Evolution: Tree Grows from Height 1 → 4

```
  ╔════════════════════════════════════════════════════════════╗
  ║   xa_store(0); xa_store(3); xa_store(17); xa_store(255)    ║
  ║   tree height grows monotonically                           ║
  ╚════════════════════════════════════════════════════════════╝

  After xa_store(0, val0):  HEIGHT=1
        ┌────┬────┬────┬────┐
   head→│ v0 │NULL│NULL│NULL│
        └────┴────┴────┴────┘   covers indices 0..3

  After xa_store(3, val3):  HEIGHT=1
        ┌────┬────┬────┬────┐
   head→│ v0 │NULL│NULL│ v3 │
        └────┴────┴────┴────┘

  After xa_store(17, val17):  HEIGHT=3 (need to address 16..19)
                                 ┌──────────────┐
                              head→ NEW ROOT (h3)
                                 ├──┬──┬──┬──┤
                                 │A │  │  │  │
                                 └┬─┴──┴──┴──┘
                                  ▼
                              ┌──┬──┬──┬──┐  (h2 node A)
                              │A0│A1│  │  │
                              └┬─┴┬─┴──┴──┘
                               │  │
                ┌──────────────┘  └─────────┐
                ▼ A0 (h1, idx 0..3)         ▼ A1 (h1, idx 16..19)
        ┌────┬────┬────┬────┐       ┌────┬────┬────┬────┐
        │ v0 │NULL│NULL│ v3 │       │NULL│v17 │NULL│NULL│
        └────┴────┴────┴────┘       └────┴────┴────┴────┘

   ※ wait: h2 nodes have h1 children covering blocks of 4 indices each.
   For index 17 with FANOUT=4 we actually need height >= 3 (4^3=64).
   The diagram above is conceptual; precise per-level slot decoding
   is in the dry-run section.

  After xa_store(255, val255):  HEIGHT=4 (need to address 192..255)
   ┌──────────────────────────────────┐
   ROOT (h4) covers 0..255
   slot[0]→ old subtree (covers 0..63)
   slot[3]→ NEW subtree D (covers 192..255)
            ↓
            D (h3): slot[3]→ D3 (h2): slot[3]→ D33 (h1):
            └─────────────────────────────────slot[3]=v255

  Visual progression:
          h=1:    □
          h=2:    □─□           (one extra root pushed)
          h=3:    □─□─□
          h=4:    □─□─□─□

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ Each height increment costs O(1) work: alloc one    │
  │ root, point its slot[0] to old root.  Existing      │
  │ child paths remain valid because index decoding is  │
  │ HEIGHT-RELATIVE (top bits indexed first).           │
  └─────────────────────────────────────────────────────┘
```

### xa_find(start=10) Walking Through NULL Slots

```
   ╔══════════════════════════════════════════════════╗
   ║  xa_find: WALK + SKIP NULL SUBTREES               ║
   ╚══════════════════════════════════════════════════╝

   Tree (height=4, after all inserts):
        ┌──────────────────┐
        │ ROOT  [A,_,_,D]  │   (slot 0 = A; slot 3 = D)
        └─┬─────────────┬──┘
          │             │
          A (h3)        D (h3)
          [A0,A1,_,_]   [_,_,_,D3]
          │  │              │
       A0(h2) A1(h2)        D3(h2)
       [A00,_,_,_] [A10,_,_,_] [_,_,_,D33]
        │            │            │
      A00(h1)      A10(h1)      D33(h1)
      [v0,_,_,v3]  [_,v17,_,_]  [_,_,_,v255]

   xa_find(10): start_index = 10 = 0b00_00_10_10

     L4 slot=0 ──▶ A   (descend)
     L3 slot=0 ──▶ A0  (descend)
     L2 slot=2 ──▶ NULL ◀─ DEAD END here!
        ─────────────────────────────────────────
        SKIP entire subtree:  advance idx to next L2-sibling
        next_idx = 12 (start of slot=3 at L2)
     L2 slot=3 ──▶ NULL ◀─ ANOTHER DEAD END
        ─────────────────────────────────────────
        L2 exhausted at A0. Advance to A's next L3 sibling.
        next_idx = 16 (start of L3 slot=1)
     L3 slot=1 ──▶ A1  (descend)
     L2 slot=0 ──▶ A10 (descend)
     L1 slot=0 ──▶ NULL  (idx=16 -> NULL)
        next_idx = 17
     L1 slot=1 ──▶ v17 ✓ FOUND

   Naive (per dry-run): linear scan idx=10,11,...,17 (8 xa_loads)
   Production xa_find: 4 descents + 2 sibling-advances ≈ O(log N)
```

### Trace Table — `xa_find(10)` Step by Step

```
  ┌─────┬──────┬──────┬───────────┬──────────────────┐
  │ stp │ lvl  │ slot │ candidate │ result           │
  │     │      │      │ index     │                  │
  ├─────┼──────┼──────┼───────────┼──────────────────┤
  │  1  │  4   │  0   │    10     │ -> A             │
  │  2  │  3   │  0   │    10     │ -> A0            │
  │  3  │  2   │  2   │    10     │ NULL: skip to 12 │
  │  4  │  2   │  3   │    12     │ NULL: skip to 16 │
  │     │  3+  │ adv  │           │ A0 done; -> 16   │
  │  5  │  3   │  1   │    16     │ -> A1            │
  │  6  │  2   │  0   │    16     │ -> A10           │
  │  7  │  1   │  0   │    16     │ NULL: 17         │
  │  8  │  1   │  1   │    17     │ v17 ✓            │
  └─────┴──────┴──────┴───────────┴──────────────────┘
```

### Mini-Example: 16-Index Tree (Height 2)

A small system with FANOUT=4, MAX_INDEX=15 to illustrate compactly:

```
  Operations: store(2,A), store(7,B), store(11,C)

  Index decode (height 2):
    idx 2  = 0b 00 10  -> root.slot[0].slot[2]
    idx 7  = 0b 01 11  -> root.slot[1].slot[3]
    idx 11 = 0b 10 11  -> root.slot[2].slot[3]

  Resulting tree:
        root (h=2)
        ┌──┬──┬──┬──┐
        │N0│N1│N2│  │
        └─┬┴─┬┴─┬┴──┘
          │  │  │
       ┌──┴┐ │  └─┐
       N0  N1     N2
   [_,_,A,_][_,_,_,B][_,_,_,C]

  xa_find(start=3):
    L2 slot=0 -> N0
    L1 slot=3 -> NULL   advance to 4
    L2 slot=1 (-> N1)
    L1 slot=0 -> NULL ; slot=1 -> NULL; slot=2 -> NULL
                                    slot=3 -> B  ✓ found at idx=7
```

### Edge Case — Store at Index 0

Linux's XArray special-cases the head pointer when only index 0 is
populated.  Conceptually:

```
  xa_store(0, value):
    if (xa->head == NULL && value fits in tagged-pointer encoding) {
      // Direct value: no node allocation
      xa->head = (void*)((uintptr_t)value | TAG_DIRECT);
      // (TAG_DIRECT = 0b10 in low bits)
      return;
    }
    // else: normal allocate-and-store path

  Visual:
                 head
                  ▼
              ┌───────┐
              │ value │ (tagged-direct, no node)
              └───────┘

  This optimization is heavily used by single-page mappings
  (struct address_space holding 1 page).  Avoids 1 alloc + 1 indirection.

  Consequence: xa_load(0) on a tagged-direct head returns the value
               directly without a tree descent.
```

### Edge Case — `xa_find` When Nothing Matches

```
  Tree contains entries at indices {0, 3, 17, 255}
  xa_find(start=256):  start > max_addressable (255 at h=4) -> return NOT_FOUND

  Tree contains entries at indices {255}  (just one)
  xa_find(start=0):   walks ALL NULL subtrees, returns (255, val255)
                      cost: O(height) sibling-advances, NOT O(255)

  Empty tree (head=NULL):
    xa_find(any) -> NOT_FOUND immediately, no descent.

  Pseudocode for not-found:
    if xa->head == NULL: return NOT_FOUND
    if start > max_index_for_height: return NOT_FOUND
    # else: descent will eventually exhaust all subtrees -> NOT_FOUND

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ "No match" is detected at the ROOT level -- we      │
  │ never descend if start exceeds the tree's range.    │
  │ This makes xa_find_marked extremely cheap on large  │
  │ but mostly-clean files.                             │
  └─────────────────────────────────────────────────────┘
```

### Comparison Table — XArray vs Hash Map vs B-Tree vs Sparse Array vs vEB

```
  ┌─────────────────┬────────┬────────┬────────┬────────┬────────┐
  │ Property        │ XArray │ HashMap│ B-Tree │ Sparse │ van-   │
  │                 │        │        │        │ Array  │ Emde-  │
  │                 │        │        │        │        │ Boas   │
  ├─────────────────┼────────┼────────┼────────┼────────┼────────┤
  │ Lookup time     │O(log_F │ O(1)   │ O(log  │ O(1)   │O(loglog│
  │                 │ N)     │ avg    │ N)     │ direct │  U)    │
  │                 │        │ O(N)WC │        │ idx    │        │
  │ Insert time     │O(log_F │ O(1)   │ O(log  │ O(1)   │O(loglog│
  │                 │ N)     │ amort  │ N)     │        │  U)    │
  │ next-key/find   │ O(log) │ O(N)   │ O(log) │ O(N)   │O(loglog│
  │ (after start)   │        │ scan   │        │ scan   │        │
  │ Range marks     │ ★★★★★  │ ★      │ ★★     │ ★      │ ★      │
  │ (XA_MARK_*)     │ built  │ aux    │ aux    │ aux    │ aux    │
  │                 │ in     │ bitmap │ bitmap │ bitmap │ bitmap │
  │ Sparse memory   │ ★★★★   │ ★★★★★  │ ★★★    │ ★      │ ★      │
  │ usage           │        │        │        │ O(U)   │ O(U)   │
  │ Iteration order │ key    │ none   │ key    │ key    │ key    │
  │                 │ order  │        │ order  │ order  │ order  │
  │ Cache friendly  │ ★★★★   │ ★★     │ ★★★★★  │ ★★★★★  │ ★★★    │
  │                 │ 64-ent │ chase  │ pack   │ array  │ rec    │
  │                 │ nodes  │ chain  │ block  │        │        │
  │ Concurrency     │ RCU    │ lock   │ lock   │ lock   │ lock   │
  │                 │ lock-  │ stripe │ /COW   │ free   │ free   │
  │                 │ free   │        │        │        │        │
  │ Used in         │ Linux  │ stl::  │ DBs    │ small  │ academ.│
  │                 │ page   │ unord. │ MySQL, │ C arr  │ rare   │
  │                 │ cache  │ map    │ Linux  │        │        │
  │                 │        │        │ FS dir │        │        │
  │ Best when       │ sparse,│ unord  │ disk   │ dense, │ small U│
  │                 │ ranged,│ key    │ block  │ small  │ static │
  │                 │ marked │ access │ pack   │ index  │ univ.  │
  └─────────────────┴────────┴────────┴────────┴────────┴────────┘

  Universe size U = key range; N = entries; F = node fanout (64 Linux)
```

---

## 4. Approach and Algorithm

### Data Structures

```
XANode:
    slots[4]    — array of 4 child pointers (node or value)
    shift       — how many bits this node's children cover
    offset      — which slot in parent points to this node

XArray:
    head        — pointer to root XANode (or direct value / NULL)
    height      — current tree height
```

### xa_store Algorithm

```
1. Determine required height for index:
   while (index >> (height * SHIFT)) > 0: height++
2. Grow tree: while tree.height < required:
     new_root = allocate node
     new_root.slots[0] = old_root
     tree.head = new_root
     tree.height++
3. Descend from root, allocating missing nodes:
     for level = height downto 1:
         bits = (index >> ((level-1) * SHIFT)) & MASK
         if node.slots[bits] is NULL (and level > 1):
             node.slots[bits] = allocate new node
         node = node.slots[bits]
4. node.slots[index & MASK] = value
```

### xa_load Algorithm

```
1. If tree is empty: return NULL
2. Descend from root:
     for level = height downto 1:
         bits = (index >> ((level-1) * SHIFT)) & MASK
         if node.slots[bits] is NULL: return NULL
         node = node.slots[bits]
3. return node.slots[index & MASK]
```

### xa_find Algorithm

```
1. Clamp start_index to tree's addressable range
2. Descend to start_index, but on NULL slot: advance index to
   next sibling, backtrack if no more siblings
3. At leaf: scan slots[start & MASK .. 3] for non-NULL
4. Return first non-NULL (index, value); or (NOT_FOUND) if none
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

#define SHIFT     2          /* bits consumed per level */
#define FANOUT    (1 << SHIFT)   /* 4 slots per node */
#define MASK      (FANOUT - 1)

typedef struct XANode {
    void          *slots[FANOUT];
    int            shift;    /* bits covered by each child of this node */
    int            offset;   /* slot index in parent that holds this node */
    struct XANode *parent;
} XANode;

typedef struct {
    XANode *head;    /* root node, or NULL */
    int     height;  /* current tree height (0 = empty) */
} XArray;

/* ---- Allocate a fresh node ---- */

static XANode *xa_alloc_node(int shift) {
    XANode *n = calloc(1, sizeof(XANode)); /* slots zeroed = all NULL */
    n->shift = shift;
    return n;
}

/* ---- Height needed to store index ---- */

static int xa_required_height(uint64_t index) {
    int h = 1;
    uint64_t max = FANOUT;   /* height 1 covers 0..FANOUT-1 */
    while (index >= max) { max <<= SHIFT; h++; }
    return h;
}

/* ---- Grow tree to accommodate index ---- */

static void xa_grow(XArray *xa, uint64_t index) {
    int needed = xa_required_height(index);
    while (xa->height < needed) {
        XANode *new_root = xa_alloc_node(xa->height * SHIFT);
        if (xa->head) {
            new_root->slots[0] = xa->head;   /* old root becomes first child */
            xa->head->parent   = new_root;
            xa->head->offset   = 0;
        }
        xa->head = new_root;
        xa->height++;
    }
}

/* ---- xa_store: insert value at index ---- */

void xa_store(XArray *xa, uint64_t index, void *value) {
    xa_grow(xa, index);

    XANode *node = xa->head;
    /* Descend height-1 levels; at each level allocate missing child nodes */
    for (int lvl = xa->height; lvl > 1; lvl--) {
        /* Bits to use at this level: top bits of remaining index */
        int shift_at_level = (lvl - 1) * SHIFT;
        int slot_idx = (int)((index >> shift_at_level) & MASK);
        if (node->slots[slot_idx] == NULL) {
            XANode *child = xa_alloc_node(shift_at_level - SHIFT);
            child->parent = node;
            child->offset = slot_idx;
            node->slots[slot_idx] = child;
        }
        node = (XANode *)node->slots[slot_idx];
    }
    /* At leaf node: use lowest SHIFT bits */
    node->slots[index & MASK] = value;
}

/* ---- xa_load: retrieve value at index ---- */

void *xa_load(XArray *xa, uint64_t index) {
    if (!xa->head) return NULL;
    /* Check if index is out of range */
    if (xa_required_height(index) > xa->height) return NULL;

    XANode *node = xa->head;
    for (int lvl = xa->height; lvl > 1; lvl--) {
        int shift_at_level = (lvl - 1) * SHIFT;
        int slot_idx = (int)((index >> shift_at_level) & MASK);
        if (node->slots[slot_idx] == NULL) return NULL;
        node = (XANode *)node->slots[slot_idx];
    }
    return node->slots[index & MASK];
}

/* ---- xa_find: first non-NULL slot >= start_index ---- */

/* Returns 1 on success (fills *out_index, *out_value), 0 if none found */
int xa_find(XArray *xa, uint64_t start, uint64_t *out_index, void **out_value) {
    if (!xa->head) return 0;

    uint64_t max_index = (1ULL << (xa->height * SHIFT)) - 1;
    if (start > max_index) return 0;

    /* Iterative search: advance through candidate indices */
    uint64_t idx = start;
    while (idx <= max_index) {
        void *v = xa_load(xa, idx);
        if (v != NULL) {
            *out_index = idx;
            *out_value = v;
            return 1;
        }
        /*
         * Optimization: when xa_load returned NULL, we could skip to the
         * next sibling subtree. For clarity this version increments by 1.
         * Production xa_find skips entire NULL subtrees in O(log N).
         */
        idx++;
    }
    return 0;
}

/* ---- Demo ---- */

int main(void) {
    XArray xa;
    memset(&xa, 0, sizeof(xa));

    /* Store values at sparse indices */
    xa_store(&xa, 0,   (void *)"val_0");
    xa_store(&xa, 3,   (void *)"val_3");
    xa_store(&xa, 17,  (void *)"val_17");
    xa_store(&xa, 255, (void *)"val_255");

    /* Load tests */
    printf("xa_load(0)   = %s\n", (char *)xa_load(&xa, 0));    /* val_0   */
    printf("xa_load(3)   = %s\n", (char *)xa_load(&xa, 3));    /* val_3   */
    printf("xa_load(17)  = %s\n", (char *)xa_load(&xa, 17));   /* val_17  */
    printf("xa_load(255) = %s\n", (char *)xa_load(&xa, 255));  /* val_255 */
    printf("xa_load(1)   = %s\n", xa_load(&xa, 1) ? "found" : "NULL"); /* NULL */

    /* xa_find starting from 10: should find index 17 */
    uint64_t found_idx;
    void    *found_val;
    if (xa_find(&xa, 10, &found_idx, &found_val))
        printf("xa_find(10)  = index=%llu value=%s\n",
               (unsigned long long)found_idx, (char *)found_val);

    return 0;
}
```

### Python

```python
SHIFT  = 2
FANOUT = 1 << SHIFT   # 4
MASK   = FANOUT - 1


class XANode:
    """A single internal node with FANOUT slots."""
    def __init__(self):
        self.slots = [None] * FANOUT   # None = empty slot


class XArray:
    """Simplified radix tree with FANOUT=4 (2-bit stride per level)."""

    def __init__(self):
        self.head   = None   # root XANode or None
        self.height = 0      # current tree height

    # ---- Internal helpers ----

    def _required_height(self, index: int) -> int:
        """Minimum height to address 'index'."""
        h, max_idx = 1, FANOUT
        while index >= max_idx:
            max_idx <<= SHIFT
            h += 1
        return h

    def _grow(self, index: int) -> None:
        """Increase tree height until index is addressable."""
        needed = self._required_height(index)
        while self.height < needed:
            new_root = XANode()
            if self.head is not None:
                new_root.slots[0] = self.head   # old root becomes child 0
            self.head   = new_root
            self.height += 1

    # ---- Public API ----

    def xa_store(self, index: int, value) -> None:
        """Store value at index, growing the tree if necessary."""
        self._grow(index)
        node = self.head
        # Descend height-1 levels, allocating missing nodes
        for lvl in range(self.height, 1, -1):
            shift_at_level = (lvl - 1) * SHIFT
            slot_idx = (index >> shift_at_level) & MASK
            if node.slots[slot_idx] is None:
                node.slots[slot_idx] = XANode()
            node = node.slots[slot_idx]
        # Leaf: store in lowest SHIFT bits
        node.slots[index & MASK] = value

    def xa_load(self, index: int):
        """Return value at index, or None if not present."""
        if self.head is None:
            return None
        if self._required_height(index) > self.height:
            return None
        node = self.head
        for lvl in range(self.height, 1, -1):
            shift_at_level = (lvl - 1) * SHIFT
            slot_idx = (index >> shift_at_level) & MASK
            if node.slots[slot_idx] is None:
                return None
            node = node.slots[slot_idx]
        return node.slots[index & MASK]

    def xa_find(self, start: int):
        """
        Return (index, value) for the first non-None slot >= start.
        Returns None if no such slot exists.
        Production xa_find skips NULL subtrees in O(log N); this
        version does a linear scan for clarity.
        """
        if self.head is None:
            return None
        max_index = (1 << (self.height * SHIFT)) - 1
        for idx in range(start, max_index + 1):
            v = self.xa_load(idx)
            if v is not None:
                return (idx, v)
        return None


# ---- Demo ----

if __name__ == "__main__":
    xa = XArray()
    xa.xa_store(0,   "val_0")
    xa.xa_store(3,   "val_3")
    xa.xa_store(17,  "val_17")
    xa.xa_store(255, "val_255")

    print(f"xa_load(0)   = {xa.xa_load(0)}")    # val_0
    print(f"xa_load(3)   = {xa.xa_load(3)}")    # val_3
    print(f"xa_load(17)  = {xa.xa_load(17)}")   # val_17
    print(f"xa_load(255) = {xa.xa_load(255)}")  # val_255
    print(f"xa_load(1)   = {xa.xa_load(1)}")    # None

    result = xa.xa_find(10)
    print(f"xa_find(10)  = index={result[0]} value={result[1]}")
    # Expected: index=17, value=val_17
```

---

## 6. Dry Run

### Insertions

```
Tree starts: head=None, height=0

xa_store(0, "val_0"):
  required_height(0) = 1
  Grow to height=1: head = new XANode()
  Descend 0 levels (height=1, loop doesn't execute)
  Leaf: head.slots[0 & 0b11] = "val_0"
  Tree: [val_0, None, None, None]  height=1

xa_store(3, "val_3"):
  required_height(3) = 1  (3 < 4)
  No growth needed.
  Leaf: head.slots[3] = "val_3"
  Tree: [val_0, None, None, val_3]  height=1

xa_store(17, "val_17"):
  required_height(17) = 3  (17 >= 16 → need height 3; 16 = 4^2)
  Grow height 1→2: new_root.slots[0] = old_root; head = new_root
  Grow height 2→3: new_root2.slots[0] = prev_root; head = new_root2
  Descend (height=3, lvl=3..2):
    lvl=3: shift=4, slot=(17>>4)&3 = 1 → allocate node_A1
    lvl=2: shift=2, slot=(17>>2)&3 = 0 → allocate node_A10
  Leaf (lvl=1): node_A10.slots[17&3=1] = "val_17"

xa_store(255, "val_255"):
  required_height(255) = 4  (255 >= 64 → height 3 insufficient; 256 = 4^4)
  Grow height 3→4: new_root3.slots[0] = prev_root; head = new_root3
  Descend:
    lvl=4: shift=6, slot=(255>>6)&3 = 3 → allocate node_D
    lvl=3: shift=4, slot=(255>>4)&3 = 3 → allocate node_D3 (wait: (255>>4)=15, &3=3 ✓)

    Check: 255 = 0b11111111
      bits 7:6 = 0b11 = 3   (lvl 4 slot)
      bits 5:4 = 0b11 = 3   (lvl 3 slot)
      bits 3:2 = 0b11 = 3   (lvl 2 slot)
      bits 1:0 = 0b11 = 3   (leaf slot)

    lvl=4: slot=3 → allocate node_D
    lvl=3: slot=3 → allocate node_D3
    lvl=2: slot=3 → allocate node_D33
  Leaf: node_D33.slots[3] = "val_255"
```

### xa_find(start=10)

```
index=10: xa_load(10)?
  height=4, required_height(10)=3 <= 4
  lvl=4: slot=(10>>6)&3=0 → root.slots[0] exists
  lvl=3: slot=(10>>4)&3=0 → node.slots[0] exists (covers 0..15)
  lvl=2: slot=(10>>2)&3=2 → NULL  → return None

index=11: xa_load(11)?
  same path: lvl=2 slot=(11>>2)&3=2 → NULL → None

index=12: lvl=2 slot=(12>>2)&3=3 → NULL → None
index=13: lvl=2 slot=(13>>2)&3=3 → NULL → None
index=14: lvl=2 slot=(14>>2)&3=3 → NULL → None
index=15: lvl=2 slot=(15>>2)&3=3 → NULL → None
index=16: lvl=3 slot=(16>>4)&3=1 → node_A1 exists
           lvl=2 slot=(16>>2)&3=0 → node_A10 exists
           leaf:  slot=16&3=0 → None → None
index=17: lvl=3 slot=1, lvl=2 slot=0, leaf slot=1 → "val_17" ✓

Result: (17, "val_17")
```

---

## 7. Complexity Analysis

| Operation   | Time       | Space  | Notes                                           |
|-------------|------------|--------|-------------------------------------------------|
| xa_store    | O(log_F N) | O(log_F N) | F=fanout; allocates at most `height` nodes  |
| xa_load     | O(log_F N) | O(1)   | Pure descent, no allocation                     |
| xa_find     | O(log_F N) | O(1)   | Production: skips NULL subtrees per level       |
| Space total | —          | O(K)   | K = number of stored keys; sparse paths share nodes |

**Linux XArray specifics:** With F=64 (6-bit stride) and 64-bit keys, maximum height = ceil(64/6) = 11. An xa_load touching a cached inode's page table visits at most 11 nodes — all likely hot in L1/L2 cache.

### Why Sparse Storage Is Efficient

Two keys at indices 0 and 10^9 share only the root node path. Unoccupied subtrees remain NULL — no node is allocated until a key falls within its range. Memory usage is proportional to the number of stored keys, not the key range.

---

## 8. Follow-up / Optimization

### Production xa_find: Skipping NULL Subtrees

The naive xa_find above increments the index by 1 on each miss, which is O(N) worst-case. Production Linux `xa_find` instead:
1. At each level, checks if the current slot is NULL.
2. If NULL, **advances index to the next slot at this level** (add `1 << (level * SHIFT)`).
3. Backtracks up the tree when a level's slots are exhausted.

This gives O(log N) per xa_find even in a maximally sparse tree.

### XArray Marks (xa_marks)

Each `xa_node` in Linux carries **3 mark bitmaps**, one per `XA_MARK_*` tag (e.g., `XA_MARK_DIRTY`, `XA_MARK_ACCESSED`):

```c
/* In struct xa_node: */
unsigned long  tags[XA_MAX_MARKS][XA_MAX_CHUNKS];
```

A mark bit at internal node N is set if **any** descendant leaf has that mark. This turns `xa_find_marked(tree, start, XA_MARK_DIRTY)` into a tree descent that prunes entire clean subtrees — critical for writeback performance.

### Replacing Radix Tree with XArray in Linux 4.20

The old `radix_tree_root` used `void *` slots and required external locking. XArray (`xarray.h`) adds:
- RCU-safe lockless reads via `xa_load` (no spinlock needed for read-only page lookups).
- Atomic `xa_cmpxchg` for lock-free insertions.
- `XA_STATE` cursor object for multi-step traversals without re-descending the tree.

### Thread Safety

Linux `xa_load` is safe to call under RCU read lock (no write lock needed). The tree nodes are freed via `call_rcu`, guaranteeing that a reader holding an RCU read lock will not see a freed node even if a concurrent writer removes it.

---

## 9. Connection to Production Code

`lib/xarray.c` (Linux kernel):

```c
/* xa_store: public API */
void *xa_store(struct xarray *xa, unsigned long index,
               void *entry, gfp_t gfp)
{
    /* ... calls xas_store() which:
     *   1. xas_expand()  -- grows tree height
     *   2. xas_descend() -- walks down, creating nodes
     *   3. stores entry in leaf slot                */
}

/* Page cache lookup (mm/filemap.c): */
struct page *find_get_page(struct address_space *mapping, pgoff_t offset)
{
    struct page *page;
    rcu_read_lock();
    page = xa_load(&mapping->i_pages, offset);  /* O(log N), lock-free */
    /* ... get page reference, handle exceptional entries ... */
    rcu_read_unlock();
    return page;
}
```

**Design rationale for the page cache:**
- `xa_load` under RCU allows millions of concurrent page lookups without any lock contention.
- `xa_find_marked(&mapping->i_pages, start, XA_MARK_DIRTY)` in `writeback_single_inode` skips clean pages in O(log N), enabling efficient dirty-page writeback even on files with millions of cached pages.
- The 64-entry node fanout means a 1 TB file (2^40 pages of 4 KB) needs at most ceil(40/6)=7 levels — 7 pointer dereferences to locate any page.
