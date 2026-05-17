# Q41: Buddy Allocator

**Difficulty:** Hard
**Topic:** Physical Memory Management, Power-of-Two Splitting, XOR Coalescing
**Source:** Linux `mm/page_alloc.c` — `__find_buddy_pfn()`, `expand()`, `__free_one_page()`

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

Implement a **buddy allocator** managing 128 physical page frames (page frame numbers 0–127), organized into free lists for orders 0 through 7 (where order k covers blocks of 2^k contiguous pages):

- `alloc(order)` — return the page frame number (PFN) of the first page of a free block of `2^order` pages, or -1 if no memory is available.
- `free(pfn, order)` — return a block starting at `pfn` of `2^order` pages to the allocator, coalescing with its buddy partner if the partner is also free.

**Internal state:** `free_list[MAX_ORDER]` — an array of sets (or lists) of free block base PFNs, indexed by order.

**Key operations to demonstrate:**
- (a) The XOR formula `buddy_pfn = pfn ^ (1 << order)` — prove it always gives the correct aligned partner block.
- (b) Trace `alloc(0)` starting from a fully free system (single order-7 block covering PFNs 0–127), showing every split.
- (c) Trace `free(3, 0)` when PFN 2 is also free at order 0 — coalesce to order 1, then check the order-1 buddy.
- (d) Explain why the buddy of PFN 0 at order 7 does not exist (boundary check).

**Constraints:**
- Total pages: 128 = 2^7. MAX_ORDER = 8 (orders 0–7 inclusive).
- Block at order k must be aligned: `pfn % (1 << k) == 0`.
- No external memory allocator; use fixed-size arrays.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                    ┌─────────────────────────────────┐
                    │   Buddy Allocator (data flow)   │
                    └──────────────┬──────────────────┘
                                   ▼
          ┌──────────────────────────────────────────────┐
          │   free_list[0..MAX_ORDER-1]                  │
          │   (one per power-of-two block size)          │
          └──┬───────────────────┬───────────────────┬───┘
             │ alloc(order)      │ free(pfn,order)   │
             ▼                   ▼                   │
    ┌─────────────────┐  ┌──────────────────┐        │
    │ scan up: find   │  │ XOR buddy:       │        │
    │ smallest k≥ord  │  │ pfn ^ (1<<k)     │        │
    │ with non-empty  │  │ check in-bounds  │        │
    │ free list       │  │ and free?        │        │
    └────────┬────────┘  └─────────┬────────┘        │
             ▼                     ▼ yes             │
    ┌─────────────────┐  ┌──────────────────┐        │
    │ expand():       │  │ remove buddy     │        │
    │ split high→low; │  │ pfn = min(p,b)   │        │
    │ push upper      │  │ order++          │        │
    │ halves to lower │  │ loop until       │        │
    │ free lists      │  │ buddy not free   │        │
    └────────┬────────┘  └─────────┬────────┘        │
             ▼                     ▼                 │
    return base PFN         insert merged ◀──────────┘
                            block into free_list[k]

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ The XOR buddy formula buddy=pfn^(1<<k) is its own   │
  │ inverse: buddy(buddy(pfn))==pfn — every block has   │
  │ exactly one partner, deterministically computable.  │
  └─────────────────────────────────────────────────────┘
```

### Why a Buddy Allocator?

General-purpose allocators face **external fragmentation**: after many alloc/free cycles, free memory is scattered in small non-contiguous chunks. A buddy allocator avoids this by enforcing power-of-two alignment and by eagerly coalescing freed blocks with their adjacent "buddy" partner.

```
Fragmentation example (non-buddy):
  [ used | free 8K | used | free 8K | used ]
  Request for 16K -> FAIL (no contiguous 16K free)
  Even though 16K total is free!

Buddy allocator:
  Coalescing keeps free blocks as large as possible.
  Splitting ensures the smallest possible block is returned.
  Result: 50% worst-case internal fragmentation, near-zero external fragmentation.
```

### The Free List Array

The allocator maintains MAX_ORDER free lists. Each entry `free_list[k]` holds base PFNs of all free blocks of exactly `2^k` pages:

```
free_list[0]:  set of free single-page blocks  (4 KB each on 4K-page systems)
free_list[1]:  set of free 2-page blocks        (8 KB each)
free_list[2]:  set of free 4-page blocks        (16 KB each)
...
free_list[7]:  set of free 128-page blocks      (512 KB each)

After init with 128 free pages:
  free_list[7] = {0}    <- one block: PFNs 0..127
  free_list[0..6] = {}  <- all empty
```

### The XOR Trick

The core insight: in a buddy system, all blocks at order k are aligned to multiples of `2^k`. Two adjacent aligned blocks of the same size are buddies — their base PFNs differ in exactly bit k:

```
Order k=2 (block size=4):
  Block at PFN 0:  base = 0b00000  (bit 2 = 0)
  Buddy at PFN 4:  base = 0b00100  (bit 2 = 1)
  XOR result: 0 ^ (1<<2) = 4  ✓

  Block at PFN 4:  base = 0b00100  (bit 2 = 1)
  Buddy at PFN 0:  base = 0b00000  (bit 2 = 0)
  XOR result: 4 ^ (1<<2) = 0  ✓

The formula is symmetric: buddy(buddy(pfn)) == pfn.
```

---

## 3. Visual Walkthrough

### A) XOR Buddy Formula — Proof of Correctness

```
Claim: for a block of order k starting at PFN p,
       its buddy is at PFN p ^ (1 << k).

Proof by alignment invariant:
  Any valid block at order k satisfies:  p & ((1<<k)-1) == 0
  i.e., the low k bits of p are all zero.

  Case 1: bit k of p is 0 (p is the "lower" buddy):
    p       = ...0[0]000...0   (bit k is 0, bits 0..k-1 are 0)
    1<<k    = ...0[1]000...0
    p^(1<<k)= ...0[1]000...0  = p + (1<<k)
    This is the adjacent block immediately above p.  ✓

  Case 2: bit k of p is 1 (p is the "upper" buddy):
    p       = ...0[1]000...0   (bit k is 1, bits 0..k-1 are 0)
    1<<k    = ...0[1]000...0
    p^(1<<k)= ...0[0]000...0  = p - (1<<k)
    This is the adjacent block immediately below p.  ✓

  In both cases, buddy(p) is the unique other half of the
  2^(k+1)-page aligned block that would contain both.

Numeric table for our 128-page system:

  Order  Block size  Example PFN  Buddy PFN  XOR mask
  -----  ----------  -----------  ---------  --------
    0       1         pfn=3        3^1=2      0x01
    0       1         pfn=2        2^1=3      0x01
    1       2         pfn=2        2^2=0      0x02
    1       2         pfn=0        0^2=2      0x02
    2       4         pfn=4        4^4=0      0x04
    3       8         pfn=8        8^8=0      0x08
    4      16         pfn=16      16^16=0     0x10
    5      32         pfn=32      32^32=0     0x20
    6      64         pfn=64      64^64=0     0x40
    7     128         pfn=0       0^128=128   0x80 <- INVALID: PFN 128 out of range!
```

### B) Boundary Check — Why PFN 0 Has No Buddy at Order 7

```
MAX_PAGES = 128  (PFNs 0..127)
MAX_ORDER = 7    (largest block is 2^7 = 128 pages)

buddy_pfn = 0 ^ (1 << 7) = 128

PFN 128 is OUT OF RANGE (valid range: 0..127).

Physical memory simply ends at PFN 127. There is no second
128-page block for PFN 0 to merge with. The block at PFN 0,
order 7 is the maximum possible size — it cannot be coalesced
further.

Boundary check in code:
  buddy_pfn = pfn ^ (1 << order)
  if buddy_pfn >= MAX_PAGES:
      # no buddy exists — stop coalescing
      break
```

### C) `alloc(0)` from a Fully Free System — All Splits Shown

```
INITIAL STATE:
  free_list[7] = {0}      <- block covering PFNs 0..127
  free_list[0..6] = {}

Request: alloc(order=0)  (need 1 page)

  No free block at order 0. Need to split down from order 7.

  SPLIT order 7:
    Block at PFN 0, size 128 -> split into two halves of size 64:
      Lower half: PFN 0   (PFNs 0..63)
      Upper half: PFN 64  (PFNs 64..127)
    Push upper half PFN 64 onto free_list[6].
    Continue splitting lower half PFN 0.

    free_list[7] = {}
    free_list[6] = {64}

  SPLIT order 6:
    Block at PFN 0, size 64 -> split into two halves of size 32:
      Lower half: PFN 0   (PFNs 0..31)
      Upper half: PFN 32  (PFNs 32..63)
    Push upper half PFN 32 onto free_list[5].

    free_list[6] = {64}
    free_list[5] = {32}

  SPLIT order 5:
    Block at PFN 0, size 32 -> split into two halves of size 16:
      Lower half: PFN 0   (PFNs 0..15)
      Upper half: PFN 16  (PFNs 16..31)
    Push PFN 16 onto free_list[4].

    free_list[5] = {32}
    free_list[4] = {16}

  SPLIT order 4:
    Block at PFN 0, size 16 -> split into two halves of size 8:
      Lower half: PFN 0   (PFNs 0..7)
      Upper half: PFN 8   (PFNs 8..15)
    Push PFN 8 onto free_list[3].

    free_list[4] = {16}
    free_list[3] = {8}

  SPLIT order 3:
    Block at PFN 0, size 8 -> split into two halves of size 4:
      Lower half: PFN 0  (PFNs 0..3)
      Upper half: PFN 4  (PFNs 4..7)
    Push PFN 4 onto free_list[2].

    free_list[3] = {8}
    free_list[2] = {4}

  SPLIT order 2:
    Block at PFN 0, size 4 -> split into two halves of size 2:
      Lower half: PFN 0  (PFNs 0..1)
      Upper half: PFN 2  (PFNs 2..3)
    Push PFN 2 onto free_list[1].

    free_list[2] = {4}
    free_list[1] = {2}

  SPLIT order 1:
    Block at PFN 0, size 2 -> split into two halves of size 1:
      Lower half: PFN 0  (PFN 0 alone)
      Upper half: PFN 1  (PFN 1 alone)
    Push PFN 1 onto free_list[0].

    free_list[1] = {2}
    free_list[0] = {1}

  Now free_list[0] is non-empty. Pop PFN 0. RETURN PFN 0.

FINAL STATE after alloc(0):
  free_list[0] = {1}
  free_list[1] = {2}
  free_list[2] = {4}
  free_list[3] = {8}
  free_list[4] = {16}
  free_list[5] = {32}
  free_list[6] = {64}
  free_list[7] = {}

Visualization (each 'X' = 1 page):

  PFN: 0  1  2  3  4  5  6  7  8 ...15 16...31 32...63 64...127
       [A][1][--2--][----4----][------8------][----16---][--32--][-----64-----]

  Legend: A = allocated, numbers = free block order
```

### D) Coalesce Trace — `free(3, 0)` with PFN 2 also Free

```
STARTING STATE (just the relevant range PFNs 0..7):
  free_list[0] = {1, 2}   <- PFN 1 and PFN 2 are free as single pages
  free_list[1] = {}
  free_list[2] = {}
  PFN 0, 3, 4, 5, 6, 7 are in-use (allocated).

Operation: free(pfn=3, order=0)

  STEP 1 — Try to coalesce at order 0:
    buddy_pfn = 3 ^ (1<<0) = 3 ^ 1 = 2
    buddy_pfn=2 in bounds? YES (2 < 128)
    Is PFN 2 in free_list[0]? YES
    -> Remove PFN 2 from free_list[0].
    -> Merged block: lower of {2,3} = PFN 2, size 2 pages, order 1.
    free_list[0] = {1}    <- PFN 2 removed
    Now try to coalesce merged block (pfn=2, order=1).

  STEP 2 — Try to coalesce at order 1:
    buddy_pfn = 2 ^ (1<<1) = 2 ^ 2 = 0
    buddy_pfn=0 in bounds? YES
    Is PFN 0 in free_list[1]? NO (PFN 0 is currently allocated).
    -> Cannot coalesce further.
    -> Insert PFN 2 into free_list[1].

FINAL STATE:
  free_list[0] = {1}
  free_list[1] = {2}
  free_list[2] = {}
  ...

Diagram of PFNs 0..7:
  PFN:  0     1     2     3     4     5     6     7
        [used][free][---free-2---][used][used][used][used]
               ^0   ^1

  free_list[0]: PFN 1 (order-0, 1 page)
  free_list[1]: PFN 2 (order-1, covers PFNs 2-3)
```

### E) State-Evolution Diagram — Free Lists Across alloc/free

Below shows the 11 free lists (orders 0..10) for a generalized Linux-
sized system, then collapses to our 8-order toy example. Each row is a
free list; ✓ = at least one block present, ✗ = empty. The column shows
the system state after each operation.

```
                                  ╔══════════════════════════╗
                                  ║   STATE EVOLUTION VIEW   ║
                                  ╚══════════════════════════╝

  Linux-sized 11 lists (orders 0..10):

  Op#:                 init  alloc(0)  alloc(0)  alloc(2)  free(0,0) free(1,0)
  ─────────────────────────────────────────────────────────────────────────
  free_list[10]  4096p   ✓      ✗         ✗         ✗         ✗          ✗
  free_list[ 9]  2048p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 8]  1024p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 7]   512p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 6]   256p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 5]   128p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 4]    64p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 3]    32p   ✗      ✓         ✓         ✓         ✓          ✓
  free_list[ 2]    16p   ✗      ✓         ✓         ✗         ✗          ✗
  free_list[ 1]     8p   ✗      ✓         ✓         ✓         ✓          ✗ ◀ merge
  free_list[ 0]     4p   ✗      ✓         ✗         ✗         ✓          ✗ ◀ all gone

   ▲ split cascade fills lower lists ─────────  ▲ merge cascade empties them
```

### F) `alloc(2)` from Fully Free System — 5 Sub-Step Sequence

Request a 4-page block when only the order-7 block is free.

```
SEQUENCE (alloc(2), pfn=0):

  ┌─────────────────────────────────────────────────────────────┐
  │ Step │ Action          │ free_list state changes            │
  ├──────┼─────────────────┼────────────────────────────────────┤
  │  1   │ pop order-7  PFN│ [7]={0} -> [7]={}                  │
  │      │ block 0 (128p)  │                                    │
  │  2   │ split 7->6      │ [6]={64}                           │
  │      │ push upper PFN64│                                    │
  │  3   │ split 6->5      │ [5]={32}                           │
  │      │ push upper PFN32│                                    │
  │  4   │ split 5->4      │ [4]={16}                           │
  │      │ push upper PFN16│                                    │
  │  5   │ split 4->3      │ [3]={8}                            │
  │      │ split 3->2      │ [2]={4}                            │
  │      │ return PFN 0    │ caller gets 4-page block at PFN 0  │
  └──────┴─────────────────┴────────────────────────────────────┘

  Final state (compact):
    [7]={} [6]={64} [5]={32} [4]={16} [3]={8} [2]={4} [1]={} [0]={}
                                                 ▲
                                       allocated PFNs 0..3
```

### G) `free(3,0)` Coalesce — 4 Sub-Step Sequence

Starting state: PFNs 0,3,4..7 used; PFNs 1,2 free at order 0.

```
  ┌──────┬──────────────────────────┬───────────────────────────┐
  │ Step │ Action                   │ Resulting state           │
  ├──────┼──────────────────────────┼───────────────────────────┤
  │  1   │ buddy(3,0)=2; in [0]?    │ remove PFN2; merged       │
  │      │ YES -> coalesce          │ block = (PFN 2, order 1)  │
  │      │                          │ [0]={1}                   │
  │  2   │ buddy(2,1)=0; in [1]?    │ stop coalescing; PFN 0    │
  │      │ NO (PFN 0 is allocated)  │ is in-use                 │
  │  3   │ insert (PFN 2, order 1)  │ [1]={2}                   │
  │      │ into free_list[1]        │                           │
  │  4   │ done                     │ [0]={1} [1]={2}           │
  └──────┴──────────────────────────┴───────────────────────────┘

  Page map after operation (PFNs 0..7):
    PFN: 0    1    2    3    4    5    6    7
         [U] [F0] [── F1 ──][U] [U] [U] [U]
              ord0  ord1     used
```

### H) Trace Table — Iterative `expand()` Algorithm

Tracing `expand(pfn=0, low_order=2, high_order=7)`:

```
  ┌──────┬──────┬─────────────┬──────────────────────────────────┐
  │ iter │ order│ buddy_pfn   │ Action                           │
  ├──────┼──────┼─────────────┼──────────────────────────────────┤
  │  -   │  7   │  -          │ enter loop with order=7          │
  │  1   │  6   │ 0+64=64     │ push 64 -> free_list[6]          │
  │  2   │  5   │ 0+32=32     │ push 32 -> free_list[5]          │
  │  3   │  4   │ 0+16=16     │ push 16 -> free_list[4]          │
  │  4   │  3   │ 0+8=8       │ push 8  -> free_list[3]          │
  │  5   │  2   │ 0+4=4       │ push 4  -> free_list[2]          │
  │      │      │             │ (order==low_order, exit)         │
  └──────┴──────┴─────────────┴──────────────────────────────────┘

  5 splits, 5 nodes pushed, 1 block returned to caller.
```

### I) Mini-Example: Tiny 4-Page System

For pedagogical completeness — MAX_PAGES=4, MAX_ORDER=3:

```
  Initial:    [2]={0}  (one 4-page block)

  alloc(0):
    pop [2]={0}; split 2->1 push PFN2 to [1];
    split 1->0 push PFN1 to [0]; return PFN 0
    State: [0]={1} [1]={2} [2]={}

  alloc(0):  [0]={1} -> pop PFN1 -> return 1
    State: [0]={} [1]={2} [2]={}

  free(1,0): buddy=0 in [0]? NO -> insert
    State: [0]={1} [1]={2}

  free(0,0): buddy=1 in [0]? YES -> merge -> (PFN 0, order 1)
             buddy=2 in [1]? YES -> merge -> (PFN 0, order 2)
             buddy(0,2)=4 >= MAX_PAGES=4 -> stop
    State: [2]={0}   ✓ fully restored
```

### J) Edge Case — alloc(0) When Only Order-7 Has a Block (Max Splits)

```
  This is the worst case for split work:
  request smallest block; only largest exists.
  Total splits performed = MAX_ORDER - 1 - 0 = 7.

  Initial:                After alloc(0):
  [7]={0}                 [7]={}  [6]={64} [5]={32} [4]={16}
                          [3]={8} [2]={4}  [1]={2}  [0]={1}

  Split-cascade visualization:

    128p block  [────────────────────────────────────────]  PFN 0..127
                  ↓ split
    64p [───────────────] | 64p [───────────────] push 64
                  ↓ split
    32p [───────] | 32p [───────] push 32
                  ↓ split
    16p [───] | 16p [───] push 16
                  ↓ split
    8p  [─] | 8p  [─] push 8
                  ↓ split
    4p  [] | 4p  [] push 4
                  ↓ split
    2p  | 2p  push 2
                  ↓ split
    1p | 1p  push 1, return PFN 0
```

### K) Edge Case — free() at Boundary (No Buddy)

```
  free(0, 7): the entire 128-page block.
    buddy = 0 ^ (1<<7) = 128
    128 >= MAX_PAGES=128 -> NO BUDDY
    -> insert (PFN 0, order 7) directly; cannot coalesce upward.

  free(64, 6) when PFN 0 is allocated as order-7 (impossible state) —
    in a healthy system, order-7 holds 128 pages; PFN 64 would be
    inside that block.  Real boundary: free(0, 6) when only PFN 0..63
    were ever allocated and freed — buddy=64 may or may not be free.

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ Boundary check (buddy_pfn >= MAX_PAGES) is the      │
  │ only thing preventing infinite coalesce.  Without   │
  │ it, the formula would happily produce phantom PFNs  │
  │ outside managed memory.                             │
  └─────────────────────────────────────────────────────┘
```

### L) Comparison Table — Buddy vs Slab vs SLOB vs jemalloc

```
  ┌──────────────┬─────────┬─────────┬─────────┬─────────────┐
  │ Aspect       │ Buddy   │ Slab    │ SLOB    │ jemalloc    │
  ├──────────────┼─────────┼─────────┼─────────┼─────────────┤
  │ Granularity  │ pages   │ obj-    │ bytes   │ size class  │
  │              │ (2^k)   │ sized   │ (free   │ buckets     │
  │              │         │ caches  │ list)   │ + run pages │
  │ Internal     │ ≤ 2x    │ low     │ low     │ ~10-20%     │
  │ frag         │ (po2)   │ (exact) │ (exact) │             │
  │ External     │ near-0  │ moderate│ high    │ low         │
  │ frag         │ (XOR    │ (slabs  │ (no     │ (size class │
  │              │ merge)  │ pinned) │ merge)  │ runs)       │
  │ Alloc speed  │ O(logN) │ O(1)    │ O(n)    │ O(1) hot    │
  │              │         │ hot     │ scan    │ tcache      │
  │ Use case     │ phys    │ kernel  │ embedded│ user-space  │
  │              │ pages,  │ kmalloc │ tiny    │ malloc()    │
  │              │ DMA     │ caches  │ kernels │ replacement │
  │ Linux kernel │ page_   │ kmem_   │ tiny    │ N/A         │
  │              │ alloc   │ cache   │ embed   │             │
  │ Coalescing   │ yes     │ no      │ no      │ partial     │
  │              │ (XOR)   │ (per-   │ (free   │ (run        │
  │              │         │ slab)   │ list)   │ recycling)  │
  │ Memory       │ low     │ medium  │ minimal │ medium-high │
  │ overhead     │ (bitmap)│ (caches)│         │ (arenas)    │
  └──────────────┴─────────┴─────────┴─────────┴─────────────┘

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ Buddy allocates PAGES; slab carves OBJECTS from     │
  │ pages buddy gave it.  Linux uses both layered:      │
  │ kmalloc -> slab -> buddy -> physical RAM.           │
  └─────────────────────────────────────────────────────┘
```

---

## 4. Approach & Algorithm

### Initialization

```
init():
  for k in 0..MAX_ORDER-1:
      free_list[k] = empty set
  # One block covering all MAX_PAGES pages
  free_list[MAX_ORDER-1].add(0)
```

### Allocation

```
alloc(order):
  # Find the smallest available order >= requested order
  for k = order to MAX_ORDER-1:
      if free_list[k] is non-empty:
          pfn = free_list[k].pop_any()
          # Split down from order k to requested order
          # (Linux calls this expand())
          expand(pfn, order, k)
          return pfn
  return -1   # OOM

expand(pfn, low_order, high_order):
  # After popping a block of size high_order, push the
  # upper halves of each split into free_list.
  current_order = high_order
  current_pfn   = pfn
  while current_order > low_order:
      current_order -= 1
      buddy_pfn = current_pfn + (1 << current_order)
      # upper half goes back to free list
      free_list[current_order].add(buddy_pfn)
      # lower half continues being split
```

### Freeing / Coalescing

```
free(pfn, order):
  while order < MAX_ORDER - 1:
      buddy_pfn = pfn ^ (1 << order)
      if buddy_pfn >= MAX_PAGES:
          break   # buddy out of bounds
      if buddy_pfn not in free_list[order]:
          break   # buddy is in-use
      # Coalesce: remove buddy, merge into next order
      free_list[order].remove(buddy_pfn)
      pfn   = min(pfn, buddy_pfn)   # merged block starts at lower PFN
      order += 1
  free_list[order].add(pfn)
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ── Configuration ─────────────────────────────────────────────── */

#define MAX_PAGES   128         /* total pages: must be 2^MAX_ORDER  */
#define MAX_ORDER   8           /* orders 0..7; block size 1..128    */

/* ── Free list ─────────────────────────────────────────────────── */

/*
 * We represent each free_list[k] as a simple bit-array:
 *   fl_bits[k] has bit p set iff PFN p is the base of a free
 *   block of order k.
 *
 * A production kernel uses a doubly-linked list embedded in the
 * struct page for O(1) pop; the bitmap is cleaner for teaching.
 */

static uint32_t fl_bits[MAX_ORDER];   /* one uint32_t per order (128 bits) */
/* We need 128 bits per order; two uint64_t words would work,
 * but for clarity we use a helper that maps bit index. */

/* page_bitmap: 1 bit per PFN per order, packed into uint32_t array.
 * Since MAX_PAGES=128 we need 128 bits = 4 × uint32_t per order. */
static uint32_t bitmap[MAX_ORDER][4]; /* 4 words × 32 bits = 128 bits */

static inline void bit_set(int order, int pfn) {
    bitmap[order][pfn / 32] |= (1u << (pfn % 32));
}

static inline void bit_clear(int order, int pfn) {
    bitmap[order][pfn / 32] &= ~(1u << (pfn % 32));
}

static inline int bit_test(int order, int pfn) {
    return (bitmap[order][pfn / 32] >> (pfn % 32)) & 1;
}

/* Find any set bit in order k; returns -1 if none. */
static int find_free(int order) {
    for (int w = 0; w < 4; w++) {
        if (bitmap[order][w]) {
            int bit = __builtin_ctz(bitmap[order][w]);
            return w * 32 + bit;
        }
    }
    return -1;
}

/* ── Init ──────────────────────────────────────────────────────── */

/*
 * buddy_init: start with a single free block of order MAX_ORDER-1
 * covering all MAX_PAGES pages.
 */
void buddy_init(void) {
    memset(bitmap, 0, sizeof(bitmap));
    /* One block of order 7 (128 pages) starting at PFN 0 */
    bit_set(MAX_ORDER - 1, 0);
    printf("buddy_init: free_list[%d] = {0}\n", MAX_ORDER - 1);
}

/* ── expand: split a high-order block down to low_order ────────── */

/*
 * expand(pfn, low_order, high_order):
 *   We have just popped a block of `high_order` starting at `pfn`.
 *   We need a block of `low_order`. Split by pushing each upper
 *   half onto the appropriate free list.
 *
 *   Visual (high=3, low=1, pfn=0, block size=8):
 *
 *   order 3: [0 1 2 3 4 5 6 7]
 *               split  ↓
 *   order 2: [0 1 2 3]  push [4 5 6 7] -> free_list[2]
 *               split  ↓
 *   order 1: [0 1]      push [2 3]     -> free_list[1]
 *   Done: return PFN 0 as the order-1 block.
 */
static void expand(int pfn, int low_order, int high_order) {
    int order = high_order;
    while (order > low_order) {
        order--;
        /* upper half of the current block */
        int buddy = pfn + (1 << order);
        bit_set(order, buddy);
        printf("  expand: push PFN %d onto free_list[%d]\n", buddy, order);
    }
}

/* ── Alloc ─────────────────────────────────────────────────────── */

/*
 * buddy_alloc(order):
 *   Find the smallest available order >= requested, pop one block,
 *   call expand() to push the unused splits back, return base PFN.
 *
 *   Returns: base PFN on success, -1 on OOM.
 */
int buddy_alloc(int order) {
    if (order < 0 || order >= MAX_ORDER) return -1;

    /* Search for the smallest free order >= requested */
    for (int k = order; k < MAX_ORDER; k++) {
        int pfn = find_free(k);
        if (pfn < 0) continue;           /* no block at this order */

        bit_clear(k, pfn);               /* remove from free list  */
        printf("buddy_alloc(order=%d): found block at PFN %d (order %d)\n",
               order, pfn, k);

        if (k > order)
            expand(pfn, order, k);       /* split down as needed   */

        return pfn;
    }

    printf("buddy_alloc(order=%d): OOM\n", order);
    return -1;
}

/* ── Free ──────────────────────────────────────────────────────── */

/*
 * buddy_free(pfn, order):
 *   Coalesce with buddy partner repeatedly until no buddy is free
 *   or we reach MAX_ORDER-1, then insert the (possibly merged) block.
 *
 *   The key formula: buddy_pfn = pfn ^ (1 << order)
 *
 *   Why XOR works:
 *     All blocks at order k are aligned to 2^k.
 *     Bits 0..k-1 of pfn are 0 (alignment invariant).
 *     The buddy differs from pfn in exactly bit k.
 *     XOR with (1<<k) flips that bit -> gives the buddy.
 */
void buddy_free(int pfn, int order) {
    printf("buddy_free(pfn=%d, order=%d)\n", pfn, order);

    while (order < MAX_ORDER - 1) {
        /* Compute buddy PFN using XOR trick */
        int buddy_pfn = pfn ^ (1 << order);

        /* Boundary check: buddy must be within the managed range */
        if (buddy_pfn >= MAX_PAGES) {
            printf("  order %d: buddy PFN %d out of range -> stop\n",
                   order, buddy_pfn);
            break;
        }

        /* Check if the buddy is currently free at this order */
        if (!bit_test(order, buddy_pfn)) {
            printf("  order %d: buddy PFN %d is in-use -> stop\n",
                   order, buddy_pfn);
            break;
        }

        /* Coalesce: remove buddy from free list, merge upward */
        bit_clear(order, buddy_pfn);
        /* merged block starts at the lower of the two PFNs */
        pfn = (pfn < buddy_pfn) ? pfn : buddy_pfn;
        printf("  order %d: coalesced with buddy PFN %d -> merged PFN %d, order %d\n",
               order, buddy_pfn, pfn, order + 1);
        order++;
    }

    /* Insert the (possibly coalesced) block */
    bit_set(order, pfn);
    printf("  inserted PFN %d into free_list[%d]\n", pfn, order);
}

/* ── Diagnostics ───────────────────────────────────────────────── */

void buddy_dump(void) {
    printf("\n--- Buddy allocator state ---\n");
    for (int k = MAX_ORDER - 1; k >= 0; k--) {
        printf("  free_list[%d] (block=%3d pages): ", k, 1 << k);
        int found = 0;
        for (int pfn = 0; pfn < MAX_PAGES; pfn += (1 << k)) {
            if (bit_test(k, pfn)) {
                printf("%d ", pfn);
                found = 1;
            }
        }
        if (!found) printf("(empty)");
        printf("\n");
    }
    printf("\n");
}

/* ── Demo ──────────────────────────────────────────────────────── */

int main(void) {
    buddy_init();
    buddy_dump();

    printf("=== alloc(order=0) from fully-free system ===\n");
    int pfn0 = buddy_alloc(0);
    printf("Allocated PFN: %d\n", pfn0);
    buddy_dump();

    printf("=== alloc(order=2) ===\n");
    int pfn2 = buddy_alloc(2);
    printf("Allocated PFN: %d\n", pfn2);
    buddy_dump();

    printf("=== free(pfn=0, order=0) ===\n");
    buddy_free(0, 0);
    buddy_dump();

    printf("=== free(pfn=2, order=0) then free(pfn=3, order=0) ===\n");
    /* Simulate: free PFN 2 first, then PFN 3 — expect coalesce to order 1 */
    /* First get PFN 2 and 3 allocated */
    int a = buddy_alloc(0);  /* should get PFN 1 (next free single page) */
    int b = buddy_alloc(0);  /* should get PFN 2 */
    int c = buddy_alloc(0);  /* should get PFN 3 */
    printf("Allocated PFNs: %d, %d, %d\n", a, b, c);
    buddy_free(b, 0);        /* free PFN 2 -> free_list[0] */
    buddy_free(c, 0);        /* free PFN 3 -> coalesce with 2 -> order 1 */
    buddy_dump();

    return 0;
}
```

### Python Implementation

```python
"""
Buddy allocator managing MAX_PAGES physical page frames.
free_list[k] is a Python set of base PFNs of free blocks at order k.
"""

MAX_PAGES = 128
MAX_ORDER = 8   # orders 0..7 inclusive


class BuddyAllocator:
    """
    Buddy allocator over MAX_PAGES page frames (PFNs 0..MAX_PAGES-1).

    free_list[k]  = set of base PFNs of free blocks of 2^k pages.
    """

    def __init__(self, max_pages: int = MAX_PAGES, max_order: int = MAX_ORDER):
        assert max_pages == (1 << (max_order - 1)), \
            "max_pages must equal 2^(max_order-1)"
        self.max_pages = max_pages
        self.max_order = max_order
        self.free_list = [set() for _ in range(max_order)]
        # Start with one block of maximum order covering all pages
        self.free_list[max_order - 1].add(0)

    # ── Core formula ────────────────────────────────────────────

    def _buddy_pfn(self, pfn: int, order: int) -> int:
        """
        Return the buddy PFN for a block at (pfn, order).
        buddy = pfn XOR (1 << order)
        """
        return pfn ^ (1 << order)

    # ── expand: push split halves back to free lists ────────────

    def _expand(self, pfn: int, low_order: int, high_order: int):
        """
        We have a block of high_order pages at pfn.
        We want a block of low_order pages.
        Split: repeatedly halve, push upper halves onto free_list.
        """
        order = high_order
        while order > low_order:
            order -= 1
            upper_half = pfn + (1 << order)
            self.free_list[order].add(upper_half)

    # ── Allocation ───────────────────────────────────────────────

    def alloc(self, order: int) -> int:
        """
        Allocate a block of 2^order pages.
        Returns base PFN, or -1 if OOM.
        """
        if order < 0 or order >= self.max_order:
            return -1

        # Find the smallest available order >= requested
        for k in range(order, self.max_order):
            if not self.free_list[k]:
                continue
            # Pop any element (in practice, a doubly-linked list
            # gives O(1) pop; here we use set.pop() for clarity)
            pfn = min(self.free_list[k])   # deterministic: take lowest
            self.free_list[k].discard(pfn)

            # Split down to requested order, pushing upper halves
            if k > order:
                self._expand(pfn, order, k)

            return pfn

        return -1  # OOM

    # ── Freeing / Coalescing ─────────────────────────────────────

    def free(self, pfn: int, order: int):
        """
        Free a block of 2^order pages starting at pfn.
        Coalesce with buddy partner while possible.
        """
        while order < self.max_order - 1:
            buddy = self._buddy_pfn(pfn, order)

            # Boundary check
            if buddy >= self.max_pages:
                break

            # Is the buddy free at this order?
            if buddy not in self.free_list[order]:
                break

            # Coalesce: remove buddy and merge into next order
            self.free_list[order].discard(buddy)
            pfn = min(pfn, buddy)   # merged block starts at lower PFN
            order += 1

        self.free_list[order].add(pfn)

    # ── Diagnostics ──────────────────────────────────────────────

    def dump(self, title: str = ""):
        if title:
            print(f"\n{'='*50}")
            print(f"  {title}")
            print(f"{'='*50}")
        print(f"  {'Order':>5}  {'Block':>6}  Free blocks (base PFNs)")
        print(f"  {'-----':>5}  {'-----':>6}  " + "-"*30)
        for k in range(self.max_order - 1, -1, -1):
            block_sz = 1 << k
            free_pfns = sorted(self.free_list[k])
            pfns_str = str(free_pfns) if free_pfns else "(empty)"
            print(f"  {k:>5}  {block_sz:>6}  {pfns_str}")
        print()

    def count_free_pages(self) -> int:
        return sum((1 << k) * len(self.free_list[k])
                   for k in range(self.max_order))


# ── Demonstration ─────────────────────────────────────────────────

def demo_full_alloc_trace():
    """Trace alloc(0) from a fully free system."""
    print("=" * 60)
    print("DEMO 1: alloc(order=0) from fully free 128-page system")
    print("=" * 60)

    ba = BuddyAllocator()
    ba.dump("Initial state")

    pfn = ba.alloc(0)
    print(f"  alloc(0) returned PFN {pfn}")
    ba.dump("After alloc(0)")

    print("  Expected free_list after splits:")
    print("    [0]={1}, [1]={2}, [2]={4}, [3]={8},")
    print("    [4]={16}, [5]={32}, [6]={64}, [7]={}")
    for k, expected in enumerate([{1},{2},{4},{8},{16},{32},{64},set()]):
        actual = ba.free_list[k]
        ok = "OK" if actual == expected else f"MISMATCH: got {actual}"
        print(f"    free_list[{k}] = {sorted(actual)}  {ok}")


def demo_coalesce_trace():
    """Trace free(3, 0) when PFN 2 is also free."""
    print()
    print("=" * 60)
    print("DEMO 2: free(pfn=3, order=0) with PFN 2 already free")
    print("=" * 60)

    ba = BuddyAllocator()

    # Allocate PFNs 0,1,2,3 individually, then free 2 and 3
    p0 = ba.alloc(0)
    p1 = ba.alloc(0)
    p2 = ba.alloc(0)
    p3 = ba.alloc(0)
    print(f"  Allocated PFNs: {p0}, {p1}, {p2}, {p3}")

    print(f"\n  Freeing PFN {p2} (order 0)...")
    ba.free(p2, 0)
    ba.dump("After free(2, 0)")

    print(f"  Freeing PFN {p3} (order 0)...")
    print("  Expected: coalesce with PFN 2 -> order-1 block at PFN 2")
    print("  Then check buddy of PFN 2 at order 1: buddy=0, is 0 free? No -> stop")
    ba.free(p3, 0)
    ba.dump("After free(3, 0) -- coalesced!")


def demo_boundary():
    """Show boundary check for order-7 buddy."""
    print()
    print("=" * 60)
    print("DEMO 3: Boundary check — buddy of PFN 0 at order 7")
    print("=" * 60)
    ba = BuddyAllocator()
    order = 7
    pfn = 0
    buddy = pfn ^ (1 << order)
    print(f"  pfn={pfn}, order={order}")
    print(f"  buddy_pfn = {pfn} ^ (1 << {order}) = {pfn} ^ {1<<order} = {buddy}")
    print(f"  MAX_PAGES = {ba.max_pages}")
    print(f"  {buddy} >= {ba.max_pages} -> OUT OF RANGE -> no buddy -> cannot coalesce")
    print()
    print("  This means order-7 is the maximum: the single block covering")
    print("  all 128 pages has no partner to merge with. That is correct.")


def demo_oom():
    """Allocate until OOM."""
    print()
    print("=" * 60)
    print("DEMO 4: Exhaust the allocator")
    print("=" * 60)
    ba = BuddyAllocator()
    allocated = []
    for _ in range(MAX_PAGES + 2):
        pfn = ba.alloc(0)
        if pfn == -1:
            print(f"  OOM after allocating {len(allocated)} pages")
            break
        allocated.append(pfn)
    print(f"  Allocated PFNs (first 10): {sorted(allocated)[:10]} ...")
    print(f"  Free pages remaining: {ba.count_free_pages()}")


if __name__ == "__main__":
    demo_full_alloc_trace()
    demo_coalesce_trace()
    demo_boundary()
    demo_oom()
```

---

## 6. Dry Run with Multiple Examples

### Example 1: alloc(2) from the split-down state

```
STATE (after alloc(0) from DEMO 1):
  free_list[0]={1}, [1]={2}, [2]={4}, [3]={8},
  [4]={16}, [5]={32}, [6]={64}, [7]={}

Request: alloc(order=2)  (4 pages)

  Check free_list[2] = {4} -> non-empty!
  Pop PFN 4 from free_list[2].
  k == order, no expand() needed.
  Return PFN 4.

POST-STATE:
  free_list[0]={1}, [1]={2}, [2]={}, [3]={8},
  [4]={16}, [5]={32}, [6]={64}, [7]={}

  PFNs 4..7 are now allocated to the caller.
```

### Example 2: Free sequence leading to full reconstruction

```
STATE: alloc(0) returned PFN 0, alloc(0) returns PFN 1 next.
  After both allocs:
    free_list[0]={}, [1]={2}, [2]={4}, ...

  free(pfn=1, order=0):
    buddy = 1 ^ 1 = 0     (out of free_list[0]? 0 not in {} -> NO)
    Wait — PFN 0 is NOT in free_list[0] (it was allocated). Stop.
    Insert PFN 1 into free_list[0].
    free_list[0]={1}

  free(pfn=0, order=0):
    buddy = 0 ^ 1 = 1     (1 in free_list[0]? YES)
    Coalesce: remove 1, merged block = PFN 0, order 1.
    buddy = 0 ^ 2 = 2     (2 in free_list[1]? YES)
    Coalesce: remove 2, merged block = PFN 0, order 2.
    buddy = 0 ^ 4 = 4     (4 in free_list[2]? YES)
    Coalesce: remove 4, merged block = PFN 0, order 3.
    buddy = 0 ^ 8 = 8     (8 in free_list[3]? YES)
    Coalesce: remove 8, merged block = PFN 0, order 4.
    buddy = 0 ^ 16 = 16   (16 in free_list[4]? YES)
    Coalesce: remove 16, merged block = PFN 0, order 5.
    buddy = 0 ^ 32 = 32   (32 in free_list[5]? YES)
    Coalesce: remove 32, merged block = PFN 0, order 6.
    buddy = 0 ^ 64 = 64   (64 in free_list[6]? YES)
    Coalesce: remove 64, merged block = PFN 0, order 7.
    buddy = 0 ^ 128 = 128 (>= MAX_PAGES) -> STOP.
    Insert PFN 0 into free_list[7].

POST-STATE:
  free_list[7]={0}    <- fully reconstructed! All 128 pages free.
  free_list[0..6]={}
```

### Example 3: Alloc failure (OOM)

```
Allocate 128 order-0 blocks: PFNs 0..127 all allocated.
  free_list[0..7] = {} (all empty)

alloc(0):
  Loop k=0..7: all free_list[k] empty.
  Return -1 (OOM).

alloc(1):
  Same result: -1.

Note: partial OOM is possible.
  If free_list[0]={3} only:
    alloc(0) -> PFN 3  (succeeds)
    alloc(1) -> searches [1],[2],...[7], all empty -> -1 (OOM)
  A single isolated page cannot satisfy an order-1 request.
```

### Example 4: Interleaved alloc/free, fragmentation check

```
INITIAL: free_list[7]={0}

a0 = alloc(0) -> PFN 0   free_list: [0]={1},[1]={2},...[6]={64}
a1 = alloc(0) -> PFN 1   free_list: [0]={},[1]={2},...
a2 = alloc(0) -> PFN 2   (splits order-1 block {2} -> PFN 2, push 3)
                          free_list: [0]={3},[1]={},[2]={4},...
a3 = alloc(0) -> PFN 3   free_list: [0]={},[1]={},[2]={4},...

Now free in non-buddy order:
  free(a0=0, 0): buddy=1, 1 NOT free -> free_list[0]={0}
  free(a2=2, 0): buddy=3, 3 NOT free -> free_list[0]={0,2}
  free(a1=1, 0): buddy=0, 0 IS free  -> coalesce -> PFN 0, order 1
                  buddy=2, 2 IS free at order 0? 
                  Wait: order is now 1, not 0.
                  buddy = 0 ^ (1<<1) = 2. Is PFN 2 in free_list[1]? NO.
                  -> free_list[1]={0}
  free(a3=3, 0): buddy=2, 2 IS free -> coalesce -> PFN 2, order 1
                  buddy = 2 ^ 2 = 0. Is PFN 0 in free_list[1]? YES!
                  -> coalesce -> PFN 0, order 2.
                  buddy = 0 ^ 4 = 4. Is PFN 4 in free_list[2]? YES.
                  -> coalesce -> PFN 0, order 3. And so on up to order 7.

RESULT: Full coalesce back to free_list[7]={0}.
```

---

## 7. Complexity Analysis

```
Operation       Time            Notes
───────────────────────────────────────────────────────────────────
alloc(order)    O(MAX_ORDER)    Scan at most MAX_ORDER free lists
expand()        O(MAX_ORDER)    At most MAX_ORDER split steps
free(pfn,ord)   O(MAX_ORDER)    At most MAX_ORDER coalesce steps

MAX_ORDER = 8 in our system, 11 in Linux (covers 4KB to 4MB).
All operations are O(log max_pages) = O(log 128) = O(7) ~ O(1) practical.

Internal fragmentation:
  Worst case: request 1 page (order 0) -> allocated 1 page.
              request 65 pages -> must allocate order 7 (128 pages).
              wasted = 128 - 65 = 63 pages = 49% overhead.
  Bound: at most 2x the requested size is allocated (next power of two).
  Average: much lower in practice.

External fragmentation:
  Buddy allocator eliminates external fragmentation asymptotically:
  free blocks at each order are always properly aligned and can
  coalesce. In practice, long-lived allocated blocks at random PFNs
  prevent some coalescing (the "pinned page" problem in Linux).

Space overhead:
  free_list bitmap: MAX_ORDER × MAX_PAGES bits
    = 8 × 128 bits = 128 bytes for our toy system
    = 11 × (4GB/4KB) bits = 11M bits = ~1.4 MB for 4GB RAM (Linux)
  Production: doubly-linked list pointers in struct page instead of bitmap.
```

---

## 8. Follow-up / Optimization

### Q: Why does Linux use MAX_ORDER=11 (not 8)?

```
Linux manages blocks up to order 10 = 2^10 pages = 4096 pages × 4KB = 16MB.
(kernel 5.1+ supports order up to MAX_ORDER-1=10, some configs go higher)

The largest block (order 10, 4MB on 4KB-page x86) is used for:
  - Huge pages (2MB transparent huge pages need order-9 blocks)
  - DMA allocations that require large contiguous physical memory
  - io_uring buffers, GPU memory mappings

Orders 0..3 satisfy most kernel kmalloc() requests.
```

### Q: How does Linux handle NUMA (multiple memory nodes)?

```
Linux maintains per-NUMA-node free_list arrays.
struct zone (ZONE_DMA, ZONE_NORMAL, ZONE_HIGHMEM) each has
its own set of free_list[MAX_ORDER] structures.

Allocation first tries the local NUMA node, then falls back
to remote nodes using the NUMA node distance table.
```

### Q: What is the "free page accounting" problem?

```
After splitting a block, the sub-blocks pushed onto lower free lists
must remember they are "split off" from a larger block. Linux uses
the page_order field in struct page to record the order of each
free block. When a block is allocated, this field is cleared.

This allows free() to know what order to pass: it reads pfn's
page_order at the time of freeing (though the caller must track this
separately for non-page-based allocators like our implementation).
```

### Q: Can buddy allocators handle non-power-of-two memory?

```
Trick: represent non-power-of-two sizes as a union of power-of-two blocks.

Example: 192 pages = 128 + 64
  Initialize: free_list[7].add(0)    (covers 0..127)
              free_list[6].add(128)  (covers 128..191)

The allocator works correctly because each block is independently
aligned. Coalescing still applies within each block's natural range.
```

---

## 9. Connection to Production Code

### Linux `mm/page_alloc.c`

The Linux kernel's physical page allocator is the canonical buddy allocator implementation. Key functions:

```c
// From linux/mm/page_alloc.c (simplified)

// __find_buddy_pfn: the XOR trick in production
static inline unsigned long __find_buddy_pfn(unsigned long page_pfn, int order) {
    return page_pfn ^ (1 << order);
    // Exactly matches our buddy_pfn = pfn ^ (1 << order).
}

// expand: called after finding a larger free block
static void expand(struct zone *zone, struct page *page,
                   int low, int high, int migratetype) {
    unsigned long size = 1 << high;
    while (high > low) {
        high--;
        size >>= 1;
        // page + size is the upper buddy half
        add_to_free_list(&page[size], zone, high, migratetype);
        // ... also marks page[size] as order=high in struct page
    }
    // page[0..size-1] is now a free block of order=low
}

// __free_one_page: the coalescing loop
static inline void __free_one_page(struct page *page,
                                   unsigned long pfn,
                                   struct zone *zone,
                                   unsigned int order,
                                   int migratetype) {
    while (order < MAX_ORDER - 1) {
        unsigned long buddy_pfn = __find_buddy_pfn(pfn, order);
        struct page *buddy = page + (buddy_pfn - pfn);

        // Boundary and validity checks
        if (!page_is_buddy(page, buddy, order))
            break;

        // Remove buddy from its current free list
        del_page_from_free_list(buddy, zone, order);
        // Merge: use lower PFN as base
        combined_pfn = buddy_pfn & pfn;  // equivalent to min()
        page  = page + (combined_pfn - pfn);
        pfn   = combined_pfn;
        order++;
    }
    // Add coalesced block to free list
    add_to_free_list(page, zone, order, migratetype);
}
```

Key differences from our teaching implementation:

| Aspect | Our implementation | Linux production |
|---|---|---|
| Free list structure | bit array | Doubly-linked list in `struct page` |
| Pop operation | Scan bitmap (O(MAX_PAGES)) | `list_first_entry()` O(1) |
| Migratetype | Not modeled | MIGRATE_MOVABLE, UNMOVABLE, RECLAIMABLE |
| Per-CPU cache | Not modeled | `per_cpu_pages` hot-cold cache |
| Watermarks | Not modeled | min/low/high watermarks per zone |
| NUMA | Not modeled | Per-node, per-zone free lists |

### DSP Relevance

On the Hexagon DSP within the ADSP subsystem, physical memory is much smaller (typically 16–64 MB) but is managed similarly. The QuRT microkernel uses a buddy-style physical page allocator to carve memory regions for:

- Per-audio-session working buffers (allocated at session start, freed at stop)
- DMA coherent regions (must be physically contiguous — buddy ensures this)
- Exception vector tables and thread stacks (fixed order allocations)

The XOR buddy formula is particularly attractive on DSP hardware because XOR is a single-cycle operation on the Hexagon RISC architecture, making the coalesce loop extremely tight in the interrupt handler path.

---

*End of Q41 — Buddy Allocator*
