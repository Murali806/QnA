# Q21: Mutex from Scratch Using Compare-and-Swap

**Difficulty:** Hard
**Topic:** Synchronization Primitives, Atomic Operations, Real-Time OS
**Source:** QuRT kernel mutex pattern from `core/kernel/qurt/` — `qurt_mutex_init/lock/unlock`

---

## 1. Problem Statement

Implement a **mutex** (mutual exclusion lock) using only **atomic compare-and-swap (CAS)** — no OS system calls, no hardware-specific intrinsics beyond CAS itself.

**Provide three variants:**

1. **Spinlock mutex** — busy-wait using a CAS loop
2. **Sleep mutex** — yield to the OS on contention, retry after waking
3. **Recursive mutex** — the owning thread can call lock() again without deadlocking; tracks owner thread ID and lock depth

**Operations:**
- `mutex_init(m)` — set up the mutex in unlocked state
- `mutex_lock(m)` — acquire; block until acquired
- `mutex_try_lock(m)` — acquire if free; return false immediately if taken
- `mutex_unlock(m)` — release; undefined behavior if caller does not hold it

**Constraints:**
- Correctness: at most one thread is in the critical section at any time
- No starvation (for sleep mutex): every waiting thread eventually acquires
- Deadlock-freedom: recursive mutex allows re-entry by the same thread
- Memory ordering: `acquire` on lock, `release` on unlock

**Why in the DSP firmware?**
The QuRT RTOS on Qualcomm DSPs uses `qurt_mutex_t` and `qurt_rmutex_t` extensively. The hardware runs multiple threads on the same physical processor (HW threads share one pipeline); context switches happen on explicit yield or blocking calls. Understanding the mutex implementation is essential when debugging priority inversion in audio or sensor processing threads.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   MUTEX BIG-PICTURE FLOW                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Thread T ──▶ mutex_lock(m)                                 │
│                    │                                         │
│                    ▼                                         │
│             ┌──────────────┐    success    ┌──────────────┐  │
│             │ CAS(0 -> 1)  │──────────────▶│  ACQUIRE     │  │
│             │  on m.state  │               │  fence       │  │
│             └──────┬───────┘               └──────┬───────┘  │
│                    │ fail                         │          │
│                    ▼                              ▼          │
│             ┌──────────────┐               ┌──────────────┐  │
│             │ spin / yield │               │  CRITICAL    │  │
│             │ / sleep wait │               │  SECTION     │  │
│             └──────┬───────┘               └──────┬───────┘  │
│                    │                              │          │
│                    └──────retry─────────┐         ▼          │
│                                         │  mutex_unlock(m)   │
│                                         │         │          │
│                                         │         ▼          │
│                                         │  ┌──────────────┐  │
│                                         │  │  RELEASE     │  │
│                                         │  │  store 0     │  │
│                                         │  └──────┬───────┘  │
│                                         │         │          │
│                                         └─────────┘          │
│                                                              │
│  Layered view:                                               │
│    qurt_rmutex_lock ──▶ qurt_mutex_lock ──▶ atomic CAS HW    │
│       (recursion)         (sleep+PI)         (LDXR/STXR)     │
└─────────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ A mutex is just an atomic 0/1 flag plus a memory    │
│ ordering contract — release on unlock pairs with    │
│ acquire on lock to publish all CS writes globally.  │
└─────────────────────────────────────────────────────┘

### What is a Mutex?

A mutex is a flag that at most one thread can "hold" at a time. The invariant:

```
IF mutex is locked THEN exactly one thread T holds it
                       AND all other threads that want it are either
                       spinning, sleeping, or have not yet tried.
```

### What is Compare-and-Swap?

CAS is the fundamental primitive for building lock-free and lock-based synchronization:

```
CAS(address, expected, new_value) -> bool

Atomically:
  if *address == expected:
      *address = new_value
      return true    // we "won" the race
  else:
      return false   // someone else changed *address first
  // The above read-compare-write is ONE uninterruptible hardware operation
```

On x86: `LOCK CMPXCHG`. On ARM: `LDXR/STXR` pair. On QDSP6 (Hexagon): `memw_locked/memw_unlocked`.

### State Machine

```
State 0 = UNLOCKED
State 1 = LOCKED

         CAS(0 -> 1)              CAS(0 -> 1)
UNLOCKED -----------> LOCKED      fails while in LOCKED state
    ^                    |
    |    atomic_store(0) |
    +--------------------+
           (unlock)
```

### Happens-Before and Memory Ordering

Without memory ordering, the CPU and compiler may reorder instructions:

```
Thread P (producer):          Thread C (consumer):
  data = 42;                    while (!locked) {}  // spin
  mutex_unlock(&m);             val = data;         // might read stale data!
```

Reordering could let the CPU execute `val = data` before `data = 42` is visible. The solution:

- `mutex_lock` uses **memory_order_acquire**: no reads/writes in the critical section can be moved before the lock acquisition
- `mutex_unlock` uses **memory_order_release**: no reads/writes in the critical section can be moved after the lock release

The `release` on unlock **synchronizes-with** the `acquire` on the next successful lock — creating a happens-before edge that ensures all writes before unlock are visible after lock.

---

## 3. Visual Walkthrough

### Part A: CAS Atomicity

```
Without CAS (broken non-atomic version):
  Thread 1:  load state (=0)              Thread 2: load state (=0)
  Thread 1:  compare: 0 == 0 ✓            Thread 2: compare: 0 == 0 ✓
  Thread 1:  store state = 1              Thread 2: store state = 1
  BOTH threads think they locked it!  <- BUG: two threads in critical section

With CAS (atomic version):
  Thread 1:  CAS(state, 0, 1) -> SUCCESS  (state becomes 1)
  Thread 2:  CAS(state, 0, 1) -> FAIL     (state was already 1, not 0)
  Only Thread 1 proceeds. Thread 2 retries or sleeps.
```

### Part B: Two Threads Fighting for a Lock

```
Time    Thread 1 (T1)                     Thread 2 (T2)             state
----    --------------------------------   -----------------------   -----
 0      mutex_lock():                                                 0
 1        CAS(state, 0, 1) -> SUCCESS                                 1
 2      [INSIDE critical section]                                      1
 3        work...                          mutex_lock():               1
 4        work...                            CAS(state, 0, 1)->FAIL    1
 5        work...                            cpu_relax(); retry...     1
 6        work...                            CAS(state, 0, 1)->FAIL    1
 7        work...                            cpu_relax(); retry...     1
 8      mutex_unlock():                      CAS(state, 0, 1)->FAIL    1
 9        state = 0 (release store)          CAS(state, 0, 1)->SUCCESS 1->0->1
10      [T1 back to normal code]           [INSIDE critical section]   1
11                                           work...                   1
12                                         mutex_unlock():             1
13                                           state = 0                 0
```

Note at time 9: T1's release store sets state=0, and T2's CAS racing in the same cycle succeeds and sets it to 1 again. The hardware guarantees exactly one CAS wins per cycle.

### Part C: Priority Inversion

```
Three threads: LOW priority, MEDIUM priority, HIGH priority
Scenario: LOW holds the mutex; HIGH is waiting; MEDIUM preempts LOW.

Time  Event
 0    LOW acquires mutex_lock(&m)
 1    LOW executes critical section
 2    HIGH wakes, needs mutex_lock(&m) -> spins/sleeps (blocked)
 3    MEDIUM wakes (does not need mutex), preempts LOW
 4    MEDIUM runs for a long time (5..10)
 5    [HIGH is still waiting; LOW can't run because MEDIUM has CPU]
10    MEDIUM finishes, gives CPU back
11    LOW resumes, finishes critical section, unlocks
12    HIGH finally acquires the lock, proceeds

Problem: HIGH is blocked not because of its own code, but because
LOW (which holds the lock HIGH needs) can't get CPU time due to MEDIUM.
MEDIUM effectively runs at HIGHER priority than HIGH — inverting priorities!

Priority Inheritance Solution:
  When HIGH blocks on a mutex held by LOW:
  - Raise LOW's priority to HIGH's priority temporarily
  - LOW now preempts MEDIUM and runs to completion faster
  - When LOW unlocks, its priority is restored to LOW

QuRT implementation: qurt_rmutex_t tracks the waiting thread's priority
and temporarily boosts the owner. This is why qurt_rmutex_lock() takes
more time than a raw CAS — the scheduler may need to adjust priority queues.
```

### Part D: QURT Recursive Mutex State

```
qurt_rmutex_t internal layout (simplified from qurt headers):

typedef struct {
    qurt_thread_t owner_tid;   // TID of the thread holding the lock (0=unlocked)
    int           lock_count;  // 0=unlocked, 1=locked once, 2=re-locked, ...
    qurt_mutex_t  mutex;       // underlying non-recursive spinlock/sleep mutex
} qurt_rmutex_t;

State transitions:
  Init:     owner_tid=0, lock_count=0

  Lock (T1, first time):
    CAS: if owner_tid == 0 -> set owner_tid = T1.tid, lock_count = 1

  Lock (T1, second time, recursive):
    if owner_tid == current_tid:
        lock_count++          // no CAS needed: we already own it
        return                // no blocking
    else:
        block until free (as normal non-recursive mutex)

  Unlock (T1):
    assert(owner_tid == current_tid)
    lock_count--
    if lock_count == 0:
        owner_tid = 0         // release: other threads can now acquire
        wake up waiters

qurt_rmutex_init/lock/unlock headers:
  core/kernel/qurt/qurt_mutex.h
  core/kernel/qurt/qurt_rmutex.h
```

### Part E: Memory Ordering Picture

```
Without memory ordering (broken):

Producer thread:                Consumer thread:
  buf[0] = data                   mutex_lock(&m)
  buf[1] = more_data              // but CPU may have reordered consumer
  mutex_unlock(&m)                // so it reads buf BEFORE lock completes!
                                  x = buf[0]   // stale!
                                  mutex_unlock(&m)

With memory ordering (correct):

Producer thread:                Consumer thread:
  buf[0] = data                   CAS(state, 0, 1) [ACQUIRE fence]
  buf[1] = more_data              // ACQUIRE prevents buf reads from moving
  RELEASE fence                   // before CAS
  state = 0                       x = buf[0]   // guaranteed fresh
                                  RELEASE fence
                                  state = 0

The RELEASE on P and ACQUIRE on C form a synchronization edge:
  "everything P did before RELEASE is visible to C after ACQUIRE"
```

### Part F: Peterson's Algorithm (2 Threads, No Atomics)

```
Peterson's algorithm provides mutual exclusion for exactly 2 threads
using only two flags and one "turn" variable — no CAS, no atomics beyond
volatile reads/writes.

Variables:
  bool flag[2] = {false, false}   // flag[i]: "thread i wants to enter"
  int  turn    = 0                // whose turn it is to wait

Thread 0's protocol:                Thread 1's protocol:
  flag[0] = true                      flag[1] = true
  turn = 1      // defer to T1         turn = 0      // defer to T0
  while (flag[1] && turn == 1)         while (flag[0] && turn == 0)
      ; // spin                            ; // spin
  // CRITICAL SECTION                  // CRITICAL SECTION
  flag[0] = false                     flag[1] = false

Trace — T0 and T1 both try to enter simultaneously:
  T0: flag[0]=true, turn=1
  T1: flag[1]=true, turn=0     (T1 sets turn AFTER T0, so turn ends up 0)
  T0: while(flag[1] && turn==1): flag[1]=true, turn=0 -> condition FALSE -> ENTER
  T1: while(flag[0] && turn==0): flag[0]=true, turn=0 -> condition TRUE  -> SPIN
  T0: [critical section]
  T0: flag[0]=false
  T1: while(flag[0] && turn==0): flag[0]=false -> condition FALSE -> ENTER
  T1: [critical section]

Why it works:
  - If both threads are in the spin loop, turn can only be 0 or 1 (not both).
  - The thread that last set turn defers to the other.
  - Safety: if both try simultaneously, only one proceeds.
  - Liveness: the spinner will eventually enter (flag of other will be false).

Limitation: Only works for exactly 2 threads. Does not work on modern CPUs
without memory barriers (due to store-buffer reordering); needs a fence
between "flag[i]=true" and "turn=..." in practice.
```

---

## 4. Approach & Algorithm

### CAS-Loop State Machine (Spinlock)

```
            ┌──────────────────────────────────────┐
            │            START                     │
            └──────────────┬───────────────────────┘
                           ▼
                   ┌───────────────┐
                   │ load expected │
                   │   = 0         │
                   └──────┬────────┘
                          ▼
             ┌─────────────────────────┐
             │  CAS(state, 0, 1)       │
             │  acquire on success     │
             └────────┬───────────┬────┘
              success │           │ fail
                      ▼           ▼
             ┌─────────────┐   ┌──────────────┐
             │ ENTER CS    │   │ cpu_relax /  │
             │ (return)    │   │ pause/yield  │
             └──────┬──────┘   └──────┬───────┘
                    ▼                 ▼
             ┌─────────────┐   ┌──────────────┐
             │ work...     │   │ TTAS spin:   │
             │             │   │ load(state)  │
             └──────┬──────┘   │ until == 0   │
                    ▼          └──────┬───────┘
             ┌─────────────┐          │
             │ release     │          │
             │ store 0     │          ▼
             └──────┬──────┘   (loop back to CAS)
                    ▼
                  EXIT
```

### Sleep-Mutex Queue Across 3 Contending Threads

```
Time   T1            T2            T3            state   wait_q
----   -----------   -----------   -----------   -----   ----------
 0     lock OK                                   1       []
 1     work          lock fail     lock fail     1       []
 2     work          sleep_yield   sleep_yield   1       [T2,T3]
 3     unlock                                    0       [T2,T3]
 4                   wake+CAS OK                 1       [T3]
 5                   work          (sleeping)    1       [T3]
 6                   unlock                      0       [T3]
 7                                 wake+CAS OK   1       []
 8                                 work          1       []
 9                                 unlock        0       []

Layout (conceptual FIFO queue protecting starvation-freedom):

  state=1  HEAD->[T2]<->[T3]<-TAIL    (waiters in arrival order)
  unlock pops HEAD, wakes T2, T2 retries CAS, succeeds.
```

### Recursive Mutex Owner+Depth Across Nested Locks

```
Initial   : { owner=0,    depth=0 }
T1 lock   : { owner=T1,   depth=1 }     CAS path
T1 lock   : { owner=T1,   depth=2 }     fast path (owner==me)
T1 lock   : { owner=T1,   depth=3 }     fast path
T1 unlock : { owner=T1,   depth=2 }     just decrement
T1 unlock : { owner=T1,   depth=1 }     just decrement
T1 unlock : { owner=0,    depth=0 }     full release; wake waiters

  ┌──────────────┐
  │ owner: T1    │   (atomic)
  │ depth: N     │   (only owner writes — no atomic needed)
  │ base: spin   │   (held while depth >= 1)
  └──────────────┘
```

### Trace Table: Spinlock CAS Iterations Under Contention

```
| iter | actor | op                  | state_in | state_out | result |
|------|-------|---------------------|----------|-----------|--------|
| 1    | T1    | CAS(0,1)            | 0        | 1         | win    |
| 2    | T2    | CAS(0,1)            | 1        | 1         | fail   |
| 3    | T2    | pause; load==1      | 1        | 1         | spin   |
| 4    | T2    | CAS(0,1)            | 1        | 1         | fail   |
| 5    | T1    | release store 0     | 1        | 0         | ok     |
| 6    | T2    | load==0; CAS(0,1)   | 0        | 1         | win    |
| 7    | T2    | release store 0     | 1        | 0         | ok     |
```

### Mini-Example: Try-Lock Failure Path

```
Cache: state=1 (held by T1)
T2 calls spinlock_try_lock(m):
  expected=0
  CAS(state=1, expected=0, new=1)
    actual = 1, expected = 0  ->  not equal -> FAIL
    expected updated to 1 (irrelevant, we discard)
  return false
T2 immediately handles failure (e.g., skip work, retry later)
No spinning, no syscall — bounded latency.
```

### Edge Case: Holder Descheduled, Priority Inversion

```
Threads:  L=low(holds m), M=medium(no lock), H=high(needs m)

Time  CPU  Event
 0    L    L acquires m
 1    L    L runs CS
 2    -    L preempted off-CPU by scheduler
 3    H    H wakes, calls mutex_lock(m), blocks on m
 4    M    M wakes (no lock needed) -> runs because L scheduled out
 5    M    M loops on CPU; H still blocked, L still blocked behind M
 ...  M    inversion: M effectively at priority of H
10    M    M finishes
11    L    L resumes, finishes CS, unlocks m
12    H    H acquires, runs

Resolution (priority inheritance):
  Step 3: scheduler boosts L to H's priority while H waits on m.
  Step 4: L runs (preempts M), finishes CS quickly.
  Step 5: H unblocks, runs at its real priority.
```

### Sequence/Timeline: 2 Threads Racing for Spinlock (CAS Attempts)

```
   T1 │CAS─OK│ work ── work ── work ──REL│
      ▼      ▼                          ▼
  ────●──────●──────────────────────────●─────────────▶ time
                        ▲     ▲     ▲   ▲      ▲
                    CAS-X CAS-X CAS-X CAS-OK   REL
                        │     │     │     │      │
   T2 │spin──spin──spin──spin──CAS─OK│ work ──REL│

Legend: CAS-OK = won; CAS-X = lost; REL = release store 0
```

### Sequence/Timeline: Priority Inversion vs. Inheritance

```
Priority inversion (no PI):
  L: ##CS#####################done#
  M:        MMMMMMMMMMMMMMMM
  H:    H?......(blocked on m)......H!
                                    ^ H finally runs (very late)

With priority inheritance:
  L: ##CS#####done#
  M:        ......(preempted)......MMMM
  H:    H?..H! (acquires after L's brief boosted run)
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Priority inversion is solved by inheritance:        │
│ the holder temporarily borrows the waiter's         │
│ priority so mid-priority threads cannot starve it.  │
└─────────────────────────────────────────────────────┘

### Comparison Table: Lock Variants

```
| Variant    | Wait     | Fairness | Cache Traffic | Best For        |
|------------|----------|----------|---------------|-----------------|
| Spinlock   | busy     | none     | O(N^2)        | <100 ns CS      |
| Sleeping   | block OS | depends  | O(1)          | long CS         |
| Ticket     | busy     | FIFO     | O(N^2)        | fairness req    |
| MCS        | busy     | FIFO     | O(N) /local   | many cores      |
```

Tradeoffs:
- Spinlock: lowest single-thread latency; pathological under contention
- Sleeping mutex: scheduler overhead; ideal for >1us critical sections
- Ticket lock: FIFO via per-thread ticket counter; still global cache line
- MCS: each thread spins on its own cache line; scales to dozens of cores

## 4. Approach & Algorithm (continued)

```
SPINLOCK MUTEX:
  state: 0 = unlocked, 1 = locked
  lock:   loop { if CAS(state, 0, 1) succeeds: break; cpu_relax(); }
  unlock: atomic_store(state, 0, RELEASE)

SLEEP MUTEX:
  lock:   loop { if CAS(state, 0, 1) succeeds: break; yield_or_sleep(); }
  unlock: atomic_store(state, 0, RELEASE); wake_one_waiter()

RECURSIVE MUTEX:
  state: { owner_tid, lock_count }
  lock:   if owner == current_tid: count++; return  (already ours)
          else: CAS until we set owner=current_tid, count=1
  unlock: assert owner==current_tid; count--; if count==0: release
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <stdatomic.h>
#include <stdbool.h>
#include <stdint.h>
#include <pthread.h>   /* pthread_self() for thread ID          */
#include <sched.h>     /* sched_yield() for sleep mutex         */
#include <stdio.h>
#include <assert.h>

/* ================================================================
 * VARIANT 1: SPINLOCK MUTEX
 * Best when critical sections are very short (< ~100 ns).
 * Wastes CPU cycles while spinning — bad if lock is held long.
 * ================================================================ */

typedef struct {
    atomic_int state;   /* 0 = unlocked, 1 = locked             */
} spinlock_t;

static inline void spinlock_init(spinlock_t *m) {
    atomic_init(&m->state, 0);
}

static inline void spinlock_lock(spinlock_t *m) {
    int expected;
    for (;;) {
        expected = 0;
        /* Try to atomically change 0 -> 1.
         * compare_exchange_weak: allowed to fail spuriously (but loops anyway).
         * compare_exchange_strong: guaranteed to succeed if *state == expected.
         * Here we use strong because we want exactly one attempt per iteration. */
        if (atomic_compare_exchange_strong_explicit(
                &m->state,
                &expected,       /* if *state == expected (0) ...    */
                1,               /* ... set *state = 1               */
                memory_order_acquire,   /* success: acquire fence    */
                memory_order_relaxed))  /* failure: no fence needed  */
        {
            return;  /* we got the lock                              */
        }
        /* Spin hint: pause (x86) or yield (ARM) to reduce power
         * and allow the other hyperthread to make progress.         */
#if defined(__x86_64__) || defined(__i386__)
        __asm__ volatile("pause" ::: "memory");
#elif defined(__aarch64__) || defined(__arm__)
        __asm__ volatile("yield" ::: "memory");
#endif
        /* Optionally: read state without CAS to avoid cache-line
         * contention (write-invalidate on failed CAS is expensive): */
        while (atomic_load_explicit(&m->state, memory_order_relaxed) != 0)
            ;  /* cheap read loop until we see a possible window     */
    }
}

static inline bool spinlock_try_lock(spinlock_t *m) {
    int expected = 0;
    return atomic_compare_exchange_strong_explicit(
        &m->state, &expected, 1,
        memory_order_acquire, memory_order_relaxed);
}

static inline void spinlock_unlock(spinlock_t *m) {
    /* RELEASE: all writes in critical section are visible before
     * the next thread's ACQUIRE sees state == 0.                    */
    atomic_store_explicit(&m->state, 0, memory_order_release);
}


/* ================================================================
 * VARIANT 2: SLEEP MUTEX (yield on contention)
 * Uses sched_yield() — real implementation would use futex on Linux
 * or qurt_thread_sleep() on DSP.
 * ================================================================ */

typedef struct {
    atomic_int state;   /* 0=unlocked, 1=locked                  */
} sleep_mutex_t;

static inline void sleep_mutex_init(sleep_mutex_t *m) {
    atomic_init(&m->state, 0);
}

static inline void sleep_mutex_lock(sleep_mutex_t *m) {
    int expected;
    for (;;) {
        expected = 0;
        if (atomic_compare_exchange_strong_explicit(
                &m->state, &expected, 1,
                memory_order_acquire, memory_order_relaxed))
            return;

        /* Give up the CPU: other threads get a chance to run.
         * On QURT DSP: qurt_thread_sleep(1) or qurt_sem_wait().   */
        sched_yield();
    }
}

static inline void sleep_mutex_unlock(sleep_mutex_t *m) {
    atomic_store_explicit(&m->state, 0, memory_order_release);
    /* On Linux with futex: futex_wake(1) here.
     * On QURT: signal a condition variable or semaphore.           */
}


/* ================================================================
 * VARIANT 3: RECURSIVE MUTEX
 * Allows the SAME thread to lock multiple times.
 * Tracks owner thread ID and nesting depth.
 * ================================================================ */

typedef struct {
    atomic_uintptr_t owner;   /* thread ID of owner, 0 if unlocked  */
    int              depth;   /* re-entrancy depth (not atomic:      */
                              /* only owner writes this)             */
    spinlock_t       base;    /* underlying lock for first entry     */
} rmutex_t;

/* Portable thread ID as uintptr_t */
static inline uintptr_t current_tid(void) {
    return (uintptr_t)pthread_self();
}

static inline void rmutex_init(rmutex_t *m) {
    atomic_init(&m->owner, 0);
    m->depth = 0;
    spinlock_init(&m->base);
}

static inline void rmutex_lock(rmutex_t *m) {
    uintptr_t me = current_tid();

    /* Fast path: we already own it. No atomic needed — only we can
     * write depth (and owner already reflects us).                  */
    if (atomic_load_explicit(&m->owner, memory_order_relaxed) == me) {
        m->depth++;   /* re-entrant lock: just increment depth       */
        return;
    }

    /* Slow path: acquire the underlying lock.                       */
    spinlock_lock(&m->base);

    /* Now we hold the base lock; record ownership.
     * RELEASE so future ACQUIRE on owner load sees depth correctly. */
    atomic_store_explicit(&m->owner, me, memory_order_release);
    m->depth = 1;
}

static inline bool rmutex_try_lock(rmutex_t *m) {
    uintptr_t me = current_tid();
    if (atomic_load_explicit(&m->owner, memory_order_relaxed) == me) {
        m->depth++;
        return true;
    }
    if (!spinlock_try_lock(&m->base)) return false;
    atomic_store_explicit(&m->owner, me, memory_order_release);
    m->depth = 1;
    return true;
}

static inline void rmutex_unlock(rmutex_t *m) {
    assert(atomic_load_explicit(&m->owner, memory_order_relaxed)
           == current_tid());   /* caller must be owner             */

    m->depth--;
    if (m->depth > 0)
        return;   /* still locked at outer level(s)                  */

    /* Full release: clear owner first (so new owner's rmutex_lock
     * can set it), then release base lock.                          */
    atomic_store_explicit(&m->owner, 0, memory_order_release);
    spinlock_unlock(&m->base);
}


/* ================================================================
 * PETERSON'S ALGORITHM (2 threads only, no CAS)
 * ================================================================ */

/* Must be declared volatile to prevent compiler from caching reads. */
volatile int pet_flag[2] = {0, 0};
volatile int pet_turn    = 0;

/* thread_id must be 0 or 1 */
static inline void peterson_lock(int tid) {
    int other = 1 - tid;
    pet_flag[tid] = 1;                    /* "I want in"             */
    pet_turn      = other;                /* "but you go first"      */
    /* Full memory barrier: flag and turn writes must be visible
     * to the other thread before we enter the spin check.           */
    atomic_thread_fence(memory_order_seq_cst);
    while (pet_flag[other] && pet_turn == other)
        ;   /* spin until other is not interested OR it's our turn   */
}

static inline void peterson_unlock(int tid) {
    pet_flag[tid] = 0;   /* "I'm done"                               */
}


/* ================================================================
 * Demo / test
 * ================================================================ */
#include <pthread.h>

static spinlock_t  g_spin = { .state = ATOMIC_VAR_INIT(0) };
static long        g_counter = 0;

static void *worker(void *arg) {
    int n = *(int *)arg;
    for (int i = 0; i < 100000; i++) {
        spinlock_lock(&g_spin);
        g_counter++;               /* protected critical section      */
        spinlock_unlock(&g_spin);
    }
    return NULL;
}

int main(void) {
    pthread_t t[4];
    int args[4] = {0, 1, 2, 3};
    for (int i = 0; i < 4; i++) pthread_create(&t[i], NULL, worker, &args[i]);
    for (int i = 0; i < 4; i++) pthread_join(t[i], NULL);
    printf("counter = %ld (expected 400000)\n", g_counter);

    /* Recursive mutex test */
    rmutex_t rm;
    rmutex_init(&rm);
    rmutex_lock(&rm);   /* depth=1 */
    rmutex_lock(&rm);   /* depth=2 (re-entrant, no deadlock) */
    rmutex_lock(&rm);   /* depth=3 */
    rmutex_unlock(&rm); /* depth=2 */
    rmutex_unlock(&rm); /* depth=1 */
    rmutex_unlock(&rm); /* depth=0, fully released */
    printf("Recursive mutex test: passed (no deadlock)\n");
    return 0;
}
```

### Python Implementation

```python
import threading
import time
from typing import Optional


# ------------------------------------------------------------------ #
# VARIANT 1: Spinlock using threading.Event as a cheap CAS surrogate #
# Python does not expose CAS directly, but we can simulate the       #
# semantics using GIL-protected operations.                          #
# ------------------------------------------------------------------ #

class Spinlock:
    """
    Simulates a spinlock.  In CPython under the GIL, bytecode
    operations are atomic at the instruction level, but NOT across
    multiple bytecode ops.  We use a threading.Lock as the CAS
    primitive (threading.Lock IS implemented with a real OS mutex,
    but it illustrates the interface; replace with ctypes CAS for
    true lock-free behavior).
    """

    def __init__(self):
        self._lock = threading.Lock()

    def lock(self):
        """Busy-wait until acquired."""
        while not self._lock.acquire(blocking=False):
            # cpu_relax() equivalent: yield the GIL briefly
            time.sleep(0)   # or pass; in production use os.sched_yield()

    def try_lock(self) -> bool:
        return self._lock.acquire(blocking=False)

    def unlock(self):
        self._lock.release()

    def __enter__(self):
        self.lock()
        return self

    def __exit__(self, *_):
        self.unlock()


# ------------------------------------------------------------------ #
# VARIANT 2: Sleep mutex — yield on failure rather than busy-wait    #
# ------------------------------------------------------------------ #

class SleepMutex:
    """
    Like Spinlock but calls time.sleep() on contention instead of
    spinning, reducing CPU usage at the cost of higher latency.
    """

    def __init__(self, sleep_interval: float = 0.0001):
        self._lock  = threading.Lock()
        self._sleep = sleep_interval

    def lock(self):
        while not self._lock.acquire(blocking=False):
            time.sleep(self._sleep)   # yield; OS schedules other threads

    def try_lock(self) -> bool:
        return self._lock.acquire(blocking=False)

    def unlock(self):
        self._lock.release()


# ------------------------------------------------------------------ #
# VARIANT 3: Recursive Mutex                                         #
# Tracks owner thread ID and re-entrancy depth.                      #
# ------------------------------------------------------------------ #

class RecursiveMutex:
    """
    Allows the same thread to lock() multiple times.
    Must call unlock() the same number of times.
    """

    def __init__(self):
        self._base_lock = threading.Lock()    # underlying primitive
        self._owner: Optional[int] = None     # thread ident of owner
        self._depth: int = 0                  # re-entrancy depth

    def lock(self):
        me = threading.current_thread().ident

        # Fast path: re-entrant call by the current owner
        if self._owner == me:
            self._depth += 1    # protected: only owner can be here
            return

        # Slow path: compete for the base lock
        self._base_lock.acquire()            # blocks until free
        # We now own the base lock exclusively
        self._owner = me
        self._depth = 1

    def try_lock(self) -> bool:
        me = threading.current_thread().ident
        if self._owner == me:
            self._depth += 1
            return True
        if not self._base_lock.acquire(blocking=False):
            return False
        self._owner = me
        self._depth = 1
        return True

    def unlock(self):
        me = threading.current_thread().ident
        assert self._owner == me, "unlock() called by non-owner"
        self._depth -= 1
        if self._depth == 0:
            self._owner = None         # clear owner before releasing base lock
            self._base_lock.release()  # allows waiting threads to proceed

    def __enter__(self):
        self.lock()
        return self

    def __exit__(self, *_):
        self.unlock()


# ------------------------------------------------------------------ #
# PETERSON'S ALGORITHM — pure Python, 2 threads only                 #
# ------------------------------------------------------------------ #

class PetersonLock:
    """
    Peterson's mutual exclusion for exactly 2 threads.
    Thread 0 calls lock(0)/unlock(0); Thread 1 calls lock(1)/unlock(1).
    No OS primitives used — only shared variables.
    """

    def __init__(self):
        self.flag = [False, False]  # flag[i]: thread i wants to enter
        self.turn = 0               # whose turn to yield

    def lock(self, tid: int):
        other = 1 - tid
        self.flag[tid] = True           # signal intent
        self.turn      = other          # defer to the other thread
        # Memory barrier equivalent: the Python assignment above is
        # visible to the other thread under the GIL.
        while self.flag[other] and self.turn == other:
            pass   # busy-wait: other wants in AND it's their turn

    def unlock(self, tid: int):
        self.flag[tid] = False          # release intent

    def is_locked_by(self, tid: int) -> bool:
        return self.flag[tid]


# ------------------------------------------------------------------ #
# Demo and verification                                              #
# ------------------------------------------------------------------ #

def demo_spinlock():
    """Two threads increment a shared counter 500k times each."""
    lock    = Spinlock()
    counter = [0]    # mutable container (Python int is immutable)

    def worker():
        for _ in range(500_000):
            with lock:
                counter[0] += 1

    t1 = threading.Thread(target=worker)
    t2 = threading.Thread(target=worker)
    t1.start(); t2.start()
    t1.join();  t2.join()
    assert counter[0] == 1_000_000, f"Expected 1000000, got {counter[0]}"
    print(f"Spinlock demo: counter = {counter[0]} (correct)")


def demo_recursive():
    """Same thread locks 3 times without deadlock."""
    rm = RecursiveMutex()
    rm.lock()    # depth=1
    rm.lock()    # depth=2, same thread, no block
    rm.lock()    # depth=3
    assert rm._depth == 3
    rm.unlock()  # depth=2
    rm.unlock()  # depth=1
    rm.unlock()  # depth=0, fully released
    assert rm._owner is None
    print("Recursive mutex demo: no deadlock, passed")


def demo_peterson():
    """Two threads exchange access 100k times using Peterson's algorithm."""
    pete    = PetersonLock()
    results = []

    def thread0():
        for _ in range(50):
            pete.lock(0)
            results.append('T0')
            pete.unlock(0)

    def thread1():
        for _ in range(50):
            pete.lock(1)
            results.append('T1')
            pete.unlock(1)

    t0 = threading.Thread(target=thread0)
    t1 = threading.Thread(target=thread1)
    t0.start(); t1.start()
    t0.join();  t1.join()

    # Verify: no two consecutive entries from the same thread
    # (not guaranteed by Peterson, but no T0/T1 overlap)
    print(f"Peterson demo: {len(results)} entries, first 10: {results[:10]}")


def demo_priority_inversion_trace():
    """
    Illustrate priority inversion timeline with sleep_mutex.
    (Sleep times simulate priority levels.)
    """
    m      = SleepMutex()
    events = []

    def low_priority():
        m.lock()
        events.append("LOW acquired")
        time.sleep(0.05)   # simulates long critical section
        m.unlock()
        events.append("LOW released")

    def medium_priority():
        time.sleep(0.005)              # wakes up a little after LOW
        events.append("MEDIUM running (no lock needed)")
        time.sleep(0.04)              # runs for a while, blocking LOW indirectly
        events.append("MEDIUM done")

    def high_priority():
        time.sleep(0.01)              # wakes up after LOW+MEDIUM
        events.append("HIGH waiting for lock")
        m.lock()
        events.append("HIGH acquired (late!)")
        m.unlock()

    threads = [
        threading.Thread(target=low_priority),
        threading.Thread(target=medium_priority),
        threading.Thread(target=high_priority),
    ]
    for t in threads: t.start()
    for t in threads: t.join()

    print("\nPriority inversion event log:")
    for e in events:
        print(f"  {e}")


if __name__ == "__main__":
    demo_spinlock()
    demo_recursive()
    demo_peterson()
    demo_priority_inversion_trace()
```

---

## 6. Dry Run — Full Examples

### Example 1: Spinlock — Two Threads Racing

```
Initial: state = 0 (unlocked)

Timeline (arbitrary interleaving):

Step  Thread A                           Thread B            state
----  ---------------------------------  ------------------  -----
 1    CAS(state, expected=0, new=1)                          0
      -> expected==state? 0==0: YES
      -> state=1, return true
      LOCK ACQUIRED                                          1
 2    [critical section: work...]        CAS(state, 0, 1)    1
                                         -> 0==1? NO, FAIL
                                         expected updated=1
 3    [critical section...]              cpu_relax(), retry  1
 4    [critical section...]              CAS(state, 0, 1)    1
                                         -> 0==1? NO, FAIL   1
 5    state=0 (RELEASE store)            CAS(state, 0, 1)    0->1
      LOCK RELEASED                      -> 0==0? YES, WIN
                                         LOCK ACQUIRED       1
 6    [back to normal code]              [critical section]  1
 7                                       state=0 (RELEASE)   0
```

Key insight: Step 5 — the RELEASE store (state=0) by A and B's CAS are atomic with respect to each other. Only one of them can see state=0; the CAS is either "all or nothing".

### Example 2: Recursive Mutex — Re-entrant Call

```
Thread T (ident=1001):

rmutex_lock(m):               owner=0, depth=0
  me = 1001
  owner == me? 0 == 1001: NO
  spinlock_lock(m.base)       acquires underlying lock
  m.owner = 1001, depth = 1   state: {owner=1001, depth=1}
  return

rmutex_lock(m):               [re-entrant call, same thread]
  me = 1001
  owner == me? 1001 == 1001: YES
  depth++ -> depth = 2        state: {owner=1001, depth=2}
  return immediately          [NO spinlock_lock called]

rmutex_lock(m):               [third level]
  depth++ -> depth = 3        state: {owner=1001, depth=3}

rmutex_unlock(m):
  me == owner: 1001 == 1001: OK
  depth-- -> depth = 2        state: {owner=1001, depth=2}
  depth > 0: return           [base lock NOT released yet]

rmutex_unlock(m):
  depth-- -> depth = 1        state: {owner=1001, depth=1}

rmutex_unlock(m):
  depth-- -> depth = 0        state: {owner=0, depth=0}
  owner = 0
  spinlock_unlock(m.base)     [now other threads can acquire]
  return
```

### Example 3: Peterson's Algorithm — Both Threads Simultaneous

```
Initial: flag[0]=false, flag[1]=false, turn=0

T0 and T1 start at exactly the same moment:

Step   T0                            T1                     flag[0]  flag[1]  turn
----   ----------------------------  ---------------------  -------  -------  ----
 1     flag[0] = true                flag[1] = true         true     true     0
 2     turn = 1                      turn = 0               true     true     0
       [T0 sets turn=1]              [T1 sets turn=0]
       [final value of turn = 0,     [since T1 wrote last]
        because T1 wrote LAST]

       (if T0 wrote last: turn=1, opposite symmetry)

Assuming turn=0 (T1 wrote last):

 3     while(flag[1] && turn==1):     while(flag[0] && turn==0):
         flag[1]=true: YES              flag[0]=true: YES
         turn==1? turn=0: NO           turn==0? turn=0: YES
         condition: FALSE               condition: TRUE -> SPIN
       ENTER critical section          [spinning...]

 4     [critical section]             [spinning: flag[0]=true, turn=0]

 5     flag[0] = false               [spinning: flag[0]=false now]
       LEAVE critical section          condition: FALSE -> ENTER
                                      [critical section]

 6                                    flag[1] = false
                                      LEAVE critical section

Result: T0 and T1 never overlap. MUTUAL EXCLUSION maintained. ✓

If turn had been 1 (T0 wrote last), T1 would have entered first:
  T1 checks: flag[0]=true, turn==1? YES -> spins
  T0 checks: flag[1]=true, turn==1: YES -> FALSE -> enters
  Symmetric result.
```

---

## 7. Complexity Analysis

| Operation          | Spinlock       | Sleep Mutex     | Recursive Mutex       |
|--------------------|----------------|-----------------|----------------------|
| lock (uncontended) | O(1)           | O(1)            | O(1)                 |
| lock (contested)   | O(N * spin)    | O(context switch) | O(N * spin)         |
| unlock             | O(1)           | O(1) + wake     | O(1) amortized       |
| try_lock           | O(1)           | O(1)            | O(1)                 |
| Space              | 4 bytes        | 4 bytes + waiter list | ~24 bytes       |

**Scalability:**
- Spinlock: degrades badly under high contention (N threads spinning = N-1 CPU cores wasted)
- Sleep mutex: scales better; only O(1) threads run; rest sleep in the OS scheduler
- Recursive mutex: adds a TID comparison and depth counter; negligible overhead for the common uncontested case

---

## 8. Follow-up / Optimization

### A. Test-and-Test-and-Set (TTAS)

The naive spinlock calls CAS in a tight loop. Each failing CAS generates a bus-write transaction (to mark the cache line as modified), flooding the memory bus. TTAS avoids this:

```c
void spinlock_lock_ttas(spinlock_t *m) {
    for (;;) {
        // Phase 1: Cheap read-only spin until we see a 0
        while (atomic_load_explicit(&m->state, memory_order_relaxed) != 0)
            ; // read-only: no bus write, stays in L1 cache
        // Phase 2: Try CAS once (generates bus write only on apparent unlock)
        int expected = 0;
        if (atomic_compare_exchange_weak_explicit(
                &m->state, &expected, 1,
                memory_order_acquire, memory_order_relaxed))
            return;
        // If CAS failed (lost race), go back to Phase 1
    }
}
```

### B. Exponential Backoff

Under very high contention, multiple threads spinning simultaneously all see state=0 at the same moment and race. Exponential backoff reduces thundering herd:

```c
int delay = 1;
while (!try_lock(m)) {
    for (int i = 0; i < delay; i++) cpu_relax();
    delay = delay < 1024 ? delay * 2 : 1024;
}
```

### C. MCS Lock (Mellor-Crummey/Scott)

The MCS lock gives each waiting thread its own private spin variable. Cache traffic drops from O(N^2) to O(N) because each thread spins on its own node, not on the shared state variable.

### D. Futex (Linux) / qurt_cond (QURT)

A production sleep mutex uses `futex(FUTEX_WAIT)` on Linux to put the thread to sleep in the kernel with zero polling — only woken by `futex(FUTEX_WAKE)` in unlock. On QURT, `qurt_cond_wait()` provides equivalent semantics.

---

## 9. Connection to Production Code

**Source files:**
- `core/kernel/qurt/qurt_mutex.h` — `qurt_mutex_t` type and `qurt_mutex_init/lock/unlock/try_lock`
- `core/kernel/qurt/qurt_rmutex.h` — `qurt_rmutex_t` type and `qurt_rmutex_init/lock/unlock`

Key fields in the QURT recursive mutex (from the header):

```c
// From qurt_rmutex.h (simplified)
typedef union {
    unsigned long long raw;
    struct {
        unsigned int owner;     // TID of owning thread (0=free)
        unsigned int count;     // recursion depth
    };
} qurt_rmutex_t;

// Initialization:
static inline void qurt_rmutex_init(qurt_rmutex_t *lock) {
    lock->raw = 0;   // owner=0, count=0
}

// Lock: calls into QuRT kernel (qurt_rmutex_lock_impl)
// Kernel checks: if owner==current_tid -> count++
//                else: deschedule, wait for owner==0, set owner=current_tid, count=1
```

The QURT kernel uses **priority inheritance** inside `qurt_rmutex_lock`: when a high-priority thread blocks on a mutex held by a lower-priority thread, the kernel temporarily raises the holder's priority to prevent medium-priority threads from running ahead of the mutex holder. This is implemented in the QuRT scheduler as a "priority donation chain" that can be several levels deep.

The spinlock variant (for very short critical sections in ISR-safe code) uses `qurt_pimutex_t` — a plain non-recursive spinlock with no priority inheritance, appropriate for sub-microsecond critical sections in interrupt handlers.
