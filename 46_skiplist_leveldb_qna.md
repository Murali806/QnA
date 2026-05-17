# Q46 — Skip List (LevelDB SkipList)

**Difficulty:** Hard
**Source:** Google LevelDB `db/skiplist.h` — `SkipList<Key, Comparator>`; also used in Redis sorted sets, RocksDB memtable
**Topic:** Skip list, probabilistic data structure, lock-free concurrent reads, memtable

---

## 1. Problem Statement

Implement `SkipList<int>` with `MAX_HEIGHT=8` and promotion probability `p=0.25`:

```
random_height()                    → pick node height by coin-flip loop (1..MAX_HEIGHT)
find_greater_or_equal(key, update) → traverse from top level; fill update[] predecessors
insert(key)                        → insert key using update[] splice
contains(key)                      → return true if key is in the list
iterator: begin() / end() / next() → in-order traversal
```

### Constraints

- The list is **sorted** in ascending order at all times.
- Duplicate keys are not inserted.
- `random_height()` returns `h` with probability `p^(h-1) * (1-p)` — each additional level exists with probability `p=0.25`.
- `find_greater_or_equal` returns the first node with key >= query, and also fills `update[i]` with the last node at level `i` whose key is strictly less than the query (used for splicing during insert).
- Demonstrate: insert `[3, 6, 7, 9, 12, 19, 17, 26]` with given heights `[1, 2, 1, 3, 1, 2, 2, 1]`, then draw the resulting structure.
- Explain why the **expected** number of comparisons is O(log n) despite the random height assignment.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                  SKIP LIST OPERATION PIPELINE                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   client request                                                 │
│        │                                                         │
│        ▼                                                         │
│   ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│   │ insert(key) │───▶│ find_ge(key, │───▶│ random_height() │    │
│   └─────────────┘    │   update[])  │    │  coin-flip loop │    │
│                      └──────┬───────┘    └────────┬────────┘    │
│   ┌─────────────┐           │                     │             │
│   │contains(key)│──────────▶│                     ▼             │
│   └─────────────┘           │             ┌──────────────┐      │
│                             │             │ allocate node│      │
│   ┌─────────────┐           ▼             │ height = h   │      │
│   │ iterate     │───▶ level-0 walk        └──────┬───────┘      │
│   └─────────────┘                                │              │
│                                                  ▼              │
│                                          ┌──────────────┐       │
│                                          │ splice into  │       │
│                                          │ levels 0..h-1│       │
│                                          │ via update[] │       │
│                                          └──────┬───────┘       │
│                                                 ▼               │
│                                           ┌─────────┐           │
│                                           │ DONE    │           │
│                                           └─────────┘           │
│                                                                  │
│   Search path: top-right ▶▶▶ drop ▼ right ▶ drop ▼ ... level 0  │
└──────────────────────────────────────────────────────────────────┘
```

### What Is a Skip List?

A skip list is a **layered linked list**. Level 0 contains all nodes (a sorted singly-linked list). Level 1 contains a random subset (approximately every 1/p nodes). Level 2 is a further subset, and so on:

```
Level 3:  head ─────────────────────────────── [9] ──────────────────── tail
Level 2:  head ─────────── [6] ──────────────── [9] ─── [17] ─────────── tail
Level 1:  head ─────────── [6] ──────────────── [9] ─── [17] ─ [19] ──── tail
Level 0:  head ─ [3] ─ [6] ─ [7] ─ [9] ─ [12] ─ [17] ─ [19] ─ [26] ─── tail
```

Search starts at the top level and drops down, achieving O(log n) expected steps.

### Why O(log n) Expected Comparisons?

**Backward analysis argument (Pugh, 1990):**

Imagine tracing a search path **backwards** from the found node upward and to the left. At each step the path either:
- Climbs one level (probability p), or
- Moves left one node (probability 1-p).

The path terminates when it reaches the head sentinel or the maximum level. This is a Negative Binomial random walk. The expected number of steps to climb k levels is k/p. Since the maximum useful height is log_{1/p}(n), the total expected steps ≈ log_{1/p}(n) / p = O(log n).

With p=0.25: expected comparisons ≈ (4/3) * log_4(n) + O(1) ≈ O(log n).

### Comparison to Balanced BSTs

| Property              | Skip List               | Red-Black Tree        |
|-----------------------|-------------------------|-----------------------|
| Insert complexity     | O(log n) expected       | O(log n) worst-case   |
| Lock-free reads       | Easy (pointer immutable once set) | Requires rebalancing |
| Implementation lines  | ~200                    | ~500+                 |
| Cache locality        | Lower (pointer-heavy)   | Similar               |
| Ordered iteration     | O(1) next (level-0 walk) | O(log n) successor    |

LevelDB chose skip list for the memtable precisely because **concurrent reads require no locking**: a reader follows forward pointers that are written once and never modified. Writes use a per-list mutex but readers only need a memory barrier.

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ A skip list is a probabilistic, layered linked list │
│ that achieves O(log n) expected search via express  │
│ lanes — search starts top-right, drops on overshoot.│
└─────────────────────────────────────────────────────┘
```

### State Evolution: Tower Heights and Search Path

Tower heights as inserts arrive (heights `[1,2,1,3,1,2,2,1]`):

```
After insert(3, h=1):
  L0:  HEAD─[3]─TAIL                    cur_height=1

After insert(6, h=2):
  L1:  HEAD─────[6]─TAIL                cur_height=2
  L0:  HEAD─[3]─[6]─TAIL

After insert(7, h=1):
  L1:  HEAD─────[6]─────TAIL
  L0:  HEAD─[3]─[6]─[7]─TAIL

After insert(9, h=3):
  L2:  HEAD─────────────[9]─TAIL        cur_height=3
  L1:  HEAD─────[6]─────[9]─TAIL
  L0:  HEAD─[3]─[6]─[7]─[9]─TAIL

After insert(12, h=1):
  L2:  HEAD─────────────[9]──────TAIL
  L1:  HEAD─────[6]─────[9]──────TAIL
  L0:  HEAD─[3]─[6]─[7]─[9]─[12]─TAIL

After insert(19, h=2):
  L2:  HEAD─────────────[9]───────────TAIL
  L1:  HEAD─────[6]─────[9]──────[19]─TAIL
  L0:  HEAD─[3]─[6]─[7]─[9]─[12]─[19]─TAIL

After insert(17, h=2):
  L2:  HEAD─────────────[9]────────────────TAIL
  L1:  HEAD─────[6]─────[9]─────[17]─[19]─TAIL
  L0:  HEAD─[3]─[6]─[7]─[9]─[12]─[17]─[19]─TAIL

After insert(26, h=1):  (final)
  L2:  HEAD─────────────[9]──────────────────────TAIL
  L1:  HEAD─────[6]─────[9]─────[17]─[19]────────TAIL
  L0:  HEAD─[3]─[6]─[7]─[9]─[12]─[17]─[19]─[26]─TAIL
```

### Search Path for contains(17) — Zigzag Top-Right to Bottom

```
                    ▶ (advance right)         ▼ (drop level)

L2:  HEAD ────────────── [9] ────────────────────── TAIL
       ▼ start            │
       │     stay (HEAD)  ▶  9 < 17, advance
       │                  │
L1:  HEAD ───── [6] ──── [9] ──── [17] ── [19] ── TAIL
                          │       ▲stop
                          ▼       │
                          │  9.fwd[1]=[19] >= 17, stop, drop
L1: at [9] ──────────────────▶ drop to L0
                          ▼
L0:  HEAD ─ [3] ─ [6] ─ [7] ─ [9] ─ [12] ─ [17] ─ [19] ─ [26] ─ TAIL
                                    │       ▲ FOUND
                                    ▶ 12 < 17, advance to [12]
                                            ▶ 17 == 17, return [17] ✓

Total comparisons: 4  (vs 8 for level-0 linear scan)
```

### Step-by-Step Trace Table for find_ge(17)

```
| step | level | node | next.key | action          | update[] state            |
|------|-------|------|----------|-----------------|---------------------------|
|  1   |   2   | HEAD |    9     | 9<17  advance   | -                         |
|  2   |   2   |  9   |   inf    | TAIL stop       | update[2]=[9]             |
|  3   |   1   |  9   |   19     | 19>=17 stop     | update[1]=[9]             |
|  4   |   0   |  9   |   12     | 12<17 advance   | -                         |
|  5   |   0   |  12  |   19     | 19>=17 stop     | update[0]=[12]            |
| ret  |   -   |  -   |    -     | found = [19]    | scan inserts before [19]  |
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The update[] array is the splice manifest — at each │
│ level it records the LAST node strictly less than   │
│ the key, which becomes the new node's predecessor.  │
└─────────────────────────────────────────────────────┘
```

### Mini-Example: Build a Tiny Skip List with [10, 20, 5]

```
heights = [1, 2, 1]

insert(10, h=1):
  update = [HEAD]
  L0:  HEAD─[10]─TAIL

insert(20, h=2):  cur_height grows 1→2
  L1: update[1]=HEAD (10 has no L1, so HEAD reaches TAIL at L1)
  L0: 10<20 → update[0]=[10]
  L1:  HEAD─────[20]─TAIL
  L0:  HEAD─[10]─[20]─TAIL

insert(5, h=1):
  L1: HEAD.fwd[1]=[20] >= 5 → no advance (5 doesn't get an L1)
  L0: HEAD.fwd[0]=[10] >= 5 → update[0]=HEAD
  splice: HEAD.fwd[0] = [5]; [5].fwd[0] = [10]
  L1:  HEAD──────────[20]─TAIL
  L0:  HEAD─[5]─[10]─[20]─TAIL
```

### Edge Cases

**Insert at very front (smallest key):** When the new key is smaller than every
existing key, find_ge fills `update[lvl] = HEAD` for every level. The splice
attaches the new node directly after HEAD at every level it occupies — no
special-case code needed. The HEAD sentinel makes "first-position" insert
identical to any other insert.

```
Existing: HEAD ─ [10] ─ [20] ─ TAIL    insert(1, h=2):
                                       update = [HEAD, HEAD]
Result:   L1: HEAD ─ [1] ────── [20] ─ TAIL    (if 20 has L1)
          L0: HEAD ─ [1] ─ [10] ─ [20] ─ TAIL
```

**Duplicate keys:** `find_ge` returns the existing node, `key == found.key`
triggers the early return — the duplicate is silently dropped. To support
multimaps (LevelDB encodes (user_key, sequence_number) so all keys are unique
even when user_keys collide), you bake the discriminator into the comparator.

### Comparison Table: Skip List vs Alternatives

```
| Property            | Skip List   | B-Tree       | RB-Tree      | Hash Map   |
|---------------------|-------------|--------------|--------------|------------|
| Search              | O(log n) E  | O(log n) WC  | O(log n) WC  | O(1) avg   |
| Insert              | O(log n) E  | O(log n) WC  | O(log n) WC  | O(1) avg   |
| Range scan          | O(k) easy   | O(k) easy    | O(k) succ    | O(n) sort  |
| Ordered iteration   | O(1)/step   | O(1)/step    | O(log n) succ| not avail  |
| Concurrent reads    | lock-free   | latch coupl. | hard         | lock-free  |
| Cache locality      | poor (ptr)  | excellent    | poor (ptr)   | medium     |
| Disk friendly       | no          | YES (page)   | no           | no         |
| Code complexity     | ~200 LOC    | ~800 LOC     | ~500 LOC     | ~150 LOC   |
| Worst case          | O(n) rare   | O(log n)     | O(log n)     | O(n) rare  |
| Used by             | LevelDB,    | InnoDB, BTRFS| std::map     | std::      |
|                     | Redis, Roc. | PostgreSQL   | Linux rbtree | unordered  |
```

`E` = expected, `WC` = worst-case.

### LevelDB Memtable Context

```
Write path:
  client write → WAL (write-ahead log, sequential IO)
                → memtable (SkipList in DRAM)

Flush path (background):
  memtable full → immutable memtable → SST file (sorted string table)

Read path:
  xa_load memtable (SkipList::contains / Get)
  → if not found: search immutable memtable
  → if not found: binary search SST files (level 0..6)
```

The SkipList must support **concurrent reads** during compaction without locking. LevelDB achieves this by: inserting a node in two phases — first write all forward pointers (with `std::memory_order_release`), then swing the predecessor's pointer to the new node. Readers using `std::memory_order_acquire` always see a consistent state.

---

## 3. Visual Walkthrough

### Insert Sequence with Heights [1,2,1,3,1,2,2,1]

Keys inserted: 3(h=1), 6(h=2), 7(h=1), 9(h=3), 12(h=1), 19(h=2), 17(h=2), 26(h=1)

After all insertions, the skip list (levels 0..2, showing level 3 only for key 9):

```
Level 3:  HEAD ──────────────────────────────────────────── [9] ─── TAIL
           │                                                  │
Level 2:  HEAD ─────────── [6] ─────────────── [9] ─── [17] ─── [19] ─── TAIL
           │                │                   │        │        │
Level 1:  HEAD ─────────── [6] ─────────────── [9] ─── [17] ─── [19] ─── TAIL
           │                │                   │        │        │
Level 0:  HEAD ─── [3] ─── [6] ─── [7] ─── [9] ─── [12] ─── [17] ─── [19] ─── [26] ─── TAIL
```

Each column represents one node. A node at height h occupies levels 0..h-1. TAIL is a sentinel with key = +infinity.

### update[] Array During insert(17) — Predecessor Tracking

Before 17 is inserted, `find_greater_or_equal(17, update)` runs:

```
Start at level 3, node = HEAD
  Level 3: HEAD.forward[3] = [9].  9 < 17 → advance to [9]
           [9].forward[3]  = TAIL. TAIL >= 17 → stop.
           update[3] = [9]

  Level 2: from [9]. [9].forward[2] = [19]. 19 >= 17 → stop.
           update[2] = [9]

  Level 1: from [9]. [9].forward[1] = [19]. 19 >= 17 → stop.
           update[1] = [9]

  Level 0: from [9]. [9].forward[0] = [12]. 12 < 17 → advance to [12]
           [12].forward[0] = [19]. 19 >= 17 → stop.
           update[0] = [12]

  Result: first node >= 17 is [19]; update = [HEAD, [12], [9], [9]]
          But 19 != 17 → key not present → proceed with insertion.
```

Splice [17] (height=2) into levels 0 and 1:

```
Level 0: [12].forward[0] = [17]; [17].forward[0] = [19]
Level 1: [9].forward[1]  = [17]; [17].forward[1] = [19]
```

---

## 4. Approach and Algorithm

### Data Structures

```
SkipListNode:
    key           — integer key
    forward[]     — array of forward pointers, length = node's height
    (no backward pointer needed for forward-only skip list)

SkipList:
    head          — sentinel node with MAX_HEIGHT forward pointers, key = -infinity
    tail          — sentinel node, key = +infinity (or use NULL as sentinel)
    current_height — maximum height of any node currently in the list
    rng           — random number generator for random_height()
```

### random_height Algorithm

```
h = 1
while h < MAX_HEIGHT and random() < p:
    h++
return h
```

Expected value of h = 1/(1-p). With p=0.25: E[h] = 4/3 ≈ 1.33 levels per node.

### find_greater_or_equal Algorithm

```
node = head
for level = current_height-1 downto 0:
    while node.forward[level] != tail
          and node.forward[level].key < key:
        node = node.forward[level]    # advance at this level
    if update != NULL:
        update[level] = node          # last node < key at this level
# node.forward[0] is now the first node >= key
return node.forward[0]
```

### insert Algorithm

```
find_greater_or_equal(key, update)      # fills update[]
if found node has key == key: return    # no duplicates
h = random_height()
if h > current_height:
    for level = current_height to h-1:
        update[level] = head            # head is predecessor at new levels
    current_height = h
new_node = SkipListNode(key, height=h)
for level = 0 to h-1:
    new_node.forward[level]         = update[level].forward[level]
    update[level].forward[level]    = new_node
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_HEIGHT 8
#define P_NUM      1   /* p = P_NUM / P_DEN = 1/4 = 0.25 */
#define P_DEN      4

typedef struct SLNode {
    int            key;
    struct SLNode *forward[MAX_HEIGHT];  /* forward[i] = next node at level i */
    int            height;               /* number of levels this node occupies */
} SLNode;

typedef struct {
    SLNode *head;           /* sentinel: key = INT_MIN */
    SLNode *tail;           /* sentinel: key = INT_MAX */
    int     cur_height;     /* current max height in list */
} SkipList;

/* ---- Allocate a node ---- */

static SLNode *sl_new_node(int key, int height) {
    SLNode *n = calloc(1, sizeof(SLNode));
    n->key    = key;
    n->height = height;
    return n;
}

/* ---- Initialize ---- */

SkipList *sl_create(void) {
    SkipList *sl = calloc(1, sizeof(SkipList));
    sl->head = sl_new_node(INT32_MIN, MAX_HEIGHT);
    sl->tail = sl_new_node(INT32_MAX, MAX_HEIGHT);
    for (int i = 0; i < MAX_HEIGHT; i++)
        sl->head->forward[i] = sl->tail;  /* head points to tail at all levels */
    sl->cur_height = 1;
    return sl;
}

/* ---- random_height: coin-flip loop ---- */

static int sl_random_height(void) {
    int h = 1;
    /* Advance level with probability P_NUM/P_DEN = 0.25 */
    while (h < MAX_HEIGHT && (rand() % P_DEN) < P_NUM)
        h++;
    return h;
}

/* ---- find_greater_or_equal ---- */

static SLNode *sl_find_ge(SkipList *sl, int key, SLNode **update) {
    SLNode *node = sl->head;
    for (int lvl = sl->cur_height - 1; lvl >= 0; lvl--) {
        /* Advance as long as the next node's key is strictly less than key */
        while (node->forward[lvl] != sl->tail &&
               node->forward[lvl]->key < key)
            node = node->forward[lvl];
        if (update) update[lvl] = node;  /* record predecessor at this level */
    }
    /* node->forward[0] is the first node with key >= target */
    return node->forward[0];
}

/* ---- insert ---- */

void sl_insert(SkipList *sl, int key) {
    SLNode *update[MAX_HEIGHT];
    SLNode *found = sl_find_ge(sl, key, update);

    if (found != sl->tail && found->key == key)
        return;   /* duplicate: skip */

    int h = sl_random_height();

    /* Extend update[] for new levels above cur_height */
    if (h > sl->cur_height) {
        for (int lvl = sl->cur_height; lvl < h; lvl++)
            update[lvl] = sl->head;
        sl->cur_height = h;
    }

    SLNode *new_node = sl_new_node(key, h);
    for (int lvl = 0; lvl < h; lvl++) {
        new_node->forward[lvl]      = update[lvl]->forward[lvl];
        update[lvl]->forward[lvl]   = new_node;
    }
}

/* ---- contains ---- */

int sl_contains(SkipList *sl, int key) {
    SLNode *node = sl_find_ge(sl, key, NULL);
    return (node != sl->tail && node->key == key);
}

/* ---- Iterator ---- */

SLNode *sl_begin(SkipList *sl) {
    return sl->head->forward[0];  /* first real node (level 0) */
}

SLNode *sl_end(SkipList *sl) {
    return sl->tail;              /* sentinel: stop when you reach this */
}

SLNode *sl_next(SLNode *node) {
    return node->forward[0];      /* follow level-0 forward pointer */
}

/* ---- Debug print ---- */

void sl_print(SkipList *sl) {
    printf("Skip list (level 0): ");
    SLNode *cur = sl_begin(sl);
    while (cur != sl_end(sl)) {
        printf("%d(h=%d) ", cur->key, cur->height);
        cur = sl_next(cur);
    }
    printf("\n");

    for (int lvl = sl->cur_height - 1; lvl >= 0; lvl--) {
        printf("Level %d: HEAD", lvl);
        cur = sl->head->forward[lvl];
        while (cur != sl->tail) {
            printf(" -> [%d]", cur->key);
            cur = cur->forward[lvl];
        }
        printf(" -> TAIL\n");
    }
}

/* ---- Demo ---- */

/* Insert with predetermined heights by overriding rand() via a mock.
   For the demo we just call sl_insert and let random_height run normally. */
int main(void) {
    srand(42);
    SkipList *sl = sl_create();

    int keys[]    = {3, 6, 7, 9, 12, 19, 17, 26};
    int n         = sizeof(keys) / sizeof(keys[0]);

    for (int i = 0; i < n; i++)
        sl_insert(sl, keys[i]);

    sl_print(sl);

    printf("contains(9)  = %d\n", sl_contains(sl, 9));   /* 1 */
    printf("contains(10) = %d\n", sl_contains(sl, 10));  /* 0 */

    printf("In-order: ");
    for (SLNode *it = sl_begin(sl); it != sl_end(sl); it = sl_next(it))
        printf("%d ", it->key);
    printf("\n");

    return 0;
}
```

### Python

```python
import random

MAX_HEIGHT = 8
P          = 0.25   # probability of gaining an additional level


class SLNode:
    """A skip list node holding one key and MAX_HEIGHT forward pointers."""
    def __init__(self, key, height: int):
        self.key     = key
        self.height  = height
        self.forward = [None] * height   # forward[i] = next node at level i


class SkipList:
    """Sorted skip list with MAX_HEIGHT=8 and promotion probability P=0.25."""

    def __init__(self):
        # Sentinel nodes: -inf head, +inf tail
        self.tail = SLNode(float('inf'),  MAX_HEIGHT)
        self.head = SLNode(float('-inf'), MAX_HEIGHT)
        for i in range(MAX_HEIGHT):
            self.head.forward[i] = self.tail   # head points to tail at all levels
        self.cur_height = 1

    # ---- random_height: coin-flip loop ----

    def _random_height(self) -> int:
        h = 1
        while h < MAX_HEIGHT and random.random() < P:
            h += 1
        return h

    # ---- find_greater_or_equal ----

    def _find_ge(self, key, update: list = None):
        """
        Return first node with node.key >= key.
        If update is provided (list of MAX_HEIGHT slots), fill it with
        predecessor nodes at each level (used by insert for splicing).
        """
        node = self.head
        for lvl in range(self.cur_height - 1, -1, -1):
            # Advance while next node's key is strictly less than key
            while (node.forward[lvl] is not self.tail and
                   node.forward[lvl].key < key):
                node = node.forward[lvl]
            if update is not None:
                update[lvl] = node   # record last node < key at this level
        return node.forward[0]

    # ---- insert ----

    def insert(self, key: int) -> None:
        update = [None] * MAX_HEIGHT
        found  = self._find_ge(key, update)

        if found is not self.tail and found.key == key:
            return   # duplicate: no-op

        h = self._random_height()

        # Extend update[] for new levels above cur_height
        if h > self.cur_height:
            for lvl in range(self.cur_height, h):
                update[lvl] = self.head
            self.cur_height = h

        new_node = SLNode(key, h)
        for lvl in range(h):
            new_node.forward[lvl] = update[lvl].forward[lvl]
            update[lvl].forward[lvl] = new_node

    # ---- contains ----

    def contains(self, key: int) -> bool:
        node = self._find_ge(key)
        return node is not self.tail and node.key == key

    # ---- Iterator ----

    def __iter__(self):
        """Yield all keys in sorted order via level-0 walk."""
        cur = self.head.forward[0]
        while cur is not self.tail:
            yield cur.key
            cur = cur.forward[0]

    # ---- Debug print ----

    def print_levels(self) -> None:
        for lvl in range(self.cur_height - 1, -1, -1):
            nodes = []
            cur = self.head.forward[lvl]
            while cur is not self.tail:
                nodes.append(str(cur.key))
                cur = cur.forward[lvl]
            print(f"Level {lvl}: HEAD -> {' -> '.join(nodes)} -> TAIL")


# ---- Demo with deterministic heights ----

def insert_with_height(sl: SkipList, key: int, height: int) -> None:
    """Insert key with a predetermined height (bypasses random_height)."""
    update = [None] * MAX_HEIGHT
    found  = sl._find_ge(key, update)
    if found is not sl.tail and found.key == key:
        return

    if height > sl.cur_height:
        for lvl in range(sl.cur_height, height):
            update[lvl] = sl.head
        sl.cur_height = height

    new_node = SLNode(key, height)
    for lvl in range(height):
        new_node.forward[lvl]    = update[lvl].forward[lvl]
        update[lvl].forward[lvl] = new_node


if __name__ == "__main__":
    sl = SkipList()
    # Predetermined heights from the problem statement
    pairs = [(3,1),(6,2),(7,1),(9,3),(12,1),(19,2),(17,2),(26,1)]
    for key, height in pairs:
        insert_with_height(sl, key, height)

    sl.print_levels()

    print(f"contains(9)  = {sl.contains(9)}")   # True
    print(f"contains(10) = {sl.contains(10)}")  # False
    print(f"In-order: {list(sl)}")
```

---

## 6. Dry Run

### Insert Trace with Given Heights

```
Initial: HEAD -> TAIL  at all levels. cur_height=1.

insert(3, h=1):
  update = [HEAD]  (no nodes < 3 at level 0)
  new node [3], height=1
  Level 0: HEAD.forward[0] = [3]; [3].forward[0] = TAIL
  Level 0: HEAD -> [3] -> TAIL

insert(6, h=2):
  Level 1: HEAD.forward[1]=TAIL >= 6 → update[1]=HEAD
  Level 0: HEAD.forward[0]=[3] < 6 → advance; [3].forward[0]=TAIL >= 6 → update[0]=[3]
  h=2 > cur_height=1 → update[1]=HEAD, cur_height=2
  new node [6], height=2
  Level 0: [3].forward[0]=[6]; [6].forward[0]=TAIL
  Level 1: HEAD.forward[1]=[6]; [6].forward[1]=TAIL
  Level 0: HEAD -> [3] -> [6] -> TAIL
  Level 1: HEAD -> [6] -> TAIL

insert(7, h=1):
  Level 0: traverse: [3]<7 → [6]<7 → TAIL>=7. update[0]=[6]
  Level 0: [6].forward[0]=[7]; [7].forward[0]=TAIL
  Level 0: HEAD -> [3] -> [6] -> [7] -> TAIL

insert(9, h=3):
  Level 2: HEAD.forward[2]=TAIL>=9 → update[2]=HEAD
  Level 1: HEAD.forward[1]=[6]<9 → advance; [6].forward[1]=TAIL>=9 → update[1]=[6]
  Level 0: [3],[6],[7] all < 9 → update[0]=[7]
  h=3 > cur_height=2 → update[2]=HEAD, cur_height=3
  new node [9], height=3
  Level 0: [7]->[9]->TAIL
  Level 1: [6]->[9]->TAIL
  Level 2: HEAD->[9]->TAIL

insert(12, h=1):
  Level 0: [3],[6],[7],[9] < 12 → update[0]=[9]
  [9]->[12]->TAIL at level 0

insert(19, h=2):
  Level 1: [6],[9] < 19 → update[1]=[9]
  Level 0: ... [12] < 19 → update[0]=[12]
  new node [19], height=2
  Level 0: [12]->[19]->TAIL
  Level 1: [9]->[19]->TAIL

insert(17, h=2):
  Level 2: [9] < 17; [9].forward[2]=TAIL>=17 → update[2]=[9]
  Level 1: [9].forward[1]=[19]>=17 → update[1]=[9]
  Level 0: [12].forward[0]=[19]>=17 → update[0]=[12]
  new node [17], height=2
  Level 0: [12]->[17]->[19]
  Level 1: [9]->[17]->[19]

insert(26, h=1):
  Level 0: [19].forward[0]=TAIL>=26 → update[0]=[19]
  [19]->[26]->TAIL at level 0
```

### Final Structure

```
Level 2: HEAD ─────────────────────────── [9] ────────────────────────── TAIL
Level 1: HEAD ────────── [6] ──────────── [9] ──────── [17] ── [19] ──── TAIL
Level 0: HEAD ── [3] ── [6] ── [7] ── [9] ── [12] ── [17] ── [19] ── [26] ── TAIL
```

---

## 7. Complexity Analysis

| Operation      | Expected Time | Worst Case | Space          |
|----------------|---------------|------------|----------------|
| insert         | O(log n)      | O(n)       | O(log n) stack |
| contains       | O(log n)      | O(n)       | O(1)           |
| delete         | O(log n)      | O(n)       | O(log n) stack |
| iterator next  | O(1)          | O(1)       | O(1)           |
| Space per node | —             | —          | O(MAX_HEIGHT)  |
| Space total    | —             | —          | O(n)           |

**Expected time proof sketch:** The search path traverses at most `MAX_HEIGHT` levels. By the backwards analysis: the expected number of comparisons to traverse k levels is k/(1-p) + k = O(k). Since k = O(log_{1/p} n) and p=0.25 gives log_4(n), total ≈ 4/3 * log_4(n) = O(log n).

**Worst case O(n):** With probability (1-p)^n, every node gets height 1 — the list degenerates to a flat linked list. This probability is negligible for large n.

### Space Analysis

Each node at height h uses h forward pointers. Expected total forward pointers = n * E[h] = n * 1/(1-p) = n/(0.75) ≈ 1.33n. Space is O(n).

---

## 8. Follow-up / Optimization

### Lock-Free Concurrent Reads (LevelDB Style)

LevelDB's `SkipList` allows concurrent reads without any mutex by:
1. Using `std::atomic<Node*>` for all `forward[]` pointers.
2. Writing a new node's `forward[]` pointers **before** inserting the node into any predecessor's list (release semantics).
3. Updating predecessor's `forward[]` pointer last, with `memory_order_release`.
4. Readers load pointers with `memory_order_acquire`.

```cpp
// LevelDB (simplified):
void Insert(const Key& key) {
    Node* prev[kMaxHeight];
    Node* x = FindGreaterOrEqual(key, prev);
    // ... create new node ...
    for (int i = 0; i < height; i++) {
        // Use NoBarrier_SetNext first: node's own forward ptrs
        x->NoBarrier_SetNext(i, prev[i]->NoBarrier_Next(i));
    }
    for (int i = 0; i < height; i++) {
        // Release barrier: predecessor's pointer is last to change
        prev[i]->SetNext(i, x);   // memory_order_release
    }
}
```

Readers never see a half-inserted node because they cannot observe the new node until the `SetNext` release store, which happens after all of the new node's forward pointers are set.

### Choosing p

| p    | E[height] | Expected comparisons | Space overhead |
|------|-----------|----------------------|----------------|
| 0.5  | 2.0       | 2 * log_2(n)         | 2n pointers    |
| 0.25 | 1.33      | 1.33 * log_4(n)      | 1.33n pointers |
| 0.1  | 1.11      | 1.11 * log_10(n)     | 1.11n pointers |

LevelDB and Redis use p=0.25 (or p=0.5 for Redis ZSET): a good balance of speed and memory.

### Skip List vs. B-Tree for Memtable

LevelDB uses skip list; InnoDB uses a B-tree variant. Skip list advantages for in-memory use:
- Simpler concurrent insert (no page splits, no rebalancing).
- Better write throughput under concurrent writers (lock per level vs. page-level latch).
- Naturally sorted for range scans.

---

## 9. Connection to Production Code

From LevelDB `db/skiplist.h`:

```cpp
template<typename Key, class Comparator>
class SkipList {
  struct Node {
    explicit Node(const Key& k) : key(k) { }
    Key const key;
    // Accessors/mutators for links.  Wrapped in methods so we can
    // add the appropriate barriers as necessary.
    Node* Next(int n) {
      assert(n >= 0);
      return reinterpret_cast<Node*>(next_[n].load(std::memory_order_acquire));
    }
    void SetNext(int n, Node* x) {
      assert(n >= 0);
      next_[n].store(x, std::memory_order_release);
    }
   private:
    std::atomic<Node*> next_[1];  // flexible array member
  };
  // ...
  Node* NewNode(const Key& key, int height);
  int  RandomHeight();
  bool KeyIsAfterNode(const Key& key, Node* n) const;
  Node* FindGreaterOrEqual(const Key& key, Node** prev) const;
};
```

**Design rationale:**
- `std::atomic` on every forward pointer enables lock-free concurrent reads. The RocksDB memtable and Redis sorted sets use the same principle.
- `FindGreaterOrEqual` fills `prev[]` in a single top-down pass, so `Insert` performs exactly O(log n) comparisons for both the search and the splice.
- The `compare_` object allows the skip list to be key-type agnostic — LevelDB uses it with both raw byte-sequence keys and internal (user_key, sequence_number) keys.
