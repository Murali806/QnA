# Q40: RCU Grace Period — Lock-Free Reads, Quiescent State, and Safe Reclamation

**Difficulty:** Hard
**Topic:** RCU, lock-free reads, grace period, quiescent state
**Source:** Linux `kernel/rcu/tree.c` — `synchronize_rcu()`, `rcu_read_lock()`, `call_rcu()`

---

## 1. Problem Statement

**Read-Copy-Update (RCU)** is a synchronization mechanism that allows reads to be completely lock-free and wait-free, while writes incur a deferred-reclamation cost. A writer publishes a new version of a data structure atomically, then waits for a **grace period** before freeing the old version. The grace period ends when every CPU has passed through at least one **quiescent state** (a point where it cannot possibly hold a reference to the old data).

**Implement a simplified RCU-protected singly-linked list:**

1. `rcu_read_lock()` / `rcu_read_unlock()` — mark the beginning and end of a read-side critical section.
2. `list_replace_rcu(old_node, new_node)` — atomically replace one node in the list with a new one (writer path).
3. `synchronize_rcu()` — wait until all CPUs have each passed through at least one quiescent state since the writer published the new version.
4. `call_rcu(head, func)` — asynchronous variant: register a callback to be invoked after the grace period completes, instead of blocking.

**Simulate a 4-CPU system** with 3 reader threads and 1 writer thread. Show:
- The timeline of reader critical sections across CPUs.
- When the grace period starts and ends.
- When it is safe to free the old node.

**Answer the following five questions** as part of your explanation:

(a) Why does `rcu_read_lock()` disable preemption rather than acquire a lock?
(b) What is a "quiescent state" and why does a context switch constitute one?
(c) Why does `rcu_assign_pointer()` need a memory barrier?
(d) `call_rcu` vs `synchronize_rcu` — when should you use each?
(e) How does RCU differ from a reader-writer lock for read-heavy workloads?

**Constraints:**
- Reads must never block, spin, or acquire any lock.
- The old node must not be freed until the grace period is complete.
- The implementation must be correct in the presence of concurrent readers that started *before* the writer published the new version.

**Why does this matter in DSP firmware?**
While QuRT on the Hexagon DSP does not implement RCU (it uses spinlocks and semaphores), the AP-side Linux kernel uses RCU extensively in paths that interact with DSP IPC: the network socket lookup table, the module reference count, and the `fastrpc` process table are all RCU-protected. Debugging a use-after-free in an RCU-protected structure requires understanding grace periods and quiescent states. Additionally, userspace RCU (liburcu) is sometimes used in DSP-adjacent daemon code.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
   ┌──────────────────────────────────────────────────────────────┐
   │                  RCU GRACE-PERIOD PIPELINE                   │
   └──────────────────────────────────────────────────────────────┘

   READER PATH (zero-cost, per-CPU):
   ┌──────────────────┐      ┌──────────────────┐
   │ rcu_read_lock()  │ ──▶ │ rcu_dereference  │
   │ = preempt_disable│      │ (gptr) — load    │
   │ NO atomic op     │      │ with deps barrier│
   └──────────────────┘      └─────────┬────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │ use(p->fields)   │
                              │ inside critical  │
                              │ section (no      │
                              │ blocking calls)  │
                              └─────────┬────────┘
                                        │
                              ┌─────────▼────────┐
                              │ rcu_read_unlock()│
                              │ = preempt_enable │
                              └──────────────────┘

   WRITER PATH:
   ┌──────────────┐  ┌──────────────────┐  ┌──────────────────┐
   │ allocate +   │─▶│ rcu_assign_      │─▶│ synchronize_rcu()│
   │ init new obj │  │ pointer(gptr,new)│  │ — block until    │
   │ (private)    │  │ smp_wmb + store  │  │ all CPUs hit a   │
   └──────────────┘  └──────────────────┘  │ quiescent state  │
                                           └──────────┬───────┘
                                                      ▼
                                           ┌──────────────────┐
                                           │ kfree(old)       │
                                           │ — provably no    │
                                           │ readers remain   │
                                           └──────────────────┘
   OR (non-blocking):
   ┌──────────────┐  ┌──────────────────┐  ┌──────────────────┐
   │ writer       │─▶│ call_rcu(&old->  │─▶│ rcuop/N kthread  │
   │ continues    │  │ rcu_head, kfree) │  │ runs callback    │
   │ immediately  │  │ — register only  │  │ after GP elapses │
   └──────────────┘  └──────────────────┘  └──────────────────┘
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ RCU shifts the entire synchronization cost from     │
   │ readers to writers: readers pay zero atomic ops,    │
   │ but writers must wait a grace period (typically     │
   │ 10–50 ms) before reclaiming old memory.             │
   └─────────────────────────────────────────────────────┘

### 2.0.1 State-evolution: 4-CPU timeline with R-boxes and grace period

```
Legend:  [R...]  reader critical section on that CPU
         |QS|    quiescent state observed (context switch / idle / user)
         ─▶      time flowing right
         ▼       writer event

   t (ms):  0    1    2    3    4    5    6    7    8    9    10
            │    │    │    │    │    │    │    │    │    │    │
                          ▼
   Writer:               publish
            ─────────────[rcu_assign_pointer]─────────────[free old]
                          │                                   ▲
                          └──────── grace period ─────────────┘
                          ╞═══════════════════════════════════╡
                          GP starts                       GP ends
                          (target_gp = N)            all 4 CPUs reported QS

   CPU 0: ┃[R]│QS│             [R..R]│QS│
                                                                ▲ already QS

   CPU 1: ┃    [R..R]│QS│                          [R]│QS│
                                                                ▲ already QS

   CPU 2: ┃         │QS│ (idle)        [R..]│QS│
                                              ▲ first QS AFTER publish
                                                          → eligible

   CPU 3: ┃              [R........R]│QS│
                                       ▲ first QS AFTER publish
                                                ← bottleneck CPU
                                                  GP cannot end until here

   Observation: the grace period is bounded by the LAST CPU to
   pass through a quiescent state AFTER the publish point.
   Here CPU 3 is the slowest; the writer waits until t≈6.5 ms.

   Note: a CPU executing in user space, in idle, or undergoing a
   context switch is automatically in a QS for kernel RCU.
```

### (a) Why `rcu_read_lock()` disables preemption, not a lock

In classic (non-preemptible) kernel RCU, `rcu_read_lock()` simply calls `preempt_disable()`:

```c
static inline void rcu_read_lock(void)
{
    __rcu_read_lock();       /* expands to: preempt_disable() */
    /* no lock acquisition, no atomic operation */
}
```

**The key insight:** a quiescent state requires that the CPU is *not* in a read-side critical section. If preemption is disabled, the running thread cannot be scheduled away — meaning it will complete its critical section and call `rcu_read_unlock()` (which calls `preempt_enable()`) before any context switch can happen on that CPU. The RCU mechanism observes context switches to detect quiescent states. If a task could be preempted *inside* an RCU read-side critical section, a context switch would look like a quiescent state when it is actually not — the preempted reader still holds a reference to the old data.

This is why standard (non-preemptible, `CONFIG_PREEMPT=n`) kernel RCU read-side critical sections have **zero overhead** on the read path: a single `preempt_disable()` decrement, which is often optimized away entirely.

### (b) What is a quiescent state, and why is a context switch one?

A **quiescent state** for a CPU is any point in time at which that CPU is **guaranteed not to hold any RCU read-side reference**. Examples:
- Idle (CPU is in the idle loop with no tasks running).
- Context switch to a different task (preemption re-enabled momentarily).
- Execution in user space (no kernel RCU read-side critical sections can be active).

A **context switch** is a quiescent state because:
1. The outgoing task must not be inside a `rcu_read_lock()` / `rcu_read_unlock()` pair (if it were, preemption would be disabled and no context switch could occur — in non-preemptible RCU).
2. The incoming task is a different execution context and has not accessed the old data.

Therefore, if every CPU has performed at least one context switch (or passed through idle, or returned to user space) since the writer published the new pointer, no CPU can still be dereferencing the old node. The grace period is complete and the old node can be freed.

### (c) Why `rcu_assign_pointer()` needs a memory barrier

Without a memory barrier, the CPU and/or compiler may reorder the write to the object's fields relative to the write of the pointer:

```
Writer (without barrier):               Reader:
  new_node->value = 42;                   p = rcu_dereference(gptr);
  gptr = new_node;   /* pointer publish */  if (p) use(p->value);  /* may be 0! */

  If the CPU reorders "gptr = new_node" BEFORE "new_node->value = 42",
  a reader can dereference gptr, see the new pointer, but read an
  uninitialized (zero) value field — a torn read.
```

`rcu_assign_pointer()` includes a `smp_wmb()` (write memory barrier) between the object initialization and the pointer store, ensuring all writes to the new object are **globally visible** before any CPU can load the new pointer value:

```c
#define rcu_assign_pointer(p, v)          \
({                                         \
    smp_wmb();   /* all writes to *v done before pointer is published */ \
    WRITE_ONCE(p, v);                      \
})
```

On the reader side, `rcu_dereference()` uses `smp_read_barrier_depends()` (a load-load barrier on alpha; a no-op on most architectures) to prevent the CPU from speculating loads through the pointer before it is certain the pointer itself has been loaded.

### (d) `call_rcu` vs `synchronize_rcu`

```
synchronize_rcu():               call_rcu(head, func):
  - BLOCKS the caller            - DOES NOT block the caller
  - Waits synchronously for      - Registers (head, func) with the
    the grace period to end        RCU core; returns immediately
  - Simple to use                - func(head) is called after the
  - Cannot be called from          grace period by an RCU callback
    atomic context (softirq,       thread (rcuop/N)
    interrupt, spinlock held)    - Can be called from atomic context
  - Good for: module unload,     - Good for: network packet free,
    sysfs teardown, any path       high-throughput deletions,
    where blocking is OK           interrupt context teardown
```

### (e) RCU vs reader-writer lock for read-heavy workloads

```
Reader-Writer Lock:                RCU:
  rw_read_lock():                    rcu_read_lock():
    atomic increment of              preempt_disable()  -- O(1), no bus lock
    reader count  -- O(1),           zero cache-line contention
    but causes cache coherence
    traffic (write to shared
    reader_count variable)

  rw_read_unlock():                  rcu_read_unlock():
    atomic decrement                 preempt_enable()  -- O(1), no bus lock

  Writer blocks until               Writer never blocks readers;
  reader_count reaches 0.           writer can proceed immediately.
  All readers serialize on          Grace period is borne entirely
  the shared counter.               by the writer (or rcuop thread).

Performance at N=64 readers:
  rw_lock: 64 atomic ops on ONE cache line = cache line thrash, ~100ns/read
  RCU:     zero shared state per read      = no cache line contention, ~5ns/read

Trade-off: RCU requires that old objects persist until the grace period ends
(typically one to tens of milliseconds). This increases peak memory usage
compared to a reader-writer lock which can free immediately after last reader.
```

---

## 3. Visual Walkthrough

### 3.1 RCU Pointer Publish and Grace Period

```
Timeline (time flows right):

Writer:   init new_node  -->  rcu_assign_pointer(gptr, new_node)  -->  synchronize_rcu() [BLOCKED] --> free(old_node)
                                             |                                    |
                           "grace period starts here"              "grace period ends here"

CPU 0:   [...read old_node...]  [context switch]  [...idle...]
         ^-- reader started BEFORE publish        ^-- quiescent state on CPU0

CPU 1:   [user space]       [syscall]  [user space]
                                       ^-- quiescent state (user space return) on CPU1

CPU 2:   [context switch]  [...read new_node...]  [context switch]
          ^-- quiescent state on CPU2 (before any read of new_node)

CPU 3:   [...read new_node...]  [context switch]
                                 ^-- quiescent state on CPU3

         After ALL 4 CPUs have reported a quiescent state:
         synchronize_rcu() returns, writer frees old_node.

Key: A CPU that was reading old_node BEFORE rcu_assign_pointer()
     will finish its critical section and call rcu_read_unlock()
     BEFORE its next context switch.  That context switch IS the
     quiescent state for that CPU.  By then, the CPU has already
     stopped referencing old_node.  Safe to free.
```

### 3.2 Three Readers + One Writer — Grace Period Sequence

```
System: 4 CPUs (CPU0..CPU3)
Reader threads: R1 on CPU0, R2 on CPU1, R3 on CPU2
Writer thread:  W  on CPU3

Time (ms)  CPU0 (R1)              CPU1 (R2)              CPU2 (R3)              CPU3 (W)
---------  ---------------------  ---------------------  ---------------------  -------------------
   0       rcu_read_lock()        [user space]           [idle]                 init new_node
   1       read old->value        rcu_read_lock()        [idle]                 rcu_assign_pointer
           [uses old data]        read old->value        QS: idle               (grace period starts)
   2       rcu_read_unlock()      [uses old data]        rcu_read_lock()        synchronize_rcu()
           [QS: context switch]   rcu_read_unlock()      read new->value        [waiting for QS on
           QUIESCENT (CPU0 done)  [QS: context switch]   [sees new data]        all CPUs]
                                  QUIESCENT (CPU1 done)
   3                                                     rcu_read_unlock()
                                                         [QS: context switch]
                                                         QUIESCENT (CPU2 done)
   3.1                                                                          synchronize_rcu()
                                                                                returns (all QS seen)
                                                                                kfree(old_node)  SAFE

Note:
- R1 started reading old_node BEFORE the publish at t=1.
  It still reads old_node safely because rcu_assign_pointer is atomic
  from the reader's perspective (pointer update is a single word write).
  R1 completes and calls rcu_read_unlock() at t=2 before old_node is freed.

- R3 starts after the publish and sees new_node immediately.
  It never touches old_node.

- The grace period is bounded by the LAST CPU to report a quiescent state.
  Here CPU2 (R3 unlock + context switch) at t=3 is the last.
```

### 3.3 `call_rcu` Asynchronous Path

```
Writer:
  1. init new_node
  2. rcu_assign_pointer(gptr, new_node)     // publish
  3. call_rcu(&old_node->rcu_head, kfree_old_node)  // register callback
  4. RETURN IMMEDIATELY -- writer is free to do other work

RCU core (rcuop/N kernel thread):
  - Monitors quiescent states across all CPUs
  - After ALL CPUs report QS since call_rcu() was registered:
    invokes kfree_old_node(&old_node->rcu_head)  // callback fires

   t=0      t=1      t=2      t=3      t=4
   |--------|--------|--------|--------|
   ^        ^                 ^
   call_rcu  last CPU QS      callback fires
   registered                 old_node freed

Writer is unblocked at t=0; old_node is freed at t=3.
With synchronize_rcu(), writer would be blocked from t=0 to t=3.
```

---

## 4. Approach & Algorithm

```
DATA STRUCTURES:
  struct rcu_node {
      void        *data;
      struct rcu_node *next;
      struct rcu_head  rcu_head;   // embedded callback head for call_rcu
  };
  global: struct rcu_node *gptr;   // RCU-protected pointer

READ PATH (extremely lightweight):
  rcu_read_lock():      preempt_disable()   -- no lock, no atomic
  p = rcu_dereference(gptr)                 -- load with dependency barrier
  use p->data
  rcu_read_unlock():    preempt_enable()    -- no lock, no atomic

WRITE PATH:
  new = alloc(rcu_node)
  new->data = new_value
  new->next = old->next
  rcu_assign_pointer(gptr, new)             -- wmb() + store
  synchronize_rcu()                         -- wait for grace period
  kfree(old)                                -- safe: no readers hold old

  OR (non-blocking):
  call_rcu(&old->rcu_head, kfree_callback)  -- deferred free after GP

GRACE PERIOD DETECTION:
  For each CPU i in system:
      wait until CPU i has performed a context switch (or entered idle
      or returned to user space) since synchronize_rcu() was called
  Once all CPUs have been observed in a quiescent state: return
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stdbool.h>
#include <pthread.h>
#include <stdatomic.h>
#include <string.h>
#include <unistd.h>   /* usleep */

/* ================================================================
 * Simplified RCU-protected linked list node
 * ================================================================ */
typedef struct rcu_node {
    int              value;
    struct rcu_node *next;   /* RCU-protected: read via rcu_dereference */
} rcu_node_t;

/* ================================================================
 * Global RCU-protected list head
 * In a real kernel: protected by full memory-model RCU machinery.
 * Here: we use a simple atomic pointer for the simulation.
 * ================================================================ */
static _Atomic(rcu_node_t *) g_list_head;

/* ================================================================
 * Simplified grace period tracking
 *
 * The real kernel uses a tree of rcu_node structures and GP sequence
 * counters. Here we use a simple per-CPU "generation" counter.
 * A quiescent state is simulated by the reader calling rcu_qs().
 * ================================================================ */

#define NUM_CPUS  4

static atomic_uint g_gp_seq;             /* current grace period sequence number */
static atomic_uint g_cpu_qs[NUM_CPUS];   /* last QS seq each CPU reported        */
static _Atomic(int) g_reader_depth[NUM_CPUS]; /* >0 if CPU is in read-side CS    */

/* ================================================================
 * rcu_read_lock / rcu_read_unlock
 *
 * In real kernel (non-PREEMPT): preempt_disable() / preempt_enable().
 * Here: increment/decrement a per-CPU depth counter to simulate
 * "cannot be observed in a quiescent state while depth > 0".
 * ================================================================ */
static inline void rcu_read_lock(int cpu_id)
{
    /*
     * Equivalent to preempt_disable() in the kernel.
     * Marks this CPU as "inside a read-side critical section".
     * NO lock is acquired; NO atomic bus operation is performed.
     * (The preempt_count increment is a CPU-local per-thread variable,
     *  not a shared cache line.)
     */
    atomic_fetch_add_explicit(&g_reader_depth[cpu_id], 1,
                              memory_order_relaxed);
}

static inline void rcu_read_unlock(int cpu_id)
{
    /*
     * Equivalent to preempt_enable() in the kernel.
     * When depth reaches 0, a context switch is now possible;
     * the scheduler may run, constituting a quiescent state.
     */
    int depth = atomic_fetch_sub_explicit(&g_reader_depth[cpu_id], 1,
                                          memory_order_release);
    if (depth == 1) {
        /*
         * We just exited the outermost read-side CS.
         * Report a quiescent state: record that this CPU has now
         * been observed outside any read-side critical section,
         * at the current grace-period sequence number.
         *
         * In the real kernel this happens at context switch time,
         * not inline here — this is a simplification.
         */
        uint32_t gp = atomic_load_explicit(&g_gp_seq,
                                           memory_order_acquire);
        atomic_store_explicit(&g_cpu_qs[cpu_id], gp,
                              memory_order_release);
    }
}

/* ================================================================
 * rcu_dereference
 *
 * Load an RCU-protected pointer with an appropriate read barrier.
 * On most architectures (x86, ARM64) this is just a plain load;
 * on DEC Alpha it needs a load-load barrier (data dependency barrier).
 * The READ_ONCE() prevents the compiler from reloading the pointer
 * inside the critical section (which would be unsafe).
 * ================================================================ */
static inline rcu_node_t *rcu_dereference_ptr(void)
{
    /*
     * memory_order_consume would be the precise ordering here
     * (carry dependency), but most compilers treat it as acquire.
     * We use acquire to be safe.
     */
    return atomic_load_explicit(&g_list_head, memory_order_acquire);
}

/* ================================================================
 * rcu_assign_pointer
 *
 * Publish the new pointer with a write barrier.
 * The smp_wmb() (write memory barrier) ensures that ALL writes to
 * the new object (new_node->value, new_node->next, etc.) are
 * globally visible BEFORE any CPU can load the new pointer and
 * dereference it.
 * ================================================================ */
static inline void rcu_assign_pointer_impl(rcu_node_t *new_node)
{
    /*
     * smp_wmb(): all prior stores are visible before this store.
     * Equivalent to __asm__ volatile("" ::: "memory") on x86 (TSO)
     * or dmb(ishst) on ARM.
     */
    atomic_thread_fence(memory_order_release);  /* smp_wmb() equivalent */
    atomic_store_explicit(&g_list_head, new_node, memory_order_relaxed);
}

/* ================================================================
 * synchronize_rcu (blocking)
 *
 * Wait until every CPU has reported a quiescent state with a
 * sequence number >= the current GP sequence.
 *
 * Real kernel: far more complex (tree-based, batching, callbacks).
 * Here: poll per-CPU QS timestamps.
 * ================================================================ */
static void synchronize_rcu(void)
{
    /*
     * Increment the grace-period sequence number to start a new GP.
     * Any quiescent state reported after this increment counts toward
     * the new GP.
     */
    uint32_t target_gp = atomic_fetch_add_explicit(&g_gp_seq, 1,
                                                    memory_order_seq_cst) + 1;

    printf("  [synchronize_rcu] Grace period %u started. Waiting...\n",
           target_gp);

    /* Wait until every CPU has been observed at QS >= target_gp */
    for (int cpu = 0; cpu < NUM_CPUS; cpu++) {
        while (atomic_load_explicit(&g_cpu_qs[cpu], memory_order_acquire)
               < target_gp)
        {
            /* Busy-wait in simulation; real kernel uses a wait queue */
            usleep(100);
        }
        printf("  [synchronize_rcu] CPU%d quiescent state observed\n", cpu);
    }

    printf("  [synchronize_rcu] Grace period %u complete. Safe to free.\n",
           target_gp);
}

/* ================================================================
 * call_rcu (non-blocking, callback-based)
 *
 * Register a callback to be invoked after the grace period.
 * Here simplified: spawn a background thread.
 * Real kernel: enqueues on per-CPU rcu_head list; rcuop/N processes it.
 * ================================================================ */
typedef struct {
    rcu_node_t *old_node;
    void (*callback)(rcu_node_t *);
} rcu_callback_t;

static void *rcu_callback_thread(void *arg)
{
    rcu_callback_t *cb = (rcu_callback_t *)arg;
    synchronize_rcu();
    cb->callback(cb->old_node);
    free(cb);
    return NULL;
}

static void call_rcu(rcu_node_t *old_node, void (*callback)(rcu_node_t *))
{
    rcu_callback_t *cb = malloc(sizeof(rcu_callback_t));
    cb->old_node  = old_node;
    cb->callback  = callback;
    pthread_t t;
    pthread_create(&t, NULL, rcu_callback_thread, cb);
    pthread_detach(t);
    printf("  [call_rcu] Callback registered for node %p; writer continues.\n",
           (void *)old_node);
}

/* ================================================================
 * list_replace_rcu (writer path)
 *
 * Atomically replace the current list head with a new node.
 * The old node is freed after the grace period via synchronize_rcu()
 * (or call_rcu() in the async variant).
 * ================================================================ */
static void list_replace_rcu_sync(rcu_node_t *new_node)
{
    rcu_node_t *old_node = atomic_load_explicit(&g_list_head,
                                                memory_order_relaxed);
    new_node->next = old_node ? old_node->next : NULL;

    printf("  [writer] Publishing new node %p (value=%d)\n",
           (void *)new_node, new_node->value);

    rcu_assign_pointer_impl(new_node);  /* smp_wmb() + store */

    /* Block until all readers that may have seen old_node are done */
    synchronize_rcu();

    printf("  [writer] Freeing old node %p\n", (void *)old_node);
    free(old_node);
}

/* Free callback for call_rcu variant */
static void free_rcu_node(rcu_node_t *node)
{
    printf("  [call_rcu callback] Freeing node %p (value=%d)\n",
           (void *)node, node->value);
    free(node);
}

/* ================================================================
 * Reader thread
 * ================================================================ */
typedef struct {
    int cpu_id;
    const char *name;
    int iterations;
} reader_arg_t;

static void *reader_thread(void *arg)
{
    reader_arg_t *ra = (reader_arg_t *)arg;

    for (int i = 0; i < ra->iterations; i++) {
        rcu_read_lock(ra->cpu_id);

        rcu_node_t *p = rcu_dereference_ptr();
        if (p) {
            printf("  [%s/CPU%d] rcu_read_lock: reading node %p value=%d\n",
                   ra->name, ra->cpu_id, (void *)p, p->value);
            usleep(500);   /* simulate work inside read-side CS */
        }

        rcu_read_unlock(ra->cpu_id);
        usleep(200);       /* simulate time between reads */
    }
    return NULL;
}

/* ================================================================
 * Writer thread
 * ================================================================ */
typedef struct {
    int cpu_id;
} writer_arg_t;

static void *writer_thread(void *arg)
{
    writer_arg_t *wa = (writer_arg_t *)arg;
    usleep(600);   /* let readers start first */

    rcu_node_t *new_node = malloc(sizeof(rcu_node_t));
    new_node->value = 999;
    new_node->next  = NULL;

    printf("\n  [writer/CPU%d] Starting list_replace_rcu (sync variant)\n",
           wa->cpu_id);
    list_replace_rcu_sync(new_node);
    printf("  [writer/CPU%d] Replace complete. New head value=%d\n\n",
           wa->cpu_id, new_node->value);

    return NULL;
}

/* ================================================================
 * Main: 3 readers + 1 writer on a 4-CPU system
 * ================================================================ */
int main(void)
{
    /* Initialize: all CPUs start in quiescent state at GP 0 */
    atomic_init(&g_gp_seq, 0);
    for (int i = 0; i < NUM_CPUS; i++) {
        atomic_init(&g_cpu_qs[i], 0);
        atomic_init(&g_reader_depth[i], 0);
    }

    /* Initial list: one node with value 42 */
    rcu_node_t *initial = malloc(sizeof(rcu_node_t));
    initial->value = 42;
    initial->next  = NULL;
    atomic_init(&g_list_head, initial);

    printf("=== RCU-protected list simulation: 3 readers + 1 writer ===\n");
    printf("Initial list head: value=%d\n\n", initial->value);

    pthread_t threads[4];

    reader_arg_t r1 = { .cpu_id=0, .name="R1", .iterations=5 };
    reader_arg_t r2 = { .cpu_id=1, .name="R2", .iterations=5 };
    reader_arg_t r3 = { .cpu_id=2, .name="R3", .iterations=5 };
    writer_arg_t w  = { .cpu_id=3 };

    pthread_create(&threads[0], NULL, reader_thread, &r1);
    pthread_create(&threads[1], NULL, reader_thread, &r2);
    pthread_create(&threads[2], NULL, reader_thread, &r3);
    pthread_create(&threads[3], NULL, writer_thread, &w);

    for (int i = 0; i < 4; i++) pthread_join(threads[i], NULL);

    printf("=== Simulation complete ===\n");
    return 0;
}
```

### Python Pseudocode

```python
import threading
import time
from typing import Optional, Callable

NUM_CPUS = 4

# ------------------------------------------------------------------ #
# Grace-period tracking (simplified)
# ------------------------------------------------------------------ #

# g_gp_seq: monotonically increasing GP sequence number.
# Incremented at the start of each synchronize_rcu() call.
g_gp_seq      = 0
g_gp_lock     = threading.Lock()

# g_cpu_qs[i]: the GP sequence number at which CPU i last reported QS.
g_cpu_qs      = [0] * NUM_CPUS
g_cpu_qs_lock = [threading.Lock() for _ in range(NUM_CPUS)]

# g_reader_depth[i]: nesting depth of rcu_read_lock() on CPU i.
g_reader_depth = [0] * NUM_CPUS


# ------------------------------------------------------------------ #
# RCU primitives                                                      #
# ------------------------------------------------------------------ #

def rcu_read_lock(cpu_id: int) -> None:
    """
    Enter an RCU read-side critical section.

    Real kernel: preempt_disable() -- a per-task counter decrement,
    NOT a shared atomic.  Zero overhead on the cache bus.

    Here: increment a per-CPU depth counter.
    """
    g_reader_depth[cpu_id] += 1   # no lock needed: CPU-local in kernel


def rcu_read_unlock(cpu_id: int) -> None:
    """
    Exit an RCU read-side critical section.

    When depth reaches 0, this CPU is now in a quiescent state.
    We record the current GP sequence number to signal the writer.

    Real kernel: preempt_enable() -> scheduler runs -> context switch
    is observed by the RCU GP machinery as a quiescent state.
    """
    g_reader_depth[cpu_id] -= 1
    if g_reader_depth[cpu_id] == 0:
        # Report quiescent state: we are outside any read-side CS
        with g_gp_lock:
            current_gp = g_gp_seq
        with g_cpu_qs_lock[cpu_id]:
            g_cpu_qs[cpu_id] = current_gp


def rcu_dereference(ptr_holder: list) -> object:
    """
    Read an RCU-protected pointer inside a read-side critical section.

    Uses a load-acquire barrier to prevent speculative execution
    from reordering loads through the pointer before the pointer load.

    In Python we cannot express memory ordering, but the concept is:
      p = READ_ONCE(global_ptr)  // load pointer
      // smp_read_barrier_depends() on Alpha; no-op elsewhere
      use(p->field)              // loads of *p are safe after barrier
    """
    return ptr_holder[0]   # ptr_holder[0] is the "atomic" pointer


def rcu_assign_pointer(ptr_holder: list, new_obj: object) -> None:
    """
    Publish a new pointer with a write memory barrier.

    Ensures all writes to *new_obj are visible to all CPUs before
    any CPU can dereference the new pointer.

    Real kernel:
        smp_wmb();             // all prior stores complete first
        WRITE_ONCE(p, new);   // then publish the pointer
    """
    # In Python, GIL provides sequential consistency, but conceptually:
    # --- smp_wmb() ---
    # (all initializations of new_obj already done by caller)
    # --- WRITE_ONCE ---
    ptr_holder[0] = new_obj


def synchronize_rcu(label: str = "") -> None:
    """
    Wait (block) until all CPUs have each passed through at least
    one quiescent state since this function was called.

    Real kernel: schedule() / try_to_freeze_tasks() until all CPUs
    report rcu_qs, using a hierarchical tree of GP nodes.
    """
    global g_gp_seq

    with g_gp_lock:
        g_gp_seq += 1
        target = g_gp_seq

    print(f"  [synchronize_rcu{label}] Grace period {target} started")

    for cpu in range(NUM_CPUS):
        # Wait until this CPU reports QS at or after target GP
        while True:
            with g_cpu_qs_lock[cpu]:
                seen = g_cpu_qs[cpu]
            if seen >= target:
                print(f"  [synchronize_rcu] CPU{cpu} QS observed (gp={seen})")
                break
            time.sleep(0.0001)   # poll; real kernel uses wait_event()

    print(f"  [synchronize_rcu{label}] Grace period {target} complete. "
          f"Safe to free old object.")


def call_rcu(old_obj: object, callback: Callable, label: str = "") -> None:
    """
    Non-blocking: register a callback to run after the grace period.

    The caller returns immediately. A background RCU daemon thread
    (rcuop/N in the real kernel) invokes callback(old_obj) after
    all CPUs have observed a quiescent state.

    Use when:
    - You cannot block (interrupt context, softirq, spinlock held).
    - High-frequency deletions (batch callbacks for efficiency).

    Do NOT use when:
    - You need to re-use the memory immediately after the GP.
    - The caller must know the GP is done before continuing.
    """
    def deferred_free():
        synchronize_rcu(label)
        print(f"  [call_rcu callback] Invoking callback on {old_obj}")
        callback(old_obj)

    t = threading.Thread(target=deferred_free, daemon=True)
    t.start()
    print(f"  [call_rcu] Registered deferred free for {old_obj}. "
          f"Writer continues immediately.")


# ------------------------------------------------------------------ #
# RCU-protected list operations                                       #
# ------------------------------------------------------------------ #

class RCUNode:
    def __init__(self, value: int):
        self.value = value
        self.next: Optional['RCUNode'] = None   # RCU-protected

    def __repr__(self):
        return f"RCUNode(value={self.value})"


def list_replace_rcu_sync(ptr_holder: list, new_node: RCUNode) -> None:
    """
    Writer: atomically replace the list head with new_node,
    then synchronously wait for the grace period before freeing old.
    """
    old_node = ptr_holder[0]
    new_node.next = old_node.next if old_node else None

    print(f"\n  [writer] Publishing {new_node} (was {old_node})")
    rcu_assign_pointer(ptr_holder, new_node)  # smp_wmb() + pointer publish

    synchronize_rcu(" (sync variant)")        # block until all readers done

    print(f"  [writer] Freeing {old_node} (no readers hold it)\n")
    del old_node   # safe: grace period complete


# ------------------------------------------------------------------ #
# Reader thread                                                       #
# ------------------------------------------------------------------ #

def reader_worker(cpu_id: int, name: str, ptr_holder: list,
                  iterations: int = 5) -> None:
    for i in range(iterations):
        rcu_read_lock(cpu_id)

        p = rcu_dereference(ptr_holder)          # load-acquire
        if p:
            print(f"  [{name}/CPU{cpu_id}] reading {p}")
            time.sleep(0.0005)                   # work inside CS

        rcu_read_unlock(cpu_id)
        time.sleep(0.0002)                       # time between reads


# ------------------------------------------------------------------ #
# Simulation: 3 readers + 1 writer                                   #
# ------------------------------------------------------------------ #

def run_simulation():
    ptr_holder = [RCUNode(value=42)]             # global RCU-protected pointer
    print("=== RCU simulation: 3 readers + 1 writer, 4 CPUs ===")
    print(f"Initial: {ptr_holder[0]}\n")

    def writer():
        time.sleep(0.0006)                       # let readers start first
        new_node = RCUNode(value=999)
        list_replace_rcu_sync(ptr_holder, new_node)
        print(f"  [writer] Done. List head is now {ptr_holder[0]}")

    threads = [
        threading.Thread(target=reader_worker, args=(0, "R1", ptr_holder, 5)),
        threading.Thread(target=reader_worker, args=(1, "R2", ptr_holder, 5)),
        threading.Thread(target=reader_worker, args=(2, "R3", ptr_holder, 5)),
        threading.Thread(target=writer),
    ]

    for t in threads:
        t.start()
    for t in threads:
        t.join()

    print("\n=== Simulation complete ===")


if __name__ == "__main__":
    run_simulation()
```

---

## 6. Dry Run

### Trace: 3 Readers + 1 Writer on 4 CPUs

```
Initial state:
  g_list_head -> Node(42)
  g_gp_seq = 0
  g_cpu_qs = [0, 0, 0, 0]  (all CPUs at quiescent state, GP 0)

t=0ms:
  R1/CPU0: rcu_read_lock(0)   -> g_reader_depth[0] = 1
           rcu_dereference()  -> p = Node(42), reading value=42
  R2/CPU1: rcu_read_lock(1)   -> g_reader_depth[1] = 1
           rcu_dereference()  -> p = Node(42), reading value=42
  R3/CPU2: rcu_read_lock(2)   -> g_reader_depth[2] = 1
           rcu_dereference()  -> p = Node(42), reading value=42

t=0.5ms:
  R1/CPU0: rcu_read_unlock(0) -> depth=0 -> g_cpu_qs[0] = 0 (GP still 0)
  R2/CPU1: rcu_read_unlock(1) -> depth=0 -> g_cpu_qs[1] = 0
  (R3 still inside CS)

t=0.6ms:
  W/CPU3:  alloc Node(999)
           Node(999)->value = 999, ->next = Node(42)->next = NULL
           rcu_assign_pointer():
             smp_wmb()                          <- memory barrier
             g_list_head = Node(999)            <- pointer published atomically
           synchronize_rcu():
             g_gp_seq++ -> g_gp_seq = 1        <- new grace period
             waiting for g_cpu_qs[all] >= 1 ...

  At this moment:
    g_cpu_qs = [0, 0, 0, 0]  (no CPU has reported QS for GP 1 yet)
    R3 is still reading Node(42) -- but this is SAFE:
      Node(42) is not freed yet. R3 has a valid pointer to it.
      g_list_head now points to Node(999), but R3 loaded Node(42)
      BEFORE the pointer switch and still holds a valid reference.

t=0.75ms:
  R3/CPU2: rcu_read_unlock(2) -> depth=0 -> g_cpu_qs[2] = 1  (GP 1 now seen)

t=0.8ms:
  R1/CPU0: rcu_read_lock(0), reads Node(999), rcu_read_unlock(0)
           -> g_cpu_qs[0] = 1
  R2/CPU1: rcu_read_lock(1), reads Node(999), rcu_read_unlock(1)
           -> g_cpu_qs[1] = 1

t=0.9ms:
  W/CPU3:  g_cpu_qs = [1, 1, 1, ?]  -- still waiting for CPU3

  Note: CPU3 (writer) itself. In the real kernel, the writer CPU also
  passes through a quiescent state when synchronize_rcu() calls schedule().
  Here: the writer thread yields, constituting a QS for CPU3.
  W/CPU3:  yield -> g_cpu_qs[3] = 1

t=1.0ms:
  W/CPU3:  g_cpu_qs = [1, 1, 1, 1]  >= target_gp=1 for all CPUs.
           synchronize_rcu() returns.
           kfree(Node(42))  <- SAFE: no CPU can hold a reference anymore.
           "Freeing old node" printed.

Summary:
  Node(42) was alive from t=0 to t=1.0ms.
  Node(999) is now the list head.
  R3 safely read Node(42) even though it was published-away at t=0.6ms,
  because Node(42) was not freed until t=1.0ms (after R3's unlock at t=0.75ms).
```

### call_rcu vs synchronize_rcu — Side-by-Side Trace

```
synchronize_rcu (blocking):        call_rcu (non-blocking):
  t=0: rcu_assign_pointer()          t=0: rcu_assign_pointer()
  t=0: synchronize_rcu() [BLOCKS]    t=0: call_rcu(old, kfree_cb) [returns]
  ...  writer does nothing ...        t=0: writer continues other work
  ...  waiting for GP ...             ...  rcuop thread waits for GP ...
  t=1: GP complete                    t=1: GP complete
  t=1: kfree(old)                     t=1: kfree_cb(old) invoked by rcuop
  t=1: writer unblocked               writer has been running since t=0

Use synchronize_rcu when:            Use call_rcu when:
  - Code path can sleep               - Interrupt/softirq context
  - Module teardown (must be          - High-frequency object free
    done before rmmod returns)        - Writer must not stall
  - Simplest correct code             - Batching frees for efficiency
```

### Step-by-step trace table (3 readers + 1 writer, 4 CPUs)

| t (ms) | CPU0 (R1)         | CPU1 (R2)         | CPU2 (R3)         | CPU3 (W)          | g_gp_seq | g_cpu_qs[]     | Old node free? |
|--------|-------------------|-------------------|-------------------|-------------------|---------:|----------------|----------------|
| 0.0    | rcu_read_lock     | (idle, user)      | (idle)            | (init new)        |        0 | [0,0,0,0]      | no             |
| 0.1    | reads Node(42)    | rcu_read_lock     | (idle, QS)        | (init new)        |        0 | [0,0,0,0]      | no             |
| 0.2    | (in CS)           | reads Node(42)    | rcu_read_lock     | rcu_assign_ptr    |        0 | [0,0,0,0]      | no (GP starts) |
| 0.3    | (in CS)           | (in CS)           | reads Node(42)    | sync_rcu starts   |        1 | [0,0,0,0]      | no             |
| 0.5    | rcu_read_unlock   | (in CS)           | (in CS)           | wait QS           |        1 | [1,0,0,0]      | no             |
| 0.6    | (QS via ctx swt)  | rcu_read_unlock   | (in CS)           | wait QS           |        1 | [1,1,0,0]      | no             |
| 0.75   | (next reader-     | (QS via ctx swt)  | rcu_read_unlock   | wait QS           |        1 | [1,1,1,0]      | no             |
|        |  same CPU now     |                   |                   |                   |          |                |                |
|        |  reads Node(999)) |                   |                   |                   |          |                |                |
| 0.9    | (in CS new)       | reads Node(999)   | (QS via ctx swt)  | wait QS           |        1 | [1,1,1,0]      | no             |
| 0.95   | (in CS new)       | (in CS new)       | (idle, QS)        | yields → QS       |        1 | [1,1,1,1]      | YES — sync_rcu |
|        |                   |                   |                   |                   |          |                | returns; kfree |
| 1.0    | rcu_read_unlock   | rcu_read_unlock   | rcu_read_unlock   | kfree(Node(42))   |        1 | [1,1,1,1]      | done           |

### Sequence/timeline diagram (4-CPU R-boxes + grace period bracket)

```
   Time (ms):  0   0.1   0.2   0.3   0.4   0.5   0.6   0.75  0.9   1.0
               │    │     │     │     │     │     │     │     │     │
                          ▼
   Writer (CPU3):       ┃ rcu_assign_ptr(Node 999)
                        │                                          ▲
                        │                                          │
                        ╞══════════ GRACE PERIOD =====═════════════╡
                        │                                       free(42)
                        │
   CPU0 (R1):  ┌────────┐                ┌────────┐
               │ R(42)  │ ──[QS:ctx]── │ R(999) │ ──[QS:ctx]──
               └────────┘                └────────┘

   CPU1 (R2):       ┌────────┐                  ┌────────┐
                    │ R(42)  │ ──[QS:ctx]──     │ R(999) │ ──[QS]──
                    └────────┘                  └────────┘

   CPU2 (R3):              ┌──────────┐                 [QS:idle]
                           │ R(42)    │ ──[QS:ctx]──
                           └──────────┘

   CPU3 (W):    [init][publish]─────[synchronize_rcu blocked]──[kfree]
                                                          ▲
                                            CPU3 also yields → QS

   Critical safety property:
     R3 (CPU2) holds a reference to Node(42) at t=0.2 (BEFORE publish).
     The publish at t=0.2 atomically swings g_list_head to Node(999).
     R3 still safely uses Node(42) — its pointer is valid until kfree.
     kfree happens at t=0.95, AFTER R3's unlock + QS at t=0.75.
     Therefore R3's read is well-defined; no use-after-free.

   Bracket meaning [...═══...]: the grace period is the wall-clock
   interval during which any pre-existing reader could still hold
   a reference to the old object. Once all CPUs have crossed at
   least one QS line within the bracket, the bracket closes and
   reclamation is safe.
```

### Mini-Example: single reader, single writer, 2 CPUs

```
Initial: gptr → Node(A)

CPU0 (reader)                       CPU1 (writer)
─────────────                       ──────────────
rcu_read_lock()                     allocate Node(B)
p = rcu_dereference(gptr) → A       Node(B).val = ...
                                    rcu_assign_pointer(gptr, B)
                                       smp_wmb()
                                       gptr = B   ← single-word atomic
                                    synchronize_rcu()
                                       g_gp_seq = 1; wait CPUs
read p->val (still A!)              CPU1 has yielded → its QS = 1
rcu_read_unlock()
   → CPU0 QS = 1
                                    all CPUs at QS=1 → free Node(A)

Key property: the reader saw a consistent snapshot — Node(A) — even
though the writer was concurrently swinging the pointer. RCU avoids
the inconsistency of a torn structure read because (a) the pointer
swing is one atomic word, (b) the reader's pointer never changes
mid-CS, and (c) the old object is kept alive until grace period.
```

### Edge case: CPU stuck with preemption disabled — RCU stall

```
Scenario: a buggy module disables preemption and enters an infinite
loop (or just a very long compute):

   spin_lock(&mylock);            ← preempt_disable() implicit
   while (some_cond) {            ← busy loop, no schedule()
       compute_stuff();
   }
   spin_unlock(&mylock);          ← preempt_enable()

This CPU never reaches a quiescent state. ANY synchronize_rcu()
or call_rcu callback waiting on this CPU will block indefinitely.

Detection: kernel rcu_check_stalls() (rcu_cpu_stall_timeout, default
21s) prints:

   INFO: rcu_sched self-detected stall on CPU 3
   rcu: \t3-....: (1234 ticks this GP) idle=...
   Sending NMI from CPU 0 to CPUs 3:
   NMI backtrace for cpu 3
   Call Trace:
     buggy_loop+0x42/0x80 [my_module]
     spin_lock+0x10/0x20
     ...

Diagnosis:
   - Look for the offending stack frame on the stalled CPU.
   - Check for: while(1), for(;;), polling without cpu_relax(),
     loops inside spin_lock/local_irq_disable/preempt_disable.
   - Common ADSP-side fastrpc bug: tight polling loop on a HW
     register inside an RCU read-side section while interrupts
     are disabled.

Fix: add cond_resched() / cpu_relax() / break out of the loop;
rework to release the lock periodically; or use SRCU if sleeping
is required inside the read-side critical section.

Why this matters: a single stalled CPU prevents grace periods on
ALL CPUs. call_rcu callbacks pile up, each waiting for the same
GP that cannot end. Eventually OOM if the callback queue is large.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ Grace-period progress requires every CPU to reach a │
   │ quiescent state. One unresponsive CPU (preemption   │
   │ disabled in a tight loop) blocks reclamation        │
   │ system-wide → "RCU stall". Always ensure long-      │
   │ running kernel paths yield (cond_resched).          │
   └─────────────────────────────────────────────────────┘

---

## 7. Complexity Analysis

| Operation              | Time (reader)   | Time (writer)       | Space      | Notes                                                |
|------------------------|-----------------|---------------------|------------|------------------------------------------------------|
| `rcu_read_lock`        | O(1), ~0ns      | N/A                 | O(1)       | preempt_disable() = per-task counter dec, no bus lock|
| `rcu_read_unlock`      | O(1), ~0ns      | N/A                 | O(1)       | preempt_enable(); QS reported at context switch      |
| `rcu_dereference`      | O(1)            | N/A                 | O(1)       | Single load + data dependency barrier                |
| `rcu_assign_pointer`   | N/A             | O(1)                | O(1)       | smp_wmb() + single store                            |
| `synchronize_rcu`      | N/A             | O(N_cpu * GP_time)  | O(N_cpu)   | Typically 10-50ms on a loaded system                 |
| `call_rcu` (register)  | N/A             | O(1)                | O(1)+rcu_head | Non-blocking; callback queued on per-CPU list     |
| `call_rcu` (callback)  | N/A             | O(1) amortized      | O(1)       | Batched by rcuop/N thread after GP                   |
| Reader-writer lock read| O(1), ~50-100ns | N/A                 | O(1)       | Atomic increment on shared cache line = bus traffic  |
| Reader-writer lock write| N/A            | O(N_readers)        | O(1)       | Must wait for reader_count to drop to 0              |

**Scalability:** On a 64-CPU system, each `rcu_read_lock()` in RCU touches zero shared cache lines. A reader-writer lock's `rw_lock_read_lock()` writes to a shared 64-byte cache line — with 64 cores simultaneously doing this, that line bounces between L1 caches, serializing reads that should be independent. This is why RCU read performance scales linearly with core count, while reader-writer lock performance degrades under high reader concurrency.

---

## 8. Follow-up / Optimization

### Comparison/tradeoff table: RCU vs rwlock vs seqlock vs MVCC

```
┌────────────────────┬───────────┬────────────┬────────────┬────────────┐
│ Property           │ RCU       │ rwlock     │ seqlock    │ MVCC (DB)  │
├────────────────────┼───────────┼────────────┼────────────┼────────────┤
│ Reader cost        │ ~5 ns     │ ~50–100 ns │ ~10 ns     │ ~50–200 ns │
│                    │ preempt_  │ atomic inc │ seq read + │ snapshot   │
│                    │ disable   │ on shared  │ retry loop │ pointer    │
│                    │ only      │ counter    │            │ chase      │
│ Writer cost        │ Grace     │ Wait for 0 │ atomic inc │ Append +   │
│                    │ period    │ readers    │ + memcpy   │ vacuum     │
│                    │ (10–50ms) │ (~us)      │ (~ns)      │ (later)    │
│ Reader blocks      │ Never     │ Sometimes  │ Never (but │ Never      │
│ writer?            │           │ (writer    │ may retry  │            │
│                    │           │ starves    │ on writer) │            │
│                    │           │ readers)   │            │            │
│ Writer blocks      │ Never     │ Yes (until │ Never      │ Never      │
│ reader?            │           │ rd count=0)│            │            │
│ Cache contention   │ None      │ High (rd   │ Low        │ Low        │
│ with N readers     │ (per-CPU  │ counter is │ (sequence  │ (immutable │
│                    │ counters) │ shared)    │ counter is │ snapshots) │
│                    │           │            │ shared but │            │
│                    │           │            │ written    │            │
│                    │           │            │ rarely)    │            │
│ Memory overhead    │ Old       │ Lock word  │ Lock word  │ Per-version│
│                    │ versions  │ + cache    │ + 2-write  │ chain (vac │
│                    │ kept      │ line       │ writer     │ uum reqd)  │
│                    │ until GP  │ bouncing   │ overhead   │            │
│ Read consistency   │ Snapshot  │ Snapshot   │ Snapshot   │ Snapshot   │
│                    │ at lock   │ at lock    │ retry on   │ at txn     │
│                    │ time      │ time       │ inconsist. │ start      │
│ Writer wait for    │ Yes (GP)  │ No (free   │ No         │ Yes (vacuum│
│ reclamation        │           │ immediate) │            │ later)     │
│ Pointer struct OK? │ Yes       │ Yes        │ No (data   │ Yes        │
│                    │           │            │ must fit   │            │
│                    │           │            │ in fixed   │            │
│                    │           │            │ block)     │            │
│ Best for           │ Read-     │ Mixed read │ Tiny data, │ DB engines │
│                    │ mostly,   │ /write,    │ frequent   │ (Postgres, │
│                    │ pointer-  │ writer     │ atomic     │ Innodb)    │
│                    │ swap      │ rare       │ updates    │            │
│                    │ updates   │            │ (sysctl    │            │
│                    │ (routing  │            │ jiffies)   │            │
│                    │ table,    │            │            │            │
│                    │ VFS path) │            │            │            │
│ Read-side scalable │ Linear    │ Degrades   │ Linear     │ Linear     │
│ to N cores?        │ to ∞      │ at ~16-32  │ (occasional│ (if pages  │
│                    │           │            │ retry)     │ split)     │
└────────────────────┴───────────┴────────────┴────────────┴────────────┘

Mental model:
   - RCU      → "publish-subscribe + deferred GC"
   - rwlock   → "polite turn-taking with blocking"
   - seqlock  → "optimistic concurrency control with retry"
   - MVCC     → "version everything; readers never block"
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ RCU is uniquely positioned: it gives                │
   │ wait-free reads at zero cache contention by         │
   │ accepting bounded staleness in writers              │
   │ (the grace period). For 99%-read workloads          │
   │ like routing tables, this trade is essentially      │
   │ free.                                               │
   └─────────────────────────────────────────────────────┘

### A. SRCU (Sleepable RCU)

Standard RCU read-side critical sections must not sleep (preemption is disabled). SRCU (`synchronize_srcu()`, `srcu_read_lock()`) allows sleeping inside the critical section by using a different quiescent-state detection mechanism (a per-SRCU-domain reader count rather than per-CPU preempt count). SRCU is used in the Linux kernel's `blocking_notifier`, `call_srcu`, and some filesystem paths.

### B. QSBR (Quiescent-State-Based Reclamation) in Userspace

Userspace RCU (liburcu, used in daemons like `systemd`, `babeld`, etc.) offers a QSBR variant where each thread explicitly calls `rcu_quiescent_state()` when it is between operations (not holding any RCU reference). This gives the RCU core fine-grained control over when to advance the GP. It is more efficient than kernel RCU for daemon programs that have natural "checkpoints" in their main loop.

### C. RCU Torture Testing

The Linux kernel ships `rcutorture` (`kernel/rcu/rcutorture.c`), a stress test that hammers RCU with concurrent readers and writers to verify that:
- Readers never observe freed objects.
- Grace periods are eventually completed (no stalls).
- `call_rcu` callbacks are eventually invoked.

Stall detection: if a CPU does not report a quiescent state for `rcu_cpu_stall_timeout` seconds (default 21s), the kernel prints a "RCU stall" warning with a stack trace. This often indicates a bug: a CPU stuck in a non-preemptible loop that never yields (e.g., a runaway `while(1)` in kernel code).

### D. RCU-Protected Routing Table (FIB)

The Linux IP routing table (`struct fib_table`) is a classic RCU use case. Each `ip_route_output()` call does:

```c
rcu_read_lock();
fib = rcu_dereference(fib_tables[tb_id]);
res = fib_table_lookup(fib, flp, nhp, flags);
rcu_read_unlock();
```

No lock is held for the duration of the route lookup. A routing daemon (e.g., `bird`) can concurrently insert/delete routes by calling `fib_table_insert()`, which uses `rcu_assign_pointer()` and `call_rcu()` to free the old trie node. On a router handling 1M packets/second, this lock-free design is essential for line-rate forwarding.

---

## 9. Connection to Production Code

**Source files (Linux kernel):**
- `kernel/rcu/tree.c` — `synchronize_rcu()`, `rcu_gp_kthread()`, `rcu_advance_cbs()`
- `kernel/rcu/update.c` — `call_rcu()`, `rcu_barrier()`
- `include/linux/rcupdate.h` — `rcu_read_lock()`, `rcu_read_unlock()`, `rcu_dereference()`, `rcu_assign_pointer()`
- `include/linux/rculist.h` — `list_add_rcu()`, `list_del_rcu()`, `list_replace_rcu()`, `list_for_each_entry_rcu()`

Key code from `include/linux/rcupdate.h`:

```c
/* rcu_read_lock: simply disables preemption (non-PREEMPT kernel) */
static inline void rcu_read_lock(void)
{
    __rcu_read_lock();         /* = preempt_disable() */
    __acquire(RCU);            /* sparse annotation */
}

/* rcu_dereference: load pointer with dependency barrier */
#define rcu_dereference(p)                            \
({                                                     \
    typeof(p) _________p1 = READ_ONCE(p);             \
    rcu_dereference_check(_________p1, 0);            \
    (_________p1);                                     \
})

/* rcu_assign_pointer: store with write barrier */
#define rcu_assign_pointer(p, v)                      \
do {                                                   \
    uintptr_t _r_a_p__v = (uintptr_t)(v);             \
    smp_mb();   /* smp_wmb() on most archs */          \
    WRITE_ONCE(p, (typeof(p))_r_a_p__v);              \
} while (0)
```

**Relevance to Qualcomm DSP work:**
The AP Linux kernel uses RCU to protect the `fastrpc` process hash table (`fastrpc_apps.channel[]`). When a DSP process exits unexpectedly (e.g., ADSP crash), the kernel calls `fastrpc_release()` which walks the RCU-protected process list and calls `call_rcu()` on each handle. If a DSP IPC thread is in the middle of `fastrpc_internal_invoke()` (inside an `rcu_read_lock()` on the process list), the old handle is kept alive until that read-side section exits. A use-after-free bug can occur if `kfree()` is called directly (without `synchronize_rcu()`) — a class of bug that appears in DSP timeout post-mortem logs as `fastrpc: context is freed` at an unexpected time.
