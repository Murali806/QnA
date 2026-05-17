# Q25 — LRU Cache with O(1) Get/Put

**Difficulty:** Hard
**Source:** `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` — `phandle_to_node_offset_cache` (up to 1000 entries)
**Topic:** LRU eviction policy, doubly-linked list, hash map, amortized O(1) operations

---

## 1. Problem Statement

Design a **Least Recently Used (LRU) cache** with the following API:

```
LRUCache(capacity)           → initialize cache holding at most `capacity` items
get(key)    → int            → return value if key is present; move to MRU position.
                               return -1 if not present.
put(key, value)              → insert or update. If at capacity, evict the LRU entry.
```

### Constraints

- Both `get` and `put` must run in **O(1)** time.
- `capacity` up to 1000 entries (mirrors the production `phandle_to_node_offset_cache`).
- Keys and values are integers.
- On `put` of a key that already exists, update the value and move the key to MRU position.
- On `get`, move the accessed key to MRU position.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────┐
│                LRU CACHE BIG-PICTURE FLOW                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   get(k)/put(k,v)                                            │
│        │                                                     │
│        ▼                                                     │
│   ┌─────────────┐                                            │
│   │ map[k] hit? │                                            │
│   └──┬───────┬──┘                                            │
│  yes │       │ no                                            │
│      ▼       ▼                                               │
│  move_to    create node;                                     │
│  front      insert head;                                     │
│  return     map[k]=node;                                     │
│  value      size++                                           │
│             │                                                │
│             ▼                                                │
│         size > cap ?                                         │
│             │                                                │
│           yes                                                │
│             ▼                                                │
│         pop tail;                                            │
│         del map[tail.key]                                    │
│                                                              │
│   Layout:                                                    │
│      HEAD ←→ MRU ←→ ... ←→ LRU ←→ TAIL                       │
│      map: key -> dll node ptr                                │
└──────────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Hash map gives O(1) lookup; doubly-linked list      │
│ gives O(1) reorder/evict; together they give O(1)   │
│ get and put — neither structure alone suffices.     │
└─────────────────────────────────────────────────────┘

### What is LRU?

An LRU cache discards the **least recently used** entry when it is full. "Recently used" means the most recent `get` or `put`. Two intuitions:

- A **doubly-linked list** maintains the usage order: MRU at the head, LRU at the tail.
- A **hash map** maps each key to its list node, enabling O(1) access without traversal.

### Why the Classic List-Only Solution Fails

A single linked list gives O(1) evict (remove tail) and O(1) insert (prepend head), but O(n) lookup — you must walk the list to find a key. The hash map fixes that.

### Why Both Together Give O(1)

```
get(key):
  1. Hash map lookup: key → node pointer     O(1)
  2. Move node to head of DLL                O(1) (4 pointer updates)

put(key, value):
  1. Hash map lookup                         O(1)
  2a. If found: update value + move to head  O(1)
  2b. If not found:
      - Create new node at head              O(1)
      - Insert into hash map                 O(1)
      - If over capacity: remove DLL tail + delete from map  O(1)
```

### Production Context

The `phandle_to_node_offset_cache` in `DTBExtnLib_node.c` caches the result of translating a **phandle** (a 32-bit integer ID in the Device Tree Binary) to a byte offset within the DTB blob. This translation involves a binary search through the DTB and is O(log n) or O(n). After caching, repeated lookups for the same phandle are O(1).

---

## 3. Visual Walkthrough

### Combined Map + DLL Layout

The hash map stores `key → pointer to DLL node`. The DLL orders nodes by recency:

```
HEAD_SENTINEL ←→ [MRU] ←→ ... ←→ [LRU] ←→ TAIL_SENTINEL

Map arrows point to nodes inside the DLL:
  map[key] ──────────────────────────────┐
                                         ↓
HEAD ←→ [node_key, val] ←→ [other] ←→ TAIL
```

### Worked Example: Capacity = 3

```
Operation: put(1,A), put(2,B), put(3,C), get(1), put(4,D)
```

**put(1, A):**
```
DLL:  HEAD ←→ [1,A] ←→ TAIL
Map:  {1 → node_1}
```

**put(2, B):**
```
DLL:  HEAD ←→ [2,B] ←→ [1,A] ←→ TAIL
Map:  {1 → node_1, 2 → node_2}
```

**put(3, C):**
```
DLL:  HEAD ←→ [3,C] ←→ [2,B] ←→ [1,A] ←→ TAIL
Map:  {1 → node_1, 2 → node_2, 3 → node_3}
size = 3 = capacity  (full)
```

**get(1):**
```
Map[1] = node_1  (found, value = A)
Move node_1 to MRU (head):
  Before: HEAD ←→ [3,C] ←→ [2,B] ←→ [1,A] ←→ TAIL
  Unlink [1,A] from tail, reinsert at head:
  After:  HEAD ←→ [1,A] ←→ [3,C] ←→ [2,B] ←→ TAIL
Map:  unchanged {1, 2, 3}
Returns: A
```

**put(4, D):** — capacity exceeded
```
Over capacity: evict LRU = tail of DLL = [2,B]
  Remove [2,B] from DLL tail
  Delete key=2 from map
  size = 2

Insert [4,D] at head:
  DLL:  HEAD ←→ [4,D] ←→ [1,A] ←→ [3,C] ←→ TAIL
  Map:  {1 → node_1, 3 → node_3, 4 → node_4}
  size = 3
```

### Move-to-Front: Pointer Diagram

When moving an existing node to the MRU head (4 pointer updates):

```
Before:
  ... ←→ [PREV] ←→ [NODE] ←→ [NEXT] ←→ ...
  HEAD ←→ [MRU]  ←→ ...

Step 1 & 2: unlink NODE from current position
  PREV.next = NEXT
  NEXT.prev = PREV

Step 3 & 4: insert NODE after HEAD
  NODE.next       = HEAD.next
  NODE.prev       = HEAD
  HEAD.next.prev  = NODE
  HEAD.next       = NODE

After:
  HEAD ←→ [NODE] ←→ [old MRU] ←→ ... ←→ [PREV] ←→ [NEXT] ←→ ...
```

---

## 4. Approach and Algorithm

### State Evolution: Hash Map + DLL Across 6 Operations (capacity=3)

```
Ops: put(1,A) put(2,B) put(3,C) get(1) put(4,D) get(2)

Step 1) put(1,A):
   DLL:  H ↔ [1,A] ↔ T
   Map:  {1->n1}

Step 2) put(2,B):
   DLL:  H ↔ [2,B] ↔ [1,A] ↔ T
   Map:  {1->n1, 2->n2}

Step 3) put(3,C):
   DLL:  H ↔ [3,C] ↔ [2,B] ↔ [1,A] ↔ T
   Map:  {1->n1, 2->n2, 3->n3}     size=3=cap

Step 4) get(1):  hit; move n1 to front
   Before: H ↔ [3,C] ↔ [2,B] ↔ [1,A] ↔ T
   After : H ↔ [1,A] ↔ [3,C] ↔ [2,B] ↔ T
   Map unchanged.   return A.

Step 5) put(4,D):  miss; evict tail.prev = [2,B]
   Evict: del Map[2]; remove n2; size=2
   Insert: prepend [4,D]; size=3
   DLL:  H ↔ [4,D] ↔ [1,A] ↔ [3,C] ↔ T
   Map:  {1, 3, 4}

Step 6) get(2):  miss; return -1; no state change.
   DLL:  H ↔ [4,D] ↔ [1,A] ↔ [3,C] ↔ T
   Map:  {1, 3, 4}
```

Combined map+DLL picture (after step 5):

```
   ┌────────────────────────────────────────────────┐
   │ Map (hash table)                               │
   │  1 ──┐    3 ──┐    4 ──┐                       │
   └──────┼────────┼────────┼───────────────────────┘
          │        │        │
          ▼        ▼        ▼
       ┌─────┐  ┌─────┐  ┌─────┐
   H ⇄ │ 4,D │⇄│ 1,A │⇄│ 3,C │ ⇄ T          (DLL)
       └─────┘  └─────┘  └─────┘
       MRU ──────────────► LRU
```

### Trace Table: 6-Op Sequence

```
| step | op       | hit? | DLL after                  | evict | ret |
|------|----------|------|----------------------------|-------|-----|
| 1    | put 1,A  | -    | H↔1,A↔T                    | -     | -   |
| 2    | put 2,B  | -    | H↔2,B↔1,A↔T                | -     | -   |
| 3    | put 3,C  | -    | H↔3,C↔2,B↔1,A↔T            | -     | -   |
| 4    | get 1    | yes  | H↔1,A↔3,C↔2,B↔T            | -     | A   |
| 5    | put 4,D  | no   | H↔4,D↔1,A↔3,C↔T            | 2,B   | -   |
| 6    | get 2    | no   | (unchanged)                | -     | -1  |
```

### Sequence/Timeline: get/put with Move-to-Front and Eviction

```
op:     put1   put2   put3    get1    put4    get2
        │      │      │       │       │       │
        ▼      ▼      ▼       ▼       ▼       ▼
  size: 1      2      3       3       3*      3
              ──────────FULL──────────▲       │
                                       │      │
                                   evict 2    miss
                                   (tail.prev)

DLL evolution (MRU left, LRU right):
  put1:  [1]
  put2:  [2 1]
  put3:  [3 2 1]
  get1:  [1 3 2]      <- move-to-front
  put4:  [4 1 3]      <- evicted 2
  get2:  [4 1 3]      <- miss (2 was evicted)
```

### Mini-Example: put That Updates Existing Key

```
State: H ↔ [5,50] ↔ [9,90] ↔ T, Map={5,9}, size=2, cap=3.

put(5, 99):
  map.get(5) = node5  (hit)
  node5.value = 99
  move_to_front(node5):
    unlink:    H ↔ [9,90] ↔ T
    insert hd: H ↔ [5,99] ↔ [9,90] ↔ T
  size unchanged = 2
  no eviction (size <= cap)

State: H ↔ [5,99] ↔ [9,90] ↔ T
```

### Edge Case A: get on Empty Cache

```
Cache: H ↔ T, Map = {}, size=0.

get(7):
  key 7 in map? no -> return -1.
  No DLL mutation, no allocation. O(1).
```

### Edge Case B: put When Full Triggers Eviction

```
Cache (cap=2): H ↔ [a,1] ↔ [b,2] ↔ T, Map={a,b}, size=2.

put(c, 3):
  miss -> create node c, prepend.
  H ↔ [c,3] ↔ [a,1] ↔ [b,2] ↔ T,  size=3
  size > cap (3 > 2) -> evict tail.prev = [b,2]:
    dll_remove([b,2])
    del Map[b]
    free node
  Final: H ↔ [c,3] ↔ [a,1] ↔ T,  Map={a,c},  size=2.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Eviction is O(1) only because the DLL tail sentinel │
│ exposes the LRU node directly — no traversal, no    │
│ scan, no priority queue needed.                     │
└─────────────────────────────────────────────────────┘

### Comparison Table: Cache Replacement Policies

```
| Policy   | Track                | Op cost  | Hit-rate      | Notes      |
|----------|----------------------|----------|---------------|------------|
| LRU      | recency (DLL+map)    | O(1)     | good general  | exact LRU  |
| LFU      | freq counters        | O(1)*    | best on skew  | complex DS |
| CLOCK    | accessed bit + ring  | O(1) avg | near-LRU      | OS pages   |
| ARC      | 4 lists (T1,T2,B1,B2)| O(1)     | adaptive      | self-tunes |
| FIFO     | insertion order      | O(1)     | poor          | trivial    |
| Random   | none                 | O(1)     | mediocre      | embedded   |
```

Tradeoffs:
- LRU: simple, exact recency; adversarial scan trashes the cache
- LFU: best for skewed/Zipfian access; needs O(1) freq buckets
- CLOCK: approximate LRU at zero pointer overhead; used by Linux
- ARC: balances recency vs frequency; patented (IBM); used by ZFS
- LRU is the canonical interview answer; CLOCK is the production answer

## 4. Approach and Algorithm (continued)

### Data Structures

```
DLL Node:   key, value, prev, next
Sentinel nodes: head (dummy MRU anchor), tail (dummy LRU anchor)
Hash map:   key → DLL node reference
```

### Invariant

After every operation, the DLL is ordered from MRU (after head) to LRU (before tail), and the map contains exactly the same set of keys as the DLL.

### Algorithms

**get(key):**
```
if key not in map: return -1
node = map[key]
move_to_front(node)
return node.value
```

**put(key, value):**
```
if key in map:
    map[key].value = value
    move_to_front(map[key])
    return
node = new Node(key, value)
map[key] = node
insert_after_head(node)
size++
if size > capacity:
    lru = tail.prev          # node just before tail sentinel
    remove(lru)
    del map[lru.key]
    size--
```

**move_to_front(node):**
```
remove(node)               # unlink from current position (2 pointer updates)
insert_after_head(node)    # relink at head (4 pointer updates)
```

---

## 5. Annotated Solutions

### Python — OrderedDict (2-line core)

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache    = OrderedDict()   # preserves insertion/access order

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)     # mark as most recently used
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key) # update position first
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict LRU (first/oldest item)
```

### Python — Manual DLL + Dict (explicit, interview-preferred)

```python
class DLLNode:
    """Doubly-linked list node storing a key-value pair."""
    def __init__(self, key: int = 0, value: int = 0):
        self.key   = key
        self.value = value
        self.prev: 'DLLNode' = None
        self.next: 'DLLNode' = None


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.size     = 0
        self.map      = {}          # key → DLLNode

        # Sentinel nodes: head=MRU end, tail=LRU end
        # Real nodes live between head and tail.
        self.head = DLLNode()       # dummy head (MRU side)
        self.tail = DLLNode()       # dummy tail (LRU side)
        self.head.next = self.tail
        self.tail.prev = self.head

    # ---- Internal helpers ----

    def _remove(self, node: DLLNode) -> None:
        """Unlink node from its current position (O(1))."""
        node.prev.next = node.next  # predecessor skips over node
        node.next.prev = node.prev  # successor skips back over node

    def _insert_after_head(self, node: DLLNode) -> None:
        """Insert node immediately after head sentinel (MRU position)."""
        node.next           = self.head.next  # node's forward link
        node.prev           = self.head       # node's backward link
        self.head.next.prev = node            # old first's back-link updated
        self.head.next      = node            # head's forward link updated

    def _move_to_front(self, node: DLLNode) -> None:
        """Move existing node to MRU position."""
        self._remove(node)
        self._insert_after_head(node)

    # ---- Public API ----

    def get(self, key: int) -> int:
        if key not in self.map:
            return -1                    # cache miss
        node = self.map[key]
        self._move_to_front(node)        # mark as most recently used
        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.map:
            node = self.map[key]
            node.value = value           # update value in-place
            self._move_to_front(node)    # refresh MRU position
            return

        # New key: create node and insert at MRU
        node = DLLNode(key, value)
        self.map[key] = node
        self._insert_after_head(node)
        self.size += 1

        # Evict LRU if over capacity
        if self.size > self.capacity:
            lru = self.tail.prev         # node just before tail sentinel
            self._remove(lru)
            del self.map[lru.key]        # remove from hash map too
            self.size -= 1

    def debug(self) -> None:
        """Print DLL from MRU to LRU."""
        nodes = []
        cur = self.head.next
        while cur is not self.tail:
            nodes.append(f"({cur.key},{cur.value})")
            cur = cur.next
        print("MRU →", " ↔ ".join(nodes), "← LRU")
        print("Map keys:", set(self.map.keys()))
```

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define CAPACITY 1000

/* ---- DLL Node ---- */

typedef struct LRUNode {
    int key;
    int value;
    struct LRUNode *prev;
    struct LRUNode *next;
} LRUNode;

/* ---- Simple open-addressing hash map (int keys) ---- */

#define MAP_SIZE 2003   /* prime > 2*CAPACITY */

typedef struct {
    int      key;
    LRUNode *node;
    int      used;      /* 1 = occupied, 0 = empty */
} MapEntry;

typedef struct {
    LRUNode  *head;         /* sentinel: MRU side */
    LRUNode  *tail;         /* sentinel: LRU side */
    int       size;
    int       capacity;
    MapEntry  map[MAP_SIZE];
} LRUCache;

/* ---- Hash map helpers ---- */

static int map_slot(int key) {
    /* Simple linear probe; key can be negative → use unsigned mod */
    return (int)((unsigned)key % (unsigned)MAP_SIZE);
}

static LRUNode *map_get(MapEntry *map, int key) {
    int idx = map_slot(key);
    for (int i = 0; i < MAP_SIZE; i++) {
        int slot = (idx + i) % MAP_SIZE;
        if (!map[slot].used) return NULL;           /* empty: not found */
        if (map[slot].key == key) return map[slot].node;
    }
    return NULL;
}

static void map_put(MapEntry *map, int key, LRUNode *node) {
    int idx = map_slot(key);
    for (int i = 0; i < MAP_SIZE; i++) {
        int slot = (idx + i) % MAP_SIZE;
        if (!map[slot].used || map[slot].key == key) {
            map[slot].key  = key;
            map[slot].node = node;
            map[slot].used = 1;
            return;
        }
    }
}

static void map_delete(MapEntry *map, int key) {
    int idx = map_slot(key);
    for (int i = 0; i < MAP_SIZE; i++) {
        int slot = (idx + i) % MAP_SIZE;
        if (!map[slot].used) return;
        if (map[slot].key == key) { map[slot].used = 0; return; }
    }
}

/* ---- DLL operations ---- */

static void dll_remove(LRUNode *node) {
    node->prev->next = node->next;  /* predecessor skips node */
    node->next->prev = node->prev;  /* successor skips node */
}

static void dll_insert_after_head(LRUCache *c, LRUNode *node) {
    node->next         = c->head->next;  /* node forward to old first */
    node->prev         = c->head;        /* node back to head sentinel */
    c->head->next->prev = node;          /* old first back-links to node */
    c->head->next       = node;          /* head forward-links to node */
}

/* ---- Cache API ---- */

LRUCache *lru_create(int capacity) {
    LRUCache *c = calloc(1, sizeof(LRUCache));
    c->capacity = capacity;
    /* Allocate sentinel nodes */
    c->head = calloc(1, sizeof(LRUNode));
    c->tail = calloc(1, sizeof(LRUNode));
    c->head->next = c->tail;
    c->tail->prev = c->head;
    return c;
}

int lru_get(LRUCache *c, int key) {
    LRUNode *node = map_get(c->map, key);
    if (!node) return -1;               /* cache miss */
    dll_remove(node);                   /* unlink */
    dll_insert_after_head(c, node);     /* re-link at MRU */
    return node->value;
}

void lru_put(LRUCache *c, int key, int value) {
    LRUNode *node = map_get(c->map, key);
    if (node) {
        node->value = value;            /* update existing */
        dll_remove(node);
        dll_insert_after_head(c, node);
        return;
    }
    /* Create new node */
    node = malloc(sizeof(LRUNode));
    node->key = key; node->value = value;
    map_put(c->map, key, node);
    dll_insert_after_head(c, node);
    c->size++;

    /* Evict LRU if over capacity */
    if (c->size > c->capacity) {
        LRUNode *lru = c->tail->prev;   /* last real node */
        dll_remove(lru);
        map_delete(c->map, lru->key);
        free(lru);
        c->size--;
    }
}

void lru_destroy(LRUCache *c) {
    LRUNode *cur = c->head->next;
    while (cur != c->tail) {
        LRUNode *nxt = cur->next;
        free(cur);
        cur = nxt;
    }
    free(c->head); free(c->tail); free(c);
}

/* ---- Demo ---- */

int main(void) {
    LRUCache *c = lru_create(3);
    lru_put(c, 1, 10);
    lru_put(c, 2, 20);
    lru_put(c, 3, 30);
    printf("get(1) = %d\n", lru_get(c, 1));  /* 10, move to MRU */
    lru_put(c, 4, 40);                        /* evict LRU=2 */
    printf("get(2) = %d\n", lru_get(c, 2));  /* -1 (evicted) */
    printf("get(3) = %d\n", lru_get(c, 3));  /* 30 */
    printf("get(4) = %d\n", lru_get(c, 4));  /* 40 */
    lru_destroy(c);
    return 0;
}
```

---

## 6. Dry Run with Diagrams

### Example 1: Capacity 3, sequence put(1,A) put(2,B) put(3,C) get(1) put(4,D)

```
put(1, A):
  New node. Insert at head.
  DLL: H ←→ [1,A] ←→ T
  Map: {1}

put(2, B):
  New node. Insert at head.
  DLL: H ←→ [2,B] ←→ [1,A] ←→ T
  Map: {1,2}

put(3, C):
  New node. Insert at head.
  DLL: H ←→ [3,C] ←→ [2,B] ←→ [1,A] ←→ T
  Map: {1,2,3}  size=3=capacity

get(1):
  Found [1,A]. Move to front.
  Unlink [1,A]:   DLL: H ←→ [3,C] ←→ [2,B] ←→ T
  Re-insert:      DLL: H ←→ [1,A] ←→ [3,C] ←→ [2,B] ←→ T
  Return A.

put(4, D):
  New key. size=3=capacity → evict first.
  LRU = T.prev = [2,B].
  Remove [2,B]. del Map[2]. size=2.
  Insert [4,D] at head. size=3.
  DLL: H ←→ [4,D] ←→ [1,A] ←→ [3,C] ←→ T
  Map: {1,3,4}
```

### Example 2: Update existing key

```
put(5, 50)  put(5, 99):
  First put: H ←→ [5,50] ←→ T
  Second put (key exists):
    node[5].value = 99
    move_to_front (already at front, no-op)
  H ←→ [5,99] ←→ T
  Size unchanged: 1
```

### Example 3: get on missing key

```
Cache: H ←→ [3,30] ←→ [1,10] ←→ T
get(7):
  map.get(7) → NULL
  return -1
  DLL unchanged.
```

---

## 7. Complexity Analysis

| Operation      | Time | Space | Notes                             |
|----------------|------|-------|-----------------------------------|
| get            | O(1) | O(1)  | Hash map + 4 pointer ops          |
| put            | O(1) | O(1)  | Hash map + 4 pointer ops + evict  |
| Space total    |  —   | O(n)  | n nodes + hash map entries        |

The hash map gives O(1) average key lookup. The DLL gives O(1) reorder because we have direct node pointers. No traversal is ever needed.

### Why Not a Singly-Linked List?

Remove needs to update the predecessor's `next`. Without a `prev` pointer, finding the predecessor requires O(n) traversal. The `prev` pointer makes `list_remove` O(1) — the key insight.

---

## 8. Follow-up / Optimization

### LFU Cache (Least Frequently Used)

Track access counts instead of access order. Evict the entry with the lowest frequency (tie-break: oldest). Requires O(1) put/get, which needs a more complex two-level structure (frequency bucket → DLL per frequency).

### Thread-Safe LRU

Wrap every `get`/`put` in a read-write lock. For high concurrency, use a **segmented LRU**: split the key space into N independent shards, each with its own lock, reducing contention.

### CLOCK Approximation (Production OS Caches)

Linux page cache uses a clock-sweep approximation instead of exact LRU: each page has a single "accessed" bit. The clock hand sweeps; it clears bits on the first pass and evicts on the second. O(1) but not strictly LRU. Requires no DLL, just a circular buffer.

### Production DTB phandle Cache (O(n) vs. O(1))

```c
/* Actual production code (simplified): */
for (int i = 0; i < cache->num_entries; i++) {
    if (cache->entries[i].phandle == phandle)
        return cache->entries[i].offset;
}
```

This is O(n) linear scan. **When is this acceptable?**

- n is bounded and small (≤ 1000 entries, empirically < 50 in typical DTBs).
- The cache is read-only after boot: no eviction needed.
- Linear scan has better cache-line utilization than hash-table pointer chasing for small n.
- Simpler code: fewer failure modes in safety-critical boot code.

**When to upgrade to O(1) LRU:**
- n > ~200 entries with frequent random access.
- Access patterns have temporal locality (LRU is beneficial).
- The lookup is on a hot path (e.g., called in an IRQ handler millions of times).

---

## 9. Connection to Production Code

The `phandle_to_node_offset_cache` in `DTBExtnLib_node.c` is a fixed-size array. Each call to `get_node_by_phandle()` (which parses a phandle reference in the DTB and resolves it to a node offset) checks this cache first. The DTB can have up to ~1000 phandle references (interrupt parents, clocks, regulators, GPIOs); caching their resolutions avoids repeated O(log n) binary searches through the DTB blob on every boot.

The LRU design studied here is the next step: if the DTB were dynamically loaded (e.g., in a bootloader that loads multiple device configurations), an LRU cache would ensure that frequently used phandle resolutions stay in memory while rarely used ones are evicted, keeping memory bounded at exactly `capacity` entries.
