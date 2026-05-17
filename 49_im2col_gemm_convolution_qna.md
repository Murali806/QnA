# Q49 — im2col + GEMM Convolution

**Difficulty:** Hard
**Topic:** im2col, GEMM-based convolution, inference optimization, cache efficiency
**Source:** TFLite `tensorflow/lite/kernels/internal/optimized/im2col_utils.h`; Google XNNPACK `src/f32-igemm/`; Caffe original `im2col.cpp`

---

## 1. Problem Statement

Implement convolution using the im2col + GEMM approach for:

```
Input:  shape (H=6, W=6, C_in=3)   — one image, 6×6 spatial, 3 input channels
Filter: shape (C_out=2, kH=3, kW=3, C_in=3)
Stride=1, Padding=0
Output: shape (OH=4, OW=4, C_out=2)   where OH = (H - kH)/stride + 1 = 4
```

Specifically:
1. Implement `im2col` that extracts all 4×4 = 16 patches, each of shape kH×kW×C_in = 27, producing a column buffer of shape (16, 27).
2. Reshape filters from (C_out=2, kH=3, kW=3, C_in=3) to (2, 27).
3. Perform GEMM: (2, 27) × (27, 16) = (2, 16), then reshape to (4, 4, 2).
4. Implement `im2col(input, H, W, C, kH, kW, stride, pad, col_buffer)` in C and Python.
5. Compare naive 7-loop convolution vs. im2col + GEMM in terms of memory access pattern and cache efficiency.
6. Explain the memory overhead: each input pixel appears kH×kW times in the column buffer.

### Constraints

- All values are `float32`.
- Input layout: channel-last (H, W, C) — also called NHWC.
- Filter layout: (C_out, kH, kW, C_in) — standard PyTorch/TFLite layout.
- No in-place operations: `col_buffer` is a separate scratch allocation.
- GEMM uses row-major storage.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│              im2col + GEMM CONVOLUTION PIPELINE                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   input[6,6,3]   filter[2,3,3,3]                                 │
│      │                │                                          │
│      ▼                ▼                                          │
│   ┌──────────┐    ┌──────────┐                                   │
│   │ im2col() │    │ reshape  │                                   │
│   │  extract │    │ (2, 27)  │                                   │
│   │  sliding │    └─────┬────┘                                   │
│   │  patches │          │                                        │
│   └────┬─────┘          │                                        │
│        │                │                                        │
│        ▼                │                                        │
│   col_buf (16, 27)      │                                        │
│        │                │                                        │
│        ▼                ▼                                        │
│        ┌──────────────────────────────┐                          │
│        │  GEMM: F (2,27) × C^T(27,16) │                          │
│        │       → out_mat (2, 16)      │                          │
│        │  (BLAS / NEON / AVX vectored)│                          │
│        └──────────────┬───────────────┘                          │
│                       ▼                                          │
│                 ┌───────────┐                                    │
│                 │ reshape   │                                    │
│                 │ to        │                                    │
│                 │ (4,4,2)   │                                    │
│                 └─────┬─────┘                                    │
│                       ▼                                          │
│                 output[4,4,2]   (+ bias + activation)            │
└──────────────────────────────────────────────────────────────────┘
```

### Naive 7-Loop Convolution

The direct implementation of 2D convolution has 7 nested loops:

```
for oh in 0..OH-1:             ← output row
  for ow in 0..OW-1:           ← output col
    for co in 0..C_out-1:      ← output channel
      sum = 0
      for kh in 0..kH-1:       ← kernel row
        for kw in 0..kW-1:     ← kernel col
          for ci in 0..C_in-1: ← input channel
            ih = oh*stride + kh
            iw = ow*stride + kw
            sum += input[ih][iw][ci] * filter[co][kh][kw][ci]
      output[oh][ow][co] = sum
```

This is correct, but the memory access pattern is irregular: the inner `ci` loop
accesses adjacent memory locations in `input` and `filter`, but the outer `kh,kw`
loops cause large strides in `input` (jumping by `stride × W × C_in` bytes
between kernel rows). Cache lines are fetched, partially used, and evicted.

### The im2col Insight

```
Key idea: extract every input patch that a filter will be dotted with,
arrange them as rows of a matrix, then use a single highly-optimized BLAS GEMM.

Input patch at output position (oh, ow):
  ih_start = oh * stride
  iw_start = ow * stride
  patch[kh, kw, ci] = input[ih_start + kh][iw_start + kw][ci]
  Shape of one patch: (kH × kW × C_in) = 27 scalars

Number of output positions: OH × OW = 4 × 4 = 16

im2col stacks these 16 patches as rows:
  col_buffer shape: (OH*OW, kH*kW*C_in) = (16, 27)

Each filter is also flattened:
  filter_matrix shape: (C_out, kH*kW*C_in) = (2, 27)

Output = filter_matrix × col_buffer^T:
  shape = (2, 27) × (27, 16) = (2, 16)

Reshape output to (OH, OW, C_out) = (4, 4, 2).
```

### Why Does GEMM Win?

```
BLAS SGEMM (single-precision GEMM) is typically the most optimized code
on any platform:
  - Tiled to fit L1/L2/L3 caches.
  - Vectorized with SIMD (AVX-512: 16 floats/cycle; NEON: 4-8 floats/cycle).
  - Pipelined to hide memory latency.
  - Achieves 80-95% of peak FLOP rate on modern hardware.

Naive 7-loop conv achieves 10-20% of peak (irregular access, no tiling).
im2col + GEMM achieves 70-85% of peak (GEMM is fully optimized).
The im2col step itself is O(OH*OW*kH*kW*C_in) — fast pointer arithmetic.
```

---

## 3. Visual Walkthrough

### Setup: Concrete Example

```
Input (6×6×3), showing only channel 0 for clarity:
  Channel 0 (ci=0):
    1  2  3  4  5  6
    7  8  9 10 11 12
   13 14 15 16 17 18
   19 20 21 22 23 24
   25 26 27 28 29 30
   31 32 33 34 35 36

  Channel 1 (ci=1): all values + 100
  Channel 2 (ci=2): all values + 200

Filter (C_out=2, 3×3×3), showing filter 0, channel 0:
  1  0 -1
  2  0 -2
  1  0 -1
  (Sobel-like edge detector in ci=0)
```

### Step 1: Identify Output Positions

```
Input: 6×6, Filter: 3×3, Stride=1, Pad=0
  OH = (6-3)/1 + 1 = 4
  OW = (6-3)/1 + 1 = 4

Output grid (16 positions):
  (oh=0,ow=0) (oh=0,ow=1) (oh=0,ow=2) (oh=0,ow=3)
  (oh=1,ow=0) (oh=1,ow=1) (oh=1,ow=2) (oh=1,ow=3)
  (oh=2,ow=0) (oh=2,ow=1) (oh=2,ow=2) (oh=2,ow=3)
  (oh=3,ow=0) (oh=3,ow=1) (oh=3,ow=2) (oh=3,ow=3)

Each position (oh, ow) maps to input patch starting at:
  (ih, iw) = (oh*1, ow*1)

For oh=0, ow=0: patch covers input rows 0-2, cols 0-2
For oh=0, ow=1: patch covers input rows 0-2, cols 1-3
...
For oh=3, ow=3: patch covers input rows 3-5, cols 3-5
```

### Step 2: Extract Patches into col_buffer

```
col_buffer shape: (16, 27)
  Row p = oh*OW + ow  (linearized output position, 0-15)
  Col q = kh*(kW*C_in) + kw*C_in + ci  (linearized kernel element, 0-26)

  col_buffer[p][q] = input[oh*stride + kh][ow*stride + kw][ci]

Patch 0 (oh=0, ow=0), channel ci=0 only (first 9 of 27 elements):
  kh=0,kw=0,ci=0 → input[0][0][0] = 1
  kh=0,kw=1,ci=0 → input[0][1][0] = 2
  kh=0,kw=2,ci=0 → input[0][2][0] = 3
  kh=1,kw=0,ci=0 → input[1][0][0] = 7
  kh=1,kw=1,ci=0 → input[1][1][0] = 8
  kh=1,kw=2,ci=0 → input[1][2][0] = 9
  kh=2,kw=0,ci=0 → input[2][0][0] = 13
  kh=2,kw=1,ci=0 → input[2][1][0] = 14
  kh=2,kw=2,ci=0 → input[2][2][0] = 15
  ... then ci=1: input[0][0][1]=101, ..., ci=2: input[0][0][2]=201, ...

  col_buffer[0] = [1,2,3,7,8,9,13,14,15, 101,102,103,...,201,202,203,...]
                   ^^^ ci=0 portion ^^^     ^^ci=1^^         ^^ci=2^^

Patch 1 (oh=0, ow=1):
  kh=0,kw=0,ci=0 → input[0][1][0] = 2   ← shared with patch 0!
  kh=0,kw=1,ci=0 → input[0][2][0] = 3   ← shared with patch 0!
  kh=0,kw=2,ci=0 → input[0][3][0] = 4   ← new
  ...

  This is the "data duplication": input[0][1][0]=2 appears in patch 0 AND patch 1.
```

### Step 3: Data Overlap / Duplication Diagram

```
Input row 0 (channel 0): [1, 2, 3, 4, 5, 6]

Patches using row 0 (kh=0 row of patch):
  Patch (oh=0,ow=0): uses cols 0,1,2   → sees [1,2,3]
  Patch (oh=0,ow=1): uses cols 1,2,3   → sees [2,3,4]
  Patch (oh=0,ow=2): uses cols 2,3,4   → sees [3,4,5]
  Patch (oh=0,ow=3): uses cols 3,4,5   → sees [4,5,6]

  Pixel input[0][2][0]=3 appears in patches 0, 1, 2  (3 times for kW=3, stride=1)

General rule: with stride=1, each pixel appears in up to kH*kW patches.
  Total col_buffer size = OH*OW*kH*kW*C_in = 16*27 = 432 floats
  Total input size      = H*W*C_in          = 6*6*3 = 108 floats
  Memory amplification  = 432/108 ≈ 4× for this example
  General:              = (kH*kW)/(stride^2) × (OH*OW)/(H*W) ≈ kH*kW for stride=1
```

### Step 4: GEMM

```
filter_matrix: (2, 27) — two flattened 3×3×3 filters
col_buffer^T:  (27, 16) — 16 column vectors, each 27-dim

output_matrix = filter_matrix × col_buffer^T
              shape: (2, 16)

  output_matrix[co][p] = dot(filter_matrix[co], col_buffer[p])
                       = sum over all 27 kernel elements of filter[co] × patch[p]
                       = conv output at position (oh, ow) for channel co

Reshape: output_matrix[co][p] → output[oh][ow][co]
  where oh = p / OW, ow = p % OW

Final output: (4, 4, 2)
```

### State-Evolution Diagram: Tensor Shapes Through the Pipeline

```
            INPUT             COL BUFFER          OUTPUT
        ┌───────────┐        ┌──────────┐      ┌──────────┐
        │ 6×6×3     │  ───▶  │ 16 × 27  │      │ 4×4×2    │
        │ (108 fp)  │ im2col │ (432 fp) │      │ (32 fp)  │
        └───────────┘        └────┬─────┘      └──────────┘
                                  │                ▲
                                  │ GEMM           │ reshape
                                  ▼                │
                             ┌────────────┐  ┌─────┴─────┐
        FILTER               │ out_mat    │  │ out_mat   │
        ┌───────────┐        │ 2 × 16     │──▶│ (C_out,P)│
        │ 2×3×3×3   │ rshape │ (32 fp)    │  └───────────┘
        │ (54 fp)   │  ───▶  │            │
        └─────┬─────┘  ┌─────┴─────┐
              │   ───▶ │ 2 × 27    │ ───▶ used as A in GEMM
              │        └───────────┘
              ▼
        filter_mat row co = filter co flattened in (kh, kw, ci) order
```

### Pipeline Timeline (Sequence Diagram)

```
   t=0           t=1            t=2              t=3
   im2col   ──▶ reshape    ──▶  GEMM         ──▶ reshape
   O(P*K)       free (view)     O(C_out*P*K)     free (view)
   write 432fp  no work         write 32fp,      no work
                                read 486fp

   ┌──────────┐  ┌───────┐  ┌───────────────┐  ┌───────┐
   │ scratch  │  │ no-op │  │ BLAS sgemm    │  │ no-op │
   │ alloc    │  │ (view)│  │ (NEON/AVX)    │  │ (view)│
   └──────────┘  └───────┘  └───────────────┘  └───────┘
       ▼            ▼              ▼                ▼
   col_buf       filter_mat    out_mat          output
   (16,27)        (2,27)        (2,16)          (4,4,2)
```

### Pixel Duplication: Same Pixel, Many Patches

```
input[0][2][0] = 3   appears in patches:
  patch (0,0): kh=0, kw=2  (right edge of top row of patch 0,0)
  patch (0,1): kh=0, kw=1  (middle of top row of patch 0,1)
  patch (0,2): kh=0, kw=0  (left edge of top row of patch 0,2)
  → 3 copies in col_buf (kW = 3 with stride=1)

For interior pixels: appears kH*kW = 9 times.
For corner pixel input[0][0][*]: appears 1 time only.

Memory amplification:
  col_buf size  = OH*OW*kH*kW*C_in = 16*27 = 432 floats
  input size    = H*W*C_in         = 6*6*3 = 108 floats
  ratio         = 432 / 108        = 4.0×

Visual: pixel input[0][2][0]=3 in col_buf (ci=0 portion shown):

  patch 0 (oh=0,ow=0):  [1, 2, 3*, 7, 8, 9, 13, 14, 15]
                              ^ kh*kW+kw = 0*3+2 = 2
  patch 1 (oh=0,ow=1):  [2, 3*, 4, 8, 9,10, 14, 15, 16]
                            ^ position 0*3+1 = 1
  patch 2 (oh=0,ow=2):  [3*, 4, 5, 9,10,11, 15, 16, 17]
                         ^ position 0*3+0 = 0
                         (3 copies of "3", marked *)
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ im2col turns convolution into a matrix multiply by  │
│ paying memory (kH*kW pixel duplication) for compute │
│ regularity — letting BLAS GEMM at 80-95% peak FLOPS │
│ replace cache-thrashing 7-loop conv at 10-20% peak. │
└─────────────────────────────────────────────────────┘
```

### Step-by-Step Trace Table for im2col Patch Extraction

For our 6×6×3 input, patch p=0 (oh=0, ow=0), first 9 of 27 entries (ci=0):

```
| q | kh | kw | ci | ih | iw | input[ih][iw][ci] | col_buf[0][q] |
|---|----|----|-----|----|----|-------------------|---------------|
| 0 |  0 |  0 |  0  |  0 |  0 |        1          |       1       |
| 1 |  0 |  0 |  1  |  0 |  0 |      101          |     101       |
| 2 |  0 |  0 |  2  |  0 |  0 |      201          |     201       |
| 3 |  0 |  1 |  0  |  0 |  1 |        2          |       2       |
| 4 |  0 |  1 |  1  |  0 |  1 |      102          |     102       |
| 5 |  0 |  1 |  2  |  0 |  1 |      202          |     202       |
| 6 |  0 |  2 |  0  |  0 |  2 |        3          |       3       |
| 7 |  0 |  2 |  1  |  0 |  2 |      103          |     103       |
| 8 |  0 |  2 |  2  |  0 |  2 |      203          |     203       |
```

(Innermost loop is `ci` — these 3 floats are contiguous in input memory →
 a single `memcpy(3*sizeof(float))` copies all 3 channels at once.)

### Mini-Example: 4×4×1 Input, 2×2 Filter, Stride 1

```
Input (4×4, single channel):
  [ 1  2  3  4]
  [ 5  6  7  8]
  [ 9 10 11 12]
  [13 14 15 16]

Filter (1×2×2×1) = sum-of-quadrant filter [[1,1],[1,1]]:
  [1 1]
  [1 1]

OH = OW = 3, K = 4, P = 9.

col_buf (9 patches × 4 elements):
  p=0 (0,0): [ 1, 2, 5, 6]   sum=14
  p=1 (0,1): [ 2, 3, 6, 7]   sum=18
  p=2 (0,2): [ 3, 4, 7, 8]   sum=22
  p=3 (1,0): [ 5, 6, 9,10]   sum=30
  p=4 (1,1): [ 6, 7,10,11]   sum=34
  p=5 (1,2): [ 7, 8,11,12]   sum=38
  p=6 (2,0): [ 9,10,13,14]   sum=46
  p=7 (2,1): [10,11,14,15]   sum=50
  p=8 (2,2): [11,12,15,16]   sum=54

filter_mat (1×4) = [1,1,1,1]
out_mat = filter_mat × col_buf^T = [14,18,22,30,34,38,46,50,54]
output (3×3×1):
  [14 18 22]
  [30 34 38]
  [46 50 54]
```

### Edge Cases

**Stride=2 conv:** Output dimensions shrink. For our 6×6×3 input with kH=kW=3, stride=2:
```
OH = OW = (6-3)/2 + 1 = 2  →  4 patches instead of 16
col_buf shape: (4, 27)
Patch p=0 (oh=0,ow=0): input rows 0-2, cols 0-2  (same as stride=1)
Patch p=1 (oh=0,ow=1): input rows 0-2, cols 2-4  ← jumps by stride=2
Patch p=2 (oh=1,ow=0): input rows 2-4, cols 0-2
Patch p=3 (oh=1,ow=1): input rows 2-4, cols 2-4
```
Pixels are duplicated less (only `(kH/stride)*(kW/stride)` times instead of
`kH*kW`), so col_buf shrinks. Implementation: just multiply oh/ow by stride
in `ih = oh*stride + kh`.

**Padding (zero-pad bounds):** With pad=1 on the 6×6×3 input:
```
OH = OW = (6 + 2*1 - 3)/1 + 1 = 6  → 36 patches
For oh=0, ow=0:
  ih = 0*1 - 1 + kh = kh - 1   (kh=0 → ih=-1 OUT OF BOUNDS)
  Patch (0,0) col_buf entries for kh=0:
    kh=0,kw=0,ci=0: ih=-1 → write 0.0
    kh=0,kw=1,ci=0: ih=-1 → write 0.0
    ...
```
Implementation: zero-init col_buf with `memset`, then only `memcpy` valid
pixels — out-of-bounds positions retain their zero. This handles all
padding cases without per-pixel branches in the hot loop.

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Padding is "free" with zero-init col_buf: out-of-   │
│ bounds positions stay zero, so the GEMM dot product │
│ naturally ignores them — no branches in the inner   │
│ loop, just one memset and conditional memcpy.       │
└─────────────────────────────────────────────────────┘
```

### Comparison Table: Convolution Algorithms

```
| Method        | FLOP/output  | Memory       | Cache    | Best For        |
|---------------|--------------|--------------|----------|-----------------|
| Direct 7-loop | 2*kH*kW*Cin  | O(1) extra   | poor     | 1×1 conv,       |
|               | (= im2col)   |              | (10-20%  | depthwise,      |
|               |              |              |  peak)   | tiny C_in       |
| im2col + GEMM | same FLOPs   | kH*kW× input | excellent| 3×3..7×7 conv,  |
|               |              |              | (70-85%  | most CNN layers,|
|               |              |              |  peak)   | C_in,C_out >= 32|
| FFT conv      | O(NlogN)     | O(N) buffers | medium   | huge kernels    |
|   (Cooley-T.) | per channel  |              |          | (k>=15), float  |
|               |              |              |          | input only      |
| Winograd      | ~4 muls / 9  | small tiles  | good     | 3×3, stride=1,  |
|   F(2×2,3×3)  | (2.25× spd)  |              |          | C_in >= 32      |
| Implicit GEMM | 0 col_buf    | O(1) extra   | excellent| memory-tight    |
|   (CUTLASS,   | (fused)      |              | (within  | embedded,       |
|    XNNPACK)   |              |              |  5% expl)| any conv shape  |
```

---

## 4. Approach and Algorithm

### im2col Algorithm

```
im2col(input, H, W, C_in, kH, kW, stride, pad, col_buf):

  OH = (H + 2*pad - kH) / stride + 1
  OW = (W + 2*pad - kW) / stride + 1
  col_width = kH * kW * C_in

  for oh in 0..OH-1:
    for ow in 0..OW-1:
      p = oh * OW + ow              ← patch (row) index in col_buf
      q = 0                         ← column index in col_buf (reset per patch)
      for kh in 0..kH-1:
        for kw in 0..kW-1:
          for ci in 0..C_in-1:
            ih = oh * stride - pad + kh
            iw = ow * stride - pad + kw
            if 0 <= ih < H and 0 <= iw < W:
              col_buf[p][q] = input[ih][iw][ci]   ← valid pixel
            else:
              col_buf[p][q] = 0.0                 ← zero-padding
            q += 1

Output: col_buf has shape (OH*OW, kH*kW*C_in).
Time: O(OH * OW * kH * kW * C_in) — one write per col_buf entry.
Space: O(OH * OW * kH * kW * C_in) — the scratch buffer.
```

### Full Pipeline

```
1. im2col:   input (H,W,C_in) → col_buf (OH*OW, kH*kW*C_in)
2. Reshape:  filter (C_out, kH, kW, C_in) → filter_mat (C_out, kH*kW*C_in)
3. GEMM:     filter_mat (C_out, K) × col_buf^T (K, OH*OW) → out_mat (C_out, OH*OW)
             where K = kH*kW*C_in
4. Reshape:  out_mat (C_out, OH*OW) → output (OH, OW, C_out)
5. Bias:     output[oh][ow][co] += bias[co]   (if bias exists)
6. Activation: ReLU, etc. (applied element-wise after bias)
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/*
 * im2col: extract sliding patches from input into column buffer.
 *
 * input:    float[H][W][C_in]  — channel-last NHWC layout (N=1 assumed)
 * col_buf:  float[OH*OW][kH*kW*C_in]  — caller-allocated scratch
 *
 * Layout of col_buf row p (patch at output position p=oh*OW+ow):
 *   col_buf[p][kh*(kW*C_in) + kw*C_in + ci] = input[ih][iw][ci]
 *   where ih = oh*stride - pad + kh
 *         iw = ow*stride - pad + kw
 *
 * Out-of-bounds pixels are zero-padded.
 */
void im2col(const float *input, int H, int W, int C_in,
            int kH, int kW, int stride, int pad,
            float *col_buf) {
    int OH = (H + 2*pad - kH) / stride + 1;
    int OW = (W + 2*pad - kW) / stride + 1;
    int col_width = kH * kW * C_in;     /* number of elements per patch */

    /* Zero-initialize: handles padding without conditional writes */
    memset(col_buf, 0, sizeof(float) * OH * OW * col_width);

    for (int oh = 0; oh < OH; oh++) {
        for (int ow = 0; ow < OW; ow++) {
            int p = oh * OW + ow;           /* patch (row) index */
            float *patch_ptr = col_buf + p * col_width;

            for (int kh = 0; kh < kH; kh++) {
                for (int kw = 0; kw < kW; kw++) {
                    int ih = oh * stride - pad + kh;
                    int iw = ow * stride - pad + kw;

                    int q_base = (kh * kW + kw) * C_in; /* col offset for (kh,kw) */

                    if (ih >= 0 && ih < H && iw >= 0 && iw < W) {
                        /* Valid pixel: copy C_in-element row contiguously */
                        const float *in_ptr = input + (ih * W + iw) * C_in;
                        memcpy(patch_ptr + q_base, in_ptr, sizeof(float) * C_in);
                        /* C_in elements are adjacent in memory → one memcpy */
                    }
                    /* else: zero-padding (already zeroed by memset) */
                }
            }
        }
    }
}

/*
 * naive_gemm: C = A * B
 *   A: (M, K), B: (K, N), C: (M, N)  — all row-major.
 *   This is O(M*K*N). In production: replaced by CBLAS sgemm.
 */
void naive_gemm(const float *A, const float *B, float *C,
                int M, int K, int N) {
    for (int m = 0; m < M; m++) {
        for (int n = 0; n < N; n++) {
            float sum = 0.0f;
            for (int k = 0; k < K; k++) {
                sum += A[m * K + k] * B[k * N + n];   /* A[m,k] × B[k,n] */
            }
            C[m * N + n] = sum;
        }
    }
}

/*
 * im2col_conv: full conv via im2col + GEMM.
 *
 * input:   float[H*W*C_in]         — NHWC, N=1
 * filter:  float[C_out*kH*kW*C_in] — layout (C_out, kH, kW, C_in)
 * output:  float[OH*OW*C_out]      — NHWC output, caller-allocated
 * col_buf: float[OH*OW*kH*kW*C_in] — scratch buffer, caller-allocated
 * out_mat: float[C_out*OH*OW]      — GEMM output scratch, caller-allocated
 */
void im2col_conv(const float *input,  int H,  int W,  int C_in,
                 const float *filter, int C_out, int kH, int kW,
                 int stride, int pad,
                 float *col_buf, float *out_mat, float *output) {
    int OH = (H + 2*pad - kH) / stride + 1;
    int OW = (W + 2*pad - kW) / stride + 1;
    int K  = kH * kW * C_in;         /* inner dimension of GEMM */
    int P  = OH * OW;                /* number of patches */

    /* Step 1: im2col — input (H,W,C_in) → col_buf (P, K) */
    im2col(input, H, W, C_in, kH, kW, stride, pad, col_buf);

    /*
     * Step 2: GEMM — filter_mat (C_out, K) × col_buf^T (K, P) = out_mat (C_out, P)
     *
     * filter is already laid out as (C_out, K) in row-major (no reshape needed
     * if filter memory order is C_out outermost, then kH, kW, C_in innermost).
     *
     * col_buf is (P, K). We want filter (C_out, K) × col_buf^T (K, P).
     * Equivalently: out_mat[co][p] = dot(filter[co, :], col_buf[p, :])
     *
     * Calling naive_gemm with B = col_buf transposed requires either
     * transposing col_buf or computing out_mat = col_buf × filter^T then transposing.
     * Here we use: out_mat (C_out, P) = filter_mat (C_out, K) × col_buf^T (K, P)
     * by iterating filter rows against col_buf rows.
     */
    for (int co = 0; co < C_out; co++) {
        for (int p = 0; p < P; p++) {
            float sum = 0.0f;
            const float *filt_row = filter + co * K;   /* filter[co, :] — K elements */
            const float *patch    = col_buf + p * K;   /* col_buf[p, :] — K elements */
            for (int k = 0; k < K; k++) {
                sum += filt_row[k] * patch[k];         /* dot product */
            }
            out_mat[co * P + p] = sum;
        }
    }

    /* Step 3: transpose out_mat (C_out, P) → output (P, C_out) = (OH*OW, C_out) */
    /* output[oh][ow][co] = out_mat[co][oh*OW+ow] */
    for (int co = 0; co < C_out; co++) {
        for (int p = 0; p < P; p++) {
            output[p * C_out + co] = out_mat[co * P + p];
        }
    }
}

/* ----- Demo ----- */
int main(void) {
    int H=6, W=6, C_in=3, C_out=2, kH=3, kW=3, stride=1, pad=0;
    int OH=4, OW=4;
    int K = kH*kW*C_in;   /* 27 */
    int P = OH*OW;         /* 16 */

    /* Build input: input[ih][iw][ci] = (ih*W + iw + 1) + ci*100 */
    float input[6*6*3];
    for (int ih=0; ih<H; ih++)
        for (int iw=0; iw<W; iw++)
            for (int ci=0; ci<C_in; ci++)
                input[(ih*W+iw)*C_in+ci] = (float)(ih*W+iw+1) + ci*100.0f;

    /* Build filter: identity-like — filter[0][1][1][0]=1, all others 0 */
    float filter[2*3*3*3];
    memset(filter, 0, sizeof(filter));
    filter[0*K + 1*kW*C_in + 1*C_in + 0] = 1.0f;  /* filter 0: center pixel ci=0 */
    filter[1*K + 1*kW*C_in + 1*C_in + 1] = 1.0f;  /* filter 1: center pixel ci=1 */

    /* Allocate scratch */
    float col_buf[P*K];
    float out_mat[C_out*P];
    float output[OH*OW*C_out];

    im2col_conv(input, H, W, C_in, filter, C_out, kH, kW,
                stride, pad, col_buf, out_mat, output);

    printf("col_buf shape: (%d, %d)\n", P, K);
    printf("output[0][0][0] = %.1f  (expect center of first patch, ci=0 = 8)\n",
           output[0]);
    printf("output[0][0][1] = %.1f  (expect center of first patch, ci=1 = 108)\n",
           output[1]);
    /* Center of first patch (oh=0,ow=0) in ci=0: input[1][1][0] = 1*6+1+1 = 8  ✓ */

    /* Print col_buf first patch (first row), ci=0 elements only */
    printf("\nFirst patch (oh=0,ow=0), ci=0 portion [0,9,18]:\n  ");
    for (int kh=0; kh<kH; kh++)
        for (int kw=0; kw<kW; kw++)
            printf("%.0f ", col_buf[kh*kW*C_in + kw*C_in + 0]);
    printf("\n");
    /* Expect: 1 2 3 7 8 9 13 14 15 */

    return 0;
}
```

### Python

```python
import math
import numpy as np   # for verification only; core logic uses plain Python

# -----------------------------------------------------------------------
# Pure Python im2col
# -----------------------------------------------------------------------

def im2col(input_data, H, W, C_in, kH, kW, stride=1, pad=0):
    """
    Extract all sliding patches from input into a column matrix.

    Parameters
    ----------
    input_data : list[list[list[float]]]  — shape (H, W, C_in), NHWC
    H, W, C_in : input dimensions
    kH, kW     : kernel spatial size
    stride     : convolution stride (default 1)
    pad        : zero-padding applied to spatial dims (default 0)

    Returns
    -------
    col_buf : list[list[float]]  — shape (OH*OW, kH*kW*C_in)

    Memory layout of each row (patch p at output position (oh, ow)):
      col_buf[p][kh*kW*C_in + kw*C_in + ci] = input[ih][iw][ci]
      where ih = oh*stride - pad + kh
            iw = ow*stride - pad + kw
      (zero if ih or iw is out of range — zero padding)
    """
    OH = (H + 2*pad - kH) // stride + 1
    OW = (W + 2*pad - kW) // stride + 1
    col_width = kH * kW * C_in   # number of elements per patch (27 in our example)

    col_buf = []   # will hold OH*OW rows, each of length col_width

    for oh in range(OH):
        for ow in range(OW):
            patch = []   # one row of col_buf: col_width floats
            for kh in range(kH):
                for kw in range(kW):
                    ih = oh * stride - pad + kh
                    iw = ow * stride - pad + kw
                    for ci in range(C_in):
                        if 0 <= ih < H and 0 <= iw < W:
                            patch.append(input_data[ih][iw][ci])   # valid pixel
                        else:
                            patch.append(0.0)                      # zero pad
            col_buf.append(patch)

    return col_buf   # shape: (OH*OW, kH*kW*C_in)


def matmul(A, B):
    """
    Naive matrix multiply: C = A * B.
    A: (M, K), B: (K, N) → C: (M, N).
    In production: call CBLAS sgemm or numpy.dot.
    """
    M = len(A)
    K = len(A[0])
    N = len(B[0])
    C = [[0.0] * N for _ in range(M)]
    for m in range(M):
        for n in range(N):
            s = 0.0
            for k in range(K):
                s += A[m][k] * B[k][n]
            C[m][n] = s
    return C


def transpose(M):
    """Return the transpose of a 2-D list."""
    rows = len(M)
    cols = len(M[0])
    return [[M[r][c] for r in range(rows)] for c in range(cols)]


def im2col_conv(input_data, H, W, C_in,
                filters, C_out, kH, kW,
                stride=1, pad=0):
    """
    Full convolution via im2col + GEMM.

    Parameters
    ----------
    input_data : list[list[list[float]]]  shape (H, W, C_in)
    filters    : list[list[list[list[float]]]]  shape (C_out, kH, kW, C_in)
    Returns
    -------
    output : list[list[list[float]]]  shape (OH, OW, C_out)
    """
    OH = (H + 2*pad - kH) // stride + 1
    OW = (W + 2*pad - kW) // stride + 1
    K  = kH * kW * C_in   # inner GEMM dimension

    # Step 1: im2col → col_buf shape (OH*OW, K) = (16, 27)
    col_buf = im2col(input_data, H, W, C_in, kH, kW, stride, pad)

    # Step 2: flatten filters → filter_mat shape (C_out, K) = (2, 27)
    filter_mat = []
    for co in range(C_out):
        row = []
        for kh in range(kH):
            for kw in range(kW):
                for ci in range(C_in):
                    row.append(filters[co][kh][kw][ci])
        filter_mat.append(row)

    # Step 3: GEMM — filter_mat (C_out, K) × col_buf^T (K, OH*OW)
    #         result out_mat shape (C_out, OH*OW) = (2, 16)
    col_buf_T = transpose(col_buf)                 # (K, OH*OW)
    out_mat = matmul(filter_mat, col_buf_T)        # (C_out, OH*OW)

    # Step 4: reshape out_mat (C_out, OH*OW) → output (OH, OW, C_out)
    output = [[[0.0] * C_out for _ in range(OW)] for _ in range(OH)]
    for co in range(C_out):
        for p in range(OH * OW):
            oh = p // OW
            ow = p % OW
            output[oh][ow][co] = out_mat[co][p]

    return output


def naive_conv(input_data, H, W, C_in,
               filters, C_out, kH, kW,
               stride=1, pad=0):
    """
    Naive 7-loop convolution — reference implementation for verification.
    """
    OH = (H + 2*pad - kH) // stride + 1
    OW = (W + 2*pad - kW) // stride + 1
    output = [[[0.0] * C_out for _ in range(OW)] for _ in range(OH)]

    for oh in range(OH):
        for ow in range(OW):
            for co in range(C_out):
                s = 0.0
                for kh in range(kH):
                    for kw in range(kW):
                        for ci in range(C_in):
                            ih = oh * stride - pad + kh
                            iw = ow * stride - pad + kw
                            if 0 <= ih < H and 0 <= iw < W:
                                s += input_data[ih][iw][ci] * filters[co][kh][kw][ci]
                output[oh][ow][co] = s
    return output


# -----------------------------------------------------------------------
# Demo
# -----------------------------------------------------------------------

def make_input(H, W, C_in):
    """input[ih][iw][ci] = (ih*W + iw + 1) + ci*100"""
    return [[[float(ih*W + iw + 1 + ci*100) for ci in range(C_in)]
             for iw in range(W)]
            for ih in range(H)]


def make_identity_filters(C_out, kH, kW, C_in):
    """Filter co picks out center pixel of channel co (for easy verification)."""
    filters = [[[[0.0] * C_in for _ in range(kW)]
                for _ in range(kH)]
               for _ in range(C_out)]
    for co in range(C_out):
        filters[co][kH//2][kW//2][co] = 1.0   # center pixel, channel co
    return filters


if __name__ == "__main__":
    H, W, C_in  = 6, 6, 3
    C_out       = 2
    kH, kW      = 3, 3
    stride, pad = 1, 0
    OH, OW      = 4, 4
    K           = kH * kW * C_in   # 27

    input_data = make_input(H, W, C_in)
    filters    = make_identity_filters(C_out, kH, kW, C_in)

    # im2col
    col_buf = im2col(input_data, H, W, C_in, kH, kW, stride, pad)
    print(f"col_buf shape: ({len(col_buf)}, {len(col_buf[0])})  expect (16, 27)")

    # First patch (oh=0, ow=0), ci=0 portion (indices 0, 3, 6, 9, 12, 15, 18, 21, 24)
    ci0_vals = [col_buf[0][kh*kW*C_in + kw*C_in + 0]
                for kh in range(kH) for kw in range(kW)]
    print(f"Patch 0, ci=0 portion: {ci0_vals}")
    # Expect: [1,2,3,7,8,9,13,14,15] — top-left 3x3 of input channel 0

    # Second patch (oh=0, ow=1) — note overlap with patch 0
    ci0_p1 = [col_buf[1][kh*kW*C_in + kw*C_in + 0]
               for kh in range(kH) for kw in range(kW)]
    print(f"Patch 1, ci=0 portion: {ci0_p1}")
    # Expect: [2,3,4,8,9,10,14,15,16] — overlaps with patch 0 (pixels 2,3,8,9,14,15)

    # Memory amplification
    input_floats  = H * W * C_in
    col_buf_floats = OH * OW * K
    print(f"\nInput size:   {input_floats} floats ({input_floats*4} bytes)")
    print(f"col_buf size: {col_buf_floats} floats ({col_buf_floats*4} bytes)")
    print(f"Memory amplification: {col_buf_floats/input_floats:.1f}x")

    # Full conv via im2col + GEMM
    output_im2col = im2col_conv(input_data, H, W, C_in,
                                filters, C_out, kH, kW, stride, pad)

    # Reference: naive 7-loop conv
    output_naive  = naive_conv(input_data, H, W, C_in,
                               filters, C_out, kH, kW, stride, pad)

    # Verify agreement
    max_diff = 0.0
    for oh in range(OH):
        for ow in range(OW):
            for co in range(C_out):
                diff = abs(output_im2col[oh][ow][co] - output_naive[oh][ow][co])
                max_diff = max(max_diff, diff)
    print(f"\nMax diff between im2col and naive: {max_diff:.6f}  (expect 0.0)")

    # Print a few output values
    print("\nim2col output[0][0] (first spatial pos):", output_im2col[0][0])
    print("Naive  output[0][0]:", output_naive[0][0])
    # Filter 0 picks center pixel (kh=1,kw=1) of ci=0 → input[1][1][0] = 1*6+1+1 = 8
    # Filter 1 picks center pixel (kh=1,kw=1) of ci=1 → input[1][1][1] = 8+100 = 108

    # Show output shape
    print(f"\nOutput shape: ({len(output_im2col)}, {len(output_im2col[0])}, "
          f"{len(output_im2col[0][0])})  expect (4, 4, 2)")
```

---

## 6. Dry Run

### im2col for 3×3 Input, Filter 2×2, Stride 1 (Smaller Example)

To keep numbers manageable, trace a 3×3 input, 2×2 filter, 1-channel version:

```
Input (3×3, C_in=1):
  [1, 2, 3]
  [4, 5, 6]
  [7, 8, 9]

Filter (C_out=1, 2×2, C_in=1):
  [1, 0]
  [0, 1]
  (extracts diagonal sum of each 2×2 patch)

Stride=1, Pad=0 → OH=(3-2)/1+1=2, OW=2
K = 2*2*1 = 4, P = 2*2 = 4

=== Patch extraction (im2col) ===

Patch p=0 (oh=0,ow=0): input rows 0-1, cols 0-1
  q=0: kh=0,kw=0,ci=0 → input[0][0] = 1
  q=1: kh=0,kw=1,ci=0 → input[0][1] = 2
  q=2: kh=1,kw=0,ci=0 → input[1][0] = 4
  q=3: kh=1,kw=1,ci=0 → input[1][1] = 5
  col_buf[0] = [1, 2, 4, 5]

Patch p=1 (oh=0,ow=1): input rows 0-1, cols 1-2
  q=0: input[0][1] = 2   ← shared with patch 0!
  q=1: input[0][2] = 3
  q=2: input[1][1] = 5   ← shared with patch 0!
  q=3: input[1][2] = 6
  col_buf[1] = [2, 3, 5, 6]

Patch p=2 (oh=1,ow=0): input rows 1-2, cols 0-1
  q=0: input[1][0] = 4
  q=1: input[1][1] = 5
  q=2: input[2][0] = 7
  q=3: input[2][1] = 8
  col_buf[2] = [4, 5, 7, 8]

Patch p=3 (oh=1,ow=1): input rows 1-2, cols 1-2
  q=0: input[1][1] = 5   ← shared with patches 1 and 2!
  q=1: input[1][2] = 6
  q=2: input[2][1] = 8
  q=3: input[2][2] = 9
  col_buf[3] = [5, 6, 8, 9]

col_buf (4×4):
  [1, 2, 4, 5]   ← patch 0
  [2, 3, 5, 6]   ← patch 1
  [4, 5, 7, 8]   ← patch 2
  [5, 6, 8, 9]   ← patch 3

filter_mat (1×4): [1, 0, 0, 1]   ← flattened [1,0;0,1]

=== GEMM: filter_mat (1,4) × col_buf^T (4,4) = out_mat (1,4) ===

out_mat[0][p] = dot([1,0,0,1], col_buf[p])
  p=0: 1*1 + 0*2 + 0*4 + 1*5 = 1+5 = 6
  p=1: 1*2 + 0*3 + 0*5 + 1*6 = 2+6 = 8
  p=2: 1*4 + 0*5 + 0*7 + 1*8 = 4+8 = 12
  p=3: 1*5 + 0*6 + 0*8 + 1*9 = 5+9 = 14

out_mat = [[6, 8, 12, 14]]
Reshape to (2, 2, 1):
  output[0][0][0] = 6
  output[0][1][0] = 8
  output[1][0][0] = 12
  output[1][1][0] = 14

Verify with direct conv (diagonal filter → sum of top-left and bottom-right):
  (0,0): input[0][0]+input[1][1] = 1+5 = 6   ✓
  (0,1): input[0][1]+input[1][2] = 2+6 = 8   ✓
  (1,0): input[1][0]+input[2][1] = 4+8 = 12  ✓
  (1,1): input[1][1]+input[2][2] = 5+9 = 14  ✓
```

### Pixel Duplication Count

```
Input pixel input[1][1] = 5 appears in patches:
  p=0 (oh=0,ow=0): q=3 (kh=1,kw=1)
  p=1 (oh=0,ow=1): q=2 (kh=1,kw=0)
  p=2 (oh=1,ow=0): q=1 (kh=0,kw=1)
  p=3 (oh=1,ow=1): q=0 (kh=0,kw=0)

Pixel 5 appears 4 times = kH*kW = 2*2 times  (with stride=1)

General rule: pixel input[ih][iw] appears in patches for every (oh,ow) such that:
  oh = ih - kh   (for some kh in [0, kH-1] with oh in [0, OH-1])
  ow = iw - kw   (for some kw in [0, kW-1] with ow in [0, OW-1])
Count = kH * kW (for stride=1 pixels not near borders)
```

---

## 7. Complexity Analysis

### FLOP Counts

```
Let:
  H, W = input spatial dims
  C_in = input channels
  C_out = output channels
  kH, kW = kernel size
  OH = (H - kH)/stride + 1  ≈ H/stride
  OW = (W - kW)/stride + 1  ≈ W/stride

FLOPs for both naive and im2col+GEMM are identical (same computation):
  FLOPs = 2 * C_out * OH * OW * kH * kW * C_in
  (factor 2: one multiply and one add per element of GEMM)

For our example (H=W=6, C_in=3, C_out=2, kH=kW=3, OH=OW=4, stride=1):
  FLOPs = 2 * 2 * 4 * 4 * 3 * 3 * 3 = 2592

For ResNet-50 conv1 (H=W=112, C_in=3, C_out=64, kH=kW=7, stride=2):
  OH = OW = 56
  FLOPs = 2 * 64 * 56 * 56 * 7 * 7 * 3 ≈ 236M per image
```

### Memory Access Comparison

```
+---------------------+------------------+------------------------------------+
| Method              | col_buf Memory   | Cache Behavior                     |
+---------------------+------------------+------------------------------------+
| Naive 7-loop        | None             | Irregular: strides in kH, kW loops |
|                     |                  | Input accessed in non-sequential   |
|                     |                  | order → many cache misses          |
+---------------------+------------------+------------------------------------+
| im2col + GEMM       | OH*OW*kH*kW*C_in | im2col: sequential write           |
|                     | (kH*kW)x input   | GEMM: sequential read/write        |
|                     |                  | GEMM inner loop = pure dot product |
|                     |                  | → fits cache tiles perfectly       |
+---------------------+------------------+------------------------------------+

Cache efficiency:
  Naive:        The inner loops over kh, kw cause input[ih*W+iw] to jump by
                W*C_in bytes between kw steps and (stride+1)*W*C_in between kh.
                For large W (e.g., 224) this easily exceeds L1 cache size.

  im2col GEMM:  GEMM accesses filter_mat row (size K*4 bytes) and col_buf column
                (size K*4 bytes) repeatedly. For K=kH*kW*C_in=75 (5x5x3),
                both fit in 300 bytes — well within 32KB L1 cache.
                Tiled GEMM processes (M_tile × N_tile) output blocks, keeping
                all needed data in L1/L2 during the inner K loop.

Rule of thumb:
  Naive is competitive when K is small (1x1 convolutions, depthwise conv)
  or when col_buf would be too large for embedded memory budgets.
```

### Memory Overhead Breakdown

```
Our 6×6×3 → 4×4×2 convolution example:
  Input:              6×6×3 = 108 floats = 432 bytes
  col_buf:           16×27  = 432 floats = 1728 bytes   (4.0× amplification)
  filter_mat:         2×27  =  54 floats = 216 bytes
  out_mat (GEMM out): 2×16  =  32 floats = 128 bytes
  output:            4×4×2  =  32 floats = 128 bytes

Larger example — VGG-16 conv3_1 (H=W=112, C_in=128, C_out=256, k=3):
  Input:      112×112×128 = 1,605,632 floats = 6.4 MB
  col_buf:   110×110×1152 = 13,939,200 floats = 55.8 MB   (8.7× amplification)
  → col_buf alone is larger than input!

Strategies to manage col_buf size:
  1. Tiled im2col (used in TFLite on embedded):
     Process output in tiles of N_tile rows at a time.
     col_buf size = N_tile * kH * kW * C_in (fits in SRAM).
  2. KGEMM / implicit GEMM (CUTLASS, XNNPACK):
     Never materialize col_buf. Instead, the GEMM kernel reads input
     directly using the im2col index mapping as a custom data iterator.
     Memory overhead: O(1) extra space; performance competitive with explicit im2col.
  3. Depthwise + pointwise (MobileNet):
     Depthwise conv has no channel mixing → no im2col needed for k×k step.
     Pointwise (1×1) conv has K=C_in, no spatial expansion → tiny col_buf.
```

---

## 8. Follow-up / Optimization

### Q: What is KGEMM / Implicit GEMM?

```
KGEMM (NVIDIA CUTLASS, XNNPACK) eliminates the col_buf allocation entirely.

Standard im2col+GEMM:
  Phase 1 (im2col): materialize col_buf in memory.
  Phase 2 (GEMM): read filter_mat and col_buf, write output.
  col_buf touches memory twice: written in Phase 1, read in Phase 2.

Implicit GEMM:
  Fuse Phase 1 into the GEMM kernel.
  The inner loop of GEMM reads filter_mat[co][k] × col_buf[p][k],
  where col_buf[p][k] is computed on-the-fly as:
    → compute (oh,ow) from p,  (kh,kw,ci) from k
    → return input[oh*stride+kh][ow*stride+kw][ci]

  Memory: O(1) extra (no col_buf).
  Performance: usually within 5% of explicit im2col for conv layers
               because col_buf reads are still cached at the GEMM tile level.
```

### Q: When is naive convolution better?

```
1x1 convolutions (kH=kW=1):
  im2col gives col_buf shape (OH*OW, C_in) — no duplication, no memory overhead.
  Naive and im2col+GEMM are equivalent. Some frameworks skip im2col for 1×1 convs.

Depthwise separable convolution (MobileNet, EfficientNet):
  Each input channel is convolved by its own 1-channel filter (no cross-channel mixing).
  C_out = C_in = C,  filter shape = (C, kH, kW, 1).
  GEMM reduction is trivial (inner dim = kH*kW, batch = C).
  Dedicated depthwise kernels (e.g., NEON vmlaq_f32 with loop unrolling)
  outperform im2col+GEMM by 2-3× on mobile hardware.

Very large kernels (kH=kW=15, old-style networks):
  col_buf size = OH*OW*225*C_in → may not fit in embedded SRAM.
  Tiled im2col or Winograd convolution is preferred.
```

### Q: What is Winograd Convolution?

```
Winograd F(2×2, 3×3) reduces a 3×3 convolution to 4 multiplications instead of 9
(for a 2×2 output tile), at the cost of extra additions and data transformations.

Speedup factor: 9/4 = 2.25× fewer multiplications (MULs are expensive, ADDs are fast).
Used in: XNNPACK, ARM Compute Library, TFLite GPU for 3×3 convolutions.

Not used when: stride > 1, C_in < 32 (transform overhead dominates), or 1×1 conv.

Algorithm sketch for F(2×2, 3×3):
  1. Transform input tile (4×4) → D (4×4 matrix) using fixed transform AT.
  2. Transform filter (3×3) → G (4×4 matrix) using fixed transform G_mat.
  3. Element-wise product: M = D ⊙ G  (4×4 multiplications).
  4. Transform output: out_tile = AT * M * A  (fixed transform AT, A).
  Result: 4-element output (2×2) from 4 multiplications instead of 9.
```

---

## 9. Connection to Production Code

**TFLite `im2col_utils.h`:**

```cpp
// Simplified from tensorflow/lite/kernels/internal/optimized/im2col_utils.h
// The actual code handles multiple data types via templates and is
// further specialized for ARM NEON and x86 AVX2.

template <typename T>
void Im2col(const ConvParams& params,
            const RuntimeShape& input_shape,  const T* input_data,
            const RuntimeShape& filter_shape,
            const RuntimeShape& output_shape, T* im2col_data) {

  const int stride_h = params.stride_height;
  const int stride_w = params.stride_width;
  const int pad_h    = params.padding_values.height;
  const int pad_w    = params.padding_values.width;

  const int batches  = MatchingDim(input_shape, 0, output_shape, 0);
  const int in_h     = input_shape.Dims(1);
  const int in_w     = input_shape.Dims(2);
  const int depth    = input_shape.Dims(3);           // C_in
  const int filter_h = filter_shape.Dims(1);
  const int filter_w = filter_shape.Dims(2);
  const int out_h    = output_shape.Dims(1);
  const int out_w    = output_shape.Dims(2);

  int buffer_id = 0;
  for (int b = 0; b < batches; ++b) {
    for (int out_y = 0; out_y < out_h; ++out_y) {          // oh
      for (int out_x = 0; out_x < out_w; ++out_x) {        // ow
        for (int filter_y = 0; filter_y < filter_h; ++filter_y) {    // kh
          for (int filter_x = 0; filter_x < filter_w; ++filter_x) {  // kw
            int in_x = out_x * stride_w - pad_w + filter_x;
            int in_y = out_y * stride_h - pad_h + filter_y;
            // Copy C_in values (depth) or write zeros for padding
            if ((unsigned)in_x < (unsigned)in_w &&
                (unsigned)in_y < (unsigned)in_h) {
              memcpy(im2col_data + buffer_id,
                     input_data + Offset(input_shape, b, in_y, in_x, 0),
                     depth * sizeof(T));
            } else {
              memset(im2col_data + buffer_id, 0, depth * sizeof(T));
            }
            buffer_id += depth;   // advance by C_in elements (innermost axis)
          }
        }
      }
    }
  }
}
```

Key design decisions in the production code:
- **C_in innermost loop unrolled as `memcpy`**: since input data is NHWC (channel-last), the C_in dimension is contiguous in memory — a single `memcpy(depth * sizeof(T))` copies all input channels for one (kh, kw) position in one cache-friendly burst.
- **Padding via branch on `(unsigned)in_x < (unsigned)in_w`**: casting to `unsigned` converts negative in_x/in_y to large positive values, making a single unsigned comparison handle both the negative-index case (padding) and the out-of-bounds case simultaneously.
- **GEMM after im2col**: TFLite calls `optimized_ops::MatrixBatchVectorMultiplyAccumulate` (for CPU) or `tflite::gpu::CL::Conv2D` (for GPU). On ARM it calls into `ruy::Mul` which dispatches to NEON-optimized GEMM kernels.
- **XNNPACK implicit GEMM**: when XNNPACK is enabled (default on Android/iOS), TFLite bypasses explicit im2col entirely and uses XNNPACK's `xnn_run_operator` which implements fused implicit-GEMM convolution. Memory savings: 4-9× reduction in working memory for embedded inference.
- **80-90% of FLOPs**: in a ResNet-50 forward pass, convolution layers account for ~4 billion of the ~4.1 billion total FLOPs. im2col + GEMM keeps those layers at 75-90% of peak hardware throughput, which is why inference time is dominated by memory bandwidth rather than compute on modern mobile SoCs.
