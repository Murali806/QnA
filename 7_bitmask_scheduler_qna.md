# File 7: Priority Bitmask Scheduler — Find Worst Running Thread

**Source:** `core/kernel/qurt/kernel/src/scheduler_256_c_bitmask.c`
**Topic:** Real-time OS scheduler using bit manipulation for O(1) priority operations
**Difficulty:** Medium (Part 1) + Hard (Part 2)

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

### Part 1 — Find the Worst Running Thread (Medium)

Given an array `runloop[N]` where each entry encodes a hardware thread as:

```
runloop[i] = (priority << 16) | thread_id
```

Find the entry with the **highest priority number** (= lowest urgency = worst thread).
Return the full word (not just the priority).

**Why "highest number = worst"?** In RTOS convention, priority 0 is most urgent
(will always run), priority 255 is least urgent (runs only when nothing else is
ready). A thread with priority 7 is "worse" than one with priority 1.

**Constraints:**
- N = QURTK_MAX_HTHREADS (typically 4 or 6 hardware threads)
- Priority is an unsigned 16-bit value stored in bits 31..16
- Thread ID is stored in bits 15..0
- The sleeping/idle sentinel: `(0xffff << 16) | thread_id`

### Part 2 — 256-Level Bitmask Scheduler (Hard)

Using a bitmask where bit `p` is set if priority `p` has a ready thread, implement:

1. `find_highest_priority_ready()` — return the priority of the most urgent ready thread
2. `find_lowest_priority_running()` — return the hardware thread running the least urgent thread

Use CTZ (Count Trailing Zeros) / CLZ (Count Leading Zeros) to find set bits in O(1).

Explain when `QURTK_schedule_new` triggers a context switch.

---

## 2. Understanding the Problem

### Part 1: The runloop[] Array

Each hardware thread (hthread) has a slot in `runloop[]`.
The value encodes both the priority of the CURRENTLY RUNNING thread and which
hthread it is, in a single 32-bit word:

```
Bit layout of runloop[i]:

  Bit: 31  30  29  28  27  26  25  24  23  22  21  20  19  18  17  16
       ↑──────────────── priority (16 bits) ─────────────────────────↑

  Bit: 15  14  13  12  11  10   9   8   7   6   5   4   3   2   1   0
       ↑──────────────── thread_id (16 bits) ──────────────────────────↑
```

Example words:

```
Thread 0, priority 3:
  word = (3 << 16) | 0 = 0x00030000
  hex:   0x00030000
  bin:   0000 0000 0000 0011 | 0000 0000 0000 0000

Thread 1, priority 1:
  word = (1 << 16) | 1 = 0x00010001
  hex:   0x00010001

Thread 2, priority 7:
  word = (7 << 16) | 2 = 0x00070002
  hex:   0x00070002
  bin:   0000 0000 0000 0111 | 0000 0000 0000 0010
         ↑─── priority=7 ──↑   ↑─── thread_id=2 ─↑

Thread 3, priority 2:
  word = (2 << 16) | 3 = 0x00020003
```

Full runloop example:

```
runloop[]:
  ┌─────────┬──────────────┬──────────┬──────────────────────────────┐
  │  Index  │   Word (hex) │ Priority │ Thread ID                    │
  ├─────────┼──────────────┼──────────┼──────────────────────────────┤
  │   [0]   │  0x00030000  │    3     │  0  (thread0 running at pri3)│
  │   [1]   │  0x00010001  │    1     │  1  (thread1 running at pri1)│
  │   [2]   │  0x00070002  │    7     │  2  (thread2 running at pri7)│
  │   [3]   │  0x00020003  │    2     │  3  (thread3 running at pri2)│
  └─────────┴──────────────┴──────────┴──────────────────────────────┘
                                ↑
                   Thread 2 has priority 7 = WORST (highest number)
                   → thread 2 is the preemption candidate
```

**Why do we want the worst thread?** When a NEW thread needs to run and there's
no free hthread, we must preempt someone. We preempt the least urgent (worst)
currently-running thread. This gives the new thread a chance to run if it's
more urgent.

### Part 2: The 256-Level Priority Bitmask

With 256 possible priorities, checking all 256 levels linearly is O(256) = O(1)
but with a large constant. Hardware provides a faster way.

The bitmask approach:
- Maintain a bitmask where bit `p` is set if any thread with priority `p` is in
  the ready queue
- Use CTZ (count trailing zeros) to find the LOWEST numbered set bit = highest
  urgency priority in O(1) with a single hardware instruction

On Hexagon DSP, `ct0(reg)` = count trailing zeros (like `__builtin_ctz` in GCC).

```
QURTK_priomask stores which hardware thread is the "lowest priority" (worst) running thread.
The ready queue uses a separate per-priority bitmask structure.
```

For the ready-queue bitmask with 256 bits stored in 8 uint32_t words:

```
priomask_words[8]:

  word[0]: bits 0..31   → priorities 0..31
  word[1]: bits 32..63  → priorities 32..63
  word[2]: bits 64..95  → priorities 64..95
  word[3]: bits 96..127 → priorities 96..127
  word[4]: bits 128..159→ priorities 128..159
  word[5]: bits 160..191→ priorities 160..191
  word[6]: bits 192..223→ priorities 192..223
  word[7]: bits 224..255→ priorities 224..255

Example: priorities 3, 7, 15 have ready threads:
  word[0]: bit 3 and bit 7 and bit 15 set
         = (1<<3) | (1<<7) | (1<<15)
         = 0x00008088

  word[0] in binary:
  Bit: 31  ...  16  15  14  13  12  11  10   9   8   7   6   5   4   3   2   1   0
         0  ...   0   1   0   0   0   0   0   0   0   1   0   0   0   1   0   0   0
                  ↑ pri=15                            ↑ pri=7         ↑ pri=3
  word[0] = 0x00008088

Finding highest-urgency thread (lowest priority number):
  CTZ(word[0]) = CTZ(0x00008088) = CTZ(0b...1000000010001000)

  0x8088 = 0b 1000 0000 1000 1000
  CTZ = position of lowest set bit = bit 3 → priority = 3 ✓ (most urgent)
```

---

### Big-Picture Flow — Scheduler Decision On Wake/Create

```
┌────────────────────────────────────────────────────────────────────────┐
│              QURTK_schedule_new — full decision flow                   │
└────────────────────────────────────────────────────────────────────────┘

   ┌────────────────────────┐
   │ Event: T_new becomes   │
   │ ready (wake / create)  │
   │ T_new->prio = P_new    │
   └───────────┬────────────┘
               │
               ▼
   ┌────────────────────────┐         ┌────────────────────────┐
   │ Lookup currently       │────────▶│ T_me on hthread H      │
   │ running thread T_me    │         │ T_me->prio = P_me      │
   │ on this hthread        │         └───────────┬────────────┘
   └────────────────────────┘                     │
                                                  ▼
                                  ┌─────────────────────────────────┐
                                  │ Compare: P_new < P_me ?         │
                                  └────┬─────────────────────┬──────┘
                                  YES  │                  NO │
                                       ▼                     ▼
                       ┌────────────────────────┐  ┌────────────────────────┐
                       │ ENQUEUE T_me on        │  │ ENQUEUE T_new on its   │
                       │ ready_queue at P_me    │  │ ready_queue at P_new   │
                       │ priomask_set(P_me)     │  │ priomask_set(P_new)    │
                       └───────────┬────────────┘  └───────────┬────────────┘
                                   ▼                           ▼
                       ┌────────────────────────┐  ┌────────────────────────┐
                       │ runloop[H] =           │  │ Need IPI?              │
                       │   (P_new<<16) | H      │  │ Scan runloop[]:        │
                       │ (atomic update)        │  │   if any P_me' > P_new │
                       └───────────┬────────────┘  │   send IPI to that     │
                                   ▼               │   hthread to reschedule│
                       ┌────────────────────────┐  └───────────┬────────────┘
                       │ thread_switch(T_me,    │              │
                       │     T_new)             │              ▼
                       │ → save regs, restore   │  ┌────────────────────────┐
                       │   T_new context        │  │ T_me CONTINUES running │
                       └───────────┬────────────┘  └────────────────────────┘
                                   ▼
                       ┌────────────────────────┐
                       │ T_new now executing    │
                       │ on hthread H           │
                       └────────────────────────┘

Find-worst path (used by IPI scan and preemption candidate selection):

   runloop[0..N-1]                        ─────  CTZ on QURTK_priomask
        │                                    │
        ▼                                    ▼
   QURTK_get_worst()  ─────► hthread index   highest-urgency hthread
   (linear unsigned max)     of WORST thread  with open IMASK
                             (preemption tgt)
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Packing (priority<<16)|tid lets a single unsigned   │
│ integer COMPARE answer "which thread is the worst?" │
│ in one instruction — no struct-field extraction.    │
└─────────────────────────────────────────────────────┘
```

---

## 3. Visual Walkthrough

### Part 1: QURTK_get_worst() — Linear Scan

```
runloop = [0x00030000, 0x00010001, 0x00070002, 0x00020003]
           thread0      thread1      thread2      thread3
           pri=3        pri=1        pri=7        pri=2

Step 1: worst = runloop[0] = 0x00030000

Step 2: i=1: runloop[1]=0x00010001 > worst(0x00030000)?
         0x00010001 > 0x00030000?
         NO (0x0001... < 0x0003...) → worst unchanged

  Comparison works because priority is in the HIGH 16 bits:
  0x00010001 = 00000000 00000001 | 00000000 00000001
               priority=1 < 3    thread_id=1
  A word with lower priority (higher urgency) has SMALLER numeric value
  → largest word = worst (highest priority number)

Step 3: i=2: runloop[2]=0x00070002 > worst(0x00030000)?
         0x00070002 > 0x00030000? YES → worst = 0x00070002

Step 4: i=3: runloop[3]=0x00020003 > worst(0x00070002)?
         0x00020003 > 0x00070002? NO → worst unchanged

Result: worst = 0x00070002
  thread_id = worst & 0xFFFF = 0x0002 = 2
  priority  = worst >> 16    = 0x0007 = 7

  → Thread 2, running at priority 7, is the worst/preemption candidate.
```

Step-by-step trace with word values:

```
Iteration:  worst (hex)   │ candidate (hex)  │ candidate > worst?
──────────────────────────┼──────────────────┼──────────────────
  start     0x00030000    │       —          │  —
  i=1       0x00030000    │  0x00010001      │  NO (0x0001 < 0x0003)
  i=2       0x00070002    │  0x00070002      │  YES → update worst
  i=3       0x00070002    │  0x00020003      │  NO (0x0002 < 0x0007)
──────────────────────────┴──────────────────┴──────────────────
  result    0x00070002  → thread_id=2, priority=7
```

### Part 2: 256-Level Bitmask — CTZ-Based Priority Find

The production code (`QURTK_schedule_highest`) uses `Q6_R_ct0_R(QURTK_priomask)`.

`QURTK_priomask` here is a **single 32-bit word** tracking which of the N
hardware thread slots has the lowest-priority (worst) running thread.

But for the ready-queue priority scan, imagine an 8-word bitmask:

```
Ready queue bitmask (256 bits = 8 × uint32_t):
  Priorities with ready threads: 3, 35, 200

  word[0] = (1 << 3)   = 0x00000008   (priority 3 ready)
  word[1] = (1 << 3)   = 0x00000008   (priority 35 = 32+3, bit 3 of word[1])
  word[2] = 0
  word[3] = 0
  word[4] = 0
  word[5] = 0
  word[6] = (1 << 8)   = 0x00000100   (priority 200 = 192+8, bit 8 of word[6])
  word[7] = 0

Finding the highest-urgency (lowest-numbered) ready thread:

  Scan words from 0 upward until non-zero:
    word[0] = 0x00000008 ≠ 0 → found!

  Within word[0], find lowest set bit:
    CTZ(0x00000008) = CTZ(0b...1000) = 3
    Global priority = word_index * 32 + CTZ = 0 * 32 + 3 = 3 ✓

  Total: scanned 1 word + 1 CTZ operation = O(8) scan + O(1) per word
  In practice O(1) because priority 0..31 words are non-empty first.
```

CTZ (Count Trailing Zeros) — bit position of lowest set bit:

```
Value:  0b 0000 0000 0000 0000 0000 0000 0000 1000
                                              ↑
                                         bit 3 is the lowest set bit

CTZ(0x00000008) = 3

Value:  0b 0000 0000 0000 0000 1000 0000 1000 1000
                                              ↑
                                         bit 3 is still lowest

CTZ(0x00008088) = 3  ← priorities 3, 7, 15 ready → 3 is most urgent
```

CLZ (Count Leading Zeros) — position from MSB:

```
Value:  0b 0000 0000 0000 0000 0000 0000 0000 1000
         ↑
   leading zeros: 28

CLZ(0x00000008) = 28
Highest set bit = 31 - CLZ = 31 - 28 = 3  ← same result in this case

For 0x00008088:
  CLZ(0x00008088) = 16  (leading zeros before bit 15)
  Highest set bit = 31 - 16 = 15  ← this gives the LEAST urgent priority

Summary:
  CTZ → LOWEST  set bit → HIGHEST urgency priority (smallest number)
  CLZ → HIGHEST set bit → LOWEST  urgency priority (largest number)

The scheduler needs both:
  CTZ: find the highest-urgency READY thread to run next
  CLZ: find the lowest-urgency RUNNING thread to preempt
```

### State-Evolution: 256-Bit Ready Bitmask Across 4 Thread Events

We focus on `word[0]` (priorities 0..31) and watch CTZ across 4 events.

```
Legend: bit positions ─── 31  ...  16  15  ...   8   7   6   5   4   3   2   1   0
                                                         │   │   │   │   │   │   │
                                                       pri=7 ... pri=3 pri=2 pri=1 pri=0

E0 (initial, priority 5 ready):
  word[0] = 0000 0000 0000 0000 0000 0000 0010 0000  = 0x00000020
                                              ▲
                                          pri 5
  CTZ = 5 → highest-urgency ready = priority 5

E1 (event: priority 3 becomes ready — wake from timer):
  word[0] = 0000 0000 0000 0000 0000 0000 0010 1000  = 0x00000028
                                              ▲   ▲
                                          pri 5  pri 3
  CTZ = 3 → highest-urgency now priority 3 ◀─── change!

E2 (event: priority 0 IRQ handler woken):
  word[0] = 0000 0000 0000 0000 0000 0000 0010 1001  = 0x00000029
                                              ▲   ▲ ▲
                                          pri 5  pri 3 pri 0
  CTZ = 0 → most urgent jumps to 0 ◀─── ISR thread runs!

E3 (event: priority 0 ISR completes — clear bit 0):
  word[0] = 0000 0000 0000 0000 0000 0000 0010 1000  = 0x00000028
                                              ▲   ▲
                                          pri 5  pri 3
  CTZ = 3 → falls back to priority 3 (next pending)
```

Side-by-side snapshot of the bitmask + currently-running set:

| Event | word[0]      | Ready prios | CTZ → next | Currently running | Action                       |
|-------|--------------|-------------|------------|-------------------|------------------------------|
| E0    | `0x00000020` | {5}         | 5          | idle              | dispatch pri 5               |
| E1    | `0x00000028` | {3, 5}      | 3          | pri 5             | preempt 5 → run 3            |
| E2    | `0x00000029` | {0, 3, 5}   | 0          | pri 3             | preempt 3 → run 0 (ISR)      |
| E3    | `0x00000028` | {3, 5}      | 3          | pri 0 finishing   | resume 3                     |

### Sequence/Timeline: Thread State Transitions on Tick Events

```
TIME ──▶
                t0       t1        t2        t3        t4        t5
                │        │         │         │         │         │
hthread 0       ┌────────┐         ┌────────────────────┐
T_audio (pri 5) │ RUN    │         │     RUN            │
                └────────┘         └────────────────────┘
                         ┌────────┐                    ┌────────────
                         │ READY  │  preempted by 3     │ RUN (resumed)
                         └────────┘                    └────────────
                                   ┌──────────┐
T_sensor (pri 3)                   │ RUN      │       ┌──┐
                                   └──────────┘       │RD│
                                              ┌──┐    └──┘
                                              │RD│ readied again (e2)
                                              └──┘
                                                       ┌──┐
T_isr (pri 0)                                          │RUN│
                                                       └──┘

Bitmask word[0] timeline:
                0x00000000  0x00000020  0x00000028  0x00000029  0x00000028
                idle        {5}         {3,5}       {0,3,5}     {3,5}
                            ▲           ▲            ▲           ▲
                        pri 5 wakes  pri 3 wakes  pri 0 IRQ   pri 0 done

Scheduler call sequence:
  t0: idle
  t1: schedule_new(T_audio): no T_me → run T_audio
  t2: schedule_new(T_sensor, T_audio): 3<5 → preempt audio, run sensor
  t3: schedule_new(T_isr, T_sensor): 0<3 → preempt sensor, run ISR
  t4: T_isr exits → schedule_highest(): CTZ(0x28)=3 → resume sensor
  t5: T_sensor exits → schedule_highest(): CTZ(0x20)=5 → resume audio
```

### Step-by-Step Trace Table — Scheduler Operations Across Tick Events

| Tick | Event              | priomask word[0] | CTZ result | runloop[H] (H=0)  | Decision                |
|------|--------------------|------------------|-----------|--------------------|-------------------------|
| t0   | system idle        | `0x00000000`     | 32 (none) | `0xFFFF0000` idle  | run idle thread         |
| t1   | T_audio (pri 5) ready | `0x00000020`  | 5         | `0xFFFF0000`       | dispatch T_audio        |
| t1+  | T_audio runs       | `0x00000000`     | (empty)   | `0x00050000`       | running                 |
| t2   | T_sensor (pri 3) wakes | `0x00000008` | 3         | `0x00050000`       | 3 < 5 → preempt audio   |
| t2+  | T_sensor runs      | `0x00000020`     | 5         | `0x00030000`       | T_audio in ready q      |
| t3   | T_isr (pri 0) IRQ  | `0x00000021`     | 0         | `0x00030000`       | 0 < 3 → preempt sensor  |
| t3+  | T_isr runs         | `0x00000028`     | 3         | `0x00000000`       | T_sensor + T_audio queued |
| t4   | T_isr completes    | `0x00000028`     | 3         | (empty)            | dispatch T_sensor (CTZ=3) |
| t5   | T_sensor exits     | `0x00000020`     | 5         | `0x00030000` ▶ idle| dispatch T_audio (CTZ=5) |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The bitmask + CTZ replaces a 256-element scan with  │
│ a single hardware instruction. Every wake/sleep is  │
│ O(1), giving the RTOS its bounded worst-case time.  │
└─────────────────────────────────────────────────────┘
```

---

## 4. Approach & Algorithm

### Part 1: QURTK_get_worst()

```
get_worst(runloop[], N):
  worst = runloop[0]
  for i = 1 to N-1:
    if runloop[i] > worst:   ← unsigned comparison!
      worst = runloop[i]
  return worst               ← return full word; caller extracts thread_id with & 0xFFFF
```

**Critical detail:** The comparison must be UNSIGNED. An idle/sleeping thread
is encoded as `(0xffff << 16) | thread_id = 0xFFFFxxxx`. In signed 32-bit
arithmetic, 0xFFFF0000 is negative (-65536), which would be "less than" active
threads. In unsigned arithmetic, 0xFFFF0000 is 4294836224, which is correctly
"greater than" any real priority. The idle thread should be findable as "worst"
when all others are active.

```
Idle sentinel encoding (from scheduler_256_c_bitmask.c):
  QURTK_runlist_remove: runloop[hthread] = (0xffff << 16) | hthread
  
  0xffff << 16 = 0xFFFF0000
  
  As unsigned: 4294836224  ← always greater than any active thread word
  As signed:  -65536       ← would be LESS than priority 1 thread ← BUG if signed!
```

### Part 2: Bitmask Scheduler

```
find_highest_priority_ready(priomask_words[8]):
  for word_idx = 0 to 7:
    if priomask_words[word_idx] != 0:
      bit = CTZ(priomask_words[word_idx])
      return word_idx * 32 + bit
  return -1  (no ready thread)

find_lowest_priority_ready(priomask_words[8]):
  for word_idx = 7 downto 0:
    if priomask_words[word_idx] != 0:
      bit = 31 - CLZ(priomask_words[word_idx])
      return word_idx * 32 + bit
  return -1  (no ready thread)

set_priority_ready(p, priomask_words[8]):
  priomask_words[p / 32] |= (1 << (p % 32))

clear_priority_ready(p, priomask_words[8]):
  priomask_words[p / 32] &= ~(1 << (p % 32))
```

### QURTK_schedule_new — Context Switch Decision

```c
void QURTK_schedule_new(QURTK_thread_context *new,
                        QURTK_thread_context *me,
                        unsigned int hthread)
{
    if (new->prio < me->prio) {
        // New thread has HIGHER urgency (lower number = more urgent)
        // Preempt "me" and run "new"
        ready_enqueue(me);       // put me back in the ready queue
        QURTK_runlist_switch(me, new, hthread);  // update runloop[hthread]
        QURTK_thread_switch(me, new);            // actual context switch
    } else {
        // New thread has LOWER or equal urgency
        // Put new in the ready queue; me keeps running
        ready_enqueue(new);
        QURTK_thread_switch(me, me);  // no switch (me continues)
    }
}
```

Context switch trigger condition:

```
Switch happens if:  new->prio < me->prio
                    ↑─────────────────────
                    new has a SMALLER priority number = HIGHER urgency

No switch if:       new->prio >= me->prio
                    new is same urgency or less urgent than current
```

Visual decision tree:

```
New thread arrives with priority P_new:
  Current thread running with priority P_me:

  P_new < P_me  →  PREEMPT current, run new
  P_new >= P_me →  Enqueue new, current continues

Example:
  me  = priority 5
  new = priority 3  →  3 < 5  →  PREEMPT (new is more urgent)
  new = priority 7  →  7 >= 5 →  ENQUEUE (new is less urgent)
  new = priority 5  →  5 >= 5 →  ENQUEUE (equal priority: FIFO within level)
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <string.h>

#define MAX_HTHREADS 6
#define PRIO_LEVELS  256
#define PRIO_WORDS   (PRIO_LEVELS / 32)   /* 8 words for 256-level bitmask */
#define NIL_PRIORITY 0xffff

/* ── runloop entry encoding ─────────────────────────────────────────────── */

/*
 * Pack a (priority, thread_id) pair into one uint32_t.
 * Priority is in the HIGH 16 bits for unsigned comparison to work:
 *   higher priority number → larger word value → found by QURTK_get_worst().
 */
static inline uint32_t make_runloop_entry(uint16_t priority, uint16_t thread_id)
{
    return ((uint32_t)priority << 16) | (uint32_t)thread_id;
}

/* Extract priority from runloop word */
static inline uint16_t runloop_priority(uint32_t word) { return (uint16_t)(word >> 16); }
/* Extract thread_id from runloop word */
static inline uint16_t runloop_thread(uint32_t word)   { return (uint16_t)(word & 0xFFFF); }

/* Idle sentinel: a sleeping thread appears "worst" so it never blocks preemption */
#define IDLE_ENTRY(tid)  make_runloop_entry(0xFFFF, (tid))

/* ── Part 1: QURTK_get_worst ─────────────────────────────────────────────── */

/*
 * QURTK_get_worst()
 *
 * Find the hardware thread currently running the LOWEST urgency (worst) thread.
 * "Worst" = highest priority number (0 = most urgent, 0xFFFF = sleeping).
 *
 * Returns the full runloop word (caller extracts thread_id with & 0xFFFF).
 *
 * Matches exactly: scheduler_256_c_bitmask.c lines 88-99
 */
uint32_t QURTK_get_worst(uint32_t runloop[], int N)
{
    int i;
    uint32_t worst = runloop[0];   /* start with thread 0 */

    for (i = 1; i < N; i++) {
        /*
         * UNSIGNED comparison is critical.
         * Idle entry = 0xFFFF0000 | tid.
         * In unsigned: 0xFFFF0000 > any active entry (0x0000xxxx..0x00FFxxxx).
         * In signed:   0xFFFF0000 is NEGATIVE → would be "less than" → bug!
         */
        if (runloop[i] > worst) {   /* unsigned > : correct behavior */
            worst = runloop[i];
        }
    }

    return worst;  /* caller: thread_id = worst & 0xFFFF; priority = worst >> 16 */
}

/* ── Part 2: 256-Level Priority Bitmask ──────────────────────────────────── */

/*
 * priomask: 256-bit bitmask, stored as 8 x uint32_t.
 * Bit p is set when a thread of priority p is in the ready queue.
 *
 *   word[k] covers priorities [32k .. 32k+31]
 *   bit b within word[k] represents priority 32k + b
 */
typedef struct {
    uint32_t words[PRIO_WORDS];  /* 8 words × 32 bits = 256 bits */
} priomask_t;

/* Set bit for priority p (mark priority p as having a ready thread) */
static inline void priomask_set(priomask_t *pm, uint32_t p)
{
    pm->words[p / 32] |= (1u << (p % 32));
}

/* Clear bit for priority p */
static inline void priomask_clear(priomask_t *pm, uint32_t p)
{
    pm->words[p / 32] &= ~(1u << (p % 32));
}

/* Test if priority p has a ready thread */
static inline int priomask_test(const priomask_t *pm, uint32_t p)
{
    return (pm->words[p / 32] >> (p % 32)) & 1;
}

/*
 * find_highest_priority_ready()
 *
 * Find the smallest priority number (= highest urgency) that has a ready thread.
 * Uses CTZ (count trailing zeros) to find the lowest set bit in each word.
 *
 * CTZ(x) = position of the least significant set bit of x.
 *   CTZ(0b00001000) = 3
 *   CTZ(0b00000001) = 0
 *   CTZ(0b10000000) = 7
 *
 * Returns the priority (0..255), or -1 if no ready thread.
 *
 * Hardware: Hexagon ct0() instruction, ARM CLZ+RBIT, x86 BSF/TZCNT
 * C builtin: __builtin_ctz(x)
 */
int find_highest_priority_ready(const priomask_t *pm)
{
    int k;
    for (k = 0; k < PRIO_WORDS; k++) {
        if (pm->words[k] != 0) {
            /* __builtin_ctz returns position of lowest set bit */
            int bit = __builtin_ctz(pm->words[k]);
            return k * 32 + bit;  /* global priority = word_base + bit */
        }
    }
    return -1;  /* no ready thread */
}

/*
 * find_lowest_priority_ready()
 *
 * Find the largest priority number (= lowest urgency) in the ready queue.
 * Uses CLZ (count leading zeros): highest set bit = 31 - CLZ(word).
 *
 * CLZ(x) = number of leading zero bits above the highest set bit.
 *   CLZ(0b00001000) = 28  → highest bit = 31-28 = 3
 *   CLZ(0b10000000) = 24  → highest bit = 31-24 = 7 (for 8-bit example)
 *   CLZ(0x80000000) = 0   → highest bit = 31
 *
 * Returns the priority (0..255), or -1 if no ready thread.
 */
int find_lowest_priority_ready(const priomask_t *pm)
{
    int k;
    for (k = PRIO_WORDS - 1; k >= 0; k--) {
        if (pm->words[k] != 0) {
            int bit = 31 - __builtin_clz(pm->words[k]);
            return k * 32 + bit;
        }
    }
    return -1;
}

/* ── Context switch decision ──────────────────────────────────────────────── */

typedef struct {
    unsigned char prio;     /* thread priority (0=most urgent) */
    unsigned int  hthread;  /* hardware thread slot (0..N-1) */
    /* ... other fields ... */
} QURTK_thread_context;

/*
 * should_preempt()
 *
 * Return 1 if the new thread should preempt the current thread (me).
 * Mirrors the core decision in QURTK_schedule_new:
 *
 *   if (new->prio < me->prio)  ← switch to new (new is more urgent)
 *   else                       ← enqueue new, me continues
 *
 * Lower priority number = higher urgency.
 */
int should_preempt(const QURTK_thread_context *new_thread,
                   const QURTK_thread_context *me)
{
    return (new_thread->prio < me->prio);
}
```

### Python Implementation

```python
# ── Part 1: runloop encoding and get_worst ────────────────────────────────

def make_runloop_entry(priority, thread_id):
    """
    Pack (priority, thread_id) into a single 32-bit word.
    Priority in high 16 bits so unsigned comparison gives correct ordering.
    """
    assert 0 <= priority  <= 0xFFFF
    assert 0 <= thread_id <= 0xFFFF
    return (priority << 16) | thread_id

def runloop_priority(word):
    """Extract priority from runloop word (high 16 bits)."""
    return word >> 16

def runloop_thread_id(word):
    """Extract thread_id from runloop word (low 16 bits)."""
    return word & 0xFFFF

IDLE_PRIORITY = 0xFFFF  # sleeping/idle sentinel

def get_worst(runloop):
    """
    QURTK_get_worst(): find hardware thread with highest priority number.
    Returns the full runloop word.

    Corresponds to scheduler_256_c_bitmask.c: QURTK_get_worst()

    The key trick: priority is in the HIGH bits, so a simple integer
    'max()' over all runloop entries correctly identifies the worst thread.
    Python integers are signed-aware but behave correctly here since
    0xFFFF0000 > 0x00070002 in both signed and unsigned interpretation
    for positive priorities.

    >>> runloop = [
    ...   make_runloop_entry(3, 0),   # thread0, pri=3
    ...   make_runloop_entry(1, 1),   # thread1, pri=1
    ...   make_runloop_entry(7, 2),   # thread2, pri=7  ← worst
    ...   make_runloop_entry(2, 3),   # thread3, pri=2
    ... ]
    >>> worst = get_worst(runloop)
    >>> runloop_thread_id(worst)
    2
    >>> runloop_priority(worst)
    7
    """
    return max(runloop)   # max of unsigned 32-bit words = worst thread


# ── Part 2: 256-level priority bitmask ──────────────────────────────────────

class PriorityBitmask:
    """
    256-level priority bitmask: bit p is set if priority p has a ready thread.
    Stored as 8 × 32-bit Python integers.

    Bit layout:
      words[0]: priorities  0.. 31
      words[1]: priorities 32.. 63
      words[2]: priorities 64.. 95
      ...
      words[7]: priorities 224..255
    """

    PRIO_LEVELS = 256
    NUM_WORDS   = PRIO_LEVELS // 32   # = 8

    def __init__(self):
        self.words = [0] * self.NUM_WORDS

    def set(self, priority):
        """Mark priority p as having a ready thread."""
        self.words[priority // 32] |= (1 << (priority % 32))

    def clear(self, priority):
        """Mark priority p as having no ready thread."""
        self.words[priority // 32] &= ~(1 << (priority % 32))

    def test(self, priority):
        """Return True if priority p has a ready thread."""
        return bool((self.words[priority // 32] >> (priority % 32)) & 1)

    def _ctz(self, x):
        """Count trailing zeros (position of lowest set bit). x must be != 0."""
        # Equivalent to __builtin_ctz(x) in C
        # Brian Kernighan's method: x & -x gives lowest set bit
        # Then count its position
        bit = x & (-x)              # isolate lowest set bit
        return bit.bit_length() - 1  # position = log2(bit)

    def _clz(self, x):
        """Count leading zeros for a 32-bit value. x must be != 0."""
        return 31 - (x.bit_length() - 1)

    def find_highest_urgency(self):
        """
        Return the smallest priority number (most urgent) with a ready thread.
        Uses CTZ to find lowest set bit in each word.
        O(1) amortized (at most 8 word checks, 1 CTZ).

        Returns -1 if no ready thread.
        """
        for k, word in enumerate(self.words):
            if word != 0:
                bit = self._ctz(word)         # lowest set bit position
                return k * 32 + bit           # global priority

        return -1  # empty ready queue

    def find_lowest_urgency(self):
        """
        Return the largest priority number (least urgent) with a ready thread.
        Uses CLZ / highest bit to find the highest set bit in each word.
        O(1) amortized (at most 8 word checks, 1 CLZ).

        Returns -1 if no ready thread.
        """
        for k in range(self.NUM_WORDS - 1, -1, -1):
            word = self.words[k]
            if word != 0:
                bit = word.bit_length() - 1   # highest set bit position
                return k * 32 + bit

        return -1

    def __repr__(self):
        set_bits = [p for p in range(self.PRIO_LEVELS) if self.test(p)]
        return f"PriorityBitmask(ready_priorities={set_bits})"


# ── Context switch logic ──────────────────────────────────────────────────

def should_preempt(new_priority, current_priority):
    """
    Return True if the new thread should preempt the current thread.

    Mirrors QURTK_schedule_new core logic:
      if (new->prio < me->prio)  → preempt (new is MORE urgent)
      else                       → enqueue (new is less urgent or equal)

    Lower number = higher urgency.

    >>> should_preempt(new_priority=3, current_priority=5)
    True   (priority 3 > priority 5 in urgency)
    >>> should_preempt(new_priority=7, current_priority=5)
    False  (priority 7 < priority 5 in urgency)
    >>> should_preempt(new_priority=5, current_priority=5)
    False  (equal priority: no preemption, FIFO within same level)
    """
    return new_priority < current_priority


def schedule_new(new_prio, me_prio, runloop, hthread, ready_queue):
    """
    Simulate QURTK_schedule_new decision.

    Returns: ('switch', description) or ('enqueue', description)
    """
    if should_preempt(new_prio, me_prio):
        # Preempt: put me in ready queue, run new on this hthread
        ready_queue.append(('me', me_prio))
        runloop[hthread] = make_runloop_entry(new_prio, hthread)
        return ('switch', f'Preempt pri={me_prio} on hthread={hthread}, '
                          f'run new pri={new_prio}')
    else:
        # Don't preempt: put new in ready queue
        ready_queue.append(('new', new_prio))
        return ('enqueue', f'New pri={new_prio} queued; '
                           f'me pri={me_prio} continues on hthread={hthread}')


# ── Demo ──────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    print("=" * 60)
    print("Part 1: QURTK_get_worst() demo")
    print("=" * 60)

    runloop = [
        make_runloop_entry(3, 0),
        make_runloop_entry(1, 1),
        make_runloop_entry(7, 2),
        make_runloop_entry(2, 3),
    ]

    print("runloop entries:")
    for i, w in enumerate(runloop):
        print(f"  [{i}] 0x{w:08X}  pri={runloop_priority(w):3d}  "
              f"tid={runloop_thread_id(w)}")

    worst = get_worst(runloop)
    print(f"\nWorst: 0x{worst:08X}")
    print(f"  thread_id = {runloop_thread_id(worst)}")
    print(f"  priority  = {runloop_priority(worst)}")

    print("\n" + "=" * 60)
    print("Part 2: 256-level bitmask demo")
    print("=" * 60)

    bm = PriorityBitmask()
    bm.set(3)
    bm.set(7)
    bm.set(15)
    bm.set(200)

    print(f"Bitmask: {bm}")
    print(f"word[0] = 0x{bm.words[0]:08X}  "
          f"(binary: {bm.words[0]:032b})")
    print(f"Highest urgency (lowest number): {bm.find_highest_urgency()}")
    print(f"Lowest urgency  (highest number): {bm.find_lowest_urgency()}")

    print("\n" + "=" * 60)
    print("Part 3: Context switch decisions")
    print("=" * 60)

    test_cases = [
        (3, 5, "new more urgent"),
        (7, 5, "new less urgent"),
        (5, 5, "equal priority"),
        (0, 255, "highest urgency preempts lowest"),
    ]

    for new_p, me_p, desc in test_cases:
        result = "PREEMPT" if should_preempt(new_p, me_p) else "ENQUEUE"
        print(f"  new_prio={new_p:3d}, me_prio={me_p:3d} → {result:7s}  ({desc})")
```

---

## 6. Dry Run with Multiple Examples

### Example 1: Part 1 — Identify preemption candidate

```
Scenario: 4 hardware threads running tasks

  runloop[0] = (3 << 16) | 0 = 0x00030000  → audio decoder,     pri=3
  runloop[1] = (1 << 16) | 1 = 0x00010001  → interrupt handler,  pri=1
  runloop[2] = (7 << 16) | 2 = 0x00070002  → background sync,   pri=7
  runloop[3] = (2 << 16) | 3 = 0x00020003  → sensor fusion,     pri=2

  Numeric comparison (unsigned):
  0x00030000 = 196608
  0x00010001 = 65537
  0x00070002 = 458754   ← MAXIMUM
  0x00020003 = 131075

  get_worst() returns 0x00070002.
  thread_id = 2 (background sync) → PREEMPTION CANDIDATE

New thread arrives: WiFi driver, priority=5
  should_preempt(5, me=1) for interrupt handler hthread=1? 5 < 1? NO
  should_preempt(5, me=3) for audio decoder? 5 < 3? NO
  should_preempt(5, me=7) for background sync hthread=2? 5 < 7? YES!

  → Preempt background sync on hthread=2, run WiFi driver at priority 5.
  → QURTK_runlist_switch updates runloop[2] = (5<<16)|2 = 0x00050002
  → Background sync goes to ready queue.
```

### Example 2: Part 1 — Idle thread as sentinel

```
Scenario: 2 out of 4 threads are sleeping

  runloop[0] = (1 << 16) | 0 = 0x00010000   → running, pri=1
  runloop[1] = (0xFFFF<<16)| 1 = 0xFFFF0001 → sleeping/idle
  runloop[2] = (2 << 16) | 2 = 0x00020002   → running, pri=2
  runloop[3] = (0xFFFF<<16)| 3 = 0xFFFF0003 → sleeping/idle

  Unsigned max:
  0x00010000 = 65536
  0xFFFF0001 = 4294836225  ← sleeping thread appears "worst"
  0x00020002 = 131074
  0xFFFF0003 = 4294836227  ← even larger (same priority, higher tid)

  get_worst() = 0xFFFF0003 → thread_id=3, priority=0xFFFF (sleeping)

  If a new thread arrives (pri=4):
    current worst = sleeping thread on hthread 3
    should_preempt(4, 0xFFFF)? → 4 < 0xFFFF? YES!
    → Wake up hthread 3, assign new thread there.

  This is correct behavior: sleeping hthreads should always be "available"
  for new work.

  If signed comparison were used:
    0xFFFF0001 as int32_t = -65535  ← would appear LESS than priority 1!
    get_worst() would wrongly return thread 2 (priority=2) as worst
    instead of the sleeping thread.
    → BUG: sleeping thread never identified as available.
```

### Example 3: Part 2 — Bitmask in action

```
Ready queue state: priorities 0, 3, 63, 128, 255

Set up bitmask:
  word[0]: priority 0 (bit 0) and priority 3 (bit 3)
    word[0] = (1<<0)|(1<<3) = 0b00000000_00000000_00000000_00001001
            = 0x00000009

  word[1]: priority 63 = 32+31 → word[1], bit 31
    word[1] = (1<<31) = 0x80000000

  word[2]: empty

  word[3]: empty

  word[4]: priority 128 = 4*32+0 → word[4], bit 0
    word[4] = (1<<0) = 0x00000001

  word[7]: priority 255 = 7*32+31 → word[7], bit 31
    word[7] = (1<<31) = 0x80000000

words array: [0x00000009, 0x80000000, 0, 0, 0x00000001, 0, 0, 0x80000000]

find_highest_urgency():
  k=0: word[0]=0x00000009 ≠ 0
    CTZ(0x00000009) = CTZ(0b...1001) = 0  ← bit 0 is lowest set
    return 0*32 + 0 = 0  ✓ (priority 0 is most urgent)

find_lowest_urgency():
  k=7 (start from top): word[7]=0x80000000 ≠ 0
    bit = bit_length-1 = 32-1 = 31
    return 7*32 + 31 = 255  ✓ (priority 255 is least urgent)
```

### Example 4: CTZ vs CLZ illustrated

```
Value: 0x00008088 = 0b00000000000000001000000010001000

CTZ (count trailing zeros):
  ...1000000010001000
               ↑
  Counting from right: 3 trailing zeros before first '1'
  CTZ = 3  → lowest set bit is at position 3 → priority 3 is most urgent ready

CLZ (count leading zeros):
  00000000000000001000000010001000
  ↑──────────── 16 leading zeros ─
  CLZ = 16  → highest set bit at position 31-16 = 15 → priority 15 is least urgent ready

So for word = 0x00008088 (priorities 3, 7, 15 ready):
  Most urgent (min priority): CTZ → bit 3  → priority 3
  Least urgent (max priority): 31 - CLZ → bit 15 → priority 15

  These two instructions give you both ends of the ready queue in O(1).
```

### Mini-Example — Two-hthread System with Interleaved Wake

```
N=2 (only 2 hardware threads), trace 4 events:

Initial:   runloop = [0xFFFF0000, 0xFFFF0001]   (both idle)
                       hthread 0     hthread 1

E1: T_A (pri 4) wakes, dispatched to hthread 0
    runloop = [0x00040000, 0xFFFF0001]
    get_worst() → max(0x00040000, 0xFFFF0001) = 0xFFFF0001 → tid=1 (idle)
    QURTK_priomask = (1<<1)  ← hthread 1 holds "open IMASK" (it's the worst)

E2: T_B (pri 2) wakes
    Compare T_B.prio=2 vs runloop[1].prio=0xFFFF (idle)? 2 < 0xFFFF → yes
    Dispatch T_B to hthread 1
    runloop = [0x00040000, 0x00020001]
    get_worst() → max(0x00040000, 0x00020001) = 0x00040000 → tid=0 (T_A)
    QURTK_priomask = (1<<0)  ← hthread 0 (running T_A pri=4) is now the worst

E3: T_C (pri 7) wakes — LESS urgent than both running threads
    schedule_new sees runloop[0].prio=4, runloop[1].prio=2
    7 < 4? NO. 7 < 2? NO. → no preemption, T_C goes to ready queue
    priomask_set(7) on the ready bitmask: word[0] |= (1<<7)

E4: T_A (pri 4) completes
    schedule_highest(): CTZ(ready_word[0])=7 → dequeue T_C, run on hthread 0
    runloop = [0x00070000, 0x00020001]
    get_worst() now → 0x00070000 → tid=0 (T_C, the new worst)
    QURTK_priomask still (1<<0) — no change.

The packed word makes get_worst() a single max() over 2 ints.
```

---

## 7. Complexity Analysis

### Part 1: get_worst()

```
Time:  O(N) where N = number of hardware threads
       N is typically 4 or 6 (compile-time constant)
       → effectively O(1) with small constant

Space: O(1) (single pass, one variable)

Why not use a sorted structure?
  N is so small (4-6) that even O(N) scan is faster than any tree/heap
  due to cache effects and zero allocation overhead.
  Also: runloop[] fits in a single cache line (4*4=16 bytes)
  → 4-wide vector compare is possible on modern CPUs.
```

### Part 2: Bitmask Scheduler

```
Operation          | Naive (256 levels) | Bitmask
-------------------|--------------------|------------------
find_min_priority  | O(256) scan        | O(8) + O(1) CTZ = O(1)
find_max_priority  | O(256) scan        | O(8) + O(1) CLZ = O(1)
set priority p     | O(1)               | O(1)
clear priority p   | O(1)               | O(1)
test priority p    | O(1)               | O(1)

On Hexagon DSP with 256-bit hardware bitmask support:
  All operations: O(1) — single instruction

Space:
  Naive array[256]: 256 bytes
  Bitmask[8]:       32 bytes (8x reduction)
```

### QURTK_schedule_new — Constant Time

```
The schedule_new function makes an O(1) priority comparison (new->prio < me->prio),
then:
  - If preempting: O(1) enqueue + O(1) context switch trigger
  - If not: O(1) enqueue

Context switch itself is a register save/restore: O(N_registers), fixed cost.
Total scheduling overhead per thread creation/wakeup: O(1).

This is why RTOS schedulers can achieve deterministic worst-case timing —
every scheduling decision takes a bounded number of cycles.
```

---

## 8. Follow-up / Optimization

### Comparison: Bitmask Scheduler vs Alternatives

| Property              | Round-Robin     | Linear-Scan PQ  | Heap-based PQ   | Bitmask + CTZ (this) | Multi-Level Feedback |
|-----------------------|-----------------|------------------|------------------|------------------------|------------------------|
| find_next_thread      | O(1) (rotate)   | O(N)             | O(log N)         | **O(1) hardware**      | O(L) levels           |
| insert_ready          | O(1)            | O(1) append      | O(log N)         | O(1) bit set           | O(1)                  |
| remove_ready          | O(1)            | O(N)             | O(log N)         | O(1) bit clear         | O(1)                  |
| Strict priority       | NO              | YES              | YES              | YES                    | partial (aging)       |
| Real-time bounded     | YES             | NO (N varies)    | NO (log N varies)| **YES, ~1 cycle**      | partial               |
| Memory                | O(N) queue      | O(N)             | O(N)             | O(P/32) bits + queues  | O(L · N)              |
| Starvation possible   | NO              | YES              | YES              | YES (no aging)         | NO (aging)            |
| Cache footprint       | tiny            | small            | medium           | tiny (32B for 256-pri) | medium                |
| Used in               | desktop OS slice| FreeRTOS basic   | Linux CFS (RB-tree) | QuRT, Zephyr       | classic UNIX nice     |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Round-robin = fairness, no priority awareness.      │
│ Heap PQ = O(log N), but variable cycle count.       │
│ Bitmask + CTZ = constant cycles, hardware-friendly  │
│   → the only choice for hard real-time DSP code.    │
└─────────────────────────────────────────────────────┘
```

### Edge Case: Priority Inversion + the Idle Sentinel

```
Scenario: low-priority thread T_low (pri 7) holds a mutex.
          high-priority thread T_high (pri 1) blocks waiting for it.
          medium thread T_med (pri 3) wakes and preempts T_low.

  Without priority inheritance:
    Hardware runloop after preemption:
      runloop[0] = 0x00030000   (T_med, pri 3 running)
      runloop[1] = 0xFFFF0001   (idle — T_high blocked, not running)
    T_high is invisible to get_worst() because it's not on any hthread.
    T_high effectively has unbounded latency until T_med yields.

  With priority inheritance (QURTK_prio_set boosts T_low to pri 1):
    When T_high blocks: T_low.prio = min(T_low.prio, T_high.prio) = 1
    Re-pack runloop entry for T_low's hthread:
      runloop[?] = (1 << 16) | hthread_of_T_low = 0x00010000 | tid
    Now schedule_new(T_med, T_low_at_pri_1): 3 < 1? NO → T_med queued.
    T_low runs at pri 1 until releasing the mutex, then drops back.

  Why the idle sentinel matters here:
    During the boost window, sleeping hthreads still appear "worst"
    (0xFFFF0001), so get_worst() correctly chooses an IDLE hthread to
    receive any new lower-priority work — never disturbing T_low.

  Bug pattern: forgetting to RESTORE priority after mutex release
    leaves T_low permanently at pri 1, breaking the schedule. The
    QURTK code stores `original_prio` per thread and restores it on
    mutex unlock — easy to miss in a custom RTOS.
```

### Q: What if N hardware threads is larger (e.g., 64)?

The linear scan in get_worst() scales poorly at N=64.
Use a bitmask like Part 2, but for running threads:

```
running_mask: uint64_t where bit i is set if hthread i is running
  worst_hthread = highest_set_bit(running_priority_mask)

Or use a sorted priority queue (min-heap) of (priority, hthread) pairs.
  get_worst() = peek max = O(1) with a max-heap
  update on context switch = O(log N)
```

For N=4..8 (QURT's actual maximum), the linear scan is optimal.

### Q: Why use `(priority << 16) | thread_id` instead of a struct?

```c
/* Approach 1: separate fields (struct) */
struct thread_entry {
    uint16_t priority;
    uint16_t thread_id;
};
/* Comparison: a->priority > b->priority */

/* Approach 2: packed word (production code) */
uint32_t word = (priority << 16) | thread_id;
/* Comparison: word_a > word_b  (single unsigned comparison) */
```

The packed word approach allows:
1. Single COMPARE instruction (no struct field extraction)
2. Atomic read/write of both fields in one memory operation
3. Sorting the entire runloop[] with a simple `max()` or sort of uint32_t

This is a common embedded optimization: pack related fields into one register-width
word for comparison without extraction.

### Q: Explain `Q6_R_ct0_R()` from the source code

```c
current_lowest = Q6_R_ct0_R(QURTK_priomask);
```

`Q6_R_ct0_R` is the Hexagon intrinsic for the `ct0` instruction:
"count trailing zeros of the register, treating it as unsigned".

```
ct0(0b00001000) = 3   (3 zeros before the first 1)
ct0(0b00000001) = 0   (no trailing zeros)
ct0(0b10000000) = 7   (7 zeros before the 1 at position 7)
ct0(0b00000000) = 32  (all zeros → undefined behavior in standard C, but Hexagon defines it as 32)
```

Since `QURTK_priomask` has bit `p` set for hardware thread `p` (NOT priority `p` here!),
`ct0(QURTK_priomask)` gives the index of the lowest-numbered hardware thread
that is marked as the "lowest priority running thread".

This is subtle: `QURTK_priomask` in this scheduler is a per-HTHREAD bitmask
(up to 6 bits), not the full 256-level priority bitmask. It marks which hthread
is responsible for managing the "lowest priority running" responsibility
(for interrupt masking purposes).

### Q: What is the connection between QURTK_priomask and interrupt masking?

```
On Hexagon DSP, hardware threads have interrupt masks (IMASK register).
The "lowest priority" hardware thread keeps its interrupt mask OPEN
(can receive reschedule interrupts). Other threads close their masks.

This prevents every thread from being interrupted simultaneously.

QURTK_priomask: single bit set = index of the thread with open IMASK
  QURTK_priomask = (1 << hthread)

When thread k preempts thread j:
  If j was the lowest (QURTK_priomask had bit j set):
    Find new worst via get_worst()
    Update QURTK_priomask = (1 << new_worst_hthread)
    Close j's IMASK, open new_worst's IMASK
```

---

## 9. Connection to Production Code

### File Structure

```
core/kernel/qurt/kernel/src/scheduler_256_c_bitmask.c

Key functions:

  QURTK_get_worst()            — Lines 88-99
    Returns runloop[i] with max value (worst running thread).

  QURTK_runlist_switch()       — Lines 77-81
    Updates runloop[hthread] = (new_thread->prio << 16) | hthread

  QURTK_runlist_remove()       — Lines 83-86
    Sets runloop[hthread] = (0xffff << 16) | hthread  (sleeping sentinel)

  QURTK_schedule_new()         — Lines 137-272
    Core scheduling decision: should new thread preempt current thread?

  QURTK_schedule_highest()     — Lines 274-366
    Dequeue highest-urgency thread from ready queue and run it.
    Called when current thread blocks/exits.

  QURTK_prio_set()             — Lines 480-658
    Change a thread's priority at runtime (for priority inheritance, etc.)

  QURTK_256_reschedule_bitmask() — Lines 660-694
    Find all hthreads that could be preempted by a new thread,
    send IPI (inter-processor interrupt) to each one.
```

### Data Flow — Thread Scheduling Decision

```
Event: New thread T_new becomes ready (woken from sleep / created)
       T_new has priority P_new

       ┌──────────────────────────────────────────────────────┐
       │  QURTK_schedule_new(T_new, T_me, hthread)           │
       │                                                      │
       │  if (T_new->prio < T_me->prio):    ← PREEMPT        │
       │    ready_enqueue(T_me)             ← save T_me       │
       │    runloop[hthread] = (T_new->prio<<16)|hthread      │
       │    QURTK_thread_switch(T_me, T_new) ← context switch│
       │                                                      │
       │  else:                             ← NO PREEMPT     │
       │    ready_enqueue(T_new)            ← T_new waits    │
       │    check if T_new needs IPI to     ← may need to    │
       │    a different hthread             ← wake other core│
       └──────────────────────────────────────────────────────┘
```

### The runloop[] Encoding in Context

```
runloop[] serves a dual purpose:
  1. Allows QURTK_get_worst() to find preemption candidate in O(N)
  2. Allows QURTK_256_reschedule_bitmask() to compare new thread vs. runloop
     WITHOUT dereferencing thread context pointers:

     // From scheduler_256_c_bitmask.c line 684:
     if (((unsigned int)(QURTK_runloop[tmp_bit])) >
         (unsigned int)((new->prio << 16) | 0xffff)) {

     This compares the packed word of the running thread directly against
     a packed word formed from new->prio, using 0xffff as a "any thread_id"
     wildcard in the low bits.
     Priority in high bits → the comparison correctly orders by priority first.
```

### Interview Pattern Recognition

This problem combines three classic patterns:

1. **Bit packing for O(1) comparison**: encoding (priority, id) pairs into a
   single word that orders correctly under integer comparison.
   Seen in: database B-tree keys, packet scheduling in network routers,
   Linux kernel ktime_t, game engine entity-component IDs.

2. **Bitmask for O(1) priority queue**: using CTZ/CLZ to find set bits.
   Seen in: Linux kernel `find_first_bit()`, Java `Long.numberOfTrailingZeros()`,
   GPU shader dispatching, Ethernet NIC ring buffer management.

3. **Preemption logic**: comparing priorities to decide context switches.
   Seen in: every RTOS (FreeRTOS, VxWorks, ThreadX, Zephyr) uses this exact pattern.
   The `new->prio < me->prio` condition is universal.
