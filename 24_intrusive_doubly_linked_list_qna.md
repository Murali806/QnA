# Q24 — Intrusive Circular Doubly-Linked List

**Difficulty:** Medium
**Source:** `core/pcie/mhi/inc/list.h` — `list_init()`, `_list_insert()`, `list_add_tail()`, `list_add_head()`
**Topic:** Intrusive linked lists, circular doubly-linked lists, pointer arithmetic, `container_of`

---

## 1. Problem Statement

Implement an **intrusive circular doubly-linked list** with the following API:

```
list_init(head)            → initialize head as an empty circular list
list_add_head(head, item)  → insert item immediately after head (O(1))
list_add_tail(head, item)  → insert item immediately before head (= at tail) (O(1))
list_remove(item)          → unlink item from whatever list it is in (O(1))
list_is_empty(head)        → return true if list has no items (head.next == head)
list_for_each(head, fn)    → iterate all items, skipping the sentinel head
```

### Constraints

- The list node (`next`/`prev` pointers) is **embedded directly inside** the user struct — it is NOT a wrapper holding a pointer to user data.
- The list is **circular**: no NULL pointers; the head sentinel's `prev` always points to the last element and the last element's `next` always points back to the head.
- `list_remove` must work in O(1) without knowing which list the item belongs to.
- Provide a `container_of` macro to recover the enclosing struct from a list pointer.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────┐
│           INTRUSIVE LIST BIG-PICTURE FLOW                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   user struct (e.g., sensor_t)                               │
│   ┌────────────────────────────┐                             │
│   │ id, value, ..., link{n,p}  │                             │
│   └────────────┬───────────────┘                             │
│                │ &item->link                                 │
│                ▼                                             │
│         list_add_tail(&head, &item->link)                    │
│                │ 4 pointer writes                            │
│                ▼                                             │
│   HEAD ←→ A.link ←→ B.link ←→ C.link ←→ (wrap to HEAD)       │
│                                                              │
│   Walk:                                                      │
│     for cur = HEAD.next; cur != HEAD; cur = cur.next:        │
│        item = container_of(cur, sensor_t, link)              │
│        process(item)                                         │
│                                                              │
│   container_of(ptr,T,m) = (T*)((char*)ptr - offsetof(T,m))   │
└──────────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The link node lives INSIDE the user struct, so      │
│ insert/remove never allocate, and a single ptr      │
│ subtraction (container_of) recovers the owner.      │
└─────────────────────────────────────────────────────┘

### Conventional vs. Intrusive List

**Conventional (non-intrusive):**

```
List node is an external wrapper:
   Node { void *data; Node *next; Node *prev; }

   head → [*→sensorA] ↔ [*→sensorB] ↔ [*→sensorC] → ...
            wrapper        wrapper        wrapper
```

Two allocations per element: one for the data, one for the wrapper. The list owns the nodes.

**Intrusive:**

```
List node is EMBEDDED in the user struct:
   struct sensor_t { int id; float value; list_t link; }

   head ↔ sensorA.link ↔ sensorB.link ↔ sensorC.link
```

Zero extra allocation. The struct itself IS the list node. The kernel (Linux, MHI, ADSP RTOS) uses this pattern everywhere because:
- No dynamic allocation needed to add/remove items.
- One `free()` releases both the item and the list node.
- The list can be walked without dereferencing an extra pointer.

### Circular Sentinel Head

A **sentinel** (dummy head node) simplifies edge cases. It is never treated as a real element; it only serves as the fixed anchor.

```
Empty list:
   ┌─────────────────────────────────┐
   │         HEAD (sentinel)         │
   │  next ──────────────────────┐   │
   │  prev ──────────────────────┘   │
   └─────────────────────────────────┘
   (next and prev both point to HEAD itself)

Non-empty (A, B, C):
   HEAD.next = A      A.prev = HEAD
   A.next    = B      B.prev = A
   B.next    = C      C.prev = B
   C.next    = HEAD   HEAD.prev = C

   HEAD ←→ A ←→ B ←→ C ←→ (wrap to HEAD)
```

Because the list is circular, **every insert and remove** uses exactly the same 4-pointer code regardless of whether the list is empty, the item is at the head, or the item is at the tail. No special cases.

### Production Use-Case (MHI PCIe Driver)

The `mhi` (Modem Host Interface) driver on Qualcomm modems queues transfer requests in lists. Events, channels, and command buffers each use this list so that the driver can:
- Enqueue a buffer in O(1) without knowing the list size.
- Dequeue from the head in O(1).
- Cancel a specific buffer in O(1) (because each buffer embeds its own list node).

---

## 3. Visual Walkthrough

### Step-by-Step Sequence: init → add_tail(A) → add_tail(B) → add_head(C) → remove(A) → iterate

#### init(HEAD)

```
   ┌──────────┐
   │  HEAD    │
   │  next ───┼──► HEAD  (points to self)
   │  prev ───┼──► HEAD  (points to self)
   └──────────┘
```

#### add_tail(A)  — insert before HEAD (= at end)

```
Pointer assignments (4 steps):
  A.prev    = HEAD.prev   (= HEAD, since list was empty)
  A.next    = HEAD
  HEAD.prev.next = A      (HEAD.next = A,  since HEAD.prev was HEAD)
  HEAD.prev = A

Before: HEAD ←→ HEAD
After:

   ┌──────────┐     ┌──────────┐
   │  HEAD    │◄───►│    A     │
   │  next ───┼────►│  next ───┼──► HEAD
   │  prev ◄──┼────►│  prev    │
   └──────────┘     └──────────┘
   HEAD ←→ A ←→ (wrap to HEAD)
```

#### add_tail(B) — insert before HEAD

```
Before: HEAD ←→ A

  B.prev    = HEAD.prev   (= A)
  B.next    = HEAD
  A.next    = B           (A was HEAD.prev, so HEAD.prev.next = B)
  HEAD.prev = B

After:
   HEAD ←→ A ←→ B ←→ (wrap to HEAD)
```

#### add_head(C) — insert after HEAD

```
Before: HEAD ←→ A ←→ B

  C.next    = HEAD.next   (= A)
  C.prev    = HEAD
  HEAD.next.prev = C      (A.prev = C)
  HEAD.next = C

After:
   HEAD ←→ C ←→ A ←→ B ←→ (wrap to HEAD)
```

#### remove(A) — unlink A (O(1), no list pointer needed)

```
Before: HEAD ←→ C ←→ A ←→ B ←→ HEAD

Pointer assignments (only touches A's neighbours):
  A.prev.next = A.next    (C.next = B)
  A.next.prev = A.prev    (B.prev = C)
  A.next = A              (A points to itself — safe "detached" state)
  A.prev = A

After: HEAD ←→ C ←→ B ←→ (wrap to HEAD)
       A ←→ A  (isolated, can be freed or re-inserted)
```

#### iterate (for_each), skipping HEAD

```
cursor = HEAD.next    (= C)
while cursor != HEAD:
    fn(cursor)        → visits C, then B
    cursor = cursor.next
```

---

## 4. Intrusive Trick — `container_of`

### Memory Layout of `sensor_t`

```
struct sensor_t {
    int    id;       // 4 bytes, offset 0
    float  value;    // 4 bytes, offset 4
    list_t link;     // 16 bytes (next + prev), offset 8
};

Memory address of a sensor_t instance (base = 0x1000):

  0x1000 │ id       │  4 bytes
  0x1004 │ value    │  4 bytes
  0x1008 │ link.next│  8 bytes  ← list_t pointer
  0x1010 │ link.prev│  8 bytes
  0x1018  end

If a caller holds a list_t* pointing to 0x1008:
   sensor_t* = (char*)0x1008 - offsetof(sensor_t, link)
             = 0x1008 - 8
             = 0x1000            ← base of sensor_t  ✓
```

### The Macro

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

/* Usage: */
list_t *lp = HEAD.next;                           /* pointer into list */
sensor_t *s = container_of(lp, sensor_t, link);  /* recover full struct */
```

The `offsetof` is evaluated at **compile time** (it is a constant), so this is a zero-cost cast with no runtime overhead.

---

## 5. Approach and Algorithm

### Pointer-Math Diagram for `container_of`

```
struct sensor_t {
   int    id;       offset 0
   float  value;    offset 4
   list_t link;     offset 8       <-- member we have a pointer to
   int    flags;    offset 24
};                                  total size 32

Memory at base 0x2000:

  +0x00 ┌────────────────┐
  0x2000│ id             │ 4 bytes
  0x2004│ value          │ 4 bytes
        ├────────────────┤
  0x2008│ link.next      │ 8 bytes  ◀── caller has list_t* lp = 0x2008
  0x2010│ link.prev      │ 8 bytes
        ├────────────────┤
  0x2018│ flags          │ 4 bytes
        └────────────────┘
        offsetof(sensor_t, link) = 8

  container_of(lp, sensor_t, link):
      = (sensor_t*)((char*)lp - offsetof(sensor_t, link))
      = (sensor_t*)((char*)0x2008 - 8)
      = (sensor_t*)0x2000   ──── base of struct  ✓

ASCII view of the subtract:

   bytes:    [id|val|next|prev|flg]
                       ▲
                       │ lp points here
             ◀── -8 ──┤
             ▲
             │ recovered struct base
```

### State Evolution: list_add and list_remove Pointer Changes

```
list_add_tail(HEAD, A) starting from HEAD ←→ HEAD:

  step 1: A.next  = HEAD              [A.n=H]
  step 2: A.prev  = HEAD.prev (=HEAD) [A.p=H]
  step 3: HEAD.prev.next = A          (HEAD.next = A)
  step 4: HEAD.prev = A

Before:                       After:
  HEAD ⇄ HEAD                   ┌──────┐    ┌──────┐
  next: H, prev: H              │ HEAD │⇄⇄⇄│  A   │
                                │ n→A  │    │ n→H  │
                                │ p→A  │    │ p→H  │
                                └──────┘    └──────┘

list_add_tail(HEAD, B) when HEAD ←→ A:
  B.next = HEAD; B.prev = A;  A.next = B;  HEAD.prev = B

   ┌──────┐    ┌──────┐    ┌──────┐
   │ HEAD │⇄⇄⇄│  A   │⇄⇄⇄│  B   │
   │ n→A  │    │ n→B  │    │ n→H  │
   │ p→B  │    │ p→H  │    │ p→A  │
   └──────┘    └──────┘    └──────┘

list_remove(A) when HEAD ←→ A ←→ B:
  A.prev.next = A.next   (HEAD.next = B)
  A.next.prev = A.prev   (B.prev = HEAD)
  A.next = A; A.prev = A (detached)

   ┌──────┐    ┌──────┐         ┌──────┐
   │ HEAD │⇄⇄⇄│  B   │         │  A   │  (isolated)
   │ n→B  │    │ n→H  │         │ n→A  │
   │ p→B  │    │ p→H  │         │ p→A  │
   └──────┘    └──────┘         └──────┘
```

### Trace Table: list_for_each_entry Walk

```
List: HEAD ←→ C.link ←→ B.link ←→ HEAD     (sentinel circular)

| iter | cur          | cur != head ? | container_of -> | action       |
|------|--------------|---------------|------------------|--------------|
| 0    | HEAD.next=&C | true          | C (sensor_t*)    | print C      |
| 1    | C.next=&B    | true          | B (sensor_t*)    | print B      |
| 2    | B.next=HEAD  | false         | -                | exit loop    |
```

### Sequence/Timeline: Walking the List with list_for_each_entry

```
Macro expansion (Linux-style):

  #define list_for_each_entry(pos, head, member)                  \
      for (pos = container_of((head)->next, typeof(*pos), member);\
           &pos->member != (head);                                \
           pos = container_of(pos->member.next,                   \
                              typeof(*pos), member))

Timeline (3 nodes A,B,C):

  start ─▶ pos = container_of(HEAD.next=&A.link, sensor_t, link) = A
         │
         ▼
  iter1   process A;  pos = container_of(A.link.next=&B.link, ...) = B
         │
         ▼
  iter2   process B;  pos = container_of(B.link.next=&C.link, ...) = C
         │
         ▼
  iter3   process C;  pos.link.next = HEAD  -> &pos->member == head
         │
         ▼
  end
```

### Mini-Example: Two-List Membership

```
struct buf {
    int id;
    list_t free_link;        // member of a free pool list
    list_t pending_link;     // member of an in-flight list
};

Two distinct heads:
  free_pool:  HEAD_F ←→ buf42.free_link  ←→ buf17.free_link
  pending  :  HEAD_P ←→ buf17.pending_link

buf17 is in BOTH lists at once (different link members).

Move buf17 from free_pool to pending:
  list_remove(&buf17.free_link)
  list_add_tail(&HEAD_P, &buf17.pending_link)
  // each operation touches only that link member; the other is unaffected.
```

### Edge Case: Removing the Only Element

```
Before (list of 1):
  HEAD ←→ A ←→ HEAD       (circular: HEAD.next=A, A.next=HEAD)

list_remove(A):
  A.prev.next = A.next    -> HEAD.next = HEAD
  A.next.prev = A.prev    -> HEAD.prev = HEAD
  A.next = A;  A.prev = A (A detached, self-loop)

After:
  HEAD: next=HEAD, prev=HEAD     (sentinel preserved, list_is_empty=true)
  A   : next=A,    prev=A        (safe state; can be re-added safely)

  No NULL checks. No special-cases. Identical pointer ops as
  removing a middle element.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Circular sentinel + self-detached state means       │
│ insert/remove are branchless; the empty list has    │
│ no NULLs, so the same 4-pointer code handles all    │
│ cases (head, middle, tail, only element).           │
└─────────────────────────────────────────────────────┘

### Comparison Table: Intrusive vs Separate-Allocation

```
| Aspect             | Intrusive (list.h)  | Separate (std::list)    |
|--------------------|---------------------|-------------------------|
| Allocations/node   | 0 (embedded)        | 2 (data + node)         |
| Cache behaviour    | data co-located     | extra pointer chase     |
| Multi-list member  | yes (multi-link)    | no (one node = one list)|
| Genericity         | macro / void*       | templated, type-safe    |
| Size overhead      | 16 bytes per struct | 16-24 bytes node + ptr  |
| IRQ-safe insert    | yes (no malloc)     | no (allocates)          |
| Used by            | Linux, mhi, BSDs    | C++ apps, Qt            |
```

Tradeoffs:
- Intrusive: zero-allocation, IRQ-safe, multi-list; needs container_of
- Separate: type safety, generic interface; cannot embed in two lists
- Performance: intrusive wins on cache + on small-element workloads

## 5. Approach and Algorithm (continued)

### Core Primitive: `_list_insert(prev_node, next_node, new_node)`

All insertions reduce to "splice `new_node` between `prev_node` and `next_node`":

```
new_node.next        = next_node
new_node.prev        = prev_node
next_node.prev       = new_node
prev_node.next       = new_node
```

- `add_head`: `_list_insert(head, head->next, item)`
- `add_tail`: `_list_insert(head->prev, head, item)`

### Remove Primitive

```
item->prev->next = item->next
item->next->prev = item->prev
item->next = item->prev = item   /* point to self: safe detached state */
```

---

## 6. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stddef.h>   /* offsetof */

/* ---- List node (embedded in user structs) ---- */

typedef struct _list {
    struct _list *next;
    struct _list *prev;
} list_t;

/* ---- container_of macro ---- */

#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

/* ---- Initialize: empty circular list (head points to itself) ---- */

static inline void list_init(list_t *head) {
    head->next = head;   /* next wraps to self */
    head->prev = head;   /* prev wraps to self */
}

/* ---- Check empty ---- */

static inline int list_is_empty(const list_t *head) {
    return head->next == head;  /* true when nothing was inserted */
}

/* ---- Core insert: splice 'item' between 'before' and 'after' ---- */

static inline void _list_insert(list_t *before, list_t *after, list_t *item) {
    item->next   = after;        /* item's forward link */
    item->prev   = before;       /* item's backward link */
    after->prev  = item;         /* after's backward link now hits item */
    before->next = item;         /* before's forward link now hits item */
}

/* ---- Add at head (after sentinel, O(1)) ---- */

static inline void list_add_head(list_t *head, list_t *item) {
    _list_insert(head, head->next, item);  /* insert between head and old first */
}

/* ---- Add at tail (before sentinel, O(1)) ---- */

static inline void list_add_tail(list_t *head, list_t *item) {
    _list_insert(head->prev, head, item);  /* insert between old last and head */
}

/* ---- Remove: O(1), no list pointer needed ---- */

static inline void list_remove(list_t *item) {
    item->prev->next = item->next;  /* predecessor skips over item */
    item->next->prev = item->prev;  /* successor skips back over item */
    item->next = item;              /* detach: point to self */
    item->prev = item;
}

/* ---- Iterate: call fn for each real item (skip sentinel head) ---- */

typedef void (*list_fn)(list_t *node);

static inline void list_for_each(list_t *head, list_fn fn) {
    list_t *cur = head->next;
    while (cur != head) {
        list_t *nxt = cur->next;  /* save next in case fn removes cur */
        fn(cur);
        cur = nxt;
    }
}

/* ---- Example: sensor struct with embedded list node ---- */

typedef struct {
    int    id;
    float  value;
    list_t link;   /* intrusive node */
} sensor_t;

static void print_sensor(list_t *node) {
    /* Recover sensor_t from its embedded list_t */
    sensor_t *s = container_of(node, sensor_t, link);
    printf("  sensor id=%d value=%.1f\n", s->id, s->value);
}

int main(void) {
    list_t head;
    list_init(&head);

    sensor_t a = {1, 1.1f};  list_init(&a.link);
    sensor_t b = {2, 2.2f};  list_init(&b.link);
    sensor_t c = {3, 3.3f};  list_init(&c.link);

    list_add_tail(&head, &a.link);   /* HEAD ↔ A                  */
    list_add_tail(&head, &b.link);   /* HEAD ↔ A ↔ B              */
    list_add_head(&head, &c.link);   /* HEAD ↔ C ↔ A ↔ B         */
    list_remove(&a.link);            /* HEAD ↔ C ↔ B              */

    printf("List after operations:\n");
    list_for_each(&head, print_sensor);  /* prints C, then B */
    printf("Empty? %d\n", list_is_empty(&head));

    return 0;
}
```

### Python

```python
class ListNode:
    """Intrusive list node — meant to be embedded in user objects."""
    def __init__(self):
        self.next: 'ListNode' = self   # circular: points to self when detached
        self.prev: 'ListNode' = self

# ---------- core operations ----------

def list_init(head: ListNode) -> None:
    """Initialize sentinel head: empty circular list."""
    head.next = head
    head.prev = head

def list_is_empty(head: ListNode) -> bool:
    return head.next is head  # nothing inserted when head points to itself

def _list_insert(before: ListNode, after: ListNode, item: ListNode) -> None:
    """Core primitive: splice item between before and after."""
    item.next  = after    # item's forward pointer
    item.prev  = before   # item's backward pointer
    after.prev = item     # successor's backward pointer updated
    before.next= item     # predecessor's forward pointer updated

def list_add_head(head: ListNode, item: ListNode) -> None:
    """Insert item immediately after sentinel head (at logical front)."""
    _list_insert(head, head.next, item)

def list_add_tail(head: ListNode, item: ListNode) -> None:
    """Insert item immediately before sentinel head (at logical tail)."""
    _list_insert(head.prev, head, item)

def list_remove(item: ListNode) -> None:
    """Unlink item from its list in O(1). Item becomes self-referential."""
    item.prev.next = item.next  # predecessor's next skips item
    item.next.prev = item.prev  # successor's prev skips item
    item.next = item            # detach: safe self-referential state
    item.prev = item

def list_for_each(head: ListNode):
    """Generator yielding each real node (skips sentinel)."""
    cur = head.next
    while cur is not head:
        nxt = cur.next   # capture before yielding (caller may remove cur)
        yield cur
        cur = nxt

# ---------- container_of equivalent in Python ----------
# In Python, we simply keep a back-reference inside the user object.
# In C the pointer arithmetic is: struct* = (char*)node_ptr - offsetof(struct, member)

class Sensor:
    def __init__(self, sensor_id: int, value: float):
        self.id    = sensor_id
        self.value = value
        self.link  = ListNode()   # embedded intrusive node
        self.link._owner = self   # Python back-reference (replaces container_of)

def get_sensor(node: ListNode) -> 'Sensor':
    """Python equivalent of container_of(node, sensor_t, link)."""
    return node._owner

# ---------- Demo ----------
if __name__ == "__main__":
    head = ListNode()
    list_init(head)

    a = Sensor(1, 1.1)
    b = Sensor(2, 2.2)
    c = Sensor(3, 3.3)
    for s in (a, b, c):
        list_init(s.link)

    list_add_tail(head, a.link)   # HEAD ↔ A
    list_add_tail(head, b.link)   # HEAD ↔ A ↔ B
    list_add_head(head, c.link)   # HEAD ↔ C ↔ A ↔ B
    list_remove(a.link)           # HEAD ↔ C ↔ B

    print("List after operations:")
    for node in list_for_each(head):
        s = get_sensor(node)
        print(f"  sensor id={s.id} value={s.value}")

    print(f"Empty? {list_is_empty(head)}")
```

---

## 7. Dry Run with Diagrams

### Example 1 — Full sequence pointer trace

```
After list_init(HEAD):
  HEAD.next = HEAD, HEAD.prev = HEAD
  [HEAD ↔ HEAD]  (empty)

list_add_tail(HEAD, A):
  _list_insert(before=HEAD, after=HEAD, item=A):
    A.next = HEAD
    A.prev = HEAD
    HEAD.prev = A
    HEAD.next = A
  [HEAD ↔ A]  (circular wrap: A.next=HEAD, HEAD.prev=A)

list_add_tail(HEAD, B):
  _list_insert(before=A, after=HEAD, item=B):
    B.next = HEAD
    B.prev = A
    HEAD.prev = B
    A.next = B
  [HEAD ↔ A ↔ B]

list_add_head(HEAD, C):
  _list_insert(before=HEAD, after=A, item=C):
    C.next = A
    C.prev = HEAD
    A.prev = C
    HEAD.next = C
  [HEAD ↔ C ↔ A ↔ B]

list_remove(A):
  A.prev.next = A.next  →  C.next = B
  A.next.prev = A.prev  →  B.prev = C
  A.next = A, A.prev = A  (self-loop)
  [HEAD ↔ C ↔ B]   A is detached
```

### Example 2 — list_is_empty edge cases

```
After init:   HEAD.next is HEAD → is_empty = True
After add(A): HEAD.next is A   → is_empty = False
After remove(A): HEAD.next is HEAD → is_empty = True  ✓
```

### Example 3 — container_of pointer arithmetic (C)

```
sensor_t s = {.id=7, .value=3.14f};
/* Assume base address of s = 0x2000 */

  0x2000: id    (4 bytes)
  0x2004: value (4 bytes)
  0x2008: link.next (8 bytes)   ← list_t starts here
  0x2010: link.prev (8 bytes)

list_t *lp = &s.link;   /* lp = 0x2008 */

offsetof(sensor_t, link) = 8   (compile-time constant)

container_of(lp, sensor_t, link)
  = (sensor_t *)((char *)0x2008 - 8)
  = (sensor_t *)0x2000          ← correct base of s  ✓
```

---

## 8. Complexity Analysis

| Operation      | Time | Space | Notes                                     |
|----------------|------|-------|-------------------------------------------|
| list_init      | O(1) | O(1)  | 2 pointer assignments                     |
| list_add_head  | O(1) | O(1)  | 4 pointer assignments                     |
| list_add_tail  | O(1) | O(1)  | 4 pointer assignments (circular: O(1)!)   |
| list_remove    | O(1) | O(1)  | 4 pointer assignments, no traversal       |
| list_is_empty  | O(1) | O(1)  | 1 pointer comparison                      |
| list_for_each  | O(n) | O(1)  | visits every real node once               |

**Space:** Zero extra allocation per node (the list_t is inside the user struct). Compare to a conventional list: each element requires one extra `malloc` for the wrapper node.

---

## 9. Follow-up / Optimization

### Thread-Safety

The basic list is not thread-safe. The production MHI driver wraps list operations with a spinlock:

```c
spin_lock_irqsave(&mhi_dev->lock, flags);
list_add_tail(&mhi_dev->pending_list, &buf->link);
spin_unlock_irqrestore(&mhi_dev->lock, flags);
```

### Lock-Free Intrusive List

For high-throughput queues, a lock-free intrusive list using `__sync_bool_compare_and_swap` on the head pointer avoids spinlock contention. This is used in the Linux kernel's `llist` (lock-free single-linked list).

### Multiple List Membership

A struct can be a member of multiple lists simultaneously by embedding multiple `list_t` fields:

```c
typedef struct {
    int    id;
    list_t all_sensors_link;    /* member of global all-sensors list */
    list_t active_link;         /* also a member of active-sensors list */
} sensor_t;
```

This is impossible with non-intrusive lists.

### Sentinel Head vs. NULL-Terminated

The circular sentinel removes all NULL checks from insert/remove. Every edge case (empty list, single element, head, tail) is handled by identical code. This is why the Linux kernel list (`include/linux/list.h`) uses exactly this design.

---

## 10. Connection to Production Code

From `core/pcie/mhi/inc/list.h`:

```c
/* Production _list_insert (verbatim pattern) */
static inline void _list_insert(list_t *prev, list_t *next, list_t *item) {
    item->next = next;
    item->prev = prev;
    next->prev = item;
    prev->next = item;
}

static inline void list_add_tail(list_t *head, list_t *item) {
    _list_insert(head->prev, head, item);  /* insert at end */
}

static inline void list_add_head(list_t *head, list_t *item) {
    _list_insert(head, head->next, item);  /* insert at front */
}
```

**Design rationale:**
- O(1) tail insert is critical for DMA buffer queuing: new transfer requests are appended at the tail in interrupt context, and the DMA engine consumes from the head.
- O(1) remove (without knowing the list) is critical for cancellation: the caller holds a pointer to the buffer struct, not to the list; it simply calls `list_remove(&buf->link)`.
- The intrusive design means no allocation/free in interrupt context (which would be unsafe in the MHI driver's IRQ handlers).
