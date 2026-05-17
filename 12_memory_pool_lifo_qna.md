# Q&A 12 — Memory Pool with LIFO Free List

**Source:** `core/kernel/qurt/kernel/src/pool.c`
**Difficulty:** Medium-Hard
**Topics:** Memory management, LIFO stack, lock-free programming, ABA problem, cache locality

---

## Table of Contents
1. Problem Statement
2. Understanding the Problem
3. Visual Walkthrough
4. Approach & Algorithm
5. Annotated Solution (C and Python)
6. Dry Run with Multiple Examples
7. Complexity Analysis
8. Follow-up / Optimization
9. Connection to Production Code

---

## 1. Problem Statement

Design a **fixed-size memory pool allocator** that:

- Pre-allocates a contiguous array of N equally-sized blocks at startup.
- Maintains a **LIFO (stack-based) free list** of available blocks.
- Supports two operations:
  - `alloc()` — remove and return the top block from the free list (O(1)).
  - `free(block)` — push a block back onto the head of the free list (O(1)).
- Explain the **ABA problem** that arises in a lock-free CAS implementation and how a tagged pointer solves it.

**Constraints:**
- Block size is fixed (e.g., 64 bytes).
- Pool capacity N is fixed at init time.
- Thread-safe version must use atomic operations, not mutex locks.
- No heap allocation after `pool_init()`.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  LIFO MEMORY POOL - END-TO-END LIFECYCLE                        │
└─────────────────────────────────────────────────────────────────┘

  ┌────────────────┐
  │ pool_init(N)   │   one-time setup at boot
  │ malloc(N*size) │
  └───────┬────────┘
          │
          ▼
  ┌──────────────────────────────────────────┐
  │ Build LIFO free list                     │
  │ for i = N-1 down to 0:                   │
  │   block[i].next = head; head = &block[i] │
  └───────┬──────────────────────────────────┘
          │
          ▼
  ┌──────────────────────────────────────────┐
  │ STEADY STATE: head ─▶ [B] ─▶ [B] ─▶ NULL │
  └───┬──────────────────────────────────┬───┘
      │                                  │
      ▼                                  ▼
  ┌─────────┐                       ┌─────────┐
  │ alloc() │                       │ free(p) │
  │ pop top │                       │ push top│
  │ O(1)    │                       │ O(1)    │
  └────┬────┘                       └────┬────┘
       │                                 │
       │  ┌──────────────────────────┐   │
       └─▶│ Concurrent: tagged CAS   │◀──┘
          │ on (ptr, version) word   │
          │ defeats ABA              │
          └──────────────────────────┘

  Cache benefit: just-freed block returns first → L1-hot
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The free block IS the list node - intrusive linkage │
│ means zero per-block bookkeeping overhead.          │
└─────────────────────────────────────────────────────┘

### Why a Memory Pool?

The general-purpose heap allocator (`malloc`/`free`) is powerful but comes with overhead:

```
General heap malloc flow:
  ┌────────────────────────────────────────────────┐
  │  Request 64 bytes                              │
  │  → search free list (O(log N) or O(N))         │
  │  → split block if needed                       │
  │  → update bookkeeping (header/footer cookies)  │
  │  → return pointer                              │
  └────────────────────────────────────────────────┘
  Typical cost: 100–1000 ns (plus lock contention)
```

A **memory pool** sidesteps all of this by:
1. Pre-allocating N identical blocks up front.
2. Keeping a simple linked list of free blocks.
3. Alloc = pop from list head. Free = push to list head.

```
Pool alloc flow:
  ┌────────────────────────────────────┐
  │  Request one block                 │
  │  → read head pointer (1 load)      │
  │  → advance head to head->next      │
  │  → return old head                 │
  └────────────────────────────────────┘
  Typical cost: 5–20 ns (no lock, no search)
```

### Why LIFO (Stack), Not FIFO (Queue)?

```
LIFO (stack):             FIFO (queue):
alloc → most recently     alloc → oldest freed block
        freed block

Cache effect:             Cache effect:
  Last freed block is       Oldest block may have been
  still warm in L1/L2.      evicted from cache.
  ↓                         ↓
  Cache hit on next use.    Cache miss more likely.
```

The kernel explicitly chooses LIFO because the last-freed block is the most cache-hot. This is the same reason CPython's `obmalloc` uses a LIFO freelist for small objects.

### The Free List Node Layout

Each free block repurposes its own first word as a "next" pointer:

```
Block memory when IN-USE:
  ┌──────────────────────────────────────┐
  │           user data (N bytes)        │
  └──────────────────────────────────────┘

Block memory when FREE (in free list):
  ┌──────────┬───────────────────────────┐
  │  *next   │   (rest is don't-care)    │
  └──────────┴───────────────────────────┘
     4/8 bytes (pointer to next free block)
```

This is called **intrusive linked list** — no separate node struct is needed; the block itself holds the pointer. Zero extra memory overhead.

---

## 3. Visual Walkthrough

### State-Evolution: Free-List Head Across alloc/free Operations

```
Stack-of-free-blocks visualization (head pointer + LIFO stack body).
Pool has 4 blocks: A, B, C, D (initially all free, head→D).

┌──────┬──────────────────────┬──────────────────┬───────────────┐
│ Op   │ free-list (top→bot)  │ head pointer     │ in-use set    │
├──────┼──────────────────────┼──────────────────┼───────────────┤
│ INIT │ [D]──[C]──[B]──[A]──⊥│ head ─▶ D        │ {}            │
│      │ TOP                  │                  │               │
├──────┼──────────────────────┼──────────────────┼───────────────┤
│      │                      │                  │               │
│alloc │     [C]──[B]──[A]──⊥ │ head ─▶ C        │ {D}           │
│ →D   │     TOP              │ returned: D      │               │
├──────┼──────────────────────┼──────────────────┼───────────────┤
│alloc │         [B]──[A]──⊥  │ head ─▶ B        │ {D, C}        │
│ →C   │         TOP          │ returned: C      │               │
├──────┼──────────────────────┼──────────────────┼───────────────┤
│free  │     [C]──[B]──[A]──⊥ │ head ─▶ C        │ {D}           │
│ (C)  │     TOP (cache-hot!) │                  │               │
├──────┼──────────────────────┼──────────────────┼───────────────┤
│alloc │         [B]──[A]──⊥  │ head ─▶ B        │ {D, C}        │
│ →C   │         TOP          │ returned: C ✓    │               │
│      │                      │ (LIFO: same block│               │
│      │                      │  we just freed)  │               │
└──────┴──────────────────────┴──────────────────┴───────────────┘

The "top of stack" pointer changes by exactly one link per operation.
```

### Step-by-Step Trace Table (Sequential Operations)

```
┌────┬───────────┬──────┬────────────────────┬──────────────┐
│ #  │ Operation │ free │ head→next chain    │ Returned     │
├────┼───────────┼──────┼────────────────────┼──────────────┤
│ 0  │ init      │ 4    │ D→C→B→A→⊥          │ -            │
│ 1  │ alloc()   │ 3    │ C→B→A→⊥            │ D            │
│ 2  │ alloc()   │ 2    │ B→A→⊥              │ C            │
│ 3  │ alloc()   │ 1    │ A→⊥                │ B            │
│ 4  │ alloc()   │ 0    │ ⊥                  │ A            │
│ 5  │ alloc()   │ 0    │ ⊥                  │ NULL ✗ EMPTY │
│ 6  │ free(A)   │ 1    │ A→⊥                │ -            │
│ 7  │ free(D)   │ 2    │ D→A→⊥              │ -            │
│ 8  │ alloc()   │ 1    │ A→⊥                │ D (LIFO)     │
└────┴───────────┴──────┴────────────────────┴──────────────┘
```

### Sequence Diagram: Producer alloc/use/free Timeline (Single Thread)

```
Time ──────────────────────────────────────────────────────────▶

Producer: ┌─alloc─┐         ┌─use B─┐    ┌─free B─┐
          │  pop  │         │       │    │  push  │
          │  →B   │         │ write │    │   B    │
          └───┬───┘         │ data  │    └────┬───┘
              │             └───┬───┘         │
              └─────────────────┴─────────────┘
                  block B held exclusively

Pool head:    D→C→B→A      C→B→A           C→B→A          B→C→B→A
              ▲                                            ▲
              before                                       after free
```

### Sequence Diagram: ABA Failure Timeline (Two Threads, No Versioning)

```
Time ────────────────────────────────────────────────────────▶

T1: read head=A  ............ stalled .................. CAS(A→B)
                                                         ✗ SUCCEEDS
                                                         (but B is
                                                          stale!)
T2:              alloc→A    alloc→B    free(A)
                 head=B     head=C     head=A→C

Pool head:  A→B→C→⊥  B→C→⊥  C→⊥      A→C→⊥  ─▶ T1's CAS:
                                                head=A ✓ (looks same)
                                                head←B
                                                ✗✗✗ B IS IN USE ✗✗✗
                                                CORRUPTION

With tagged pointer (ABA fixed):
T1: read (A,v=5)............................CAS((A,v=5)→(B,v=6))
                                                ✗ FAILS - actual
                                                  head=(A,v=8)
T2:           pop(v=6)  pop(v=7)  push(v=8)
              head=(B,5)head=(C,6)head=(A,8)

T1 retries with fresh read → safe.
```

### A) Initial Memory Layout After `pool_init(N=5, block_size=64)`

```
PHYSICAL MEMORY (contiguous array, 5 × 64 = 320 bytes):

  Base address: 0x1000
  ┌──────────┬──────────┬──────────┬──────────┬──────────┐
  │  Block 0 │  Block 1 │  Block 2 │  Block 3 │  Block 4 │
  │ 0x1000   │ 0x1040   │ 0x1080   │ 0x10C0   │ 0x1100   │
  │ [64 B]   │ [64 B]   │ [64 B]   │ [64 B]   │ [64 B]   │
  └──────────┴──────────┴──────────┴──────────┴──────────┘

FREE LIST (built from tail to head, so head = Block 4):

  head
   │
   ▼
  ┌──────────┬──────────┐
  │  0x10C0  │  "B4"    │   Block 4 (0x1100): next → Block 3
  │  (next)  │  (rest)  │
  └──────────┴──────────┘
       │
       ▼
  ┌──────────┬──────────┐
  │  0x1080  │  "B3"    │   Block 3 (0x10C0): next → Block 2
  └──────────┴──────────┘
       │
       ▼
  ┌──────────┬──────────┐
  │  0x1040  │  "B2"    │   Block 2 (0x1080): next → Block 1
  └──────────┴──────────┘
       │
       ▼
  ┌──────────┬──────────┐
  │  0x1000  │  "B1"    │   Block 1 (0x1040): next → Block 0
  └──────────┴──────────┘
       │
       ▼
  ┌──────────┬──────────┐
  │   NULL   │  "B0"    │   Block 0 (0x1000): next → NULL
  └──────────┴──────────┘

  Summary: head → [B4] → [B3] → [B2] → [B1] → [B0] → NULL
```

### B) `alloc()` and `free()` Calls — Head Pointer Changes

```
STATE 0 (initial):
  head → [B4] → [B3] → [B2] → [B1] → [B0] → NULL
  free_count = 5

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

alloc() call:
  1. Save node = head (= B4)
  2. head = node->next (= B3)
  3. Return B4 to caller
  
STATE 1 (after alloc → B4):
  head → [B3] → [B2] → [B1] → [B0] → NULL
  free_count = 4
  In-use: {B4}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

alloc() call:
  1. Save node = head (= B3)
  2. head = node->next (= B2)
  3. Return B3 to caller

STATE 2 (after alloc → B3):
  head → [B2] → [B1] → [B0] → NULL
  free_count = 3
  In-use: {B4, B3}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

free(B4) call:
  1. B4->next = head (= B2)
  2. head = B4

STATE 3 (after free(B4)):
  head → [B4] → [B2] → [B1] → [B0] → NULL
                  ↑
              B3 still in-use, skipped!
  free_count = 4
  In-use: {B3}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

alloc() call:
  Returns B4 (hot in cache — just freed!)
  
STATE 4:
  head → [B2] → [B1] → [B0] → NULL
  In-use: {B3, B4}
```

### C) LIFO Push and Pop Code

```c
// Node type: each free block's first word is treated as this struct
typedef struct node {
    struct node *next;
} node_t;

// Pool control structure
typedef struct {
    node_t  *head;      // top of free stack
    void    *mem;       // base of block array
    size_t   block_sz;  // bytes per block
    int      capacity;  // total blocks
    int      free_cnt;  // current free count
} pool_t;

// ─── LIFO push: prepend node to head ───────────────────────────
//
//  Before:  head → [X] → [Y] → NULL
//  After:   head → [node] → [X] → [Y] → NULL
//
void lifo_push(node_t **head_ptr, node_t *node) {
    node->next = *head_ptr;   // node points to current head
    *head_ptr  = node;        // head now points to node
}

// ─── LIFO pop: remove head node ────────────────────────────────
//
//  Before:  head → [node] → [X] → [Y] → NULL
//  After:   head → [X] → [Y] → NULL
//  Returns: node (or NULL if empty)
//
node_t *lifo_pop(node_t **head_ptr) {
    node_t *node = *head_ptr;        // grab current head
    if (node) *head_ptr = node->next; // advance head past node
    return node;                      // NULL if pool was empty
}
```

---

## 4. Approach & Algorithm

### Pool Initialization

```
pool_init(pool, N, block_size):
  1. Allocate contiguous array: mem = malloc(N * block_size)
  2. Build free list from index N-1 down to 0:
       for i = N-1 downto 0:
           node = (node_t*)(mem + i * block_size)
           lifo_push(&pool->head, node)
     → head ends up pointing to block 0 (first in array)
     → OR build 0..N-1 so head points to block N-1 (last)
  3. pool->free_cnt = N
```

### Alloc

```
alloc(pool):
  1. If pool->head == NULL: return NULL (pool exhausted)
  2. node = lifo_pop(&pool->head)
  3. pool->free_cnt--
  4. Return (void*)node (caller uses it as raw memory)
```

### Free

```
free(pool, ptr):
  1. node = (node_t*)ptr   (reinterpret user pointer as node)
  2. lifo_push(&pool->head, node)
  3. pool->free_cnt++
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>
#include <stdio.h>
#include <assert.h>

/* ── Types ─────────────────────────────────────────────────── */

typedef struct node {
    struct node *next;   /* intrusive: first word of each free block */
} node_t;

typedef struct {
    node_t  *head;       /* top of LIFO free stack                   */
    uint8_t *mem_base;   /* base pointer of block array              */
    size_t   block_sz;   /* bytes per block (>= sizeof(node_t))      */
    int      capacity;   /* total number of blocks                   */
    int      free_cnt;   /* how many blocks are currently free       */
} pool_t;

/* ── Init ───────────────────────────────────────────────────── */

/*
 * pool_init: set up a pool of `cap` blocks each `bsz` bytes.
 *
 * Memory layout after init:
 *
 *   mem_base
 *     │
 *     ▼
 *   ┌────┬────┬────┬────┐
 *   │ B0 │ B1 │ B2 │ B3 │   ...N blocks...
 *   └────┴────┴────┴────┘
 *
 *   Free list (head → B(N-1) → ... → B0 → NULL):
 *     We iterate i = N-1 down to 0 and push each block,
 *     so the final head == &B(N-1).  The last-in-array block
 *     sits at the top of the stack.
 */
int pool_init(pool_t *pool, int cap, size_t bsz) {
    /* block must be large enough to hold the "next" pointer */
    assert(bsz >= sizeof(node_t));

    pool->mem_base = (uint8_t *)malloc((size_t)cap * bsz);
    if (!pool->mem_base) return -1;  /* OOM */

    pool->head     = NULL;
    pool->block_sz = bsz;
    pool->capacity = cap;
    pool->free_cnt = cap;

    /* build free list from last block to first
     * so that head == last block (highest address)
     * and tail == first block (lowest address) */
    for (int i = cap - 1; i >= 0; i--) {
        node_t *node = (node_t *)(pool->mem_base + (size_t)i * bsz);
        node->next   = pool->head;  /* prepend */
        pool->head   = node;
    }
    return 0;
}

/* ── Alloc ──────────────────────────────────────────────────── */

/*
 * pool_alloc: pop the top block off the free stack.
 *
 *  Before:  head → [A] → [B] → [C] → NULL
 *  After:   head → [B] → [C] → NULL
 *  Returns: pointer to [A]'s memory (block_sz bytes usable)
 */
void *pool_alloc(pool_t *pool) {
    node_t *node = pool->head;
    if (!node) return NULL;          /* pool exhausted */

    pool->head = node->next;         /* advance head */
    pool->free_cnt--;

    /* clear the next pointer so user doesn't see stale data */
    node->next = NULL;
    return (void *)node;
}

/* ── Free ───────────────────────────────────────────────────── */

/*
 * pool_free: push a block back onto the head of the free stack.
 *
 *  Before:  head → [B] → [C] → NULL
 *  After:   head → [A] → [B] → [C] → NULL
 */
void pool_free(pool_t *pool, void *ptr) {
    if (!ptr) return;                /* ignore NULL */

    node_t *node = (node_t *)ptr;   /* reinterpret memory as node */
    node->next   = pool->head;      /* point to current head */
    pool->head   = node;            /* new head */
    pool->free_cnt++;
}

/* ── Destroy ────────────────────────────────────────────────── */

void pool_destroy(pool_t *pool) {
    free(pool->mem_base);
    memset(pool, 0, sizeof(*pool));
}

/* ── Demo ───────────────────────────────────────────────────── */

int main(void) {
    pool_t pool;
    pool_init(&pool, 5, 64);

    printf("free_cnt=%d\n", pool.free_cnt);  /* 5 */

    void *a = pool_alloc(&pool);  /* pops top */
    void *b = pool_alloc(&pool);
    printf("free_cnt=%d\n", pool.free_cnt);  /* 3 */

    pool_free(&pool, a);          /* a back on top (cache-hot) */
    void *c = pool_alloc(&pool);  /* gets a again */
    printf("a==%p, c==%p: %s\n", a, c, a == c ? "same block (LIFO)" : "different");

    pool_destroy(&pool);
    return 0;
}
```

### Lock-Free CAS Version (with ABA protection)

```c
#include <stdatomic.h>
#include <stdint.h>
#include <stdlib.h>

/*
 * Tagged pointer: pack a version counter into the unused high bits
 * (or use a struct with padding on 64-bit systems).
 *
 * On x86-64, user-space pointers only use 48 bits.
 * We can store a 16-bit version counter in bits [63:48].
 *
 *  63        48 47                              0
 *  ┌───────────┬──────────────────────────────────┐
 *  │  version  │         pointer (48 bits)         │
 *  └───────────┴──────────────────────────────────┘
 */

#define PTR_MASK   0x0000FFFFFFFFFFFFULL
#define VER_SHIFT  48

typedef _Atomic(uint64_t) tagged_ptr_t;

static inline uint64_t make_tagged(node_t *ptr, uint16_t ver) {
    return ((uint64_t)ver << VER_SHIFT) | ((uint64_t)(uintptr_t)ptr & PTR_MASK);
}

static inline node_t *get_ptr(uint64_t tp) {
    return (node_t *)(uintptr_t)(tp & PTR_MASK);
}

static inline uint16_t get_ver(uint64_t tp) {
    return (uint16_t)(tp >> VER_SHIFT);
}

/*
 * Lock-free push:
 *   Loop until CAS succeeds.
 *   Each attempt bumps the version so ABA is detected.
 */
void lf_push(tagged_ptr_t *head, node_t *node) {
    uint64_t old_tp, new_tp;
    do {
        old_tp     = atomic_load_explicit(head, memory_order_acquire);
        node->next = get_ptr(old_tp);                        /* link node */
        new_tp     = make_tagged(node, get_ver(old_tp) + 1); /* bump ver  */
    } while (!atomic_compare_exchange_weak_explicit(
                 head, &old_tp, new_tp,
                 memory_order_release,
                 memory_order_relaxed));
}

/*
 * Lock-free pop:
 *   Read head, try to swing it to head->next.
 *   Version counter prevents ABA false success.
 */
node_t *lf_pop(tagged_ptr_t *head) {
    uint64_t old_tp, new_tp;
    node_t  *node;
    do {
        old_tp = atomic_load_explicit(head, memory_order_acquire);
        node   = get_ptr(old_tp);
        if (!node) return NULL;                               /* empty */
        new_tp = make_tagged(node->next, get_ver(old_tp) + 1);
    } while (!atomic_compare_exchange_weak_explicit(
                 head, &old_tp, new_tp,
                 memory_order_release,
                 memory_order_relaxed));
    return node;
}
```

### Python Implementation

```python
"""
Memory pool with LIFO free list — Python implementation.
Uses a plain list as the backing store (simulates contiguous array).
"""

class Block:
    """
    Represents one pool block.
    In C this would be raw memory; here we wrap it in an object.
    The `next` field is the intrusive free-list pointer.
    """
    def __init__(self, idx: int, size: int):
        self.idx   = idx          # block index (for display)
        self.size  = size         # usable bytes (simulated)
        self.data  = bytearray(size)  # the actual payload
        self.next  = None         # free-list link (None == end)
        self.in_use = False       # for debug/display

    def __repr__(self):
        state = "IN-USE" if self.in_use else "FREE"
        return f"Block[{self.idx}]({state})"


class MemPool:
    """
    Fixed-size memory pool with LIFO (stack) free list.

    Usage:
        pool = MemPool(capacity=5, block_size=64)
        b = pool.alloc()   # returns a Block or None
        pool.free(b)       # returns it to the pool
    """

    def __init__(self, capacity: int, block_size: int):
        assert block_size >= 8, "block_size must be at least pointer-sized"
        self.capacity   = capacity
        self.block_size = block_size

        # Allocate all blocks contiguously (simulated with a list)
        self._blocks = [Block(i, block_size) for i in range(capacity)]

        # Build free list: iterate from last block to first
        # so head ends up pointing at block[capacity-1]
        self._head = None
        for i in range(capacity - 1, -1, -1):
            self._push(self._blocks[i])
        self._free_cnt = capacity

    # ── Internal push / pop ──────────────────────────────────

    def _push(self, block: Block):
        """LIFO push: prepend block to free list head."""
        block.next  = self._head   # block → old head
        self._head  = block        # head → block

    def _pop(self) -> 'Block | None':
        """LIFO pop: remove and return the head block."""
        node = self._head
        if node:
            self._head = node.next  # advance head
            node.next  = None       # unlink (clean)
        return node

    # ── Public API ───────────────────────────────────────────

    def alloc(self) -> 'Block | None':
        """
        Allocate one block.

        Before: head → [B4] → [B3] → ... → NULL
        After:  head → [B3] → ... → NULL
        Returns B4
        """
        block = self._pop()
        if block is None:
            return None  # pool exhausted
        block.in_use = True
        self._free_cnt -= 1
        return block

    def free(self, block: Block):
        """
        Return block to the pool.

        Before: head → [B3] → ... → NULL
        After:  head → [B4] → [B3] → ... → NULL
        """
        if block is None:
            return
        assert block.in_use, "Double-free detected!"
        block.in_use = False
        block.data   = bytearray(self.block_size)  # zero on free
        self._push(block)
        self._free_cnt += 1

    # ── Diagnostics ──────────────────────────────────────────

    def dump(self):
        """Print the current free list and pool state."""
        print(f"\nMemPool: capacity={self.capacity}, free={self._free_cnt}, "
              f"in_use={self.capacity - self._free_cnt}")

        # Walk free list
        chain = []
        node = self._head
        while node:
            chain.append(f"B{node.idx}")
            node = node.next
        chain.append("NULL")
        print("  Free list: head → " + " → ".join(chain))

        # Show all blocks
        for b in self._blocks:
            status = "IN-USE" if b.in_use else "free"
            print(f"  Block[{b.idx}]: {status}")


# ── Demo ─────────────────────────────────────────────────────

if __name__ == "__main__":
    pool = MemPool(capacity=5, block_size=64)
    pool.dump()

    print("\n--- alloc() × 2 ---")
    a = pool.alloc()
    b = pool.alloc()
    pool.dump()

    print(f"\n--- free(B{a.idx}) ---")
    pool.free(a)
    pool.dump()

    print(f"\n--- alloc() (expect B{a.idx} again — LIFO) ---")
    c = pool.alloc()
    print(f"  Got: B{c.idx}  (same as freed B{a.idx}? {c is a})")
    pool.dump()
```

---

## 6. Dry Run with Multiple Examples

### Mini-Example: 2-Block Pool

```
The smallest non-trivial pool. Easy to memorize.

pool_init(2, 64):
  head ─▶ [B1] ─▶ [B0] ─▶ ⊥        free=2

p = alloc()       → p=B1, head ─▶ [B0] ─▶ ⊥        free=1
q = alloc()       → q=B0, head ─▶ ⊥                free=0
r = alloc()       → r=NULL (POOL EMPTY)            free=0
free(p)           → head ─▶ [B1] ─▶ ⊥              free=1
free(q)           → head ─▶ [B0] ─▶ [B1] ─▶ ⊥      free=2
                                  (B0 on top - LIFO!)

Note: free order matters for what comes back next:
  pool_init                             head ─▶ B1 ─▶ B0
  free(B1) only after alloc both        head ─▶ B1 ─▶ B0  (same)
  free(B0) only after alloc both        head ─▶ B0 ─▶ B1  (reversed!)
```

### Edge Case: Pool Full / Empty Boundaries

```
EDGE CASE 1 - Empty pool (alloc when free=0):
  head ─▶ ⊥    free=0
  alloc() → check head==NULL → return NULL
  Caller MUST handle NULL (no exception thrown).

EDGE CASE 2 - Full pool (free of last in-use block):
  head ─▶ ⊥                free=0   in_use={A,B}
  free(B) → head ─▶ B ─▶ ⊥ free=1
  free(A) → head ─▶ A ─▶ B ─▶ ⊥  free=2 (FULL)
  Now: free=capacity, all blocks back on free list.

EDGE CASE 3 - Double-free (BUG, but how the structure responds):
  head ─▶ A ─▶ B ─▶ ⊥                  free=2
  free(A) → A.next = head(=A) → CYCLE!
            head ─▶ A ─▶ A ─▶ A ...   ✗ CORRUPTED
  Detection: in_use flag check (debug build) or canary patterns.

EDGE CASE 4 - free(NULL):
  Standard practice: silently ignore (matches libc free()).
    if (!ptr) return;
  Avoids NULL deref while allowing cleanup paths to free unconditionally.

EDGE CASE 5 - Capacity = 1 (single block):
  head ─▶ B0 ─▶ ⊥
  alloc() → head ─▶ ⊥, return B0
  alloc() → return NULL
  free(B0) → head ─▶ B0 ─▶ ⊥
  Confirms LIFO algorithm degenerates correctly.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The ABA problem is invisible without a version tag  │
│ - the pointer alone cannot distinguish "same block, │
│ never moved" from "popped, used, freed back".       │
└─────────────────────────────────────────────────────┘

### Tradeoff Comparison: LIFO Pool vs Slab vs Buddy Allocator

```
┌──────────────────┬─────────┬───────────┬──────────┬─────────────┐
│ Allocator        │ Sizes   │ alloc/free│ Fragment.│ Use case    │
├──────────────────┼─────────┼───────────┼──────────┼─────────────┤
│ LIFO Pool        │ Single  │ O(1)      │ None     │ Fixed-size  │
│ (this Q&A)       │ size N  │ ~5 ns     │ (uniform)│ msg buffers │
│                  │ only    │           │          │ kernel objs │
├──────────────────┼─────────┼───────────┼──────────┼─────────────┤
│ Slab Allocator   │ Multi   │ O(1) per  │ Internal │ Linux kernel│
│ (one pool per    │ size    │ size      │ (rounded │ kmem_cache  │
│ size class)      │ class   │ class     │  up)     │ (any obj)   │
├──────────────────┼─────────┼───────────┼──────────┼─────────────┤
│ Buddy System     │ 2^k     │ O(log N)  │ Internal │ Linux page  │
│                  │ block   │ split/    │ (up to   │ allocator   │
│                  │ sizes   │ merge     │ 50%)     │ FreeBSD VM  │
├──────────────────┼─────────┼───────────┼──────────┼─────────────┤
│ General malloc   │ Any     │ O(log N)  │ External │ Default     │
│ (dlmalloc/glibc) │         │ ~50-200ns │ + intern.│ (heap)      │
├──────────────────┼─────────┼───────────┼──────────┼─────────────┤
│ Stack alloc      │ Any     │ O(1)      │ None     │ Bulk free   │
│ (arena/bump)     │         │ pointer++ │ but no   │ (parser AST,│
│                  │         │           │ free!    │ per-request)│
└──────────────────┴─────────┴───────────┴──────────┴─────────────┘

Decision tree:
  Single fixed size, high frequency       → LIFO Pool (this Q&A)
  Several fixed sizes, kernel objects     → Slab
  Page-level memory, OS-internal          → Buddy
  Variable sizes, general application     → malloc/jemalloc/tcmalloc
  Bulk freed at once (request scope)      → Arena/bump
```

### Example 1: Basic alloc/free sequence (N=4)

```
INITIAL STATE:
  Blocks: [B0 @ 0x1000] [B1 @ 0x1040] [B2 @ 0x1080] [B3 @ 0x10C0]
  
  head
   ↓
  [B3|→B2] → [B2|→B1] → [B1|→B0] → [B0|NULL]
  free=4

──────────────────────────────────────────────────────────────
STEP 1: x = alloc()
  pop head=B3, head becomes B2
  
  head
   ↓
  [B2|→B1] → [B1|→B0] → [B0|NULL]
  free=3    in-use: {B3}
  returns: B3

──────────────────────────────────────────────────────────────
STEP 2: y = alloc()
  pop head=B2, head becomes B1
  
  head
   ↓
  [B1|→B0] → [B0|NULL]
  free=2    in-use: {B3, B2}
  returns: B2

──────────────────────────────────────────────────────────────
STEP 3: z = alloc()
  pop head=B1, head becomes B0
  
  head
   ↓
  [B0|NULL]
  free=1    in-use: {B3, B2, B1}
  returns: B1

──────────────────────────────────────────────────────────────
STEP 4: free(y)  [free B2]
  B2->next = head (B0)
  head = B2

  head
   ↓
  [B2|→B0] → [B0|NULL]
  free=2    in-use: {B3, B1}
  Note: B2 is now at the TOP — next alloc gets B2 (cache-hot)

──────────────────────────────────────────────────────────────
STEP 5: w = alloc()
  pop head=B2 (the block we just freed — LIFO!)
  returns: B2  ← cache warm!
  
  head
   ↓
  [B0|NULL]
  free=1    in-use: {B3, B1, B2}
```

### Example 2: Pool Exhaustion

```
INITIAL: head → [B1] → [B0] → NULL, free=2

alloc() → B1, free=1
alloc() → B0, free=0
alloc() → NULL  ← pool exhausted!

  head
   ↓
  NULL   (no blocks available)

Caller must handle NULL return:
  void *ptr = pool_alloc(&pool);
  if (!ptr) {
      // backpressure: block caller, or return error
      handle_oom();
  }
```

### Example 3: ABA Problem (lock-free scenario)

```
SETUP: 3 blocks A, B, C. Free list: head → A → B → C → NULL

Thread 1 starts pop:
  Reads old_tp = (A, ver=7)
  Computes new_tp = (B, ver=8)
  ... preempted before CAS ...

Thread 2 runs:
  pop() → removes A.  head → B → C → NULL
  pop() → removes B.  head → C → NULL
  // Thread 2 now uses block A for something, then frees it:
  free(A):  head → A → C → NULL

Now the list is:  head → A → C → NULL
                              ↑ B is GONE from list!

Thread 1 resumes:
  Attempts CAS(head, old=A_ver7, new=B_ver8)
  head currently = A (ver doesn't match because we use tagged ptr)
  
  Without versioning:
    head == A? YES! CAS succeeds!
    head = B   ← BUT B was popped by Thread 2 and is in use!
    head → B → [garbage]   ← CORRUPTION!
    
  With tagged pointer (version counter):
    old_tp = (ptr=A, ver=7)
    head   = (ptr=A, ver=9)  ← version changed twice (pop, push)
    CAS fails! Thread 1 retries.
    Retries with fresh read of head.
    All good.

TAGGED POINTER DIAGRAM:
  
  64-bit tagged pointer layout:
  ┌────────────────┬────────────────────────────────────────────────┐
  │  version[63:48]│               pointer [47:0]                   │
  │   16 bits      │                  48 bits                       │
  └────────────────┴────────────────────────────────────────────────┘
  
  Initial:   (ptr=A, ver=7)
  After 2 pops + 1 push: (ptr=A, ver=10)   ← version is different!
  
  CAS compares the ENTIRE 64-bit word atomically:
    (ptr=A, ver=7) ≠ (ptr=A, ver=10)  → CAS fails → retry → correct!
```

---

## 7. Complexity Analysis

```
Operation      Time         Space
──────────────────────────────────────────────────────────────
pool_init()    O(N)         O(N * block_size)  — one malloc
alloc()        O(1)         O(1)               — pop head
free()         O(1)         O(1)               — push head
pool_destroy() O(1)         O(1)               — one free

Comparison with general malloc:
  malloc()     O(log N)     O(1) overhead per block
  free()       O(log N)     (coalescing, bookkeeping)

Memory overhead:
  Per block:  sizeof(node_t*) = 8 bytes used as "next" when free
              This memory is reclaimed when block is in-use
  Control:    sizeof(pool_t) ≈ 32 bytes total (constant)

Cache behavior:
  LIFO alloc: L1 hit rate ≈ 90%+ for workloads with short lifetimes
  FIFO alloc: L1 hit rate depends on reuse distance (much lower)
```

---

## 8. Follow-up / Optimization

### Q: What if we need multiple block sizes?

```
Use one pool per size class (slab allocator pattern):

  pool_8   (blocks of  8 bytes, N=1024)
  pool_16  (blocks of 16 bytes, N=512)
  pool_64  (blocks of 64 bytes, N=256)
  pool_256 (blocks of 256 bytes, N=64)

alloc(size):
  idx = ceil_log2(size) - 3   // map size → pool index
  return pool_alloc(&pools[idx])
```

### Q: What about thread safety without CAS?

```
Option 1: One pool per thread (no sharing)
  → zero contention, fastest, but wastes memory

Option 2: Per-thread cache + global pool
  Each thread has a small local LIFO (say 4 blocks).
  Overflow/underflow goes to the global pool with a lock.
  
  Thread-local cache:
    fast path: local_head non-NULL → pop locally (no lock)
    slow path: local_head == NULL → refill from global (lock)

  This is exactly what TCMalloc and jemalloc do.
```

### Q: How to detect use-after-free?

```c
// Poison freed blocks with a canary pattern
void pool_free(pool_t *pool, void *ptr) {
    node_t *node = (node_t *)ptr;
    // Fill with 0xDEADBEEF pattern after the next pointer
    memset((uint8_t*)ptr + sizeof(node_t),
           0xAB,
           pool->block_sz - sizeof(node_t));
    node->next  = pool->head;
    pool->head  = node;
    pool->free_cnt++;
}
```

### Q: What is the maximum safe pool size?

```
Constraint: free_cnt must fit in a machine word (trivially satisfied).
Real constraint: startup latency for pool_init().

Initializing N=1,000,000 blocks × 64 bytes = 64 MB:
  Loop iterations: 1,000,000 (each is: pointer write + head update)
  Time at 1 ns/iter ≈ 1 ms  — acceptable for kernel init
  
For very large pools, init can be lazy (only link blocks when first freed).
```

---

## 9. Connection to Production Code

### QURTK `vpool` / `pool.c`

In the QuRT Real-Time OS kernel (`core/kernel/qurt/kernel/src/pool.c`), memory pools manage `mem_t` structs (virtual address descriptors, physical page records, etc.):

```c
// Simplified from QURTK pool.c

typedef struct mem_node {
    struct mem_node *next;   // intrusive free-list pointer
    // ... rest of mem_t data ...
} mem_t;

typedef struct {
    mem_t  *free_head;   // LIFO stack head
    mem_t  *mem_array;   // pre-allocated block array
    int     cap;
    int     count;
    // spinlock or atomic for thread-safety
} mem_pool_t;

// Called once at kernel boot:
void QURTK_vpool_init(mem_pool_t *pool, int n_blocks) {
    pool->mem_array = kernel_static_alloc(n_blocks * sizeof(mem_t));
    pool->free_head = NULL;
    pool->count     = 0;
    pool->cap       = n_blocks;
    // push all blocks in reverse order → last block = head
    for (int i = n_blocks - 1; i >= 0; i--) {
        mem_t *m = &pool->mem_array[i];
        m->next          = pool->free_head;
        pool->free_head  = m;
        pool->count++;
    }
}
```

Key design decisions mirrored from production:

| Decision | Reason |
|---|---|
| LIFO order | Last-freed block is cache-hot; immediate reuse avoids cold miss |
| Intrusive list | Zero per-block overhead; no separate node allocation |
| Static array | No fragmentation; deterministic layout; no heap after boot |
| `count` field | Overflow guard; debugging; watermark tracking |

### CPython Connection

CPython's `obmalloc.c` uses identical LIFO freelists for objects ≤ 512 bytes:

```
usedpools[] array indexed by size class
Each pool: freeblock pointer = LIFO head
alloc: pop freeblock
free:  push onto freeblock (LIFO → cache-hot reuse)
```

### Linux Kernel SLAB/SLUB

The Linux kernel's `kmem_cache` (SLAB/SLUB allocator) also uses per-CPU LIFO freelists for the same reason: the last-freed object is in the local CPU's L1 cache and gets reused immediately.

```
Per-CPU freelist (Linux SLUB):
  cpu_freelist → [obj_N] → [obj_N-1] → ... → NULL

alloc: pop from cpu_freelist (no lock, no atomic — per-CPU!)
free:  push onto cpu_freelist
Slow path (list empty/full): take/give partial slab from/to node freelist
```

---

*End of Q&A 12 — Memory Pool with LIFO Free List*
