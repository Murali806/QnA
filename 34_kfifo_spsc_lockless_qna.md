# Q34: Lock-Free SPSC Ring Buffer (Linux kfifo Style)

**Difficulty:** Hard
**Topic:** Lock-free SPSC queue, memory barriers, ring buffer, power-of-2 indexing
**Source:** Linux `include/linux/kfifo.h`, `lib/kfifo.c` — `kfifo_put` / `kfifo_get`; Android audio HAL low-latency pipe

---

## 1. Problem Statement

Implement a **lock-free single-producer / single-consumer (SPSC) ring buffer**
modelled on the Linux `kfifo` design.

```
Constraints
───────────────────────────────────────────────────────────
• Capacity must be a power of 2.
• put(item)   → stores item, returns false if buffer is full.
• get(item*)  → removes item into *item, returns false if empty.
• size()      → current number of items stored.
• is_empty()  → true when size() == 0.
• is_full()   → true when size() == capacity.
• Exactly ONE goroutine / thread calls put() at any time (producer).
• Exactly ONE goroutine / thread calls get() at any time (consumer).
• No locks, no CAS — only load/store + memory barriers.
• head and tail are unsigned and NEVER wrap (monotonically increasing).
  Wrap-around is computed lazily via   index & (capacity - 1).
───────────────────────────────────────────────────────────
```

Answer the following four sub-questions:

**(a)** Why must `head` and `tail` be unsigned and monotonically increasing
        rather than wrapping at `capacity`?

**(b)** Where exactly must `smp_wmb()` (write memory barrier) and `smp_rmb()`
        (read memory barrier) be placed, and why?

**(c)** Why is the design safe for exactly 1 producer + 1 consumer without
        any locks?

**(d)** What breaks when you add a second producer?

---

## 2. Understanding the Problem

### Big-Picture Flow

```
        PRODUCER (single thread)            CONSUMER (single thread)
        ──────────────────────              ──────────────────────────
                │                                       │
                ▼                                       ▼
        ┌────────────────┐                      ┌────────────────┐
        │ load tail (own)│                      │ load head (own)│
        │ load head      │                      │ load tail      │
        │ (acquire)      │                      │ (acquire)      │
        └───────┬────────┘                      └────────┬───────┘
                ▼                                        ▼
        ┌────────────────┐                      ┌────────────────┐
        │ FULL?          │                      │ EMPTY?         │
        │ tail-head>=cap?│                      │ head==tail?    │
        └───────┬────────┘                      └────────┬───────┘
            yes │ no                                yes  │ no
       return    ▼                              return    ▼
       false   ┌──────────────┐                 false   ┌──────────────┐
               │ buf[tail&msk]│                         │ *item = buf[ │
               │   = item     │                         │   head&mask] │
               └──────┬───────┘                         └──────┬───────┘
                      ▼                                        ▼
               === smp_wmb() ===                       === smp_rmb() ===
                      │                                        │
                      ▼                                        ▼
               ┌──────────────┐                         ┌──────────────┐
               │ tail++       │                         │ head++       │
               │ (publish)    │                         │ (publish)    │
               └──────────────┘                         └──────────────┘

                  Two cache lines (head/tail) padded apart
                  to avoid false-sharing ping-pong
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Each side writes only its own index and reads the   │
│ other's; that asymmetry — combined with one fence — │
│ removes the need for any CAS or lock in the SPSC    │
│ case.                                               │
└─────────────────────────────────────────────────────┘

### The Ring Buffer Mental Model

A ring buffer is a fixed-size array used as a circular queue.  Two indices,
`head` (consumer side) and `tail` (producer side), chase each other around
the ring.  The buffer is empty when `head == tail`; full when
`tail - head == capacity`.

```
RING BUFFER — capacity = 8 (indices 0..7 in the physical array)

  Physical array:
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │ a  │ b  │ c  │ d  │    │    │    │    │
  └────┴────┴────┴────┴────┴────┴────┴────┘
    0    1    2    3    4    5    6    7

  head = 0  (next slot consumer will read)
  tail = 4  (next slot producer will write)
  size = tail - head = 4
  free = capacity - size = 4

  After get() — consumer reads slot 0, head advances to 1:
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │    │ b  │ c  │ d  │    │    │    │    │
  └────┴────┴────┴────┴────┴────┴────┴────┘
    ^consumed   ^tail
    head=1

  After put(e) — producer writes slot 4, tail advances to 5:
  ┌────┬────┬────┬────┬────┬────┬────┬────┐
  │    │ b  │ c  │ d  │ e  │    │    │    │
  └────┴────┴────┴────┴────┴────┴────┴────┘
                            ^tail(5)
```

### Why Power-of-2 Capacity?

To map a monotonically-increasing index into a physical array slot without
division, we use `& (capacity - 1)`, which is valid only when `capacity` is
a power of 2.

```
capacity = 8  →  mask = 7 = 0b0111

index=8  : 8  & 7 = 0   → wraps to slot 0
index=9  : 9  & 7 = 1   → wraps to slot 1
index=15 : 15 & 7 = 7   → slot 7
index=16 : 16 & 7 = 0   → wraps again

This is identical to index % capacity but compiles to a single AND
instruction — no integer division, no branch.
```

### Why Unsigned, Monotonically Increasing Indices?

The indices are never reset or masked to `[0, capacity)`.  Instead they grow
forever as unsigned 32-bit (or 64-bit) integers.  The correct physical slot
is always `index & (capacity - 1)`.

This gives two properties needed for correct lock-free operation:

1. **Correct `size()` at all times:**
   `size = tail - head` is always valid unsigned subtraction, even across the
   `UINT32_MAX → 0` roll-over, because unsigned wrap-around is defined in C.
   With signed indices you would get undefined behaviour at roll-over.

2. **No spurious "empty" / "full" glitch:**
   If head and tail were both reset to 0 when they matched, a race exists
   between the reset and the next read — a second reader could observe a
   temporarily wrong state.  Monotonic indices eliminate this entirely.

---

## 3. Visual Walkthrough

### 3.1 Normal put / get sequence (capacity = 4)

```
Initial state:  head=0, tail=0  (empty)
  Slots:  [ _ ][ _ ][ _ ][ _ ]
            0    1    2    3

put('A'):  write buf[tail & 3] = buf[0] = 'A', then tail++ → tail=1
  Slots:  [ A ][ _ ][ _ ][ _ ]
  head=0, tail=1, size=1

put('B'):  write buf[1] = 'B', tail++ → tail=2
  Slots:  [ A ][ B ][ _ ][ _ ]
  head=0, tail=2, size=2

put('C'), put('D'):  tail → 4
  Slots:  [ A ][ B ][ C ][ D ]
  head=0, tail=4, size=4  ← FULL (tail - head == capacity)

put('E'):  4 - 0 == 4 == capacity → FULL, return false

get():  read buf[head & 3] = buf[0] = 'A', head++ → head=1
  Slots:  [ A ][ B ][ C ][ D ]   (slot 0 logically free)
  head=1, tail=4, size=3

put('E'):  3 < 4, write buf[tail & 3] = buf[4 & 3] = buf[0] = 'E', tail=5
  Slots:  [ E ][ B ][ C ][ D ]
  head=1, tail=5, size=4
          ↑ slot 0 re-used — ring has wrapped!
```

### 3.4 State-evolution: head/tail advancing with barriers

```
capacity = 8, mask = 7. Time flows downward.

  t=0  ┌───┬───┬───┬───┬───┬───┬───┬───┐    head=0  tail=0
       │ . │ . │ . │ . │ . │ . │ . │ . │    EMPTY
       └───┴───┴───┴───┴───┴───┴───┴───┘
         ▲H,T

  put('A')    write buf[0]
              === smp_wmb() ===
              tail = 1

  t=1  ┌───┬───┬───┬───┬───┬───┬───┬───┐    head=0  tail=1
       │ A │ . │ . │ . │ . │ . │ . │ . │
       └───┴───┴───┴───┴───┴───┴───┴───┘
         ▲H  ▲T

  put('B'); put('C'); put('D')

  t=2  ┌───┬───┬───┬───┬───┬───┬───┬───┐    head=0  tail=4
       │ A │ B │ C │ D │ . │ . │ . │ . │    size=4
       └───┴───┴───┴───┴───┴───┴───┴───┘
         ▲H              ▲T

  get()   read buf[0]='A'
          === smp_rmb() ===
          head = 1

  t=3  ┌───┬───┬───┬───┬───┬───┬───┬───┐    head=1  tail=4
       │ x │ B │ C │ D │ . │ . │ . │ . │    size=3
       └───┴───┴───┴───┴───┴───┴───┴───┘
             ▲H           ▲T
            (slot 0 logically free,
             producer may overwrite next)

  put('E'); put('F'); put('G'); put('H'); put('I')

  t=4  ┌───┬───┬───┬───┬───┬───┬───┬───┐    head=1  tail=9
       │ I │ B │ C │ D │ E │ F │ G │ H │    size=8 = FULL
       └───┴───┴───┴───┴───┴───┴───┴───┘
         ▲T            (tail=9 → slot 9&7=1)
             ▲H        Wait... full means tail-head=8.
                       physical slot of tail = 9&7 = 1; same slot
                       as head — that is the "full" sentinel.

         Color legend:
           x = stale (reclaimed by consumer)
           A,B,...,H = live data
           . = uninitialised
```

### 3.5 Step-by-step trace table

```
Operations: put(A), put(B), get(), put(C), put(D), put(E), put(F)
            (capacity = 4, mask = 3)

┌─────┬──────────────┬──────┬──────┬──────────┬─────────────────────────┐
│Step │ Op           │ head │ tail │ buf      │ Notes                   │
├─────┼──────────────┼──────┼──────┼──────────┼─────────────────────────┤
│  0  │ init         │  0   │  0   │[. . . .] │ EMPTY                   │
│  1  │ put(A)       │  0   │  1   │[A . . .] │ wrote slot 0            │
│  2  │ put(B)       │  0   │  2   │[A B . .] │                         │
│  3  │ get() → A    │  1   │  2   │[x B . .] │ read slot 0             │
│  4  │ put(C)       │  1   │  3   │[x B C .] │                         │
│  5  │ put(D)       │  1   │  4   │[x B C D] │                         │
│  6  │ put(E)       │  1   │  5   │[E B C D] │ wrote slot 4&3=0 (wrap) │
│  7  │ put(F) FAIL  │  1   │  5   │[E B C D] │ size=4=cap → FULL       │
└─────┴──────────────┴──────┴──────┴──────────┴─────────────────────────┘
```

### 3.6 Two-thread interleaved timeline showing barrier ordering

```
PRODUCER THREAD                          CONSUMER THREAD          TIME
─────────────────────                    ──────────────────────   ────
load tail = 5                                                       │
load head = 3 (acquire)                                             ▼
  [free = cap - (5-3) = 6, OK]
                                         load head = 3
                                         load tail = 5 (acquire)
                                           [size = 5-3 = 2, OK]
buf[5 & 7] = 'X'
                                         *item = buf[3 & 7]
                                         (reads OLD slot value 'D')
=== smp_wmb() ===                        === smp_rmb() ===
                                         head = 4   (publish: slot 3 free)
tail = 6   (publish: 'X' in slot 5)

         t1                                       t2
         │ producer publishes 'X'                 │ consumer freed slot 3
         │ in slot 5                              │
         └──── visible to consumer ──────────────►│
                  via release/acquire on tail     │ on next iteration
                                                  │

NEXT iteration:
load tail = 6                            load head = 4
load head = 4 (acquire ─ sees update)    load tail = 6 (acquire ─ sees 'X')
  [size = 6-4 = 2]                         [size = 2]
buf[6 & 7] = 'Y'                         *item = buf[4 & 7] = 'E'
=== smp_wmb() ===                        === smp_rmb() ===
tail = 7                                 head = 5

Barrier rule (illustrated):
  The data write to buf[5] HAPPENS-BEFORE  the tail store of 6.
  The tail load (acquire) of 6 HAPPENS-BEFORE  the data read of buf[5].
  Transitively: data write → release → acquire → data read  (correct order).

  Without smp_wmb on producer side:
    On ARMv8 the CPU may reorder STORE buf[5] AFTER STORE tail=6.
    Consumer sees tail=6, reads buf[5] → gets garbage/old value. BUG!
```

### 3.7 Barrier Placement Diagram

This is the critical diagram for interview correctness.

```
  PRODUCER THREAD                     CONSUMER THREAD
  ─────────────────────               ──────────────────────────

  [1] load tail (local)               [1] load head (local)
  [2] check: tail-head < cap?         [2] check: tail-head > 0?
      (load head — READS CONSUMER'S       (load tail — READS PRODUCER'S
       index; OK: consumer only            index; OK: producer only
       moves head forward, never           moves tail forward, never
       backward → stale read is safe)      backward → stale read is safe)
  [3] WRITE data into buf[tail & mask]
                                      [3] READ data from buf[head & mask]
       ┌── smp_wmb() ──┐                   ┌── smp_rmb() ──┐
       │  STORE-STORE  │                   │  LOAD-LOAD    │
       │  barrier here │                   │  barrier here │
       └───────────────┘                   └───────────────┘
  [4] STORE tail++ (publish)          [4] STORE head++ (publish)

  Rule: the data write (step 3) MUST be                          
  globally visible BEFORE the tail       Rule: the data read (step 3) MUST
  update (step 4). If tail is updated    complete BEFORE head is updated
  first, the consumer could see the      (step 4). On x86 this is free
  new tail and read uninitialised data.  (TSO), but ARM/Power need rmb.
```

Why NOT wrap the whole operation in a barrier?

```
  WRONG (over-fenced):
    smp_wmb()
    buf[tail & mask] = item;    ← barrier before write is useless here
    tail++;
    smp_wmb()

  CORRECT (Linux kfifo style):
    buf[tail & mask] = item;    ← [1] write data first
    smp_wmb();                  ← [2] ensure [1] is visible before [3]
    tail++;                     ← [3] publish the new tail
```

The barrier is a one-way fence: it guarantees ordering relative to the one
preceding store and the one following store.  Wrapping the entire operation
wastes CPU pipeline stalls before the data write, where no ordering is needed.

### 3.3 What Breaks With Two Producers

```
  PRODUCER 1                          PRODUCER 2
  ──────────────────────              ──────────────────────
  load tail = 10 (local copy)         load tail = 10 (local copy)
  check: 10 - head < cap? YES         check: 10 - head < cap? YES
  buf[10 & mask] = 'X'                buf[10 & mask] = 'Y'  ← COLLISION!
  smp_wmb()                           smp_wmb()
  tail++ (tail = 11)                  tail++ (tail = 11 — lost update!)

  Both producers computed the SAME tail slot.
  'X' and 'Y' race on buf[10 & mask] — one is lost.
  tail ends up at 11 instead of 12 — slot 11 is never written.
  Consumer reads a slot that was never produced.
```

Two producers need an atomic fetch-and-increment (or CAS loop) on tail to
claim an exclusive slot before writing.  The SPSC invariant is what allows the
plain store + barrier to be sufficient.

---

## 4. Approach & Algorithm

```
STRUCTURE
─────────────────────────────────────────────────────────
  spsc_queue {
      item_t  buf[CAPACITY]      // power-of-2 sized array
      unsigned _Atomic head      // consumer advances; producer reads
      unsigned _Atomic tail      // producer advances; consumer reads
      unsigned mask              // = CAPACITY - 1
  }

PUT(item):
─────────────────────────────────────────────────────────
  1. t  = atomic_load_explicit(tail, relaxed)   // own index — no sync needed
  2. h  = atomic_load_explicit(head, acquire)   // must see consumer's progress
  3. IF t - h >= CAPACITY: return false (FULL)
  4. buf[t & mask] = item                       // write data into slot
  5. atomic_thread_fence(release)               // smp_wmb: data before index
  6. atomic_store_explicit(tail, t+1, relaxed)  // publish; fence already issued
  7. return true

GET(item*):
─────────────────────────────────────────────────────────
  1. h  = atomic_load_explicit(head, relaxed)   // own index
  2. t  = atomic_load_explicit(tail, acquire)   // must see producer's data+index
  3. IF h == t: return false (EMPTY)
  4. *item = buf[h & mask]                      // read data
  5. atomic_thread_fence(release)               // smp_rmb: data read before head++
  6. atomic_store_explicit(head, h+1, relaxed)  // consume
  7. return true
```

The `acquire` load on the other side's index synchronises with the `release`
fence/store on that side, establishing the happens-before chain:
`data write → tail store → (acquire) tail load → data read`.

---

## 5. Annotated Solution

### C Implementation

```c
/*
 * spsc_queue.c — Lock-free Single-Producer Single-Consumer ring buffer
 *
 * Modelled on Linux kfifo (lib/kfifo.c, include/linux/kfifo.h).
 * Uses C11 _Atomic with explicit memory-order annotations.
 *
 * Compile: gcc -std=c11 -O2 -Wall -pthread spsc_queue.c -o spsc_queue
 */

#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdatomic.h>
#include <assert.h>
#include <string.h>   /* memcpy for bulk variant */

/* ── configuration ──────────────────────────────────────────────────────── */
#define SPSC_CAPACITY  16U          /* MUST be a power of 2                  */
#define SPSC_MASK      (SPSC_CAPACITY - 1U)

typedef int32_t item_t;             /* payload type; swap for any POD type   */

/* ── data structure ─────────────────────────────────────────────────────── */
typedef struct {
    item_t           buf[SPSC_CAPACITY]; /* circular storage                 */
    /*
     * head and tail are placed on separate cache lines to avoid false-sharing.
     * Producer writes tail; consumer writes head. If they share a cache line,
     * every write by either side invalidates the other's cache entry.
     */
    _Atomic unsigned head;          /* consumer advances; producer reads     */
    char             _pad[64 - sizeof(_Atomic unsigned)]; /* cache line pad  */
    _Atomic unsigned tail;          /* producer advances; consumer reads     */
} spsc_queue_t;

/* ── initialise ─────────────────────────────────────────────────────────── */
static inline void spsc_init(spsc_queue_t *q)
{
    /* Both start at 0; because they are unsigned monotonic the first full
     * revolution will silently wrap — that is intentional and correct.       */
    atomic_init(&q->head, 0U);
    atomic_init(&q->tail, 0U);
}

/* ── size helpers ───────────────────────────────────────────────────────── */
static inline unsigned spsc_size(const spsc_queue_t *q)
{
    /*
     * We load both with memory_order_relaxed: this is a diagnostic helper,
     * not a synchronisation point. The caller should not rely on the value
     * being precise across threads — it is a snapshot.
     */
    unsigned t = atomic_load_explicit(&q->tail, memory_order_relaxed);
    unsigned h = atomic_load_explicit(&q->head, memory_order_relaxed);
    return t - h;   /* unsigned subtraction wraps correctly at UINT_MAX → 0  */
}

static inline bool spsc_is_empty(const spsc_queue_t *q)
{
    return spsc_size(q) == 0U;
}

static inline bool spsc_is_full(const spsc_queue_t *q)
{
    return spsc_size(q) >= SPSC_CAPACITY;
}

/* ── put (producer side only) ───────────────────────────────────────────── */
bool spsc_put(spsc_queue_t *q, item_t item)
{
    /*
     * Step 1: read our own tail with relaxed ordering.
     * Only the producer ever writes tail, so no synchronisation is needed
     * to obtain a current value — it IS current for us.
     */
    unsigned t = atomic_load_explicit(&q->tail, memory_order_relaxed);

    /*
     * Step 2: read the consumer's head with ACQUIRE ordering.
     * This creates a happens-before edge: any stores the consumer performed
     * before it updated head (i.e., the previous get()'s data read) are
     * visible to us after this acquire load. We need to see the consumer's
     * progress to know how many slots are free.
     *
     * Using acquire here (not relaxed) also prevents the compiler from
     * hoisting the buf[] write (step 3) above this check.
     */
    unsigned h = atomic_load_explicit(&q->head, memory_order_acquire);

    /* Full check: t - h is the current occupancy; unsigned subtraction
     * is safe even when t has wrapped relative to h.                        */
    if (t - h >= SPSC_CAPACITY) {
        return false;   /* buffer is full */
    }

    /*
     * Step 3: write the data into the slot.
     * The slot index is t & SPSC_MASK — this is the power-of-2 wrap trick.
     * No atomic needed here: the producer owns this slot exclusively because
     * the consumer can only reach slot (t & mask) when head advances past it,
     * which cannot happen until we publish the new tail in step 5.
     */
    q->buf[t & SPSC_MASK] = item;

    /*
     * Step 4: WRITE MEMORY BARRIER (smp_wmb in Linux terminology).
     *
     * This fence ensures that the store to buf[] in step 3 is globally
     * visible (ordered) BEFORE the store to tail in step 5.
     *
     * Without this barrier, a weakly-ordered CPU (ARM, POWER) may reorder
     * the tail store ahead of the data store. The consumer would then see
     * the new tail, attempt to read from the slot, and get uninitialised or
     * stale data.
     *
     * memory_order_release on the tail store (step 5) achieves the same
     * effect in C11 — this explicit fence + relaxed store is equivalent.
     */
    atomic_thread_fence(memory_order_release);

    /*
     * Step 5: publish the new tail.
     * Now that the fence guarantees data visibility, we advance tail by one.
     * The consumer can now legally read slot (t & mask).
     *
     * Relaxed is safe here because the fence in step 4 already provides the
     * required ordering; we do not need an additional release on the store.
     */
    atomic_store_explicit(&q->tail, t + 1U, memory_order_relaxed);

    return true;
}

/* ── get (consumer side only) ───────────────────────────────────────────── */
bool spsc_get(spsc_queue_t *q, item_t *item)
{
    /*
     * Mirror image of put().
     * Head is our own index — read with relaxed.
     * Tail was written by the producer — read with ACQUIRE so that we see
     * the producer's data store that was completed before the tail update.
     */
    unsigned h = atomic_load_explicit(&q->head, memory_order_relaxed);
    unsigned t = atomic_load_explicit(&q->tail, memory_order_acquire);

    if (h == t) {
        return false;   /* buffer is empty */
    }

    /*
     * Read the data from the slot.
     * The acquire load of tail above synchronises with the release fence in
     * put(), guaranteeing the buf[] write is visible before we read it here.
     */
    *item = q->buf[h & SPSC_MASK];

    /*
     * READ MEMORY BARRIER (smp_rmb): ensure the data load above completes
     * before we publish the advanced head below.
     *
     * On x86 (Total Store Order) this is a no-op at hardware level, but the
     * compiler barrier it implies prevents the store to head from being
     * reordered above the load of buf[] at the compiler level.
     *
     * On ARM / POWER this generates a real hardware fence.
     */
    atomic_thread_fence(memory_order_release);

    /* Publish: consumer has consumed slot h, advance head by 1. */
    atomic_store_explicit(&q->head, h + 1U, memory_order_relaxed);

    return true;
}
```

### Python Implementation

```python
"""
spsc_queue.py — Lock-free SPSC ring buffer (educational simulation).

Python's GIL makes a true lock-free implementation unnecessary, but this
code faithfully mirrors the C memory-ordering logic for study purposes.
threading.Event is NOT used — accesses are explicitly ordered via Python's
memory model (which is sequentially consistent under the GIL).
"""

import threading


class SPSCQueue:
    """
    Single-Producer Single-Consumer lock-free ring buffer.

    capacity must be a power of 2. Internally, head and tail are
    monotonically increasing unsigned integers; they never wrap to 0.
    The physical slot index is computed as   index & (capacity - 1).
    """

    def __init__(self, capacity: int):
        assert capacity > 0 and (capacity & (capacity - 1)) == 0, \
            "capacity must be a power of 2"
        self._capacity = capacity
        self._mask     = capacity - 1
        self._buf      = [None] * capacity

        # In real lock-free code these would be _Atomic unsigned.
        # Here they are plain ints; the GIL provides the necessary ordering.
        self._head = 0   # consumer's index
        self._tail = 0   # producer's index

    # ── put (producer) ────────────────────────────────────────────────────
    def put(self, item) -> bool:
        """
        Store item into the buffer.  Returns False if full.

        Ordering contract (mirrors C smp_wmb placement):
          1. Load tail (own index, relaxed).
          2. Load head (acquire — see consumer's progress).
          3. Write buf[tail & mask].
          4. RELEASE fence (smp_wmb).
          5. Store tail++ (publish new slot to consumer).
        """
        t = self._tail                    # step 1: own index, no sync needed
        h = self._head                    # step 2: acquire consumer's progress
        if t - h >= self._capacity:
            return False                  # buffer full
        self._buf[t & self._mask] = item  # step 3: write data
        # step 4: smp_wmb — Python GIL ensures store ordering implicitly
        self._tail = t + 1                # step 5: publish
        return True

    # ── get (consumer) ────────────────────────────────────────────────────
    def get(self):
        """
        Remove and return the oldest item.  Returns None if empty.

        Ordering contract (mirrors C smp_rmb placement):
          1. Load head (own index, relaxed).
          2. Load tail (acquire — see producer's data+index).
          3. Read buf[head & mask].
          4. RELEASE fence (smp_rmb).
          5. Store head++ (publish slot as free to producer).
        """
        h = self._head                    # step 1
        t = self._tail                    # step 2: acquire producer's progress
        if h == t:
            return None                   # buffer empty
        item = self._buf[h & self._mask]  # step 3: read data
        # step 4: smp_rmb — implicit under GIL
        self._head = h + 1               # step 5: publish
        return item

    # ── helpers ───────────────────────────────────────────────────────────
    def size(self) -> int:
        """Snapshot of current occupancy (not thread-safe as a decision)."""
        return self._tail - self._head

    def is_empty(self) -> bool:
        return self.size() == 0

    def is_full(self) -> bool:
        return self.size() >= self._capacity

    def __repr__(self):
        return (f"SPSCQueue(cap={self._capacity}, "
                f"head={self._head}, tail={self._tail}, "
                f"size={self.size()})")


# ── driver ────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    q = SPSCQueue(capacity=4)

    print("--- Sequential put/get test ---")
    for v in range(1, 6):
        ok = q.put(v)
        print(f"put({v}) -> {'OK' if ok else 'FULL'} | {q}")

    while not q.is_empty():
        print(f"get() -> {q.get()} | {q}")

    print("\n--- Full / empty boundary test ---")
    q2 = SPSCQueue(capacity=2)
    q2.put(10); q2.put(20)
    print(f"put(10), put(20): {q2}")
    print(f"put(30) -> {'OK' if q2.put(30) else 'FULL (expected)'}")
    print(f"get() -> {q2.get()}")
    print(f"get() -> {q2.get()}")
    print(f"get() on empty -> {q2.get()!r} (expected None)")
```

---

## 6. Dry Run

### Trace: capacity = 4, sequence put(A), put(B), get(), put(C), put(D), put(E)

```
State notation: head=H tail=T  buf=[s0, s1, s2, s3]
mask = 3 (capacity - 1)

Initial: H=0 T=0  buf=[_, _, _, _]

─── put('A') ─────────────────────────────────────────────────
  t = 0, h = 0
  t - h = 0 < 4  → not full
  buf[0 & 3] = buf[0] = 'A'
  smp_wmb()
  tail = 1
  Result: H=0 T=1  buf=[A, _, _, _]  size=1

─── put('B') ─────────────────────────────────────────────────
  t = 1, h = 0
  1 - 0 = 1 < 4  → not full
  buf[1 & 3] = buf[1] = 'B'
  smp_wmb(); tail = 2
  Result: H=0 T=2  buf=[A, B, _, _]  size=2

─── get() ────────────────────────────────────────────────────
  h = 0, t = 2
  h != t  → not empty
  item = buf[0 & 3] = buf[0] = 'A'
  smp_rmb(); head = 1
  Return: 'A'    H=1 T=2  buf=[A, B, _, _]  size=1
                            ^logically free

─── put('C') ─────────────────────────────────────────────────
  t = 2, h = 1
  2 - 1 = 1 < 4  → not full
  buf[2 & 3] = buf[2] = 'C'
  smp_wmb(); tail = 3
  Result: H=1 T=3  buf=[A, B, C, _]  size=2

─── put('D') ─────────────────────────────────────────────────
  t = 3, h = 1
  3 - 1 = 2 < 4  → not full
  buf[3 & 3] = buf[3] = 'D'
  smp_wmb(); tail = 4
  Result: H=1 T=4  buf=[A, B, C, D]  size=3

─── put('E') ─────────────────────────────────────────────────
  t = 4, h = 1
  4 - 1 = 3 < 4  → not full
  buf[4 & 3] = buf[0] = 'E'   ← slot 0 REUSED (ring wrapped!)
  smp_wmb(); tail = 5
  Result: H=1 T=5  buf=[E, B, C, D]  size=4  FULL

─── put('F') — overflow attempt ──────────────────────────────
  t = 5, h = 1
  5 - 1 = 4 == capacity  → FULL → return false

─── Two get() calls ───────────────────────────────────────────
  get(): h=1, buf[1 & 3]=buf[1]='B', head=2 → return 'B'
  get(): h=2, buf[2 & 3]=buf[2]='C', head=3 → return 'C'

Final: H=3 T=5  buf=[E, B, C, D]  size=2
       head=3 → next read: buf[3]='D'
       tail=5 → next write: buf[5 & 3]=buf[1]
```

### Index Arithmetic at UINT32 Wrap-Around

```
Suppose after a very long run: tail = 0xFFFFFFFF, head = 0xFFFFFFFD
  size = tail - head = 0xFFFFFFFF - 0xFFFFFFFD = 2 (correct, unsigned arith)

put(X): tail = 0xFFFFFFFF
  buf[0xFFFFFFFF & mask] = buf[mask]  (valid slot)
  tail++ → tail = 0x00000000  (wraps to 0 — unsigned)

put(Y): tail = 0x00000000
  size = 0x00000000 - 0xFFFFFFFD = 3  (unsigned: 0 - big = small positive)
  → correct, no special case needed!
```

---

## 7. Complexity Analysis

### Mini-Example: capacity=2 minimal SPSC

```
The smallest non-degenerate SPSC ring: capacity = 2, mask = 1.

State after each op:
  init:        head=0 tail=0    [. .]    EMPTY
  put(A):      head=0 tail=1    [A .]    size=1
  put(B):      head=0 tail=2    [A B]    size=2 = cap → FULL
  put(C):      head=0 tail=2    [A B]    REJECTED (full)
  get() → A:   head=1 tail=2    [x B]    size=1
  put(C):      head=1 tail=3    [C B]    wrote slot 3&1 = 1
  get() → B:   head=2 tail=3    [C x]    note slot 1 logically B,
                                          but physically holds B then C
  Wait — we wrote 'C' to slot 1 above (3&1=1), overwriting 'B'?
  No! head was 1 when we did put(C), so:
    free = 2 - (3-1) = 0?  Actually 3-1=2 so size=2, FULL!
    So put(C) at this point would be REJECTED.

  Re-trace correctly:
  init:           h=0 t=0  [. .]
  put(A):         h=0 t=1  [A .]
  get()→A:        h=1 t=1  [x .]   EMPTY again
  put(B):  3&1=1  h=1 t=2  [x B]   wrote slot 1
  put(C):  size=1 head=1 → free=1 → OK → wrote slot 2&1=0
                 h=1 t=3  [C B]
  get()→B: read buf[1&1=1]='B'   h=2 t=3  [C .]
  get()→C: read buf[2&1=0]='C'   h=3 t=3  [. .]  EMPTY
```

### Edge Case: distinguishing FULL from EMPTY via the full counter

```
The classic ring-buffer pitfall: head == tail is ambiguous between
EMPTY and FULL when indices are masked into [0, capacity).

KFIFO SOLUTION: head and tail are MONOTONIC, never masked at storage.
  - EMPTY:  tail - head == 0
  - FULL :  tail - head == capacity
  - SIZE :  tail - head    (always exact, even after wrap)

Wrap-safe arithmetic example:
  Suppose capacity = 8, head = 0xFFFFFFFB, tail = 0xFFFFFFFD
    size = tail - head = 2 (unsigned subtraction, wraps correctly)

  Producer publishes 6 more items: tail = 0xFFFFFFFD + 6 = 0x00000003
                                                   (unsigned wrap to small)
    size = 0x00000003 - 0xFFFFFFFB = 8 (unsigned: 3 - (-5) = 8)
                                       FULL — correctly detected!

  Without monotonic indices (mask-on-store):
    head = 3, tail = 3 → AMBIGUOUS.  Need extra "full" flag bit OR
    keep one slot unused (sacrifice 1 capacity slot).

KFIFO trades the +1 bit of arithmetic range for slot-perfect capacity
and zero ambiguity.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Monotonic unsigned indices + mask-on-access (not    │
│ mask-on-store) gives exact size() at every moment   │
│ without ambiguity, enabling lock-free correctness.  │
└─────────────────────────────────────────────────────┘

### Comparison: SPSC vs lockless MPMC vs lock-protected

```
┌────────────────────┬──────────┬──────────┬──────────┬──────────────────┐
│ Queue type         │ Producers│ Consumers│ Sync prim│ Use case         │
├────────────────────┼──────────┼──────────┼──────────┼──────────────────┤
│ kfifo SPSC         │   1      │   1      │ smp_wmb  │ AP↔DSP audio,    │
│ (this Q)           │          │          │ smp_rmb  │ kernel logger,   │
│                    │          │          │ (no CAS) │ trace ring       │
├────────────────────┼──────────┼──────────┼──────────┼──────────────────┤
│ Vyukov bounded     │   N      │   N      │ FAA on   │ Folly MPMCQueue, │
│ MPMC (per-slot     │          │          │ head/tail│ Disruptor, fixed │
│ sequence numbers)  │          │          │ + slot   │ capacity workers │
│                    │          │          │ seq CAS  │                  │
├────────────────────┼──────────┼──────────┼──────────┼──────────────────┤
│ Michael-Scott MPMC │   N      │   N      │ Two CAS  │ Unbounded queue  │
│ (linked list, Q35) │          │          │ + helping│ (Java CLQ, Go    │
│                    │          │          │ + hazard │  channels)       │
│                    │          │          │ pointers │                  │
├────────────────────┼──────────┼──────────┼──────────┼──────────────────┤
│ Lock-protected     │   N      │   N      │ pthread  │ Simple, contended│
│ (mutex + cond_var) │          │          │ mutex    │ paths; convoy if │
│                    │          │          │          │ k > cores        │
├────────────────────┼──────────┼──────────┼──────────┼──────────────────┤
│ Treiber stack      │   N      │   N      │ One CAS  │ LIFO buffer pool;│
│ (LIFO, not FIFO)   │          │          │ on top   │ object cache;    │
│                    │          │          │ pointer  │ ABA-prone        │
└────────────────────┴──────────┴──────────┴──────────┴──────────────────┘

Selection rule:
  • 1P-1C path → SPSC (simplest, fastest, no CAS).
  • Bounded N×N → Vyukov (cache-friendly, fixed capacity).
  • Unbounded N×N → Michael-Scott (with hazard pointers in C).
  • LIFO is acceptable → Treiber (smallest code).
  • Contention rare → Lock+cond_var (simplest; debuggable).
```



```
┌──────────────────────────────────────────────────────────────────────────┐
│  Operation   │ Time   │ Space     │ Notes                                 │
├──────────────────────────────────────────────────────────────────────────┤
│  put()       │ O(1)   │ O(1)      │ 2 loads, 1 store, 1 fence, 1 store   │
│              │        │           │ No loop, no CAS retry                 │
├──────────────────────────────────────────────────────────────────────────┤
│  get()       │ O(1)   │ O(1)      │ Same as put() from consumer side      │
├──────────────────────────────────────────────────────────────────────────┤
│  size()      │ O(1)   │ O(1)      │ One unsigned subtraction              │
├──────────────────────────────────────────────────────────────────────────┤
│  Throughput  │ --     │ --        │ Limited only by cache line ping-pong   │
│              │        │           │ between head and tail (false-sharing). │
│              │        │           │ Mitigated by cache-line padding.       │
├──────────────────────────────────────────────────────────────────────────┤
│  Contention  │ --     │ --        │ Zero — no CAS, no lock, no retry loop │
│              │        │           │ Producer and consumer are independent. │
├──────────────────────────────────────────────────────────────────────────┤
│  Memory      │ --     │ O(N)      │ N = capacity; N slots + 2 atomics     │
└──────────────────────────────────────────────────────────────────────────┘
```

### Memory-Order Cost on Common Architectures

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Architecture  │ smp_wmb() / release fence │ smp_rmb() / acquire load   │
├──────────────────────────────────────────────────────────────────────────┤
│  x86-64 (TSO)  │ compiler barrier only      │ free (all loads are        │
│                │ (SFENCE only for NT stores) │ acquire by default in TSO) │
├──────────────────────────────────────────────────────────────────────────┤
│  ARM64         │ DMB ISHST instruction       │ LDAR instruction or        │
│                │ (~1-5 cycles)               │ DMB ISH (~1-5 cycles)      │
├──────────────────────────────────────────────────────────────────────────┤
│  Hexagon DSP   │ barrier() intrinsic         │ barrier() intrinsic        │
│  (QDSP6)       │ (serialises pipeline)       │ (serialises pipeline)      │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Follow-up / Optimization

### Q: How do you handle bulk transfers (like `kfifo_in` / `kfifo_out`)?

Linux kfifo copies runs of items in two chunks: the contiguous portion up to
the physical end of the array, and the wrapped remainder at the beginning.

```
Bulk put (n items, capacity=8, head=5, tail=6, space=3):
  chunk1_len = min(n, capacity - (tail & mask)) = min(3, 8-6) = 2
  memcpy(&buf[6], src,              chunk1_len * sizeof(item))  → slots 6,7
  chunk2_len = n - chunk1_len = 1
  memcpy(&buf[0], src+chunk1_len,   chunk2_len * sizeof(item))  → slot 0
  smp_wmb()
  tail += n   → tail = 9

This is how kfifo_in() works in lib/kfifo.c.
```

### Q: What if you need MPMC (multiple producers AND consumers)?

You need per-slot sequence numbers (Dmitry Vyukov's MPMC bounded queue) or
the Michael-Scott unbounded queue (see Q35).  The SPSC barrier-only approach
does not extend to multiple producers — see section 3.3.

### Q: Android Audio HAL Usage

The Android `audio_utils/fifo` library uses this exact SPSC design for the
low-latency path between the AudioFlinger mixer thread (producer) and the HAL
output thread (consumer).  The ring buffer capacity is set to a power-of-2
number of audio frames, and the mask trick avoids any division in the hot path.

---

## 9. Connection to Production Code

**Linux kernel:** `include/linux/kfifo.h` and `lib/kfifo.c`

The `__kfifo_put` / `__kfifo_get` functions implement exactly this pattern.
`kfifo_in()` is the multi-element bulk variant using two `memcpy` calls around
the ring boundary.  The `kfifo_len_r()` helper is `tail - head` with the same
unsigned arithmetic.

The barrier placement in Linux (`smp_wmb()` between the copy and the index
update, `smp_rmb()` between the copy and the head update) is exactly what the
annotated solution above implements via `atomic_thread_fence(memory_order_release)`.

**Qualcomm ADSP / DSP queue** (`lib/kfifo.c` equivalent in QURT context):

The `dspqueue` ring buffer in `platform/fastrpc_dspqueue/` follows the same
SPSC discipline.  The `ALIGN_UP_TO_8` macro (see Q17) is applied to each
packet size before writing, so `tail` always advances in multiples of 8 bytes.
The barrier between the packet write and the tail store is provided by the
QURT memory barrier intrinsic, which maps to the Hexagon `barrier()` instruction.
