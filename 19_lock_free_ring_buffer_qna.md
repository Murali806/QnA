# Q19: Lock-Free Single-Producer Single-Consumer (SPSC) Ring Buffer

**Difficulty:** Medium
**Topic:** Concurrent Data Structures, Atomic Operations, Memory Ordering
**Source:** Audio DMA patterns in `avs/`, queue patterns in `platform/fastrpc_dspqueue/`

---

## 1. Problem Statement

Implement a **lock-free SPSC ring buffer** of fixed capacity `N` (must be a power of 2).

**Operations:**
- `push(item)` — producer writes one item; returns `false` if full
- `pop(item*)` — consumer reads one item; returns `false` if empty
- `full()` — returns `true` when `tail - head == N`
- `empty()` — returns `true` when `tail == head`
- `size()` — returns `tail - head`

**Constraints:**
- Exactly **one producer thread** and **one consumer thread** (SPSC)
- No mutex or spinlock allowed
- Both `head` and `tail` are **monotonically increasing** unsigned integers
- Wrap is done via `& (N - 1)` bitmask
- `N` must be a power of 2 (e.g., 4, 8, 16, 256, 1024)
- Capacity is always exactly `N` slots

**Why this matters in the DSP firmware:**
The `fastrpc_dspqueue` and audio DMA paths exchange PCM frames between the DSP hardware interrupt handler (producer) and a processing thread (consumer) without taking a lock, because taking a mutex in an ISR context is illegal.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
                 SPSC LOCK-FREE RING BUFFER
                 ----------------------------

   ┌────────────────────┐                ┌────────────────────┐
   │   PRODUCER (P)     │                │   CONSUMER (C)     │
   │ owns: tail         │                │ owns: head         │
   │ reads:  head       │                │ reads:  tail       │
   └────────┬───────────┘                └────────┬───────────┘
            │                                     │
            ▼                                     ▼
   ┌──────────────────────────────────────────────────────────┐
   │           SHARED storage  buf[N]  (N = power of 2)       │
   │                                                          │
   │  index → physical slot:   slot = index & (N-1)           │
   │                                                          │
   │  ┌────┬────┬────┬────┬────┬────┬────┬────┐              │
   │  │ s0 │ s1 │ s2 │ s3 │ s4 │ s5 │ s6 │ s7 │  N=8         │
   │  └────┴────┴────┴────┴────┴────┴────┴────┘              │
   │      ▲                          ▲                       │
   │      head & mask                tail & mask              │
   └──────────────────────────────────────────────────────────┘

   push():  if (tail-head)==N → full, else
              buf[tail&mask] = item
              ──[release]──▶ tail++       (publishes data + count)

   pop() :  if head==tail   → empty, else
              ──[acquire]──▶ load tail    (synchronizes-with release)
              item = buf[head&mask]
              ──[release]──▶ head++

   No locks, no CAS — single-writer-per-variable invariant.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Monotonic indices + power-of-2 mask let us encode   │
│ "count" and "slot" in one 32-bit number — and       │
│ unsigned subtraction stays correct across wrap.     │
└─────────────────────────────────────────────────────┘

### What is a Ring Buffer?

A ring buffer (circular buffer) is a fixed-size array that treats its storage as if the two ends are connected. Instead of shifting elements on removal, two index pointers walk forward, and when they reach the end of the array they wrap around to the beginning.

```
Linear view of storage (N=8):
 [0] [1] [2] [3] [4] [5] [6] [7]

Conceptual ring:
        [7] [0]
      [6]     [1]
      [5]     [2]
        [4] [3]
```

### Monotonically Increasing Indices

The key insight is that `head` and `tail` are **never reset to zero**. They count upward forever. The actual array slot is found by masking off the low bits:

```
actual_slot = index & (N - 1)
```

This means:
- `tail = 5` with `N = 4` maps to slot `5 & 3 = 1`
- `tail = 4097` with `N = 4096` maps to slot `4097 & 4095 = 1`
- The difference `tail - head` always gives the **number of items currently in the buffer**, regardless of how many times the indices have wrapped

### Why SPSC?

In a **single-producer, single-consumer** scenario:
- Only one thread ever writes `tail` (the producer)
- Only one thread ever reads/writes `head` (the consumer)
- The producer only reads `head` to check for fullness
- The consumer only reads `tail` to check for emptiness

This ownership split is what eliminates the need for mutual exclusion.

---

## 3. Visual Walkthrough

### Part A: Power-of-2 Capacity and the Bitmask

For any power of 2 `N`, the following identity holds:

```
x % N  ==  x & (N - 1)     [when N is a power of 2]
```

**Why?**  
In binary, `N = 2^k` looks like `1000...0` (k zeros).  
`N - 1` looks like `0111...1` (k ones).  
AND-ing with `N - 1` zeros out all bits above position k, which is exactly what modulo does.

```
N=4:  binary 0100
N-1:  binary 0011  <- the mask

index=6: 0110 & 0011 = 0010 = 2  (same as 6 % 4 = 2)
index=7: 0111 & 0011 = 0011 = 3  (same as 7 % 4 = 3)
index=8: 1000 & 0011 = 0000 = 0  (same as 8 % 4 = 0)
```

A bitwise AND takes **1 CPU cycle**. Integer division/modulo takes **20-80 cycles** on typical hardware. On a DSP running at hundreds of MHz handling thousands of audio frames per second, this matters.

### Part B: SPSC — No Mutex Required

**Memory ordering argument:**

The producer performs these steps in order:
1. Write `buf[tail & mask] = item`  (store data)
2. `atomic_store(&tail, tail + 1, release)`  (publish the new tail)

The consumer performs these steps in order:
1. `t = atomic_load(&tail, acquire)`  (observe producer's tail)
2. Read `*item = buf[head & mask]`  (read data)
3. `atomic_store(&head, head + 1, release)`  (publish the new head)

The `release` on the producer's `tail` store **synchronizes-with** the `acquire` on the consumer's `tail` load. This creates a happens-before relationship: the data write (step 1 of producer) is guaranteed to be visible before the consumer reads it (step 2 of consumer).

```
Producer (Thread P):           Consumer (Thread C):
  buf[tail & mask] = item        [waiting: tail == head]
  RELEASE store tail++     --->  ACQUIRE load tail
                                 item = buf[head & mask]
                                 RELEASE store head++
```

The `release/acquire` pair is a memory fence that prevents the CPU and compiler from reordering writes across the publication point.

**Why is no mutex needed?**
- `tail` has exactly one writer (P) and one reader (C)
- `head` has exactly one writer (C) and one reader (P)
- No two threads ever compete to update the same variable
- The data slots are never accessed simultaneously: P writes slot `tail & mask`, C reads slot `head & mask`, and these are always different when the buffer is neither empty nor full

### Part C: Wrap Diagram for N=4

```
N=4, mask=3
Physical array indices: 0, 1, 2, 3

State 0: tail=0, head=0
  buf: [ _ ][ _ ][ _ ][ _ ]
  index:  0    1    2    3
  Status: EMPTY (tail - head = 0)

push(A): buf[0 & 3] = buf[0] = A, tail = 1
  buf: [ A ][ _ ][ _ ][ _ ]
                head=0  tail=1

push(B): buf[1 & 3] = buf[1] = B, tail = 2
  buf: [ A ][ B ][ _ ][ _ ]
                head=0       tail=2

push(C): buf[2 & 3] = buf[2] = C, tail = 3
  buf: [ A ][ B ][ C ][ _ ]
                head=0            tail=3

push(D): buf[3 & 3] = buf[3] = D, tail = 4
  buf: [ A ][ B ][ C ][ D ]
                head=0                 tail=4

push(E): FULL CHECK: tail - head = 4 - 0 = 4 = N -> REJECTED

pop() -> A: *item = buf[0 & 3] = buf[0] = A, head = 1
  buf: [ A ][ B ][ C ][ D ]   (A is stale but harmless)
                     head=1        tail=4

pop() -> B: *item = buf[1 & 3] = buf[1] = B, head = 2
  buf: [ A ][ B ][ C ][ D ]
                          head=2   tail=4

push(E): FULL CHECK: tail - head = 4 - 2 = 2 < 4 -> OK
  buf[4 & 3] = buf[0] = E, tail = 5
  buf: [ E ][ B ][ C ][ D ]
            head=2        tail=5

push(F): buf[5 & 3] = buf[1] = F, tail = 6
  buf: [ E ][ F ][ C ][ D ]
                 head=2       tail=6

Final state: buf=[E,F,C,D], head=2, tail=6
  tail - head = 4 = N -> FULL

Logical read order (head to tail):
  buf[2 & 3] = buf[2] = C
  buf[3 & 3] = buf[3] = D
  buf[4 & 3] = buf[0] = E
  buf[5 & 3] = buf[1] = F
  -> C, D, E, F  (correct FIFO order)

Ring visualization:
         head=2                    tail=6
           |                         |
           v          (wraps mod 4)  v
  index:   0    1    2    3
  value:  [E]  [F]  [C]  [D]
                     ^
                     |
               next to pop (logical front)

  Arrow of logical contents:
  ... C -> D -> E -> F ...
      ^              ^
    head            tail
```

### Part E: State-evolution — head/tail monotonic indices with barriers

```
   N=4, mask=3.  Indices grow forever; physical slot = idx & 3.

   Producer view of its own tail:
     time ───────────────────────────────────────────────────────▶
     tail :  0 ─▶ 1 ─▶ 2 ─▶ 3 ─▶ 4 ─▶ 5 ─▶ 6 ─▶ 7 ─▶ 8 ─▶ 9
                  ▲release each step (publishes the slot write)

   Consumer view of its own head:
     time ─────────────────────────────────▶
     head :  0 ─────▶ 1 ─▶ 2 ─▶ 3 ─▶ 4 ─▶ 5
                  ▲release each step

   Combined occupancy = tail - head  (unsigned subtraction):
            0    1    2    3    4    3    3    3    3    4
                                ▲ FULL
                                     ▲ consumer started

   Mask wrap diagram (N=4):

      idx :  0   1   2   3   4   5   6   7   8   9   10  11
      mask=3
      slot:  0   1   2   3   0   1   2   3   0   1   2   3
              \___________/   \___________/   \___________/
                wrap 1            wrap 2          wrap 3

      Monotonic counter never resets; only the LOW 2 bits matter
      for slot selection.  Difference (tail-head) stays accurate
      because BOTH grow at the same rate around 2^32.

   Memory barrier placement on each operation:

      push:    buf[tail&mask] = x          ◀── plain store
               ──[release fence]──
               atomic_store(&tail, tail+1) ◀── publication

      pop:     atomic_load(&tail)          ◀── acquire load
               ──[acquire fence]──
               x = buf[head&mask]          ◀── plain load
               atomic_store(&head, head+1) ◀── publication
```

### Part D: ABA Problem — Why It Does Not Apply

The ABA problem occurs when:
1. Thread 1 reads value A from address X
2. Thread 2 changes X: A -> B -> A
3. Thread 1 does CAS(X, A, new) and succeeds — but the semantic state has changed

In our SPSC ring buffer:
- There is no CAS. Head and tail are updated by a single owner each.
- Even if slot 0 is reused (after wrap), the indices `head` and `tail` are strictly increasing. Slot 0 at `tail=4` is logically different from slot 0 at `tail=0`.
- The producer never looks at a slot's current value before writing — it always overwrites.
- No "compare" step that could be fooled by a value cycling back.

---

## 4. Approach & Algorithm

```
CONSTANTS:
  N     = capacity (power of 2)
  mask  = N - 1

STATE (shared, but each owned by one thread):
  buf[N]  = storage array
  head    = consumer index (owned by consumer)
  tail    = producer index (owned by producer)

push(item):
  if (tail - head) == N:   // full: use UNSIGNED subtraction
      return false
  buf[tail & mask] = item
  atomic_release_store(tail, tail + 1)
  return true

pop(item*):
  if tail == head:         // empty
      return false
  *item = buf[head & mask]
  atomic_release_store(head, head + 1)
  return true
```

**Key subtlety — unsigned arithmetic:**  
`tail` and `head` should be unsigned integers. When `tail` wraps around `UINT32_MAX` and `head` has not yet, the difference `(uint32_t)(tail - head)` still gives the correct count due to unsigned wraparound arithmetic. With `N` a power of 2 and values fitting in 32 bits, this works for `2^32 / N` complete cycles before any ambiguity.

---

## 5. Annotated Solution

### C Implementation

```c
#include <stdint.h>
#include <stdatomic.h>
#include <stdbool.h>

/* ---------------------------------------------------------------
 * SPSC Ring Buffer
 * N must be a power of 2.  head owned by consumer, tail by producer.
 * --------------------------------------------------------------- */

#define RING_CAPACITY 16            /* must be power of 2          */
#define RING_MASK     (RING_CAPACITY - 1)

typedef struct {
    int          buf[RING_CAPACITY]; /* storage; cacheline-align in prod */
    /* Pad to separate cachelines so head and tail don't false-share  */
    uint8_t      _pad[64 - sizeof(int) * RING_CAPACITY % 64];
    atomic_uint  head;               /* consumer's read index           */
    uint8_t      _pad2[60];          /* keep head and tail on different  */
    atomic_uint  tail;               /* producer's write index          */
} spsc_ring_t;

/* Initialize: both indices start at 0, empty */
static inline void spsc_init(spsc_ring_t *r)
{
    atomic_init(&r->head, 0);
    atomic_init(&r->tail, 0);
}

/* push: called ONLY by producer thread.
 * Returns true on success, false if full.
 */
static inline bool spsc_push(spsc_ring_t *r, int item)
{
    /* Load current tail — only we write it, so relaxed is fine.      */
    unsigned t = atomic_load_explicit(&r->tail, memory_order_relaxed);

    /* Load head with ACQUIRE so we see the consumer's latest update. */
    unsigned h = atomic_load_explicit(&r->head, memory_order_acquire);

    /* Full check: unsigned subtraction wraps correctly.              */
    if ((t - h) == RING_CAPACITY)
        return false;                /* buffer is full                */

    /* Write data BEFORE publishing new tail.                         */
    r->buf[t & RING_MASK] = item;

    /* RELEASE store: ensures buf write is visible before tail update.*/
    atomic_store_explicit(&r->tail, t + 1, memory_order_release);
    return true;
}

/* pop: called ONLY by consumer thread.
 * Returns true and fills *out on success; false if empty.
 */
static inline bool spsc_pop(spsc_ring_t *r, int *out)
{
    /* Load head — only we write it, relaxed is fine.                 */
    unsigned h = atomic_load_explicit(&r->head, memory_order_relaxed);

    /* Load tail with ACQUIRE to synchronize with producer's RELEASE. */
    unsigned t = atomic_load_explicit(&r->tail, memory_order_acquire);

    if (h == t)
        return false;                /* buffer is empty               */

    /* Read data — safe because producer already published new tail.  */
    *out = r->buf[h & RING_MASK];

    /* RELEASE store: consumer's head advance is visible to producer. */
    atomic_store_explicit(&r->head, h + 1, memory_order_release);
    return true;
}

/* Helper queries — each side reads its own index with relaxed.       */
static inline bool spsc_empty(spsc_ring_t *r)
{
    unsigned h = atomic_load_explicit(&r->head, memory_order_relaxed);
    unsigned t = atomic_load_explicit(&r->tail, memory_order_acquire);
    return h == t;
}

static inline bool spsc_full(spsc_ring_t *r)
{
    unsigned t = atomic_load_explicit(&r->tail, memory_order_relaxed);
    unsigned h = atomic_load_explicit(&r->head, memory_order_acquire);
    return (t - h) == RING_CAPACITY;
}

static inline unsigned spsc_size(spsc_ring_t *r)
{
    unsigned t = atomic_load_explicit(&r->tail, memory_order_acquire);
    unsigned h = atomic_load_explicit(&r->head, memory_order_acquire);
    return t - h;
}

/* ---------------------------------------------------------------
 * Example usage (single-threaded demo)
 * --------------------------------------------------------------- */
#include <stdio.h>
int main(void)
{
    spsc_ring_t ring;
    spsc_init(&ring);

    int val;
    for (int i = 0; i < 16; i++) spsc_push(&ring, i);
    printf("full: %d\n", spsc_full(&ring));   /* 1 */

    spsc_pop(&ring, &val); printf("popped: %d\n", val); /* 0 */
    spsc_pop(&ring, &val); printf("popped: %d\n", val); /* 1 */

    spsc_push(&ring, 100);   /* wraps: slot 0 gets 100 */
    spsc_push(&ring, 101);   /* slot 1 gets 101         */

    printf("size: %u\n", spsc_size(&ring));  /* 16 */
    return 0;
}
```

### Python Implementation

```python
import threading
import time
from typing import Optional, Any

class SPSCRingBuffer:
    """
    Lock-free SPSC ring buffer in Python.

    Python doesn't expose CPU-level atomics, but the GIL and Python's
    integer assignment atomicity give us equivalent single-assignment
    safety.  In CPython, reading/writing a reference is atomic under GIL.
    For true multi-core safety in Python, use ctypes + atomic or a C ext.
    This implementation is pedagogically correct and works under CPython.
    """

    def __init__(self, capacity: int):
        # Capacity must be power of 2
        assert capacity > 0 and (capacity & (capacity - 1)) == 0, \
            "capacity must be a power of 2"
        self._capacity = capacity
        self._mask = capacity - 1
        # Storage: pre-allocate list of Nones
        self._buf = [None] * capacity
        # Monotonically increasing indices.
        # In CPython, plain integer reads/writes are atomic under GIL.
        self._head = 0   # owned by consumer
        self._tail = 0   # owned by producer

    # -- Producer side ------------------------------------------------

    def push(self, item: Any) -> bool:
        """
        Called by producer only.
        Returns True on success, False if buffer is full.
        """
        tail = self._tail          # producer's local copy of its own index
        head = self._head          # read consumer's index (acquire semantics via GIL)

        # Full check: unsigned difference equals capacity
        if (tail - head) == self._capacity:
            return False           # buffer full

        # Write data into the slot BEFORE advancing tail
        self._buf[tail & self._mask] = item

        # Advance tail: this 'publication' is visible to consumer
        self._tail = tail + 1      # release semantics: data written before this
        return True

    # -- Consumer side ------------------------------------------------

    def pop(self) -> Optional[Any]:
        """
        Called by consumer only.
        Returns the item or None if buffer is empty.
        """
        head = self._head          # consumer's local copy of its own index
        tail = self._tail          # read producer's index (acquire semantics via GIL)

        if head == tail:
            return None            # buffer empty

        # Read data from the slot — safe because tail already advanced
        item = self._buf[head & self._mask]

        # Advance head: this tells producer a slot is now free
        self._head = head + 1      # release semantics
        return item

    # -- Query helpers -----------------------------------------------

    def is_empty(self) -> bool:
        return self._head == self._tail

    def is_full(self) -> bool:
        return (self._tail - self._head) == self._capacity

    def size(self) -> int:
        return self._tail - self._head

    def __repr__(self) -> str:
        h, t = self._head, self._tail
        items = [self._buf[(h + i) & self._mask] for i in range(t - h)]
        return (f"SPSCRingBuffer(cap={self._capacity}, "
                f"head={h}, tail={t}, items={items})")


# ------------------------------------------------------------------ #
# Demo: producer thread and consumer thread passing integers          #
# ------------------------------------------------------------------ #
def demo():
    rb = SPSCRingBuffer(8)   # capacity 8

    results = []

    def producer():
        for i in range(20):
            while not rb.push(i):
                time.sleep(0.0001)   # yield while full
        rb.push(None)                # sentinel: signals consumer to stop

    def consumer():
        while True:
            item = rb.pop()
            if item is None:
                if rb._tail > rb._head:  # make sure it's the real sentinel
                    break
                continue
            results.append(item)

    t_prod = threading.Thread(target=producer)
    t_cons = threading.Thread(target=consumer)
    t_cons.start()
    t_prod.start()
    t_prod.join()
    t_cons.join()
    print("Received:", results)   # should be [0..19]

if __name__ == "__main__":
    # Unit test: wrap-around behavior
    rb = SPSCRingBuffer(4)
    assert rb.is_empty()
    assert rb.push('A')
    assert rb.push('B')
    assert rb.push('C')
    assert rb.push('D')
    assert rb.is_full()
    assert not rb.push('E')    # full, rejected
    assert rb.pop() == 'A'
    assert rb.pop() == 'B'
    assert rb.push('E')        # slot 0 reused
    assert rb.push('F')        # slot 1 reused
    assert rb.is_full()
    assert rb.pop() == 'C'
    assert rb.pop() == 'D'
    assert rb.pop() == 'E'
    assert rb.pop() == 'F'
    assert rb.is_empty()
    print("All unit tests passed!")

    demo()
```

---

## 6. Dry Run — Full Examples

### Example 1: Simple push/pop sequence, N=4

```
Initial: head=0, tail=0, buf=[_,_,_,_]

Op            head   tail   buf            Notes
-----------   -----  -----  -----------    -----------------------
push(10)      0      1      [10,_,_,_]     slot 0 written
push(20)      0      2      [10,20,_,_]    slot 1 written
push(30)      0      3      [10,20,30,_]   slot 2 written
pop() -> 10   1      3      [10,20,30,_]   slot 0 read, head++
push(40)      1      4      [10,20,30,40]  slot 3 written
push(50)      1      4      [10,20,30,40]  FULL (4-1=3? No: 4-1=3 < 4)

Wait: 4 - 1 = 3, not 4. Not full yet.

push(50)      1      5      [10,20,30,40]  -> tail-head=5-1=4=N FULL? Let's trace:
  Check before push(50): t=4, h=1, t-h=3 < 4 -> NOT full
  buf[4 & 3] = buf[0] = 50, tail=5
  buf=[50,20,30,40], head=1, tail=5

push(60): t=5, h=1, t-h=4=N -> FULL, rejected

pop() -> 20   2      5      [50,20,30,40]  slot 1 (1 & 3) read
pop() -> 30   3      5      [50,20,30,40]  slot 2 (2 & 3) read
pop() -> 40   4      5      [50,20,30,40]  slot 3 (3 & 3) read
pop() -> 50   5      5      [50,20,30,40]  slot 0 (4 & 3) read, now EMPTY
pop() -> None 5      5      [50,20,30,40]  empty, returns None/false
```

### Example 2: Wrap-around stress, N=4

```
Session: 12 pushes and pops, indices grow past N multiple times

head  tail  action          slot         buf
0     0     (start)
0     1     push(A)         0 & 3 = 0    [A,_,_,_]
0     2     push(B)         1 & 3 = 1    [A,B,_,_]
0     3     push(C)         2 & 3 = 2    [A,B,C,_]
0     4     push(D)         3 & 3 = 3    [A,B,C,D]  FULL
1     4     pop()=A         0 & 3 = 0    [A,B,C,D]
2     4     pop()=B         1 & 3 = 1    [A,B,C,D]
2     5     push(E)         4 & 3 = 0    [E,B,C,D]  slot 0 reused
2     6     push(F)         5 & 3 = 1    [E,F,C,D]  slot 1 reused
2     6     push(G) FULL    t-h=4=N      rejected
3     6     pop()=C         2 & 3 = 2    [E,F,C,D]
4     6     pop()=D         3 & 3 = 3    [E,F,C,D]
4     7     push(G)         6 & 3 = 2    [E,F,G,D]  slot 2 reused
4     8     push(H)         7 & 3 = 3    [E,F,G,H]  FULL again

Ring at end (head=4, tail=8):
  Logical[0]: buf[4&3]=buf[0]=E
  Logical[1]: buf[5&3]=buf[1]=F
  Logical[2]: buf[6&3]=buf[2]=G
  Logical[3]: buf[7&3]=buf[3]=H
  -> E, F, G, H (correct)

  Physical array:
  index: 0    1    2    3
  value: E    F    G    H
         ^                  <- head (next pop reads here, i.e., slot head&mask=0)
```

### Example 3: Producer/Consumer with different speeds

```
Scenario: producer is 2x faster than consumer.
N=4, starts empty.

Time  Action          head  tail  buf           Notes
0     push(1)         0     1     [1,_,_,_]
1     push(2)         0     2     [1,2,_,_]
2     pop()=1         1     2     [1,2,_,_]
3     push(3)         1     3     [1,2,3,_]
4     push(4)         1     4     [1,2,3,4]
5     push(5): FULL   --wait--                   producer must yield
5     pop()=2         2     4     [1,2,3,4]
6     push(5)         2     5     [5,2,3,4]      slot 0 (4&3) overwritten
7     push(6)         2     6     [5,6,3,4]      slot 1 (5&3) overwritten
8     push(7): FULL   --wait--
8     pop()=3         3     6     [5,6,3,4]
9     push(7)         3     7     [5,6,7,4]      slot 2 (6&3) overwritten
...

The ring naturally throttles the producer without any lock.
```

### Producer/Consumer interleaved timeline with memory barriers (N=4)

```
   Wall clock ───────────────────────────────────────────────────────▶

   PRODUCER (P):
     │  buf[0]=A    │ buf[1]=B    │ buf[2]=C    │  (wait, full)        │
     │ ──[rel]──▶   │ ──[rel]──▶  │ ──[rel]──▶  │                      │
     │  tail=1       │  tail=2     │  tail=3     │                      │
     │              │              │              │  buf[0]=E (slot 0    │
     │              │              │              │  reused since head=2)│
     │              │              │              │ ──[rel]──▶ tail=5    │
     │              │              │              │                      │
                                                                          ▼
   shared    head:  0   0   0   0    0    1    1    1    2    2    2    2
   atomic    tail:  0   1   2   3    3    3    3    4    4    4    4    5
   counts    full:  -   -   -   -    Y    -    -    -    -    -    -    -

   CONSUMER (C):
                                          ──[acq]──▶ tail
                                          item=buf[0]=A
                                          ──[rel]──▶ head=1
                                                            ──[acq]──▶ tail
                                                            item=buf[1]=B
                                                            ──[rel]──▶ head=2

   Synchronizes-with edges:
     (P stores tail with release) ──synchronizes──▶ (C loads tail with acquire)
     (C stores head with release) ──synchronizes──▶ (P loads head with acquire)

   Effect: the data write at buf[i&mask] happens-before the consumer
           reads buf[i&mask] — no torn reads, no use-before-publish.
```

### Step-by-step trace table (N=4): mixed push/pop

```
  ┌────┬────────┬──────┬──────┬──────────┬───────────────────────────┐
  │ t  │ op     │ head │ tail │ slot used│  buf snapshot             │
  ├────┼────────┼──────┼──────┼──────────┼───────────────────────────┤
  │ 0  │ init   │  0   │  0   │   -      │ [_,_,_,_]                 │
  │ 1  │ push A │  0   │  1   │ 1&3=0... │ [A,_,_,_]                 │
  │    │        │      │      │ wait: 0  │                           │
  │ 2  │ push B │  0   │  2   │  1       │ [A,B,_,_]                 │
  │ 3  │ push C │  0   │  3   │  2       │ [A,B,C,_]                 │
  │ 4  │ push D │  0   │  4   │  3       │ [A,B,C,D]   ▶ FULL        │
  │ 5  │ push E │  ✗   │  4   │   -      │ [A,B,C,D]   rejected      │
  │ 6  │ pop  A │  1   │  4   │  0       │ [A,B,C,D]                 │
  │ 7  │ push E │  1   │  5   │  4&3=0   │ [E,B,C,D]   slot 0 reused │
  │ 8  │ pop  B │  2   │  5   │  1       │ [E,B,C,D]                 │
  │ 9  │ push F │  2   │  6   │  5&3=1   │ [E,F,C,D]                 │
  │ 10 │ pop  C │  3   │  6   │  2       │ [E,F,C,D]                 │
  └────┴────────┴──────┴──────┴──────────┴───────────────────────────┘
                                        ▶ size = tail-head = 3
```

### Mini-Example: N=2 (smallest non-trivial ring)

```
   N=2, mask=1.  Capacity 2.  Indices grow as 0,1,2,3,...

      head  tail  op        slot=idx&1   buf
      ----  ----  --------  -----------  -------
        0     0   init                   [_,_]
        0     1   push X    slot 0       [X,_]
        0     2   push Y    slot 1       [X,Y]   FULL (2-0 == N=2)
        1     2   pop  →X   slot 0       [X,Y]   (X stale, harmless)
        1     3   push Z    slot 0       [Z,Y]
        2     3   pop  →Y   slot 1       [Z,Y]
        3     3   pop  →∅   empty (head==tail)

   Even at N=2, the algorithm holds: monotonic indices keep the
   tail-head difference correct under unsigned arithmetic.
```

### Edge Case: consumer racing producer at the boundary

```
   Scenario: tail and head both near UINT32_MAX.

     uint32 tail = 0xFFFFFFFE   (~ 4.29 billion produced so far)
     uint32 head = 0xFFFFFFFC   (consumer 2 behind)

     occupancy = (uint32_t)(tail - head) = 2     ← OK so far

   push: tail wraps to 0xFFFFFFFF, then 0x00000000:
     0xFFFFFFFE → 0xFFFFFFFF → 0x00000000

   Consumer at this instant might observe:
        head = 0xFFFFFFFC, tail = 0x00000000
        size = (uint32_t)(0 - 0xFFFFFFFC) = 4   ← still correct ✓

   Why it works:
     N divides 2^32 (since N is a power of 2).  Modular subtraction
     in 32-bit unsigned arithmetic is exact mod 2^32, which is an
     exact multiple of N.  So tail-head correctly counts items as
     long as you never produce more than 2^32 items without consuming.

   Pathological case (>2^32 unconsumed items):
     If the producer ever gets 2^32 ahead of the consumer, the
     occupancy wraps: subtraction reads as 0 (looks empty) when
     actually the queue is exactly 2^32 items overfull.  In practice
     this can't happen — we'd have run out of memory long before.

   Race at slot reuse:
     T1 (P): buf[0]=A, tail++  (publishes 1)
     T2 (C):    [acq]   tail==1, head==0 → read buf[0]=A
     T3 (C): head++  (publishes 1)
     T4 (P): tail==4, head==1 (P observes), still has 3 free slots
     T5 (P): writes buf[0]=E because (4&3)==0
     T6 (C): [acq]   tail==5, head==1, reads buf[1]=B  (OK)

     The producer never overwrites slot 0 until the consumer has
     advanced head past index 0 — that's the (tail-head)==N gate.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Release on the writer's side + acquire on the       │
│ reader's side is the minimum sync needed: it pins   │
│ the data writes to "before the count update" in     │
│ globally-observed memory order.                     │
└─────────────────────────────────────────────────────┘

### Comparison/Tradeoff Table — concurrency models

```
  ┌──────────────┬─────────┬──────────┬──────────┬─────────────────────┐
  │ Model        │ writers │ readers  │ progress │ Notes               │
  ├──────────────┼─────────┼──────────┼──────────┼─────────────────────┤
  │ SPSC ring    │   1     │   1      │ wait-free│ this Q.  Fastest    │
  │              │         │          │ (both)   │ pattern; no atomics │
  │              │         │          │          │ needed beyond R/A   │
  │ MPSC ring    │  many   │   1      │ lock-free│ producer CAS on tail│
  │              │         │          │ (P side) │ (e.g., Disruptor)   │
  │ SPMC ring    │   1     │  many    │ lock-free│ consumer CAS on head│
  │ MPMC ring    │  many   │  many    │ lock-free│ Vyukov bounded MPMC │
  │              │         │          │          │ uses per-slot seq   │
  │ Mutex queue  │  many   │  many    │ blocking │ simple; OS-dependent│
  │              │         │          │          │ priority-inversion  │
  │              │         │          │          │ risk in RT          │
  │ RCU/seqlock  │   1     │  many    │ wait-free│ for read-mostly,    │
  │              │ exclusiv│          │ (readers)│ snapshot semantics  │
  └──────────────┴─────────┴──────────┴──────────┴─────────────────────┘

  When in doubt: use SPSC if you can decompose to that, then add
  a worker pool downstream.  MPMC is rarely the right starting point.
```

---

## 7. Complexity Analysis

| Operation | Time   | Space | Notes                                           |
|-----------|--------|-------|-------------------------------------------------|
| push      | O(1)   | O(1)  | One store + one atomic_store                    |
| pop       | O(1)   | O(1)  | One load + one atomic_store                     |
| full      | O(1)   | O(1)  | Subtraction comparison                          |
| empty     | O(1)   | O(1)  | Equality comparison                             |
| size      | O(1)   | O(1)  | Subtraction                                     |
| init      | O(N)   | O(N)  | Allocate the backing array of N elements        |

**Space:** O(N) for the buffer; two integers for indices (typically 4 or 8 bytes each).

**Cache behavior:**  
The producer accesses `buf[tail & mask]` sequentially and `tail` sequentially — excellent spatial and temporal locality. The consumer accesses `buf[head & mask]` sequentially. The only potential cache conflict is false-sharing between `head` and `tail` if they land on the same cache line (64 bytes). The C implementation above pads them to separate cache lines.

---

## 8. Follow-up / Optimization

### A. Multi-producer / Multi-consumer (MPSC, MPMC)

When multiple producers exist, each must atomically claim a slot before writing:

```c
// MPMC: each thread claims a tail slot via CAS
uint32_t slot = atomic_fetch_add(&r->tail, 1, memory_order_relaxed);
// Then write, then set a per-slot "ready" flag atomically
```

Libraries like `boost::lockfree::queue` and `folly::MPMCQueue` use this pattern with a per-slot sequence number to handle the "slot not yet written" race.

### B. Batch Push/Pop

Audio DMA typically moves blocks of samples. A batch API avoids the per-element function call overhead:

```c
int spsc_push_batch(spsc_ring_t *r, const int *items, int count) {
    unsigned t = atomic_load_explicit(&r->tail, memory_order_relaxed);
    unsigned h = atomic_load_explicit(&r->head, memory_order_acquire);
    unsigned free = r->capacity - (t - h);
    unsigned n    = count < free ? count : free;
    for (unsigned i = 0; i < n; i++)
        r->buf[(t + i) & r->mask] = items[i];
    atomic_store_explicit(&r->tail, t + n, memory_order_release);
    return n;
}
```

### C. Power-of-2 Enforcement at Compile Time

```c
_Static_assert((RING_CAPACITY & (RING_CAPACITY - 1)) == 0,
               "RING_CAPACITY must be a power of 2");
```

### D. Overwrite Mode (Latest-N)

Some sensor/telemetry rings drop the oldest item when full instead of rejecting new items. Useful for logging where you always want the most recent N entries:

```c
bool spsc_push_overwrite(spsc_ring_t *r, int item) {
    if (spsc_full(r))
        atomic_fetch_add(&r->head, 1, memory_order_release);  // drop oldest
    return spsc_push(r, item);
}
```

### E. Memory-Mapped I/O / DMA

In the DSP audio path, `buf` may be a physically contiguous DMA buffer. The ring buffer metadata (`head`, `tail`) lives in normal cached memory, but `buf` may be uncached or write-combined. In that case, `memory_order_seq_cst` (or explicit `dsb` instructions on ARM) may be required after DMA writes to ensure coherency.

---

## 9. Connection to Production Code

**Source file:** `platform/fastrpc_dspqueue/src/fastrpc_dspqueue.c` (and `avs/audio_stream_mgr/`)

The `fastrpc_dspqueue` implements exactly this pattern: a shared-memory ring between the HLOS (Linux) side and the DSP (QDSP6) side. The queue header in shared memory contains:

```c
// Simplified from fastrpc_dspqueue internal layout:
typedef struct {
    volatile uint32_t write_index;  // updated by sender (producer)
    volatile uint32_t read_index;   // updated by receiver (consumer)
    uint32_t          capacity;
    uint32_t          mask;
    uint8_t           data[0];      // flexible array — DMA-accessible
} dspqueue_header_t;
```

Key points matching our implementation:
- `write_index` and `read_index` are monotonically increasing
- Mask-based slot calculation: `slot = index & mask`
- Producer writes data then updates `write_index`
- Consumer reads data then updates `read_index`
- `volatile` is used instead of C11 atomics because the QDSP6 compiler toolchain may not fully support `stdatomic.h`; the DSP memory bus provides acquire/release semantics via its coherency protocol

The audio DMA path in `avs/` uses a similar structure for passing PCM frame pointers between the DMA completion ISR (producer) and the audio processing thread (consumer), where taking a mutex in the ISR is not allowed.
