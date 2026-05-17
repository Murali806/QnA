# Q22: Hierarchical Timer Wheel

**Difficulty:** Hard
**Topic:** Data Structures, Real-Time Systems, O(1) Scheduling
**Source:** Timer infrastructure in `core/kernel/qurt/` — DSP real-time timer management

---

## 1. Problem Statement

Implement a **hierarchical timer wheel** — a data structure that supports:

- `add_timer(delay_ticks, callback)` — schedule a callback to fire after `delay_ticks`
- `tick()` — advance the clock by one tick; fire all timers that expire at this tick

**Performance requirements:**
- `add_timer`: **O(1)** amortized
- `tick` + fire expired timers: **O(k)** where k = number of timers expiring now
- Each tick advance: **O(1)** if no cascade needed; **O(m)** during cascade where m = number of timers redistributed

**Constraints:**
- Timer wheel has N buckets (simple version) or 5 levels (hierarchical version)
- Each bucket is a linked list of timer nodes
- `current_tick` is a counter that increments on every tick
- Timer expiry time = `current_tick + delay_ticks` at insertion time
- N must be a power of 2 (for bitmask bucket selection)
- Timers are one-shot (fire once and are removed)

**Why this matters in the DSP firmware:**
The QuRT RTOS on the Hexagon DSP manages hundreds of concurrent software timers for audio frame deadlines, sensor polling intervals, watchdog timeouts, and DMA completion callbacks. O(log N) sorted-heap approaches (like `std::priority_queue`) cannot meet the microsecond-level jitter budget when firing thousands of timers per second. The timer wheel achieves O(1) insertion and O(1) per-tick overhead.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────┐
│              TIMER WHEEL BIG-PICTURE FLOW                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   add_timer(delay,cb) ─┐                                     │
│                        ▼                                     │
│              ┌──────────────────┐                            │
│              │ expiry = now+d   │                            │
│              │ pick level L     │                            │
│              │ slot = (e>>shL)  │                            │
│              │        & maskL   │                            │
│              └─────────┬────────┘                            │
│                        ▼                                     │
│              ┌──────────────────┐                            │
│              │  buckets[L][s]   │  append node               │
│              └─────────┬────────┘                            │
│                                                              │
│   tick() ─────────────────────────────────────────────┐      │
│                                                       ▼      │
│              ┌──────────────────┐    yes   ┌──────────────┐  │
│              │ now & low_bits   │─────────▶│  CASCADE     │  │
│              │   == 0 ?         │          │  L+1 -> L    │  │
│              └─────────┬────────┘          └──────┬───────┘  │
│                        │ no                       │          │
│                        ▼                          ▼          │
│              ┌──────────────────────────────────────────┐    │
│              │  fire_due(buckets[0][now & mask0])       │    │
│              └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ A timer wheel is a hashed scheduler: hash by        │
│ expiry-bits, fire by tick-clock advance — converts  │
│ insert from O(log N) heap to O(1) bucket append.    │
└─────────────────────────────────────────────────────┘

### Naive Approach: Sorted List

Insert: O(log N) — binary search to find position  
Tick: O(1) — check the head; pop if expired  
Problem: insertion at O(log N) is too slow when 10,000 timers arrive per second

### Better Approach: Heap (Priority Queue)

Insert: O(log N)  
Pop earliest: O(log N)  
Tick: O(k log N) — pop all k expired timers  
Same problem: log N factor

### Timer Wheel Insight

If we know all timers expire within the next N ticks, we can use a bucket array: put timer with expiry E in bucket `E % N`. Each tick, we process exactly one bucket — O(1) per tick.

The **hierarchical** extension handles timers far in the future by using multiple levels with different resolutions, exactly like a clock face: seconds-hand, minutes-hand, hours-hand.

### Simple Wheel vs Hierarchical Wheel

```
Simple wheel (N=256 buckets, 1 tick resolution):
  Can represent timers 0..255 ticks ahead.
  Timers > 255 ticks ahead: need to wrap around (use multiple laps), OR
                             use the hierarchical extension.

Hierarchical wheel (like Linux's timer_list):
  Level 0: 256 buckets, 1-tick resolution   (covers 0..255 ticks)
  Level 1:  64 buckets, 256-tick resolution  (covers 256..16383 ticks)
  Level 2:  64 buckets, 16384-tick resolution (covers 16384..1048575 ticks)
  Level 3:  64 buckets, 2^20-tick resolution
  Level 4:  64 buckets, 2^26-tick resolution
  Total coverage: ~2^32 ticks ~ 4 billion ticks
```

---

## 3. Visual Walkthrough

### Part A: Simple Wheel, N=8 Buckets

```
Tick=0, current_tick=0

Bucket assignments (expiry % 8):
  bucket[0] = [TimerA(exp=0), TimerD(exp=8)]   <- two timers, different "laps"
  bucket[1] = [TimerB(exp=1)]
  bucket[2] = [TimerC(exp=2)]
  bucket[3] = []
  bucket[4] = []
  bucket[5] = []
  bucket[6] = []
  bucket[7] = []

                    current_tick=0
                          |
Bucket indices:   [0] [1] [2] [3] [4] [5] [6] [7]
                   ^
                current bucket

Advance to tick=1:
  Process bucket[1] (1 % 8 = 1):
    TimerB expires! Fire callback. Remove from list.
  current_tick = 1
  bucket[1] = []

Advance to tick=2:
  Process bucket[2]:
    TimerC expires! Fire callback.
  current_tick = 2

Advance to tick=8:
  Process bucket[0] (8 % 8 = 0):
    Check timers in bucket[0]:
      TimerA: expiry=0, current_tick=8 -> 0 < 8, already past! (this is why
              simple wheel needs lap checking or is used only for one-lap timers)
      TimerD: expiry=8, current_tick=8 -> FIRE!

  Note: In a correct simple wheel, we check expiry == current_tick, NOT
        just bucket match. TimerA should have been removed at tick=0.
        If it wasn't (missed tick or stale entry), we skip it here.
```

### Part B: Inserting a Timer

```
current_tick = 5, N = 8

add_timer(delay=3):
  expiry = current_tick + delay = 5 + 3 = 8
  bucket = expiry % N = 8 % 8 = 0
  Append to bucket[0].

add_timer(delay=10):
  expiry = 5 + 10 = 15
  bucket = 15 % 8 = 7
  Append to bucket[7].

  ** But this timer's expiry is 15, and the bucket will be visited at
     ticks 7, 15, 23, ... When visited at tick=7, expiry=15 != 7, skip.
     When visited at tick=15, expiry=15 == 15, fire.
     This is correct! But each bucket visit must check expiry, not just fire all.

Visual after insertions:
        current_tick=5
             |
Buckets: [0] [1] [2] [3] [4] [5] [6] [7]
  [0] = [Timer(exp=8)]
  [7] = [Timer(exp=15)]
  wheel spins: 5->6->7->8->...
                            ^
                  at tick=8, fire Timer(exp=8)
```

### Part C: Hierarchical Wheel — the Cascade

```
Two-level wheel:
  Level 0: 8 buckets, resolution 1  (covers ticks 0..7 ahead)
  Level 1: 8 buckets, resolution 8  (covers ticks 8..63 ahead)

Example: current_tick=0, add_timer(delay=20):
  expiry = 20
  Falls in Level 1 (since 20 > 7):
    L1_bucket = (expiry / 8) % 8 = (20/8) % 8 = 2
  Stored in Level 1, bucket 2.

  Level 1 bucket 2 represents: "expires somewhere in [16..23]"
                                (i.e., tick/8 == 2)

Advance to tick=16 (cascade trigger):
  Level 0 just wrapped around (ticks 0..7 exhausted, now at 8..15, etc.)
  When current_tick's low 3 bits all zero (i.e., tick is multiple of 8):
    Take ALL timers from Level 1, bucket (current_tick / 8) % 8 = (16/8)%8 = 2
    Re-insert each into Level 0:
      Timer(exp=20): expiry % 8 = 4 -> Level 0 bucket 4
    
  current_tick=16:
    Level 0 is now:
      bucket[0] = []
      bucket[4] = [Timer(exp=20)]

Advance to tick=20:
  Process Level 0 bucket[20 % 8] = bucket[4]:
    Timer(exp=20), expiry==current_tick: FIRE!

Cascade visualization:
  Level 1:                     Level 0 after cascade at tick=16:
  bucket[2]=[Timer(exp=20)]  ->  bucket[4]=[Timer(exp=20)]
                  |                                |
           redistributed                      fired at t=20

Diagram:
           t=0               t=8              t=16             t=24
           |                 |                |                |
Level 0:   [hand spins 0..7] [hand spins 8..15] [hand spins 16..23]
Level 1:   bucket[2] holds timers expiring in [16..23]
                             CASCADE at t=16: move L1[2] -> L0
```

### Part D: Inserting Timer with T=300 Ticks at current_tick=0

```
Hierarchical wheel:
  Level 0: 256 buckets, resolution 1 tick  (covers 0..255)
  Level 1:  64 buckets, resolution 256 ticks (covers 256..16383)

T=300 ticks, current_tick=0:
  expiry = 0 + 300 = 300

  Level 0 covers [0..255]: 300 > 255, does NOT fit
  Level 1 covers [256..16383]: 256 <= 300 <= 16383, FITS in Level 1

  L1_bucket = (expiry >> 8) & 63 = (300 >> 8) & 63 = 1 & 63 = 1
  (300 in binary: 0b100101100, shift right 8: 0b1 = 1)

  Timer stored in Level 1, bucket 1.

When current_tick reaches 256 (Level 0 has completed one full rotation):
  CASCADE: read Level 1 bucket[(256 >> 8) & 63] = bucket[1]
  Move all timers from L1[1] down into Level 0:
    Timer(exp=300):
      L0_bucket = 300 & 255 = 44  (low 8 bits of 300)
      Stored in Level 0, bucket 44.

  current_tick = 256, next processing:
    ticks 256, 257, ..., 299: no match in L0[44]
    tick 300: process L0[300 % 256] = L0[44]
      Timer(exp=300), expiry == 300: FIRE!

Timeline diagram:
  t=0        t=256                      t=300
  |          |                          |
  +----------+--------------------------+----
             ^                          ^
             cascade: move L1[1]->L0   fire!
             into L0 bucket 44
```

### Full Hierarchical Wheel Architecture

```
Linux-style 5-level timer wheel:

Level   Bits   Resolution        # buckets  Coverage (cumulative)
-----   ----   ----------------  ---------  ---------------------
  0     0..7   1 tick            256        0 ..       255 ticks
  1     8..13  256 ticks          64        256 ..    16383 ticks
  2    14..19  16384 ticks        64        16384 ..1048575 ticks
  3    20..25  2^20 ticks         64        ~1M .. ~67M ticks
  4    26..31  2^26 ticks         64        ~67M .. ~4B ticks

Total: 256 + 64*4 = 512 buckets
Total coverage: ~4 billion ticks

Expiry value E is sliced into bit fields:
  bits  7.. 0 -> Level 0 bucket index
  bits 13.. 8 -> Level 1 bucket index
  bits 19..14 -> Level 2 bucket index
  bits 25..20 -> Level 3 bucket index
  bits 31..26 -> Level 4 bucket index

Insertion:
  Compute delta = expiry - current_tick
  if delta <    256: insert into Level 0, bucket = E & 0xFF
  elif delta <  16384: insert into Level 1, bucket = (E >> 8) & 0x3F
  elif delta < ... : insert into Level 2, ...
  etc.

Cascade trigger:
  When Level 0 wraps (every 256 ticks): cascade from Level 1
  When Level 1 wraps (every 64*256=16384 ticks): cascade from Level 2
  etc.
```

---

## 4. Approach & Algorithm

### State-Evolution: Buckets + 5-Tick Advance with Cascade

```
N=8 simple wheel; existing timers shown by expiry value.

Tick=0:
  bucket[0] -> null
  bucket[1] -> T(exp=1) -> null
  bucket[2] -> T(exp=10) -> null      (different lap; lap=1)
  bucket[3] -> T(exp=3) -> T(exp=11) -> null
  bucket[4..7] -> null
                  current_tick=0
                       │
   [0][1][2][3][4][5][6][7]
       ▲

Tick=1: process bucket[1].  T(exp=1) fires.   bucket[1] -> null

Tick=2: process bucket[2].  T(exp=10): 10!=2 KEEP. bucket[2] -> T(exp=10)

Tick=3: process bucket[3].
        T(exp=3): fire.    T(exp=11): 11!=3 KEEP.
        bucket[3] -> T(exp=11) -> null

Tick=4: bucket[4] empty.

Tick=5 (would be cascade tick in 2-level wheel):
        Hierarchical: 5 & 7 != 0 -> no cascade yet.
        bucket[5] empty.

After 5 ticks:
  bucket[2] -> T(exp=10)     (fires at tick 10)
  bucket[3] -> T(exp=11)     (fires at tick 11)
  others empty
```

### State-Evolution: Hierarchical Cascade Event

```
Two-level: L0 size=8, L1 size=8.

Initial (tick=0):
  L0:  [.][.][.][.][.][.][.][.]
  L1:  [.][.][T20][.][.][.][.][.]      T20 = Timer(exp=20)

Tick advances 0 -> 7: nothing in L0 to fire.

At tick=8 (L0 wraps; low 3 bits == 0):
  cascade L1[(8>>3)&7] = L1[1] -> empty -> nothing moves.

At tick=16 (L0 wraps again):
  cascade L1[(16>>3)&7] = L1[2] = [T20]
  redistribute:  L0[20 & 7] = L0[4] gets T20

  L0:  [.][.][.][.][T20][.][.][.]
  L1:  [.][.][.][.][.][.][.][.]

Ticks 17,18,19: bucket scans miss T20 (slot != 4 except 20).
At tick=20: L0[4] scanned -> T20.expiry==20 -> FIRE.
```

### Trace Table: 5-Tick Iteration with Cascade

```
| tick | low3 | cascade?  | L0 slot | fired   | bucket after        |
|------|------|-----------|---------|---------|---------------------|
| 1    | 001  | no        | 1       | T1      | L0[1]=[]            |
| 2    | 010  | no        | 2       | -       | L0[2]=[T10]         |
| 3    | 011  | no        | 3       | T3      | L0[3]=[T11]         |
| 4    | 100  | no        | 4       | -       | L0[4]=[]            |
| 5    | 101  | no        | 5       | -       | L0[5]=[]            |
| 8    | 000  | yes(L1[1])| 0       | -       | none cascaded       |
| 16   | 000  | yes(L1[2])| 0       | -       | T20 -> L0[4]        |
| 20   | 100  | no        | 4       | T20     | L0[4]=[]            |
```

### Sequence/Timeline: Tick Stream -> Bucket -> Callback

```
HW IRQ: ▏  ▏  ▏  ▏  ▏  ▏  ▏  ▏  ▏  ▏  ▏  ▏ ...
tick:   1  2  3  4  5  6  7  8  9 10 11 12 ...
        │  │  │  │  │  │  │  │  │  │  │  │
        ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼
       b1 b2 b3 b4 b5 b6 b7 b0 b1 b2 b3 b4    (slot = tick & 7)
        │     │           CAS    │  │
        ▼     ▼            │     ▼  ▼
      cb_T1 cb_T3       (no fires) cb_T10 cb_T11

CAS = cascade trigger at tick=8
```

### Sequence/Timeline: Cascade Event Timeline

```
   t=0      t=8                   t=16                  t=20
   │        │                     │                     │
   ●────────●─────────────────────●─────────────────────●
   │        │                     │                     │
  add       cascade fires         cascade fires         T20 callback
  T20       L1[1] (empty);        L1[2] -> L0[4];       invoked
  -> L1[2]  no movement           T20 moves to L0
```

### Mini-Example: One Insert + Two Ticks

```
N=8, current_tick=2.
add_timer(delay=2, cb): expiry=4, slot=4&7=4. bucket[4]=[T(exp=4)]

tick():
  current_tick=3, slot=3, bucket[3] empty -> nothing.
tick():
  current_tick=4, slot=4. T(exp=4)==4 -> FIRE cb. bucket[4]=[].
```

### Edge Case: Delay Exceeds Wheel Range (Cascade Required)

```
Single-level wheel N=8: insert delay=20 at tick=0.
  Naive: slot = 20 & 7 = 4.
  Hazard: bucket[4] visited at ticks 4, 12, 20, 28, ...
  At tick=4: T.expiry=20 != 4 -> KEEP (correct).
  At tick=12: != 12 -> KEEP.
  At tick=20: == 20 -> FIRE.

Hierarchical wheel: detect delta > L0_SIZE -> insert into L1.
  expiry=20, delta=20 > 8 -> L1[(20>>3) & 7] = L1[2].
  At tick=16 (next L0 wrap touching L1[2]): cascade T20 down to L0[4].
  At tick=20: FIRE.

Without cascade: timer either re-checked many laps (O(L) wasted scans) or
   missed entirely if simple wheel doesn't carry expiry comparison.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Cascade is amortized O(1) per timer: each timer     │
│ migrates between levels at most O(L) times across   │
│ its entire lifetime, regardless of insertion delay. │
└─────────────────────────────────────────────────────┘

### Comparison Table: Timer Data Structures

```
| Structure          | Insert    | Tick(empty) | Tick(k fire) | Notes      |
|--------------------|-----------|-------------|--------------|------------|
| Sorted linked list | O(N)      | O(1)        | O(k)         | bad insert |
| Sorted array/heap  | O(log N)  | O(1)        | O(k log N)   | classic PQ |
| Simple wheel       | O(1)      | O(1) avg    | O(k+b)       | bounded T  |
| Hierarchical wheel | O(1)      | O(1) avg    | O(k+m)       | Linux 5lvl |
```

Tradeoffs:
- Heap: simple, generic; log-factor hurts at thousands of timers/sec
- Simple wheel: needs a-priori bound on max delay; wraps for longer waits
- Hierarchical: handles arbitrary delays at constant amortized cost
- Sorted list: only viable for tiny N (< 10) due to O(N) insert

## 4. Approach & Algorithm (continued)

```
SIMPLE TIMER WHEEL:
  buckets[N]    = array of N linked lists (one per slot)
  current_tick  = 0

  add_timer(delay, callback):
    expiry = current_tick + delay
    slot   = expiry % N
    append TimerNode(expiry, callback) to buckets[slot]

  tick():
    current_tick++
    slot = current_tick % N
    for each timer in buckets[slot]:
        if timer.expiry == current_tick:
            timer.callback()
            remove timer from list
        else:
            leave in bucket (will be revisited on next lap)

HIERARCHICAL WHEEL:
  levels[L].buckets[B]  = nested bucket arrays

  add_timer(delay, callback):
    expiry = current_tick + delay
    level, bucket = compute_level_bucket(expiry)
    append TimerNode(expiry, callback) to levels[level].buckets[bucket]

  tick():
    current_tick++
    cascade_if_needed()
    fire timers in levels[0].buckets[current_tick & 0xFF]

  cascade_if_needed():
    if (current_tick & 0x00FF) == 0:    // Level 0 just wrapped
        redistribute(levels[1].buckets[(current_tick >> 8) & 0x3F])
    if (current_tick & 0x3FFF) == 0:    // Level 1 just wrapped
        redistribute(levels[2].buckets[(current_tick >> 14) & 0x3F])
    ...

  redistribute(bucket):
    for each timer in bucket:
        recompute level, slot from timer.expiry
        move to appropriate Level 0 (or Level 1) bucket
    clear this bucket
```

---

## 5. Annotated Solution

### C Implementation — Simple Timer Wheel

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stdbool.h>

#define WHEEL_SIZE  8     /* must be power of 2 for fast modulo  */
#define WHEEL_MASK  (WHEEL_SIZE - 1)

/* Timer node: intrusive linked list within each bucket */
typedef struct timer_node {
    uint64_t             expiry;     /* absolute tick when to fire   */
    void               (*callback)(void *arg);
    void                *arg;
    struct timer_node   *next;
} timer_node_t;

typedef struct {
    timer_node_t   *buckets[WHEEL_SIZE];  /* one list head per slot  */
    uint64_t        current_tick;
} timer_wheel_t;

/* ------------------------------------------------------------------ */
void tw_init(timer_wheel_t *tw) {
    for (int i = 0; i < WHEEL_SIZE; i++) tw->buckets[i] = NULL;
    tw->current_tick = 0;
}

/* add_timer: O(1) */
void tw_add(timer_wheel_t *tw, uint64_t delay, void (*cb)(void *), void *arg) {
    timer_node_t *node = malloc(sizeof(*node));
    node->expiry   = tw->current_tick + delay;
    node->callback = cb;
    node->arg      = arg;

    /* Slot selection: expiry modulo WHEEL_SIZE using bitmask     */
    int slot = (int)(node->expiry & WHEEL_MASK);

    /* Prepend to bucket list (O(1) insertion)                    */
    node->next      = tw->buckets[slot];
    tw->buckets[slot] = node;
}

/* tick: O(k) where k = timers expiring THIS tick; typically O(1) */
void tw_tick(timer_wheel_t *tw) {
    tw->current_tick++;

    int slot = (int)(tw->current_tick & WHEEL_MASK);

    /* Walk the bucket, fire expired timers, leave future ones.
     * We use a two-pointer technique to remove in-place.         */
    timer_node_t  *prev = NULL;
    timer_node_t  *cur  = tw->buckets[slot];

    while (cur != NULL) {
        timer_node_t *next = cur->next;

        if (cur->expiry == tw->current_tick) {
            /* This timer is due: fire it and remove from list    */
            printf("  [tick=%lu] Firing timer (expiry=%lu)\n",
                   tw->current_tick, cur->expiry);
            cur->callback(cur->arg);

            /* Unlink from bucket list                           */
            if (prev == NULL)
                tw->buckets[slot] = next;
            else
                prev->next = next;
            free(cur);
            /* prev stays the same (we removed cur)             */
        } else {
            /* Not due yet (will come around again next lap)    */
            prev = cur;
        }
        cur = next;
    }
}

/* Advance by multiple ticks at once */
void tw_advance(timer_wheel_t *tw, uint64_t nticks) {
    for (uint64_t i = 0; i < nticks; i++)
        tw_tick(tw);
}

/* ------------------------------------------------------------------ */
/* Demo callbacks                                                     */
void cb_audio_frame(void *arg) { printf("    Audio frame deadline: %s\n", (char*)arg); }
void cb_watchdog(void *arg)    { printf("    Watchdog timeout: %s\n",     (char*)arg); }
void cb_sensor(void *arg)      { printf("    Sensor poll: %s\n",          (char*)arg); }

int main(void) {
    timer_wheel_t tw;
    tw_init(&tw);

    printf("current_tick=%lu, WHEEL_SIZE=%d\n\n",
           tw.current_tick, WHEEL_SIZE);

    /* Insert timers at different delays */
    tw_add(&tw, 3, cb_audio_frame, "44100Hz frame A");  /* fires at tick=3  */
    tw_add(&tw, 5, cb_watchdog,    "DSP watchdog");     /* fires at tick=5  */
    tw_add(&tw, 3, cb_sensor,      "Gyro poll");        /* fires at tick=3  */
    tw_add(&tw, 11, cb_audio_frame, "44100Hz frame B"); /* fires at tick=11 */
    /* tick=11: slot = 11 % 8 = 3, same slot as tick=3, different lap  */

    printf("Advancing tick by tick:\n");
    for (int i = 1; i <= 12; i++) {
        printf("tick %d:\n", i);
        tw_tick(&tw);
    }
    return 0;
}
```

### Python Implementation — Complete Simple + Hierarchical Wheels

```python
from typing import Callable, Any, List, Optional
from dataclasses import dataclass, field
from collections import defaultdict


# ------------------------------------------------------------------ #
# SIMPLE (1-LEVEL) TIMER WHEEL                                       #
# ------------------------------------------------------------------ #

@dataclass
class TimerNode:
    expiry:   int                         # absolute tick to fire
    callback: Callable[[], None]          # function to call
    label:    str = ""                    # human-readable name

class TimerWheel:
    """
    Simple one-level timer wheel with `size` buckets.
    size must be a power of 2.

    add_timer: O(1)
    tick:      O(k) where k = timers expiring at this tick
    """

    def __init__(self, size: int = 8):
        assert size > 0 and (size & (size - 1)) == 0, \
            "size must be a power of 2"
        self.size         = size
        self.mask         = size - 1
        self.buckets: List[List[TimerNode]] = [[] for _ in range(size)]
        self.current_tick = 0

    def add_timer(self, delay_ticks: int, callback: Callable[[], None],
                  label: str = "") -> TimerNode:
        """
        Schedule callback to fire after delay_ticks ticks.
        Returns the TimerNode (can be used to cancel, though cancel
        is not implemented here).
        """
        if delay_ticks <= 0:
            raise ValueError("delay_ticks must be > 0")

        expiry = self.current_tick + delay_ticks
        slot   = expiry & self.mask        # fast modulo via bitmask

        node = TimerNode(expiry=expiry, callback=callback, label=label)
        self.buckets[slot].append(node)    # O(1) append
        return node

    def tick(self) -> int:
        """
        Advance the clock by one tick.
        Fires all timers expiring at the new current_tick.
        Returns the number of timers fired.
        """
        self.current_tick += 1
        slot = self.current_tick & self.mask   # bucket for this tick

        fired = 0
        remaining = []
        for node in self.buckets[slot]:
            if node.expiry == self.current_tick:
                # Timer is due: fire it
                node.callback()
                fired += 1
                # One-shot timer: do not re-add
            else:
                # Timer belongs to a future lap; leave in bucket
                remaining.append(node)

        self.buckets[slot] = remaining
        return fired

    def advance(self, n_ticks: int) -> int:
        """Advance by n ticks; return total timers fired."""
        total = 0
        for _ in range(n_ticks):
            total += self.tick()
        return total

    def __repr__(self) -> str:
        entries = []
        for i, bucket in enumerate(self.buckets):
            if bucket:
                labels = [f"{n.label}(exp={n.expiry})" for n in bucket]
                entries.append(f"  bucket[{i}]: {labels}")
        body = "\n".join(entries) if entries else "  (all empty)"
        return (f"TimerWheel(size={self.size}, "
                f"current_tick={self.current_tick})\n{body}")


# ------------------------------------------------------------------ #
# HIERARCHICAL (2-LEVEL) TIMER WHEEL                                 #
# Demonstrates the cascade mechanism.                                #
# ------------------------------------------------------------------ #

class HierarchicalTimerWheel:
    """
    Two-level hierarchical timer wheel.

    Level 0: L0_SIZE buckets, 1-tick resolution  (covers 1..L0_SIZE ticks ahead)
    Level 1: L1_SIZE buckets, L0_SIZE-tick resolution (covers further timers)

    Cascade: when Level 0 wraps, redistribute Level 1's current bucket into L0.
    """

    L0_SIZE = 8      # power of 2; covers 1..8 ticks
    L1_SIZE = 8      # power of 2; covers 8..64 ticks
    L0_MASK = L0_SIZE - 1
    L1_MASK = L1_SIZE - 1

    def __init__(self):
        # Two sets of buckets
        self.l0: List[List[TimerNode]] = [[] for _ in range(self.L0_SIZE)]
        self.l1: List[List[TimerNode]] = [[] for _ in range(self.L1_SIZE)]
        self.current_tick = 0
        self._events: List[str] = []   # trace log

    def _log(self, msg: str):
        self._events.append(f"  [t={self.current_tick}] {msg}")

    def add_timer(self, delay: int, callback: Callable[[], None],
                  label: str = "") -> TimerNode:
        """Insert timer expiring in `delay` ticks."""
        expiry = self.current_tick + delay
        node   = TimerNode(expiry=expiry, callback=callback, label=label)

        delta = expiry - self.current_tick   # == delay at insertion

        if delta <= self.L0_SIZE:
            # Short timer: fits in Level 0
            slot = expiry & self.L0_MASK
            self.l0[slot].append(node)
            self._log(f"add_timer('{label}', delay={delay}) -> L0[{slot}]")
        else:
            # Long timer: goes into Level 1
            slot = (expiry >> self._l0_bits()) & self.L1_MASK
            self.l1[slot].append(node)
            self._log(f"add_timer('{label}', delay={delay}) -> L1[{slot}]")

        return node

    def _l0_bits(self) -> int:
        """Number of bits addressing Level 0 (log2 of L0_SIZE)."""
        n, bits = self.L0_SIZE, 0
        while n > 1:
            n >>= 1
            bits += 1
        return bits   # e.g., L0_SIZE=8 -> bits=3

    def _cascade(self):
        """
        Called when Level 0 has just wrapped.
        Redistribute all timers in the current Level 1 bucket into Level 0.
        """
        l0_bits = self._l0_bits()
        l1_slot  = (self.current_tick >> l0_bits) & self.L1_MASK
        bucket   = self.l1[l1_slot]
        if not bucket:
            return

        self._log(f"CASCADE: redistributing L1[{l1_slot}] "
                  f"({len(bucket)} timers) into L0")
        self.l1[l1_slot] = []

        for node in bucket:
            l0_slot = node.expiry & self.L0_MASK
            self.l0[l0_slot].append(node)
            self._log(f"  '{node.label}'(exp={node.expiry}) -> L0[{l0_slot}]")

    def tick(self) -> int:
        """Advance one tick; cascade if needed; fire expired timers."""
        self.current_tick += 1

        # Cascade: when the low L0_BITS of current_tick are all zero,
        # Level 0 has just wrapped around, trigger cascade from Level 1.
        if (self.current_tick & self.L0_MASK) == 0:
            self._cascade()

        # Fire Level 0 timers in current slot
        slot = self.current_tick & self.L0_MASK
        fired = 0
        remaining = []
        for node in self.l0[slot]:
            if node.expiry == self.current_tick:
                self._log(f"FIRE '{node.label}' (expiry={node.expiry})")
                node.callback()
                fired += 1
            else:
                remaining.append(node)
        self.l0[slot] = remaining
        return fired

    def advance(self, n: int) -> int:
        total = 0
        for _ in range(n):
            total += self.tick()
        return total

    def print_log(self):
        for e in self._events:
            print(e)
        self._events.clear()


# ------------------------------------------------------------------ #
# DEMONSTRATION                                                      #
# ------------------------------------------------------------------ #

def demo_simple_wheel():
    print("=" * 60)
    print("SIMPLE TIMER WHEEL (size=8)")
    print("=" * 60)

    tw = TimerWheel(size=8)

    # Insert timers
    tw.add_timer(3,  lambda: print("    Audio frame A"),  label="AudioA")
    tw.add_timer(5,  lambda: print("    Watchdog"),        label="WDog")
    tw.add_timer(3,  lambda: print("    Sensor poll"),     label="Sensor")
    tw.add_timer(11, lambda: print("    Audio frame B"),   label="AudioB")
    # AudioB: expiry=11, slot=11%8=3 (same slot as tick 3, different lap)

    print(tw)
    print()
    print("Advancing tick by tick:")
    for t in range(1, 13):
        n = tw.tick()
        if n:
            print(f"  tick {t}: {n} timer(s) fired")
        else:
            print(f"  tick {t}: (quiet)")


def demo_hierarchical_wheel():
    print()
    print("=" * 60)
    print("HIERARCHICAL TIMER WHEEL (L0=8, L1=8)")
    print("=" * 60)

    hw = HierarchicalTimerWheel()

    fired_labels = []

    def make_cb(name: str):
        def cb():
            fired_labels.append(name)
            print(f"    FIRED: {name}")
        return cb

    # Short timers -> go to Level 0
    hw.add_timer(3,  make_cb("AudioFrame"), "AudioFrame")  # exp=3, L0[3]
    hw.add_timer(7,  make_cb("Watchdog"),   "Watchdog")    # exp=7, L0[7]

    # Long timer -> goes to Level 1
    hw.add_timer(20, make_cb("LongTimer"),  "LongTimer")
    # expiry=20, delta=20 > L0_SIZE=8 -> L1
    # L1 slot = (20 >> 3) & 7 = 2 & 7 = 2 -> L1[2]

    print()
    hw.print_log()
    print()
    print("Advancing 25 ticks:")
    for t in range(1, 26):
        n = hw.tick()
        msgs = [e for e in hw._events]
        hw._events.clear()
        for m in msgs:
            print(m)

    print()
    print(f"All fired timers: {fired_labels}")
    # Expected: AudioFrame at t=3, Watchdog at t=7,
    #           cascade at t=8 (8 & 7 == 0), LongTimer fires at t=20


def demo_cascade_trace():
    """
    Detailed trace of cascade at tick=8.
    L0_SIZE=8, L1_SIZE=8.
    Timer with delay=20 inserted at tick=0.
    """
    print()
    print("=" * 60)
    print("CASCADE TRACE: delay=20, L0_SIZE=8")
    print("=" * 60)
    print()
    print("Insertion at tick=0:")
    print("  expiry = 0 + 20 = 20")
    print("  delta  = 20 > L0_SIZE=8 -> Level 1")
    print("  L1 slot = (20 >> 3) & 7 = 2")
    print("  Timer stored at L1[2]")
    print()
    print("Ticks 1..7: quiet, no cascade, no L0 match for this timer")
    print()
    print("At tick=8:")
    print("  current_tick & L0_MASK = 8 & 7 = 0 -> CASCADE triggered!")
    print("  L1 slot for cascade = (8 >> 3) & 7 = 1")
    print("  L1[1] is empty -> no timers to redistribute")
    print()
    print("Note: our timer is in L1[2], not L1[1].")
    print("  L1[1] represents ticks expiring in [8..15]  (L1_slot=1)")
    print("  L1[2] represents ticks expiring in [16..23] (L1_slot=2)")
    print("  20 is in [16..23], so slot=2 is correct.")
    print()
    print("At tick=16:")
    print("  current_tick & L0_MASK = 16 & 7 = 0 -> CASCADE triggered!")
    print("  L1 slot for cascade = (16 >> 3) & 7 = 2")
    print("  L1[2] has Timer(exp=20) -> REDISTRIBUTE into L0")
    print("  L0 slot = 20 & 7 = 4 -> Timer goes to L0[4]")
    print()
    print("At tick=20:")
    print("  Process L0[20 & 7] = L0[4]")
    print("  Timer(exp=20) == current_tick=20 -> FIRE!")


if __name__ == "__main__":
    demo_simple_wheel()
    demo_hierarchical_wheel()
    demo_cascade_trace()
```

---

## 6. Dry Run — Full Examples

### Example 1: Simple Wheel, N=8, Multiple Timer Insertions

```
TimerWheel(size=8), current_tick=0, mask=7

Insertions:
  add_timer(delay=3, "A"): expiry=3,  slot=3&7=3  -> buckets[3]=[A(3)]
  add_timer(delay=5, "B"): expiry=5,  slot=5&7=5  -> buckets[5]=[B(5)]
  add_timer(delay=3, "C"): expiry=3,  slot=3&7=3  -> buckets[3]=[A(3),C(3)]
  add_timer(delay=11,"D"): expiry=11, slot=11&7=3 -> buckets[3]=[A(3),C(3),D(11)]

State:
  bucket[0]=[], bucket[1]=[], bucket[2]=[]
  bucket[3]=[A(3), C(3), D(11)]
  bucket[4]=[], bucket[5]=[B(5)]
  bucket[6]=[], bucket[7]=[]

Tick-by-tick:
  tick 1: slot=1&7=1, bucket[1]=[] -> 0 fired
  tick 2: slot=2, bucket[2]=[] -> 0 fired
  tick 3: slot=3, scan bucket[3]:
           A(3): expiry==3 -> FIRE A, remove
           C(3): expiry==3 -> FIRE C, remove
           D(11): expiry==3? 11!=3 -> KEEP
          bucket[3]=[D(11)], fired=2
  tick 4: slot=4, bucket[4]=[] -> 0 fired
  tick 5: slot=5, B(5)==5 -> FIRE B, bucket[5]=[]
  tick 6,7: quiet
  tick 8: slot=8&7=0, bucket[0]=[] -> 0 fired
  tick 9: slot=1, bucket[1]=[] -> 0 fired
  tick 10: slot=2 -> 0 fired
  tick 11: slot=11&7=3, scan bucket[3]:
            D(11): expiry==11 -> FIRE D
           fired=1

  Summary: A and C fire at tick 3, B at tick 5, D at tick 11.
  D shared slot 3 with A and C but has a different lap (expiry 11 vs 3).
  On the tick-3 pass, D is skipped (11 != 3); on tick-11 pass, D fires.
```

### Example 2: Hierarchical Wheel — Cascade at tick=8

```
HierarchicalTimerWheel(L0=8, L1=8), current_tick=0

add_timer(delay=20, "LongTimer"):
  expiry = 20
  delta  = 20 > 8 = L0_SIZE -> Level 1
  L1 slot = (20 >> 3) & 7 = 2
  l1[2] = [LongTimer(exp=20)]

add_timer(delay=3, "ShortTimer"):
  expiry = 3
  delta  = 3 <= 8 -> Level 0
  L0 slot = 3 & 7 = 3
  l0[3] = [ShortTimer(exp=3)]

Tick-by-tick:
  t=1: slot=1, l0[1]=[] -> quiet
  t=2: slot=2, l0[2]=[] -> quiet
  t=3: slot=3, ShortTimer(exp=3)==3 -> FIRE ShortTimer  ✓
  t=4..7: quiet

  t=8: current_tick & L0_MASK = 8&7=0 -> CASCADE!
       l1_slot_to_cascade = (8>>3) & 7 = 1
       l1[1] = [] -> nothing to cascade (our timer is in l1[2])
       Then: slot = 8&7=0, l0[0]=[] -> quiet

  t=9..15: quiet

  t=16: current_tick & L0_MASK = 16&7=0 -> CASCADE!
        l1_slot_to_cascade = (16>>3) & 7 = 2
        l1[2] = [LongTimer(exp=20)] -> redistribute into L0!
          LongTimer: l0_slot = 20 & 7 = 4 -> l0[4].append(LongTimer)
        l1[2] = []
        Then: slot = 16&7=0, l0[0]=[] -> quiet

  t=17..19: quiet
  t=20: slot = 20&7=4, LongTimer(exp=20)==20 -> FIRE LongTimer  ✓

Timeline:
  t:   0    3    7    8   16   20
       |    |    |    |    |    |
       +----+----+----+----+----+
       ins  fire      cas  cas  fire
            Short    (L1  (L1  Long
                     wrap) wrap)
```

### Example 3: Many Timers, Distribution Analysis

```
Insert 16 timers with delays 1..16 into TimerWheel(size=8):

delay  expiry  slot (expiry & 7)
-----  ------  -----------------
1      1       1
2      2       2
3      3       3
4      4       4
5      5       5
6      6       6
7      7       7
8      8       0
9      9       1   <- same slot as delay=1
10     10      2
11     11      3
12     12      4
13     13      5
14     14      6
15     15      7
16     16      0

Bucket distribution (expiry & 7):
  bucket[0]: timers with expiry 8, 16 (delays 8 and 16)
  bucket[1]: expiry 1, 9
  bucket[2]: expiry 2, 10
  bucket[3]: expiry 3, 11
  bucket[4]: expiry 4, 12
  bucket[5]: expiry 5, 13
  bucket[6]: expiry 6, 14
  bucket[7]: expiry 7, 15

At tick=1:  slot=1, fire expiry=1  (not 9, different lap)
At tick=9:  slot=1, fire expiry=9
...

Observation: uniform distribution of timers across buckets.
With N timers and W wheel slots, expected bucket size = N/W = O(1)
amortized per tick.
```

---

## 7. Complexity Analysis

### Simple Timer Wheel

| Operation              | Time        | Notes                                               |
|------------------------|-------------|-----------------------------------------------------|
| add_timer              | O(1)        | One bitmask op + list append                        |
| tick (no expiry)       | O(1)        | Scan empty bucket                                   |
| tick (k timers expire) | O(k)        | Fire k callbacks                                    |
| tick (traverse bucket) | O(b)        | b = bucket size (usually O(1) if timers spread out) |
| cancel_timer           | O(b)        | Linear scan of bucket (or O(1) with doubly-linked)  |
| Space                  | O(N + T)    | N buckets + T timer nodes                           |

### Hierarchical Timer Wheel

| Operation              | Time        | Notes                                               |
|------------------------|-------------|-----------------------------------------------------|
| add_timer              | O(1)        | Compute level+slot, append                          |
| tick (no cascade)      | O(1)        | Process one Level-0 bucket                          |
| tick (with cascade)    | O(m)        | m = timers cascaded from higher level               |
| Cascade amortized      | O(1)        | Each timer cascades at most 4 times (one per level) |
| Space                  | O(W + T)    | W = total buckets = 512; T = timer nodes            |

**Amortized cascade cost:**  
Each timer node is inserted once and cascades at most `L-1` times (once per level above 0). Over T insertions, total cascade work = O(T * L) = O(T) since L = 5 is constant. Amortized per insertion: O(1).

**Comparison with other timer structures:**

| Structure          | Insert     | Delete  | Fire next | Space  |
|--------------------|------------|---------|-----------|--------|
| Sorted list        | O(N)       | O(N)    | O(1)      | O(N)   |
| Heap               | O(log N)   | O(log N)| O(log N)  | O(N)   |
| Simple wheel       | O(1)       | O(b)    | O(1)+fire | O(W+N) |
| Hierarchical wheel | O(1)       | O(b)    | O(1)+fire | O(W+N) |

---

## 8. Follow-up / Optimization

### A. Sorted List for Short Timers (QURT Hybrid)

The QURT kernel uses a hybrid approach: a **sorted list** for timers expiring within the next few ticks, and a timer wheel for longer-duration timers. The rationale:

- Short timers have very few competing timers (typically 2-5 audio frame deadlines at any given moment)
- For 2-5 timers, O(N) sorted insert is faster in practice than the wheel overhead (slot computation, potential cache miss to bucket array)
- Sorted list gives O(1) earliest-due lookup: just check the head
- The wheel kicks in for timers > 1ms away (hundreds of ticks) where O(1) insert matters

**Implementation sketch:**
```c
typedef struct qurt_timer_internal {
    // Short timers (< THRESHOLD ticks): sorted list, O(log n) insert
    sorted_list_t short_timers;   // head = earliest expiry
    // Long timers (>= THRESHOLD ticks): timer wheel
    timer_wheel_t long_wheel;
    uint64_t      current_tick;
} qurt_timer_internal_t;

void add_timer(qurt_timer_internal_t *t, uint64_t delay, callback_t cb) {
    if (delay < SHORT_THRESHOLD)
        sorted_insert(&t->short_timers, current_tick + delay, cb);
    else
        tw_add(&t->long_wheel, delay, cb);
}
```

### B. Hashed Timing Wheel

The "hashed timing wheel" (Varghese & Lauck, 1987) is the classic reference. It uses:
- A circular array of N buckets (the "dial")
- Each bucket has a sorted list of `(expiry, callback)` sorted by lap count
- When advancing, only the current bucket needs scanning

### C. Rounding and Clock Resolution

DSP timers often need sub-tick resolution (e.g., sample-accurate scheduling at 48 kHz = 20.83µs per sample). The wheel tick is typically set to the coarsest needed granularity (e.g., 1ms = 48 samples), and a separate phase accumulator handles sub-tick offsets.

### D. Lockless Timer Wheel

For multi-core DSP scenarios (e.g., Hexagon with multiple hardware threads), the bucket lists need protection. Options:
- Per-CPU timer wheels (no sharing, no locks, combine at cascade time)
- Read-copy-update (RCU) for the bucket lists
- Lock-per-bucket (256 locks for Level 0 in Linux's implementation)

---

## 9. Connection to Production Code

**Source files:**
- `core/kernel/qurt/` — QuRT RTOS timer management headers and implementation
- `core/kernel/qurt/qurt_timer.h` — `qurt_timer_t`, `qurt_timer_create/start/stop/delete`
- `core/kernel/qurt/qurt_timer_attr.h` — timer attributes (duration, type, reload)

The QuRT timer API uses **absolute time** in QuRT timer ticks (derived from the Hexagon PCYCLES counter). The internal implementation in the QuRT kernel maintains:

```c
// Simplified from QuRT internal headers
typedef struct {
    qurt_time_t  expiry;         // absolute tick
    void       (*callback)(void*);
    void        *arg;
    // intrusive linked list for bucket membership
    struct qurt_timer_node *next;
    struct qurt_timer_node *prev;
} qurt_timer_node_t;
```

Key differences from our pedagogical implementation:
1. **Absolute time** instead of relative delay — avoids the need for a separate "current_tick + delay" computation at insert time; timer is inserted directly into the wheel slot matching its absolute expiry
2. **Doubly-linked lists** for O(1) timer cancellation (needed for audio stream teardown: cancel pending frame timers without waiting for them to expire)
3. **Priority inheritance** — the QuRT timer interrupt raises the priority of the timer callback thread temporarily to ensure low-jitter delivery
4. **Hardware timer coalescing** — multiple pending timers are grouped to fire on the next hardware interrupt that covers all of them, reducing the number of interrupt entries (important for power on the Hexagon which can clock-gate between interrupts)

The `qurt_timer_create()` call with `QURT_TIMER_ONESHOT` maps directly to our `add_timer()`. The `QURT_TIMER_PERIODIC` variant implements self-reinsert after firing — equivalent to calling `add_timer(period, callback)` at the end of each callback invocation.
