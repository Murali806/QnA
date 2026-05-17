# Q35: Michael-Scott Lock-Free MPMC Queue

**Difficulty:** Hard
**Topic:** Lock-free MPMC queue, CAS, ABA problem, hazard pointers
**Source:** Michael & Scott 1996 "Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms"; Meta Folly `folly/MPMCQueue.h`; Go runtime channel; Java `ConcurrentLinkedQueue`

---

## 1. Problem Statement

Implement the **Michael-Scott lock-free linked-list queue** that supports
multiple concurrent producers and consumers.

```
Constraints
───────────────────────────────────────────────────────────
• enqueue(val):
    Allocate a node, CAS tail->next from NULL to new node,
    then advance the tail pointer.
• dequeue(val*):
    Read head->next (the real front element — head is a sentinel),
    CAS head to head->next, return old head's value.
• The "helping" case: if tail is lagging behind tail->next,
    any thread must advance tail before proceeding.
• No global lock.  All coordination via CAS.
• ABA prevention: demonstrate with tagged pointers (counted pointer).
• Memory reclamation: explain hazard pointers as a GC alternative.
───────────────────────────────────────────────────────────
```

Answer the following four sub-questions:

**(a)** Why are two CAS operations needed in `enqueue`?  Why not one?

**(b)** Give a concrete ABA example and show how tagged (counted) pointers
        prevent it.

**(c)** Why are hazard pointers needed in C when a GC language is not available,
        and how do they work?

**(d)** How does the MS queue's contention behaviour differ from a spinlock queue
        under high load?

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                    enqueue(val)                      dequeue()
                        │                                │
                        ▼                                ▼
              ┌─────────────────┐              ┌───────────────────┐
              │ alloc new_node  │              │ snapshot h,t,next │
              └────────┬────────┘              └─────────┬─────────┘
                       ▼                                 ▼
              ┌─────────────────┐              ┌───────────────────┐
              │ snapshot tail,  │              │ h.ptr == t.ptr ?  │
              │   tail->next    │              └───┬───────────────┘
              └────────┬────────┘             yes  │     no
                       ▼                           ▼
              ┌─────────────────┐              ┌──────────────┐ ┌────────────┐
              │ next == NULL ?  │              │ next==NULL?  │ │ read       │
              └─────┬───────────┘              │ → EMPTY      │ │ next->val  │
                yes │ no                       │ else: HELP   │ │            │
                    ▼                          │   advance    │ │ CAS head   │
              ┌─────────────┐  ┌───────────┐   │   tail       │ │  h→next    │
              │ CAS1: link  │  │ HELP:     │   │              │ │            │
              │ last->next  │  │ CAS tail  │   │              │ │ retire h   │
              │ NULL→new    │  │ to next   │   │              │ │ (hazard p) │
              └──────┬──────┘  └─────┬─────┘   └──────┬───────┘ └─────┬──────┘
                     ▼                ▼               ▼               ▼
              ┌─────────────┐    retry from top                  return val
              │ CAS2: tail  │
              │ last→new    │
              └──────┬──────┘
                     ▼
                  RETURN

         Both enqueue and dequeue use a "help if you see lag" pattern.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The "two-CAS + help" protocol guarantees lock-free  │
│ progress: even if a thread stalls between CAS1 and  │
│ CAS2, ANY other thread that sees the lag completes  │
│ CAS2 on its behalf, so the queue never deadlocks.   │
└─────────────────────────────────────────────────────┘

### The Sentinel-Node Design

The MS queue maintains a singly-linked list with a permanent **sentinel** (dummy)
node at the head.  `head` always points to the sentinel; `head->next` is the
first real element (or NULL if the queue is empty).  `tail` points to the last
real node (or to the sentinel when empty).

```
EMPTY QUEUE:
  ┌──────────┐
  │ sentinel │ → NULL
  └──────────┘
     ↑      ↑
    head   tail

ONE ELEMENT (val=42):
  ┌──────────┐     ┌────────┐
  │ sentinel │ ──► │  42    │ → NULL
  └──────────┘     └────────┘
     ↑                  ↑
    head               tail

TWO ELEMENTS (42, 99):
  ┌──────────┐     ┌────────┐     ┌────────┐
  │ sentinel │ ──► │  42    │ ──► │  99    │ → NULL
  └──────────┘     └────────┘     └────────┘
     ↑                                  ↑
    head                               tail
```

Why a sentinel?  It means `head` is never NULL and `head->next` is always the
safe place to look for the first element.  Without a sentinel, dequeue must
handle the empty case with special-case logic that is hard to make atomic.

### Why Two CAS Operations in Enqueue?

A single CAS could swing `tail` directly to the new node, but that is unsafe:
the new node's link from the current last node would not be set atomically.
Another thread could observe an inconsistent state — `tail` pointing to the
new node but the old `last->next` still being NULL.

```
GOAL: atomically go from this:
  ... → [last] → NULL        tail=last

to this:
  ... → [last] → [new] → NULL    tail=new

A SINGLE CAS on tail cannot also set last->next.
Two steps are required:
  Step 1: CAS last->next: NULL → new   (link the node in)
  Step 2: CAS tail: last → new         (swing the tail pointer)
```

Between step 1 and step 2, the queue is in a **partially-updated** state:
`tail->next != NULL`.  This is the "tail is lagging" state.  Any thread that
observes this must "help" by completing step 2 before doing its own work.

---

## 3. Visual Walkthrough

### 3.1 Enqueue — Two-Phase Append

```
Initial state: head→[S]→NULL, tail→[S]

Thread A calls enqueue(42):

  Phase 1: swing last->next

  Load last = tail = [S]
  Load next = last->next = NULL  ← queue is consistent

  CAS(&last->next, NULL, new_node_42)
                              ↓ success
  ┌──────────┐     ┌──────────┐
  │ sentinel │ ──► │   42     │ → NULL
  └──────────┘     └──────────┘
     ↑                   ↑ new_node
    head             last->next now set; tail still = sentinel

  Phase 2: swing tail

  CAS(&tail, sentinel, new_node_42)
                              ↓ success
  ┌──────────┐     ┌──────────┐
  │ sentinel │ ──► │   42     │ → NULL
  └──────────┘     └──────────┘
     ↑                   ↑
    head                tail
```

### 3.2 The "Helping" Case (Tail Lags Behind)

```
Thread A completes Phase 1 but is PREEMPTED before Phase 2:
  ┌──────────┐     ┌──────────┐
  │ sentinel │ ──► │   42     │ → NULL
  └──────────┘     └──────────┘
     ↑  ↑               ← tail still = sentinel
    head tail            ← last->next != NULL  (lagging!)

Thread B calls enqueue(99):

  Load last = tail = sentinel
  Load next = last->next = new_node_42   ← LAGGING DETECTED (next != NULL)

  "Help" Thread A: CAS(&tail, sentinel, new_node_42)
                              ↓ tail advanced
  ┌──────────┐     ┌──────────┐
  │ sentinel │ ──► │   42     │ → NULL
  └──────────┘     └──────────┘
     ↑                   ↑
    head                tail  ← now consistent

  Thread B retries: load last=new_node_42, next=NULL → proceed normally.
  Phase 1: CAS(&new_node_42->next, NULL, new_node_99)
  Phase 2: CAS(&tail, new_node_42, new_node_99)

Final:
  [S] → [42] → [99] → NULL
   ↑                    ↑
  head                 tail
```

### 3.3 Dequeue — Swing Head Forward

```
State: [S] → [42] → [99] → NULL    head=[S]  tail=[99]

Thread C calls dequeue():

  Load h    = head = sentinel
  Load next = h->next = node_42   ← the real front element
  next == NULL? NO → queue is not empty

  Read value: val = next->val = 42

  CAS(&head, sentinel, node_42)
                       ↓ success
  [node_42] → [99] → NULL
       ↑               ↑
      head            tail

  Return 42.  (Old sentinel is now free to reclaim — but see hazard pointers!)
```

### 3.4 The ABA Problem

```
TIMELINE (pointer values abbreviated for clarity):
  node_A has address 0x100
  node_B has address 0x200
  node_C has address 0x300 (NEW — happens to reuse 0x100 after free)

Thread 1 wants to dequeue:
  1a. Load head = 0x100 (sentinel), load next = 0x200 (node_42)
      Plans to CAS head: 0x100 → 0x200

  ** Thread 1 is SUSPENDED **

Thread 2 runs:
  2a. dequeue() → CAS head: 0x100 → 0x200  (removes sentinel, node_42 is new head)
  2b. dequeue() → CAS head: 0x200 → NULL?  ... depends on queue state
  2c. The allocator FREES node at 0x100.
  2d. A new enqueue() ALLOCATES a new node — allocator REUSES address 0x100!
      New node at 0x100 contains val=99.
  2e. enqueue() links new node in — head is some other node now.
      Crucially, head ptr currently points to address 0x200, and
      the CAS Thread 1 is waiting to perform is:  head: 0x100 → 0x200.

  ** Thread 1 RESUMES **

  1b. CAS(&head, 0x100, 0x200):
      Current head IS 0x100 (the REUSED node with val=99) ← ABA!
      CAS SUCCEEDS even though the structure has completely changed.
      Thread 1 has corrupted the queue: it set head to 0x200, which is
      a stale/freed node, or points into the middle of a completely
      different list structure.
```

### 3.5 Tagged Pointers Fix ABA

```
Instead of storing a bare pointer, store a (pointer, tag) pair.
The tag is an integer incremented on every CAS — each logical use of
a pointer has a unique tag even if the address is reused.

Representation on 64-bit system (16-byte aligned nodes):
  tagged_ptr = (node_ptr << 16) | tag     (tag in low 16 bits)
  OR use a struct { node_t *ptr; uint64_t tag; } with 128-bit CAS (CMPXCHG16B)

SAME TIMELINE with tagged pointers:
  Initially: head = (0x100, tag=0)

  Thread 1 loads: expected = (0x100, tag=0), next = (0x200, tag=0)
    Plans CAS: head (0x100, tag=0) → (0x200, tag=1)

  ** Thread 1 SUSPENDED **

  Thread 2:
    dequeue: CAS head (0x100, tag=0) → (0x200, tag=1)  ✓
    dequeue: CAS head (0x200, tag=1) → ... further changes
    0x100 freed, reallocated as new node with val=99
    New node: address 0x100 — BUT its tag is NEW: (0x100, tag=5) for example

  ** Thread 1 RESUMES **

  Thread 1 attempts: CAS head (0x100, tag=0) → (0x200, tag=1)
    Current head = (0x100, tag=5)   ← tag MISMATCH
    CAS FAILS.  Thread 1 retries with fresh snapshot.  SAFE!
```

### 3.6 State-evolution: linked list with tail pointer through 2-CAS enqueue

```
Step 0 — initial single-element queue [42]:
   ┌──┐    ┌──────┐
   │ S│───►│ 42   │──►NULL
   └──┘    └──────┘
    ▲          ▲
   head      tail              tag(head)=10  tag(tail)=15

Step 1 — Producer P1 starts enqueue(99). Snapshots last=tail, next=NULL.

           CAS1: last->next: (NULL,15) → (new,16)
   ┌──┐    ┌──────┐    ┌──────┐
   │ S│───►│ 42   │───►│ 99   │──►NULL          ◀ link in
   └──┘    └──────┘    └──────┘
    ▲          ▲                                tag(tail) STILL = 15
   head      tail (lagging!)                    (CAS2 not yet done)

Step 2 — CAS2: tail: (last,15) → (new,16).

   ┌──┐    ┌──────┐    ┌──────┐
   │ S│───►│ 42   │───►│ 99   │──►NULL
   └──┘    └──────┘    └──────┘
    ▲                      ▲
   head                  tail   ◀ now consistent
                                tag(tail) = 16

Step 3 — Producer P2 enqueues 'X'. Sees consistent state, repeats:
           snapshot tail=node99, next=NULL → CAS1 → CAS2.

   ┌──┐    ┌──────┐    ┌──────┐    ┌──────┐
   │ S│───►│ 42   │───►│ 99   │───►│  X   │──►NULL
   └──┘    └──────┘    └──────┘    └──────┘
    ▲                                  ▲
   head                              tail
```

### 3.7 ABA scenario with counter tags

```
Initial:  head = (sentinel_S @ 0x100, tag=0)
          [S@0x100] → [A@0x200] → NULL

Thread T1 starts dequeue:
  Snapshot:  h = (0x100, tag=0)
             next = (A@0x200, tag=0)
  Plans CAS: head: (0x100, tag=0) → (0x200, tag=1)
  *** Thread T1 PREEMPTED before CAS executes ***

Thread T2 runs:
  T2 dequeue: CAS head (0x100,0) → (0x200,1)   removes S, retires 0x100
  T2 dequeue: CAS head (0x200,1) → ... node A also retired
  Allocator REUSES address 0x100 for a new node N (val=99) on enqueue.
  Now: head = (B@0x300, tag=2)   ... 0x100 is LIVE again as 'N' inside list

  At this exact moment, what does (0x100, ?) look like?
   - Old tag for 0x100 was 0 (when it was sentinel S).
   - New tag for 0x100 is, say, 5 (after multiple CAS rounds).

Thread T1 RESUMES:
  Attempts CAS: expected=(0x100, tag=0) vs actual=(0x100, tag=5)
                               or actual=(0x300, tag=2)
  TAG MISMATCH ⇒ CAS FAILS.   ✓ ABA defeated.

Without tag (raw pointer CAS): T1 would have seen 0x100 == 0x100,
CAS would succeed, head set to a stale freed pointer 0x200 → CORRUPTION.

Storage layout (16-byte tagged_ptr):
  ┌─────────────────────┬─────────────────────┐
  │ pointer (8 bytes)   │ tag    (8 bytes)    │
  └─────────────────────┴─────────────────────┘
   CMPXCHG16B (x86) / CASP (ARM64) atomically swaps both halves.
```

### 3.8 Step-by-step trace table — three concurrent enqueues

```
Three producers P1, P2, P3 simultaneously enqueue 'A','B','C' to empty queue.
"State" column shows linked list and (head→tag, tail→tag) after each step.

┌─────┬──────┬───────────────────────────────┬────────────────────────────┐
│Step │ Who  │ Op                            │ Resulting state            │
├─────┼──────┼───────────────────────────────┼────────────────────────────┤
│  0  │ —    │ init                          │ [S]→NULL, h=(S,0) t=(S,0) │
│  1  │ P1   │ snap last=S, next=NULL        │ unchanged                  │
│  2  │ P1   │ CAS1: S->next NULL→nA  ✓      │ [S]→[A]→NULL, t=(S,0)     │
│  3  │ P2   │ snap last=S, next=nA  (lag!)  │ unchanged                  │
│  4  │ P2   │ HELP: tail S→nA  ✓            │ [S]→[A]→NULL, t=(nA,1)    │
│  5  │ P1   │ CAS2: tail S→nA  FAIL (tag)   │ unchanged (P2 already did) │
│  6  │ P2   │ retry; snap last=nA next=NULL │ unchanged                  │
│  7  │ P2   │ CAS1: nA->next NULL→nB  ✓     │ [S]→[A]→[B]→NULL          │
│  8  │ P2   │ CAS2: tail nA→nB  ✓           │ t=(nB,2)                   │
│  9  │ P3   │ snap last=nB, next=NULL       │ consistent state           │
│ 10  │ P3   │ CAS1: nB->next NULL→nC  ✓     │ [S]→[A]→[B]→[C]→NULL      │
│ 11  │ P3   │ CAS2: tail nB→nC  ✓           │ t=(nC,3)                   │
└─────┴──────┴───────────────────────────────┴────────────────────────────┘

All 3 enqueues succeed; lock-free progress preserved despite P1 stall.
```

### 3.9 2-producer race timeline showing CAS contention and helper logic

```
TIME ──────────────────────────────────────────────────────────────►

Producer A                          Producer B                     Notes
──────────                          ──────────                     ─────
load tail = (T,15)
load T->next = NULL                 load tail = (T,15)
                                    load T->next = NULL            both see
                                                                   consistent

CAS1: T->next NULL→nA               CAS1: T->next NULL→nB          RACE!
   ✓ wins                              ✗ fails (T->next now = nA)

                                    retry:
                                    load tail = (T,15)             B sees
                                    load T->next = nA              "lag"!

(suspended after CAS1)              HELP: CAS tail (T,15)→(nA,16)
                                       ✓ advances tail

                                    retry: load tail=(nA,16)
                                    load nA->next = NULL
                                    CAS1: nA->next NULL→nB  ✓
                                    CAS2: tail (nA,16)→(nB,17) ✓

(resumes)
CAS2: tail (T,15)→(nA,16)
   ✗ fails (already (nB,17))
   no retry needed — A's enqueue
   already complete; B helped publish.

Final state:  [S]→[nA]→[nB]→NULL    head=(S,?), tail=(nB,17)

Lessons:
  1. CAS1 collisions: only one producer succeeds per slot; loser retries.
  2. CAS2 may fail benignly — that means another thread (consumer or
     helper) already advanced tail.  No retry of CAS2 is required.
  3. The helping path is what gives MS queue its lock-freedom guarantee.
```



```
NODE STRUCTURE
──────────────────────────────────────────────────────────
  node {
      value        : int
      next         : _Atomic tagged_ptr   → (node*, uint64_t tag)
  }

  queue {
      head : _Atomic tagged_ptr    (points to sentinel)
      tail : _Atomic tagged_ptr    (points to last node)
  }

ENQUEUE(val):
──────────────────────────────────────────────────────────
  1. Allocate new_node; new_node->val = val; new_node->next = (NULL, 0)
  2. LOOP forever:
     a. load last      = tail  (snapshot: last.ptr, last.tag)
     b. load next      = last.ptr->next
     c. IF tail != current tail: RETRY (another thread updated tail)
     d. IF next.ptr == NULL:
            // Queue is consistent — try to link in new node
            IF CAS(&last.ptr->next, (NULL, next.tag),
                                    (new_node, next.tag+1)):
                // Phase 1 succeeded: tail may still lag, try Phase 2
                CAS(&tail, (last.ptr, last.tag),
                           (new_node, last.tag+1))   // best effort
                RETURN
     e. ELSE:
            // Tail is lagging — help advance it
            CAS(&tail, (last.ptr, last.tag),
                       (next.ptr, last.tag+1))
            // Then RETRY the whole loop

DEQUEUE(val*):
──────────────────────────────────────────────────────────
  1. LOOP forever:
     a. load h    = head   (h.ptr = sentinel)
     b. load t    = tail
     c. load next = h.ptr->next
     d. IF head != current head: RETRY
     e. IF h.ptr == t.ptr:        // head and tail at same node
            IF next.ptr == NULL: return EMPTY
            // Tail is lagging — help
            CAS(&tail, (t.ptr, t.tag), (next.ptr, t.tag+1))
     f. ELSE:
            // next is the real front element; read its value
            *val = next.ptr->val
            IF CAS(&head, (h.ptr, h.tag), (next.ptr, h.tag+1)):
                // Success: h.ptr (old sentinel) is now free
                free(h.ptr)   // ← DANGER: hazard pointer needed here!
                RETURN true
```

---

## 5. Annotated Solution

### C Implementation

```c
/*
 * ms_queue.c — Michael-Scott Lock-Free MPMC Queue
 *
 * Uses 128-bit tagged pointers (struct { node_t *ptr; uint64_t tag; })
 * with GCC's __atomic_compare_exchange for double-word CAS (CMPXCHG16B
 * on x86-64, CASP on ARM64).
 *
 * NOTE: This is a didactic implementation. Production use requires
 * a proper hazard-pointer or epoch-based reclamation scheme before
 * calling free() on dequeued nodes.
 *
 * Compile: gcc -std=c11 -O2 -Wall -pthread -mcx16 ms_queue.c -o ms_queue
 */

#include <stdint.h>
#include <stdbool.h>
#include <stdlib.h>
#include <stddef.h>
#include <string.h>
#include <stdatomic.h>

typedef int32_t value_t;

/* ── node ────────────────────────────────────────────────────────────────── */
typedef struct node_s node_t;

/*
 * tagged_ptr: a (pointer, tag) pair stored atomically.
 * On x86-64 with -mcx16, a 16-byte struct can be CAS'd atomically
 * using the CMPXCHG16B instruction (requires 16-byte alignment).
 */
typedef struct {
    node_t  *ptr;
    uint64_t tag;     /* monotonically increasing; prevents ABA            */
} __attribute__((aligned(16))) tagged_ptr_t;

struct node_s {
    value_t         val;
    /* next must be 16-byte aligned for double-word CAS */
    _Alignas(16) tagged_ptr_t next;
};

/* ── queue ───────────────────────────────────────────────────────────────── */
typedef struct {
    /* Separate cache lines to avoid producer/consumer false-sharing.       */
    _Alignas(64) tagged_ptr_t head;
    _Alignas(64) tagged_ptr_t tail;
} ms_queue_t;

/* ── 128-bit CAS helper ──────────────────────────────────────────────────── */
/*
 * Returns true if *dest was equal to expected and was swapped with desired.
 * Uses GCC __atomic builtins for 16-byte compare-exchange.
 */
static inline bool tagged_ptr_cas(volatile tagged_ptr_t *dest,
                                  tagged_ptr_t           expected,
                                  tagged_ptr_t           desired)
{
    return __atomic_compare_exchange(
        (tagged_ptr_t *)dest,
        &expected,
        &desired,
        false,                      /* strong CAS (no spurious failure)     */
        __ATOMIC_SEQ_CST,
        __ATOMIC_SEQ_CST);
}

static inline tagged_ptr_t tagged_ptr_load(volatile tagged_ptr_t *src)
{
    tagged_ptr_t result;
    __atomic_load(src, &result, __ATOMIC_SEQ_CST);
    return result;
}

/* ── initialise ──────────────────────────────────────────────────────────── */
void ms_queue_init(ms_queue_t *q)
{
    /* Allocate the sentinel node.  Sentinel has no meaningful value.       */
    node_t *sentinel = (node_t *)aligned_alloc(16, sizeof(node_t));
    sentinel->val      = 0;
    sentinel->next.ptr = NULL;
    sentinel->next.tag = 0;

    /*
     * Both head and tail start pointing to the sentinel.
     * The queue is empty when head.ptr == tail.ptr.
     */
    q->head.ptr = sentinel;
    q->head.tag = 0;
    q->tail.ptr = sentinel;
    q->tail.tag = 0;

    /* Full memory barrier: initialisation visible to all threads.          */
    atomic_thread_fence(memory_order_seq_cst);
}

/* ── enqueue ─────────────────────────────────────────────────────────────── */
void ms_enqueue(ms_queue_t *q, value_t val)
{
    /*
     * Allocate a new node.  Its next pointer is (NULL, 0).
     * We will swing the current last node's next pointer to this node
     * (Phase 1), then advance q->tail (Phase 2).
     */
    node_t *new_node = (node_t *)aligned_alloc(16, sizeof(node_t));
    new_node->val      = val;
    new_node->next.ptr = NULL;
    new_node->next.tag = 0;

    tagged_ptr_t last, next;

    for (;;) {
        /*
         * Step 1: Snapshot tail.
         * We save last.tag to detect whether another thread has already
         * moved tail since our snapshot (consistency check in step 3).
         */
        last = tagged_ptr_load(&q->tail);
        next = tagged_ptr_load(&last.ptr->next);

        /*
         * Step 2: Consistency check.
         * If tail moved since we loaded it, restart — our snapshot is stale.
         */
        tagged_ptr_t current_tail = tagged_ptr_load(&q->tail);
        if (current_tail.ptr != last.ptr || current_tail.tag != last.tag)
            continue;

        if (next.ptr == NULL) {
            /*
             * Queue is consistent: last.ptr is truly the last node
             * (its next is NULL).  Attempt Phase 1: link in new_node.
             *
             * CAS: last.ptr->next: (NULL, next.tag) → (new_node, next.tag+1)
             *
             * If two threads race here, exactly one CAS wins. The loser
             * retries from the top of the loop.
             */
            tagged_ptr_t desired1 = { new_node, next.tag + 1 };
            tagged_ptr_t expected1 = { NULL, next.tag };
            if (tagged_ptr_cas(&last.ptr->next, expected1, desired1)) {
                /*
                 * Phase 1 succeeded: new_node is now reachable via
                 * last.ptr->next. Attempt Phase 2: advance q->tail.
                 *
                 * This CAS may fail if another thread (consumer doing
                 * "helping" or another producer) already advanced tail.
                 * That is fine — the queue is consistent either way.
                 * We do NOT retry Phase 2: the failing CAS means tail
                 * is already past last.ptr, which is exactly what we want.
                 */
                tagged_ptr_t desired2  = { new_node,   last.tag + 1 };
                tagged_ptr_t expected2 = { last.ptr,   last.tag };
                tagged_ptr_cas(&q->tail, expected2, desired2);
                return;  /* enqueue complete */
            }
            /* Phase 1 CAS failed: another producer raced us. Retry. */

        } else {
            /*
             * Tail is lagging: tail->next is non-NULL, meaning some other
             * producer completed Phase 1 but was preempted before Phase 2.
             * HELP them by advancing tail.  This ensures the queue makes
             * progress regardless of thread scheduling.
             */
            tagged_ptr_t desired_help  = { next.ptr,  last.tag + 1 };
            tagged_ptr_t expected_help = { last.ptr,  last.tag };
            tagged_ptr_cas(&q->tail, expected_help, desired_help);
            /* Retry our own enqueue from scratch. */
        }
    }
}

/* ── dequeue ─────────────────────────────────────────────────────────────── */
bool ms_dequeue(ms_queue_t *q, value_t *out_val)
{
    tagged_ptr_t h, t, next;

    for (;;) {
        /*
         * Snapshot head, tail, and head->next.
         * The sentinel is at head.ptr.
         * The first real element (if any) is at head.ptr->next.ptr.
         */
        h    = tagged_ptr_load(&q->head);
        t    = tagged_ptr_load(&q->tail);
        next = tagged_ptr_load(&h.ptr->next);

        /*
         * Consistency check: if head changed since we loaded it, retry.
         */
        tagged_ptr_t current_head = tagged_ptr_load(&q->head);
        if (current_head.ptr != h.ptr || current_head.tag != h.tag)
            continue;

        if (h.ptr == t.ptr) {
            /*
             * Head and tail point to the same node.
             */
            if (next.ptr == NULL) {
                return false;  /* Queue is truly empty. */
            }
            /*
             * Tail is lagging: a producer finished Phase 1 but not Phase 2.
             * Help advance tail before we retry.
             */
            tagged_ptr_t desired_help  = { next.ptr,  t.tag + 1 };
            tagged_ptr_t expected_help = { t.ptr,     t.tag };
            tagged_ptr_cas(&q->tail, expected_help, desired_help);

        } else {
            /*
             * next.ptr is the first real element.
             * Read its value BEFORE the CAS — after the CAS, another
             * thread may free next.ptr (it becomes the new sentinel).
             *
             * HAZARD POINTER NOTE: In a correct implementation, we must
             * protect next.ptr with a hazard pointer before reading
             * next->val, to prevent a concurrent free between our load
             * and our CAS.  See the hazard pointer explanation below.
             */
            *out_val = next.ptr->val;

            /*
             * CAS head from (h.ptr, h.tag) to (next.ptr, h.tag+1).
             * This makes next.ptr the new sentinel (the old value holder
             * becomes the sentinel, and the old sentinel is retired).
             */
            tagged_ptr_t desired_deq  = { next.ptr, h.tag + 1 };
            tagged_ptr_t expected_deq = { h.ptr,    h.tag };
            if (tagged_ptr_cas(&q->head, expected_deq, desired_deq)) {
                /*
                 * Dequeue succeeded.  h.ptr (old sentinel) is now safe
                 * to reclaim — but ONLY after all hazard pointers that
                 * might reference it are cleared.
                 *
                 * For simplicity here we just free it; production code
                 * defers to hp_retire() / epoch_retire().
                 */
                free(h.ptr);
                return true;
            }
            /* CAS failed: another consumer dequeued first. Retry. */
        }
    }
}
```

### Python Implementation

```python
"""
ms_queue.py — Michael-Scott Lock-Free MPMC Queue (educational simulation).

Python references are pointer-safe (GC prevents use-after-free), so we
can study the logical CAS structure without hazard pointers.  threading.Lock
is NOT used — we simulate CAS with compare_and_swap() using a global GIL
(the actual Python GIL makes individual attribute updates atomic here,
but this code illustrates the intent explicitly).
"""

import threading
from dataclasses import dataclass, field
from typing import Any, Optional


@dataclass
class Node:
    """A singly-linked node for the MS queue."""
    val:  Any  = None
    next: Optional['Node'] = None


class MSQueue:
    """
    Michael-Scott lock-free MPMC queue (Python simulation).

    In Python we use a threading.Lock only to simulate the atomicity of
    each CAS operation — the lock is per-CAS, not a coarse-grained queue lock.
    This mimics hardware CAS semantics for educational purposes.
    """

    def __init__(self):
        sentinel     = Node()
        self._head   = sentinel   # always the dummy sentinel
        self._tail   = sentinel   # starts at sentinel
        self._cas_lock = threading.Lock()   # simulates hardware CAS atomicity

    def _cas(self, obj: object, attr: str, expected, desired) -> bool:
        """
        Simulate a hardware CAS on obj.attr.
        Returns True if obj.attr == expected and swaps it to desired.
        """
        with self._cas_lock:
            if getattr(obj, attr) is expected:
                setattr(obj, attr, desired)
                return True
            return False

    def enqueue(self, val: Any) -> None:
        """
        Append val to the tail of the queue.

        Two-phase protocol:
          Phase 1: CAS last->next from None to new_node.
          Phase 2: CAS tail from last to new_node.
        If tail is lagging (last->next != None), help advance it first.
        """
        new_node = Node(val=val)

        while True:
            last = self._tail          # snapshot tail
            next_node = last.next      # snapshot last->next

            if last is not self._tail:
                continue               # tail moved; retry snapshot

            if next_node is None:
                # Queue is consistent — attempt Phase 1
                if self._cas(last, 'next', None, new_node):
                    # Phase 1 done; attempt Phase 2 (best-effort)
                    self._cas(self, '_tail', last, new_node)
                    return
                # Phase 1 failed: another producer won; retry
            else:
                # Tail is lagging — help advance it
                self._cas(self, '_tail', last, next_node)
                # Retry our enqueue from scratch

    def dequeue(self) -> Optional[Any]:
        """
        Remove and return the front element, or None if empty.

        The sentinel is at self._head; the first real element is at
        self._head.next. We CAS head to head.next (the old head/sentinel
        becomes garbage; the old first element becomes the new sentinel).
        """
        while True:
            h    = self._head
            t    = self._tail
            next_node = h.next    # first real element (or None)

            if h is not self._head:
                continue          # head moved; retry

            if h is t:
                if next_node is None:
                    return None   # queue is empty
                # Tail is lagging — help
                self._cas(self, '_tail', t, next_node)

            else:
                # next_node is the first real element
                val = next_node.val
                if self._cas(self, '_head', h, next_node):
                    # In C we would: hp_retire(h)  (hazard pointer reclaim)
                    # In Python, GC handles h automatically.
                    return val
                # CAS failed: another consumer won; retry

    def is_empty(self) -> bool:
        """Best-effort empty check (not linearizable without full CAS)."""
        return self._head.next is None

    def __repr__(self):
        items = []
        cur = self._head.next   # skip sentinel
        while cur is not None:
            items.append(repr(cur.val))
            cur = cur.next
        return f"MSQueue([{', '.join(items)}])"


# ── driver ────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    q = MSQueue()

    print("--- Sequential enqueue/dequeue ---")
    for v in [10, 20, 30]:
        q.enqueue(v)
        print(f"enqueue({v}) -> {q}")

    print(f"dequeue() -> {q.dequeue()}, queue: {q}")
    print(f"dequeue() -> {q.dequeue()}, queue: {q}")

    print("\n--- Empty dequeue ---")
    q2 = MSQueue()
    print(f"dequeue() on empty -> {q2.dequeue()!r} (expected None)")

    print("\n--- Concurrent enqueue/dequeue ---")
    import threading

    q3 = MSQueue()
    results = []

    def producer(start, count):
        for i in range(start, start + count):
            q3.enqueue(i)

    def consumer(count):
        found = []
        attempts = 0
        while len(found) < count and attempts < count * 100:
            v = q3.dequeue()
            if v is not None:
                found.append(v)
            attempts += 1
        results.extend(found)

    t1 = threading.Thread(target=producer,  args=(0,  5))
    t2 = threading.Thread(target=producer,  args=(10, 5))
    t3 = threading.Thread(target=consumer,  args=(10,))
    t1.start(); t2.start(); t3.start()
    t1.join();  t2.join();  t3.join()
    print(f"Consumed {len(results)} items: {sorted(results)}")
```

---

## 6. Dry Run

### Concurrent Enqueue by Two Producers

```
Initial: [S]→NULL    head=S, tail=S

Producer P1 enqueues(42), Producer P2 enqueues(99) — they race.

──────── RACE CASE A: P1 wins Phase 1 ────────────────────────

P1: last=S, next=NULL
    CAS(S->next, NULL→node42)  ← WINS
    CAS(tail, S→node42)        ← succeeds (optional)
P2: last=S, next=NULL (stale snapshot)
    CAS(S->next, NULL→node99)  ← FAILS (S->next is now node42, not NULL)
    P2 retries:
      last=node42, next=NULL
      CAS(node42->next, NULL→node99)  ← WINS
      CAS(tail, node42→node99)

Result: [S]→[42]→[99]→NULL   tail=node99  ✓

──────── RACE CASE B: tail lag + helping ──────────────────────

P1: last=S, next=NULL
    CAS(S->next, NULL→node42)  ← WINS
    *** PREEMPTED before Phase 2 ***

State: [S]→[42]→NULL   but tail still = S  ← lagging!

P2: last=S, next=node42  (next != NULL → lagging detected)
    HELPS: CAS(tail, S→node42)   ← advances tail on P1's behalf
    P2 retries:
      last=node42, next=NULL
      CAS(node42->next, NULL→node99)  ← WINS
      CAS(tail, node42→node99)

P1 resumes:
    Phase 2: CAS(tail, S→node42)  ← FAILS (tail is already node99)
    That's fine — enqueue is already complete.

Result: [S]→[42]→[99]→NULL   tail=node99  ✓
```

### Concurrent Dequeue — ABA Prevented by Tag

```
State: [S]→[A]→[B]→NULL   head=(S,tag=0)  tail=(B,tag=2)

Consumer C1 snapshots:
  h=(S,tag=0), next=(A,_)
  Plans CAS: head (S,tag=0) → (A,tag=1)
  *** SUSPENDED ***

Consumer C2 runs:
  dequeue: CAS head (S,tag=0)→(A,tag=1)  → returns A.val
    head=(A,tag=1), S is retired
  dequeue: CAS head (A,tag=1)→(B,tag=2)  → returns B.val
    head=(B,tag=2), A is retired

Allocator re-uses address of S for new node N (via enqueue(X)):
  enqueue: [B]→[N]→NULL  tail=(N,tag=4)
  head=(B,tag=2), tag of head has changed.

C1 resumes:
  CAS head: expected=(S,tag=0) vs current=(B,tag=2)
  Pointer address *might* match if B was also freed and reused at S's address.
  BUT tag=0 vs tag=2 → MISMATCH → CAS FAILS.
  C1 retries with a fresh snapshot. SAFE!
```

---

## 7. Complexity Analysis

### Mini-Example: minimal 2-element enqueue/dequeue (no contention)

```
init:    head=(S,0)  tail=(S,0)   list: [S]→NULL

enqueue(7):
  snap last=(S,0), next=(NULL,0)
  CAS1:  S->next: (NULL,0) → (n7, 1)         ✓
  CAS2:  tail:    (S,0)    → (n7, 1)         ✓
  list: [S]→[7]→NULL,  head=(S,0)  tail=(n7,1)

enqueue(11):
  snap last=(n7,1), next=(NULL,1)
  CAS1:  n7->next: (NULL,1) → (n11, 2)       ✓
  CAS2:  tail:     (n7,1)   → (n11, 2)       ✓
  list: [S]→[7]→[11]→NULL,  tail=(n11,2)

dequeue() → 7:
  snap h=(S,0), t=(n11,2), next=(n7,1)
  h.ptr ≠ t.ptr → real path
  read val = 7
  CAS:  head: (S,0) → (n7, 1)                ✓
  retire S (hazard-pointer-safe free).
  list: [n7-as-sentinel]→[11]→NULL

dequeue() → 11:
  snap h=(n7,1), t=(n11,2), next=(n11,2)
  read val = 11
  CAS:  head: (n7,1) → (n11, 2)              ✓
  retire n7.
  list: [n11-as-sentinel]→NULL                EMPTY again

dequeue() → None:
  h.ptr == t.ptr  AND  next == NULL → return false (EMPTY)
```

### Edge Case: enqueue racing with dequeue at single-element queue

```
State: [S]→[42]→NULL    head=(S,5)  tail=(n42,7)

Producer P attempts enqueue(99):
  snap last=(n42,7), next=(NULL, ?)
  CAS1: n42->next NULL→(n99,?)

  Meanwhile Consumer C dequeues:
    snap h=(S,5), t=(n42,7), next=(n42,?)
    h.ptr ≠ t.ptr → real path
    read val = 42
    CAS head: (S,5) → (n42, 6)   ✓
    Retires S.

  Now n42 is the new sentinel.

  P's CAS1 (n42->next NULL→n99) — does it still succeed?
    n42 was retired? NO — n42 became the new sentinel; only S was retired.
    n42->next was NULL when P snapshotted.
    P's CAS1 succeeds: n42->next = n99.
    P's CAS2: tail (n42,7) → (n99, 8) ✓

  Final list: [n42-sentinel]→[99]→NULL   head=(n42,6)  tail=(n99,8)
              42 was returned to C; 99 is the only live value.
              Queue depth: 1. ✓ Correct.

The KEY safety property: a node that was the front element becomes the
NEW sentinel on dequeue (it is NOT freed). Only the OLD sentinel is
retired. This means dequeue-while-enqueue does not free a node the
producer is mid-CAS on.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Tagged-pointer ABA defense is necessary in C only   │
│ because the allocator can recycle addresses; in     │
│ GC-managed languages (Java/Go) the GC effectively   │
│ acts as the tag because nodes are not freed while   │
│ any thread holds a reference.                       │
└─────────────────────────────────────────────────────┘

### Comparison: MS queue vs Lock vs Vyukov vs Treiber

```
┌──────────────────┬──────────┬────────┬────────┬──────────┬────────────┐
│ Implementation   │ Order    │ Bound. │ Sync   │ Memory   │ Use case   │
│                  │          │        │ prims  │ reclaim. │            │
├──────────────────┼──────────┼────────┼────────┼──────────┼────────────┤
│ Michael-Scott    │ FIFO     │ unbnd. │ 2× CAS │ hazard   │ Java CLQ,  │
│ MPMC linked list │          │        │ + help │ pointers │ Go chans   │
│                  │          │        │        │ or epoch │            │
├──────────────────┼──────────┼────────┼────────┼──────────┼────────────┤
│ Lock-protected   │ FIFO     │ either │ mutex  │ trivial  │ Simple,    │
│ (mutex+condvar)  │          │        │ + cv   │ (free in │ debuggable │
│                  │          │        │        │ critical │ contended  │
│                  │          │        │        │ section) │ rare       │
├──────────────────┼──────────┼────────┼────────┼──────────┼────────────┤
│ Vyukov bounded   │ FIFO     │ FIXED  │ FAA on │ none     │ Folly      │
│ MPMC array       │          │ pwr-2  │ idx +  │ (slots   │ MPMCQueue, │
│                  │          │        │ slot   │ reused)  │ Disruptor  │
│                  │          │        │ seq CAS│          │            │
├──────────────────┼──────────┼────────┼────────┼──────────┼────────────┤
│ Treiber stack    │ LIFO     │ unbnd. │ 1× CAS │ hazard   │ Object     │
│ (linked list)    │          │        │ on top │ pointers │ pool, undo │
│                  │          │        │        │          │ buffers    │
└──────────────────┴──────────┴────────┴────────┴──────────┴────────────┘

Selection rules:
  • Need FIFO and unbounded?           → Michael-Scott (with HP/EBR).
  • Need FIFO and bounded?              → Vyukov MPMC (cache-friendly).
  • LIFO acceptable?                    → Treiber stack (smallest code).
  • Contention is rare?                  → Lock+condvar (simplest+correct).
  • Single-producer, single-consumer?   → SPSC kfifo (Q34, no CAS).
```



```
┌───────────────────────────────────────────────────────────────────────────┐
│  Operation    │ Time (no contention) │ Time (k threads)  │ Space          │
├───────────────────────────────────────────────────────────────────────────┤
│  enqueue      │ O(1) amortised       │ O(k) worst case   │ O(1) per call  │
│               │ (2 CAS ops)          │ (all retry)       │ + 1 node alloc │
├───────────────────────────────────────────────────────────────────────────┤
│  dequeue      │ O(1) amortised       │ O(k) worst case   │ O(1) per call  │
│               │ (1-2 CAS ops)        │ (all retry)       │                │
├───────────────────────────────────────────────────────────────────────────┤
│  is_empty     │ O(1)                 │ O(1)              │ O(1)           │
│  (snapshot)   │                      │                   │                │
├───────────────────────────────────────────────────────────────────────────┤
│  Memory       │ --                   │ O(N)              │ N nodes        │
│  (queue of N) │                      │                   │ + sentinel     │
└───────────────────────────────────────────────────────────────────────────┘
```

### MS Queue vs Spinlock Queue Under High Load

```
                MS QUEUE                    SPINLOCK QUEUE
               ──────────                  ──────────────────
No contention  2-3 CAS ops (fast)          Lock + store + unlock (fast)

Low contention CAS retry once or twice     1-2 spin rounds, then acquires

High contention LOCK-FREE progress:        BLOCKING:
(k >> cores)   at least 1 thread makes     all k threads spin; memory
               progress each round.         bandwidth explodes (MESI ping-pong).
               Others retry, but NO thread  One thread holds lock → others
               is permanently blocked.      burn CPU doing nothing useful.
               CPU utilisation is          CPU utilisation is 100% wasted.
               productive (retrying work).

Tail latency   Low (no convoy effect).     High: a preempted lock-holder
                                           blocks ALL other threads for the
                                           duration of its preemption.

Throughput     Scales with hardware.       Degrades as k grows beyond
               Helping mechanic means      the number of cores; lock
               lagging threads are         becomes a serialisation point.
               assisted by others.

Starvation     Theoretically possible      No starvation (FIFO mutexes),
               (a thread may retry many    but convoys form under load.
               times); in practice rare
               under typical distributions.
```

### Why the Helping Mechanic Matters for Progress

```
WITHOUT helping (naive two-CAS design):
  If P1 completes Phase 1 and is preempted for 10ms,
  ALL subsequent enqueues by other threads spin forever
  because they always see tail->next != NULL and cannot
  safely link their new node until tail is corrected.
  This is a LIVENESS VIOLATION.

WITH helping (MS queue):
  Any thread that observes tail->next != NULL immediately
  advances tail for the lagging thread. The queue makes
  progress regardless of which thread does the work.
  This is a LOCK-FREE PROGRESS GUARANTEE.
```

---

## 8. Follow-up / Optimization

### Hazard Pointers in Depth

In a garbage-collected language (Java, Go), the GC ensures a node is not freed
while any thread holds a reference to it.  In C, we must implement this
manually.

```
HAZARD POINTER PROTOCOL:

Each thread has a fixed array of hazard pointer slots HP[thread_id][0..K-1].
Before dereferencing a shared pointer p:
  1. Store p into HP[this_thread][slot].
  2. Re-read the shared location to verify p is still the live pointer.
     If it changed, clear HP[this_thread][slot] and retry.
  3. Now safely dereference p.

When retiring a node (marking it for eventual free):
  1. Add the node to a per-thread retired list.
  2. Periodically scan: for each node in the retired list, check if any
     thread's HP slot contains that node's address.
  3. If no HP slot references the node → it is safe to free().
  4. Otherwise → defer: leave it in the retired list for the next scan.

Cost: O(T * K) scan per reclamation batch, where T = thread count,
      K = hazard pointers per thread (typically 2-3 for MS queue).

Why exactly 2 for MS dequeue?
  We need to protect h.ptr (old sentinel) and next.ptr simultaneously
  before CAS-ing head, because another thread might free one while we
  dereference the other.
```

### Epoch-Based Reclamation (EBR) — Alternative to Hazard Pointers

```
EPOCH SCHEME (3-epoch variant, used in Folly and crossbeam-rs):

  Global epoch E (0, 1, or 2), bumped periodically.
  Each thread has a local epoch e_t and an "active" flag.

  On entering a critical section (read-side):
    e_t = E; active = true;

  On retiring a node:
    Add node to per-epoch retired list retired[E].

  On exiting a critical section:
    active = false;

  To advance the epoch and reclaim:
    If all active threads have e_t == E:
      E = (E + 1) % 3
      free() everything in retired[(E + 1) % 3]  (two epochs old → safe)

Advantage over hazard pointers: zero overhead in the critical path
  (no per-dereference HP write).
Disadvantage: nodes can be delayed up to 2 full epoch cycles before
  reclamation — memory usage can spike if epochs advance slowly.
```

### Dmitry Vyukov's MPMC Bounded Queue (Alternative for Fixed Capacity)

When you know the maximum queue depth, a bounded array-based MPMC queue
achieves better cache behaviour than the MS linked-list queue:

```
Each slot has a sequence number. The producer claims a slot via
fetch-and-add on the tail counter, then writes data and publishes via
a store to the slot's sequence number. The consumer uses the same
fetch-and-add on head. No ABA, no hazard pointers, no dynamic allocation.

Used in: Folly MPMCQueue, Java ArrayBlockingQueue (with lock),
         Disruptor (ring buffer, single-writer variant).
```

---

## 9. Connection to Production Code

**Meta Folly `folly/MPMCQueue.h`:**
Folly's `MPMCQueue` uses a bounded array-based variant (Vyukov-style) for
fixed-capacity cases and falls back to the MS queue pattern for unbounded
use.  The tagged-pointer trick is implemented via `std::atomic<TaggedPtr>`
where `TaggedPtr` packs a 48-bit pointer and 16-bit tag into a 64-bit word
(exploiting x86-64's 48-bit virtual address space).

**Go runtime channel:**
The Go runtime's channel implementation uses a variant of the MS queue for
the internal goroutine send/receive queue.  The garbage collector eliminates
the need for hazard pointers — `dequeue` simply removes the node and the GC
reclaims it when no goroutine references it.

**Java `ConcurrentLinkedQueue`:**
The Java standard library's `ConcurrentLinkedQueue` is a direct implementation
of the Michael-Scott paper.  It uses `AtomicReference` for head and tail,
and `compareAndSet` for CAS.  ABA is prevented by the GC (no pointer reuse).

**Qualcomm ADSP context:**
On a QDSP6 DSP with a single hardware thread per core, the full MPMC complexity
is rarely needed — the SPSC ring buffer (Q34) suffices for the producer/consumer
split between the ARM application processor and the DSP.  However, the helping
mechanic from the MS queue appears in the FastRPC completion queue, where
multiple DSP threads may complete RPC calls concurrently and need to enqueue
results back to the ARM side without a coarse lock that would block the
real-time sensor path.
