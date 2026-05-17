# Q48 — Summed Area Table (Integral Image) and O(1) Rectangle Sum

**Difficulty:** Medium
**Topic:** Summed Area Table, integral image, O(1) rectangle sum, Viola-Jones, HOG
**Source:** OpenCV `modules/imgproc/src/integral.cpp` — `integral()`; used in Viola-Jones face detection, HOG feature computation, NMS pre-processing, tiled box filter

---

## 1. Problem Statement

Given a 4×4 grayscale image with pixel values:

```
img =
  1  2  3  4
  5  6  7  8
  1  2  3  4
  5  6  7  8
```

1. Build the Summed Area Table (SAT) for this image.
2. Answer the following three rectangle sum queries using the SAT:
   - Query A: rows 0-1, cols 0-1  (top-left 2×2 block)
   - Query B: rows 1-2, cols 1-3  (middle 2×3 block)
   - Query C: rows 0-3, cols 0-3  (entire image)
3. Implement `build_sat(img, H, W, sat)` and `query_rect(sat, r1, c1, r2, c2)` in C and Python.
4. Extend: implement `build_squared_sat` for variance computation (σ² = E[X²] − E[X]²).
5. Show how Viola-Jones uses the SAT to evaluate Haar features in O(1).
6. Prove the rectangle-sum formula `A + D − B − C` using inclusion-exclusion.

### Constraints

- Image size: H rows × W cols, pixel values in [0, 255] (uint8).
- SAT values fit in int32 for images up to 4096×4096 at 8-bit depth.
- Squared SAT values fit in int64 (uint8² = 65025; 4096×4096×65025 < 2^63).
- Query indices are 0-based: `(r1, c1)` is the top-left corner, `(r2, c2)` the bottom-right (inclusive).
- SAT is padded with a sentinel row and column of zeros to eliminate boundary checks.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│                  SAT BUILD + QUERY PIPELINE                      │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   image[H][W] (uint8)                                            │
│         │                                                        │
│         ▼                                                        │
│   ┌──────────────────────────┐  ONE-TIME O(H*W) PASS            │
│   │  build_sat()             │                                   │
│   │  row prefix + col prefix │                                   │
│   │  recurrence:             │                                   │
│   │  S[r][c] = img[r][c]     │                                   │
│   │   + S[r-1][c]+S[r][c-1]  │                                   │
│   │   - S[r-1][c-1]          │                                   │
│   └──────────┬───────────────┘                                   │
│              ▼                                                   │
│        sat[H][W] (int32)                                         │
│              │                                                   │
│              │  REUSED MANY TIMES                                │
│              ▼                                                   │
│   ┌──────────────────────────┐  PER-QUERY O(1)                  │
│   │ query_rect(r1,c1,r2,c2)  │                                   │
│   │  4 lookups: A,B,C,D      │                                   │
│   │  return D - B - C + A    │                                   │
│   └──────────┬───────────────┘                                   │
│              ▼                                                   │
│      rectangle sum                                               │
│                                                                  │
│  Downstream: Viola-Jones Haar features, HOG cells,               │
│              variance, box filter, fast NMS                      │
└──────────────────────────────────────────────────────────────────┘
```

### What is a Summed Area Table?

A Summed Area Table (also called an integral image) is a data structure that allows computing the sum of any rectangular sub-region of an image in exactly four memory accesses, regardless of the rectangle's size.

Without a SAT, summing a rectangle of height h and width w requires h×w additions. With a SAT, every query costs exactly 3 additions and 1 subtraction.

```
Naive rectangle sum over an r×c block:
  Cost = r * c operations   (O(r*c), can be O(mn) in worst case)

SAT rectangle sum:
  Cost = 4 lookups + 3 arithmetic ops   (O(1) always)

This is the key speedup: build once in O(mn), query in O(1).
```

### SAT Definition

For a 0-indexed image `img[r][c]` of size H×W, the SAT is defined as:

```
SAT[r][c] = sum of all pixels in the rectangle from (0,0) to (r,c) inclusive

         r   c
SAT[r][c] = Σ   Σ  img[i][j]
        i=0 j=0
```

### Recurrence Relation (Build Formula)

```
SAT[r][c] = img[r][c] + SAT[r-1][c] + SAT[r][c-1] - SAT[r-1][c-1]

Intuition:
  SAT[r-1][c]   = sum of rectangle (0,0)→(r-1,c)
  SAT[r][c-1]   = sum of rectangle (0,0)→(r,c-1)
  SAT[r-1][c-1] = sum of rectangle (0,0)→(r-1,c-1)  ← counted twice, subtract once
  img[r][c]     = the current pixel

Boundary: SAT[-1][c] = SAT[r][-1] = 0 (sentinel row/column)
```

### Rectangle Query Formula

To query the sum of pixels in rectangle from `(r1,c1)` to `(r2,c2)` (inclusive):

```
Let A = SAT[r1-1][c1-1]   (top-left corner, outside the query rect)
    B = SAT[r1-1][c2]     (above the query rect, full width)
    C = SAT[r2][c1-1]     (left of query rect, full height)
    D = SAT[r2][c2]       (full rectangle from origin)

RectSum(r1,c1,r2,c2) = D - B - C + A

With 1-indexed SAT padded by a sentinel zero row and column:
  A = SAT[r1][c1]    (where SAT is 1-indexed and SAT[0][*] = SAT[*][0] = 0)
  B = SAT[r1][c2+1]
  C = SAT[r2+1][c1]
  D = SAT[r2+1][c2+1]
```

---

## 3. Visual Walkthrough

### Step 1: The Input Image

```
Row\Col  c=0  c=1  c=2  c=3
  r=0  [  1    2    3    4 ]
  r=1  [  5    6    7    8 ]
  r=2  [  1    2    3    4 ]
  r=3  [  5    6    7    8 ]

Column sums:  12   16   20   24   → total = 72
Row sums:     10   26   10   26   → total = 72
```

### Step 2: Build the SAT Row by Row

Use the recurrence: `SAT[r][c] = img[r][c] + SAT[r-1][c] + SAT[r][c-1] - SAT[r-1][c-1]`

```
Start: all border values are 0 (sentinel).

Row r=0:
  SAT[0][0] = 1 + 0 + 0 - 0 = 1
  SAT[0][1] = 2 + 0 + 1 - 0 = 3
  SAT[0][2] = 3 + 0 + 3 - 0 = 6
  SAT[0][3] = 4 + 0 + 6 - 0 = 10

Row r=1:
  SAT[1][0] = 5 + SAT[0][0] + 0     - 0         = 5 + 1 = 6
  SAT[1][1] = 6 + SAT[0][1] + SAT[1][0] - SAT[0][0]
            = 6 + 3          + 6         - 1         = 14
  SAT[1][2] = 7 + SAT[0][2] + SAT[1][1] - SAT[0][1]
            = 7 + 6          + 14        - 3         = 24
  SAT[1][3] = 8 + SAT[0][3] + SAT[1][2] - SAT[0][2]
            = 8 + 10         + 24        - 6         = 36

Row r=2:
  SAT[2][0] = 1 + SAT[1][0] + 0     - 0         = 1 + 6 = 7
  SAT[2][1] = 2 + SAT[1][1] + SAT[2][0] - SAT[1][0]
            = 2 + 14         + 7         - 6         = 17
  SAT[2][2] = 3 + SAT[1][2] + SAT[2][1] - SAT[1][1]
            = 3 + 24         + 17        - 14        = 30
  SAT[2][3] = 4 + SAT[1][3] + SAT[2][2] - SAT[1][2]
            = 4 + 36         + 30        - 24        = 46

Row r=3:
  SAT[3][0] = 5 + SAT[2][0] + 0     - 0         = 5 + 7 = 12
  SAT[3][1] = 6 + SAT[2][1] + SAT[3][0] - SAT[2][0]
            = 6 + 17         + 12        - 7         = 28
  SAT[3][2] = 7 + SAT[2][2] + SAT[3][1] - SAT[2][1]
            = 7 + 30         + 28        - 17        = 48
  SAT[3][3] = 8 + SAT[2][3] + SAT[3][2] - SAT[2][2]
            = 8 + 46         + 48        - 30        = 72
```

### Completed SAT

```
SAT =
  Row\Col  c=0  c=1  c=2  c=3
    r=0  [  1    3    6   10 ]
    r=1  [  6   14   24   36 ]
    r=2  [  7   17   30   46 ]
    r=3  [ 12   28   48   72 ]

Verification: SAT[3][3] = 72 = sum of all pixels  ✓
```

### State-Evolution Diagram: Building SAT Cell by Cell

```
Step 1: image           Step 2: r=0 row prefix only
[1 2 3 4]               [1 3 6 10]
[5 6 7 8]               [_ _ _ _ ]
[1 2 3 4]               [_ _ _ _ ]
[5 6 7 8]               [_ _ _ _ ]

Step 3: r=1 row done    Step 4: r=2 row done
[1  3  6  10]           [1  3  6  10]
[6 14 24  36]           [6 14 24  36]
[_  _  _  _ ]           [7 17 30  46]
[_  _  _  _ ]           [_  _  _  _ ]

Step 5: r=3 (final SAT)
[ 1  3  6  10]
[ 6 14 24  36]
[ 7 17 30  46]
[12 28 48  72]   <- SAT[3][3]=72 = total of all 16 pixels ✓

Each cell uses three already-computed neighbours:
                  c-1     c
              r-1  ◇──────◆ (above)
                   │      │
              r    ◆──────● (current = img + above + left - diag)
                  (left)
```

### Inclusion-Exclusion with 4 Colored Corner Markers

```
Query rectangle (r1=1, c1=1, r2=2, c2=3) — the "middle 2x3 block":

           c=0     c=1     c=2     c=3
        +-------+-------+-------+-------+
   r=0  |   1   |   3   |   6   |  10   |
        |       |       |       |       |
        |       |   ▲A=1| ─ ─ ─ |   ▲B=10
        +-------+-------+ ─ ─ ─ + ─ ─ ─ +
   r=1  |   6   |   14  | XX 24 | XX 36 |
        |       |       | XXXXX | XXXXX |   X = QUERY RECT
        |       |       | XXXXX | XXXXX |
        +-------+-------+-------+-------+
   r=2  |   7   | ▲C=7  | XX 30 | ▲D=46 |
        |       |       | XXXXX | XXXXX |
        |       |       | XXXXX | XXXXX |
        +-------+-------+-------+-------+
   r=3  |  12   |  28   |  48   |  72   |
        +-------+-------+-------+-------+

Markers:  A = SAT[r1-1][c1-1]   (top-left, OUTSIDE the rect)  =  1
          B = SAT[r1-1][c2  ]   (above the rect, full width)  = 10
          C = SAT[r2  ][c1-1]   (left of rect, full height)   =  7
          D = SAT[r2  ][c2  ]   (full prefix incl. rect)      = 46

Sum  = D - B - C + A = 46 - 10 - 7 + 1 = 30
       \_/   \_/  \_/  \_/
        big   strip strip  add back the
        prefix above left  double-subtracted corner

Verify: img[1][1..3] + img[2][1..3]
      = (6+7+8) + (2+3+4) = 21 + 9 = 30  ✓
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ One O(H*W) preprocessing pass turns ANY rectangle   │
│ sum into 4 lookups + 3 adds — independent of rect   │
│ size. This is the foundation of Viola-Jones, HOG,   │
│ and constant-time box filtering.                    │
└─────────────────────────────────────────────────────┘
```

### Step-by-Step Trace Table (SAT Build, Row 1)

```
| (r,c) | img | row_sum | sat[r-1][c] | new sat[r][c] |
|-------|-----|---------|-------------|---------------|
| (1,0) |  5  |    5    |     1       |  5+1   =  6   |
| (1,1) |  6  |   11    |     3       | 11+3   = 14   |
| (1,2) |  7  |   18    |     6       | 18+6   = 24   |
| (1,3) |  8  |   26    |    10       | 26+10  = 36   |
```

### Mini-Example: 3x3 Image

```
img =                  SAT =
[ 1  2  3 ]            [ 1  3  6 ]
[ 4  5  6 ]            [ 5 12 21 ]
[ 7  8  9 ]            [12 27 45 ]

Total = 45 = SAT[2][2]  ✓

Query bottom-right 2x2 (r1=1,c1=1,r2=2,c2=2):
  A = SAT[0][0] = 1
  B = SAT[0][2] = 6
  C = SAT[2][0] = 12
  D = SAT[2][2] = 45
  Sum = 45 - 6 - 12 + 1 = 28
  Verify: 5+6+8+9 = 28  ✓
```

### Edge Cases

**Single-pixel rectangle (r1=r2, c1=c2):** Degenerates to one pixel.
For pixel (2,1):
```
A = SAT[1][0] = 6
B = SAT[1][1] = 14
C = SAT[2][0] = 7
D = SAT[2][1] = 17
Sum = 17 - 14 - 7 + 6 = 2 = img[2][1] ✓
```
The formula still uses 4 corners, just collapsed to a 1×1 region.

**Query at image edge (r1=0 or c1=0):** The "outside" corners (A, B, or C)
fall to the sentinel row/column where SAT == 0:
```
Query top row (r1=0, c1=0, r2=0, c2=3):
  A = sentinel = 0
  B = sentinel = 0
  C = sentinel = 0
  D = SAT[0][3] = 10
  Sum = 10 - 0 - 0 + 0 = 10 = 1+2+3+4 ✓
```
This is why production code allocates `(H+1) × (W+1)` SAT with a zero
border — eliminates all `if (r1 > 0)` boundary checks.

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Padding the SAT with a sentinel row/column of zeros │
│ removes ALL boundary conditionals — every query is  │
│ exactly 4 unconditional memory reads.               │
└─────────────────────────────────────────────────────┘
```

### Comparison Table: Rectangle/Convolution Sum Methods

```
| Method            | Build      | Query       | Memory     | Best For      |
|-------------------|------------|-------------|------------|---------------|
| Naive sum         | none       | O(rect)     | O(1)       | rare queries, |
|                   |            | O(k^2)      |            | tiny rect     |
| Sliding window    | none       | O(k) amort. | O(1)       | fixed kernel  |
|   (running sum)   |            |             |            | size, scan    |
| SAT (this Q)      | O(H*W)     | O(1)        | O(H*W)     | many queries, |
|                   |            | 4 lookups   |            | varying sizes |
| FFT box filter    | O(HW logHW)| O(HW)/img   | O(H*W)     | very large k, |
|                   |            |             |            | float kernels |
| Separable conv    | none       | O(H*W*k)    | O(H*W)     | Gaussian etc. |
|                   |            |             |            | (rank-1)      |
| Box w/ recursive  | none       | O(H*W)      | O(H*W)     | uniform box   |
|   row+col prefix  |            | per filter  |            | filter only   |

Break-even (SAT vs naive): if you query > ~5 rects per pixel of the image,
SAT pays for itself. Viola-Jones queries ~200 rects per detection window.
```

### Step 3: Answering Rectangle Queries

**Inclusion-exclusion geometry (why A+D-B-C works):**

```
          c1-1   c1        c2
           |      |         |
  r1-1 ----+------+---------+
           | [A]  |  [B-A]  |
  r1  -----+------+---------+
           |      |         |
           |[C-A] | QUERY   |
           |      |  RECT   |
  r2  -----+------+---------+

  D = SAT[r2][c2]  = A + (B-A) + (C-A) + QUERY = B + C - A + QUERY
  ⟹ QUERY = D - B - C + A   ✓
```

**Query A: rows 0-1, cols 0-1 (2×2 top-left)**

```
r1=0, c1=0, r2=1, c2=1
A = SAT[r1-1][c1-1] = SAT[-1][-1] = 0   (sentinel)
B = SAT[r1-1][c2]   = SAT[-1][1]  = 0   (sentinel)
C = SAT[r2][c1-1]   = SAT[1][-1]  = 0   (sentinel)
D = SAT[r2][c2]     = SAT[1][1]   = 14

Sum = D - B - C + A = 14 - 0 - 0 + 0 = 14

Verify by hand: 1+2+5+6 = 14  ✓
```

**Query B: rows 1-2, cols 1-3 (2×3 middle block)**

```
r1=1, c1=1, r2=2, c2=3
A = SAT[r1-1][c1-1] = SAT[0][0] = 1
B = SAT[r1-1][c2]   = SAT[0][3] = 10
C = SAT[r2][c1-1]   = SAT[2][0] = 7
D = SAT[r2][c2]     = SAT[2][3] = 46

Sum = D - B - C + A = 46 - 10 - 7 + 1 = 30

Verify by hand: 6+7+8 + 2+3+4 = 21+9 = 30  ✓
```

**Query C: rows 0-3, cols 0-3 (entire image)**

```
r1=0, c1=0, r2=3, c2=3
A = SAT[-1][-1] = 0  (sentinel)
B = SAT[-1][3]  = 0  (sentinel)
C = SAT[3][-1]  = 0  (sentinel)
D = SAT[3][3]   = 72

Sum = 72 - 0 - 0 + 0 = 72

Verify: sum of all pixels = (1+2+3+4)*2 + (5+6+7+8)*2 = 20 + 52 = 72  ✓
```

---

## 4. Approach and Algorithm

### Build Phase

```
Algorithm build_sat(img, H, W) → sat[H][W]:
  for r in 0..H-1:
    row_sum = 0
    for c in 0..W-1:
      row_sum += img[r][c]              ← running row prefix sum
      if r == 0:
        sat[r][c] = row_sum
      else:
        sat[r][c] = row_sum + sat[r-1][c]  ← add column prefix from above

Why this variant works:
  row_sum at (r,c) = Σ_{j=0}^{c} img[r][j]   (row prefix)
  sat[r-1][c]      = Σ_{i=0}^{r-1} Σ_{j=0}^{c} img[i][j]   (above)
  sat[r][c]        = their sum = Σ_{i=0}^{r} Σ_{j=0}^{c} img[i][j]   ✓

Time:  O(H*W) — one pass, two additions per pixel
Space: O(H*W) for the SAT; O(1) extra (just the row_sum accumulator)
```

### Query Phase

```
Algorithm query_rect(sat, r1, c1, r2, c2) → int:
  A = (r1>0 and c1>0) ? sat[r1-1][c1-1] : 0
  B = (r1>0)          ? sat[r1-1][c2]   : 0
  C = (c1>0)          ? sat[r2][c1-1]   : 0
  D = sat[r2][c2]
  return D - B - C + A

Time:  O(1) — exactly 4 lookups and 3 arithmetic ops
Space: O(1)
```

### Squared SAT for Variance

```
Build sat2[r][c] = Σ_{i,j} img[i][j]^2   (same recurrence, square pixel values)

Variance of rectangle (r1,c1)-(r2,c2):
  n    = (r2-r1+1) * (c2-c1+1)           (pixel count)
  sum1 = query_rect(sat,  r1,c1,r2,c2)   (sum of values)
  sum2 = query_rect(sat2, r1,c1,r2,c2)   (sum of squared values)
  mean = sum1 / n
  var  = sum2/n - mean^2                 (E[X^2] - E[X]^2)
  std  = sqrt(var)

This is used in:
  - Adaptive thresholding (compare each pixel to local mean±k*std)
  - Viola-Jones: normalize Haar feature scores by window variance
  - HOG: L2-Hys normalization of cell histograms
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <math.h>

/* ----- Build SAT ----- */

/*
 * build_sat: fill sat[H][W] with prefix sums of img[H][W].
 *
 * sat is allocated by caller as int32_t sat[H][W].
 * img is uint8_t img[H][W].
 * Uses the row-accumulator variant: one pass, two ops per pixel.
 */
void build_sat(const uint8_t *img, int H, int W, int32_t *sat) {
    for (int r = 0; r < H; r++) {
        int32_t row_sum = 0;
        for (int c = 0; c < W; c++) {
            row_sum += img[r * W + c];                  /* running row prefix */
            int32_t above = (r > 0) ? sat[(r-1)*W + c] : 0;
            sat[r * W + c] = row_sum + above;           /* add column prefix */
        }
    }
}

/* ----- Query rectangle sum ----- */

/*
 * query_rect: return sum of img pixels in rows [r1,r2], cols [c1,c2].
 * Uses A+D-B-C inclusion-exclusion on the SAT.
 * All indices are 0-based and inclusive.
 */
int32_t query_rect(const int32_t *sat, int W,
                   int r1, int c1, int r2, int c2) {
    /* Sentinel: SAT[-1][*] = SAT[*][-1] = 0 */
    int32_t A = (r1 > 0 && c1 > 0) ? sat[(r1-1)*W + (c1-1)] : 0;
    int32_t B = (r1 > 0)            ? sat[(r1-1)*W + c2]      : 0;
    int32_t C = (c1 > 0)            ? sat[r2*W     + (c1-1)]  : 0;
    int32_t D =                       sat[r2*W     + c2];
    return D - B - C + A;
}

/* ----- Build squared SAT ----- */

/*
 * build_squared_sat: sat2[r][c] = Σ img[i][j]^2 for (i,j) in (0,0)-(r,c).
 * Uses int64_t to avoid overflow (max value: 4096*4096*255^2 ≈ 4.3e12 < 2^63).
 */
void build_squared_sat(const uint8_t *img, int H, int W, int64_t *sat2) {
    for (int r = 0; r < H; r++) {
        int64_t row_sum2 = 0;
        for (int c = 0; c < W; c++) {
            int64_t px = img[r * W + c];
            row_sum2 += px * px;                               /* px squared */
            int64_t above = (r > 0) ? sat2[(r-1)*W + c] : 0;
            sat2[r * W + c] = row_sum2 + above;
        }
    }
}

/* ----- Variance of a rectangle ----- */

/*
 * rect_variance: compute mean and variance of pixels in [r1,c1]-[r2,c2].
 * Returns variance; sets *mean_out if non-NULL.
 */
double rect_variance(const int32_t *sat, const int64_t *sat2, int W,
                     int r1, int c1, int r2, int c2, double *mean_out) {
    int n = (r2 - r1 + 1) * (c2 - c1 + 1);
    double sum1 = (double)query_rect(sat, W, r1, c1, r2, c2);

    /* Reuse query logic for sat2 — inline here to keep type correct */
    int64_t A2 = (r1>0 && c1>0) ? sat2[(r1-1)*W+(c1-1)] : 0;
    int64_t B2 = (r1>0)         ? sat2[(r1-1)*W+c2]      : 0;
    int64_t C2 = (c1>0)         ? sat2[r2*W+(c1-1)]      : 0;
    int64_t D2 =                  sat2[r2*W+c2];
    double sum2 = (double)(D2 - B2 - C2 + A2);

    double mean = sum1 / n;
    if (mean_out) *mean_out = mean;
    return sum2 / n - mean * mean;   /* E[X^2] - E[X]^2 */
}

/* ----- Demo ----- */

int main(void) {
    /* 4x4 image from the problem */
    uint8_t img[4*4] = {
        1, 2, 3, 4,
        5, 6, 7, 8,
        1, 2, 3, 4,
        5, 6, 7, 8
    };
    int H = 4, W = 4;

    /* Build SAT */
    int32_t sat[4*4];
    build_sat(img, H, W, sat);

    printf("SAT:\n");
    for (int r = 0; r < H; r++) {
        for (int c = 0; c < W; c++)
            printf("%4d", sat[r*W+c]);
        printf("\n");
    }

    /* Three queries */
    printf("\nQuery A (r0-1,c0-1): %d  (expect 14)\n",
           query_rect(sat, W, 0, 0, 1, 1));

    printf("Query B (r1-2,c1-3): %d  (expect 30)\n",
           query_rect(sat, W, 1, 1, 2, 3));

    printf("Query C (r0-3,c0-3): %d  (expect 72)\n",
           query_rect(sat, W, 0, 0, 3, 3));

    /* Squared SAT for variance */
    int64_t sat2[4*4];
    build_squared_sat(img, H, W, sat2);

    double mean_val;
    double var = rect_variance(sat, sat2, W, 0, 0, 3, 3, &mean_val);
    printf("\nFull-image mean=%.2f  variance=%.2f  std=%.2f\n",
           mean_val, var, sqrt(var));
    /* mean = 72/16 = 4.5, var = E[X^2]-4.5^2 */
    /* E[X^2] = (1+4+9+16+25+36+49+64)*2/16 = 408/16 = 25.5 */
    /* var = 25.5 - 20.25 = 5.25 */

    return 0;
}
```

### Python

```python
import math
from typing import List, Tuple, Optional

def build_sat(img: List[List[int]]) -> List[List[int]]:
    """
    Build Summed Area Table for a 2-D image.

    sat[r][c] = sum of all img[i][j] for 0 <= i <= r, 0 <= j <= c.

    Uses row-accumulator variant: one scan, O(HW) time, O(HW) space.
    """
    H = len(img)
    W = len(img[0])
    sat = [[0] * W for _ in range(H)]

    for r in range(H):
        row_sum = 0
        for c in range(W):
            row_sum += img[r][c]                              # running row prefix
            above = sat[r-1][c] if r > 0 else 0
            sat[r][c] = row_sum + above                      # add column prefix
    return sat


def query_rect(sat: List[List[int]],
               r1: int, c1: int,
               r2: int, c2: int) -> int:
    """
    Return the sum of img[r][c] for r1<=r<=r2, c1<=c<=c2.

    Inclusion-exclusion on the SAT: sum = D - B - C + A.
    A, B, C sentinel-zero when index would be -1.
    """
    A = sat[r1-1][c1-1] if (r1 > 0 and c1 > 0) else 0   # top-left corner
    B = sat[r1-1][c2]   if  r1 > 0              else 0   # above query rect
    C = sat[r2][c1-1]   if              c1 > 0   else 0   # left of query rect
    D = sat[r2][c2]                                        # full prefix
    return D - B - C + A


def build_squared_sat(img: List[List[int]]) -> List[List[int]]:
    """
    Build squared SAT: sat2[r][c] = sum of img[i][j]^2 for (i,j) in (0,0)-(r,c).
    Used for variance computation: var = E[X^2] - E[X]^2.
    """
    H = len(img)
    W = len(img[0])
    sat2 = [[0] * W for _ in range(H)]

    for r in range(H):
        row_sum2 = 0
        for c in range(W):
            row_sum2 += img[r][c] ** 2
            above = sat2[r-1][c] if r > 0 else 0
            sat2[r][c] = row_sum2 + above
    return sat2


def rect_variance(sat: List[List[int]],
                  sat2: List[List[int]],
                  r1: int, c1: int,
                  r2: int, c2: int) -> Tuple[float, float]:
    """
    Compute mean and variance of a rectangle.
    Returns (mean, variance).

    var = E[X^2] - E[X]^2  (König-Huygens identity)
    """
    n = (r2 - r1 + 1) * (c2 - c1 + 1)
    sum1 = query_rect(sat,  r1, c1, r2, c2)
    sum2 = query_rect(sat2, r1, c1, r2, c2)
    mean = sum1 / n
    var  = sum2 / n - mean ** 2
    return mean, var


# ----- Viola-Jones Haar feature evaluation -----

def haar_feature_two_rect(sat: List[List[int]],
                           white_r1: int, white_c1: int,
                           white_r2: int, white_c2: int,
                           black_r1: int, black_c1: int,
                           black_r2: int, black_c2: int) -> int:
    """
    Evaluate a 2-rectangle Haar feature:
      response = sum(white_rect) - sum(black_rect)

    In Viola-Jones, each such feature is evaluated in O(1) using 6-8 SAT lookups.
    The threshold (theta) and polarity (p) determine the weak classifier output:
      h(x) = 1 if p * response < p * theta, else 0
    """
    white_sum = query_rect(sat, white_r1, white_c1, white_r2, white_c2)
    black_sum = query_rect(sat, black_r1, black_c1, black_r2, black_c2)
    return white_sum - black_sum


# ----- Demo -----

if __name__ == "__main__":
    img = [
        [1, 2, 3, 4],
        [5, 6, 7, 8],
        [1, 2, 3, 4],
        [5, 6, 7, 8],
    ]

    sat = build_sat(img)
    print("SAT:")
    for row in sat:
        print(" ", row)

    # Three queries
    qA = query_rect(sat, 0, 0, 1, 1)
    qB = query_rect(sat, 1, 1, 2, 3)
    qC = query_rect(sat, 0, 0, 3, 3)
    print(f"\nQuery A (r0-1, c0-1) = {qA}  (expect 14)")
    print(f"Query B (r1-2, c1-3) = {qB}  (expect 30)")
    print(f"Query C (r0-3, c0-3) = {qC}  (expect 72)")

    # Variance
    sat2 = build_squared_sat(img)
    mean, var = rect_variance(sat, sat2, 0, 0, 3, 3)
    print(f"\nFull-image: mean={mean:.2f}, variance={var:.4f}, std={math.sqrt(var):.4f}")
    # Expected: mean=4.5, var=5.25, std=2.2913

    # Viola-Jones: simple horizontal 2-rectangle Haar feature
    # White = top half (rows 0-1), Black = bottom half (rows 2-3), cols 0-3
    response = haar_feature_two_rect(sat, 0,0,1,3, 2,0,3,3)
    print(f"\nHaar (top-white, bottom-black): {response}")
    # top = 10+26=36, bottom = 10+26=36, response = 0 (symmetric image)
```

---

## 6. Dry Run

### Building the SAT — Step by Step

```
img (0-indexed):
  [1, 2, 3, 4]
  [5, 6, 7, 8]
  [1, 2, 3, 4]
  [5, 6, 7, 8]

=== Row r=0 ===
  c=0: row_sum=1,  above=0, sat[0][0]=1
  c=1: row_sum=3,  above=0, sat[0][1]=3
  c=2: row_sum=6,  above=0, sat[0][2]=6
  c=3: row_sum=10, above=0, sat[0][3]=10

=== Row r=1 ===
  c=0: row_sum=5,  above=sat[0][0]=1,  sat[1][0]=6
  c=1: row_sum=11, above=sat[0][1]=3,  sat[1][1]=14
  c=2: row_sum=18, above=sat[0][2]=6,  sat[1][2]=24
  c=3: row_sum=26, above=sat[0][3]=10, sat[1][3]=36

=== Row r=2 ===
  c=0: row_sum=1,  above=sat[1][0]=6,  sat[2][0]=7
  c=1: row_sum=3,  above=sat[1][1]=14, sat[2][1]=17
  c=2: row_sum=6,  above=sat[1][2]=24, sat[2][2]=30
  c=3: row_sum=10, above=sat[1][3]=36, sat[2][3]=46

=== Row r=3 ===
  c=0: row_sum=5,  above=sat[2][0]=7,  sat[3][0]=12
  c=1: row_sum=11, above=sat[2][1]=17, sat[3][1]=28
  c=2: row_sum=18, above=sat[2][2]=30, sat[3][2]=48
  c=3: row_sum=26, above=sat[2][3]=46, sat[3][3]=72

Final SAT:
  [  1   3   6  10 ]
  [  6  14  24  36 ]
  [  7  17  30  46 ]
  [ 12  28  48  72 ]
```

### Query B Detailed Trace

```
Query: rows 1-2, cols 1-3

Visual layout of SAT lookups:
       c=0  c=1  c=2  c=3
  r=0  [  1    3    6   10 ]
           ^              ^
           A=1            B=10   (r=r1-1=0, c=c1-1=0 and c=c2=3)
  r=1  [  6   14   24   36 ]
           ----QUERY RECT----
  r=2  [  7   17   30   46 ]
           ^              ^
           C=7            D=46   (r=r2=2, c=c1-1=0 and c=c2=3)

A = sat[0][0] = 1
B = sat[0][3] = 10
C = sat[2][0] = 7
D = sat[2][3] = 46

Sum = D - B - C + A = 46 - 10 - 7 + 1 = 30

Pixels in query:
  r=1: img[1][1]=6,  img[1][2]=7,  img[1][3]=8   → row sum = 21
  r=2: img[2][1]=2,  img[2][2]=3,  img[2][3]=4   → row sum = 9
  Total = 21 + 9 = 30  ✓
```

### Squared SAT and Variance

```
img^2 =
  [ 1,  4,  9, 16]
  [25, 36, 49, 64]
  [ 1,  4,  9, 16]
  [25, 36, 49, 64]

sat2 (built same way):
  [  1   5  14  30 ]
  [ 26  66 124 204 ]
  [ 27  71 138 234 ]
  [ 52 132 248 408 ]

Full image variance (r0-3, c0-3):
  n    = 16
  sum1 = query_rect(sat,  0,0,3,3) = 72
  sum2 = query_rect(sat2, 0,0,3,3) = 408
  mean = 72 / 16 = 4.5
  var  = 408/16 - 4.5^2 = 25.5 - 20.25 = 5.25
  std  = sqrt(5.25) ≈ 2.29

Sanity check — pixel values are {1,2,3,4,5,6,7,8} each appearing twice:
  E[X]   = (1+2+...+8)/8 = 36/8 = 4.5  ✓
  E[X^2] = (1+4+9+16+25+36+49+64)/8 = 204/8 = 25.5  ✓
  var    = 25.5 - 20.25 = 5.25  ✓
```

---

## 7. Viola-Jones: Haar Features in O(1)

### What is a Haar Feature?

```
A Haar feature is the difference between the sum of pixels in white rectangles
and the sum of pixels in black (dark) rectangles within a detection window.

Three standard Haar feature types:
  Type 1 (horizontal edge):    [WHITE|BLACK]  — 2 rectangles
  Type 2 (vertical edge):      [WHITE/BLACK]  — 2 rectangles
  Type 3 (diagonal/center):    [W|B|W]        — 3 rectangles (line feature)
  Type 4 (2x2 checkerboard):   [W B/B W]      — 4 rectangles

Each is evaluated as:
  response = sum(white rects) - sum(black rects)
```

### Why O(1) with SAT?

```
Without SAT: each rect sum over a k×k sub-window costs O(k^2) → O(k^2) per feature.
With SAT:    each rect sum costs O(1) → each Haar feature costs O(1).

For a 24×24 detection window, there are ~160,000 possible Haar feature locations/scales.
Viola-Jones AdaBoost selects ~200 of these for the final cascade.
Total cost per window position: 200 × O(1) = O(200) — fast enough for real-time.

Example: horizontal-edge feature in top half of 4×4 image
  White: rows 0-1, cols 0-3  → query_rect(sat, 0,0,1,3) = 36
  Black: rows 2-3, cols 0-3  → query_rect(sat, 2,0,3,3) = 36
  Response = 36 - 36 = 0    (flat image: no horizontal edge)

Example with an edge:
  img_edge =
    255 255 255 255
    255 255 255 255
      0   0   0   0
      0   0   0   0
  sat built → White=2040, Black=0, Response=2040 → strong horizontal edge  ✓
```

### HOG Feature Computation

```
HOG (Histogram of Oriented Gradients) requires summing gradient magnitudes
in spatial cells. With a SAT over gradient histograms (one per orientation bin),
each cell histogram sum becomes O(1).

Structure:
  For each of 9 orientation bins:
    Build sat_bin_k[H][W] where sat_bin_k[r][c] = sum of votes
    for orientation k in rectangle (0,0)-(r,c).

  Cell sum for orientation k in cell [r1,c1]-[r2,c2]:
    = query_rect(sat_bin_k, r1, c1, r2, c2)   → O(1)

  Block normalization (L2-Hys):
    Use sat and sat2 to compute mean and std within the block → O(1)
    Normalize each cell's histogram by the block's L2 norm.

Total feature extraction for one HOG descriptor: O(num_cells × 9) = O(1)
versus O(num_cells × cell_height × cell_width × 9) without SAT.
```

---

## 8. Complexity Analysis

| Operation             | Time       | Space       | Notes                                  |
|-----------------------|------------|-------------|----------------------------------------|
| build_sat             | O(H × W)   | O(H × W)    | Two additions per pixel, one pass      |
| query_rect            | O(1)       | O(1)        | 4 lookups + 3 arithmetic ops           |
| build_squared_sat     | O(H × W)   | O(H × W)    | One squaring per pixel, same recurrence|
| rect_variance         | O(1)       | O(1)        | Two query_rect calls + 3 arithmetic    |
| N rectangle queries   | O(H×W + N) | O(H × W)    | Build once, query N times              |
| Naive N rect queries  | O(N×H×W)   | O(1)        | No precomputation — quadratic total    |

**When does the SAT pay off?**

```
Break-even: build_sat cost = N × (average rect area savings)
  build_sat: H*W operations (e.g., 4096*4096 = 16.8M for a 4K image)
  each naive query on a k×k rect: k^2 ops

  For k=128 and N=1000 queries:
    Naive: 1000 × 128^2 = 16.4M ops
    SAT:   16.8M (build) + 1000×4 = 16.8M ops
    → Break even at N≈1000 queries on a 128×128 average rect for a 4K image.

  For k=24 (Viola-Jones 24×24 window) and N=200 features on a 640×480 image:
    Naive: 200 × 24^2 × (640-24)×(480-24) positions = huge
    SAT:   640×480 (build) + 200 × 4 × positions = fast
    → SAT wins by orders of magnitude.

Memory cost:
  SAT (int32): H×W×4 bytes  = 4096×4096×4 = 64 MB for a 4K image
  SAT2 (int64): H×W×8 bytes = 128 MB for a 4K image
  → For embedded/ADSP: use smaller images or tile the SAT to fit in cache.
```

---

## 9. Follow-up / Optimization

### Tilted Integral Image (45-Degree Features)

```
Viola-Jones extended SAT paper (Lienhart & Maydt 2002) introduces a tilted SAT
for computing sums of 45-degree rotated rectangles:

  TSAT[r][c] = img[r][c] + TSAT[r-1][c-1] + TSAT[r-1][c+1] - TSAT[r-2][c]

This allows Haar features like:
  ╱╲ diamond shapes and diagonal edges — common in face texture (eye corners, etc.)

The tilted query formula uses 4 corner lookups at tilted offsets.
OpenCV's integral() computes both SAT and TSAT in a single scan.
```

### Cache-Friendly SAT Build

```
The row-accumulator variant (used in OpenCV and in our code) is cache-optimal:
  - Access pattern is row-major (each cache line fetched once).
  - The "above" value sat[r-1][c] is read from the previous row —
    the previous row was written W iterations ago and likely still in L1/L2 cache.

OpenCV integral() further uses SIMD (SSE4, AVX2, NEON) to vectorize
the horizontal accumulation across 4-8 pixels per instruction.
```

### Integral Image for Box Filter / Bilateral Filter

```
Box filter of radius r at every pixel:
  Without SAT: O(H × W × r^2) — very slow for large r.
  With SAT:    O(H × W) — each pixel's box sum is one query_rect call.

This is used in:
  - Fast NMS (Non-Maximum Suppression): count responses in a local window.
  - Approximate bilateral filter (Porikli 2008): weighted sum with SAT variants.
  - SURF descriptor: Hessian approximation via box filters.
  - Background subtraction: running mean/variance per pixel block.
```

### Integer Overflow Considerations

```
uint8 image, int32 SAT:
  Maximum SAT value = 255 × H × W
  For H=W=4096: 255 × 4096 × 4096 = 4,278,190,080 ≈ 4.27 × 10^9
  int32 max = 2,147,483,647 ≈ 2.15 × 10^9  ← OVERFLOW!

  Safe limit for int32: H×W ≤ 8,421,504 pixels (≈2900×2900 for uint8).
  For larger images: use uint32 (max 4.29×10^9) or int64.

OpenCV uses int32 for the standard SAT but int64 for the squared SAT.
```

---

## 10. Connection to Production Code

In `opencv/modules/imgproc/src/integral.cpp`, the core loop:

```cpp
// OpenCV integral() — simplified excerpt (the actual code uses templates
// and handles multiple channel counts and depth combinations):
for (int y = 0; y < size.height; y++) {
    const uchar* src = src_data + y * src_step;
    int* dst_sum = (int*)(dst_data + (y+1) * dst_step) + 1;  // +1 for sentinel col
    int* prev_sum = (int*)(dst_data + y * dst_step) + 1;

    int s = dst_sum[-1] = 0;   // left sentinel = 0
    for (int x = 0; x < size.width; x++) {
        s     += src[x];                    // row prefix sum
        dst_sum[x] = s + prev_sum[x];      // add column prefix from above
    }
}
```

Key design decisions in the OpenCV implementation:
- **Padded output**: the SAT is allocated as `(H+1) × (W+1)` with a sentinel row of zeros at the top and a sentinel column of zeros on the left. This eliminates all boundary `if` checks in `query_rect`, turning 4 conditional reads into 4 unconditional reads.
- **Template dispatch**: the build function is templated over `(SrcT, SumT, SqSumT)` pairs — e.g., `(uint8, int32, float64)` for standard use; `(float32, float64, float64)` for HDR images.
- **SIMD acceleration**: OpenCV uses `cv::hal::integral` which dispatches to SSE4/AVX2/NEON intrinsics that process 4-16 pixels per cycle.
- **Viola-Jones usage**: `CascadeClassifier::detectMultiScale` calls `integral()` once per scale level, then evaluates all Haar weak classifiers using raw pointer arithmetic into the padded SAT — no function call overhead per feature.
- **Tiled box filter**: `boxFilter()` with `normalize=false` is implemented as two `query_rect` calls (bottom-right minus appropriate corners), achieving O(1) per output pixel independent of filter radius.
