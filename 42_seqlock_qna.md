# Q42: Seqlock — Lock-Free Reads with Sequence Counter

**Difficulty:** Medium
**Topic:** Synchronization, Lock-Free Programming, Memory Barriers
**Source:** Linux `include/linux/seqlock.h` — `read_seqbegin()` / `read_seqretry()` / `write_seqlock()`; used in `jiffies` update, `gettimeofday`, x86 TSC update, network statistics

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

Implement a **seqlock** protecting a 64-bit timestamp value `{uint32_t seconds; uint32_t nanoseconds}`:

- `seqlock_t` — a struct holding an `unsigned sequence` counter (starts at 0, even = consistent data, odd = write in progress).
- `write_seqlock(sl)` — writer acquires the lock: increment sequence to odd, write memory barrier.
- `write_sequnlock(sl)` — writer releases: write memory barrier, increment sequence to even.
- `read_seqbegin(sl)` — reader samples the current sequence number; spins if odd (write in progress).
- `read_seqretry(sl, seq)` — returns 1 if a retry is needed (sequence changed since `read_seqbegin` or is currently odd).

**Reader usage pattern:**

```c
unsigned seq;
uint32_t sec, nsec;
do {
    seq  = read_seqbegin(&sl);
    sec  = ts.seconds;
    nsec = ts.nanoseconds;
} while (read_seqretry(&sl, seq));
```

**Demonstrate:**
- (a) Timeline of 1 writer and 2 concurrent readers where one reader catches a torn write.
- (b) Memory barrier requirements — why `smp_wmb()` is needed before the second sequence increment.
- (c) Comparison table: seqlock vs rwlock vs RCU for different read/write ratios.
- (d) Why seqlock cannot safely protect pointer-based (heap-linked) data structures.

**Constraints:**
- No mutex inside the read path (readers must never block writers).
- Multiple readers can proceed in parallel with no synchronization between them.
- Only one writer at a time (writers still exclude each other via a spinlock or by convention).
- The protected data must be copyable: readers copy-then-verify, they do not hold a reference.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                ┌────────────────────────────────────────┐
                │   Seqlock Protocol (data + control)    │
                └─────────┬──────────────────────────────┘
                          ▼
   ┌────────────────────────────────────────────────────┐
   │       seqlock_t { atomic<unsigned> sequence; }     │
   │       even = consistent ; odd = write-in-progress  │
   └─────┬────────────────────────────────────┬─────────┘
         │ writer path                        │ reader path
         ▼                                    ▼
  ┌──────────────────┐               ┌─────────────────────┐
  │ write_seqlock:   │               │ read_seqbegin:      │
  │   seq++ (odd)    │               │   while seq odd:    │
  │   smp_wmb()      │               │     spin            │
  └────────┬─────────┘               │   return seq        │
           ▼                         └──────────┬──────────┘
  ┌──────────────────┐                          ▼
  │  <write data>    │               ┌─────────────────────┐
  └────────┬─────────┘               │  copy data fields   │
           ▼                         └──────────┬──────────┘
  ┌──────────────────┐                          ▼
  │ write_sequnlock: │               ┌─────────────────────┐
  │   smp_wmb()      │               │ read_seqretry:      │
  │   seq++ (even)   │               │   if seq changed    │
  └──────────────────┘               │   or now odd ->     │
                                     │   RETRY whole read  │
                                     └─────────────────────┘

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ Readers do not block writers; writers never wait    │
  │ for readers.  Cost is paid by readers via retry,    │
  │ NOT by serialization on a shared lock word.         │
  └─────────────────────────────────────────────────────┘
```

### Why a Seqlock? The Read-Heavy Problem

```
rwlock (read-write lock):
  Readers:  acquire shared lock  -> cannot coexist with writer
  Writers:  acquire exclusive lock -> blocked if any reader holds lock

Problem: on a busy system, a continuous stream of readers can
  STARVE the writer indefinitely. Timestamps like jiffies are
  read millions of times per second; the writer (clock interrupt)
  must update them promptly.

  Reader flood → writer starvation:
  ──────────────────────────────────────────────────────
  t: R1──────────────────────────┐
  t: R2──────────────────────────┤
  t: R3 (new)────────────────────┤
  t: W  (BLOCKED!) ──────────────┘ waits for all readers to leave
  ──────────────────────────────────────────────────────
```

The seqlock inverts this: writers are never blocked by readers. Readers pay the cost of retrying if they observe inconsistent data.

### The Sequence Counter Protocol

```
Writer protocol:                  Reader protocol:
  seq++ (now odd)                   spin while seq is odd
  smp_wmb()                         seq_start = seq
  <write data>                      smp_rmb()
  smp_wmb()                         <read data>
  seq++ (now even)                  smp_rmb()
                                    retry if seq != seq_start
                                           or seq is odd

Invariant:
  seq even  <=>  data is in a consistent state
  seq odd   <=>  write is in progress, data may be torn
```

### Why Two Memory Barriers?

```
Without barriers, the CPU or compiler may reorder instructions:

Writer without barriers (WRONG):
  <write data>      <- CPU may execute this AFTER seq++ (even)
  seq++ (odd)       <- reader sees even, reads BEFORE write
  seq++ (even)      <- but data not yet committed!

  Result: reader reads old data but sees even sequence.
          read_seqretry() says "ok" even though data is wrong.

Writer with barriers (CORRECT):
  seq++ (odd)
  smp_wmb()         <- all stores above must complete before stores below
  <write data>      <- guaranteed to happen AFTER seq=odd is visible
  smp_wmb()         <- all stores above must complete before stores below
  seq++ (even)      <- guaranteed to happen AFTER data is written

Reader with barriers (CORRECT):
  seq_start = seq   <- read sequence before data
  smp_rmb()         <- all loads below must happen after this load
  <read data>       <- guaranteed to see data as written by writer
  smp_rmb()         <- all loads above must complete before the retry check
  retry if seq != seq_start
```

### The Torn Read Problem

A 64-bit timestamp stored as two 32-bit words can be torn:

```
Timestamp: {seconds=1000, nanoseconds=999999999}
Writer increments to:  {seconds=1001, nanoseconds=0}

Without seqlock, a reader could see:
  seconds=1001   (new value)
  nanoseconds=999999999  (old value)
  => Nonsense timestamp: 1001 seconds 999999999 ns = 1001.999... s

With seqlock:
  Writer marks seq odd before writing either word.
  Reader either:
    a) sees seq odd at start -> spins (no torn read visible)
    b) reads both words (possibly torn) but seq has changed
       -> read_seqretry() returns 1 -> retries
  In both cases the torn read is discarded.
```

---

## 3. Visual Walkthrough

### A) Timeline: 1 Writer, 2 Readers — Reader 1 Catches a Torn Write

```
Time axis →

Writer (W):    │seq=0│──── seq++ ──── smp_wmb ─── write sec ── write nsec ── smp_wmb ── seq++ ──│seq=2│
               │(even)│   (now 1,odd)                                                   (now 2,even)│
               t=0     t=1            t=2         t=3           t=4           t=5        t=6

Reader 1 (R1): starts at t=2 (writer already incremented seq to 1)
  t=2:  read_seqbegin: seq=1 (ODD!) -> SPIN
  t=3:  read_seqbegin: seq=1 (still odd) -> SPIN
  t=5:  read_seqbegin: seq=1 (still odd) -> SPIN
  t=6:  read_seqbegin: seq=2 (even!) -> seq_start=2
  t=6:  read sec, nsec  (safe: write completed)
  t=6:  read_seqretry(seq_start=2): seq=2, no change, even -> RETRY=0 (success!)

Reader 2 (R2): starts at t=1, reads during the write window
  t=1:  read_seqbegin: seq=1 (ODD!) -> SPIN
  t=6:  (also waits for seq to become even, same as R1)

Now consider Reader 3 (R3): starts BEFORE writer, write happens during read:

Reader 3 (R3): starts at t=0 (seq=0, even)
  t=0:  read_seqbegin: seq=0 (even) -> seq_start=0
  t=1:  ... writer increments seq to 1 (odd) ...
  t=3:  R3 reads sec  (reads new value written by W at t=3)
  t=4:  R3 reads nsec (reads old value — W hasn't written it yet at t=4)
         ^^^ TORN READ: sec is new, nsec is old!
  t=6:  read_seqretry(seq_start=0): seq=2 (even, but != 0) -> RETRY=1
  t=6:  R3 RETRIES — torn read discarded! Correct.

Detailed timeline grid:

  t:    0      1      2      3      4      5      6
  W:    seq=0  odd    wmb    sec=1001      nsec=0 wmb    seq=2
  R1:          spin   spin   spin   spin   spin   ok ✓
  R2:          spin   spin   spin   spin   spin   ok ✓
  R3:  start! (seq_start=0)   read sec(torn!) read nsec  retry! ✓

Key observation:
  R3 got a torn read (sec=1001, nsec=999999999) but
  read_seqretry detects the sequence change (0->2) and
  forces a retry. The application never sees the bad data.
```

### B) Memory Barrier Requirements

```
smp_wmb() — store-store barrier: ensures all preceding stores
            are globally visible before any following stores.

smp_rmb() — load-load barrier: ensures all preceding loads
            complete before any following loads.

Why smp_wmb() before seq++ (even) is critical:

Scenario WITHOUT second smp_wmb():

  CPU pipeline (out-of-order execution):
                        +──────────────────────────────────+
  Instruction order:    │ seq++ (odd)                      │
                        │ smp_wmb()           <- first wmb │
                        │ store seconds=1001               │
                        │ store nsec=0                     │
                        │ seq++ (even)        <- NO wmb!   │
                        │ ... pipeline may have been        │
                        │     speculative on nsec=0 ...    │
                        +──────────────────────────────────+

  Without the second wmb, the CPU can:
    1. Speculatively execute seq++(even) early
    2. Make seq=2 visible to other cores
    3. Then lazily complete the nsec store

  A reader core sees:
    seq=2 (even, looks consistent)     <- load completes early
    seconds=1001 (ok)
    nsec=999999999 (OLD VALUE!)        <- store not yet visible!
  read_seqretry: seq=2 == seq_start=2, even -> returns 0 (no retry)
  Application reads {1001, 999999999} — WRONG and undetected!

  With second smp_wmb() before seq++(even):
    All stores (seconds, nsec) are fully committed on all cores
    before any core can see seq=2.
    Reader sees seq=2 -> both fields are guaranteed current.
```

### C) Seqlock vs rwlock vs RCU

```
Read-to-Write ratio comparison:

  Metric: throughput (reads/sec), latency (ns), starvation risk

  Workload A: 10,000 reads/sec, 1 write/sec (timestamp update)
  Workload B: 1,000 reads/sec, 1,000 writes/sec
  Workload C: Pointer-based linked list (readers traverse)

                  seqlock        rwlock         RCU
  ──────────────────────────────────────────────────────────────
  Read latency    O(1) + retry   O(1) + lock    O(1) no lock
  Write latency   O(1) no reader O(1) + wait    O(1) + grace
                  starvation     for readers     period wait
  Writer starve?  NO             YES             NO
  Reader starve?  YES (high       NO              NO
                  write rate)
  Atomic ops?     1 seq read +   lock + unlock   rcu_read_lock
                  1 seq read                     (usually free)
  Suitable for    Small fixed-   Balanced or     Any size;
                  size copyable  read-heavy;     pointer-based
                  data           no writer       data; read-
                                 urgency         heavy workloads
  Workload A      EXCELLENT      OK (writer may  EXCELLENT
                                 starve)
  Workload B      POOR (readers  ACCEPTABLE      POOR (grace
                  retry often)                   period delay)
  Workload C      UNSAFE         OK              BEST
  ──────────────────────────────────────────────────────────────

  Rule of thumb:
    seqlock:  read-mostly, writer must not starve, data is small
              and copyable (e.g., timestamps, counters, jiffies)
    rwlock:   balanced reads/writes, data can be any size
    RCU:      pointer-chasing data (lists, trees), extremely
              read-heavy, long read-side critical sections acceptable
```

### D) Why Seqlock Cannot Protect Pointer-Based Data

```
Seqlock reader pattern:
  do {
    seq = read_seqbegin(&sl);
    ptr = list->head;          // load pointer
    val = ptr->value;          // dereference pointer
  } while (read_seqretry(&sl, seq));

Use-after-free scenario:

  Timeline:
    R: seq_start = seq = 0
    R: ptr = list->head         (reads ptr = 0xDEAD1000)
    W: seq++ (odd)
    W: list->head = new_node
    W: free(0xDEAD1000)         <- ptr is now freed/reused!
    W: seq++ (even)
    R: val = ptr->value         <- READS FROM FREED MEMORY!
    R: read_seqretry -> retry=1 (seq changed) -> DISCARD val

  The retry correctly discards `val`, but the dereference
  `ptr->value` has ALREADY executed on freed memory.
  This is undefined behavior / potential crash / security hole.

  Why this differs from copying plain integers:
    Integer copy:   always safe to read (no pointer deref)
                    torn read -> retry discards
    Pointer deref:  memory may no longer be mapped -> page fault
                    or memory reused for new object -> reads wrong type
                    Can cause kernel panic or exploitable vulnerability

  Safe alternatives for pointer data:
    RCU:   guarantees the pointed-to object lives until all
           readers holding rcu_read_lock() finish.
    rwlock: holds shared lock throughout traversal;
            writer cannot free until all readers release.

  Summary: seqlock is safe ONLY for value-type data
  (integers, structs of integers) that can be safely
  copied even if the copy is logically inconsistent.
  The retry mechanism detects and discards logical inconsistency,
  but cannot undo a CPU exception or use-after-free access.
```

### E) State-Evolution Diagram — Sequence Counter Across Operations

```
  ╔══════════════════════════════════════════════════════════════╗
  ║  SEQUENCE COUNTER STATE TIMELINE                             ║
  ║  (each column = one CPU "moment"; reader retries listed)     ║
  ╚══════════════════════════════════════════════════════════════╝

  seq:     0    1    2    3    4    5    6    7    8 ...
  parity:  E    O    E    O    E    O    E    O    E
                ▲         ▲         ▲         ▲
                W1 begin  W2 begin  W3 begin  W4 begin
                   ▼         ▼         ▼         ▼
                W1 end    W2 end    W3 end    W4 end

  Reader R₁ attempts:
    t0: seq=0 (E)  -> seq_start=0
    t1: seq=1 (O)  -> RETRY (caught odd at retry check)
    t2: seq=2 (E)  -> seq_start=2 ; copy data ; seq=2 ✓ OK
        retry-count = 1

  Reader R₂ attempts (heavy contention, 4 writes during loop):
    seq_start=0 -> seq_now=2 -> RETRY  (1)
    seq_start=2 -> seq_now=4 -> RETRY  (2)
    seq_start=4 -> seq_now=6 -> RETRY  (3)
    seq_start=6 -> seq_now=6 -> OK
        retry-count = 3
```

### F) Timeline — 1 Writer + 3 Readers (R3 Catches a Torn Read)

```
  Time →     t0    t1    t2    t3    t4    t5    t6
  ───────────────────────────────────────────────────────────
  W:         seq=0 odd   wmb   sec=  nsec  wmb   seq=2
                   (1)         101   =0          (even)
  ───────────────────────────────────────────────────────────
  R1:        ░     spin  spin  spin  spin  spin   ✓ OK (seq=2)
                                                  retries=0

  R2:        ░     spin  spin  spin  spin  spin   ✓ OK (seq=2)
                                                  retries=0

  R3:start  s=0    │     │     read  read  │      retry!
            (E)    │     │     sec   nsec  │      seq=2 ≠ s=0
            seq_   │     │     =101  =999  │      -> RETRY 1
            start  │     │     (NEW) (OLD) │      then s=2 ✓
            =0     │     │     ─────TORN─────────
  ───────────────────────────────────────────────────────────
  Legend:  ░ = idle   │ = passive   ✓ = success

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ R3 read torn data {sec=101, nsec=999999999} but     │
  │ never used it: read_seqretry detected the seq       │
  │ change (0 -> 2) and forced a clean retry.           │
  └─────────────────────────────────────────────────────┘
```

### G) Trace Table — Reader Loop Iteration

For a reader observing 2 concurrent writes:

```
  ┌──────┬─────────┬───────────┬───────────┬─────────┬─────────┐
  │ Iter │ seq_    │ Read sec  │ Read nsec │ seq_now │ Action  │
  │      │ start   │           │           │         │         │
  ├──────┼─────────┼───────────┼───────────┼─────────┼─────────┤
  │  1   │   0 (E) │    100    │ 5×10⁸     │  2 (E)  │ retry   │
  │  2   │   2 (E) │    101    │ (write    │  3 (O)  │ retry   │
  │      │         │           │  active)  │         │ (odd)   │
  │  3   │   4 (E) │    101    │ 0         │  4 (E)  │ ACCEPT  │
  └──────┴─────────┴───────────┴───────────┴─────────┴─────────┘

  Final: 2 retries, accepted {sec=101, nsec=0}
```

### H) Mini-Example: Single-Writer Counter

A monotonic 64-bit counter on a 32-bit machine:

```
  struct {uint32_t hi, lo;} ctr = {0,0};
  seqlock_t sl;

  Writer (incrementing every tick):
    write_seqlock(&sl)
    if (++ctr.lo == 0) ++ctr.hi    // carry into hi
    write_sequnlock(&sl)

  Reader:
    do {
      seq = read_seqbegin(&sl);
      hi = ctr.hi; lo = ctr.lo;
    } while (read_seqretry(&sl, seq));
    return ((u64)hi<<32) | lo;

  Without seqlock: reader could see hi=old, lo=new (or vice versa).
                   Producing a 64-bit value off by 2^32!  Catastrophic
                   for time, statistics, sequence numbers.
```

### I) Edge Case — Writer Interrupted Between Two Seqnum Increments

A non-preemption-safe writer can hang readers forever if killed mid-write:

```
  Writer protocol (NORMAL):
    seq++ (odd)              <- T1
    smp_wmb()
    write data               <- T2
    smp_wmb()
    seq++ (even)             <- T3

  PATHOLOGY: writer crashes / is preempted between T1 and T3.
    seq is left ODD permanently.
    Every reader: read_seqbegin spins forever.

  Mitigation strategies:
    1. Disable preemption around the write (Linux raw_write_seqcount):
         preempt_disable();
         seq++; <data>; seq++;
         preempt_enable();
    2. write_seqlock_irqsave (used by timekeeping): also disables IRQs,
       so even an interrupt cannot land mid-write.
    3. Watchdog: detect seq stuck odd > N microseconds and panic.
    4. Bounded retry: reader caps spin count -> falls back to safer
       (slower) read path.

  Linux explicitly forbids sleeping inside a seqlock writer critical
  section for exactly this reason.  This is documented as DOC: lockdep
  rule for seqcount/seqlock writers.
```

### J) Comparison Table — Seqlock vs rwlock vs RCU vs Spinlock

```
  ┌─────────────────┬─────────┬─────────┬─────────┬───────────┐
  │ Aspect          │ Seqlock │ rwlock  │ RCU     │ Spinlock  │
  ├─────────────────┼─────────┼─────────┼─────────┼───────────┤
  │ Read latency    │ O(1) +  │ O(1) +  │ O(1) no │ O(1) +    │
  │                 │ retry   │ lock    │ sync    │ exclusive │
  │ Write latency   │ O(1)    │ O(1)+   │ O(1)+GP │ O(1)+excl │
  │                 │ no wait │ wait R  │         │           │
  │ Writer starve   │ NEVER   │ POSSIBLE│ NEVER   │ NEVER     │
  │ Reader starve   │ POSSIBLE│ NEVER   │ NEVER   │ NEVER     │
  │ Reader-reader   │ NONE    │ atomic  │ NONE    │ EXCLUSIVE │
  │ contention      │         │ counter │         │           │
  │ Read scalability│ ★★★★★   │ ★★★     │ ★★★★★   │ ★         │
  │ (cores)         │         │         │         │           │
  │ Suitable for    │ small   │ any     │ ptr-    │ short     │
  │                 │ POD     │ size    │ based   │ critical  │
  │                 │ data    │ data    │ data    │ sections  │
  │ Memory overhead │ 4 B     │ 8-32 B  │ per-CPU │ 4-8 B     │
  │                 │         │         │ tables  │           │
  │ Use cases       │ jiffies,│ inode   │ routing │ generic   │
  │                 │ TSC,    │ meta-   │ tables, │ kernel    │
  │                 │ stats   │ data    │ RCU lst │ data      │
  │ Read-heavy      │ ★★★★★   │ ★★      │ ★★★★★   │ ★         │
  │ (10000:1)       │         │         │         │           │
  │ Write-heavy     │ ★       │ ★★★     │ ★       │ ★★★       │
  │ (1:1)           │         │         │         │           │
  │ Pointer-deref   │ UNSAFE  │ SAFE    │ SAFE    │ SAFE      │
  │                 │ (UAF!)  │         │ (GP)    │ (excl)    │
  └─────────────────┴─────────┴─────────┴─────────┴───────────┘

  ┌─────────────────────────────────────────────────────┐
  │ KEY INSIGHT                                         │
  │ For READ-HEAVY workloads on small POD (timestamps,  │
  │ counters): seqlock dominates because readers do NOT │
  │ touch the lock word -- zero cache line bouncing.    │
  └─────────────────────────────────────────────────────┘
```

---

## 4. Approach & Algorithm

### State Machine

```
Sequence counter states:

  0 (even) ─── write_seqlock() ──→  1 (odd)  ─── write_sequnlock() ──→  2 (even)
  2 (even) ─── write_seqlock() ──→  3 (odd)  ─── write_sequnlock() ──→  4 (even)
  ...

  even: data consistent, readers can proceed
  odd:  write in progress, readers must spin or retry

Reader state machine:
  START:
    seq = read_seqbegin(sl)     <- spins until seq is even
  READ DATA:
    <copy the protected data>
  VALIDATE:
    if read_seqretry(sl, seq):  <- seq changed or is odd
        goto START              <- retry the whole read
    else:
        SUCCESS: use copied data
```

### Writer Algorithm

```
write_seqlock(sl):
  sl->sequence++        // odd: signals write-in-progress
  smp_wmb()            // ensure seq=odd visible before data writes

  Note: if multiple writers are possible, a spinlock must
  also be acquired here to serialize writers.

write_sequnlock(sl):
  smp_wmb()            // ensure data writes visible before seq=even
  sl->sequence++        // even: signals write complete
```

### Reader Algorithm

```
read_seqbegin(sl):
  do:
      seq = sl->sequence    // load sequence counter
      smp_rmb()            // ensure seq read before data reads
  while seq & 1            // odd = writer in progress, spin
  return seq

read_seqretry(sl, seq):
  smp_rmb()                // ensure data reads complete before seq re-check
  return sl->sequence != seq    // changed = write happened; odd = ongoing
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdatomic.h>
#include <stdbool.h>
#include <pthread.h>
#include <unistd.h>

/* ── Timestamp (protected data) ─────────────────────────────────── */

typedef struct {
    uint32_t seconds;
    uint32_t nanoseconds;
} timestamp_t;

/* ── Seqlock ─────────────────────────────────────────────────────── */

/*
 * seqlock_t:
 *   sequence == even: data is consistent (0, 2, 4, ...)
 *   sequence == odd:  write in progress  (1, 3, 5, ...)
 *
 * We use _Atomic(unsigned) for the sequence counter so that
 * loads and stores are not subject to compiler reordering.
 * The explicit memory_order parameters replace smp_rmb/smp_wmb.
 */
typedef struct {
    _Atomic(unsigned) sequence;
} seqlock_t;

/* ── Init ────────────────────────────────────────────────────────── */

static inline void seqlock_init(seqlock_t *sl) {
    atomic_store_explicit(&sl->sequence, 0, memory_order_relaxed);
}

/* ── Writer: acquire ─────────────────────────────────────────────── */

/*
 * write_seqlock:
 *   Increment sequence to odd (signals write-in-progress).
 *   The release fence ensures this store is visible to all cores
 *   before any subsequent data stores (replaces smp_wmb).
 *
 *   Note: On a real multi-writer system, a spinlock would also
 *   be taken here to serialize writers. Omitted for clarity.
 */
static inline void write_seqlock(seqlock_t *sl) {
    unsigned cur = atomic_fetch_add_explicit(
        &sl->sequence, 1, memory_order_relaxed);
    /* After fetch_add, sequence is now odd. Insert a release fence
     * to ensure the odd value is visible before any data stores. */
    atomic_thread_fence(memory_order_release);
    (void)cur;
}

/* ── Writer: release ─────────────────────────────────────────────── */

/*
 * write_sequnlock:
 *   Release fence before incrementing ensures all data stores
 *   complete and are visible before readers can see the even value.
 */
static inline void write_sequnlock(seqlock_t *sl) {
    /* Ensure all data writes are globally visible first */
    atomic_thread_fence(memory_order_release);
    atomic_fetch_add_explicit(&sl->sequence, 1, memory_order_relaxed);
}

/* ── Reader: begin ───────────────────────────────────────────────── */

/*
 * read_seqbegin:
 *   Spin until sequence is even (no writer in progress).
 *   Returns the current (even) sequence number.
 *   The acquire fence ensures subsequent data loads happen
 *   after the sequence load (replaces smp_rmb after seq read).
 */
static inline unsigned read_seqbegin(const seqlock_t *sl) {
    unsigned seq;
    do {
        /* Acquire: all loads after this see writes that happened
         * before the matching release in write_sequnlock. */
        seq = atomic_load_explicit(
            &sl->sequence, memory_order_acquire);
    } while (seq & 1);   /* odd = write in progress: spin */
    return seq;
}

/* ── Reader: retry check ─────────────────────────────────────────── */

/*
 * read_seqretry:
 *   Returns true (1) if the data read is invalid and must be retried.
 *   This happens if:
 *     - sequence changed (a write completed between begin and retry)
 *     - sequence is odd (a write is still in progress)
 *
 *   The acquire fence ensures all preceding data loads finish
 *   before we check the sequence (replaces smp_rmb before seq re-read).
 */
static inline int read_seqretry(const seqlock_t *sl, unsigned seq) {
    return atomic_load_explicit(
        &sl->sequence, memory_order_acquire) != seq;
}

/* ── Protected timestamp and demo ────────────────────────────────── */

static seqlock_t  ts_lock;
static timestamp_t ts_data;

/* Writer thread: increments timestamp every 100ms */
void *writer_thread(void *arg) {
    (void)arg;
    for (int i = 0; i < 5; i++) {
        usleep(100000);   /* 100ms */

        write_seqlock(&ts_lock);
        /* These two stores are protected; a reader between them
         * would see seq=odd and spin or retry. */
        ts_data.seconds++;
        ts_data.nanoseconds = (ts_data.nanoseconds + 100000000u) % 1000000000u;
        write_sequnlock(&ts_lock);

        printf("[writer] wrote ts={%u, %u}\n",
               ts_data.seconds, ts_data.nanoseconds);
    }
    return NULL;
}

/* Reader thread: reads timestamp in a seqlock retry loop */
void *reader_thread(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < 10; i++) {
        unsigned seq;
        uint32_t sec, nsec;
        int retries = 0;

        do {
            seq  = read_seqbegin(&ts_lock);
            sec  = ts_data.seconds;
            nsec = ts_data.nanoseconds;
            retries++;
        } while (read_seqretry(&ts_lock, seq));

        printf("[reader %d] ts={%u, %u} (retries=%d)\n",
               id, sec, nsec, retries - 1);

        usleep(50000);   /* 50ms */
    }
    return NULL;
}

int main(void) {
    seqlock_init(&ts_lock);
    ts_data.seconds     = 1000;
    ts_data.nanoseconds = 0;

    pthread_t wt, rt1, rt2;
    int id1 = 1, id2 = 2;

    pthread_create(&wt,  NULL, writer_thread, NULL);
    pthread_create(&rt1, NULL, reader_thread, &id1);
    pthread_create(&rt2, NULL, reader_thread, &id2);

    pthread_join(wt,  NULL);
    pthread_join(rt1, NULL);
    pthread_join(rt2, NULL);

    return 0;
}
```

### Python Simulation

```python
"""
Seqlock simulation in Python.
We cannot replicate actual CPU memory ordering in CPython (due to the GIL),
but we simulate the protocol and demonstrate the retry detection logic.
"""

import threading
import time
import random
from dataclasses import dataclass


# ── Timestamp (protected data) ────────────────────────────────────

@dataclass
class Timestamp:
    seconds:     int = 1000
    nanoseconds: int = 0

    def copy(self):
        return Timestamp(self.seconds, self.nanoseconds)

    def __str__(self):
        return f"{{sec={self.seconds}, ns={self.nanoseconds}}}"


# ── Seqlock ───────────────────────────────────────────────────────

class Seqlock:
    """
    Seqlock implementation for Python simulation.

    sequence even = data consistent.
    sequence odd  = write in progress.

    Note: Python's GIL means we don't need actual memory barriers
    for correctness here, but the protocol is faithfully modeled
    for teaching purposes.
    """

    def __init__(self):
        self._sequence = 0
        self._lock     = threading.Lock()   # serializes writers
        self._event    = threading.Event()  # wake readers after write

    @property
    def sequence(self) -> int:
        return self._sequence

    # ── Writer acquire ───────────────────────────────────────────

    def write_seqlock(self):
        """
        Acquire the seqlock for writing.
        Increments sequence to odd (signals in-progress write).
        Uses an internal lock to prevent concurrent writers.

        Protocol:
          1. Acquire writer mutex (serialize writers)
          2. seq++ -> odd
          3. smp_wmb() [implicit in Python: GIL ensures ordering]
        """
        self._lock.acquire()
        self._sequence += 1          # now odd
        assert self._sequence % 2 == 1, "sequence must be odd after lock"

    def write_sequnlock(self):
        """
        Release the seqlock after writing.
        Increments sequence to even (signals write complete).

        Protocol:
          1. smp_wmb() [implicit in Python]
          2. seq++ -> even
          3. Release writer mutex
          4. Wake spinning readers
        """
        self._sequence += 1          # now even
        assert self._sequence % 2 == 0, "sequence must be even after unlock"
        self._lock.release()
        self._event.set()            # wake any spinning readers
        self._event.clear()

    # ── Reader begin ─────────────────────────────────────────────

    def read_seqbegin(self) -> int:
        """
        Sample the sequence counter for the start of a read.
        Spins (busy-waits) if a write is in progress (seq odd).

        Returns: the current even sequence number.
        """
        spins = 0
        while True:
            seq = self._sequence
            if seq % 2 == 0:         # even: data is consistent
                # smp_rmb() would go here
                return seq
            # Odd: write in progress. In production: cpu_relax().
            # In simulation: yield to allow writer to finish.
            spins += 1
            time.sleep(0.0001)       # simulate spin-wait
        # (unreachable but avoids lint warning)

    # ── Reader retry check ───────────────────────────────────────

    def read_seqretry(self, seq: int) -> bool:
        """
        Check if the read must be retried.
        Returns True if retry needed:
          - sequence changed since read_seqbegin (write occurred)
          - sequence is odd (write still in progress)

        smp_rmb() would go here in C to ensure data reads complete
        before we sample sequence for comparison.
        """
        current = self._sequence
        return current != seq        # covers both changed and odd cases


# ── Demo 1: Basic reader loop ─────────────────────────────────────

def demo_basic():
    print("=" * 60)
    print("DEMO 1: Basic seqlock usage — 1 writer, 2 readers")
    print("=" * 60)

    sl = Seqlock()
    ts = Timestamp()
    results = []
    log = []

    def writer():
        for i in range(3):
            time.sleep(0.05)
            sl.write_seqlock()
            old = ts.copy()
            ts.seconds += 1
            ts.nanoseconds = (ts.nanoseconds + 100_000_000) % 1_000_000_000
            sl.write_sequnlock()
            log.append(f"[W] wrote {ts}  (seq={sl.sequence})")

    def reader(rid):
        for _ in range(6):
            retries = 0
            while True:
                seq = sl.read_seqbegin()
                sec  = ts.seconds
                nsec = ts.nanoseconds
                if not sl.read_seqretry(seq):
                    break
                retries += 1
            results.append((rid, sec, nsec, retries))
            log.append(f"[R{rid}] read {{sec={sec}, ns={nsec}}} "
                       f"retries={retries}")
            time.sleep(0.03)

    wt  = threading.Thread(target=writer)
    rt1 = threading.Thread(target=reader, args=(1,))
    rt2 = threading.Thread(target=reader, args=(2,))

    wt.start(); rt1.start(); rt2.start()
    wt.join();  rt1.join();  rt2.join()

    for entry in sorted(log):
        print(" ", entry)


# ── Demo 2: Torn write detection ──────────────────────────────────

def demo_torn_write():
    """
    Deliberately simulate the torn-write scenario:
    - Reader reads first field, then writer fires, then reader reads second field.
    - seqretry detects the change and forces retry.
    """
    print()
    print("=" * 60)
    print("DEMO 2: Torn write detection simulation")
    print("=" * 60)
    print()

    sl = Seqlock()
    ts = Timestamp(seconds=1000, nanoseconds=999_999_999)
    torn_attempts = []

    # Controlled simulation: pause inside read to allow write to happen
    pause_event  = threading.Event()
    resume_event = threading.Event()
    write_done   = threading.Event()

    def controlled_writer():
        # Wait until reader has read seconds (to inject torn write)
        pause_event.wait()
        sl.write_seqlock()
        ts.seconds     = 1001
        ts.nanoseconds = 0
        sl.write_sequnlock()
        write_done.set()
        resume_event.set()

    def controlled_reader():
        retries = 0
        while True:
            seq  = sl.read_seqbegin()
            sec  = ts.seconds                 # reads 1000 (old)
            # Signal writer to fire now (between our two loads)
            if not pause_event.is_set():
                pause_event.set()
                write_done.wait()             # wait for write to complete
            nsec = ts.nanoseconds             # reads 0 (new!) - TORN!
            torn_attempts.append((sec, nsec, seq, sl.sequence))
            if not sl.read_seqretry(seq):
                break
            retries += 1

        print(f"  Torn attempt detected and discarded:")
        for attempt in torn_attempts[:-1]:
            print(f"    sec={attempt[0]}, nsec={attempt[1]} "
                  f"(seq_start={attempt[2]}, seq_now={attempt[3]}) "
                  f"-> RETRY (torn!)")
        final = torn_attempts[-1]
        print(f"  Final consistent read:")
        print(f"    sec={final[0]}, nsec={final[1]} "
              f"(seq_start={final[2]}, seq_now={final[3]}) -> OK")
        print(f"  Total retries: {retries}")

    wt = threading.Thread(target=controlled_writer)
    rt = threading.Thread(target=controlled_reader)

    wt.start(); rt.start()
    wt.join();  rt.join()

    print()
    print("  Analysis:")
    if torn_attempts and len(torn_attempts) >= 2:
        torn = torn_attempts[0]
        print(f"    Torn read saw: sec={torn[0]}, nsec={torn[1]}")
        print(f"    Correct value: sec=1001, nsec=0")
        if torn[0] != torn[1] // 1_000_000_000:
            print("    This is a logically inconsistent timestamp!")
        print("    seqretry correctly forced a retry.")


# ── Demo 3: Comparison table ──────────────────────────────────────

def demo_comparison():
    print()
    print("=" * 60)
    print("DEMO 3: seqlock vs rwlock vs RCU comparison")
    print("=" * 60)
    print()
    print("  Scenario: update a 64-bit timestamp (seconds + nanoseconds)")
    print()
    header = f"  {'Aspect':<28} {'seqlock':<18} {'rwlock':<18} {'RCU':<18}"
    sep    = "  " + "-" * (len(header) - 2)
    print(header)
    print(sep)

    rows = [
        ("Read path cost",
         "1 seq + data copy",
         "lock + data + unlock",
         "rcu_read_lock (free)"),
        ("Write path cost",
         "2 seq increments",
         "exclusive lock + wait",
         "alloc new copy + GP"),
        ("Writer starvation",
         "IMPOSSIBLE",
         "Possible (reader flood)",
         "IMPOSSIBLE"),
        ("Reader starvation",
         "Possible (write flood)",
         "IMPOSSIBLE",
         "IMPOSSIBLE"),
        ("Read-heavy (1W/10000R)",
         "EXCELLENT",
         "OK (lock overhead)",
         "EXCELLENT"),
        ("Write-heavy (1000W/R)",
         "POOR (many retries)",
         "ACCEPTABLE",
         "POOR (GP cost)"),
        ("Pointer-based data",
         "UNSAFE (UAF risk)",
         "OK",
         "BEST (GP protects)"),
        ("Typical use case",
         "jiffies, TSC, stats",
         "file inode metadata",
         "routing tables, RCU lists"),
        ("Memory overhead",
         "1 unsigned (4 bytes)",
         "1 mutex/rwlock",
         "old+new copy during GP"),
        ("SMP scalability",
         "EXCELLENT (no reader sync)",
         "GOOD",
         "EXCELLENT"),
    ]

    for aspect, seqlock, rwlock, rcu in rows:
        print(f"  {aspect:<28} {seqlock:<18} {rwlock:<18} {rcu:<18}")

    print()
    print("  GP = grace period (time until all pre-existing readers finish)")


# ── Demo 4: Unsafe pointer use ────────────────────────────────────

def demo_pointer_unsafety():
    print()
    print("=" * 60)
    print("DEMO 4: Why seqlock cannot protect pointer-based data")
    print("=" * 60)
    print()
    print("  Scenario: seqlock protecting a linked list head pointer")
    print()
    print("  Reader code (WRONG - do not do this):")
    print("    do {")
    print("        seq = read_seqbegin(&sl);")
    print("        ptr = list->head;       // load pointer")
    print("        val = ptr->value;       // DEREFERENCE <- danger!")
    print("    } while (read_seqretry(&sl, seq));")
    print()
    print("  Failure scenario:")
    print("    t1: Reader loads ptr = list->head = 0xDEAD1000")
    print("    t2: Writer: list->head = new_node; free(0xDEAD1000)")
    print("    t3: 0xDEAD1000 is unmapped / reused by allocator")
    print("    t4: Reader executes ptr->value on freed memory")
    print("        -> segfault, heap corruption, or security exploit")
    print("    t5: read_seqretry returns 1 (too late! crash already happened)")
    print()
    print("  Why integers are different:")
    print("    ts.seconds   -- always valid memory (stack/global)")
    print("    ts.nseconds  -- always valid memory (same struct)")
    print("    Reading a torn value is harmless; retry discards it.")
    print("    Dereferencing a freed pointer is NEVER harmless.")
    print()
    print("  Safe alternatives:")
    print("    Pointer traversal -> use RCU (rcu_dereference + grace period)")
    print("    Locked traversal  -> use rwlock or mutex")


if __name__ == "__main__":
    demo_basic()
    demo_torn_write()
    demo_comparison()
    demo_pointer_unsafety()
```

---

## 6. Dry Run with Multiple Examples

### Example 1: Clean read (no concurrent writer)

```
State: sl.sequence=4 (even), ts={sec=100, ns=500000000}

Reader steps:
  seq = read_seqbegin():
    load sl.sequence = 4  (even, no spin needed)
    smp_rmb()
    return 4

  sec  = ts.seconds      = 100
  nsec = ts.nanoseconds  = 500000000

  read_seqretry(seq=4):
    smp_rmb()
    load sl.sequence = 4
    4 == 4 -> return false (no retry)

Result: {100, 500000000} accepted immediately. 0 retries. Ideal case.
```

### Example 2: Reader arrives during write, spins at read_seqbegin

```
State: sl.sequence=5 (odd — write in progress)

Reader step 1:
  seq = read_seqbegin():
    load sl.sequence = 5  (ODD -> spin)
    ... spin ...
    (writer completes: seq increments to 6)
    load sl.sequence = 6  (even -> proceed)
    return 6

  sec  = ts.seconds      (now reads the freshly written value)
  nsec = ts.nanoseconds  (same)

  read_seqretry(seq=6):
    load sl.sequence = 6
    6 == 6 -> return false

Result: Reader waited for write to finish. Reads consistent data. 0 retries.
```

### Example 3: Reader straddles a write — seqretry fires

```
State: sl.sequence=2 (even), ts={sec=99, ns=900000000}

  seq = read_seqbegin():
    load sl.sequence = 2 (even)
    return 2

  sec  = ts.seconds = 99   <- read BEFORE write

  --- WRITER FIRES HERE ---
  write_seqlock:   sl.sequence = 3 (odd)
  ts.seconds     = 100
  ts.nanoseconds = 0
  write_sequnlock: sl.sequence = 4 (even)

  nsec = ts.nanoseconds = 0   <- read AFTER write (new value)

  Current state: sec=99 (old), nsec=0 (new) -> TORN!

  read_seqretry(seq=2):
    load sl.sequence = 4
    4 != 2 -> return true  (RETRY!)

--- RETRY ---
  seq = read_seqbegin():
    load sl.sequence = 4 (even)
    return 4

  sec  = ts.seconds      = 100  (new, consistent)
  nsec = ts.nanoseconds  = 0    (new, consistent)

  read_seqretry(seq=4):
    load sl.sequence = 4
    4 == 4 -> return false  (success!)

Result: First attempt discarded (torn {99, 0}). Second attempt succeeds ({100, 0}).
        Total retries: 1.
```

### Example 4: Multiple rapid writes — reader retries several times

```
Scenario: writer fires 3 times while reader is looping.

  Attempt 1: seq_start=0 -> write happens -> seq=2 -> retry
  Attempt 2: seq_start=2 -> write happens -> seq=4 -> retry
  Attempt 3: seq_start=4 -> write happens -> seq=6 -> retry
  Attempt 4: seq_start=6 -> no write -> seq=6 -> SUCCESS

Sequence trace:
  t=0: seq=0 (even)
  R: seq_start=0
  t=1: W: seq=1 (odd), write, seq=2
  R: seqretry: 2!=0 -> retry
  R: seq_start=2
  t=2: W: seq=3, write, seq=4
  R: seqretry: 4!=2 -> retry
  R: seq_start=4
  t=3: W: seq=5, write, seq=6
  R: seqretry: 6!=4 -> retry
  R: seq_start=6
  t=4: (no write)
  R: seqretry: 6==6 -> SUCCESS  (3 retries total)

This demonstrates: seqlock is NOT suitable for high write rates.
If writes happen faster than the reader's copy loop, the reader
can retry indefinitely. For high write rates, rwlock or a
wait-free scheme is more appropriate.
```

---

## 7. Complexity Analysis

```
Operation           Time          Notes
──────────────────────────────────────────────────────────────────
write_seqlock()     O(1)          1 atomic increment + fence
write_sequnlock()   O(1)          fence + 1 atomic increment
read_seqbegin()     O(1)+spin     O(1) if no write; O(w) where w
                                  is write duration if write active
read_seqretry()     O(1)          1 atomic load + compare
Full reader loop    O(r)          r = number of retries; r >= 1

Expected retries:
  Let p = probability that a write overlaps a read.
  p = write_duration / read_period (for Poisson write arrivals)
  E[retries] = 1/(1-p)
  
  Example: write takes 10ns, reads happen every 1ms:
    p = 10ns / 1ms = 0.00001
    E[retries] = 1.00001 ≈ 1 retry per 100,000 reads
    This is essentially free overhead.

  Example (bad): write takes 1ms, reads happen every 1ms:
    p = 1ms / 1ms = 1.0
    E[retries] = infinity -> seqlock is unusable!

Memory overhead:
  sizeof(seqlock_t) = sizeof(unsigned) = 4 bytes
  No per-reader state, no reader list, no reference counting.
  Compare: rwlock = 8-32 bytes (kernel spinlock + reader count)
           RCU    = per-CPU state tables + grace period machinery

Cache behavior:
  Writers: one store to sequence (cache-line dirtied, others invalidated)
  Readers: two loads of sequence (read-only if no write in progress)
           -> zero cache-line bouncing between readers
           -> scales perfectly with number of reader cores
  This is the key scalability advantage over rwlock:
    rwlock requires each reader to modify the lock word (increment
    reader count), causing cache-line contention at high reader counts.
```

---

## 8. Follow-up / Optimization

### Q: What is a "sequence counter" (seqcount_t) vs seqlock_t?

```
seqlock_t   = seqcount + embedded spinlock for writer serialization
seqcount_t  = bare sequence counter only; caller provides synchronization

Use seqcount_t when:
  - Only one writer can exist (e.g., per-CPU counter updated only in
    softirq; the softirq itself prevents preemption = implicit lock)
  - You want to avoid the overhead of the embedded spinlock

Linux has both:
  seqcount_t sc;          // raw counter
  seqlock_t  sl;          // counter + spinlock
  write_seqcount_begin(&sc) / write_seqcount_end(&sc)  // no lock
  write_seqlock(&sl)      / write_sequnlock(&sl)       // with lock
```

### Q: What is a "big writer" optimization?

```
If the write critical section is large (many fields to update),
the seqlock's retry cost for readers grows because write_duration
increases. Solutions:

1. Shadow buffer:
   Maintain two copies of the data (double-buffer).
   Writer updates the inactive copy atomically.
   Readers always read the current active copy.
   Seqlock protects only the pointer swap (1 pointer write = fast).

2. Batched writes:
   Accumulate changes, then flush in a single seqlock window.
   Minimize the time sequence is odd.

3. RCU for large structures:
   If data is large and pointer-based, use RCU instead.
   Seqlock is best for small (<= 1 cache line) copyable data.
```

### Q: How does Linux handle the 32-bit overflow of jiffies?

```
jiffies is a uint32_t on 32-bit systems, protected by a seqlock.
It wraps every ~50 days at HZ=1000.

The seqlock is not affected by overflow: it protects the
consistency of the read, not the validity of the value.
Code that uses jiffies must handle wrap-around using time_after(),
time_before() macros which use signed subtraction for comparison.

On 64-bit systems, jiffies_64 is used instead (wraps every ~585 million years).
```

### Q: Can a seqlock protect data larger than a cache line?

```
In theory: yes. In practice: the retry rate increases with data size.

For a 128-byte structure:
  Reader copies 128 bytes (16 × 8-byte loads).
  If any write intersects any of those 16 loads, retry fires.
  The probability of a torn read equals:
    p = write_duration / read_period * (fields / total_fields_written)

Linux uses seqlocks for data structures up to about 2-3 cache lines
(e.g., struct timespec64 = 16 bytes, struct timekeeper internals).
For larger structures, per-cpu variables, or atomic_t counters are used.
```

---

## 9. Connection to Production Code

### Linux `kernel/time/timekeeping.c` and `include/linux/seqlock.h`

The seqlock is the foundation of Linux's high-resolution time subsystem:

```c
// From include/linux/seqlock.h (simplified)

typedef struct {
    seqcount_spinlock_t seqcount;
    spinlock_t          lock;
} seqlock_t;

// Writer path (e.g., in timekeeping_update()):
static void update_fast_timekeeper(struct timekeeper *tk) {
    write_seqlock_irqsave(&tk->lock, flags);
    // Update all timekeeper fields atomically from reader's view:
    tk->tkr_mono.base   = ns_to_ktime(...);
    tk->tkr_mono.xtime_nsec = ...;
    tk->wall_time_sec   = ...;
    write_sequnlock_irqrestore(&tk->lock, flags);
}

// Reader path (e.g., in ktime_get()):
ktime_t ktime_get(void) {
    struct timekeeper *tk = &tk_core.timekeeper;
    unsigned int seq;
    ktime_t base;
    u64 nsecs;

    WARN_ON(timekeeping_suspended);
    do {
        seq   = read_seqcount_begin(&tk_core.seq);
        base  = tk->tkr_mono.base;
        nsecs = timekeeping_get_ns(&tk->tkr_mono);
    } while (read_seqcount_retry(&tk_core.seq, seq));

    return ktime_add_ns(base, nsecs);
}
```

Key observation: `ktime_get()` is called from every `hrtimer` expiry, every network packet timestamp, every I/O completion. The seqlock ensures this is lock-free for readers while allowing the clock interrupt to update the timekeeper atomically.

### Linux `net/core/net_namespace.c` — Network Statistics

```c
// Network device statistics use seqcount for the same pattern:
struct pcpu_sw_netstats {
    u64     rx_packets;
    u64     rx_bytes;
    u64     tx_packets;
    u64     tx_bytes;
    struct u64_stats_sync syncp;   // seqcount inside
};

// Writer (in interrupt context):
u64_stats_update_begin(&stats->syncp);
stats->rx_packets++;
stats->rx_bytes += skb->len;
u64_stats_update_end(&stats->syncp);

// Reader (ethtool stats, /proc/net/dev):
do {
    start = u64_stats_fetch_begin(&stats->syncp);
    rx_p  = stats->rx_packets;
    rx_b  = stats->rx_bytes;
} while (u64_stats_fetch_retry(&stats->syncp, start));
```

### DSP Relevance — QuRT System Timer

In the ADSP subsystem on Hexagon, system time is maintained by a seqlock-style counter protecting the global `system_time` variable:

```c
// Simplified from QuRT internal time management
typedef struct {
    volatile unsigned sequence;
    qurt_time_t       seconds;
    qurt_time_t       sub_second_ticks;
} qurt_time_seqlock_t;

// Updated in timer interrupt (writer):
void QURTK_update_system_time(qurt_time_seqlock_t *ts, qurt_time_t new_time) {
    ts->sequence++;                    // odd: write in progress
    asm volatile("" ::: "memory");     // compiler barrier (= smp_wmb)
    ts->seconds          = new_time >> 32;
    ts->sub_second_ticks = new_time & 0xFFFFFFFF;
    asm volatile("" ::: "memory");     // compiler barrier (= smp_wmb)
    ts->sequence++;                    // even: write done
}

// Read by any thread:
qurt_time_t QURTK_get_time(qurt_time_seqlock_t *ts) {
    unsigned seq;
    qurt_time_t t;
    do {
        while ((seq = ts->sequence) & 1)
            ; // spin if odd
        t = ((qurt_time_t)ts->seconds << 32) | ts->sub_second_ticks;
    } while (ts->sequence != seq);
    return t;
}
```

The same pattern used in Linux's `ktime_get()` appears here at the DSP level. The seqlock is the standard mechanism for exposing a monotonic clock to all software threads with zero reader-side locking overhead — critical on a real-time DSP where predictable read latency is required for audio frame scheduling.

---

*End of Q42 — Seqlock*
