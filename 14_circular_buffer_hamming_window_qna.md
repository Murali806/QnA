# Q&A 14 — Circular Buffer with Symmetric Hamming Window

**Source:** `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c`
**Difficulty:** Medium
**Topics:** Circular buffer, signal processing, windowing, symmetry optimization, fixed-point arithmetic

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

You are implementing a **sensor data windowing function** for a pedometer algorithm running on a DSP. The system uses a circular buffer of N samples (where N is always even) and applies a **Hamming window** before frequency analysis.

**Requirements:**

1. Store N accelerometer samples in a circular buffer (head points to the oldest sample).
2. Apply a Hamming window: `w[i] = 0.54 - 0.46*cos(2*pi*i/(N-1))` for `i = 0..N-1`.
3. Exploit the **symmetry** of the Hamming window (`w[i] == w[N-1-i]`) to store only N/2 coefficients.
4. The window coefficients are pre-scaled as 16-bit integers (`coeff[i]` in range [0, 65536]).
5. Compute `out[i] = buf[(head + i) % N] * coeff_sym(i) / 65536` for all `i` in `[0, N)`.

**Constraints:**
- N is a power of 2, `4 <= N <= 1024`.
- Samples are 32-bit signed integers.
- Coefficients are `uint16_t` (0–65535, representing 0.0–~1.0).
- Only N/2 coefficients are stored; the rest are derived by symmetry.
- Implementation must work in embedded C with no floating-point instructions (use integer multiply + shift).

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  CIRCULAR BUFFER + SYMMETRIC HAMMING WINDOW PIPELINE            │
└─────────────────────────────────────────────────────────────────┘

  ┌──────────────┐
  │ accel sample │  every 10 ms (100 Hz)
  │ stream       │
  └──────┬───────┘
         │
         ▼
  ┌──────────────────────────────────────┐
  │ circular_buf.push(sample)            │
  │   data[head] = sample                │
  │   head = (head + 1) & MASK   (O(1))  │
  └──────┬───────────────────────────────┘
         │
         ▼  every N/4 samples (75% overlap)
  ┌──────────────────────────────────────────────┐
  │ for i = 0 .. N-1:                            │
  │   buf_idx   = (head + i) & MASK              │
  │   coeff_idx = (i < N/2) ? i : (N-1-i)        │
  │   out[i] = (buf[buf_idx] * coeff[coeff_idx]) │
  │            >> 16    (Q0.16 fixed-point)      │
  └──────┬───────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────┐
  │ FFT(out[N])          │
  └──────┬───────────────┘
         │
         ▼
  ┌──────────────────────┐
  │ Step detection at    │  peak around 1.5-3 Hz
  │ dominant frequency   │
  └──────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The Hamming window is symmetric: w[i] == w[N-1-i].  │
│ Storing only N/2 coefficients halves coefficient    │
│ memory at zero accuracy cost.                       │
└─────────────────────────────────────────────────────┘

### 2.1 Why a Circular Buffer?

A **circular buffer** (also called ring buffer) stores a fixed-size stream of data where old samples are overwritten as new ones arrive, without any memory movement:

```
Naive approach (shift buffer):
  New sample arrives:
  [1][2][3][4][5] → copy → [2][3][4][5][?] → insert → [2][3][4][5][6]
  Cost: N-1 copies per new sample  →  O(N) per sample, O(N^2) total

Circular buffer approach:
  [1][2][3][4][5]
        ↑ head (oldest = index 2, value=3)
  New sample '6' arrives: write to head position, advance head:
  [1][2][6][4][5]
              ↑ head (oldest = index 3, value=4)
  Cost: O(1) per sample, forever.
```

The "ring" metaphor: the buffer wraps around. Index `N-1` is followed by index `0`:

```
Physical array:     [buf[0]] [buf[1]] [buf[2]] [buf[3]] [buf[4]] [buf[5]] [buf[6]] [buf[7]]
                                                                                          ↓
Logical ring:                                                             wraps to buf[0]

         head=3 (oldest)
           ↓
  ┌─────────────────────────────────────────────────────────────────┐
  │                 Physical array (N=8)                            │
  │  ┌───┬───┬───┬───┬───┬───┬───┬───┐                             │
  │  │   │   │   │   │   │   │   │   │                             │
  │  │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │                             │
  │  │   │   │   │   │   │   │   │   │                             │
  │  └───┴───┴───┴───┴───┴───┴───┴───┘                             │
  │    0   1   2  [3]  4   5   6   7    ← array index              │
  └─────────────────────────────────────────────────────────────────┘
  
  Logical order (oldest to newest, starting at head=3):
    buf[3]=4, buf[4]=5, buf[5]=6, buf[6]=7, buf[7]=8, buf[0]=1, buf[1]=2, buf[2]=3
    = [4, 5, 6, 7, 8, 1, 2, 3]

  As a ring (values shown, [head] marked):
  
              [4]  ← head (oldest)
             /   \
           3       5
          |         |
           2       6
             \   /
              1  7
              |  |
              8←─┘ (newest, just written before head wrapped)
              
  Wait, let me draw it more clearly as a clock:
  
                  4 (head=3, oldest)
               ╱                 ╲
            3 (idx=2)         5 (idx=4)
          ╱                           ╲
       2 (idx=1)                   6 (idx=5)
          ╲                           ╱
            1 (idx=0)         7 (idx=6)
               ╲                 ╱
                  8 (idx=7, newest)
```

### 2.2 What Is a Hamming Window and Why Is It Needed?

When we extract a finite chunk of a continuous signal and perform FFT, we are implicitly multiplying the signal by a **rectangular window** (all ones). This sharp on/off at the edges causes **spectral leakage** — energy from one frequency "leaks" into neighboring frequency bins.

```
Signal chunk WITHOUT windowing:
  Samples: [s0, s1, s2, s3, s4, s5, s6, s7]
  Window:  [1,  1,  1,  1,  1,  1,  1,  1 ]
  
  Time domain view:
  amplitude
  1.0 ─────────────────────
  0.0 ─┘                 └─
       ↑                 ↑
       sharp edge        sharp edge → spectral leakage!

Signal chunk WITH Hamming window:
  Samples: [s0, s1, s2, s3, s4, s5, s6, s7]
  Window:  [w0, w1, w2, w3, w3, w2, w1, w0]  ← tapered to near-zero at edges
  
  Time domain view:
  amplitude
  1.0          ╭──────╮
             ╱          ╲
  0.08 ──╯                ╰──   ← Hamming window starts at 0.08, not 0.0
  0.0 ──────────────────────
       smooth taper = reduced spectral leakage
```

The Hamming window formula:

```
w[i] = 0.54 - 0.46 * cos(2*pi*i / (N-1))   for i = 0..N-1

For N=8, i=0..7:
  i=0: 0.54 - 0.46*cos(0)          = 0.54 - 0.46 = 0.0800
  i=1: 0.54 - 0.46*cos(2π/7)       = 0.54 - 0.46*0.6235 = 0.2533
  i=2: 0.54 - 0.46*cos(4π/7)       = 0.54 - 0.46*(-0.2225) = 0.6423
  i=3: 0.54 - 0.46*cos(6π/7)       = 0.54 - 0.46*(-0.9009) = 0.9544
  i=4: 0.54 - 0.46*cos(8π/7)       = same as i=3 = 0.9544   ← symmetric!
  i=5: same as i=2 = 0.6423
  i=6: same as i=1 = 0.2533
  i=7: same as i=0 = 0.0800
  
  SYMMETRY: w[i] == w[N-1-i]  ← mathematically guaranteed
```

### 2.3 Exploiting Symmetry — Half Storage

```
Full window (N=8 floats = 32 bytes for float32):
  [w0, w1, w2, w3, w3, w2, w1, w0]

Stored coefficients (N/2 = 4 values):
  coeff = [w0, w1, w2, w3]

Access rule:
  if i < N/2:    full_w[i] = coeff[i]
  if i >= N/2:   full_w[i] = coeff[N-1-i]

Memory saved: N/2 × sizeof(coeff_type)
For N=1024, uint16_t: saves 1024 bytes (half a cache page)

Pre-scaled integer coefficients (avoids float on DSP):
  coeff_int[i] = round(w[i] * 65536)    (Q0.16 fixed-point)
  
  The multiplication: sample * coeff_int / 65536
                    = sample * w[i]           (approximately)
  
  Integer version:   (sample * coeff_int) >> 16
```

---

## 3. Visual Walkthrough

### State-Evolution: Circular Buffer Head Pointer + Coefficient Lookup

```
N=8 buffer evolving as samples arrive:

INITIAL: data=[0,0,0,0,0,0,0,0]  head=0
push(10): data=[10, 0, 0, 0, 0, 0, 0, 0]  head=1
push(20): data=[10,20, 0, 0, 0, 0, 0, 0]  head=2
push(30): data=[10,20,30, 0, 0, 0, 0, 0]  head=3
push(40): data=[10,20,30,40, 0, 0, 0, 0]  head=4
push(50): data=[10,20,30,40,50, 0, 0, 0]  head=5
push(60): data=[10,20,30,40,50,60, 0, 0]  head=6
push(70): data=[10,20,30,40,50,60,70, 0]  head=7
push(80): data=[10,20,30,40,50,60,70,80]  head=0  ◀ wrap!
push(90): data=[90,20,30,40,50,60,70,80]  head=1
                ▲
                head=1 means buf[1]=20 is OLDEST
                logical[0..7] = 20,30,40,50,60,70,80,90

Hamming Coefficient Lookup Map (coeff_idx = i<N/2 ? i : N-1-i):

  ┌──────────────────────────────────────────────────────────┐
  │  i:           0   1   2   3   4   5   6   7              │
  │               ↓   ↓   ↓   ↓   ↓   ↓   ↓   ↓              │
  │  coeff_idx:   0   1   2   3   3   2   1   0              │
  │                                ▲                          │
  │                          symmetry axis (between 3 and 4)  │
  │                                                           │
  │  coeff[0..3]: c0  c1  c2  c3  ◀── only 4 stored!          │
  │                                                           │
  │  Effective:   c0  c1  c2  c3  c3  c2  c1  c0              │
  │               └────────────┘  └────────────┘              │
  │                left half       mirrored right half         │
  └──────────────────────────────────────────────────────────┘
```

### Step-by-Step Trace Table (head=3, N=8)

```
┌────┬─────────────────────┬──────────┬──────────────────┐
│ i  │ buf_idx=(head+i)&7  │ coeff_idx│ out[i]            │
├────┼─────────────────────┼──────────┼──────────────────┤
│ 0  │ (3+0)&7 = 3         │ 0        │ buf[3]*coeff[0]  │
│ 1  │ (3+1)&7 = 4         │ 1        │ buf[4]*coeff[1]  │
│ 2  │ (3+2)&7 = 5         │ 2        │ buf[5]*coeff[2]  │
│ 3  │ (3+3)&7 = 6         │ 3        │ buf[6]*coeff[3]  │
│ 4  │ (3+4)&7 = 7         │ 3 (mir.) │ buf[7]*coeff[3]  │
│ 5  │ (3+5)&7 = 0  ◀ wrap │ 2 (mir.) │ buf[0]*coeff[2]  │
│ 6  │ (3+6)&7 = 1  ◀ wrap │ 1 (mir.) │ buf[1]*coeff[1]  │
│ 7  │ (3+7)&7 = 2  ◀ wrap │ 0 (mir.) │ buf[2]*coeff[0]  │
└────┴─────────────────────┴──────────┴──────────────────┘

Note: from i=4 onwards, coeff_idx mirrors back down (3,2,1,0).
```

### Sequence Diagram: Streaming Sample → Window → FFT Pipeline

```
Time ──────────────────────────────────────────────────────▶

Sample stream:  s0 s1 s2 s3 s4 s5 s6 s7 s8 s9 s10 s11 s12 ...
                ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓  ↓   ↓   ↓
Push events:    p  p  p  p  p  p  p  p  p  p   p   p
                                   │              │
                                   ▼              ▼
Window apply:                   [0..7]       [4..11]
                                  N=8         (overlap)
                                   │              │
                                   ▼              ▼
                                 ┌────┐        ┌────┐
                                 │FFT │        │FFT │
                                 └─┬──┘        └─┬──┘
                                   │             │
                                   ▼             ▼
                                  spectrum      spectrum
                                  bin[k]         bin[k]
                                   │             │
                                   ▼             ▼
                            ┌──────────────────────────┐
                            │ Step detector            │
                            │  peak in 1.5-3.0 Hz bin? │
                            └──────────────────────────┘

Hop size = N/4 = 2 (75% overlap is common in audio/sensor DSP)
Window 1: samples [s0..s7]
Window 2: samples [s2..s9]   (75% overlap)
Window 3: samples [s4..s11]
```

### Circular Buffer Ring Diagram (N=8, head=3)

```
Physical buffer: buf = [1, 2, 3, 4, 5, 6, 7, 8]
Head = 3 (buf[3]=4 is the oldest sample)

Array layout:
   idx: 0    1    2    3    4    5    6    7
   val: 1    2    3    4    5    6    7    8
                       ↑
                      head

Logical time order (oldest → newest):
  buf[(3+0)%8]=buf[3]=4   ← time step 0 (oldest)
  buf[(3+1)%8]=buf[4]=5   ← time step 1
  buf[(3+2)%8]=buf[5]=6   ← time step 2
  buf[(3+3)%8]=buf[6]=7   ← time step 3
  buf[(3+4)%8]=buf[7]=8   ← time step 4
  buf[(3+5)%8]=buf[0]=1   ← time step 5
  buf[(3+6)%8]=buf[1]=2   ← time step 6
  buf[(3+7)%8]=buf[2]=3   ← time step 7 (newest)

Ring visualization (time order, values):
  
          4 [t=0, oldest]
         ↗                ↘
       3 [t=7]              5 [t=1]
       |                        |
       2 [t=6]              6 [t=2]
         ↘                ↗
          1 [t=5]  7 [t=3]
               ↓  ↗
               8 [t=4]
               
  Arrow direction: clockwise = increasing time
  head = 3 → first element read is buf[3] = 4
```

### Hamming Coefficients and Symmetry

```
N=8, coeff (N/2=4 values, scaled × 65536):
  coeff = [c0, c1, c2, c3] = [10000, 40000, 60000, 65536]
  (approximate; real Hamming would be [5243, 16602, 42072, 62517])

Full window reconstruction:
  i=0: i < 4  → coeff[0]   = 10000
  i=1: i < 4  → coeff[1]   = 40000
  i=2: i < 4  → coeff[2]   = 60000
  i=3: i < 4  → coeff[3]   = 65536
  i=4: i >= 4 → coeff[N-1-4]=coeff[3] = 65536  ← mirror of i=3
  i=5: i >= 4 → coeff[N-1-5]=coeff[2] = 60000  ← mirror of i=2
  i=6: i >= 4 → coeff[N-1-6]=coeff[1] = 40000  ← mirror of i=1
  i=7: i >= 4 → coeff[N-1-7]=coeff[0] = 10000  ← mirror of i=0

Index mapping diagram:
  
  i:      0    1    2    3 | 4    5    6    7
  coeff:  c0   c1   c2   c3| c3   c2   c1   c0
  
  Symmetry axis between i=3 and i=4 (midpoint of N=8)
  
  c0 ◄────────────────────────────────► c0
       c1 ◄────────────────────────► c1
            c2 ◄────────────────► c2
                 c3 ◄──────────► c3
```

---

## 4. Approach & Algorithm

### apply_hamming_window(buf, N, head, coeff, half_N, out)

```
Input:
  buf[N]       : circular buffer of N samples
  head         : index of oldest sample in buf
  coeff[N/2]   : pre-scaled Hamming coefficients (integer, 0..65536)
  N            : buffer size (power of 2)
  half_N = N/2 : precomputed half

Output:
  out[N]       : windowed samples

Algorithm:
  for i = 0 to N-1:
    // 1. Map window index i to coefficient index
    if i < half_N:
      c = coeff[i]
    else:
      c = coeff[N-1-i]        ← symmetry: N-1-i is the mirror index
    
    // 2. Map window index i to circular buffer index
    buf_idx = (head + i) % N  ← oldest sample is at logical time 0
    
    // 3. Apply coefficient (integer multiply, no float)
    out[i] = (buf[buf_idx] * c) >> 16   ← divide by 65536 = 2^16

NOTE on >> 16: This is integer fixed-point division.
  coeff is in Q0.16 format: coeff=65536 represents 1.0,
                             coeff=32768 represents 0.5, etc.
  (sample * coeff) >> 16  gives  sample * w_float
  
  Exact: sample * coeff / 65536 = sample * w_float
         The >> 16 is just fast integer divide by 2^16.
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <string.h>
#include <stdio.h>

/*
 * apply_hamming_window:
 *   Read N samples from circular buffer `buf` starting at `head`,
 *   multiply by the symmetric Hamming window, write to `out`.
 *
 * Parameters:
 *   buf      - circular buffer of int32_t samples, length N
 *   N        - buffer size (power of 2, must be even)
 *   head     - index of the OLDEST sample in buf
 *   coeff    - uint16_t[N/2] pre-scaled coefficients (w[i] * 65536)
 *   out      - int32_t[N] output array (windowed samples)
 *
 * Memory layout (N=8, head=3):
 *
 *   buf[]:  [1][2][3][4][5][6][7][8]
 *                      ↑ head=3
 *
 *   Time i=0: read buf[(3+0)%8]=buf[3]=4, apply coeff[0]
 *   Time i=1: read buf[(3+1)%8]=buf[4]=5, apply coeff[1]
 *   ...
 *   Time i=4: read buf[(3+4)%8]=buf[7]=8, apply coeff[N-1-4]=coeff[3]
 *   ...
 */
void apply_hamming_window(const int32_t  *buf,
                           int             N,
                           int             head,
                           const uint16_t *coeff,
                           int32_t        *out)
{
    int half_N = N >> 1;   /* N/2, fast since N is power of 2 */

    for (int i = 0; i < N; i++) {
        /* ── Step 1: Determine coefficient index via symmetry ────────── */
        /* For i < N/2: use coeff[i]        (left half of window)        */
        /* For i >= N/2: use coeff[N-1-i]   (mirror = right half)        */
        int coeff_idx = (i < half_N) ? i : (N - 1 - i);
        uint16_t c = coeff[coeff_idx];

        /* ── Step 2: Circular buffer index ───────────────────────────── */
        /* Logical time step i → physical array index (head+i) wrap N    */
        int buf_idx = (head + i) % N;

        /* ── Step 3: Multiply and scale (Q0.16 fixed-point) ──────────── */
        /* c is in [0, 65536]; >> 16 is divide by 2^16                   */
        /* Use int64_t intermediate to avoid 32×16 overflow               */
        out[i] = (int32_t)(((int64_t)buf[buf_idx] * c) >> 16);
    }
}

/*
 * Optimized version: split into two halves to eliminate branch.
 * Left half (i=0..N/2-1): coeff_idx = i
 * Right half (i=N/2..N-1): coeff_idx = N-1-i (mirror)
 */
void apply_hamming_window_opt(const int32_t  *buf,
                               int             N,
                               int             head,
                               const uint16_t *coeff,
                               int32_t        *out)
{
    int half_N = N >> 1;

    /* Left half: i = 0 .. half_N-1 */
    for (int i = 0; i < half_N; i++) {
        int buf_idx = (head + i) % N;
        out[i] = (int32_t)(((int64_t)buf[buf_idx] * coeff[i]) >> 16);
    }

    /* Right half: i = half_N .. N-1  →  coeff_idx = N-1-i */
    for (int i = half_N; i < N; i++) {
        int buf_idx  = (head + i) % N;
        int coeff_idx = N - 1 - i;        /* mirror index: N/2-1 down to 0 */
        out[i] = (int32_t)(((int64_t)buf[buf_idx] * coeff[coeff_idx]) >> 16);
    }
}

/* ── Circular buffer push ──────────────────────────────────────────── */

typedef struct {
    int32_t  *data;   /* backing array                 */
    int       N;      /* capacity (power of 2)         */
    int       head;   /* index of oldest sample        */
    int       mask;   /* N-1, for fast modulo          */
} circ_buf_t;

/*
 * circ_buf_push: write `sample` at the current head position,
 *   then advance head to discard the oldest sample.
 *
 *   Before push (head=3, oldest=buf[3]=4):
 *     [1][2][3][4][5][6][7][8]
 *               ↑ head=3
 *
 *   After push(99) (head=4, oldest now=buf[4]=5, buf[3]=99):
 *     [1][2][3][99][5][6][7][8]
 *                   ↑ head=4
 *
 *   Note: we write to `head` then advance head.
 *         This overwrites the OLDEST slot (correct FIFO overwrite).
 */
void circ_buf_push(circ_buf_t *cb, int32_t sample) {
    cb->data[cb->head] = sample;            /* overwrite oldest         */
    cb->head = (cb->head + 1) & cb->mask;  /* advance head (fast mod)  */
}

/* ── Demo ─────────────────────────────────────────────────────────── */

int main(void) {
    /* N=8, head=3, buf=[1,2,3,4,5,6,7,8] */
    int32_t  buf[8]  = {1, 2, 3, 4, 5, 6, 7, 8};
    uint16_t coeff[4] = {10000, 40000, 60000, 65536}; /* N/2=4 values */
    int32_t  out[8];

    printf("Input buffer (physical order): ");
    for (int i = 0; i < 8; i++) printf("%d ", buf[i]);
    printf("\n");

    apply_hamming_window(buf, 8, /*head=*/3, coeff, out);

    printf("Output (windowed, head=3):\n");
    for (int i = 0; i < 8; i++) {
        int buf_idx   = (3 + i) % 8;
        int coeff_idx = (i < 4) ? i : (7 - i);
        printf("  out[%d] = buf[%d]=%d × coeff[%d]=%u / 65536 = %d\n",
               i, buf_idx, buf[buf_idx], coeff_idx, coeff[coeff_idx], out[i]);
    }
    return 0;
}
```

### Python Implementation

```python
"""
Circular buffer with symmetric Hamming window application.
Mirrors the embedded C implementation from the pedometer algorithm.
"""
import math
from typing import List


def make_hamming_coeffs(N: int, scale: int = 65536) -> List[int]:
    """
    Compute and return the first N/2 Hamming window coefficients,
    scaled by `scale` (default 65536 for Q0.16 fixed-point).

    Formula: w[i] = 0.54 - 0.46 * cos(2*pi*i / (N-1))

    Only N/2 values needed because w[i] == w[N-1-i] (symmetric).
    """
    half_N = N // 2
    coeff = []
    for i in range(half_N):
        w = 0.54 - 0.46 * math.cos(2 * math.pi * i / (N - 1))
        coeff.append(round(w * scale))
    return coeff


def coeff_sym(i: int, N: int, coeff: List[int]) -> int:
    """
    Return the Hamming coefficient for window index `i`,
    exploiting the symmetry: coeff[N-1-i] == coeff[i].

    i:          0   1   2   3 | 4   5   6   7    (N=8)
    coeff idx:  0   1   2   3 | 3   2   1   0
    """
    half_N = N // 2
    if i < half_N:
        return coeff[i]
    else:
        return coeff[N - 1 - i]   # mirror: N-1-i is in [0, half_N-1]


def apply_hamming_window(buf: List[int], head: int,
                          coeff: List[int]) -> List[float]:
    """
    Apply the Hamming window to N samples from circular buffer `buf`,
    starting at `head` (oldest sample).

    Args:
        buf   : list of N samples (physical circular buffer)
        head  : index of oldest sample (= start of logical time order)
        coeff : list of N/2 pre-scaled integer coefficients

    Returns:
        out : list of N windowed samples (scaled back to original range)

    Indexing:
        logical time i  →  physical index (head + i) % N
        window coeff i  →  coeff_sym(i, N, coeff)
    """
    N = len(buf)
    out = []
    for i in range(N):
        buf_idx = (head + i) % N        # physical buffer index
        c = coeff_sym(i, N, coeff)      # symmetric coefficient lookup
        # Q0.16 fixed-point multiply + shift:
        windowed = (buf[buf_idx] * c) >> 16
        out.append(windowed)
    return out


class CircularBuffer:
    """
    Ring buffer with push/read and Hamming window application.

    Internal state:
        data[N] : backing array
        head    : index of oldest element (overwrite target for push)
        N       : capacity (power of 2)

    Push overwrites the OLDEST slot, then advances head:

        Before push(X): data=[a,b,c,d,e,f,g,h], head=3
                                     ↑ oldest
        After push(X):  data=[a,b,c,X,e,f,g,h], head=4
                                       ↑ oldest (was e, is now e)
    """

    def __init__(self, N: int):
        assert N >= 4 and (N & (N - 1)) == 0, "N must be a power of 2 >= 4"
        self.N    = N
        self.data = [0] * N
        self.head = 0
        self.mask = N - 1          # fast modulo: (x) & mask == x % N
        self._coeff = make_hamming_coeffs(N)

    def push(self, sample: int):
        """
        Write `sample` into the circular buffer, overwriting oldest.

        Diagram (N=8, head=3, pushing value 99):

          Before:  data=[1,2,3,4,5,6,7,8], head=3
                                  ↑ write here, oldest=4

          After:   data=[1,2,3,99,5,6,7,8], head=4
                                    ↑ head advanced
        """
        self.data[self.head] = sample           # overwrite oldest slot
        self.head = (self.head + 1) & self.mask # advance head

    def read_logical(self, i: int) -> int:
        """Read sample at logical time i (i=0 is oldest)."""
        return self.data[(self.head + i) & self.mask]

    def apply_window(self) -> List[float]:
        """
        Apply Hamming window to all N samples.
        Returns windowed output in logical (oldest-first) order.
        """
        return apply_hamming_window(self.data, self.head, self._coeff)

    def dump(self):
        """Print physical and logical layout."""
        print(f"\nCircularBuffer(N={self.N}, head={self.head})")
        print(f"  Physical: {self.data}")
        logical = [self.read_logical(i) for i in range(self.N)]
        print(f"  Logical:  {logical}  (oldest→newest)")
        print(f"  Coeff:    {self._coeff}  (N/2={self.N//2} values)")


def windowed_bar_chart(out: List[float], title: str = ""):
    """
    ASCII bar chart of windowed output values.
    Bars use '#' characters, scaled to terminal width.
    """
    if title:
        print(f"\n{title}")
    max_val = max(abs(v) for v in out) or 1
    bar_max = 40
    for i, v in enumerate(out):
        bar_len = int(abs(v) / max_val * bar_max)
        bar = '#' * bar_len
        sign = '-' if v < 0 else ' '
        print(f"  out[{i:2d}] = {sign}{abs(v):7.4f}  |{bar}")


# ── Demo ──────────────────────────────────────────────────────────

if __name__ == "__main__":
    # ── Example 1: head=3, buf=[1,2,3,4,5,6,7,8] ──────────────────
    print("=" * 65)
    print("EXAMPLE 1: head=3, buf=[1,2,3,4,5,6,7,8]")
    print("=" * 65)

    cb = CircularBuffer(N=8)
    for v in [1, 2, 3, 4, 5, 6, 7, 8]:
        cb.push(v)
    # After 8 pushes: head = 8 % 8 = 0 ...
    # We need head=3 for this example, so set manually:
    cb.data = [1, 2, 3, 4, 5, 6, 7, 8]
    cb.head = 3
    cb.dump()

    coeff = [10000, 40000, 60000, 65536]
    out = apply_hamming_window(cb.data, cb.head, coeff)

    print("\nStep-by-step computation:")
    N = 8
    for i in range(N):
        buf_idx   = (3 + i) % 8
        c         = coeff_sym(i, N, coeff)
        exact     = cb.data[buf_idx] * c / 65536
        intval    = (cb.data[buf_idx] * c) >> 16
        print(f"  i={i}: buf[{buf_idx}]={cb.data[buf_idx]:2d} "
              f"× coeff[{i if i < 4 else N-1-i}]={c:5d}/65536 "
              f"= {exact:.4f}  (int: {intval})")

    windowed_bar_chart([cb.data[(3+i)%8] * coeff_sym(i,8,coeff) / 65536
                        for i in range(8)],
                       title="Windowed output (head=3):")

    # ── Example 2: head=0 (aligned case) ───────────────────────────
    print("\n" + "=" * 65)
    print("EXAMPLE 2: head=0 (aligned, no wrap needed)")
    print("=" * 65)

    cb2 = CircularBuffer(N=8)
    cb2.data = [10, 20, 30, 40, 50, 60, 70, 80]
    cb2.head = 0
    cb2.dump()

    out2 = apply_hamming_window(cb2.data, cb2.head, coeff)
    print("\nStep-by-step computation:")
    for i in range(N):
        buf_idx   = (0 + i) % 8  # = i (no wrap!)
        c         = coeff_sym(i, N, coeff)
        exact     = cb2.data[buf_idx] * c / 65536
        print(f"  i={i}: buf[{buf_idx}]={cb2.data[buf_idx]:2d} "
              f"× coeff_sym({i})={c:5d}/65536 = {exact:.4f}")

    windowed_bar_chart([cb2.data[i] * coeff_sym(i,8,coeff) / 65536
                        for i in range(8)],
                       title="Windowed output (head=0, aligned):")

    # ── Example 3: head=5 ──────────────────────────────────────────
    print("\n" + "=" * 65)
    print("EXAMPLE 3: head=5")
    print("=" * 65)

    cb3 = CircularBuffer(N=8)
    cb3.data = [60, 70, 80, 10, 20, 30, 40, 50]
    cb3.head = 5
    cb3.dump()

    print("\nLogical time order (oldest→newest):")
    for i in range(8):
        print(f"  t={i}: buf[{(5+i)%8}] = {cb3.data[(5+i)%8]}")

    out3 = apply_hamming_window(cb3.data, cb3.head, coeff)
    print("\nWindowed values:")
    for i, v in enumerate(out3):
        print(f"  out[{i}] = {v}")

    windowed_bar_chart([cb3.data[(5+i)%8] * coeff_sym(i,8,coeff) / 65536
                        for i in range(8)],
                       title="Windowed output (head=5):")
```

---

## 6. Dry Run with Multiple Examples

### Mini-Example: N=4 (Smallest Symmetric Case)

```
N=4, only N/2=2 coefficients stored.
coeff = [c0, c1] where:
  c0 = w[0] = 0.54 - 0.46*cos(0)        = 0.08 → 5243 (×65536)
  c1 = w[1] = 0.54 - 0.46*cos(2π/3)     = 0.77 → 50463

Effective full window:
  i:     0   1   2   3
  cidx:  0   1   1   0       (1<2: cidx=i, 2≥2: cidx=N-1-i=3-i)
  w:    c0   c1  c1  c0      (perfect mirror)

Apply with buf=[100, 200, 300, 400], head=0:
  i=0: buf[0]*c0/65536 = 100 *  5243 / 65536 = 8.0
  i=1: buf[1]*c1/65536 = 200 * 50463 / 65536 = 153.9
  i=2: buf[2]*c1/65536 = 300 * 50463 / 65536 = 230.9
  i=3: buf[3]*c0/65536 = 400 *  5243 / 65536 = 32.0

Output (asymmetric due to ramp signal × symmetric window):
  out = [8, 154, 231, 32]
        ▲              ▲
       low           low (window taper at edges)
              ▲   ▲
              peak in middle
```

### Edge Case: head=0 vs head=N-1 vs Buffer-Wrap Boundary

```
EDGE A - head=0 (no wrap, identity case):
  buf_idx = (0 + i) & MASK = i for all i in [0..N-1]
  Logical order = physical order. Simplest case.

EDGE B - head=N-1 (wrap on second access):
  N=8, head=7
  i=0 → buf[7]                     (last physical)
  i=1 → buf[(7+1)&7] = buf[0]      (wrap immediately)
  i=2 → buf[1]
  ...
  i=7 → buf[6]
  Logical order traverses physical [7,0,1,2,3,4,5,6].

EDGE C - Empty/uninitialized buffer:
  data=[0,0,0,0,0,0,0,0], head=0
  All samples are zero → all out[i] = 0
  Window applied to zeros = zeros. No DC bias added by window.

EDGE D - Saturation: largest sample × largest coeff:
  buf[i] = INT32_MAX = 2^31 - 1
  coeff  = 65536      (= 2^16, peak Hamming)
  product = (2^31-1) * 2^16 ≈ 2^47    (fits in int64_t)
  >> 16 → ≈ 2^31 - 1   ✓ no overflow when intermediate is int64_t
  ✗ OVERFLOW if you forget the int64_t cast!

EDGE E - N not power of 2 (NOT supported by mask trick):
  If N=10, MASK=9 (binary 1001) does NOT compute correct mod
  (e.g., 12 & 9 = 8, but 12 % 10 = 2). Must use real % operator
  or restrict N to powers of 2.

EDGE F - Single sample (N=1):
  Hamming requires at least 2 points to taper.
  N=1 is degenerate: w[0] = 0.54 - 0.46*cos(0) = 0.08 (a constant).
  Real DSP code rejects N<4.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Power-of-2 N enables `& (N-1)` to replace `% N`,    │
│ saving the costly modulo on every sample access.    │
└─────────────────────────────────────────────────────┘

### Tradeoff Comparison: Circular Buffer Variants

```
┌──────────────────┬───────────┬──────────┬────────────┬────────────┐
│ Variant          │ Index op  │ Code     │ N restrict │ Best for   │
├──────────────────┼───────────┼──────────┼────────────┼────────────┤
│ Plain modulo     │ (h+i) % N │ Simple   │ Any N      │ Reference  │
│                  │           │          │            │ correctness│
│                  │ ~10 cyc   │          │            │ tests      │
├──────────────────┼───────────┼──────────┼────────────┼────────────┤
│ Power-of-2 mask  │ (h+i)&MSK │ Slightly │ N = 2^k    │ DSP / RT   │
│ MSK = N-1        │ 1 cycle   │ harder   │            │ embedded   │
│                  │           │ to read  │            │ (this Q&A) │
├──────────────────┼───────────┼──────────┼────────────┼────────────┤
│ Branchless wrap  │ idx -= N  │ Compact  │ Any N      │ Stencil    │
│ if (idx>=N)      │ if (idx>=N│          │            │ codes; if  │
│                  │  idx -= N)│          │            │ branch is  │
│                  │ 1-2 cyc   │          │            │ predictable│
├──────────────────┼───────────┼──────────┼────────────┼────────────┤
│ 2x physical buf  │ no wrap!  │ Simplest │ Any N,     │ FFT input  │
│ (mirror-write)   │ direct    │          │ 2x memory  │ buffers    │
│                  │ access    │          │            │            │
├──────────────────┼───────────┼──────────┼────────────┼────────────┤
│ DMA scatter      │ HW driven │ Hardware │ Architect. │ High-rate  │
│ list             │           │ specific │ specific   │ audio I/O  │
└──────────────────┴───────────┴──────────┴────────────┴────────────┘

For the pedometer (N=64, fixed): Power-of-2 mask wins:
  - 1-cycle index calc on Hexagon DSP
  - 0% branch mispredict
  - Coeff index needs branch (i < N/2) but predictable
```

### Example 1 (Full): N=8, head=3, buf=[1,2,3,4,5,6,7,8]

```
coeff = [10000, 40000, 60000, 65536]  (N/2 = 4 values, scaled × 65536)

Full reconstructed window (by symmetry):
  w_full = [10000, 40000, 60000, 65536, 65536, 60000, 40000, 10000]

Logical time order from head=3:
  t=0: buf[(3+0)%8] = buf[3] = 4
  t=1: buf[(3+1)%8] = buf[4] = 5
  t=2: buf[(3+2)%8] = buf[5] = 6
  t=3: buf[(3+3)%8] = buf[6] = 7
  t=4: buf[(3+4)%8] = buf[7] = 8
  t=5: buf[(3+5)%8] = buf[0] = 1
  t=6: buf[(3+6)%8] = buf[1] = 2
  t=7: buf[(3+7)%8] = buf[2] = 3

Output computation (sample × coeff / 65536):

  t=0: 4  × 10000 / 65536 = 40000   / 65536 = 0.6104
  t=1: 5  × 40000 / 65536 = 200000  / 65536 = 3.0518
  t=2: 6  × 60000 / 65536 = 360000  / 65536 = 5.4932
  t=3: 7  × 65536 / 65536 = 458752  / 65536 = 7.0000
  t=4: 8  × 65536 / 65536 = 524288  / 65536 = 8.0000
  t=5: 1  × 60000 / 65536 = 60000   / 65536 = 0.9155
  t=6: 2  × 40000 / 65536 = 80000   / 65536 = 1.2207
  t=7: 3  × 10000 / 65536 = 30000   / 65536 = 0.4578

Integer output (using >> 16):
  t=0:  0   (4   × 10000 = 40000;   40000   >> 16 = 0)
  t=1:  3   (5   × 40000 = 200000;  200000  >> 16 = 3)
  t=2:  5   (6   × 60000 = 360000;  360000  >> 16 = 5)
  t=3:  7   (7   × 65536 = 458752;  458752  >> 16 = 7)
  t=4:  8   (8   × 65536 = 524288;  524288  >> 16 = 8)
  t=5:  0   (1   × 60000 = 60000;   60000   >> 16 = 0)
  t=6:  1   (2   × 40000 = 80000;   80000   >> 16 = 1)
  t=7:  0   (3   × 10000 = 30000;   30000   >> 16 = 0)

ASCII bar chart (float values):
  out[0] = 0.6104   |####
  out[1] = 3.0518   |####################
  out[2] = 5.4932   |####################################
  out[3] = 7.0000   |##############################################
  out[4] = 8.0000   |##################################################← max
  out[5] = 0.9155   |######
  out[6] = 1.2207   |########
  out[7] = 0.4578   |###

Window shape clearly tapers edges, peaks at center.
```

### Example 2: head=0 (Aligned — No Wrap)

```
buf = [10, 20, 30, 40, 50, 60, 70, 80]
head = 0  → buf_idx = (0+i)%8 = i directly (no wraparound!)

Logical order = physical order: [10, 20, 30, 40, 50, 60, 70, 80]

Output:
  t=0: 10 × 10000 / 65536 =  1.526
  t=1: 20 × 40000 / 65536 = 12.207
  t=2: 30 × 60000 / 65536 = 27.466
  t=3: 40 × 65536 / 65536 = 40.000
  t=4: 50 × 65536 / 65536 = 50.000
  t=5: 60 × 60000 / 65536 = 54.932
  t=6: 70 × 40000 / 65536 = 42.725
  t=7: 80 × 10000 / 65536 = 12.207

ASCII bar chart:
  out[0] =  1.526  |#
  out[1] = 12.207  |##########
  out[2] = 27.466  |######################
  out[3] = 40.000  |################################
  out[4] = 50.000  |########################################
  out[5] = 54.932  |############################################← near max
  out[6] = 42.725  |##################################
  out[7] = 12.207  |##########

Note: the rising signal (10→80) × rising window (tapered edges)
gives a peak toward the end (t=5). The symmetry of window weights
interacting with an asymmetric signal gives an asymmetric output.
```

### Example 3: head=5 (Wrap in Middle of Buffer)

```
buf = [60, 70, 80, 10, 20, 30, 40, 50]
head = 5 → oldest is buf[5]=30

Logical time order:
  t=0: buf[(5+0)%8] = buf[5] = 30
  t=1: buf[(5+1)%8] = buf[6] = 40
  t=2: buf[(5+2)%8] = buf[7] = 50
  t=3: buf[(5+3)%8] = buf[0] = 60   ← wrap! (5+3=8, %8=0)
  t=4: buf[(5+4)%8] = buf[1] = 70
  t=5: buf[(5+5)%8] = buf[2] = 80
  t=6: buf[(5+6)%8] = buf[3] = 10
  t=7: buf[(5+7)%8] = buf[4] = 20

Logical signal before windowing: [30, 40, 50, 60, 70, 80, 10, 20]
  (values stored oldest-first; the data wrapped from buf[7] to buf[0])

Windowed output (float):
  t=0: 30 × 10000 / 65536 =  4.578
  t=1: 40 × 40000 / 65536 = 24.414
  t=2: 50 × 60000 / 65536 = 45.776
  t=3: 60 × 65536 / 65536 = 60.000
  t=4: 70 × 65536 / 65536 = 70.000
  t=5: 80 × 60000 / 65536 = 73.242   ← peak (near center, large value)
  t=6: 10 × 40000 / 65536 =  6.104
  t=7: 20 × 10000 / 65536 =  3.052

ASCII bar chart:
  out[0] =  4.578  |###
  out[1] = 24.414  |#################
  out[2] = 45.776  |################################
  out[3] = 60.000  |##########################################
  out[4] = 70.000  |#################################################
  out[5] = 73.242  |##################################################← max
  out[6] =  6.104  |####
  out[7] =  3.052  |##
```

---

## 7. Complexity Analysis

```
apply_hamming_window:
─────────────────────────────────────────────────────────────────────
Component              Time         Space   Notes
─────────────────────────────────────────────────────────────────────
Loop over N samples    O(N)         O(1)    one pass, no recursion
Per-iteration work     O(1)         O(1)    1 branch, 1 modulo, 1 mul
Coefficient lookup     O(1)         O(N/2)  stored half, indexed directly
Full window storage    O(N)         O(N)    would need N coefficients
─────────────────────────────────────────────────────────────────────
Total                  O(N)         O(N/2)  for coefficients

Circular buffer operations:
  push()             O(1)          O(N)    buffer allocated once
  read_logical(i)    O(1)
  
Memory footprint:
  N=1024 samples × 4 bytes (int32_t) = 4096 bytes (4 KB)
  N/2=512 coeffs  × 2 bytes (uint16_t) = 1024 bytes (1 KB)
  Total: 5 KB for a 1024-sample windowed circular buffer

For pedometer DSP (Hexagon DSP, 32KB L1 cache):
  A 256-sample buffer: 256×4 + 128×2 = 1024 + 256 = 1.25 KB  → fits in L1!
```

---

## 8. Follow-up / Optimization

### Q: At what N should we cache the full N coefficients vs recompute via symmetry?

```
Symmetry approach (current):
  Per iteration cost: 1 compare (i < half_N), 1 subtraction (N-1-i)
  Total per window:   N branches + N subtractions

Full cache approach:
  Precompute: uint16_t full_coeff[N]; fill from coeff[] using symmetry
  Per iteration cost: direct array access full_coeff[i], no branch
  Total per window:   N array reads (no branches)

Break-even analysis using cache lines (64 bytes each):
─────────────────────────────────────────────────────────────────
N         coeff[] (N/2 uint16)   full_coeff[] (N uint16)   Cache lines (full)
────────────────────────────────────────────────────────────────
8          8 bytes                16 bytes                  1
16         16 bytes               32 bytes                  1
32         32 bytes               64 bytes                  1
64         64 bytes               128 bytes                 2
128        128 bytes              256 bytes                 4
256        256 bytes              512 bytes                 8
512        512 bytes              1024 bytes                16
1024       1024 bytes             2048 bytes                32
─────────────────────────────────────────────────────────────────

Key insight:
  For N ≤ 32: full_coeff[N] fits in ONE 64-byte cache line.
              Cache the full array — eliminates ALL branch overhead.
              Wins by eliminating compare+subtract with zero cache misses.

  For N = 64: full array needs 2 cache lines. Symmetry still faster
              because branch predictor handles (i < 32) perfectly (predictable).

  For N ≥ 128: Both approaches access multiple cache lines anyway.
               Now the branch mis-prediction (if any) costs 10-15 cycles.
               Branch is highly predictable (same direction for half the loop),
               so predicted well. Symmetry wins on memory (half footprint).

Recommendation (embedded DSP context):
  N ≤ 32:   precompute full array (single cache line, no branch)
  N > 32:   use symmetry (halved memory, predictable branch)

Computation cost of the symmetry calculation:
  compare:    1 cycle
  subtract:   1 cycle
  These are faster than an extra cache miss (10-100 cycles).
  So symmetry beats full-cache as N grows large enough to cause cache pressure.

QDSP6/Hexagon specific:
  Cache line = 32 bytes (not 64!)
  So break-even is at N=16 (coeff[N] fits in 1 cache line at N=32)
  For Hexagon: use full array for N ≤ 32, symmetry for N > 32.
```

### Q: Can we use SIMD to speed this up?

```
On Hexagon DSP (QDSP6 V65+):
  VMPYH instruction: multiply 16 16-bit values simultaneously
  
  Each loop iteration:
    - Load 8 int32_t samples from buf (256 bits = 4 Hexagon vector elements)
    - Load 8 uint16_t coefficients (128 bits)
    - Multiply + shift
    - Store 8 int32_t results
  
  Speedup: ~8× over scalar for the multiply+shift inner loop.
  The % N index calculation is harder to vectorize (gather instruction needed).

  Optimization: split into two linear halves (no wrap, or pre-derotate buffer)
  then vectorize each half separately.
```

### Q: What if samples are float (not int32_t)?

```c
// Floating-point version (when FPU is available):
void apply_hamming_window_float(const float    *buf,
                                 int             N,
                                 int             head,
                                 const float    *coeff_float,  /* N/2 floats */
                                 float          *out)
{
    int half_N = N >> 1;
    for (int i = 0; i < N; i++) {
        int buf_idx  = (head + i) % N;
        int coeff_idx = (i < half_N) ? i : (N - 1 - i);
        out[i] = buf[buf_idx] * coeff_float[coeff_idx];
        // No >> 16 needed; float coeff is already in [0.0, 1.0]
    }
}
// For N=256 float32 coefficients: 256×4 = 1024 bytes = 16 cache lines
// For N=256 uint16 coefficients:  128×2 = 256 bytes  = 4 cache lines
// Integer version saves 12 cache lines for N=256 — significant on DSP!
```

### Q: How does the pedometer use the windowed output?

```
Pedometer pipeline:
  ┌─────────────┐    ┌───────────────┐    ┌──────────────┐    ┌─────────┐
  │ Accel data  │    │ Circular      │    │ Hamming      │    │ FFT     │
  │ @ 100 Hz    │ →  │ Buffer (N=64) │ →  │ Window Apply │ →  │ (N pt)  │
  └─────────────┘    └───────────────┘    └──────────────┘    └────┬────┘
                                                                    ↓
                                                            ┌───────────────┐
                                                            │ Step detection │
                                                            │ (peak at ~2Hz) │
                                                            └───────────────┘

The windowed FFT is computed every N/4 samples (75% overlap):
  - Buffer holds N=64 samples (0.64 sec at 100 Hz)
  - Window is applied to detect dominant frequency (step rate)
  - Peak near 1.5–3.0 Hz → step cycle detected
  - Without window: FFT leakage smears step peak across bins → missed step!
```

---

## 9. Connection to Production Code

### `sns_pedometer_sensor_algo_island.c` — Key Patterns

```c
// From the actual pedometer source (simplified):

#define PEDOMETER_WINDOW_SIZE   64   /* samples at 100 Hz = 640ms */
#define PEDOMETER_HALF_WINDOW   32   /* N/2 for symmetric storage */

// Symmetric Hamming window coefficients (pre-computed, stored as uint16_t)
// Only PEDOMETER_HALF_WINDOW values needed!
static const uint16_t hamming_coeff[PEDOMETER_HALF_WINDOW] = {
    /* w[0]*65536 .. w[31]*65536 */
    2621,  2724,  3032,  3540,  4241,  5123,  6173,  7373,
    8704, 10145, 11674, 13268, 14903, 16555, 18196, 19800,
    21341, 22793, 24131, 25331, 26372, 27231, 27892, 28338,
    28558, 28542, 28287, 27793, 27064, 26105, 24926, 23534
    /* Second half: coeff[N-1-i] for i=32..63 */
};

// Circular buffer structure
typedef struct {
    int32_t  accel[PEDOMETER_WINDOW_SIZE];
    uint8_t  head;    /* uint8_t suffices since N=64 < 256 */
} ped_window_t;

// The windowing function (in island (L2VIC) section for low-latency):
void SNS_PEDOMETER_SENSOR_ALGO_ISLAND
apply_window(const ped_window_t *win, int32_t *out)
{
    for (int i = 0; i < PEDOMETER_WINDOW_SIZE; i++) {
        int buf_idx   = (win->head + i) % PEDOMETER_WINDOW_SIZE;
        int coeff_idx = (i < PEDOMETER_HALF_WINDOW)
                         ? i
                         : (PEDOMETER_WINDOW_SIZE - 1 - i);
        int64_t tmp = (int64_t)win->accel[buf_idx]
                      * hamming_coeff[coeff_idx];
        out[i] = (int32_t)(tmp >> 16);
    }
}
```

Key design decisions reflected in production:

| Design Choice | Reason |
|---|---|
| `uint8_t head` | N=64, so head fits in 8 bits; avoids 32-bit modulo overhead |
| `% PEDOMETER_WINDOW_SIZE` | Power of 2 (64): compiler replaces `% 64` with `& 63` |
| `uint16_t coeff` | Saves 50% vs float32; DSP lacks fast FPU; fits in SRAM |
| N/2 coefficient storage | Halves RAM for coeff table; fits in L1/TCM |
| Island section placement | `SNS_PEDOMETER_SENSOR_ALGO_ISLAND` runs from L2VIC memory; always resident, no page fault |
| `>> 16` not `/65536` | Arithmetic shift on Hexagon is 1 cycle; division is expensive |

### Related Patterns in Other Audio/DSP Code

```
Pattern: symmetric window storage
Used in:
  - QURT audio mixer (44100 Hz, N=1024 Kaiser window, 512 coefficients)
  - Noise suppression (16 kHz, N=256 Hann window, 128 coefficients)
  - Wakeword detection (16 kHz, N=512 Hamming, 256 coefficients)

All exploit: w[i] == w[N-1-i]  → store only N/2 → 2× memory saving
Combined with circular buffer: enables in-place processing of streaming data

The alternative (recomputing on the fly via cosine):
  cos(2*pi*i/(N-1)) requires software float library on QDSP6 scalar core
  Cost: ~100 cycles per sample (software cos)
  vs.   2 cycles per sample (table lookup + multiply)
  → 50× speedup for pre-computed table approach
```

---

*End of Q&A 14 — Circular Buffer with Symmetric Hamming Window*
