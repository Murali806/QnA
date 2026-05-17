# Linked-List Message Queue with Free Pool
### Interview Q&A — Firmware / DSP Algorithms Track
---

## 1. Problem Statement

Implement a **fixed-depth message queue** backed by two singly-linked lists:
a **free list** and an **active list**. All nodes are pre-allocated at init
time; no dynamic memory allocation is used at runtime.

### Node Structure

```c
typedef struct Node {
    void        *msg;    /* pointer to message buffer       */
    int          valid;  /* 1 = message is ready to read    */
    struct Node *next;   /* next node in whichever list     */
} Node;
```

### Operations

| Operation | Description |
|---|---|
| `alloc_msg()` | Pop the head of the free list. Append the node to the **tail** of the active list. Return the node's `msg` buffer pointer so the caller can fill it. Constraint: always keep at least 1 node on the free list (capacity guard). |
| `push_msg(msg_ptr)` | Walk the active list; find the node whose `msg == msg_ptr`; set `valid = 1`. |
| `pop_msg()` | If the **head** of the active list has `valid == 1`: remove it, prepend it to the free list, return its `msg` pointer. If head is not valid (message not filled yet), return NULL. |

### Constraints

```
• depth = 4  (total number of nodes, fixed at compile time)
• All nodes live in a static array; only pointers are manipulated.
• alloc_msg() must never leave the free list empty.
  (Guarantees one node is always available for emergency use.)
• pop_msg() is strictly FIFO: it only pops when head is valid.
```

### Operation Sequence to Walk Through

```
alloc() → alloc() → alloc() → push(buf1) → pop() → push(buf0) → pop()
```

---

## 2. Understanding the Problem

### Why Two Lists?

Embedded firmware handles inter-thread or inter-DSP-task messaging with
**zero-copy**: rather than copying message bytes, it passes *pointers* to
pre-allocated buffers. Two lists track lifecycle:

```
          PRODUCER THREAD                  CONSUMER THREAD
          ───────────────                  ───────────────

  ┌───────────────────────────────────────────────────────────┐
  │  1. alloc_msg()  → gets a buffer pointer from free list   │
  │  2. Fill buffer  → write sensor data, event, etc.         │
  │  3. push_msg()   → mark the node valid (atomic handoff)   │
  └───────────────────────────────────────────────────────────┘
                              │
                              ▼
  ┌───────────────────────────────────────────────────────────┐
  │  4. pop_msg()    → consumer reads head if valid           │
  │  5. Process msg  → parse, forward, log                    │
  │  6. (node is now on free list, ready for reuse)           │
  └───────────────────────────────────────────────────────────┘
```

### Why Keep 1 Free Node Reserved?

If every node were in the active list, `alloc_msg()` would have nowhere to
put the next message. Keeping at least one node free is a **rate-limiting
guard** that prevents producer overflow: `alloc_msg()` returns NULL (or
a sentinel) when only 1 node remains, signalling back-pressure.

### FIFO Ordering

The active list is maintained as a strict FIFO:
- `alloc_msg()` appends to the **tail** (oldest-first).
- `pop_msg()` removes from the **head** (oldest-first delivery).

Only the head's `valid` flag matters for pop: if the oldest in-flight message
isn't ready yet, we wait rather than skip it, preserving ordering.

### Big-Picture Flow

```
   PRODUCER                                       CONSUMER
   ────────                                       ────────

   ┌────────────┐                                ┌────────────┐
   │ alloc_msg()│ ──get buf─▶ fill data ─push──▶ │ pop_msg()  │
   └─────┬──────┘                                └─────┬──────┘
         │                                             │
         ▼                                             ▼
   ┌─────────────┐    ┌─────────────┐    ┌────────────────────┐
   │ FREE LIST   │───▶│ ACTIVE LIST │───▶│ FREE LIST (recycle)│
   │ (pre-allocd │    │ FIFO ordered│    │ prepend O(1)       │
   │  pool)      │◀───│ valid flag  │◀───│                    │
   └─────────────┘    └─────────────┘    └────────────────────┘
         │                  │                       │
        pop head         tail-append            head removed
        (alloc)          (FIFO order)           (only if valid)
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Two lists + a per-node valid flag separate          │
│ ALLOCATION ORDER (FIFO via active list) from        │
│ FILL COMPLETION ORDER (concurrent producers); the   │
│ flag turns out-of-order writes into in-order reads. │
└─────────────────────────────────────────────────────┘
```

### Sequence Timeline — concurrent producer / consumer

```
TIME │  PRODUCER A           QUEUE STATE                CONSUMER C
  │  │                       FREE     ACTIVE
  ▼  │
 t0  │  alloc()→buf0     N1→N2→N3   N0(v=0)              waiting
 t1  │  alloc()→buf1     N2→N3      N0(v=0)→N1(v=0)      waiting
 t2  │  fill buf1...     (no change)                     waiting
 t3  │  push(buf1)       N2→N3      N0(v=0)→N1(v=1)      pop()→NULL (head v=0!)
 t4  │  fill buf0...     (no change)                     waiting (block on FIFO)
 t5  │  push(buf0)       N2→N3      N0(v=1)→N1(v=1)      pop()→buf0  ✓
 t6  │  (idle)           N0→N2→N3   N1(v=1)              process buf0
 t7  │  alloc()→buf2     N2→N3      N1(v=1)→N0(v=0)      pop()→buf1  ✓
                                       └─ N0 reused      process buf1

Note at t3: consumer correctly BLOCKS even though buf1 is ready —
            FIFO guarantee preserved despite out-of-order producer fill.
```

---

## 3. Visual Walkthrough

### Initial State (depth=4, nodes N0..N3)

```
Nodes are pre-allocated in a static array:
  Node pool: [N0] [N1] [N2] [N3]

Each node initially:
  msg   = &buf0, &buf1, &buf2, &buf3  (pre-assigned buffer pointers)
  valid = 0
  next  = next node / NULL

FREE LIST (head → tail):
  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
  │ N0       │──▶│ N1       │──▶│ N2       │──▶│ N3       │──▶ NULL
  │ msg=buf0 │   │ msg=buf1 │   │ msg=buf2 │   │ msg=buf3 │
  │ valid=0  │   │ valid=0  │   │ valid=0  │   │ valid=0  │
  └──────────┘   └──────────┘   └──────────┘   └──────────┘
  free_head=N0                                   free_tail=N3
  free_count=4

ACTIVE LIST: NULL (empty)
  active_head=NULL
  active_tail=NULL
  active_count=0
```

---

### Step 1: alloc() — first allocation

```
Goal: pop head of free list, append to active list tail.

Before:
  FREE:   N0 → N1 → N2 → N3 → NULL   (count=4)
  ACTIVE: NULL                         (count=0)

Guard check: free_count (4) > 1 → OK to proceed.

  1. Pop N0 from free list head:
       free_head = N1
       N0.next   = NULL  (detached)
       free_count = 3

  2. Append N0 to active list tail:
       active_head = N0
       active_tail = N0
       N0.next = NULL
       active_count = 1

  3. Return N0.msg = buf0 to caller.

After:
  FREE:   N1 → N2 → N3 → NULL         (count=3)
          ▲
          free_head

  ACTIVE: N0 → NULL                   (count=1)
          ▲    ▲
          head tail
          │
          msg=buf0, valid=0  ← caller will fill buf0
```

---

### Step 2: alloc() — second allocation

```
Guard check: free_count (3) > 1 → OK.

Pop N1 from free head, append to active tail.

After:
  FREE:   N2 → N3 → NULL              (count=2)

  ACTIVE: N0 → N1 → NULL             (count=2)
          ▲         ▲
          head      tail
          │         │
         buf0      buf1
         valid=0   valid=0
```

---

### Step 3: alloc() — third allocation

```
Guard check: free_count (2) > 1 → OK.

Pop N2 from free head, append to active tail.

After:
  FREE:   N3 → NULL                   (count=1)
          ▲
          free_head  ← only 1 left (minimum threshold)

  ACTIVE: N0 → N1 → N2 → NULL        (count=3)
          ▲              ▲
          head           tail
          │    │    │
         buf0 buf1 buf2
         v=0  v=0  v=0

Next alloc() attempt: free_count == 1 → BLOCKED (return NULL / error).
```

---

### Step 4: push(buf1) — mark buf1's node as valid

```
Walk active list to find node with msg == buf1.

  active_head = N0 (msg=buf0) → not a match
  N0.next     = N1 (msg=buf1) → MATCH! Set N1.valid = 1.

After:
  FREE:   N3 → NULL

  ACTIVE: N0 → N1 → N2 → NULL
          │    │    │
         buf0 buf1 buf2
         v=0  v=1  v=0
              ▲
              just marked valid
```

---

### Step 5: pop() — attempt to pop head

```
Head = N0 (msg=buf0, valid=0)
N0.valid == 0 → NOT ready → return NULL

No state change.

  FREE:   N3 → NULL
  ACTIVE: N0 → N1 → N2 → NULL       (unchanged)
```

Wait — the oldest message (buf0) hasn't been filled by its producer yet.
FIFO ordering demands we wait. This is the key invariant: **we do not skip
messages even if later ones are ready**.

---

### Step 6: push(buf0) — mark buf0's node as valid

```
Walk active list to find node with msg == buf0.

  active_head = N0 (msg=buf0) → MATCH! Set N0.valid = 1.

After:
  FREE:   N3 → NULL

  ACTIVE: N0 → N1 → N2 → NULL
          │    │    │
         buf0 buf1 buf2
         v=1  v=1  v=0
         ▲
         head is now valid → ready to pop
```

---

### Step 7: pop() — successful pop

```
Head = N0 (msg=buf0, valid=1) → VALID, proceed.

  1. Remove N0 from active head:
       active_head = N1
       active_count = 2

  2. Prepend N0 to free list head:
       N0.next   = free_head (N3)
       free_head = N0
       N0.valid  = 0   (reset for reuse)
       free_count = 2

  3. Return buf0 to caller (consumer processes the message).

After:
  FREE:   N0 → N3 → NULL             (count=2)
          ▲
          just recycled

  ACTIVE: N1 → N2 → NULL             (count=2)
          ▲         ▲
          head      tail
          │    │
         buf1 buf2
         v=1  v=0
```

Consumer can immediately pop again since N1 is valid — but that is a separate
call. The operation sequence specified ends here.

---

## 4. Approach & Algorithm

```
INIT(depth):
────────────────────────────────────────────────────────────
  Allocate Node pool[depth]
  Assign pool[i].msg = &buffer[i]  for i in 0..depth-1
  Link them: pool[i].next = pool[i+1] for i in 0..depth-2
             pool[depth-1].next = NULL
  free_head = &pool[0]
  free_tail = &pool[depth-1]
  free_count = depth
  active_head = active_tail = NULL
  active_count = 0

ALLOC_MSG():
────────────────────────────────────────────────────────────
  IF free_count <= 1: RETURN NULL   // guard
  node = free_head                  // pop head
  free_head = free_head->next
  free_count--
  node->next = NULL
  // append to active tail
  IF active_tail == NULL:
      active_head = active_tail = node
  ELSE:
      active_tail->next = node
      active_tail = node
  active_count++
  RETURN node->msg

PUSH_MSG(msg_ptr):
────────────────────────────────────────────────────────────
  curr = active_head
  WHILE curr != NULL:
      IF curr->msg == msg_ptr:
          curr->valid = 1
          RETURN
      curr = curr->next
  // msg_ptr not found: error

POP_MSG():
────────────────────────────────────────────────────────────
  IF active_head == NULL: RETURN NULL
  IF active_head->valid == 0: RETURN NULL   // not ready yet
  node = active_head
  active_head = active_head->next
  IF active_head == NULL: active_tail = NULL
  active_count--
  // prepend to free list
  node->next  = free_head
  free_head   = node
  node->valid = 0
  free_count++
  RETURN node->msg
────────────────────────────────────────────────────────────
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <stddef.h>
#include <stdint.h>

#define QUEUE_DEPTH 4
#define MSG_SIZE    64   /* bytes per message buffer */

/* ── types ──────────────────────────────────────────────────────────────── */
typedef struct Node {
    uint8_t     *msg;    /* pointer into static buffer pool */
    int          valid;  /* 0 = being filled, 1 = ready to consume */
    struct Node *next;
} Node;

/* ── static storage (no malloc) ─────────────────────────────────────────── */
static Node    node_pool[QUEUE_DEPTH];
static uint8_t msg_pool[QUEUE_DEPTH][MSG_SIZE];

/* ── list state ─────────────────────────────────────────────────────────── */
static Node *free_head  = NULL;
static Node *free_tail  = NULL;
static int   free_count = 0;

static Node *active_head  = NULL;
static Node *active_tail  = NULL;
static int   active_count = 0;

/* ── init ────────────────────────────────────────────────────────────────── */
void queue_init(void)
{
    int i;
    for (i = 0; i < QUEUE_DEPTH; i++) {
        node_pool[i].msg   = msg_pool[i];   /* assign buffer */
        node_pool[i].valid = 0;
        node_pool[i].next  = (i + 1 < QUEUE_DEPTH)
                             ? &node_pool[i + 1]
                             : NULL;
    }
    free_head  = &node_pool[0];
    free_tail  = &node_pool[QUEUE_DEPTH - 1];
    free_count = QUEUE_DEPTH;

    active_head  = NULL;
    active_tail  = NULL;
    active_count = 0;
}

/* ── alloc_msg ───────────────────────────────────────────────────────────── */
/*   Returns pointer to message buffer, or NULL if queue is full.            */
uint8_t *alloc_msg(void)
{
    Node *node;

    /* Guard: always leave at least 1 free node */
    if (free_count <= 1) return NULL;

    /* Pop from free list head */
    node = free_head;
    free_head = free_head->next;
    free_count--;
    node->next = NULL;

    /* Append to active list tail (FIFO order) */
    if (active_tail == NULL) {
        active_head = active_tail = node;
    } else {
        active_tail->next = node;
        active_tail = node;
    }
    active_count++;

    return node->msg;   /* caller fills this buffer */
}

/* ── push_msg ────────────────────────────────────────────────────────────── */
/*   Mark the node owning msg_ptr as valid (message is ready for consumer).  */
void push_msg(uint8_t *msg_ptr)
{
    Node *curr = active_head;
    while (curr != NULL) {
        if (curr->msg == msg_ptr) {
            curr->valid = 1;   /* atomic in single-core; use barrier on SMP */
            return;
        }
        curr = curr->next;
    }
    /* If we get here, msg_ptr was not found — programming error */
}

/* ── pop_msg ─────────────────────────────────────────────────────────────── */
/*   Returns oldest valid message buffer, or NULL if not ready.              */
uint8_t *pop_msg(void)
{
    Node    *node;
    uint8_t *buf;

    if (active_head == NULL)       return NULL;
    if (active_head->valid == 0)   return NULL;   /* head not ready yet */

    /* Remove head from active list */
    node = active_head;
    active_head = active_head->next;
    if (active_head == NULL) active_tail = NULL;
    active_count--;

    buf = node->msg;

    /* Prepend to free list (O(1)) */
    node->valid = 0;
    node->next  = free_head;
    free_head   = node;
    if (free_tail == NULL) free_tail = node;   /* list was empty */
    free_count++;

    return buf;
}
```

### Python Implementation

```python
from typing import Optional, List


class Node:
    def __init__(self, msg_id: int):
        self.msg:   int  = msg_id  # using int as a stand-in for buffer ptr
        self.valid: bool = False
        self.next:  Optional['Node'] = None

    def __repr__(self):
        return f"Node(msg={self.msg}, valid={int(self.valid)})"


class LinkedQueue:
    """Fixed-depth zero-copy message queue backed by two linked lists."""

    def __init__(self, depth: int):
        self.depth = depth
        # Pre-allocate all nodes
        nodes = [Node(msg_id=i) for i in range(depth)]
        # Link into free list
        for i in range(depth - 1):
            nodes[i].next = nodes[i + 1]
        nodes[-1].next = None

        self.free_head:    Optional[Node] = nodes[0]
        self.free_tail:    Optional[Node] = nodes[-1]
        self.free_count:   int            = depth
        self.active_head:  Optional[Node] = None
        self.active_tail:  Optional[Node] = None
        self.active_count: int            = 0

    # ── alloc_msg ─────────────────────────────────────────────────────────
    def alloc_msg(self) -> Optional[int]:
        """Pop free head, append to active tail. Return msg id."""
        if self.free_count <= 1:
            return None   # capacity guard

        # Pop from free head
        node = self.free_head
        self.free_head = self.free_head.next
        self.free_count -= 1
        node.next = None

        # Append to active tail
        if self.active_tail is None:
            self.active_head = self.active_tail = node
        else:
            self.active_tail.next = node
            self.active_tail = node
        self.active_count += 1

        return node.msg   # caller fills the buffer

    # ── push_msg ──────────────────────────────────────────────────────────
    def push_msg(self, msg_id: int) -> bool:
        """Mark the node for msg_id as valid."""
        curr = self.active_head
        while curr is not None:
            if curr.msg == msg_id:
                curr.valid = True
                return True
            curr = curr.next
        return False   # not found

    # ── pop_msg ───────────────────────────────────────────────────────────
    def pop_msg(self) -> Optional[int]:
        """Return oldest valid message; None if head not ready."""
        if self.active_head is None:
            return None
        if not self.active_head.valid:
            return None

        node = self.active_head
        self.active_head = self.active_head.next
        if self.active_head is None:
            self.active_tail = None
        self.active_count -= 1

        msg = node.msg
        # Prepend to free list
        node.valid = False
        node.next = self.free_head
        self.free_head = node
        if self.free_tail is None:
            self.free_tail = node
        self.free_count += 1

        return msg

    # ── debug print ───────────────────────────────────────────────────────
    def dump(self):
        free_nodes: List[str] = []
        curr = self.free_head
        while curr:
            free_nodes.append(repr(curr))
            curr = curr.next
        active_nodes: List[str] = []
        curr = self.active_head
        while curr:
            active_nodes.append(repr(curr))
            curr = curr.next
        print(f"FREE   ({self.free_count}): {' -> '.join(free_nodes) or 'NULL'}")
        print(f"ACTIVE ({self.active_count}): {' -> '.join(active_nodes) or 'NULL'}")
        print()


# ── driver ────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    q = LinkedQueue(depth=4)
    print("=== INITIAL STATE ===")
    q.dump()

    print("=== alloc() #1 ===")
    buf0 = q.alloc_msg(); q.dump()

    print("=== alloc() #2 ===")
    buf1 = q.alloc_msg(); q.dump()

    print("=== alloc() #3 ===")
    buf2 = q.alloc_msg(); q.dump()

    print("=== push(buf1) ===")
    q.push_msg(buf1); q.dump()

    print("=== pop() -> should return None (buf0 not valid) ===")
    print(f"pop returned: {q.pop_msg()}"); q.dump()

    print("=== push(buf0) ===")
    q.push_msg(buf0); q.dump()

    print("=== pop() -> should return buf0 ===")
    print(f"pop returned: {q.pop_msg()}"); q.dump()
```

---

## 6. Dry Run with Multiple Examples

### Example A — the main sequence (state summary)

```
╔════════╦══════════════════════════════╦══════════════════════════════════╗
║ Step   ║  FREE LIST (head→tail)       ║  ACTIVE LIST (head→tail)         ║
╠════════╬══════════════════════════════╬══════════════════════════════════╣
║ init   ║  N0→N1→N2→N3               ║  (empty)                         ║
║ alloc  ║  N1→N2→N3                  ║  N0(buf0,v=0)                    ║
║ alloc  ║  N2→N3                     ║  N0(buf0,v=0)→N1(buf1,v=0)       ║
║ alloc  ║  N3                        ║  N0→N1→N2(buf2,v=0)              ║
║ push1  ║  N3                        ║  N0(v=0)→N1(v=1)→N2(v=0)        ║
║ pop    ║  N3         (NULL returned) ║  N0(v=0)→N1(v=1)→N2(v=0)        ║
║ push0  ║  N3                        ║  N0(v=1)→N1(v=1)→N2(v=0)        ║
║ pop    ║  N0→N3      (buf0 returned) ║  N1(v=1)→N2(v=0)                ║
╚════════╩══════════════════════════════╩══════════════════════════════════╝
```

### Example B — full cycle, FIFO order verification

```
depth=3 (only 2 usable slots because of the guard)

alloc() → buf0  : FREE=[N2]  ACTIVE=[N0(v=0)]
alloc() → buf1  : FREE=[N2]  ACTIVE=[N0(v=0)→N1(v=0)]
alloc() → NULL  : (guard: free_count=1, blocked)

push(buf1)      : ACTIVE=[N0(v=0)→N1(v=1)]
pop()           → NULL   (head N0 not valid)

push(buf0)      : ACTIVE=[N0(v=1)→N1(v=1)]
pop()           → buf0   : FREE=[N0→N2]  ACTIVE=[N1(v=1)]
pop()           → buf1   : FREE=[N1→N0→N2]  ACTIVE=[]

FIFO property: even though buf1 was pushed first, buf0 is delivered first
because N0 was allocated first and sits at the head.
```

### Mini-Example — depth=3, simple fill-and-drain cycle

Tiny scenario showing every state in 4 steps:

```
Init (depth=3):   FREE: N0→N1→N2  ACTIVE: ∅      (free=3, active=0)

Step 1 alloc():   FREE: N1→N2     ACTIVE: N0(v=0)  ← guard OK (free 3>1)
Step 2 alloc():   FREE: N2        ACTIVE: N0→N1   ← guard limit (free=1)
Step 3 alloc():   FREE: N2        ACTIVE: N0→N1   ← BLOCKED (free<=1) returns NULL
Step 4 push(b0):  FREE: N2        ACTIVE: N0(v=1)→N1(v=0)
Step 5 pop():     FREE: N0→N2     ACTIVE: N1(v=0)  ← returns buf0
```

State-evolution stacked snapshots (showing the guard):

```
t=0 init             t=1 alloc            t=2 alloc            t=3 alloc(blocked)
─────────            ──────────           ──────────           ──────────────────
FREE    [N0,N1,N2]   FREE    [N1,N2]      FREE    [N2]         FREE    [N2]
ACTIVE  []           ACTIVE  [N0]         ACTIVE  [N0,N1]      ACTIVE  [N0,N1]
free=3               free=2               free=1 ◀ THRESHOLD   ↑
active=0             active=1             active=2             return NULL,
                                                                no state change
```

Iteration trace table for `push_msg(buf)` (linear scan):

```
┌──────┬──────────────┬──────────────┬─────────────────────────┐
│ iter │ curr         │ curr->msg    │ action                  │
├──────┼──────────────┼──────────────┼─────────────────────────┤
│  1   │ N0 (head)    │ buf0         │ no match, advance       │
│  2   │ N1           │ buf1         │ MATCH → set valid=1     │
│  -   │              │              │ return                  │
└──────┴──────────────┴──────────────┴─────────────────────────┘
```

### Example C — empty queue pop

```
alloc() → buf0
(producer never calls push)
pop()   → NULL  (head N0 is not valid)
pop()   → NULL  (still not valid)
push(buf0)
pop()   → buf0  (now valid, success)
```

---

## 7. Complexity Analysis

```
┌──────────────────────────────────────────────────────────────────┐
│  Operation   │  Time         │  Reason                           │
├──────────────────────────────────────────────────────────────────┤
│  alloc_msg   │  O(depth)     │  Must walk to active tail*        │
│              │  O(1)         │  With tail pointer (see follow-up)│
│  push_msg    │  O(depth)     │  Linear scan of active list       │
│  pop_msg     │  O(1)         │  Only checks & removes head       │
│  init        │  O(depth)     │  Link all nodes                   │
├──────────────────────────────────────────────────────────────────┤
│  Space       │  O(depth)     │  All storage pre-allocated        │
└──────────────────────────────────────────────────────────────────┘

* The production code keeps an active_tail pointer, making alloc O(1).
  The push_msg O(depth) scan is the real bottleneck for large depth.
```

---

## 8. Follow-up / Optimization

### Problem: O(n) tail-find in alloc_msg

In the **production firmware** (`sysmon_queue.c`), the code maintains an
`active_tail` pointer alongside `active_head`. Without it, appending to the
active list would require walking from head to tail every time — O(n).

```
WITHOUT tail pointer:                  WITH tail pointer (production):

alloc_msg():                           alloc_msg():
  curr = active_head                     if active_tail == NULL:
  if curr == NULL:                           active_head = active_tail = node
      active_head = node                 else:
  else:                                      active_tail->next = node
      WHILE curr->next != NULL:              active_tail = node
          curr = curr->next          ← O(1) always
      curr->next = node   ← O(n)

Example with depth=100 and 99 active messages:
  Without tail: 98 pointer dereferences to reach tail on every alloc
  With tail:    1 pointer write
```

### Problem: O(n) linear scan in push_msg

`push_msg(msg_ptr)` walks the entire active list to find the matching node.
This is unavoidable with only a singly-linked list of nodes.

**Fix 1 — Reverse mapping array:**

```c
Node *msg_to_node[QUEUE_DEPTH];   // indexed by buffer slot number

// At init:
for (i=0; i<QUEUE_DEPTH; i++)
    msg_to_node[i] = &node_pool[i];

// push_msg becomes O(1):
void push_msg_fast(int buf_index) {
    msg_to_node[buf_index]->valid = 1;
}
```

**Fix 2 — Return node pointer from alloc, not msg pointer:**

```c
Node *alloc_msg_v2(void);          // returns node*
void  push_msg_v2(Node *node);     // O(1): node->valid = 1
```

This is the pattern used in production: the caller receives the node pointer
and keeps it until it calls push, avoiding the search entirely.

### Diagram: Tail Pointer Optimization

```
BEFORE (no tail pointer):
  alloc() call #50 on a depth=100 queue:

  active_head
      │
      ▼
  [N0]→[N1]→[N2]→ ... →[N48]→[N49]→NULL
                                ▲
                    must walk 49 hops to append N50

AFTER (with active_tail pointer):
  active_head               active_tail
      │                          │
      ▼                          ▼
  [N0]→[N1]→[N2]→ ... →[N48]→[N49]→NULL

  Append N50:
    active_tail->next = N50   (1 write)
    active_tail = N50         (1 write)
    Done — O(1)
```

### Edge Case — depth=1 (degenerate, guard always fires)

```
┌──────────────────────────────────────────────────────────────┐
│ EDGE CASE: depth=1                                           │
│   free_count starts at 1 → guard `free_count<=1` ALWAYS true │
│   alloc() always returns NULL.                               │
│   Implication: depth must be >= 2 for the queue to be usable.│
│                                                              │
│ EDGE CASE: pop() before any alloc                            │
│   active_head==NULL → return NULL  (no underflow)            │
│                                                              │
│ EDGE CASE: push for buf not in active list                   │
│   linear scan terminates with curr==NULL → silent no-op      │
│   (production code logs this as an error condition)          │
│                                                              │
│ EDGE CASE: pop while only later messages valid (FIFO stall)  │
│   active=[N0(v=0), N1(v=1), N2(v=1)]                         │
│   pop() repeatedly returns NULL until N0 is filled.          │
│   This is the *intended* back-pressure: latency over loss.   │
└──────────────────────────────────────────────────────────────┘
```

### Approach Comparison Table

```
╔═══════════════════════════╦═══════════════╦══════════════╦══════════════╗
║                           ║ 2-list pool   ║ Ring buffer  ║ Lock-free    ║
║                           ║ (this Q)      ║ (array)      ║ MPSC queue   ║
╠═══════════════════════════╬═══════════════╬══════════════╬══════════════╣
║ Allocation                ║ static pool   ║ static array ║ static pool  ║
║ Zero-copy buffer handoff  ║ ✓             ║ ✗ (memcpy)   ║ ✓            ║
║ Out-of-order fill OK      ║ ✓ (valid flag)║ ✗            ║ ✓            ║
║ FIFO delivery preserved   ║ ✓             ║ ✓            ║ ✓            ║
║ alloc()                   ║ O(1)          ║ O(1)         ║ O(1) CAS     ║
║ pop()                     ║ O(1)          ║ O(1)         ║ O(1) CAS     ║
║ push() find-by-msg        ║ O(n) scan*    ║ N/A          ║ N/A          ║
║ ISR-safe                  ║ needs lock    ║ SPSC: yes    ║ ✓            ║
║ Memory overhead/node      ║ ~16 B (ptrs)  ║ 0 (indices)  ║ ~16-24 B     ║
║ Code complexity           ║ low           ║ low          ║ high         ║
╚═══════════════════════════╩═══════════════╩══════════════╩══════════════╝

* Production fix: index- or pointer-keyed alloc/push avoids the scan.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The "guard one free node" rule is a static          │
│ back-pressure signal: the producer learns at        │
│ alloc time (NULL return) instead of after fill,     │
│ avoiding wasted work and stale message buffers.     │
└─────────────────────────────────────────────────────┘
```

---

## 9. Connection to Production Code

The source file `sysmon/utils/sysmon_queue.c` implements this exact two-list
pattern for the **System Monitor** subsystem on the Qualcomm ADSP. SysMon
collects performance counters, power measurements, and diagnostic events from
multiple DSP threads and passes them to the HLOS (Android/Linux) side via a
shared memory ring.

The design choices that mirror this Q&A:
- **No malloc**: all nodes live in a static array; the DSP's scratchpad SRAM
  is partitioned at link time.
- **Guard node**: prevents the queue from filling completely, ensuring the
  SysMon thread itself always has a buffer for an out-of-band critical event.
- **FIFO with valid flag**: producers are different HW threads running
  concurrently; a thread may finish filling its buffer out-of-order. The
  valid flag ensures the consumer sees events in allocation order without
  requiring a mutex around the fill step (only the flag write needs to be
  atomic/barrier-protected on SMP).
- **O(n) push_msg scan**: acceptable because the active depth is small
  (typically ≤ 8 entries) and push_msg is not on the critical path.
