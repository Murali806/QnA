# Q52: FFT Radix-2 In-Place (Cooley-Tukey DIT)

**Difficulty:** Hard
**Topic:** FFT, Cooley-Tukey radix-2, bit-reversal permutation, twiddle factors, Q15 fixed-point
**Source:** `performance/dspperfapp/src/android/fft.c`; ARM CMSIS-DSP `arm_cfft_radix2_q15.c`; pre-FFT windowing discussed in `14_circular_buffer_hamming_window_qna.md`

---

## 1. Problem Statement

The Fast Fourier Transform (FFT) is the cornerstone of digital signal processing on the ADSP. It converts a time-domain signal of N samples into its frequency-domain representation in O(N log N) operations rather than the O(N²) of the naive DFT.

**Tasks:**

1. Implement an 8-point complex FFT (radix-2 DIT Cooley-Tukey) in-place:
   - `bit_reverse_permutation(data, N)` — show the 3-bit reversal table for N=8
   - `fft_inplace(complex_t* data, N)` — 3 stages × 4 butterflies each
   - Twiddle factor table `W[k] = {cos(-2πk/N), sin(-2πk/N)}` for k=0..3
2. Trace the full 8-point FFT on input `[1,1,1,1,0,0,0,0]` (rectangular window):
   - Show all 3 stages with butterfly diagrams
   - Verify the output matches the expected DFT result
3. Explain bit-reversal: why input indices must be bit-reversed before in-place computation
4. Q15 fixed-point version: the scaling scheme used to avoid overflow at each stage
5. Complexity comparison: O(N²) naive DFT vs. O(N log N) FFT for N=1024

**Constraints:**

- Input: array of N=8 complex numbers stored as interleaved real/imag pairs.
- Twiddle factors precomputed from `W[k] = cos(-2πk/N) + j·sin(-2πk/N)`.
- In-place: no second array; original array is overwritten.
- Q15 version: each element is a signed 16-bit integer representing values in [-1, +1).

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│            RADIX-2 DIT-FFT  (Cooley-Tukey) — N points           │
└─────────────────────────────────────────────────────────────────┘

   x[0..N-1]  (time domain, complex)
        │
        ▼
   ┌───────────────────────────┐
   │ 1. Bit-reversal           │   reorder so even/odd recurrences
   │    permutation            │   end up adjacent (in-place swaps)
   └─────────────┬─────────────┘
                 │
                 ▼
   ┌───────────────────────────┐
   │ 2. log2(N) butterfly      │
   │    stages                 │
   │                           │
   │   stage 1  stride=2       │
   │   stage 2  stride=4       │
   │   stage 3  stride=8       │
   │   ...                     │   each stage: N/2 butterflies
   │   stage k  stride=2^k     │   one complex mul + 2 adds each
   └─────────────┬─────────────┘
                 │
                 ▼
            X[0..N-1]   (frequency domain)

   Twiddle table W[0..N/2-1] precomputed once (ROM/cache).
   In-place: same buffer, no extra O(N) workspace.
```

### 2a. DFT definition (the slow way)

The N-point Discrete Fourier Transform computes:

```
X[k] = sum_{n=0}^{N-1}  x[n] * e^(-j*2*pi*k*n/N)   for k = 0, 1, ..., N-1
```

Each output bin X[k] requires N complex multiplications and N-1 complex additions.
Total cost: N² complex multiplications = O(N²).

For N=1024: 1,048,576 complex multiplications.

### 2b. Cooley-Tukey divide-and-conquer

The key observation: split the N-point DFT into two N/2-point DFTs operating on
the even-indexed and odd-indexed input samples:

```
X[k] = DFT_even[k] + W_N^k * DFT_odd[k]         for k = 0 .. N/2-1
X[k + N/2] = DFT_even[k] - W_N^k * DFT_odd[k]   for k = 0 .. N/2-1

where W_N^k = e^(-j*2*pi*k/N)  (twiddle factor)
```

This is the butterfly operation:
```
A' = A + W * B
B' = A - W * B
```
Two outputs from two inputs, one complex multiply, two complex adds.

Applying this recursively:
  N-point → 2 × (N/2)-point → 4 × (N/4)-point → ... → N × 1-point

Number of stages: log2(N).
Butterflies per stage: N/2.
Total butterflies: (N/2) * log2(N) = O(N log N).

For N=1024: 512 * 10 = 5,120 butterflies vs. 1,048,576 DFT multiplications.

### 2c. Decimation-In-Time (DIT) vs. Decimation-In-Frequency (DIF)

```
DIT (Cooley-Tukey): input is bit-reversed, output is in natural order.
  - Bit-reverse the input FIRST, then run butterfly stages.

DIF (Gentleman-Sande): input is in natural order, output is bit-reversed.
  - Run butterfly stages first, then bit-reverse the output.

This file covers DIT only (used by CMSIS-DSP arm_cfft_radix2_q15.c).
```

---

## 3. Visual Walkthrough

### 3.0 Signal-flow graph for N=8 DIT-FFT

```
8-point radix-2 DIT-FFT (3 stages, 4 butterflies per stage):

  bit-reversed
  inputs               Stage 1            Stage 2           Stage 3        X[k]
  (time)               stride=2           stride=4          stride=8     (freq)

  x[0]──┐            ┌──◯──+──┬─────┐  ┌──◯──+──┬─────┐  ┌──◯──+──┬───▶ X[0]
        ├─W[0]──┐    │  ╲╱   │     │  │  ╲╱   │     │  │  ╲╱   │
  x[4]──┤       ╲────┤  ╱╲   ▼     │  │  ╱╲   ▼     │  │  ╱╲   ▼
        │       │ W[0]│        −   │  │        −    │  │        −  ────▶ X[4]
        │       │    └──◯──┬───────┘  └──◯──┬──────┘  └──◯──┬─────
        │      −                    W[2]                W[2]
  x[2]──┐                  │     ┌─W[2]─┘                W[1]
        ├─W[0]──┐  ┌──◯──+─┘     │                       W[3]
  x[6]──┤       ╲──┤  ╲╱
        │       │  │  ╱╲
        │       │  └──◯──−─┘
        │      −
  x[1]──┐                                                            ──▶ X[1]
  x[5]──┤  ... (mirror copy of upper half)
  x[3]──┐                                                            ──▶ ...
  x[7]──┘                                                            ──▶ X[7]

Each butterfly:        A ──┬──────────▶  A' = A + W·B
                           │  W·B
                       B ──┴──×W──(±)─▶  B' = A − W·B

  Total ops:  N/2 · log2(N) butterflies = 4·3 = 12 butterflies for N=8.
```

### 3.0b Twiddle factor unit circle (N=8)

```
       Im
        ▲
  W[6]  │  W[7]                W[k] = e^(-j 2πk/N) on the unit circle.
    ●   │   ●                  For N=8 the 8 roots are at angles
        │     ╲                k · 2π/8 = k · 45° (clockwise because
   W[4] │      ●  W[0]=1+0j    of the negative sign convention).
    ●───┼─────────●─────▶ Re   We only store W[0..3]:
        │      ●                  W[k+4] = -W[k]   (saves half table)
   W[5] │     ╱   W[1]
    ●   │  ●
   W[2]=−j (●)    Symmetry shortcut:  W[N-k] = conj(W[k])

   k     W[k]                           Notes
   ───────────────────────────────────────────────────────────────
    0    1.0000 + j 0.0000              trivial mult
    1    0.7071 − j 0.7071              45° clockwise
    2    0.0000 − j 1.0000              −j  (free swap re↔im)
    3   −0.7071 − j 0.7071              135° clockwise
    4   −1.0000 + j 0.0000   = −W[0]
    5   −0.7071 + j 0.7071   = −W[1]
    6    0.0000 + j 1.0000   = −W[2]
    7    0.7071 + j 0.7071   = −W[3]
```

### 3.0c Bit-reversal permutation table (N=8, 3-bit)

```
┌─────┬──────┬──────────┬───────┬──────────────┐
│  i  │ bin  │ reversed │ rev(i)│ action        │
├─────┼──────┼──────────┼───────┼──────────────┤
│  0  │ 000  │   000    │   0   │ stay          │
│  1  │ 001  │   100    │   4   │ swap(1,4) ◀  │
│  2  │ 010  │   010    │   2   │ stay          │
│  3  │ 011  │   110    │   6   │ swap(3,6) ◀  │
│  4  │ 100  │   001    │   1   │ already done │
│  5  │ 101  │   101    │   5   │ stay          │
│  6  │ 110  │   011    │   3   │ already done │
│  7  │ 111  │   111    │   7   │ stay          │
└─────┴──────┴──────────┴───────┴──────────────┘
Rule: only swap when rev(i) > i (avoids double-swap).
Net swaps for N=8: 2.   For general N: roughly N/2 − sqrt(N).
```

### 3.0d Stage-by-stage butterfly timeline (N=8, x = [1,1,1,1,0,0,0,0])

```
TIME ──────────────────────────────────────────────────────────────────▶

  Bit-rev    Stage 1 (4 BFs)   Stage 2 (4 BFs)   Stage 3 (4 BFs)
  permute    stride=2,W[0]     stride=4,W[0,2]   stride=8,W[0,1,2,3]
     │              │                │                  │
     ▼              ▼                ▼                  ▼
[1,1,1,1,    [1,0,1,0,         [1,1,1,1,         [2,1−j,0,1+j,    [4,
 0,0,0,0]    1,0,1,0]           1,1,1,1]          2,1−j,0,1+j]     1−2.41j,
                                                                    0,
                                                                    1−0.41j,
                                                                    0,
                                                                    1+0.41j,
                                                                    0,
                                                                    1+2.41j]

Per stage cost: N/2 = 4 complex butterflies, ~ 4 muls + 8 adds.
Stage 1 multiplies are all by W[0]=1 (free); real cost starts at stage 2.

Trellis view (data evolution for each position):
  pos 0:  1 ─→ 1 ─→ 2 ─→ 4
  pos 4:  1 ─→ 1 ─→ 2 ─→ 0     (DC half: A+B and A−B at top stage)
  pos 1:  0 ─→ 1 ─→ 1−j ─→ 1−2.414j
  pos 7:  0 ─→ 1 ─→ 1+j ─→ 1+2.414j   (conjugate symmetric)
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ The FFT is the DFT factorised as log2(N) layers of size-2   │
│ DFTs. Each stage halves the work compared to "do them all"  │
│ — that's the source of the O(N log N) win.                  │
└─────────────────────────────────────────────────────────────┘
```

### 3.1 Bit-reversal permutation for N=8 (3-bit indices)

For in-place DIT-FFT, the input must be reordered so that index i moves to bit_reverse(i).
With N=8, each index is a 3-bit number; reversing its bits gives the new position.

```
Original index  Binary  Reversed  New index    Move?
      0          000      000        0          stay
      1          001      100        4          swap(1,4)
      2          010      010        2          stay
      3          011      110        6          swap(3,6)
      4          100      001        1          (already swapped)
      5          101      101        5          stay
      6          110      011        3          (already swapped)
      7          111      111        7          stay

Only swap pairs where i < bit_reverse(i) to avoid swapping twice:
  swap(data[1], data[4])
  swap(data[3], data[6])
```

After bit-reversal, element at position i holds x[bit_reverse(i)]:
```
Position: 0  1  2  3  4  5  6  7
Original: x0 x1 x2 x3 x4 x5 x6 x7
After BR: x0 x4 x2 x6 x1 x5 x3 x7
```

Why? The recursive split separates even (x0,x2,x4,x6) and odd (x1,x3,x5,x7) indices.
Within the even group, the same split gives (x0,x4) and (x2,x6), and so on.
Reading the recursion tree bottom-up yields bit-reversed order.

### 3.2 Twiddle factor table for N=8

```
W[k] = cos(-2*pi*k/8) + j*sin(-2*pi*k/8)   for k = 0..3

k=0: W[0] = cos(0)      + j*sin(0)       =  1.0000 + j*0.0000
k=1: W[1] = cos(-pi/4)  + j*sin(-pi/4)   =  0.7071 - j*0.7071
k=2: W[2] = cos(-pi/2)  + j*sin(-pi/2)   =  0.0000 - j*1.0000
k=3: W[3] = cos(-3pi/4) + j*sin(-3pi/4)  = -0.7071 - j*0.7071

Key symmetry: W[k + N/2] = -W[k]   (saves half the table storage)
  W[4] = -W[0], W[5] = -W[1], W[6] = -W[2], W[7] = -W[3]
```

### 3.3 Butterfly diagram for one stage-1 butterfly

```
  A ────┬────────────────> A' = A + W[k]*B
        │    W[k]
  B ────┼──(×)──(+)──────> A' (top)
        │         └──(-)──> B' = A - W[k]*B
        │              ^
        └──────────────┘
```

In-place: A and B are in the same array, distance "stride" apart.
After computation, A slot holds A', B slot holds B'.

### 3.4 Full 8-point DIT-FFT signal flow graph

```
After bit-reversal: [x0, x4, x2, x6, x1, x5, x3, x7]
Positions:           [0]  [1]  [2]  [3]  [4]  [5]  [6]  [7]

Stage 1 (stride=1, twiddle index step=4):  4 butterflies, each with W[0]=1
  Butterfly pairs: (0,1), (2,3), (4,5), (6,7)

  [0],[1] → A'=x0+W[0]*x4, B'=x0-W[0]*x4
  [2],[3] → A'=x2+W[0]*x6, B'=x2-W[0]*x6
  [4],[5] → A'=x1+W[0]*x5, B'=x1-W[0]*x5
  [6],[7] → A'=x3+W[0]*x7, B'=x3-W[0]*x7

  (W[0]=1 so multiply is trivial — stage 1 is just additions/subtractions)

Stage 2 (stride=2, twiddle index step=2):  4 butterflies, W[0] and W[2]
  Butterfly pairs: (0,2), (1,3), (4,6), (5,7)

  [0],[2] with W[0]=1
  [1],[3] with W[2]= -j
  [4],[6] with W[0]=1
  [5],[7] with W[2]= -j

Stage 3 (stride=4, twiddle index step=1):  4 butterflies, W[0],W[1],W[2],W[3]
  Butterfly pairs: (0,4), (1,5), (2,6), (3,7)

  [0],[4] with W[0]= 1
  [1],[5] with W[1]= (0.7071-j*0.7071)
  [2],[6] with W[2]= -j
  [3],[7] with W[3]= (-0.7071-j*0.7071)

Output in positions [0]..[7] is X[0]..X[7] in natural frequency order.
```

### 3.5 Numeric trace: input = [1,1,1,1,0,0,0,0]

```
Input (complex, imag=0): x = [1+0j, 1+0j, 1+0j, 1+0j, 0, 0, 0, 0]

Step A: bit-reversal reorder
  Position: 0     1     2     3     4     5     6     7
  Value:    1+0j  0+0j  1+0j  0+0j  1+0j  0+0j  1+0j  0+0j

  (x[0]=1 at pos 0, x[4]=0 at pos 1, x[2]=1 at pos 2, x[6]=0 at pos 3,
   x[1]=1 at pos 4, x[5]=0 at pos 5, x[3]=1 at pos 6, x[7]=0 at pos 7)

Step B: Stage 1 butterflies (W=1 everywhere)
  (0,1): A'=1+0=1,  B'=1-0=1
  (2,3): A'=1+0=1,  B'=1-0=1
  (4,5): A'=1+0=1,  B'=1-0=1
  (6,7): A'=1+0=1,  B'=1-0=1

  After stage 1: [1, 1, 1, 1, 1, 1, 1, 1]

Step C: Stage 2 butterflies
  (0,2): W[0]=1     → A'=1+1=2,   B'=1-1=0
  (1,3): W[2]=-j    → A'=1+(-j)*1=1-j, B'=1-(-j)*1=1+j
  (4,6): W[0]=1     → A'=1+1=2,   B'=1-1=0
  (5,7): W[2]=-j    → A'=1+(-j)*1=1-j, B'=1-(-j)*1=1+j

  After stage 2: [2, 1-j, 0, 1+j, 2, 1-j, 0, 1+j]

Step D: Stage 3 butterflies
  W[0]=1, W[1]=(0.7071-0.7071j), W[2]=-j, W[3]=(-0.7071-0.7071j)

  (0,4): W[0]=1       → A'=2+1*2=4,          B'=2-1*2=0
  (1,5): W[1]=c-js    → A'=(1-j)+(c-js)(1-j)
                           (c-js)(1-j) = c - cj - js + j²s = (c-s) - (c+s)j
                           c=s=0.7071: c-s=0, c+s=1.4142
                           A'=(1-j)+0-1.4142j = 1 - 2.4142j
                       B'=(1-j)-(0-1.4142j) = 1+0.4142j
  (2,6): W[2]=-j      → A'=0+(-j)*0=0,        B'=0-(-j)*0=0
  (3,7): W[3]=-c-js   → A'=(1+j)+(-c-js)(1+j)
                           (-c-js)(1+j) = -c-cj-js-j²s = (-c+s)+(-c-s)j
                           = 0 + (-1.4142)j
                           A'=(1+j)+0-1.4142j = 1 - 0.4142j
                       B'=(1+j)-(0-1.4142j) = 1+2.4142j

  After stage 3 (= FFT output):
  X[0] = 4+0j
  X[1] = 1-2.4142j
  X[2] = 0+0j
  X[3] = 1-0.4142j
  X[4] = 0+0j
  X[5] = 1+0.4142j
  X[6] = 0+0j
  X[7] = 1+2.4142j
```

### 3.6 Verification against closed-form DFT

```
For x = [1,1,1,1,0,0,0,0] (rectangular window of length 4 in N=8 window):

X[k] = sum_{n=0}^{3} e^(-j*2*pi*k*n/8)   (first 4 terms only, rest are zero)

X[0] = 1+1+1+1 = 4  ✓

X[1] = 1 + e^(-j*pi/4) + e^(-j*pi/2) + e^(-j*3pi/4)
     = 1 + (0.7071-0.7071j) + (0-j) + (-0.7071-0.7071j)
     = 1 - 2.4142j  ✓

X[2] = 1 + e^(-j*pi/2) + e^(-j*pi) + e^(-j*3pi/2)
     = 1 + (-j) + (-1) + (j) = 0  ✓

X[4] = 1 + e^(-j*pi) + e^(-j*2pi) + e^(-j*3pi)
     = 1 + (-1) + 1 + (-1) = 0  ✓

All bins match — FFT is correct.
```

### 3.7 Mini-Example: 4-point FFT of x = [1, 2, 3, 4]

```
N=4, log2(N)=2 stages, twiddles W[0]=1, W[1]=−j.

Step A — bit-reversal (2-bit indices):
  0(00)→0, 1(01)→2, 2(10)→1, 3(11)→3
  Input  : [1, 2, 3, 4]
  Reorder: [1, 3, 2, 4]   (swap pos 1 and 2)

Step B — Stage 1 (stride=2, W[0]=1):
  BF (0,1): A=1, B=3 → A'=1+3=4,  B'=1−3=−2
  BF (2,3): A=2, B=4 → A'=2+4=6,  B'=2−4=−2
  After:  [4, −2, 6, −2]

Step C — Stage 2 (stride=4, W[0]=1, W[1]=−j):
  BF (0,2): W[0]=1   tmp=1·6=6        → data[0]=4+6=10, data[2]=4−6=−2
  BF (1,3): W[1]=−j  tmp=(−j)·(−2)=2j → data[1]=−2+2j,  data[3]=−2−2j

Output X = [10, −2+2j, −2, −2−2j]
Verification: DC = 1+2+3+4 = 10 ✓
              X[2]= 1−2+3−4 = −2 ✓
              X[1]= 1+2(−j)+3(−1)+4(j) = 1−2j−3+4j = −2+2j ✓
```

### 3.8 Edge cases

```
EDGE CASE A — N = 2 (trivial FFT, single butterfly)
===================================================
log2(2)=1 stage, 1 butterfly, W[0]=1 only:
  X[0] = x[0] + x[1]
  X[1] = x[0] − x[1]
This is just a sum/difference pair — no twiddle multiply.
N=1 is a degenerate identity: X[0] = x[0].

EDGE CASE B — Non-power-of-2 N (e.g. N = 600)
=============================================
Radix-2 cannot directly handle this. Three options:

  1. ZERO-PAD to next power-of-2 (e.g. 1024).
     Pros: simple, only need radix-2 code.
     Cons: spectrum interpolated; bin spacing changes.

  2. MIXED-RADIX (e.g. radix-2 × radix-3 × radix-5).
     Decompose 600 = 8·75 = 8·3·25 = 2^3·3·5^2 and apply
     small DFT kernels (radix-2/3/5) per factor.
     Pros: O(N log N), no padding artifacts.
     Cons: more code, irregular memory access patterns.

  3. BLUESTEIN / Chirp-Z Transform (CZT)
     For PRIME N or arbitrary N, use the identity
        DFT_N(x) = chirp-multiplication + (next-power-of-2) FFT
                  + chirp-multiplication
     Pros: handles ANY N, including primes.
     Cons: ~3x cost vs native radix; ~6N working memory.

This QnA covers radix-2 only; mention Bluestein/CZT in interviews
when asked about non-power-of-2 sizes.
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ The bit-reversal isn't a separate algorithm — it falls out  │
│ of recursively splitting "even / odd indices". The reversed │
│ bits ARE the recursion path through that even/odd tree.     │
└─────────────────────────────────────────────────────────────┘
```

### 3.9 Comparison: FFT algorithm variants

```
┌──────────────────┬─────────────┬─────────────┬─────────────────────────┐
│ Algorithm        │ Mults       │ Adds        │ When to use             │
├──────────────────┼─────────────┼─────────────┼─────────────────────────┤
│ Naive DFT        │ N²          │ N(N−1)      │ Educational; tiny N     │
│ Radix-2 DIT      │ (N/2)log₂N  │ N·log₂N     │ Default; powers of 2    │
│ Radix-4 DIT      │ (3N/8)log₂N │ ~N·log₂N    │ Faster on N=4^k sizes   │
│ Split-radix      │ (N/3)log₂N  │ ~N·log₂N    │ FFTW best for pwr-of-2  │
│ Mixed-radix      │ ~N·log N    │ ~N·log N    │ Composite N (3·5·7...)  │
│ Bluestein/CZT    │ ~3N·log N   │ ~3N·log N   │ Arbitrary or prime N    │
│ Real-only RFFT   │ (N/4)log₂N  │ ~½ of cmplx │ When input is real      │
└──────────────────┴─────────────┴─────────────┴─────────────────────────┘

For N=1024:
  Naive DFT      : 1,048,576 mults
  Radix-2        :     5,120 mults  (205× faster)
  Radix-4        :     3,840 mults  (273× faster)
  Split-radix    :     3,413 mults  (307× faster)
  Real-only RFFT :     2,560 mults  (410× faster, half mem)
```

---

## 4. Approach & Algorithm

### Overall structure

```
fft_inplace(data, N):
    1. bit_reverse_permutation(data, N)
    2. for stage = 1 to log2(N):
           stride = 2^stage            /* butterfly span */
           half   = stride / 2
           tw_step = N / stride        /* twiddle index increment */
           for group = 0 to N-stride step stride:
               for k = 0 to half-1:
                   i = group + k
                   j = i + half
                   W = twiddle[k * tw_step]
                   tmp = complex_mul(W, data[j])
                   data[j] = data[i] - tmp   /* B' = A - W*B */
                   data[i] = data[i] + tmp   /* A' = A + W*B */
```

### Bit-reversal algorithm

```
bit_reverse_permutation(data, N):
    bits = log2(N)   /* number of bits needed */
    for i = 0 to N-1:
        j = bit_reverse(i, bits)
        if j > i:                /* avoid double-swapping */
            swap(data[i], data[j])

bit_reverse(x, bits):
    result = 0
    for b = 0 to bits-1:
        result = (result << 1) | (x & 1)
        x >>= 1
    return result
```

### Twiddle factor generation

```
Precompute W[k] = cos(-2*pi*k/N) + j*sin(-2*pi*k/N)  for k=0..N/2-1
Only N/2 entries needed because W[k + N/2] = -W[k].
```

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <math.h>
#include <string.h>

#define FFT_MAX_N  1024

/* Complex number in floating-point */
typedef struct {
    float re;
    float im;
} complex_t;

/* -------------------------------------------------------
 * Twiddle factor table for N=8 (or up to FFT_MAX_N).
 * W[k] = cos(-2*pi*k/N) + j*sin(-2*pi*k/N)
 * Only N/2 entries needed; W[k+N/2] = -W[k].
 * ------------------------------------------------------- */
static complex_t twiddle[FFT_MAX_N / 2];

void build_twiddle(int N)
{
    /* Compute N/2 twiddle factors for an N-point FFT */
    for (int k = 0; k < N / 2; k++) {
        double angle = -2.0 * M_PI * k / N;
        twiddle[k].re = (float)cos(angle);
        twiddle[k].im = (float)sin(angle);
    }
}

/* -------------------------------------------------------
 * Compute number of bits needed to represent indices 0..N-1.
 * For N=8: log2_N = 3.
 * ------------------------------------------------------- */
static int ilog2(int N)
{
    int bits = 0;
    while ((1 << bits) < N) bits++;
    return bits;
}

/* -------------------------------------------------------
 * Reverse the bottom `bits` bits of x.
 * bit_reverse(0b001, 3) = 0b100 = 4 for N=8.
 * ------------------------------------------------------- */
static int bit_reverse(int x, int bits)
{
    int result = 0;
    for (int b = 0; b < bits; b++) {
        result = (result << 1) | (x & 1);
        x >>= 1;
    }
    return result;
}

/* -------------------------------------------------------
 * Bit-reversal permutation: reorder data[] in-place.
 * For each index i where bit_reverse(i) > i, swap.
 * This puts data in the order required for DIT-FFT.
 * ------------------------------------------------------- */
void bit_reverse_permutation(complex_t *data, int N)
{
    int bits = ilog2(N);

    for (int i = 0; i < N; i++) {
        int j = bit_reverse(i, bits);
        if (j > i) {
            /* swap data[i] and data[j] */
            complex_t tmp = data[i];
            data[i] = data[j];
            data[j] = tmp;
        }
    }
}

/* -------------------------------------------------------
 * Radix-2 DIT FFT, in-place, floating-point.
 *
 * N must be a power of 2. Modifies data[] in-place.
 * After return, data[k] = X[k] (frequency bin k).
 *
 * Stages: log2(N) stages, each with N/2 butterflies.
 * Stage s has stride = 2^s.  Twiddle index increment = N/stride.
 * ------------------------------------------------------- */
void fft_inplace(complex_t *data, int N)
{
    /* Step 1: reorder input in bit-reversed order */
    bit_reverse_permutation(data, N);

    /* Step 2: log2(N) butterfly stages */
    for (int stride = 2; stride <= N; stride <<= 1) {
        int half    = stride >> 1;          /* half the butterfly span  */
        int tw_step = N / stride;           /* twiddle table index step */

        /* Loop over each independent group of size `stride` */
        for (int group = 0; group < N; group += stride) {
            /* Loop over the k=0..half-1 butterflies within the group */
            for (int k = 0; k < half; k++) {
                int i = group + k;          /* top input index  */
                int j = i + half;           /* bottom input index */

                /* Twiddle factor W[k * tw_step] */
                complex_t W = twiddle[k * tw_step];

                /* tmp = W * data[j]  (complex multiply) */
                complex_t tmp;
                tmp.re = W.re * data[j].re - W.im * data[j].im;
                tmp.im = W.re * data[j].im + W.im * data[j].re;

                /* Butterfly: data[i] += tmp,  data[j] = old_data[i] - tmp */
                data[j].re = data[i].re - tmp.re;
                data[j].im = data[i].im - tmp.im;
                data[i].re = data[i].re + tmp.re;
                data[i].im = data[i].im + tmp.im;
            }
        }
    }
}
```

### Q15 Fixed-Point Version (CMSIS-DSP style)

```c
/* -------------------------------------------------------
 * Q15 representation: 1 sign bit + 15 fractional bits.
 * Range: -1.0 (= -32768) to (1 - 2^-15) (= +32767).
 * Multiply: int16 * int16 -> int32, then >> 15 to get Q15.
 *
 * SCALING STRATEGY to prevent overflow:
 *   At each butterfly, A' = A + W*B could exceed Q15 range
 *   if |A| + |B| > 1.0.
 *   Solution: scale (right-shift) by 1 at each stage.
 *   With log2(N)=3 stages: total scale = 2^3 = 8.
 *   Output X[k] is 8x smaller than true value — caller must
 *   left-shift result by log2(N) to recover true amplitude.
 * ------------------------------------------------------- */

typedef int16_t q15_t;

typedef struct {
    q15_t re;
    q15_t im;
} complex_q15_t;

/* Q15 twiddle factors for N=8, stage-indexed */
/* cos(-2*pi*k/N) and sin(-2*pi*k/N) in Q15 */
static const complex_q15_t twiddle_q15_N8[4] = {
    {  32767,      0 },   /* W[0] = 1.0 + 0j           */
    {  23170, -23170 },   /* W[1] = 0.7071 - 0.7071j   */
    {      0, -32767 },   /* W[2] = 0.0 - 1.0j         */
    { -23170, -23170 }    /* W[3] = -0.7071 - 0.7071j  */
};

/* Q15 butterfly with divide-by-2 scaling to prevent overflow */
static void butterfly_q15(complex_q15_t *A, complex_q15_t *B,
                           const complex_q15_t *W)
{
    /* W * B (Q15 * Q15 -> Q30 intermediate, then >> 15 to Q15) */
    int32_t wr = (int32_t)W->re * B->re - (int32_t)W->im * B->im;
    int32_t wi = (int32_t)W->re * B->im + (int32_t)W->im * B->re;
    q15_t tmp_re = (q15_t)(wr >> 15);
    q15_t tmp_im = (q15_t)(wi >> 15);

    /* A' = (A + W*B) / 2   [>> 1 prevents overflow] */
    /* B' = (A - W*B) / 2                            */
    B->re = (q15_t)((A->re - tmp_re) >> 1);
    B->im = (q15_t)((A->im - tmp_im) >> 1);
    A->re = (q15_t)((A->re + tmp_re) >> 1);
    A->im = (q15_t)((A->im + tmp_im) >> 1);
}

/*
 * ARM NEON SIMD optimization note (from arm_cfft_radix2_q15.c):
 *
 *   vld2q_s16() loads 8 int16s interleaved as two vectors:
 *     vec_re = {re0, re1, re2, re3, re4, re5, re6, re7}
 *     vec_im = {im0, im1, im2, im3, im4, im5, im6, im7}
 *
 *   vqdmulhq_s16() performs saturating Q15 multiply:
 *     result[i] = (a[i] * b[i]) >> 15   (all 8 lanes in parallel)
 *
 *   vhaddq_s16() / vhsubq_s16(): halving add/sub (divide by 2):
 *     result[i] = (a[i] + b[i]) >> 1
 *
 *   Two butterflies processed per SIMD instruction pair.
 *   Effective throughput: 4x speedup over scalar on Cortex-A.
 */
```

### Python Solution

```python
import math
import cmath


def build_twiddle(N: int) -> list:
    """
    Precompute N/2 twiddle factors for an N-point DIT-FFT.
    W[k] = e^(-j*2*pi*k/N) = cos(-2*pi*k/N) + j*sin(-2*pi*k/N)
    Only N/2 needed because W[k + N/2] = -W[k].
    """
    return [cmath.exp(-2j * math.pi * k / N) for k in range(N // 2)]


def bit_reverse(x: int, bits: int) -> int:
    """
    Reverse the bottom `bits` bits of integer x.
    Example: bit_reverse(1, 3) = 4  (001 -> 100)
    """
    result = 0
    for _ in range(bits):
        result = (result << 1) | (x & 1)
        x >>= 1
    return result


def bit_reverse_permutation(data: list) -> list:
    """
    Reorder data in-place by bit-reversed index.
    Returns the same list (modified).
    """
    N = len(data)
    bits = N.bit_length() - 1   # log2(N)

    for i in range(N):
        j = bit_reverse(i, bits)
        if j > i:
            data[i], data[j] = data[j], data[i]

    return data


def fft_inplace(data: list) -> list:
    """
    Radix-2 DIT Cooley-Tukey FFT, in-place.

    Steps:
    1. Bit-reverse the input array.
    2. Run log2(N) butterfly stages.
       At stage s (stride = 2^s):
         - N/stride groups, each of size stride
         - stride/2 butterflies per group
         - Twiddle W[k * (N/stride)] for butterfly k within group
    3. Return data[] now holding X[0]..X[N-1].

    Complexity: O(N log N) multiplications, O(N log N) additions.
    """
    N = len(data)
    assert N > 0 and (N & (N - 1)) == 0, "N must be a power of 2"

    # Precompute twiddle factors
    W = build_twiddle(N)

    # Step 1: bit-reversal permutation
    bit_reverse_permutation(data)

    # Step 2: butterfly stages
    stride = 2
    while stride <= N:
        half    = stride // 2       # butterfly span half
        tw_step = N // stride       # twiddle index increment

        for group in range(0, N, stride):
            for k in range(half):
                i = group + k       # top element index
                j = i + half        # bottom element index

                w   = W[k * tw_step]   # twiddle factor
                tmp = w * data[j]      # complex multiply

                # butterfly update (in-place)
                data[j] = data[i] - tmp
                data[i] = data[i] + tmp

        stride <<= 1    # double stride for next stage

    return data


def naive_dft(x: list) -> list:
    """
    O(N^2) DFT for reference and verification.
    X[k] = sum_{n=0}^{N-1} x[n] * e^(-j*2*pi*k*n/N)
    """
    N = len(x)
    return [
        sum(x[n] * cmath.exp(-2j * math.pi * k * n / N) for n in range(N))
        for k in range(N)
    ]


def verify_fft():
    """
    Verify FFT output against naive DFT for input [1,1,1,1,0,0,0,0].
    """
    x_ref  = [1+0j, 1+0j, 1+0j, 1+0j, 0+0j, 0+0j, 0+0j, 0+0j]
    x_fft  = list(x_ref)     # copy — fft_inplace modifies in place

    X_dft  = naive_dft(x_ref)
    X_fft  = fft_inplace(x_fft)

    print(f"{'k':>3}  {'DFT':>24}  {'FFT':>24}  {'match':>6}")
    for k in range(8):
        match = abs(X_dft[k] - X_fft[k]) < 1e-6
        print(f"{k:>3}  {X_dft[k]:>24.4f}  {X_fft[k]:>24.4f}  {'OK' if match else 'FAIL':>6}")


def op_count_comparison(N: int):
    """Compare operation counts: naive DFT vs FFT."""
    dft_mults = N * N
    fft_mults = (N // 2) * int(math.log2(N))

    print(f"\nOperation count comparison for N={N}:")
    print(f"  Naive DFT complex multiplications: {dft_mults:>10,}")
    print(f"  Radix-2 FFT butterflies (mults):   {fft_mults:>10,}")
    print(f"  Speedup factor:                    {dft_mults / fft_mults:>10.1f}x")


if __name__ == "__main__":
    verify_fft()
    op_count_comparison(8)
    op_count_comparison(1024)
    op_count_comparison(65536)
```

---

## 6. Dry Run

### Full numeric trace for x = [1,1,1,1,0,0,0,0]

```
Input (all complex, imag parts = 0):
  pos:  0    1    2    3    4    5    6    7
  val: 1.0  1.0  1.0  1.0  0.0  0.0  0.0  0.0

--- BIT-REVERSAL PERMUTATION ---
Pairs to swap: (1,4) and (3,6)

Before: [1, 1, 1, 1, 0, 0, 0, 0]
swap(1,4): [1, 0, 1, 1, 1, 0, 0, 0]
swap(3,6): [1, 0, 1, 0, 1, 0, 1, 0]

After bit-reversal:
  pos:  0    1    2    3    4    5    6    7
  val: 1.0  0.0  1.0  0.0  1.0  0.0  1.0  0.0

--- STAGE 1: stride=2, half=1, tw_step=4 ---
W[0*4] = W[0] = 1+0j  (used for all butterflies)

  Butterfly (0,1): tmp=1*0=0;  data[0]=1+0=1,  data[1]=1-0=1
  Butterfly (2,3): tmp=1*0=0;  data[2]=1+0=1,  data[3]=1-0=1
  Butterfly (4,5): tmp=1*0=0;  data[4]=1+0=1,  data[5]=1-0=1
  Butterfly (6,7): tmp=1*0=0;  data[6]=1+0=1,  data[7]=1-0=1

After stage 1: [1, 1, 1, 1, 1, 1, 1, 1]

--- STAGE 2: stride=4, half=2, tw_step=2 ---
W[0*2]=W[0]=1+0j,  W[1*2]=W[2]=0-1j

  Group 0 (positions 0,1,2,3):
    k=0 Butterfly(0,2): tmp=W[0]*data[2]=1*(1+0j)=1;  data[2]=1-1=0,  data[0]=1+1=2
    k=1 Butterfly(1,3): tmp=W[2]*data[3]=(0-j)*(1+0j)=0-j;
                         data[3]=(1+0j)-(0-j)=1+j,  data[1]=(1+0j)+(0-j)=1-j

  Group 1 (positions 4,5,6,7):
    k=0 Butterfly(4,6): tmp=W[0]*data[6]=1*(1+0j)=1;  data[6]=1-1=0,  data[4]=1+1=2
    k=1 Butterfly(5,7): tmp=W[2]*data[7]=(0-j)*(1+0j)=0-j;
                         data[7]=(1+0j)-(0-j)=1+j,  data[5]=(1+0j)+(0-j)=1-j

After stage 2: [2, 1-j, 0, 1+j, 2, 1-j, 0, 1+j]

--- STAGE 3: stride=8, half=4, tw_step=1 ---
W[0]=1+0j,  W[1]=0.7071-0.7071j,  W[2]=0-j,  W[3]=-0.7071-0.7071j

  k=0 Butterfly(0,4): tmp=W[0]*2=2;
        data[4]=2-2=0,  data[0]=2+2=4

  k=1 Butterfly(1,5): tmp=W[1]*(1-j)
        = (0.7071-0.7071j)*(1-j)
        = 0.7071 - 0.7071j - 0.7071j + 0.7071j²
        = 0.7071 - 1.4142j - 0.7071
        = 0 - 1.4142j
        data[5]=(1-j)-(0-1.4142j)=1+0.4142j
        data[1]=(1-j)+(0-1.4142j)=1-2.4142j

  k=2 Butterfly(2,6): tmp=W[2]*0=(0-j)*0=0;
        data[6]=0-0=0,  data[2]=0+0=0

  k=3 Butterfly(3,7): tmp=W[3]*(1+j)
        = (-0.7071-0.7071j)*(1+j)
        = -0.7071 - 0.7071j - 0.7071j - 0.7071j²
        = -0.7071 - 1.4142j + 0.7071
        = 0 - 1.4142j
        data[7]=(1+j)-(0-1.4142j)=1+2.4142j
        data[3]=(1+j)+(0-1.4142j)=1-0.4142j

Final FFT output X[0..7]:
  k=0:  4.0000 + 0.0000j
  k=1:  1.0000 - 2.4142j   |X[1]|=2.6131
  k=2:  0.0000 + 0.0000j
  k=3:  1.0000 - 0.4142j   |X[3]|=1.0824
  k=4:  0.0000 + 0.0000j
  k=5:  1.0000 + 0.4142j   |X[5]|=1.0824
  k=6:  0.0000 + 0.0000j
  k=7:  1.0000 + 2.4142j   |X[7]|=2.6131

DC component X[0] = 4 = sum of input (1+1+1+1+0+0+0+0). ✓
Conjugate symmetry X[k] = X[N-k]* for real input. ✓
```

---

## 7. Complexity Analysis

```
+-------------------------------+-------------------------+---------------------------+
| Operation                     | Naive DFT               | Radix-2 FFT               |
+-------------------------------+-------------------------+---------------------------+
| Complex multiplications       | N²                      | (N/2)*log2(N)             |
| Complex additions             | N*(N-1)                 | N*log2(N)                 |
| Memory (working)              | O(N)                    | O(N) [in-place]           |
| Memory (twiddle table)        | N² entries (if cached)  | N/2 entries               |
| Bit-reversal cost             | O(N)                    | O(N log N) naive;         |
|                               |                         | O(N) with bit-reversal    |
|                               |                         | algorithm                 |
+-------------------------------+-------------------------+---------------------------+

Numeric comparison:
  N=8:    DFT=64     FFT=12    speedup=5x
  N=64:   DFT=4096   FFT=192   speedup=21x
  N=1024: DFT=1048576 FFT=5120 speedup=205x

For N=1024 at a 48kHz audio rate (256-point blocks every 5.3 ms):
  Naive DFT: ~65,536 complex mults per block = ~12.3M mults/sec
  FFT:       ~1,280  complex mults per block = ~240K mults/sec
  FFT is ~51x less work → easily real-time on a low-power Hexagon DSP core.

Q15 scaling cost:
  Each of log2(N) stages divides by 2 (right-shift by 1).
  Total reduction: 2^log2(N) = N.
  Output must be left-shifted by log2(N) bits by caller.
  For N=1024: shift right 10 → lose ~1 bit per stage; 10 bits of precision
  consumed for scaling. With Q15 input (15 bits mantissa), output has
  15 - 10 = 5 effective bits per bin — acceptable for coarse spectral analysis.
  Use Q31 (32-bit) coefficients for higher dynamic range requirements.
```

---

## 8. Follow-up / Optimization

### Q: Can we avoid the bit-reversal pass entirely?

```
Yes — using the Decimation-In-Frequency (DIF) variant (Gentleman-Sande):
  - Input is in natural order.
  - Butterfly stages run first, in reverse order from DIT.
  - Output comes out bit-reversed; caller reverses afterwards if needed.
  - If only the magnitude spectrum |X[k]| is needed, bit-reversal
    of output can be skipped entirely (order of |X[k]| is irrelevant
    for peak detection).

CMSIS-DSP provides both:
  arm_cfft_radix2_q15()  — DIT, bit-reversed input, natural output
  arm_cfft_q15()         — mixed-radix, higher efficiency
```

### Q: How does the CMSIS SIMD path process 2 butterflies at once?

```
ARM Cortex-A / Hexagon HVX have SIMD registers (64 or 128 bits).
For Q15 complex: each complex number is 2×16 = 32 bits.
A 128-bit SIMD register holds 4 complex Q15 values.

NEON instruction vld2q_s16() deinterleaves:
  Input  memory: [re0, im0, re1, im1, re2, im2, re3, im3]
  Output vectors: vec_re={re0,re1,re2,re3}, vec_im={im0,im1,im2,im3}

One SIMD butterfly instruction processes 4 butterflies simultaneously.
Full N=256 FFT in about N/2 / 4 = 32 SIMD butterfly rounds per stage.

On Hexagon HVX (512-bit vectors):
  32 int16 values per vector → 16 complex Q15 values
  Process 16 butterflies per SIMD instruction round.
```

### Q: What about split-radix FFT?

```
Split-radix (radix-2 and radix-4 mixed) reduces the multiply count further:
  Radix-2:       (N/2) * log2(N)   = 5120  for N=1024
  Split-radix:   (N/3) * log2(N)   ≈ 3413  for N=1024  (approx)

Split-radix is used in libfftw3 and some CMSIS-DSP modes.
The fixed code in performance/dspperfapp/src/android/fft.c uses radix-2
for simplicity and ARM NEON vectorizability.
```

### Q: Inverse FFT (IFFT)

```
IFFT differs from FFT in two ways only:
  1. Conjugate all twiddle factors: W*[k] = e^(+j*2*pi*k/N)
  2. Divide output by N.

Implementation: replace W.im with -W.im in the butterfly, then
scale each output element by 1/N at the end.
```

---

## 9. Connection to Production Code

**File:** `performance/dspperfapp/src/android/fft.c`

The production file implements a floating-point radix-2 DIT-FFT for benchmarking
the Hexagon DSP's FPU and pipeline efficiency. The structure matches this QnA
exactly: a bit-reversal pass followed by log2(N) butterfly stages.

**File:** `arm_cfft_radix2_q15.c` (ARM CMSIS-DSP)

The CMSIS version uses the Q15 scaling strategy described in Section 5:
each butterfly right-shifts by 1 to prevent overflow, and the twiddle factors
are stored as precomputed Q15 tables in ROM. The butterfly inner loop is
unrolled and uses NEON intrinsics (`vqdmulhq_s16`, `vhaddq_s16`, `vhsubq_s16`)
to process 2 butterflies per instruction.

**Cross-reference:** `14_circular_buffer_hamming_window_qna.md` covers the
Hamming windowing step that precedes the FFT in the audio pipeline:

```c
/* Typical ADSP audio pipeline for spectral analysis:
 *
 *  [PCM input ring buffer]
 *       |
 *       v
 *  apply_hamming_window(frame, N)    -- multiply each sample by w[n]
 *       |                              reduces spectral leakage
 *       v
 *  fft_inplace(frame, N)             -- this QnA
 *       |
 *       v
 *  compute_magnitude(frame, N/2)     -- |X[k]| = sqrt(re^2 + im^2)
 *       |
 *       v
 *  [Feature extraction / VAD / keyword detection]
 *
 * The DSP FFT runs at 10ms frame intervals (160 samples at 16kHz).
 * For N=256 with 50% overlap: one FFT every 8ms.
 * Processing budget: < 500 us on Hexagon at 288 MHz = ~144K cycles.
 * NEON-optimized radix-2 FFT for N=256: ~3000 cycles → 50x headroom.
 */
```
