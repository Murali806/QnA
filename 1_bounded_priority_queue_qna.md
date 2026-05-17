# Bounded Priority Queue (Top-K with Replacement)
### Interview Q&A — Firmware / DSP Algorithms Track
---

## 1. Problem Statement

Design a **fixed-capacity max-priority queue** of size `maxSize` that stores
`(value, priority)` pairs and always retains the **top-maxSize
highest-priority elements**.

```
Constraints
───────────
• 1 ≤ maxSize ≤ 1000
• All priorities are non-negative integers (or floats)
• Values are opaque (pointers, IDs, sensor readings, etc.)
• Memory is pre-allocated: two static arrays data[maxSize]
  and priority[maxSize], plus an integer count (0..maxSize)
```

### Operations

| Operation | Signature | Behaviour |
|---|---|---|
| push | `push(val, pri)` | If count < maxSize: append + re-sort. If full and pri > priority[count-1] (the current minimum): replace last element + re-sort. Otherwise: **discard**. |
| peek_top | `peek_top()` | Return data[0], the highest-priority element. |
| pop | `pop()` | Remove and return data[0], shift remaining elements down. |

### Example Sequence to Walk Through

```
maxSize = 3
push(val=10, pri=5)
push(val=20, pri=8)
push(val=30, pri=3)
push(val=40, pri=6)
push(val=50, pri=2)
push(val=60, pri=9)
```

**Expected final state:**
```
index:    0      1      2
data:    [60]   [20]   [40]
priority: [9]    [8]    [6]
```

---

## 2. Understanding the Problem

### What is a Priority Queue?

A priority queue is a container where each element carries a **priority** and
dequeue (or peek) always returns the element with the **highest** (max-heap)
or **lowest** (min-heap) priority.

Think of a hospital triage list: the most critical patient is always treated
first, regardless of arrival order.

```
GENERIC PRIORITY QUEUE (unbounded, max variant)
================================================

push(A, pri=3)          push(B, pri=7)          push(C, pri=1)

  ┌───┐                  ┌───┐                   ┌───┐
  │ A │ pri=3            │ B │ pri=7             │ B │ pri=7   ← always top
  └───┘                  │ A │ pri=3             │ A │ pri=3
                         └───┘                   │ C │ pri=1
                                                 └───┘
```

### What Makes This "Bounded"?

The firmware runs on a **DSP with fixed-size SRAM**. We cannot grow the array
at runtime. Instead we fix a capacity `maxSize = k` and maintain exactly the
**top-k elements by priority**.

Use-cases in embedded / signal-processing:
- Keep the k strongest signal paths out of n candidates.
- Track the k nearest gesture centroids.
- Retain k highest-scoring feature detectors.

### The Sorted-Array Approach

We keep `data[]` and `priority[]` arrays **always sorted descending** by
priority. This means:
- `priority[0]` is the maximum  (easy O(1) peek/pop from front)
- `priority[count-1]` is the minimum  (easy O(1) check before replace)

Re-sorting after each insert uses **insertion sort** because:
1. Only one new element is out of place after an append/replace.
2. Arrays are tiny (k ≤ a few hundred in firmware).
3. Insertion sort is **in-place** and **cache-friendly**.

### Big-Picture Flow

```
                push(val, pri)
                      │
                      ▼
        ┌─────────────────────────┐
        │  count < maxSize ?      │
        └─────────────┬───────────┘
              ✓ yes   │   ✗ no
        ┌─────────────┘   └──────────────────┐
        ▼                                    ▼
┌──────────────┐                  ┌────────────────────────┐
│  APPEND      │                  │  pri > priority[k-1] ? │
│  data[k]=val │                  │  (beats current min?)  │
│  pri[k]=pri  │                  └────────────┬───────────┘
│  count++     │                       ✓ yes   │   ✗ no
└──────┬───────┘                  ┌────────────┘   └────────┐
       │                          ▼                         ▼
       │              ┌──────────────────┐         ┌────────────┐
       │              │  REPLACE last    │         │  DISCARD   │
       │              │  data[k-1]=val   │         │  return    │
       │              │  pri[k-1]=pri    │         └────────────┘
       │              └────────┬─────────┘
       │                       │
       └───────────┬───────────┘
                   ▼
       ┌───────────────────────────┐
       │  INSERTION SORT           │
       │  bubble new element left  │
       │  while pri[i] > pri[i-1]  │
       └───────────┬───────────────┘
                   ▼
            ┌──────────────┐
            │  sorted desc │
            │  pri[0]=max  │
            └──────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Since exactly ONE element is out-of-order after any │
│ append/replace, a single insertion-sort bubble pass │
│ from the tail is sufficient — never need full sort. │
└─────────────────────────────────────────────────────┘
```

### State-Evolution Snapshots (the 6-push sequence)

```
S0 init           S1 push(10,5)     S2 push(20,8)     S3 push(30,3)
count=0           count=1           count=2           count=3 (FULL)
[ _][ _][ _]      [10][ _][ _]      [20][10][ _]      [20][10][30]
[ _][ _][ _]      [ 5][ _][ _]      [ 8][ 5][ _]      [ 8][ 5][ 3]
                       ▲                  ▲                       ▲
                    appended         bubbled left               appended
                                                                (no swap)

   ─append→            ─append+sort→       ─append→           ─replace+sort→

S4 push(40,6)     S5 push(50,2)     S6 push(60,9)
6>3 ✓ replace     2>5 ✗ DISCARD     9>5 ✓ replace
[20][40][10]      [20][40][10]      [60][20][40]
[ 8][ 6][ 5]      [ 8][ 6][ 5]      [ 9][ 8][ 6]
      ▲           (unchanged)        ▲
   bubbled                        bubbled all the way to head
```

---

## 3. Visual Walkthrough

We trace each `push` call, showing the array before and after, plus the
insertion-sort bubble steps.

### Legend

```
┌─────────────────────────────────────────────────────────┐
│  Slot:  [  0  ] [  1  ] [  2  ]   count   state         │
│         highest         lowest                          │
│                                                         │
│  ▲  = element being moved right during sort             │
│  ●  = newly inserted / replaced element                 │
│  ↔  = swap arrows                                       │
└─────────────────────────────────────────────────────────┘
```

---

### push(val=10, pri=5)  — count was 0, now 1

**Before:**
```
data[]     : [  _  ] [  _  ] [  _  ]    count=0
priority[] : [  _  ] [  _  ] [  _  ]
```

count < maxSize → append at index 0, count becomes 1.
Only one element: insertion sort is trivially done.

**After:**
```
data[]     : [ 10  ] [  _  ] [  _  ]    count=1
priority[] : [  5  ] [  _  ] [  _  ]
                ●
```

---

### push(val=20, pri=8)  — count was 1, now 2

**Append at index 1:**
```
data[]     : [ 10  ] [ 20  ] [  _  ]    count=2
priority[] : [  5  ] [  8  ] [  _  ]
                         ●
```

**Insertion sort — bubble ● leftward while pri > left neighbour:**
```
Step 1: compare index 1 (pri=8) vs index 0 (pri=5)
        8 > 5 → SWAP
        ↔ ↔ ↔ ↔ ↔
data[]     : [ 20  ] [ 10  ] [  _  ]
priority[] : [  8  ] [  5  ] [  _  ]
               ●
        index 0 reached → done
```

**After:**
```
data[]     : [ 20  ] [ 10  ] [  _  ]    count=2
priority[] : [  8  ] [  5  ] [  _  ]
```

---

### push(val=30, pri=3)  — count was 2, now 3

**Append at index 2:**
```
data[]     : [ 20  ] [ 10  ] [ 30  ]    count=3
priority[] : [  8  ] [  5  ] [  3  ]
                                 ●
```

**Insertion sort:**
```
Step 1: compare index 2 (pri=3) vs index 1 (pri=5)
        3 > 5? NO → stop immediately, already in place.
```

**After:**
```
data[]     : [ 20  ] [ 10  ] [ 30  ]    count=3
priority[] : [  8  ] [  5  ] [  3  ]
```

Queue is now **full** (count == maxSize == 3).
Current minimum = priority[2] = 3.

---

### push(val=40, pri=6)  — FULL, check replacement

```
                    NEW ELEMENT
                   ┌────────────┐
                   │ val=40     │
                   │ pri=6      │
                   └────────────┘
                          │
                          ▼
             Is 6 > current_min (3) ?
                        YES
                          │
          ┌───────────────▼───────────────┐
          │  Replace last element         │
          │  data[2]     = 40             │
          │  priority[2] = 6              │
          └───────────────────────────────┘
```

**After replacement (before sort):**
```
data[]     : [ 20  ] [ 10  ] [ 40  ]
priority[] : [  8  ] [  5  ] [  6  ]
                                 ●
```

**Insertion sort:**
```
Step 1: compare index 2 (pri=6) vs index 1 (pri=5)
        6 > 5 → SWAP
        ↔ ↔ ↔ ↔ ↔
data[]     : [ 20  ] [ 40  ] [ 10  ]
priority[] : [  8  ] [  6  ] [  5  ]
                       ●

Step 2: compare index 1 (pri=6) vs index 0 (pri=8)
        6 > 8? NO → stop.
```

**After:**
```
data[]     : [ 20  ] [ 40  ] [ 10  ]    count=3
priority[] : [  8  ] [  6  ] [  5  ]
```

Current minimum = priority[2] = 5.

---

### push(val=50, pri=2)  — FULL, check replacement

```
                    NEW ELEMENT
                   ┌────────────┐
                   │ val=50     │
                   │ pri=2      │
                   └────────────┘
                          │
                          ▼
             Is 2 > current_min (5) ?
                        NO
                          │
                    ┌─────▼─────┐
                    │  DISCARD  │
                    └───────────┘
```

**After:** (unchanged)
```
data[]     : [ 20  ] [ 40  ] [ 10  ]    count=3
priority[] : [  8  ] [  6  ] [  5  ]
```

---

### push(val=60, pri=9)  — FULL, check replacement

```
                    NEW ELEMENT
                   ┌────────────┐
                   │ val=60     │
                   │ pri=9      │
                   └────────────┘
                          │
                          ▼
             Is 9 > current_min (5) ?
                        YES
                          │
          ┌───────────────▼───────────────┐
          │  Replace last element         │
          │  data[2]     = 60             │
          │  priority[2] = 9              │
          └───────────────────────────────┘
```

**After replacement (before sort):**
```
data[]     : [ 20  ] [ 40  ] [ 60  ]
priority[] : [  8  ] [  6  ] [  9  ]
                                 ●
```

**Insertion sort:**
```
Step 1: compare index 2 (pri=9) vs index 1 (pri=6)
        9 > 6 → SWAP
        ↔ ↔ ↔ ↔ ↔
data[]     : [ 20  ] [ 60  ] [ 40  ]
priority[] : [  8  ] [  9  ] [  6  ]
                       ●

Step 2: compare index 1 (pri=9) vs index 0 (pri=8)
        9 > 8 → SWAP
        ↔ ↔ ↔ ↔ ↔
data[]     : [ 60  ] [ 20  ] [ 40  ]
priority[] : [  9  ] [  8  ] [  6  ]
               ●

Step 3: index 0 reached → done
```

**Final state:**
```
data[]     : [ 60  ] [ 20  ] [ 40  ]    count=3
priority[] : [  9  ] [  8  ] [  6  ]
```

---

## 4. Approach & Algorithm

```
PUSH(val, pri):
─────────────────────────────────────────────────────────
1. IF count < maxSize:
       data[count]     = val
       priority[count] = pri
       count++
       GOTO step 3

2. ELSE IF pri > priority[count-1]:        // better than current min
       data[count-1]     = val             // overwrite last slot
       priority[count-1] = pri
       // count stays the same
       GOTO step 3

   ELSE:
       RETURN  (discard)

3. INSERTION SORT (single pass from count-1 down to 0):
       i = count - 1
       WHILE i > 0 AND priority[i] > priority[i-1]:
           SWAP(data[i], data[i-1])
           SWAP(priority[i], priority[i-1])
           i--
─────────────────────────────────────────────────────────
```

Why insertion sort and not qsort / std::sort?
- After one append or one replace, **exactly one element** is out of order.
- Insertion sort's inner loop runs at most O(k) swaps, same worst case, but
  hits the best case (already sorted) with O(1) comparisons for discard path.
- No function-pointer overhead, no recursion stack — critical on DSP.

---

## 5. Annotated Solution

### C Implementation (matches firmware style)

```c
/*
 * sns_odp_s2a_priority_queue  —  bounded top-K priority queue
 *
 * Arrays are caller-allocated; this code only manages indices.
 */

#include <stdint.h>
#include <stdbool.h>

#define MAX_PQ_SIZE 16

typedef struct {
    int32_t  data[MAX_PQ_SIZE];   /* opaque payload (sensor ID, value, …) */
    int32_t  priority[MAX_PQ_SIZE]; /* descending: [0] is max             */
    int32_t  count;               /* number of valid entries               */
    int32_t  maxSize;             /* capacity                              */
} PriorityQueue;

/* ── initialise ─────────────────────────────────────────────────────────── */
void pq_init(PriorityQueue *pq, int32_t maxSize)
{
    pq->count   = 0;
    pq->maxSize = maxSize;
    /* data[] / priority[] contents are irrelevant until count > 0 */
}

/* ── push ───────────────────────────────────────────────────────────────── */
bool pq_push(PriorityQueue *pq, int32_t val, int32_t pri)
{
    int32_t i;

    if (pq->count < pq->maxSize) {
        /* ── CASE A: still room — just append ──────────────────────────── */
        pq->data[pq->count]     = val;
        pq->priority[pq->count] = pri;
        pq->count++;

    } else if (pri > pq->priority[pq->count - 1]) {
        /* ── CASE B: full, but new element beats the current minimum ────── */
        /* Overwrite the last (lowest-priority) slot                        */
        pq->data[pq->count - 1]     = val;
        pq->priority[pq->count - 1] = pri;
        /* count does NOT change — still maxSize elements                   */

    } else {
        /* ── CASE C: full, new element is not good enough — discard ─────── */
        return false;
    }

    /* ── INSERTION SORT: bubble the newly placed element leftward ────────
     *   Invariant: everything to the left of i is already sorted desc.
     *   We only need one pass because at most one element is misplaced.   */
    i = pq->count - 1;
    while (i > 0 && pq->priority[i] > pq->priority[i - 1]) {
        /* Swap priorities */
        int32_t tmp_pri       = pq->priority[i];
        pq->priority[i]       = pq->priority[i - 1];
        pq->priority[i - 1]   = tmp_pri;
        /* Swap corresponding data */
        int32_t tmp_data      = pq->data[i];
        pq->data[i]           = pq->data[i - 1];
        pq->data[i - 1]       = tmp_data;

        i--;
    }
    return true;
}

/* ── peek top (highest priority) ────────────────────────────────────────── */
int32_t pq_peek(const PriorityQueue *pq)
{
    if (pq->count == 0) return -1; /* sentinel */
    return pq->data[0];
}

/* ── pop (remove highest priority) ─────────────────────────────────────── */
int32_t pq_pop(PriorityQueue *pq)
{
    if (pq->count == 0) return -1;
    int32_t val = pq->data[0];
    /* Shift everything left by one  —  O(k) */
    for (int32_t i = 0; i < pq->count - 1; i++) {
        pq->data[i]     = pq->data[i + 1];
        pq->priority[i] = pq->priority[i + 1];
    }
    pq->count--;
    return val;
}
```

### Python Implementation

```python
class BoundedPriorityQueue:
    """
    Fixed-capacity max-priority queue (top-k by priority).
    Internal arrays stay sorted descending by priority.
    """

    def __init__(self, max_size: int):
        self.max_size = max_size
        self.data: list     = []   # opaque values
        self.priority: list = []   # parallel priorities

    # ── push ──────────────────────────────────────────────────────────────
    def push(self, val, pri) -> bool:
        count = len(self.data)

        if count < self.max_size:
            # CASE A: room available — append
            self.data.append(val)
            self.priority.append(pri)

        elif pri > self.priority[-1]:
            # CASE B: full, but new element beats current minimum
            self.data[-1]     = val      # overwrite last slot
            self.priority[-1] = pri

        else:
            # CASE C: not good enough — discard
            return False

        # Insertion sort: bubble last element leftward (one pass)
        i = len(self.data) - 1
        while i > 0 and self.priority[i] > self.priority[i - 1]:
            # swap priorities
            self.priority[i], self.priority[i-1] = \
                self.priority[i-1], self.priority[i]
            # swap data
            self.data[i], self.data[i-1] = \
                self.data[i-1], self.data[i]
            i -= 1

        return True

    # ── helpers ───────────────────────────────────────────────────────────
    def peek(self):
        return self.data[0] if self.data else None

    def pop(self):
        if not self.data:
            return None
        val = self.data.pop(0)
        self.priority.pop(0)
        return val

    def __repr__(self):
        pairs = list(zip(self.data, self.priority))
        return f"PQ(max={self.max_size}) {pairs}"


# ── driver ────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    pq = BoundedPriorityQueue(max_size=3)
    ops = [(10,5),(20,8),(30,3),(40,6),(50,2),(60,9)]
    for val, pri in ops:
        accepted = pq.push(val, pri)
        print(f"push(val={val}, pri={pri}) -> {'OK' if accepted else 'DISCARDED'}")
        print(f"  state: {pq}")
```

---

## 6. Dry Run with Multiple Examples

### Example A — the walkthrough sequence (summary table)

```
╔══════╦══════╦══════╦════════════════════════════════╦════════╗
║ Step ║  val ║  pri ║  data[] / priority[]           ║ action ║
╠══════╬══════╬══════╬════════════════════════════════╬════════╣
║  1   ║  10  ║   5  ║  [10]             / [5]        ║ append ║
║  2   ║  20  ║   8  ║  [20,10]          / [8,5]      ║ append ║
║  3   ║  30  ║   3  ║  [20,10,30]       / [8,5,3]    ║ append ║
║  4   ║  40  ║   6  ║  [20,40,10]       / [8,6,5]    ║ replac ║
║  5   ║  50  ║   2  ║  [20,40,10]       / [8,6,5]    ║ discrd ║
║  6   ║  60  ║   9  ║  [60,20,40]       / [9,8,6]    ║ replac ║
╚══════╩══════╩══════╩════════════════════════════════╩════════╝
```

### Example B — all priorities equal

```
maxSize=2
push(val=A, pri=5): append → data=[A]  pri=[5]
push(val=B, pri=5): append → data=[A,B] pri=[5,5]  (sort: 5>5? no, stays)
push(val=C, pri=5): full, 5>5? NO → DISCARD
push(val=D, pri=6): full, 6>5? YES, replace last
  before sort: data=[A,D] pri=[5,6]
  sort:        6>5 → swap → data=[D,A] pri=[6,5]
Final: data=[D,A] pri=[6,5]
```

### Mini-Example — maxSize=2, simple numbers

```
Operations: push(A,1) push(B,3) push(C,2) push(D,4)

╔═════════════╦═════════════════════════════╦═══════════════╗
║ Step        ║ data / priority             ║ action        ║
╠═════════════╬═════════════════════════════╬═══════════════╣
║ push(A, 1)  ║ [A]    / [1]                ║ append        ║
║ push(B, 3)  ║ [B,A]  / [3,1]              ║ append+sort   ║
║ push(C, 2)  ║ [B,C]  / [3,2]              ║ replace last  ║
║             ║         (2>1 → replace, no  ║               ║
║             ║          swap because 2<3)  ║               ║
║ push(D, 4)  ║ [D,B]  / [4,3]              ║ replace+sort  ║
║             ║         (4>2 → replace,     ║               ║
║             ║          4>3 → swap to top) ║               ║
╚═════════════╩═════════════════════════════╩═══════════════╝

Step-by-step iteration table for the insertion sort inside push(D,4):
┌──────┬──────────┬──────────┬─────────────────┬────────┐
│ iter │ i        │ pri[i]   │ pri[i-1]        │ action │
├──────┼──────────┼──────────┼─────────────────┼────────┤
│  1   │ 1 (last) │ 4        │ 3               │ SWAP   │
│  2   │ 0 (head) │ —        │ —               │ STOP   │
└──────┴──────────┴──────────┴─────────────────┴────────┘
```

### Example C — descending input (degenerate)

```
maxSize=3
push(val=X, pri=10): [X]          / [10]
push(val=Y, pri=7):  [X,Y]        / [10,7]
push(val=Z, pri=4):  [X,Y,Z]      / [10,7,4]
push(val=W, pri=1):  1>4? NO → DISCARD (every subsequent push is also discarded)
push(val=V, pri=2):  2>4? NO → DISCARD

Insertion sort is O(1) each time (element lands at end, no swaps).
This is the BEST CASE for this algorithm.
```

---

## 7. Complexity Analysis

```
┌──────────────────────────────────────────────────────────────┐
│  Operation    │  Time          │  Space                      │
├──────────────────────────────────────────────────────────────┤
│  push (best)  │  O(1)          │  O(1) extra (in-place sort) │
│  (discard or  │                │                             │
│   append to   │                │                             │
│   already-    │                │                             │
│   sorted end) │                │                             │
├──────────────────────────────────────────────────────────────┤
│  push (worst) │  O(k)          │  O(1) extra                 │
│  (new element │  (k swaps to   │                             │
│   is new max) │   bubble to    │                             │
│               │   front)       │                             │
├──────────────────────────────────────────────────────────────┤
│  push n items │  O(n·k)        │  O(k) total for arrays      │
│  overall      │  = O(n·maxSize)│                             │
├──────────────────────────────────────────────────────────────┤
│  peek_top     │  O(1)          │  O(1)                       │
│  pop          │  O(k)          │  O(1) (shift down)          │
└──────────────────────────────────────────────────────────────┘
```

For firmware with `maxSize ≤ 20` and infrequent inserts the O(k²) total cost
is entirely acceptable and avoids heap-management overhead.

### Edge Case — Empty / Boundary Behaviour

```
┌──────────────────────────────────────────────────────────────┐
│ EDGE CASE: maxSize=1 (degenerate top-1, "running max")       │
│                                                              │
│   push(A,5)    count=0<1 → append:  data=[A]   pri=[5]      │
│   push(B,3)    full, 3>5? NO  → DISCARD                      │
│   push(C,7)    full, 7>5? YES → replace: data=[C] pri=[7]    │
│   peek_top()   → C  ✓   (algorithm reduces to "track max")   │
│                                                              │
│ EDGE CASE: pop() on empty queue                              │
│   count==0 → return -1 sentinel (no underflow, no crash)     │
│                                                              │
│ EDGE CASE: pri tied with current minimum                     │
│   pri == priority[count-1] → strict `>` so DISCARDED.        │
│   This is intentional: avoids churn on equal-priority floods.│
│                                                              │
│ EDGE CASE: all-equal priorities (push 5×(_, 7) into k=3)     │
│   First 3 appended; remaining 2 discarded (7>7 is false).   │
│   Stability: insertion order preserved among ties.           │
└──────────────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ "Bounded top-k" reframes a UNBOUNDED priority queue │
│ into a fixed-memory streaming filter: only the      │
│ current minimum-of-top-k matters as the gate.       │
└─────────────────────────────────────────────────────┘
```

---

## 8. Follow-up / Optimization — Min-Heap Approach

**Question:** For large k (say k=10000), how do you reduce push complexity
from O(k) to O(log k)?

**Answer:** Use a **min-heap** of size k.

```
KEY INSIGHT
───────────
Instead of keeping the array sorted descending (so we can O(1)
check the minimum at the back), use a min-heap where the MINIMUM
element is always at the ROOT.

Min-heap of size k stores the TOP-k elements.
• To check "is new element good enough?":  compare with heap root  O(1)
• If yes: replace root, sift down                                  O(log k)
• If no: discard                                                   O(1)
```

### Min-Heap Diagram (k=3, after the same 6 pushes)

```
Push sequence: (10,5) (20,8) (30,3) (40,6) (50,2) (60,9)

After push(10,5):          After push(20,8):          After push(30,3):
       [5]                        [5]                        [3]
                                 /                          /   \
                               [8]                        [8]   [5]

Heap is MIN-heap: root = smallest priority in top-k set.

push(40,6): 6 > root(3)?  YES
  Replace root with 6, sift down:
       [6]          sift:       [5]
      /   \        ─────→      /   \
    [8]   [5]                [8]   [6]
  root=5, heap contains {8,6,5}

push(50,2): 2 > root(5)?  NO → DISCARD

push(60,9): 9 > root(5)?  YES
  Replace root with 9, sift down:
       [9]          sift:       [6]
      /   \        ─────→      /   \
    [8]   [6]                [8]   [9]
  root=6, heap contains {8,9,6}

Final top-3 (unordered in heap): priorities {9,8,6} ✓
```

### Complexity Comparison Table

```
╔══════════════════════╦══════════════════╦══════════════════╗
║                      ║  Sorted Array    ║  Min-Heap        ║
╠══════════════════════╬══════════════════╬══════════════════╣
║ push (good element)  ║  O(k)            ║  O(log k)        ║
║ push (discard)       ║  O(1)            ║  O(1)            ║
║ n pushes worst-case  ║  O(n·k)          ║  O(n·log k)      ║
║ peek min (threshold) ║  O(1) [last idx] ║  O(1) [root]     ║
║ extract top-k sorted ║  O(1) [already]  ║  O(k·log k)      ║
║ memory locality      ║  excellent       ║  good            ║
║ code simplicity      ║  very simple     ║  moderate        ║
╚══════════════════════╩══════════════════╩══════════════════╝
```

For the firmware use-case (k ≤ 20, n ≤ 100 sensor samples per second) the
sorted array wins on simplicity and cache performance. For a recommender
system selecting top-1000 results from 1 million candidates, the min-heap
reduces O(n·k) = O(10^9) to O(n·log k) = O(20·10^6).

### Three-Way Approach Comparison (Tradeoff Table)

```
╔═════════════════════════╦═══════════════╦═══════════════╦══════════════════╗
║                         ║ Sorted Array  ║ Min-Heap      ║ Sorted Linked    ║
║                         ║ (this Q)      ║ (binary)      ║ List             ║
╠═════════════════════════╬═══════════════╬═══════════════╬══════════════════╣
║ push (good element)     ║ O(k)          ║ O(log k)      ║ O(k)  (find pos) ║
║ push (discard)          ║ O(1)          ║ O(1)          ║ O(1) (head check)║
║ peek max                ║ O(1)          ║ O(k)*         ║ O(1)             ║
║ peek min (threshold)    ║ O(1)          ║ O(1) [root]   ║ O(1)             ║
║ pop max                 ║ O(k) shift    ║ O(k log k)*   ║ O(1)             ║
║ memory layout           ║ contiguous    ║ contiguous    ║ scattered        ║
║ cache locality          ║ excellent     ║ good          ║ poor             ║
║ pointer overhead        ║ none          ║ none          ║ 2 ptrs/node      ║
║ in-place / no malloc    ║ ✓             ║ ✓             ║ needs node pool  ║
║ code lines              ║ ~30           ║ ~60           ║ ~50              ║
║ best for                ║ small k       ║ large k       ║ rare today       ║
╚═════════════════════════╩═══════════════╩═══════════════╩══════════════════╝

* min-heap stores TOP-k with min at root; finding/popping the max requires
  scanning all k elements (the max is at some leaf, not root).
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Pick the data structure based on which extremum you │
│ query: peek-MIN heap for "is new element good       │
│ enough?" gating; sorted-DESC array for "give me the │
│ current top" reads.                                 │
└─────────────────────────────────────────────────────┘
```

---

## 9. Connection to Production Code

The source file `sns_odp_s2a_priority_queue.c` in the Qualcomm ADSP firmware
implements exactly this pattern for the **Step-to-Activity (S2A)** algorithm.

The S2A algorithm accumulates candidate activity hypotheses (walking, running,
cycling, …) over a sliding window of accelerometer samples. Each hypothesis
has a computed likelihood score (the "priority"). Only the top-k hypotheses
are retained at any time to limit SRAM and CPU budget on the DSP.

The insertion-sort choice reflects:
- k ≤ 8 in the deployed configuration, making O(k²) negligible.
- No dynamic memory allocation in DSP firmware (heap is forbidden in ISR
  context).
- The sorted array doubles as the final output buffer: the top result is
  always at index 0, readable without an extra extraction step.
