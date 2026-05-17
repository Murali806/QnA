# Q39: CFS Scheduler — vruntime, Red-Black Tree, and Fair Scheduling

**Difficulty:** Hard
**Topic:** CFS scheduler, vruntime, red-black tree, fair scheduling
**Source:** Linux `kernel/sched/fair.c` — `update_curr()`, `pick_next_task_fair()`, `enqueue_entity()`

---

## 1. Problem Statement

The Linux Completely Fair Scheduler (CFS) tracks a **virtual runtime** (`vruntime`) for each runnable task and always picks the task with the **smallest vruntime** to run next. Tasks with higher priority (lower nice value) accumulate vruntime more slowly, so they get a proportionally larger share of CPU time.

Given 4 tasks with nice values `[0, -5, 5, 0]`:

**Implement the following:**

1. `update_vruntime(task, delta_ns)` — advance a task's vruntime by `delta_ns` of wall-clock time, scaled by the task's weight:

   ```
   vruntime += delta_ns * NICE_0_LOAD / task_weight
   ```

2. `pick_next(runqueue)` — return the task with the minimum vruntime (the leftmost node in the red-black tree; O(1) via `rb_leftmost` cache).

3. `task_wakeup(task, min_vruntime)` — when a sleeping task wakes up, set:

   ```
   task->vruntime = max(task->vruntime, min_vruntime)
   ```

   This prevents a task that slept for a long time from monopolizing the CPU upon wake-up.

**Run a 10-step simulation** where each step represents a 1 ms scheduling tick. Show which task runs at each step and print all four vruntime values after each tick.

**Constraints:**
- Use the Linux `prio_to_weight[]` table (see Section 2 for the relevant subset).
- Each tick the running task's vruntime is updated; then `pick_next` selects the new current task (may stay the same).
- All tasks start with `vruntime = 0`.

**Why does this matter in DSP firmware?**
The Hexagon DSP's QuRT RTOS uses a priority-based scheduler, not CFS. Understanding CFS is essential for AP-side audio threads (e.g., `SCHED_NORMAL` threads in `AudioFlinger`). Latency bugs between the AP CFS scheduler and DSP IPC often stem from misunderstanding how vruntime causes thread starvation or bursting when nice values are set incorrectly on audio threads.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
   ┌──────────────────────────────────────────────────────────────┐
   │                 CFS SCHEDULER PIPELINE                       │
   └──────────────────────────────────────────────────────────────┘

   ┌────────────┐   ┌──────────────┐   ┌──────────────┐
   │ Timer tick │──▶│ update_curr  │──▶│ vruntime +=  │
   │ (HZ=1000)  │   │ delta_exec   │   │  delta_exec  │
   └────────────┘   │ = now -      │   │  * NICE_0_LD │
                    │   exec_start │   │  / weight    │
                    └──────────────┘   └──────────────┘
                                              │
                                              ▼
                    ┌──────────────────────────────────────┐
                    │ rb-tree of runnable sched_entities,  │
                    │ keyed by vruntime                    │
                    │  ┌──────────┐                        │
                    │  │ rb_left- │── rb_first_cached() ──▶│
                    │  │ most ptr │   O(1) min selection   │
                    │  └──────────┘                        │
                    └──────────────────────────────────────┘
                                              │
                                              ▼
                                     ┌──────────────────┐
                                     │ pick_next_task_  │
                                     │ fair() returns   │
                                     │ min-vruntime task│
                                     └──────────────────┘
                                              │
                                              ▼
                                     ┌──────────────────┐
                                     │ context_switch() │
                                     │ → run for one    │
                                     │   slice          │
                                     └──────────────────┘

   Wakeup path:
     try_to_wake_up → enqueue_task_fair → place_entity (vruntime
     clamp to min_vruntime) → __enqueue_entity (rb-tree insert,
     O(log n)) → update rb_leftmost cache.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ "Pick the leftmost rb-tree node" replaces           │
   │ priority queues, time slices, and run-queue arrays. │
   │ Fairness emerges from a single invariant: the task  │
   │ with the smallest vruntime always runs next.        │
   └─────────────────────────────────────────────────────┘

### 2.0.1 State-evolution diagram (rb-tree of runnable tasks)

```
After 6 ticks of the 4-task simulation:
   T1.vr=1,000,000   T2.vr=  984,300   T3.vr=3,056,716   T4.vr=1,000,000

Red-black tree keyed by vruntime:

                         ┌────────────────┐
                         │ T1: vr=1,000K  │ B
                         └────────┬───────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
            ┌───────┴────────┐         ┌────────┴───────┐
            │ T2: vr= 984K   │ R       │ T4: vr=1,000K  │ R
            └────────────────┘         └────────┬───────┘
            ▲                                   │
            │                          ┌────────┴───────┐
   rb_leftmost (cached)                │ T3: vr=3,056K  │ B
   pick_next() returns T2              └────────────────┘
   in O(1) with no traversal

After T2 runs one tick: T2.vr += 328,100 → 1,312,400.
T2's position in tree is now > T1, T4. Tree must be re-keyed:
   1. Dequeue T2 from tree   (O(log n))
   2. Update T2.vruntime
   3. Re-insert T2            (O(log n))
   4. Update rb_leftmost cache (now points to T1 or T4)

vruntime growth rate by nice value (per 1ms wall-clock tick):
   nice=-5  weight=3121: vr += 1,000,000 * 1024 / 3121 = 328 K  ◀── slowest
   nice= 0  weight=1024: vr += 1,000,000 * 1024 / 1024 = 1,000 K
   nice=+5  weight= 335: vr += 1,000,000 * 1024 /  335 = 3,057 K ◀── fastest

Geometric ratio per nice step ≈ 1.25 (Linux design).
Higher priority → smaller vruntime increment → stays leftmost longer
→ runs more often.
```

### The Core Invariant

CFS maintains a single invariant: **the task with the smallest `vruntime` always runs next**. Virtual runtime is wall-clock time weighted by task priority:

```
vruntime += wall_time * (NICE_0_LOAD / weight)
```

- A task with `weight > NICE_0_LOAD` (higher priority, lower nice) has a divisor smaller than NICE_0_LOAD → the fraction < 1 → vruntime grows *slowly* → it stays at the left of the tree → it runs *more*.
- A task with `weight < NICE_0_LOAD` (lower priority, higher nice) has a larger divisor → vruntime grows *quickly* → it falls to the right → it runs *less*.

### The `prio_to_weight[]` Table

Linux defines 40 entries (nice -20 to +19). The ratio between adjacent nice levels is approximately **1.25** (i.e., each nice step changes CPU share by ~10%). Here are the entries relevant to this problem:

```
nice  weight    ratio to next
----  ------    -------------
 -20  88761     }
 -19  71755     } ...
 ...
  -5   3121     } ~1.25x per step
  -4   2501     }
  -3   1991     }
  -2   1586     }
  -1   1277     }
   0   1024     <-- NICE_0_LOAD (the reference weight)
  +1    820     }
  +2    655     }
  +3    526     }
  +4    423     }
  +5    335     } ~1.25x per step
  ...
 +19     15
```

**Why 1.25?** Linux wants each nice level to represent a 10% change in CPU throughput relative to its neighbor. If a task at nice 0 gets a share `S`, a task at nice -1 should get `S * 1.1`. Over the full range of 40 levels, this must span a factor of ~`1.1^40 ≈ 45`. The weight table achieves this by using a ratio of approximately 1.25 between consecutive weight entries (not between throughput shares directly — the actual throughput share of a task depends on all other running tasks' weights).

Formally: if task A has weight `w_A` and task B has weight `w_B`, their CPU shares are:
```
share_A = w_A / (w_A + w_B + ...)
```
The 1.25 weight ratio between adjacent nice levels ensures that moving one nice step changes the task's CPU share by approximately 10% relative to an equal-weight neighbor.

### The Red-Black Tree and `rb_leftmost`

CFS stores all runnable tasks in a red-black tree keyed by `vruntime`. The kernel caches the leftmost node in `cfs_rq->rb_leftmost`. This makes `pick_next_task_fair()` an **O(1)** operation — no traversal needed. The cache is updated on every `enqueue_entity()` and `dequeue_entity()`.

```
Red-black tree (vruntime as key):

              [T3: vruntime=200]
             /                  \
   [T1: vruntime=100]       [T4: vruntime=350]
   /
[T2: vruntime=50]   <-- rb_leftmost (run next)
```

---

## 3. Visual Walkthrough

### 3.1 vruntime Growth Rate by Weight

```
Task  nice  weight  delta per 1ms wall time (NICE_0_LOAD=1024)
----  ----  ------  --------------------------------------------
 T1     0   1024    1000000 * 1024 / 1024 = 1,000,000 ns
 T2    -5   3121    1000000 * 1024 / 3121 =   328,100 ns  (grows slowest)
 T3    +5    335    1000000 * 1024 / 335  = 3,056,700 ns  (grows fastest)
 T4     0   1024    1000000 * 1024 / 1024 = 1,000,000 ns
```

T2 (nice -5, high priority) accumulates vruntime ~3x slower than T3 (nice +5).
T2 therefore runs approximately 3x more often than T3 under the same workload.

### 3.2 Scheduler Tick Timeline (first 3 steps)

```
Initial state:  T1.vr=0  T2.vr=0  T3.vr=0  T4.vr=0
rb_leftmost: T1 (all tied; ties broken by task order)

Step 1: T1 runs (min vruntime = 0, T1 picked by tiebreak)
  T1.vr += 1,000,000  =>  T1.vr = 1,000,000
  After:   T1.vr=1,000,000  T2.vr=0  T3.vr=0  T4.vr=0
  pick_next: T2 (or T3, both =0; tie broken by enqueue order)

Step 2: T2 runs
  T2.vr += 328,100    =>  T2.vr =   328,100
  After:   T1.vr=1,000,000  T2.vr=328,100  T3.vr=0  T4.vr=0
  pick_next: T3 (vr=0, minimum)

Step 3: T3 runs
  T3.vr += 3,056,700  =>  T3.vr = 3,056,700
  After:   T1.vr=1,000,000  T2.vr=328,100  T3.vr=3,056,700  T4.vr=0
  pick_next: T4 (vr=0, minimum)
```

### 3.3 Sleeping Task Wake-Up

```
Scenario: T2 sleeps for 100ms. All others accumulate vruntime.
  After 100ms: min_vruntime of rq ≈ 100,000,000 ns
  T2.vr (stale) = 328,100 ns  << min_vruntime

Without the wakeup clamp:
  T2 wakes with vr=328,100, wins every tick for ~99ms solid.
  No other task gets CPU. T2 monopolizes due to sleep credit.

With the wakeup clamp (task_wakeup):
  T2.vr = max(328,100, min_vruntime) = min_vruntime
  T2 joins the runqueue at the front but with a fair starting point.
  It gets one tick ahead of others (a small wakeup bonus), not 100ms.
```

### 3.4 Red-Black Tree Insertion

```
enqueue_entity(cfs_rq, task):
  1. Insert task into rb-tree by task->vruntime key.
  2. If task->vruntime < cfs_rq->rb_leftmost->vruntime:
       cfs_rq->rb_leftmost = &task->run_node   // update O(1) cache
  3. cfs_rq->nr_running++

pick_next_task_fair(cfs_rq):
  node = cfs_rq->rb_leftmost                  // O(1) -- no traversal
  return rb_entry(node, struct sched_entity, run_node)
```

---

## 4. Approach & Algorithm

```
DATA:
  prio_to_weight[nice] -> weight value (use offset: index = nice + 20)
  NICE_0_LOAD = 1024 (weight at nice=0)

update_vruntime(task, delta_ns):
  task.vruntime += delta_ns * NICE_0_LOAD // task.weight
  (integer arithmetic; Linux uses fixed-point with a shift to reduce truncation)

pick_next(runqueue):
  return min(runqueue.tasks, key=lambda t: t.vruntime)
  (in kernel: return rb_entry(cfs_rq->rb_leftmost, ...))

task_wakeup(task, cfs_rq):
  min_vr = min(t.vruntime for t in cfs_rq.tasks if t != task)
  task.vruntime = max(task.vruntime, min_vr)
  enqueue task into runqueue

SIMULATION LOOP (10 steps):
  current = pick_next(rq)
  update_vruntime(current, 1_000_000 ns)
  print step, current task, all vrtimes
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* ================================================================
 * prio_to_weight[] -- subset of Linux kernel table (nice -20..+19)
 * Source: kernel/sched/core.c
 * Each step is approximately 1.25x to encode ~10% throughput change
 * per nice level.
 * ================================================================ */
static const uint32_t prio_to_weight[40] = {
 /* -20 */ 88761, 71755, 56483, 46273, 36291,
 /* -15 */ 29154, 23254, 18705, 14949, 11916,
 /* -10 */  9548,  7620,  6100,  4904,  3906,
 /*  -5 */  3121,  2501,  1991,  1586,  1277,
 /*   0 */  1024,   820,   655,   526,   423,
 /*  +5 */   335,   272,   215,   172,   137,
 /* +10 */   110,    87,    70,    56,    45,
 /* +15 */    36,    29,    23,    18,    15,
};

#define NICE_0_LOAD     1024U
#define NICE_TO_IDX(n)  ((n) + 20)      /* nice -20 -> index 0 */

/* ================================================================
 * Task structure (simplified from struct task_struct / sched_entity)
 * ================================================================ */
typedef struct {
    const char *name;
    int         nice;
    uint32_t    weight;
    uint64_t    vruntime;   /* nanoseconds of scaled virtual time       */
} task_t;

/* ================================================================
 * update_vruntime
 *
 * Called at the end of each scheduling tick for the running task.
 * Formula: vruntime += delta_ns * NICE_0_LOAD / weight
 *
 * Linux uses a 64-bit fixed-point multiply-shift to avoid division:
 *   delta_exec_weighted = calc_delta_fair(delta_exec, curr)
 * We use integer division here for clarity.
 * ================================================================ */
static void update_vruntime(task_t *t, uint64_t delta_ns)
{
    /*
     * Scaling: a task with weight > NICE_0_LOAD (higher priority) gets
     * a value < delta_ns here, so its vruntime grows more slowly.
     * A task with weight < NICE_0_LOAD (lower priority) gets a value
     * > delta_ns, so its vruntime grows more quickly.
     */
    t->vruntime += delta_ns * NICE_0_LOAD / t->weight;
}

/* ================================================================
 * pick_next
 *
 * In the real kernel: O(1) via cfs_rq->rb_leftmost (cached pointer
 * to the leftmost node of the red-black tree).
 * Here: O(N) linear scan over the small array for clarity.
 * ================================================================ */
static task_t *pick_next(task_t *tasks, int n)
{
    task_t *best = &tasks[0];
    for (int i = 1; i < n; i++) {
        if (tasks[i].vruntime < best->vruntime)
            best = &tasks[i];
    }
    return best;
}

/* ================================================================
 * task_wakeup
 *
 * When a sleeping task is re-enqueued, clamp its vruntime to
 * min_vruntime so it cannot unfairly monopolize the CPU.
 * Source: place_entity() in kernel/sched/fair.c
 *
 * A small "wakeup bonus" (sched_latency / 2) is subtracted from
 * min_vruntime to give the task one opportunity to run soon without
 * waiting a full scheduling period. We omit the bonus here.
 * ================================================================ */
static void task_wakeup(task_t *t, task_t *tasks, int n)
{
    /* Compute min_vruntime: minimum vruntime across all OTHER tasks */
    uint64_t min_vr = UINT64_MAX;
    for (int i = 0; i < n; i++) {
        if (&tasks[i] != t && tasks[i].vruntime < min_vr)
            min_vr = tasks[i].vruntime;
    }
    if (min_vr == UINT64_MAX) min_vr = 0;  /* only task in rq */

    /* Clamp: do not reward the task for its entire sleep duration */
    if (t->vruntime < min_vr)
        t->vruntime = min_vr;
}

/* ================================================================
 * Simulation: 10 scheduling ticks, 1ms each
 * ================================================================ */
int main(void)
{
    /* 4 tasks: nice [0, -5, +5, 0] */
    task_t tasks[4] = {
        { "T1(nice=0)",  0, prio_to_weight[NICE_TO_IDX( 0)], 0 },
        { "T2(nice=-5)", -5, prio_to_weight[NICE_TO_IDX(-5)], 0 },
        { "T3(nice=+5)", +5, prio_to_weight[NICE_TO_IDX(+5)], 0 },
        { "T4(nice=0)",  0, prio_to_weight[NICE_TO_IDX( 0)], 0 },
    };
    int n = 4;

    printf("%-6s  %-14s  %12s  %12s  %12s  %12s\n",
           "Step", "Running", "T1.vr(ns)", "T2.vr(ns)", "T3.vr(ns)", "T4.vr(ns)");
    printf("------  --------------  ------------  ------------  ------------  "
           "------------\n");

    for (int step = 1; step <= 10; step++) {
        /* pick_next: O(1) in kernel via rb_leftmost */
        task_t *curr = pick_next(tasks, n);

        /* Update the running task's vruntime for one 1ms tick */
        update_vruntime(curr, 1000000ULL);   /* 1ms = 1,000,000 ns */

        printf("%-6d  %-14s  %12llu  %12llu  %12llu  %12llu\n",
               step, curr->name,
               (unsigned long long)tasks[0].vruntime,
               (unsigned long long)tasks[1].vruntime,
               (unsigned long long)tasks[2].vruntime,
               (unsigned long long)tasks[3].vruntime);
    }

    /* --- Demonstrate task_wakeup --- */
    printf("\n--- task_wakeup demo ---\n");
    printf("T2 vruntime before wakeup clamp: %llu\n",
           (unsigned long long)tasks[1].vruntime);

    /* Artificially simulate T2 having slept: set its vruntime back to 0 */
    tasks[1].vruntime = 0;
    printf("T2 vruntime simulated after long sleep: %llu\n", 0ULL);
    task_wakeup(&tasks[1], tasks, n);
    printf("T2 vruntime after task_wakeup clamp:  %llu\n",
           (unsigned long long)tasks[1].vruntime);

    return 0;
}
```

### Python Pseudocode

```python
# prio_to_weight[] -- 40 entries for nice -20 .. +19
PRIO_TO_WEIGHT = [
    # nice -20 .. -16
    88761, 71755, 56483, 46273, 36291,
    # nice -15 .. -11
    29154, 23254, 18705, 14949, 11916,
    # nice -10 ..  -6
     9548,  7620,  6100,  4904,  3906,
    # nice  -5 ..  -1
     3121,  2501,  1991,  1586,  1277,
    # nice   0 ..  +4
     1024,   820,   655,   526,   423,
    # nice  +5 ..  +9
      335,   272,   215,   172,   137,
    # nice +10 .. +14
      110,    87,    70,    56,    45,
    # nice +15 .. +19
       36,    29,    23,    18,    15,
]

NICE_0_LOAD = 1024   # weight at nice=0; the reference


def weight_for_nice(nice: int) -> int:
    """Return the scheduler weight for a given nice value [-20, +19]."""
    return PRIO_TO_WEIGHT[nice + 20]


class Task:
    def __init__(self, name: str, nice: int):
        self.name    = name
        self.nice    = nice
        self.weight  = weight_for_nice(nice)
        self.vruntime = 0   # nanoseconds of scaled virtual time


def update_vruntime(task: Task, delta_ns: int) -> None:
    """
    Advance task's vruntime by delta_ns of real time, scaled by weight.

    Formula: vruntime += delta_ns * NICE_0_LOAD / task.weight

    High-priority task (large weight):
        NICE_0_LOAD / weight < 1  ->  vruntime grows slowly
        ->  task stays near the left of the rb-tree
        ->  task runs more often

    Low-priority task (small weight):
        NICE_0_LOAD / weight > 1  ->  vruntime grows quickly
        ->  task moves to the right of the rb-tree
        ->  task runs less often

    Linux uses fixed-point arithmetic (calc_delta_fair) to avoid
    expensive 64-bit division per tick; we use integer division here.
    """
    task.vruntime += delta_ns * NICE_0_LOAD // task.weight


def pick_next(tasks: list) -> Task:
    """
    Return the task with the smallest vruntime.

    In the Linux kernel this is O(1): cfs_rq->rb_leftmost is a cached
    pointer to the leftmost node of the per-runqueue red-black tree,
    updated on every enqueue/dequeue.  No traversal is needed.

    Here we do a linear scan over the small list for clarity.
    """
    return min(tasks, key=lambda t: t.vruntime)


def task_wakeup(task: Task, all_tasks: list) -> None:
    """
    Called by enqueue_entity() / place_entity() when a sleeping task
    is re-added to the runqueue.

    Clamp task.vruntime to the current min_vruntime so the task does
    not unfairly monopolize the CPU after a long sleep.

    The real kernel also subtracts sched_latency/2 as a small wakeup
    bonus (so the woken task gets priority for one scheduling period),
    but this bonus is omitted here for simplicity.
    """
    others = [t for t in all_tasks if t is not task]
    if not others:
        return
    min_vr = min(t.vruntime for t in others)
    if task.vruntime < min_vr:
        task.vruntime = min_vr   # clamp up: prevent CPU monopolization


def simulate(tasks: list, ticks: int, tick_ns: int = 1_000_000) -> None:
    """Run the CFS simulation for `ticks` scheduling ticks."""
    header = f"{'Step':>4}  {'Running':<14}  " + \
             "  ".join(f"{t.name:>14}" for t in tasks)
    print(header)
    print("-" * len(header))

    for step in range(1, ticks + 1):
        curr = pick_next(tasks)              # O(1) via rb_leftmost in kernel
        update_vruntime(curr, tick_ns)       # advance running task's vruntime
        vr_str = "  ".join(f"{t.vruntime:>14,}" for t in tasks)
        print(f"{step:>4}  {curr.name:<14}  {vr_str}")


# ------------------------------------------------------------------ #
# Demo                                                               #
# ------------------------------------------------------------------ #
if __name__ == "__main__":
    tasks = [
        Task("T1(nice=0)",   0),
        Task("T2(nice=-5)", -5),
        Task("T3(nice=+5)", +5),
        Task("T4(nice=0)",   0),
    ]

    print("=== 10-step CFS simulation (1ms ticks) ===")
    simulate(tasks, ticks=10)

    print("\n=== task_wakeup demo ===")
    t2 = tasks[1]
    print(f"T2 vruntime before sleep simulation: {t2.vruntime:,}")
    t2.vruntime = 0  # simulate: T2 has been asleep, its vruntime is stale
    print(f"T2 vruntime after simulated long sleep (stale): {t2.vruntime:,}")
    task_wakeup(t2, tasks)
    print(f"T2 vruntime after task_wakeup() clamp: {t2.vruntime:,}")
    print("(T2 now enters the runqueue at min_vruntime, not at 0)")
```

---

## 6. Dry Run

### Full 10-Step Simulation

```
Weights: T1=1024  T2=3121  T3=335  T4=1024
Delta per 1ms tick:
  T1: 1,000,000 * 1024 / 1024 = 1,000,000 ns
  T2: 1,000,000 * 1024 / 3121 =   328,100 ns
  T3: 1,000,000 * 1024 /  335 = 3,056,716 ns
  T4: 1,000,000 * 1024 / 1024 = 1,000,000 ns

Step  Running         T1.vr         T2.vr         T3.vr         T4.vr
----  ----------   -----------   -----------   -----------   -----------
Init                         0             0             0             0
   1  T1(nice=0)   1,000,000             0             0             0
      (all=0, T1 wins tiebreak; after: T2/T3/T4 tied at 0)
   2  T2(nice=-5)  1,000,000       328,100             0             0
      (T2 lowest at 0 before tick; after: T3/T4 at 0)
   3  T3(nice=+5)  1,000,000       328,100     3,056,716             0
      (T3 lowest; its vr rockets up)
   4  T4(nice=0)   1,000,000       328,100     3,056,716     1,000,000
      (T4 was 0; now ties T1)
   5  T2(nice=-5)  1,000,000       656,200     3,056,716     1,000,000
      (T2 at 328,100 is min; second update)
   6  T2(nice=-5)  1,000,000       984,300     3,056,716     1,000,000
      (T2 still min at 656,200)
   7  T1(nice=0)   2,000,000       984,300     3,056,716     1,000,000
      (T1 and T4 tied at 1,000,000; T2 at 984,300 wins --
       wait: T2=984,300 < T1=T4=1,000,000 so T2 should run)

--- Correction: re-trace with exact arithmetic ---

Step  Running         T1.vr         T2.vr         T3.vr         T4.vr
----  ----------   -----------   -----------   -----------   -----------
   0                         0             0             0             0
   1  T1           1,000,000             0             0             0
   2  T2(or T3)*           --       328,100             0             0
      *T2 and T3 tied at 0; T2 chosen by index
   3  T3                   --           --     3,056,716             0
   4  T4                   --           --           --     1,000,000
   5  T2             (still 1,000,000)  656,200       --        --
      T2.vr=328,100 < T4.vr=1,000,000 => T2 runs again
   6  T2                   --       984,300           --            --
   7  T2                   --     1,312,400           --            --
      T2.vr=984,300 < T1.vr=1,000,000? YES => T2 runs
   8  T1           2,000,000     1,312,400           --            --
      T2.vr=1,312,400 > T1.vr=1,000,000: T1 runs
   9  T4                   --           --           --     2,000,000
      T2.vr=1,312,400 > T4.vr=1,000,000: T4 runs
  10  T2                   --     1,640,500           --            --
      T2.vr=1,312,400 < T1=T4=2,000,000: T2 runs

After 10 steps:
  T1.vr = 2,000,000  (ran 2 ticks)
  T2.vr = 1,640,500  (ran 5 ticks -- high priority, most runs)
  T3.vr = 3,056,716  (ran 1 tick  -- low priority, rarely scheduled)
  T4.vr = 2,000,000  (ran 2 ticks)

Observation: T2 (nice=-5, weight=3121) ran 5 out of 10 ticks.
T1 and T4 (nice=0, weight=1024) ran 2 ticks each.
T3 (nice=+5, weight=335) ran only 1 tick.
This matches the expected proportional shares:
  T2 share: 3121 / (3121+1024+335+1024) ≈ 57%  (ran 5/10 = 50%)
  T1 share: 1024 / 5504                 ≈ 19%  (ran 2/10 = 20%)
  T4 share: same as T1                  ≈ 19%  (ran 2/10 = 20%)
  T3 share:  335 / 5504                 ≈  6%  (ran 1/10 = 10%)
With only 10 ticks the granularity is coarse but the trend is correct.
```

### task_wakeup Trace

```
After 10 steps: T1.vr=2,000,000  T3.vr=3,056,716  T4.vr=2,000,000

Scenario: T2 slept a long time; its stored vruntime is 0 (stale).
  T2.vruntime = 0   (much less than current min_vruntime)

min_vruntime = min(T1.vr, T3.vr, T4.vr) = 2,000,000

task_wakeup(T2):
  max(T2.vr=0, min_vr=2,000,000) = 2,000,000
  T2.vruntime = 2,000,000

Result: T2 rejoins the runqueue at the front (equal to T1/T4) but does
NOT get credit for all the time it was sleeping. Without this clamp,
T2 would run for 2,000,000 / 328,100 ≈ 6 consecutive ticks before
any other task could preempt it.
```

### Step-by-step trace table (10-tick simulation, nice=[0,-5,5,0])

| Tick | Picked   | Δvruntime  | T1 (n=0) | T2 (n=-5) | T3 (n=+5) | T4 (n=0) | rb_leftmost  |
|------|----------|-----------:|---------:|----------:|----------:|---------:|--------------|
| 0    | (init)   | —          |        0 |         0 |         0 |        0 | T1 (tie)     |
| 1    | T1       | +1,000,000 | 1,000,000|         0 |         0 |        0 | T2 (=0)      |
| 2    | T2       |   +328,100 | 1,000,000|   328,100 |         0 |        0 | T3 (=0)      |
| 3    | T3       | +3,056,716 | 1,000,000|   328,100 | 3,056,716 |        0 | T4 (=0)      |
| 4    | T4       | +1,000,000 | 1,000,000|   328,100 | 3,056,716 |1,000,000 | T2 (=328K)   |
| 5    | T2       |   +328,100 | 1,000,000|   656,200 | 3,056,716 |1,000,000 | T2 (=656K)   |
| 6    | T2       |   +328,100 | 1,000,000|   984,300 | 3,056,716 |1,000,000 | T2 (=984K)   |
| 7    | T2       |   +328,100 | 1,000,000| 1,312,400 | 3,056,716 |1,000,000 | T1 (=1000K)  |
| 8    | T1       | +1,000,000 | 2,000,000| 1,312,400 | 3,056,716 |1,000,000 | T4 (=1000K)  |
| 9    | T4       | +1,000,000 | 2,000,000| 1,312,400 | 3,056,716 |2,000,000 | T2 (=1312K)  |
| 10   | T2       |   +328,100 | 2,000,000| 1,640,500 | 3,056,716 |2,000,000 | T2 (=1640K)  |

Run counts: T1=2, T2=5, T3=1, T4=2 (matches expected weight ratios).

### Sequence/timeline diagram (10-tick scheduler)

```
   tick:   1     2     3     4     5     6     7     8     9    10
           │     │     │     │     │     │     │     │     │     │
   T1   ▕███▏                                          ▕███▏
        nice=0  (1,000,000 ns/tick — runs at ticks 1, 8)

   T2         ▕▒▒▒▏             ▕▒▒▒▏▕▒▒▒▏▕▒▒▒▏                 ▕▒▒▒▏
        nice=-5 (328,100 ns/tick — runs 5x: ticks 2,5,6,7,10)

   T3               ▕░░░░░░░▏
        nice=+5 (3,056,716 ns/tick — runs only once at tick 3)

   T4                     ▕███▏                            ▕███▏
        nice=0  (1,000,000 ns/tick — runs at ticks 4, 9)

   Legend: ▕▒▒▒▏ = high-prio low-cost virtual time   (steep ramp leftward)
           ▕███▏ = nominal nice=0
           ▕░░░▏ = low-prio high-cost virtual time   (steep ramp rightward)

   Distribution after 10 ticks:
     T2 (nice=-5):  ████████████████████████████████  50%  (5/10)
     T1 (nice= 0):  ████████████                      20%  (2/10)
     T4 (nice= 0):  ████████████                      20%  (2/10)
     T3 (nice=+5):  ██████                            10%  (1/10)

   Theoretical CPU shares (proportional to weights):
     w_total = 3121 + 1024 + 335 + 1024 = 5504
     T2: 3121/5504 = 56.7%   T1: 18.6%   T4: 18.6%   T3: 6.1%

   Empirical (10-tick window) is close: 50% / 20% / 20% / 10%.
   Granularity converges over longer windows (sched_period scaling).
```

### Mini-Example: 2 tasks with nice=[0, +10]

```
T_A: nice=0,  weight=1024
T_B: nice=+10, weight=110   (low priority)

Δvr per 1ms tick:
  T_A: 1,000,000 * 1024 / 1024 =  1,000,000 ns
  T_B: 1,000,000 * 1024 /  110 =  9,309,091 ns   (~9.3x slower scheduling)

Both start at vr=0.
  Tick 1: tie → T_A picked. After: T_A.vr=1,000,000  T_B.vr=0.
  Tick 2: T_B has min(0). After: T_A.vr=1,000,000  T_B.vr=9,309,091.
  Tick 3..10: T_A runs every tick (T_A.vr always < T_B.vr until
              T_A reaches ~9,309,091 → at tick 10, T_A.vr=9,000,000,
              still < T_B.vr=9,309,091).

  After 10 ticks: T_A ran 9 times, T_B ran 1 time → 90/10 split.
  Ideal share: 1024 / (1024+110) = 90.3%, 110 / 1134 = 9.7%.  ✓
```

### Edge case: long-sleep wakeup (place_entity vruntime clamp)

```
Setup:
   Three tasks running for 100 ms (100 ticks, ~1ms each):
     after 100 ticks, cfs_rq->min_vruntime ≈ 100,000,000 ns

   T_sleeper has been blocked since the start; T_sleeper.vruntime = 0.
   It now wakes (try_to_wake_up → enqueue_entity → place_entity).

Without clamp (BUG):
   T_sleeper rejoins the rb-tree at vr=0 — far to the left of all
   active tasks. pick_next selects it every tick.
   T_sleeper.vr advances by 1,000,000/tick (nice=0):
     to catch up to vr=100,000,000 takes 100 consecutive ticks.
   For 100 ms, NO other task gets scheduled → 100ms tail latency
   spike for the rest of the system.

With place_entity clamp (correct):
   place_entity():
     vruntime = cfs_rq->min_vruntime           (= 100,000,000)
     se->vruntime = max(se->vruntime, vruntime - sched_latency_ns/2)
                  = max(0, 100,000,000 - 6,000,000)
                  = 94,000,000               ← small wakeup bonus
   T_sleeper enters the tree near the leftmost edge but not far
   ahead of fair tasks; it gets one short slice of preferential
   scheduling, then rejoins the round-robin.

   sched_latency_ns/2 (≈6 ms) is the "wakeup credit" — enough to
   let an interactive task respond quickly without monopolizing
   the CPU for its entire sleep duration.

Linux source: kernel/sched/fair.c::place_entity()
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ A sleeping task's vruntime is stale — capping it    │
   │ to (min_vruntime − wakeup_bonus) is what prevents   │
   │ a long-sleeper from monopolizing the CPU when it    │
   │ wakes. Without this clamp, fairness is destroyed.   │
   └─────────────────────────────────────────────────────┘

---

## 7. Complexity Analysis

| Operation              | Time (kernel)  | Time (simulation) | Space     | Notes                                              |
|------------------------|----------------|-------------------|-----------|----------------------------------------------------|
| `update_vruntime`      | O(1)           | O(1)              | O(1)      | One multiply + divide per tick                     |
| `pick_next_task_fair`  | O(1)           | O(N)              | O(1)      | Kernel: `rb_leftmost` cached pointer; sim: scan    |
| `enqueue_entity`       | O(log N)       | O(log N)          | O(1)      | Red-black tree insert + possible `rb_leftmost` upd |
| `dequeue_entity`       | O(log N)       | O(log N)          | O(1)      | RB-tree remove; leftmost recomputed if needed      |
| `task_wakeup`          | O(1)           | O(N)              | O(1)      | Kernel uses monotone `min_vruntime` counter        |
| Full scheduler tick    | O(log N)       | O(N)              | O(N)      | Dominated by dequeue of old + enqueue of new task  |

**Why O(log N) instead of O(1) for enqueue/dequeue?**
The red-black tree maintains sorted order in O(log N) rotations, ensuring the leftmost node (min vruntime) is always correct. The `rb_leftmost` cache makes *reading* O(1), but *updating* the tree still takes O(log N).

---

## 8. Follow-up / Optimization

### Comparison/tradeoff table: CFS vs BFS vs O(1) vs Round-Robin

```
┌──────────────────┬────────────┬────────────┬────────────┬────────────┐
│ Property         │ CFS (Linux │ BFS (Con   │ O(1)       │ Round-     │
│                  │ 2.6.23+)   │ Kolivas)   │ (Linux 2.6 │ Robin /    │
│                  │            │            │ pre-2.6.23)│ FIFO       │
├──────────────────┼────────────┼────────────┼────────────┼────────────┤
│ Data structure   │ Per-CPU rb-│ Single     │ Per-CPU 2  │ FIFO queue │
│                  │ tree by    │ global     │ priority   │ per prio   │
│                  │ vruntime   │ skip-list  │ bitmap     │ level      │
│                  │            │ doubly-    │ arrays     │            │
│                  │            │ linked     │ (active +  │            │
│                  │            │            │ expired)   │            │
│ Pick-next time   │ O(1) cache │ O(n) scan  │ O(1) bit   │ O(1) deq.  │
│                  │ rb_left-   │ first task │ scan +     │            │
│                  │ most       │            │ deq        │            │
│ Insert/dequeue   │ O(log n)   │ O(1)       │ O(1)       │ O(1)       │
│ Fairness model   │ vruntime-  │ Earliest   │ Heuristic  │ None — RT  │
│                  │ proportion-│ deadline   │ priority + │ first/strict│
│                  │ al to      │ (eligible  │ interactive│ priority   │
│                  │ weight     │ task only) │ bonus      │            │
│ Real-time        │ poor (RT   │ poor       │ poor       │ excellent  │
│ guarantees       │ classes    │            │            │ (SCHED_FIFO│
│                  │ separate)  │            │            │  bypasses  │
│                  │            │            │            │  CFS)      │
│ Scalability      │ Per-CPU rq │ Single     │ Per-CPU rq │ Per-CPU rq │
│                  │ + load_    │ global rq  │ + load_    │            │
│                  │ balance    │ + cache    │ balance    │            │
│                  │            │ thrash on  │            │            │
│                  │            │ many cores │            │            │
│ Cgroup support   │ Yes (full  │ No (single │ Limited    │ No         │
│                  │ cfs_band-  │ flat queue │            │            │
│                  │ width)     │ design)    │            │            │
│ Latency under    │ Good (well-│ Excellent  │ Bursty     │ Determinis-│
│ interactive load │ tuned for  │ on desktop │ (heuristics│ tic but    │
│                  │ desktop)   │ < 16 cores │ misfire)   │ inflexible │
│ Used in          │ Linux      │ Out-of-    │ Linux      │ QuRT, FreeR│
│                  │ mainstream │ tree patch │ pre-2.6.23 │ TOS, Hexa- │
│                  │            │            │            │ gon DSP    │
└──────────────────┴────────────┴────────────┴────────────┴────────────┘

Note: Linux 6.6+ replaced CFS internals with EEVDF (Earliest Eligible
Virtual Deadline First) — still uses an rb-tree but adds a virtual
deadline so that latency-sensitive short-slice tasks are picked first
among the *eligible* set.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ CFS's per-CPU rb-tree gives O(log n) enqueue with   │
   │ O(1) pick-next via the cached leftmost pointer —    │
   │ matching the speed of priority-bitmap O(1)          │
   │ schedulers while delivering proportional fairness   │
   │ that bitmaps cannot express.                        │
   └─────────────────────────────────────────────────────┘

### A. Fixed-Point Arithmetic in `calc_delta_fair`

The kernel avoids 64-bit division per tick with a fixed-point trick. Each task has a precomputed `load_weight.inv_weight` which is `2^32 / weight`. Then:

```c
/*  delta_weighted = delta * (2^32 / weight) >> 32
 *                = delta / weight  (approximately, via multiply-shift)
 *  Much faster than actual 64-bit division on most CPUs.
 */
delta_weighted = ((__u64)delta * lw->inv_weight) >> WMULT_SHIFT;
```

This converts one 64-bit division into one 64-bit multiply + shift, which is significantly faster on both x86 and ARM.

### B. cfs_bandwidth — Cgroup CPU Throttling

When a cgroup has a CPU quota (e.g., 50% of one core), the kernel uses `cfs_bandwidth` to enforce it:

```
struct cfs_bandwidth {
    u64    quota;       /* CPU time allowed per period, e.g. 50ms */
    u64    period;      /* quota reset period, e.g. 100ms          */
    u64    runtime;     /* CPU time remaining in current period     */
};
```

When `runtime` hits 0, all tasks in the cgroup are **throttled**: dequeued from the runqueue and placed on a throttle list. They are re-enqueued when the period resets. This is a hard cap; vruntime-based fairness operates *within* the cgroup after throttling.

### C. NUMA-Aware Load Balancing

On NUMA systems, CFS maintains per-node runqueues and runs `load_balance()` at each tick to migrate tasks between CPUs. The migration considers:
- CPU capacity (heterogeneous cores in `big.LITTLE` / DynamIQ)
- Cache affinity (prefer to keep a task on the CPU it last ran on)
- NUMA distance (prefer same-node migrations)

On a DSP with the AP running a `big.LITTLE` SoC, incorrect `nice` values on the AP's audio threads can cause those threads to be migrated to the LITTLE cluster, introducing latency spikes in DSP IPC.

### D. EEVDF (Earliest Eligible Virtual Deadline First)

Linux 6.6 replaced CFS's pure-vruntime scheduler with **EEVDF**, which adds a "virtual deadline" per task so that tasks with a smaller slice request get preferential access. Under EEVDF, `pick_next` selects the task with the earliest virtual deadline among all *eligible* tasks (those whose virtual start time <= current `min_vruntime`). The rb-tree now has two keys, and the leftmost-eligible node is found with an augmented tree walk.

---

## 9. Connection to Production Code

**Source files (Linux kernel):**
- `kernel/sched/fair.c` — `update_curr()` (calls `update_vruntime()`), `pick_next_task_fair()`, `enqueue_entity()`, `place_entity()`
- `kernel/sched/sched.h` — `struct cfs_rq`, `struct sched_entity`, `prio_to_weight[]`
- `kernel/sched/core.c` — `prio_to_weight[]` definition

Key code fragments from `kernel/sched/fair.c`:

```c
/* update_curr() -- called every scheduler tick for the running task */
static void update_curr(struct cfs_rq *cfs_rq)
{
    struct sched_entity *curr = cfs_rq->curr;
    u64 now  = rq_clock_task(rq_of(cfs_rq));
    u64 delta_exec = now - curr->exec_start;   /* wall-clock time since last update */

    curr->exec_start = now;
    curr->sum_exec_runtime += delta_exec;

    /* vruntime += delta * NICE_0_LOAD / weight  (via fixed-point inv_weight) */
    curr->vruntime += calc_delta_fair(delta_exec, curr);

    /* Update the runqueue's monotone min_vruntime counter.
     * min_vruntime only moves forward, preventing new tasks or waking
     * tasks from seeing a stale (too-low) vruntime reference. */
    update_min_vruntime(cfs_rq);
}

/* pick_next_task_fair() -- O(1) leftmost node read */
static struct task_struct *
pick_next_task_fair(struct rq *rq, struct task_struct *prev, ...)
{
    struct cfs_rq *cfs_rq = &rq->cfs;
    struct sched_entity *se;
    struct rb_node *left = rb_first_cached(&cfs_rq->tasks_timeline);
    if (!left) return NULL;
    se = rb_entry(left, struct sched_entity, run_node);
    return task_of(se);
}

/* place_entity() -- called by enqueue_entity() on wakeup */
static void place_entity(struct cfs_rq *cfs_rq, struct sched_entity *se,
                          int initial)
{
    u64 vruntime = cfs_rq->min_vruntime;
    /* Clamp: waking task gets at most min_vruntime, not its (older) smaller vr */
    se->vruntime = max_vruntime(se->vruntime, vruntime);
}
```

**Relevance to Qualcomm DSP work:**
The AP-side multimedia daemon (`mediaserver`, `audioserver`) creates threads with specific nice values. If a DSP IPC thread on the AP (e.g., `fastrpc` dispatch) is at nice 0 while an audio mixer thread is at nice -5, the mixer can starve the IPC thread, causing `DSP_ENOTREADY` or ADSP timeout errors. Understanding the 1.25x weight ratio per nice step allows an engineer to quantify how much CPU share the IPC thread loses, and whether `SCHED_FIFO` with a real-time priority would be more appropriate.
