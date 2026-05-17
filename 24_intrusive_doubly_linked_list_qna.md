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
