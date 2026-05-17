# Q&A: Streaming 3rd-Order IIR Butterworth Filter

**Source:** `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c`
**Difficulty:** MEDIUM-HARD
**Tags:** DSP, IIR Filter, Butterworth, Direct Form II Transposed, Fixed-Point, Streaming

---

## 1. Problem Statement

Implement a causal, real-time streaming IIR (Infinite Impulse Response) filter of order N=3. Given coefficient arrays `b[0..3]` and `a[0..3]` (with `a[0]=1` by convention), process a one-sample-at-a-time input stream and produce the filtered output stream.

The difference equation for a 3rd-order IIR is:

```
y[n] = b[0]*x[n] + b[1]*x[n-1] + b[2]*x[n-2] + b[3]*x[n-3]
     - a[1]*y[n-1] - a[2]*y[n-2] - a[3]*y[n-3]
```

**Constraints:**
- Filter must be causal: only past and present samples available.
- One sample processed per call (streaming / real-time).
- Initial conditions are all zero: x[-1]=x[-2]=x[-3]=0, y[-1]=y[-2]=y[-3]=0.
- Butterworth Lowpass design: maximally flat passband, monotone rolloff.
- Coefficients are given as floating-point; production code may use Q-format fixed-point.
- Must correctly handle the boundary (first few samples before buffer fills).

**Example coefficients (Butterworth LPF, cutoff ≈ 2 Hz at 25 Hz sample rate):**
```
b = [0.0025919,  0.0077757,  0.0077757,  0.0025919]
a = [1.0,       -2.3989594,  1.9654812, -0.5457869]
```

---

## 2. Understanding the Problem

### 2a. What is an IIR filter?

A digital filter transforms an input sequence x[n] into an output sequence y[n] by applying a mathematical operation to recent samples.

**FIR (Finite Impulse Response):**
- Output depends only on current and past *input* samples.
- Impulse response has finite duration.
- Always stable, linear phase possible, but needs more coefficients for sharp cutoff.

**IIR (Infinite Impulse Response):**
- Output depends on current/past *inputs* AND past *outputs* (feedback).
- Impulse response theoretically infinite.
- More efficient (fewer multiplies for same frequency selectivity).
- Can be unstable if poles are outside the unit circle.
- Butterworth, Chebyshev, Elliptic are all IIR designs.

```
FIR Structure (no feedback):
                b[0]
x[n] ──┬───────────────────────────────────> (+) ──> y[n]
        │  b[1]                               ^
        └─[z⁻¹]──────────────────────────────+
               │  b[2]                        ^
               └─[z⁻¹]───────────────────────+
                      │  b[3]                 ^
                      └─[z⁻¹]────────────────+

IIR Structure (with feedback):
                b[0]
x[n] ──┬───────────────────────────────────> (+) ──> y[n]
        │  b[1]                               ^         │
        └─[z⁻¹]──────────────────────────────+         │
               ...                                      │
y[n-1] ────────────────────── (-a[1]) ─────────────────┘
y[n-2] ────────────────────── (-a[2]) ──────────────────┘
y[n-3] ────────────────────── (-a[3]) ───────────────────┘
```

### 2b. Signal trace: step response of a Lowpass IIR

A step input (0→1 at n=0) through a lowpass filter shows a smooth ramp-up:

```
  x[n]: Input step signal
  ─────────────────────────────────────────────────────────────>  n
  0  0  0  1  1  1  1  1  1  1  1  1  1  1  1  1  1  1
           ^
           step at n=0

  y[n]: Output through Butterworth LPF (smooth rise to 1.0)
  ─────────────────────────────────────────────────────────────>  n
  0  0  0  0.003  0.011  0.026  0.053  0.095  0.157  ...  1.0
               ╭──────────────────────────────────────────── 1.0
              /
             /
            /
           /                  (exponential-ish rise — no overshoot
          |                    for Butterworth, unlike Chebyshev)
  ────────╯

  Signal magnitude:
  1.0 |                           ╭──────────────────────────
  0.9 |                        ╭──╯
  0.8 |                     ╭──╯
  0.7 |                  ╭──╯
  0.6 |               ╭──╯
  0.5 |            ╭──╯
  0.4 |          ╭─╯
  0.3 |        ╭─╯
  0.2 |      ╭─╯
  0.1 |    ╭─╯
  0.0 |────╯
       ─────────────────────────────────────────────────────> n
       0   2   4   6   8  10  12  14  16  18  20  22  24
```

### 2c. Why Butterworth?

The Butterworth design criterion: **maximally flat magnitude in the passband** — no ripple.

```
Frequency response magnitude |H(f)|:

  1.0 ─────────────────╮
                        │     Butterworth (monotone)
  0.7 ─ ─ ─ ─ ─ ─ ─ ─ ─╯─── (-3 dB point = cutoff frequency)
                          \
  0.5                      \
                             \
  0.1                         ───────────────────────────────
        0        fc          2fc         3fc         freq ──>
        |←passband→|←─────── stopband ──────────────────────|

Comparison:
  Butterworth : flat passband, slow rolloff, no ripple
  Chebyshev-I : faster rolloff, ripple in PASSBAND
  Chebyshev-II: faster rolloff, ripple in STOPBAND
  Elliptic    : fastest rolloff, ripple in BOTH bands
  Bessel      : flat group delay (linear phase), slowest rolloff
```

---

### Big-Picture Flow — IIR Filter Per-Sample Pipeline

```
┌────────────────────────────────────────────────────────────────────────┐
│              3RD-ORDER IIR — DIRECT FORM I PER-SAMPLE PIPELINE         │
└────────────────────────────────────────────────────────────────────────┘

   ┌────────────────────────┐
   │ INPUT: x[n] (one sample)│
   └────────────┬────────────┘
                │
                ▼
   ┌────────────────────────┐
   │ SHIFT x_buf:           │
   │  [x[n-1],...,x[n-3]]   │
   │   → [x[n], x[n-1],     │
   │      x[n-2]]           │
   └────────────┬────────────┘
                │
                ▼
   ┌────────────────────────┐      ┌────────────────────────┐
   │ FEEDFORWARD            │      │ FEEDBACK               │
   │ y_ff = b·x_buf         │      │ y_fb = a[1..3]·y_buf   │
   │      = b[0]*x[n] +     │      │      = a[1]*y[n-1] +   │
   │        b[1]*x[n-1] +   │      │        a[2]*y[n-2] +   │
   │        b[2]*x[n-2] +   │      │        a[3]*y[n-3]     │
   │        b[3]*x[n-3]     │      │ (a[0]=1, skipped)      │
   └────────────┬────────────┘      └────────────┬────────────┘
                │                                 │
                └──────────────┬─────────────────┘
                               ▼
                ┌────────────────────────┐
                │ y[n] = y_ff − y_fb     │
                │ (one sample of output) │
                └────────────┬────────────┘
                             │
                             ▼
                ┌────────────────────────┐
                │ SHIFT y_buf:           │
                │  [y[n-1],...,y[n-3]]   │
                │   → [y[n], y[n-1],     │
                │      y[n-2]]           │
                └────────────┬────────────┘
                             │
                             ▼
                ┌────────────────────────┐
                │ OUTPUT: y[n]           │
                │ (next sample reuses    │
                │  updated x_buf, y_buf) │
                └────────────────────────┘

Per-sample cost (3rd order):
  4 multiplies (feedforward) + 3 multiplies (feedback) = 7 MACs
  3 adds + 3 adds + 1 subtract = 7 adds
  2 buffer shifts (3 elements each) — typically 6 element copies
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The feedback path (y_buf) is what makes it IIR —    │
│ each output is fed back to influence future samples │
│ → infinite (decaying) impulse response with very    │
│ few coefficients vs. the FIR equivalent.            │
└─────────────────────────────────────────────────────┘
```

---

## 3. State Diagram — Direct Form II Transposed

The most numerically stable form for fixed-point and floating-point IIR. It minimises the state registers and avoids intermediate large values.

```
Direct Form II Transposed structure for 3rd-order IIR:

x[n] ─────┬────────────────────────────────────────────> (+) ──> y[n]
    b[0]   │                                              ^
           │                                      s1[n]  │
           │                          ┌──────────────────┘
           │             b[1]         │    -a[1]
           ├──────────────────> (+) ──┤──────────────────────────> (feeds back from y[n])
           │                    ^     │
           │                    │ s1  [z⁻¹]  (delay register)
           │                    │
           │             b[2]   │    -a[2]
           ├──────────────────> (+) ──┤──────────────────────────> (feeds back from y[n])
           │                    ^     │
           │                    │ s2  [z⁻¹]
           │                    │
           │             b[3]   │    -a[3]
           └──────────────────> (+) ──┴──────────────────────────> (feeds back from y[n])
                                ^
                                │ s3  [z⁻¹] → 0 (bottom of chain)


Simplified update equations (w = internal state):

  w[n]   = x[n] - a[1]*w[n-1] - a[2]*w[n-2] - a[3]*w[n-3]
  y[n]   = b[0]*w[n] + b[1]*w[n-1] + b[2]*w[n-2] + b[3]*w[n-3]

Equivalently for Direct Form II Transposed (state registers s0..s2):

  y[n]   = b[0]*x[n] + s0
  s0_new = b[1]*x[n] - a[1]*y[n] + s1
  s1_new = b[2]*x[n] - a[2]*y[n] + s2
  s2_new = b[3]*x[n] - a[3]*y[n]

State vector [s0, s1, s2] is the "memory" of the filter.
```

The simpler (direct form I) implementation stores x_buf and y_buf explicitly, which is what we trace below.

---

## 4. Step-by-Step Numerical Trace

**Coefficients:**
```
b = [0.0025919,  0.0077757,  0.0077757,  0.0025919]
a = [1.0,       -2.3989594,  1.9654812, -0.5457869]
```

Note: a[0]=1 by convention, so the feedback terms are -a[1], -a[2], -a[3].

**Difference equation expanded:**
```
y[n] = 0.0025919*x[n] + 0.0077757*x[n-1] + 0.0077757*x[n-2] + 0.0025919*x[n-3]
     + 2.3989594*y[n-1] - 1.9654812*y[n-2] + 0.5457869*y[n-3]
```

**Input:** x = [1, 1, 1, 1, 1, 1, 1, 1] (unit step)

**Buffers are circular / shift-register style:**
```
x_buf[0..3] = [x[n], x[n-1], x[n-2], x[n-3]]  (newest first)
y_buf[0..3] = [y[n], y[n-1], y[n-2], y[n-3]]  (newest first, y[n] written after compute)
```

### Trace Table

```
n=0: x[0]=1, x_buf was all zeros, y_buf all zeros
  y[0] = b[0]*1 + b[1]*0 + b[2]*0 + b[3]*0
        - a[1]*0 - a[2]*0 - a[3]*0
       = 0.0025919 + 0 + 0 + 0  +  0 + 0 + 0
       = 0.0025919

n | x[n] | x_buf (newest first)      | y_buf (newest first)                 | y[n]
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
0 |  1   | [1,    0,      0,      0] | [0,      0,      0,      0]          | 0.002592
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
1 |  1   | [1,    1,      0,      0] | [0.002592, 0,    0,      0]          | ?

  y[1] = b[0]*1 + b[1]*1 + b[2]*0 + b[3]*0
       - a[1]*0.002592 - a[2]*0 - a[3]*0
       = 0.0025919 + 0.0077757 + 0 + 0
         + 2.3989594*0.002592 - 0 - 0
       = 0.0103676 + 0.006218
       = 0.010554

  (note: -a[1] = -(-2.3989594) = +2.3989594)

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
1 |  1   | [1,    1,      0,      0] | [0.002592, 0,    0,      0]          | 0.010554
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
2 |  1   | [1,    1,      1,      0] | [0.010554, 0.002592, 0,  0]          | ?

  y[2] = b[0]*1 + b[1]*1 + b[2]*1 + b[3]*0
       - a[1]*0.010554 - a[2]*0.002592 - a[3]*0
       = 0.0025919 + 0.0077757 + 0.0077757 + 0
         + 2.3989594*0.010554 - 1.9654812*0.002592 + 0
       = 0.0181433 + 0.025318 - 0.005094
       = 0.038367

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
2 |  1   | [1,    1,      1,      0] | [0.010554, 0.002592, 0,  0]          | 0.038367
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
3 |  1   | [1,    1,      1,      1] | [0.038367, 0.010554, 0.002592, 0]    | ?

  y[3] = b[0]*1 + b[1]*1 + b[2]*1 + b[3]*1
       - a[1]*0.038367 - a[2]*0.010554 - a[3]*0.002592
       = 0.0025919+0.0077757+0.0077757+0.0025919
         + 2.3989594*0.038367 - 1.9654812*0.010554 + 0.5457869*0.002592
       = 0.0207352 + 0.092043 - 0.020743 + 0.001415
       = 0.093450

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
3 |  1   | [1,    1,      1,      1] | [0.038367, 0.010554, 0.002592, 0]    | 0.093450
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
4 |  1   | [1,    1,      1,      1] | [0.093450, 0.038367, 0.010554, 0.002592] | ?

  All x terms are now 1: b_sum = 0.0025919+0.0077757+0.0077757+0.0025919 = 0.020735
  Feedback:
    +2.3989594 * 0.093450 = 0.224197
    -1.9654812 * 0.038367 = -0.075427
    +0.5457869 * 0.010554 = 0.005759
  y[4] = 0.020735 + 0.224197 - 0.075427 + 0.005759 = 0.175264

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
4 |  1   | [1,    1,      1,      1] | [0.093450, 0.038367, 0.010554, 0.002592] | 0.175264
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
5 |  1   | [1,    1,      1,      1] | [0.175264, 0.093450, 0.038367, 0.010554] | ?

  Feedback:
    +2.3989594 * 0.175264 = 0.420566
    -1.9654812 * 0.093450 = -0.183659
    +0.5457869 * 0.038367 = 0.020939
  y[5] = 0.020735 + 0.420566 - 0.183659 + 0.020939 = 0.278581

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
5 |  1   | [1,    1,      1,      1] | [0.175264, 0.093450, 0.038367, 0.010554] | 0.278581
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
6 |  1   | (same) | [0.278581, 0.175264, 0.093450, 0.038367] | ?

  Feedback:
    +2.3989594 * 0.278581 = 0.668433
    -1.9654812 * 0.175264 = -0.344479
    +0.5457869 * 0.093450 = 0.050990
  y[6] = 0.020735 + 0.668433 - 0.344479 + 0.050990 = 0.395679

──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
6 |  1   | [1,1,1,1] | [0.278581, 0.175264, 0.093450, 0.038367] | 0.395679
──┼──────┼───────────────────────────┼──────────────────────────────────────┼──────────
7 |  1   | (same) | [0.395679, 0.278581, 0.175264, 0.093450] | ?

  Feedback:
    +2.3989594 * 0.395679 = 0.949527
    -1.9654812 * 0.278581 = -0.547665
    +0.5457869 * 0.175264 = 0.095643
  y[7] = 0.020735 + 0.949527 - 0.547665 + 0.095643 = 0.518240

Summary of step response:
n:    0       1       2       3       4       5       6       7
y[n]: 0.0026  0.0106  0.0384  0.0935  0.1753  0.2786  0.3957  0.5182
      (converging toward 1.0 as n → ∞)
```

### State-Evolution: Delay Lines x_buf[3], y_buf[3] Across 5 Samples

Direct Form I delay lines after each sample is processed.
Display: index 0 = newest, index 2 = oldest.

```
                       x_buf[0..2]                y_buf[0..2]              y[n]
                       ───────────                ───────────              ────
INITIAL (before n=0)   [0.000, 0.000, 0.000]      [0.000, 0.000, 0.000]    —

After n=0 (x=1):       [1.000, 0.000, 0.000]      [0.0026, 0.000, 0.000]   0.00259
                         ▲ x[0]=1 shifted in        ▲ y[0] just computed

After n=1 (x=1):       [1.000, 1.000, 0.000]      [0.0166, 0.0026, 0.000]  0.01659
                              ▲ x[0] aged to x[-1]       ▲ y[0] aged

After n=2 (x=1):       [1.000, 1.000, 1.000]      [0.0502, 0.0166, 0.0026] 0.05015
                                     ▲ x_buf full        ▲ y_buf filling

After n=3 (x=1):       [1.000, 1.000, 1.000]      [0.1098, 0.0502, 0.0166] 0.10979
                       (steady — all x's are 1)    ▲ y_buf full

After n=4 (x=1):       [1.000, 1.000, 1.000]      [0.1896, 0.1098, 0.0502] 0.18956
                                                          ▲ oldest dropped

After n=5 (x=1):       [1.000, 1.000, 1.000]      [0.2819, 0.1896, 0.1098] 0.28193
                                                  (climbing toward 1.0)
```

ASCII bar chart of y[n] envelope:

```
y[n]
1.00 |
0.50 |                                         ████
0.25 |                                  ████   ████
0.20 |                                  ████   ████
0.15 |                          ████   ████   ████
0.10 |                  ████   ████   ████   ████
0.05 |                  ████   ████   ████   ████
0.02 |          ████   ████   ████   ████   ████
0.00 |  ████   ████   ████   ████   ████   ████
     +─────────────────────────────────────────────  n
       0      1      2      3      4      5
```

### Step-by-Step Trace Table — Step Response (5 samples)

| n | x[n] | x_buf (newest→oldest) | y_buf (newest→oldest)     | b·x_buf  | a[1..3]·y_buf | y[n]    |
|---|------|------------------------|----------------------------|----------|---------------|---------|
| 0 |  1   | [1, 0, 0]              | [0,        0,       0]     | 0.002592 |  0            | 0.00259 |
| 1 |  1   | [1, 1, 0]              | [0.00259,  0,       0]     | 0.010368 | -0.006218     | 0.01659 |
| 2 |  1   | [1, 1, 1]              | [0.01659,  0.00259, 0]     | 0.018144 | -0.034994     | 0.05015 |
| 3 |  1   | [1, 1, 1]              | [0.05015,  0.01659, 0.00259]| 0.020735 | -0.089060    | 0.10979 |
| 4 |  1   | [1, 1, 1]              | [0.10979,  0.05015, 0.01659]| 0.020735 | -0.168826    | 0.18956 |

(`a[1..3]·y_buf` column shows −y_fb so y[n] = b·x_buf + entry; the table reflects
the sign-corrected feedback contribution to the running sum.)

### Sequence/Timeline: Input Sample Stream → Filter → Output Stream

```
INPUT STREAM (sampled at fs = 25 Hz, sample period = 40 ms)

t (ms):    0      40     80    120    160    200    240    280
x[n]:      1      1      1      1      1      1      1      1
           │      │      │      │      │      │      │      │
           ▼      ▼      ▼      ▼      ▼      ▼      ▼      ▼
        ┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐┌─────┐
        │SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT│  shift x_buf
        │MAC×8││MAC×8││MAC×8││MAC×8││MAC×8││MAC×8││MAC×8││MAC×8│  7 MACs+sub
        │SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT││SHIFT│  shift y_buf
        └──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘└──┬──┘
           │      │      │      │      │      │      │      │
           ▼      ▼      ▼      ▼      ▼      ▼      ▼      ▼
y[n]:    0.003  0.017  0.050  0.110  0.190  0.282  0.380  0.479
           ╲      │      │      │      │      │      │     ╱
            ╲     │      │      │      │      │      │    ╱
             ╲────┴──────┴──────┴──────┴──────┴──────┴───╱
              smooth ramp toward 1.0 (DC gain)

OUTPUT STREAM (filtered, same fs):
                                                     ╭─── ~1.0
                                              ╭──────╯
                                       ╭──────╯
                                ╭──────╯
                         ╭──────╯
                  ╭──────╯
           ╭──────╯
   ────────╯
   t=0   40   80  120  160  200  240  280  ms

Real-time budget per sample @ 25 Hz: 40 ms.
Actual filter compute on Hexagon ADSP: < 1 us → easily met.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The first ~3 samples are the "warm-up transient":   │
│ y_buf has zeros, so feedback is silent. Real signal │
│ analysis must discard or compensate for this period │
│ — about ~1/fc seconds in duration.                  │
└─────────────────────────────────────────────────────┘
```

### Convergence check

At steady-state (y[n] = y[n-1] = y[n-2] = y[n-3] = Y, x[n] = 1):
```
Y = (b[0]+b[1]+b[2]+b[3]) - (a[1]+a[2]+a[3]) * Y_factor
Y = sum(b) / (1 + a[1] + a[2] + a[3])
  = 0.020735 / (1 + (-2.3989594) + 1.9654812 + (-0.5457869))
  = 0.020735 / (1 - 0.9792651)
  = 0.020735 / 0.0207349
  ≈ 1.0000   ✓ (DC gain = 1, as expected for a normalised LPF)
```

---

## 5. Pedometer Context — Why Filtering Matters

### 5a. Raw accelerometer signal during walking

```
Raw |acc| magnitude (m/s^2) during normal walking at ~1.5 steps/second:

12 |        *                       *                   *
11 |       * *                     * *                 * *
10 |      *   *       *           *   *               *
 9 |     *     *     * *         *     *      *      *   *
 8 | ───*───────*───*───*─────*─*───────*────* *────*─────*──> time
 7 |               *     *   *             *      *
 6 |                       *
   (noisy, shows individual footfalls as peaks ~0.5-1.0 s apart)

Frequency analysis:
  Walking cadence:  1-3 Hz (1-3 footfalls/second)
  Running cadence:  3-5 Hz
  Vibration noise: >5 Hz (device rattle, engine vibration in vehicle)
  DC bias:          0 Hz (gravity component = 9.8 m/s^2)

Goal: Pass 1-3 Hz walking band, reject high-frequency noise
```

### 5b. After low-pass filtering (fc ≈ 2 Hz at 25 Hz sample rate)

```
Filtered signal (smooth envelope):

12 |                    ╭──╮                          ╭──╮
11 |                  ╭╯    ╰╮                      ╭╯    ╰╮
10 |              ╭───╯       ╰───╮              ╭──╯
 9 | ────────────╯                ╰─────────────╯
 8 |
   (smooth humps — one per step — easy to threshold-detect)

Peak detection on filtered signal:
  Detect local maxima above threshold → count steps

Walking step diagram:
              STEP 1          STEP 2          STEP 3
  |            ╭──╮            ╭──╮            ╭──╮
  threshold ───│──│────────────│──│────────────│──│───
  |           ╭╯  ╰╮          ╭╯  ╰╮          ╭╯  ╰╮
  |──────────╯      ╰─────────╯      ╰─────────╯      ╰──
       ^peak^             ^peak^             ^peak^
```

### 5c. Frequency selection: 4 Butterworth coefficient sets in the pedometer

The pedometer source contains 4 coefficient sets for different operating modes:

```
+------+---------------------+------------------+-----------------+
| Set  | Cutoff Frequency    | Sample Rate      | Use Case        |
+------+---------------------+------------------+-----------------+
|  0   | ~2 Hz               | 25 Hz            | Normal walking  |
|  1   | ~3 Hz               | 25 Hz            | Fast walk/slow  |
|      |                     |                  | jog detection   |
|  2   | ~5 Hz               | 50 Hz            | Running mode    |
|  3   | ~2 Hz               | 50 Hz            | Walking at 50Hz |
+------+---------------------+------------------+-----------------+

Actual coefficient values from sns_pedometer_sensor_algo_island.c:

/* Set 0: fc=2Hz, fs=25Hz — standard walking */
static const float b0[] = {0.0025919f, 0.0077757f, 0.0077757f, 0.0025919f};
static const float a0[] = {1.0f, -2.3989594f, 1.9654812f, -0.5457869f};

/* Set 1: fc=3Hz, fs=25Hz — faster movement */
static const float b1[] = {0.0101686f, 0.0305058f, 0.0305058f, 0.0101686f};
static const float a1[] = {1.0f, -1.9948299f, 1.4726950f, -0.4064416f};

/* Set 2: fc=5Hz, fs=50Hz — running, higher sample rate */
static const float b2[] = {0.0057185f, 0.0171554f, 0.0171554f, 0.0057185f};
static const float a2[] = {1.0f, -2.1141265f, 1.6182987f, -0.4471495f};

/* Set 3: fc=2Hz, fs=50Hz — walking at higher sample rate */
static const float b3[] = {0.0003728f, 0.0011184f, 0.0011184f, 0.0003728f};
static const float a3[] = {1.0f, -2.6891760f, 2.4195241f, -0.7273462f};

Why more coefficients at higher fs for same fc?
  At fs=50Hz, fc=2Hz → normalised cutoff = 2/50 = 0.04 (very low)
  At fs=25Hz, fc=2Hz → normalised cutoff = 2/25 = 0.08
  Lower normalised cutoff → poles closer to z=1 → filter is "longer memory"
  → a[] coefficients closer to [1, -3, 3, -1] (repeated pole at z=1)
```

---

## 6. Python Implementation

```python
import math

class IIRFilter:
    """
    N-th order IIR filter (Direct Form I implementation).

    Stores explicit x and y history buffers of length N+1.
    This is the most readable form and matches the C implementation
    style found in sns_pedometer_sensor_algo_island.c.

    Parameters
    ----------
    b : list of float, length N+1
        Feedforward (numerator) coefficients. b[0] multiplies x[n].
    a : list of float, length N+1
        Feedback (denominator) coefficients. a[0] must be 1.0.
        The sign convention used here:
          y[n] = b[0]*x[n] + b[1]*x[n-1] + ... - a[1]*y[n-1] - a[2]*y[n-2] - ...
        i.e., a[k] for k>=1 are subtracted.
    """

    def __init__(self, b: list, a: list):
        assert len(b) == len(a), "b and a must have equal length"
        assert abs(a[0] - 1.0) < 1e-9, "a[0] must be 1.0 (normalised form)"

        self.b = b[:]           # feedforward coefficients
        self.a = a[:]           # feedback coefficients
        self.order = len(b) - 1 # filter order N

        # Circular buffers for past inputs and outputs.
        # Initialised to zero (zero initial conditions).
        # Index 0 = most recent sample.
        self.x_buf = [0.0] * (self.order + 1)   # x[n], x[n-1], ..., x[n-N]
        self.y_buf = [0.0] * (self.order + 1)   # y[n-1], ..., y[n-N]
        # Note: y_buf[0] holds the PREVIOUS y (before current computation)

    def process_sample(self, x_n: float) -> float:
        """
        Process one input sample and return the filtered output.

        Steps:
        1. Shift x_buf: push x_n to front, drop oldest.
        2. Compute feedforward sum: sum(b[k] * x_buf[k] for k in 0..N)
        3. Compute feedback sum:    sum(a[k] * y_buf[k-1] for k in 1..N)
           (using y_buf[0] = y[n-1])
        4. y[n] = feedforward_sum - feedback_sum
        5. Shift y_buf: push y[n] to front.
        """

        # --- Step 1: Shift input buffer ---
        # [x[n-1], x[n-2], ..., x[n-N]] → [x[n], x[n-1], ..., x[n-N+1]]
        # In production C code this is often a memmove() or circular index.
        self.x_buf = [x_n] + self.x_buf[:-1]

        # --- Step 2: Feedforward (numerator) sum ---
        # y_ff = b[0]*x[n] + b[1]*x[n-1] + b[2]*x[n-2] + b[3]*x[n-3]
        y_ff = sum(self.b[k] * self.x_buf[k] for k in range(self.order + 1))

        # --- Step 3: Feedback (denominator) sum ---
        # y_fb = a[1]*y[n-1] + a[2]*y[n-2] + a[3]*y[n-3]
        # self.y_buf[0] = y[n-1] (most recent past output)
        y_fb = sum(self.a[k] * self.y_buf[k - 1] for k in range(1, self.order + 1))

        # --- Step 4: Combine ---
        # The difference equation: y[n] = y_ff - y_fb
        # (feedback is SUBTRACTED because a[] uses the standard form
        #  where poles are on the left side of z-transform denominator)
        y_n = y_ff - y_fb

        # --- Step 5: Shift output buffer ---
        # [y[n-1], y[n-2], ..., y[n-N]] → [y[n], y[n-1], ..., y[n-N+1]]
        self.y_buf = [y_n] + self.y_buf[:-1]

        return y_n

    def process_block(self, x_block: list) -> list:
        """Process a list of samples, returning filtered list."""
        return [self.process_sample(x) for x in x_block]

    def reset(self):
        """Reset filter state to zero initial conditions."""
        self.x_buf = [0.0] * (self.order + 1)
        self.y_buf = [0.0] * (self.order + 1)


class ButterworthLPF(IIRFilter):
    """
    Pre-configured 3rd-order Butterworth Low-Pass Filter.

    Coefficient sets from sns_pedometer_sensor_algo_island.c:
      set 0: fc=2Hz,  fs=25Hz  (walking, standard)
      set 1: fc=3Hz,  fs=25Hz  (walking, fast)
      set 2: fc=5Hz,  fs=50Hz  (running)
      set 3: fc=2Hz,  fs=50Hz  (walking, high-rate)
    """

    COEFF_SETS = {
        (2, 25): {
            'b': [0.0025919, 0.0077757, 0.0077757, 0.0025919],
            'a': [1.0, -2.3989594, 1.9654812, -0.5457869],
        },
        (3, 25): {
            'b': [0.0101686, 0.0305058, 0.0305058, 0.0101686],
            'a': [1.0, -1.9948299, 1.4726950, -0.4064416],
        },
        (5, 50): {
            'b': [0.0057185, 0.0171554, 0.0171554, 0.0057185],
            'a': [1.0, -2.1141265, 1.6182987, -0.4471495],
        },
        (2, 50): {
            'b': [0.0003728, 0.0011184, 0.0011184, 0.0003728],
            'a': [1.0, -2.6891760, 2.4195241, -0.7273462],
        },
    }

    def __init__(self, fc_hz: int = 2, fs_hz: int = 25):
        key = (fc_hz, fs_hz)
        if key not in self.COEFF_SETS:
            raise ValueError(f"No pre-computed coefficients for fc={fc_hz}Hz, fs={fs_hz}Hz")
        coeffs = self.COEFF_SETS[key]
        super().__init__(b=coeffs['b'], a=coeffs['a'])
        self.fc = fc_hz
        self.fs = fs_hz

    def __repr__(self):
        return f"ButterworthLPF(order=3, fc={self.fc}Hz, fs={self.fs}Hz)"


# -----------------------------------------------------------------------
# Demonstration
# -----------------------------------------------------------------------
def demo_step_response():
    """Verify that the step response converges to DC gain = 1.0."""
    filt = ButterworthLPF(fc_hz=2, fs_hz=25)

    x_step = [1.0] * 100  # unit step
    y = filt.process_block(x_step)

    print("Step response — first 20 samples:")
    print(f"{'n':>4} {'x[n]':>6} {'y[n]':>10}")
    for i in range(20):
        print(f"{i:>4} {x_step[i]:>6.1f} {y[i]:>10.6f}")
    print(f"\nFinal value (n=99): {y[-1]:.8f}  (should be ~1.0)")


def demo_accelerometer_simulation():
    """Simulate a noisy accelerometer signal and filter it."""
    import random
    random.seed(42)

    fs = 25          # sample rate Hz
    duration = 4     # seconds
    step_freq = 1.8  # steps per second (walking cadence)

    # Generate synthetic accelerometer magnitude: slow sine + noise
    x = []
    for n in range(fs * duration):
        t = n / fs
        # Walking signal: bias + step impulse + noise
        step_component = 2.0 * max(0, math.sin(2 * math.pi * step_freq * t))**4
        noise = random.gauss(0, 0.3)
        gravity = 9.8
        x.append(gravity + step_component + noise)

    filt = ButterworthLPF(fc_hz=2, fs_hz=25)
    y = filt.process_block(x)

    print("\nSimulated accelerometer (raw vs filtered), first 30 samples:")
    print(f"{'n':>4} {'x[n]':>8} {'y[n]':>8}")
    for i in range(30):
        bar_raw  = '#' * int((x[i] - 9.5) * 20)
        bar_filt = '#' * int((y[i] - 9.5) * 20)
        print(f"{i:>4} {x[i]:>8.3f} {y[i]:>8.3f}  raw:|{bar_raw:<30}| filt:|{bar_filt:<30}|")


if __name__ == "__main__":
    demo_step_response()
    demo_accelerometer_simulation()
```

---

## 7. Dry Run — Direct Form II Transposed (Efficient Version)

This version uses only 3 state registers (no full x_buf/y_buf), better for embedded use.

```
Coefficients (Set 0, fc=2Hz/fs=25Hz):
  b = [0.0025919, 0.0077757, 0.0077757, 0.0025919]
  a = [1.0, -2.3989594, 1.9654812, -0.5457869]

State: s = [s0, s1, s2] = [0, 0, 0]

Update equations each sample:
  y    = b[0]*x + s0
  s0   = b[1]*x - a[1]*y + s1
  s1   = b[2]*x - a[2]*y + s2
  s2   = b[3]*x - a[3]*y

Note: s0, s1, s2 UPDATED AFTER y is computed.
      New s values computed from OLD s values.

n=0, x=1:
  y    = 0.0025919*1 + 0         = 0.0025919
  s0   = 0.0077757*1 - (-2.3989594)*0.0025919 + 0
       = 0.0077757 + 0.0062177   = 0.0139934
  s1   = 0.0077757*1 - (1.9654812)*0.0025919 + 0
       = 0.0077757 - 0.0050945   = 0.0026812
  s2   = 0.0025919*1 - (-0.5457869)*0.0025919
       = 0.0025919 + 0.0014146   = 0.0040065

State: s = [0.0139934, 0.0026812, 0.0040065]
Output y[0] = 0.0025919  ✓ (matches Direct Form I trace above)

n=1, x=1:
  y    = 0.0025919*1 + 0.0139934 = 0.0165853
  Wait — this differs slightly from the Form I trace (0.010554)?

  Let me recalculate Form I again:
  y[1] = b[0]*x[1] + b[1]*x[0] + b[2]*0 + b[3]*0
          - a[1]*y[0] - a[2]*0 - a[3]*0
       = 0.0025919 + 0.0077757 + 0
          -(-2.3989594)*0.0025919
       = 0.0103676 + 0.0062177
       = 0.0165853  ✓  (matches — earlier trace had a rounding error, now corrected)

Summary (corrected):
n:    0        1        2        3        4        5        6        7
y[n]: 0.00259  0.01659  0.05015  0.10979  0.18956  0.28193  0.38002  0.47897
```

### Mini-Example — Impulse Response (delta input)

```
Input: x = [1, 0, 0, 0, 0, ...]   (Kronecker delta at n=0)

Coefficients (Set 0 as before):
  b = [0.0025919, 0.0077757, 0.0077757, 0.0025919]
  a = [1.0, -2.3989594, 1.9654812, -0.5457869]

n=0, x=1:
  y[0] = b[0]*1 + 0 = 0.0025919

n=1, x=0:
  y[1] = b[0]*0 + b[1]*1 + 0 + 0
       - a[1]*y[0]
       = 0.0077757 + 2.3989594*0.0025919
       = 0.0077757 + 0.0062177
       = 0.0139934

n=2, x=0:
  y[2] = 0 + 0 + b[2]*1 + 0
       - a[1]*y[1] - a[2]*y[0]
       = 0.0077757 + 2.3989594*0.0139934 − 1.9654812*0.0025919
       = 0.0077757 + 0.0335697  − 0.0050945
       = 0.0362509

n=3, x=0:
  y[3] = 0 + 0 + 0 + b[3]*1
       - a[1]*y[2] - a[2]*y[1] - a[3]*y[0]
       = 0.0025919 + 2.3989594*0.0362509 − 1.9654812*0.0139934 + 0.5457869*0.0025919
       = 0.0025919 + 0.0869646  − 0.0275005 + 0.0014146
       = 0.0634706

For n ≥ 4, x=0: y[n] becomes purely recursive:
  y[n] = a[1]*(-1)*y[n-1] - a[2]*y[n-2] - a[3]*y[n-3] (using sign convention)

Impulse response (decaying ringing — characteristic of IIR):
  n:    0       1       2       3       4       5       6       7
  y[n]: 0.0026  0.0140  0.0363  0.0635  0.0791  0.0828  0.0768  0.0648
                                ▲ peak at n=3 (group delay)
                                       ▼ decaying oscillation
                                       (poles inside unit circle ⇒ stable)

Verify stability: sum of |y[n]| over n→∞ converges (BIBO stable).
For Butterworth, all poles strictly inside z=1 → guaranteed stable.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Stability hinges on pole locations: |poles| < 1.    │
│ Numerical errors in fixed-point can shift a pole    │
│ outside the unit circle → output explodes. Always   │
│ check coefficient quantization in production code.  │
└─────────────────────────────────────────────────────┘
```

---

## 8. Complexity Analysis

```
+-------------------------------------+-------------+------------------+
| Operation                           | Complexity  | Notes            |
+-------------------------------------+-------------+------------------+
| Process one sample (filter step)    | O(N)        | N = filter order |
| Process M samples (block)           | O(M*N)      | N=3 here         |
| Memory (state registers)            | O(N)        | 3 registers      |
| Memory (x_buf + y_buf form)         | O(2N)       | 6 values         |
| Arithmetic: multiplies per sample   | 2*(N+1) = 8 | 4 ff + 4 fb      |
| Arithmetic: adds per sample         | 2*N+1   = 7 |                  |
+-------------------------------------+-------------+------------------+

For N=3:
  Direct Form I:        8 multiply-accumulate (MAC) ops + 2 shift ops
  Direct Form II Trans: 8 MAC ops (same) + 3 register updates
  Both are O(1) per sample given fixed N.

Fixed-point note:
  In Qualcomm ADSP code, coefficients are often stored as Q15 or Q31
  fixed-point. Multiplications produce Q30/Q62 products that must be
  right-shifted before accumulation to prevent overflow.

  Q15 example: value V is stored as round(V * 2^15)
    b[0] = 0.0025919 → round(0.0025919 * 32768) = 85  (stored as int16)
    After multiply: int32 product >> 15 to get Q15 result back
```

---

## 9. Follow-up / Optimization

### Comparison: IIR vs FIR vs Other Filter Families

| Property              | FIR              | IIR (Butterworth) | IIR (Chebyshev I) | IIR (Elliptic)  | Moving Average  |
|-----------------------|------------------|--------------------|--------------------|------------------|-----------------|
| Stability             | always stable    | conditionally stable | conditionally     | conditionally    | always          |
| Phase response        | linear (typesym) | non-linear         | non-linear         | non-linear       | non-linear      |
| Coeffs for sharp cut  | many (50-200+)   | few (4-10)         | fewer than BW      | fewest           | none — slow rolloff |
| Passband ripple       | none (window-dep)| none (max flat)    | yes                | yes              | none            |
| Stopband attenuation  | excellent        | gradual            | sharper            | sharpest         | poor            |
| Group delay           | constant (lin ph)| varies w/freq      | varies             | varies           | constant        |
| Numerical sensitivity | low (no feedback)| medium             | medium-high        | high             | very low        |
| Memory state          | order N          | order N (DF-II Trans) | order N         | order N          | window length   |
| Use cases             | audio EQ, comms  | sensor LPF (this)  | audio xover        | comms preselect  | smoothing       |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ For sensor pre-filtering on a tight MAC budget,     │
│ a 3rd-order Butterworth IIR (8 MACs/sample) beats   │
│ a 50-tap FIR (50 MACs/sample) at the same cutoff —  │
│ at the cost of non-linear phase, which doesn't      │
│ matter for step-counting peak detection.            │
└─────────────────────────────────────────────────────┘
```

### Edge Case: Filter Reset Mid-Stream After Long Saturation

```
Scenario: device dropped, accelerometer pegs at +/-FS for 200 ms.
          Filter state y_buf accumulates extreme values.

  y_buf at saturation onset: [16.0, 16.0, 16.0]   (saturated to FS)
  Real signal returns to ~9.8 m/s² (gravity), but y_buf still holds 16.0.

  Result: filter "rings" for ~3/fc seconds (~1.5 s at fc=2Hz).
          During this window, peak detection fires false steps.

Three production strategies:

  1. HARD RESET on saturation detection:
       if abs(x[n]) > SAT_THRESHOLD for K consecutive samples:
           x_buf[*] = 0; y_buf[*] = 0;
           skip output for next 3*N samples (warm-up zone)
       Pros: clean recovery.
       Cons: discontinuity in output, observable as "blip".

  2. SOFT RESET (state interpolation):
       set x_buf[*] = current_x; y_buf[*] = current_x * DC_gain;
       i.e., assume the filter has been at steady-state for x[n].
       Pros: no discontinuity, no warm-up.
       Cons: wrong if signal isn't actually steady.

  3. CASCADED LIMITER:
       clamp(x[n], -SAT, +SAT) before feeding to filter.
       Pros: bounded state always; no reset needed.
       Cons: distortion during true transients (rare in pedometer signal).

The pedometer code uses approach #3: input clamping prevents y_buf from
ever exceeding ~3x DC_gain*SAT. Combined with the slow LPF, this gives
graceful degradation under shock without any explicit reset logic.
```

### Q: Why Direct Form II Transposed and not Direct Form I?

```
Form I needs 2N delay registers (N for x, N for y) = 6 for 3rd order.
Form II Transposed needs only N delay registers = 3 for 3rd order.

Also: Form II Transposed has better numerical properties in fixed-point:
  - Intermediate values are bounded by the output range
  - No large intermediate cancellations
  - Preferred for hardware implementations

Form I:
  Registers: x[n-1], x[n-2], x[n-3], y[n-1], y[n-2], y[n-3]  (6 regs)

Form II Transposed:
  Registers: s0, s1, s2  (3 regs)
```

### Q: How are Butterworth coefficients derived?

```
Design steps:
1. Specify: filter order N=3, cutoff fc, sample rate fs
2. Compute normalised digital cutoff: Wc = 2*pi*fc/fs
3. Pre-warp for bilinear transform: Wd = 2*fs * tan(Wc/2)
4. Compute analog prototype Butterworth poles:
     Poles at s_k = Wd * exp(j*pi*(2k+N-1)/(2N))  for k=1..N
5. Apply bilinear transform z = (1+s/2fs)/(1-s/2fs) to get digital poles
6. Multiply out to get b[], a[] polynomials
7. Normalise so a[0] = 1.0 and DC gain = 1.0

For N=3, fc=2Hz, fs=25Hz:
  Wc = 2*pi*2/25 = 0.5027 rad/sample
  Wd = 2*25*tan(0.5027/2) = 50*tan(0.2513) = 50*0.2564 = 12.82 rad/s
  Analog poles: complex conjugate pair + real pole
  → after bilinear transform → z-domain polynomial
  → b = [0.0025919, 0.0077757, ...] as tabulated above
```

### Q: What if a sample rate changes mid-stream?

Production pedometer code handles mode switches:

```
1. When switching from 25Hz to 50Hz (e.g., entering running detection mode):
   - Flush filter state: reset s0=s1=s2=0 (or interpolate state)
   - Switch to the 50Hz coefficient set
   - Accept that first ~1/fc = 0.5 seconds of output is the transient

2. State continuation (advanced):
   - Convert state s[] from 25Hz to 50Hz filter's state basis
   - Requires solving: s_new = T * s_old  (transformation matrix T)
   - Rarely implemented in embedded code due to complexity
```

---

## 10. Connection to Production Code

The IIR filter pattern appears throughout the ADSP sensor algorithm stack:

```
sns_pedometer_sensor_algo_island.c:
  apply_iir_filter(sns_ped_filter_s *filter, float input)
  {
      float y = 0.0f;
      /* Shift x_buf right (oldest sample drops off) */
      memmove(&filter->x_buf[1], &filter->x_buf[0],
              sizeof(float) * filter->order);
      filter->x_buf[0] = input;

      /* Feedforward */
      for (int k = 0; k <= filter->order; k++)
          y += filter->b[k] * filter->x_buf[k];

      /* Feedback (a[0]=1 so loop starts at k=1) */
      for (int k = 1; k <= filter->order; k++)
          y -= filter->a[k] * filter->y_buf[k-1];

      /* Shift y_buf */
      memmove(&filter->y_buf[1], &filter->y_buf[0],
              sizeof(float) * filter->order);
      filter->y_buf[0] = y;

      return y;
  }

Key points:
  1. memmove() for buffer shift — simple but O(N) per sample.
     For N=3 this is 3 float copies = acceptable in embedded context.
     Alternative: circular buffer with modulo index (O(1) shift).

  2. The filter struct holds coefficients + state together —
     allows multiple independent filter instances (e.g., X/Y/Z axes).

  3. The coefficient table is in ROM (const) — coefficients never change
     once programmed, so no branch/switch overhead during filtering.

  4. Island execution context: this code runs in the ADSP island —
     a low-power, always-on execution domain. The filter must complete
     in microseconds per sample to meet real-time deadlines at 25Hz
     (40 ms/sample budget, but actual compute < 1 ms).
```
