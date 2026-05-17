# Centroid Convergence Check (Max-Diff Between 2-D Float Arrays)
### Interview Q&A — Firmware / DSP Algorithms Track
---

## 1. Problem Statement

In k-means clustering, **convergence** is declared when centroid positions
stop changing between iterations. Write a function `max_diff(newC, C, k, dims)`
that computes the **maximum absolute element-wise difference** between two
`k × dims` floating-point matrices.

```
Constraints
───────────
• 1 ≤ k    ≤ 100   (number of clusters)
• 1 ≤ dims ≤ 16    (feature dimensions per centroid)
• All values are finite 32-bit floats
• Return a single float: the largest |newC[i][j] - C[i][j]| across all i,j
• The caller compares this to a threshold ε; if max_diff < ε → converged
```

### Signature

```c
float max_diff(float newC[][DIMS], float C[][DIMS], int k, int dims);
```

### Example 1

```
newC:  [[1.0, 2.0, 3.0],       C:  [[1.1, 1.8, 3.5],
        [4.0, 5.0, 6.0]]            [3.9, 5.2, 5.8]]

|diff|: [[0.1, 0.2, 0.5],
         [0.1, 0.2, 0.2]]
                         ↑
                   max = 0.5       ← return this
```

### Example 2

```
k=3, dims=4
newC:  [[0.0,  1.0,  2.0,  3.0],
        [4.0,  5.0,  6.0,  7.0],
        [8.0,  9.0, 10.0, 11.0]]

C:     [[0.5,  0.8,  2.0,  3.3],
        [4.1,  5.0,  5.7,  7.2],
        [7.6,  9.4, 10.1, 10.9]]

Expected max_diff = 0.5   (from newC[0][0] - C[0][0] = |0.0 - 0.5| = 0.5)
```

---

## 2. Understanding the Problem

### K-Means Clustering in One Page

K-means partitions a dataset of n data points into k groups ("clusters") by
iteratively refining k cluster **centroids** (geometric means).

```
ALGORITHM
─────────────────────────────────────────────────────────────
1. Pick k initial centroids (random or heuristic)
2. REPEAT until convergence:
   a. ASSIGN  each point to its nearest centroid
   b. UPDATE  each centroid = mean of its assigned points
3. STOP when centroids barely move (max_diff < ε)
─────────────────────────────────────────────────────────────
```

### ASCII Scatter Plot — 2D, k=2

```
       y
    10 │                       ●  ●
     9 │                    ●     ●
     8 │                  ●   ●
     7 │     ●                          ← cluster A (top-right)
     6 │   ●   ●                Cx=8.5, Cy=9.0  (centroid A)
     5 │     ●
     4 │
     3 │         ●  ●
     2 │      ●        ●
     1 │         ●                      ← cluster B (bottom-left)
     0 └─────────────────────── x       Cx=3.5, Cy=2.5  (centroid B)
       0  1  2  3  4  5  6  7  8  9  10

After iteration 1 (assignment + update):
  Centroid A moves: (8.5, 9.0) → (8.3, 9.2)
  Centroid B moves: (3.5, 2.5) → (3.4, 2.6)

  max_diff = max(|8.5-8.3|, |9.0-9.2|, |3.5-3.4|, |2.5-2.6|)
           = max(0.2,        0.2,        0.1,        0.1)
           = 0.2

After iteration 2:
  Centroid A: (8.3, 9.2) → (8.3, 9.2)   (no change)
  Centroid B: (3.4, 2.6) → (3.4, 2.6)   (no change)
  max_diff = 0.0   → CONVERGED
```

### Why max over the whole matrix, not per-cluster?

A single scalar threshold ε is easy to tune and guarantees **no cluster has
moved more than ε in any dimension**. If any element changes more than ε, at
least one cluster is still shifting and we need another iteration.

### Big-Picture Flow

```
   ┌──────────────────┐    ┌────────────────────────┐    ┌──────────────┐
   │  Inputs          │    │  for i in 0..k-1:      │    │  max_val     │
   │  newC[k][dims]   │───▶│   for j in 0..dims-1:  │───▶│  (single     │
   │  C   [k][dims]   │    │     d = |newC-C|       │    │   float)     │
   │  max_val = 0.0   │    │     if d > max_val:    │    │              │
   │                  │    │       max_val = d      │    │              │
   └──────────────────┘    └────────────────────────┘    └──────┬───────┘
                                                                │
                                                                ▼
                                              ┌────────────────────────┐
                                              │ caller: max_val < ε ?  │
                                              │   ✓ → CONVERGED        │
                                              │   ✗ → another iteration│
                                              └────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ A scalar L∞ (Chebyshev) bound is a STRONGER         │
│ convergence test than per-axis L∞: if max element   │
│ moved < ε, the Euclidean displacement is bounded by │
│ ε·sqrt(dims) without computing any sqrt.            │
└─────────────────────────────────────────────────────┘
```

### State-Evolution Snapshots — running max during scan

```
Stream of |diffs| in row-major order: 0.1, 0.2, 0.5, 0.1, 0.2, 0.2

t0: max_val=0.0   t1: see 0.1     t2: see 0.2     t3: see 0.5
                  0.1>0.0 ✓       0.2>0.1 ✓       0.5>0.2 ✓
[max=0.0]         [max=0.1]       [max=0.2]       [max=0.5] ★

      ─update→         ─update→         ─update→         ─keep→

t4: see 0.1       t5: see 0.2     t6: see 0.2
0.1>0.5 ✗         0.2>0.5 ✗       0.2>0.5 ✗
[max=0.5]         [max=0.5]       [max=0.5] = final result
```

### Step-by-Step Iteration Trace Table

```
┌──────┬───┬───┬───────────┬──────────┬──────────┬───────────┬──────────┐
│ iter │ i │ j │ newC[i,j] │ C[i,j]   │ |diff|   │ max_val   │ updated? │
├──────┼───┼───┼───────────┼──────────┼──────────┼───────────┼──────────┤
│  1   │ 0 │ 0 │ 1.0       │ 1.1      │ 0.1      │ 0.1       │   ✓      │
│  2   │ 0 │ 1 │ 2.0       │ 1.8      │ 0.2      │ 0.2       │   ✓      │
│  3   │ 0 │ 2 │ 3.0       │ 3.5      │ 0.5      │ 0.5  ★    │   ✓      │
│  4   │ 1 │ 0 │ 4.0       │ 3.9      │ 0.1      │ 0.5       │   ✗      │
│  5   │ 1 │ 1 │ 5.0       │ 5.2      │ 0.2      │ 0.5       │   ✗      │
│  6   │ 1 │ 2 │ 6.0       │ 5.8      │ 0.2      │ 0.5       │   ✗      │
└──────┴───┴───┴───────────┴──────────┴──────────┴───────────┴──────────┘
                                                  return 0.5 ✓
```

---

## 3. Visual Walkthrough

### Example 1 — k=2, dims=3

```
Step 1: Write out the two matrices side by side

     cluster  dim0    dim1    dim2
        0     newC[0][0]=1.0  newC[0][1]=2.0  newC[0][2]=3.0
        1     newC[1][0]=4.0  newC[1][1]=5.0  newC[1][2]=6.0

     cluster  dim0    dim1    dim2
        0     C[0][0]=1.1    C[0][1]=1.8    C[0][2]=3.5
        1     C[1][0]=3.9    C[1][1]=5.2    C[1][2]=5.8

Step 2: Compute |newC[i][j] - C[i][j]| for every cell

  ┌──────────┬──────────────────────────────────────────────────────┐
  │          │  dim 0          dim 1          dim 2                 │
  ├──────────┼──────────────────────────────────────────────────────┤
  │cluster 0 │ |1.0-1.1|=0.1  |2.0-1.8|=0.2  |3.0-3.5|=0.5        │
  │cluster 1 │ |4.0-3.9|=0.1  |5.0-5.2|=0.2  |6.0-5.8|=0.2        │
  └──────────┴──────────────────────────────────────────────────────┘

Step 3: Track running maximum

  max = 0.0  (initial)

  Process row 0:
    cell(0,0): 0.1 > 0.0? YES → max = 0.1
    cell(0,1): 0.2 > 0.1? YES → max = 0.2
    cell(0,2): 0.5 > 0.2? YES → max = 0.5  ← new winner

  Process row 1:
    cell(1,0): 0.1 > 0.5? NO
    cell(1,1): 0.2 > 0.5? NO
    cell(1,2): 0.2 > 0.5? NO

  Return 0.5  ✓

  Winner cell annotated:
  ┌──────────┬──────────┬──────────┬──────────┐
  │          │  dim 0   │  dim 1   │  dim 2   │
  ├──────────┼──────────┼──────────┼──────────┤
  │cluster 0 │  0.1     │  0.2     │ [0.5] ★  │
  │cluster 1 │  0.1     │  0.2     │  0.2     │
  └──────────┴──────────┴──────────┴──────────┘
                                     ▲ max
```

---

### Example 2 — k=3, dims=4

```
newC:  row0=[0.0, 1.0, 2.0, 3.0]
       row1=[4.0, 5.0, 6.0, 7.0]
       row2=[8.0, 9.0,10.0,11.0]

C:     row0=[0.5, 0.8, 2.0, 3.3]
       row1=[4.1, 5.0, 5.7, 7.2]
       row2=[7.6, 9.4,10.1,10.9]

Absolute differences:

  ┌───────────┬────────┬────────┬────────┬────────┐
  │           │ dim 0  │ dim 1  │ dim 2  │ dim 3  │
  ├───────────┼────────┼────────┼────────┼────────┤
  │ cluster 0 │ [0.5]★ │  0.2   │  0.0   │  0.3   │
  │ cluster 1 │  0.1   │  0.0   │  0.3   │  0.2   │
  │ cluster 2 │  0.4   │  0.4   │  0.1   │  0.2   │
  └───────────┴────────┴────────┴────────┴────────┘

Running max trace:
  (0,0): 0.5 → max=0.5
  (0,1): 0.2 → no change
  (0,2): 0.0 → no change
  (0,3): 0.3 → no change
  (1,0): 0.1 → no change
  ... all remaining < 0.5 ...

Return 0.5  ✓
```

---

## 4. Approach & Algorithm

```
MAX_DIFF(newC, C, k, dims):
──────────────────────────────────────────────────────
max_val = 0.0

FOR i = 0 TO k-1:           // iterate over clusters
    FOR j = 0 TO dims-1:    // iterate over dimensions
        diff = |newC[i][j] - C[i][j]|
        IF diff > max_val:
            max_val = diff

RETURN max_val
──────────────────────────────────────────────────────

Key choices:
• Use fabsf() (not abs() or fabs()) for float absolute value in C.
• Running max avoids storing the full difference matrix (saves memory).
• Row-major traversal (inner loop over dims) is cache-friendly in C.
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <math.h>    /* fabsf */
#include <float.h>   /* FLT_MAX (optional, for initialisation) */

/*
 * max_diff — return the maximum absolute element-wise difference
 *            between two k×dims float matrices.
 *
 * Used by k-means in sns_odp_bgf_clustering_algo.c to detect
 * convergence: if max_diff(newCentroids, oldCentroids, k, dims) < epsilon,
 * the algorithm has converged.
 *
 * @param  newC   k×dims matrix of updated centroids
 * @param  C      k×dims matrix of previous centroids
 * @param  k      number of clusters
 * @param  dims   number of dimensions per centroid
 * @return        max |newC[i][j] - C[i][j]| across all i,j
 */
float max_diff(const float newC[][16],   /* 16 = DIMS compile-time constant */
               const float C[][16],
               int k,
               int dims)
{
    float max_val = 0.0f;
    int   i, j;

    for (i = 0; i < k; i++) {
        for (j = 0; j < dims; j++) {
            float diff = fabsf(newC[i][j] - C[i][j]);
            if (diff > max_val) {
                max_val = diff;   /* update running maximum */
            }
        }
    }

    return max_val;
}

/*
 * Example caller (k-means convergence loop):
 *
 *   #define EPSILON 0.001f
 *   float centroids[K][DIMS], new_centroids[K][DIMS];
 *
 *   do {
 *       assign_points(data, n, centroids, assignments, K, DIMS);
 *       update_centroids(data, n, assignments, new_centroids, K, DIMS);
 *   } while (max_diff(new_centroids, centroids, K, DIMS) >= EPSILON);
 */
```

### Python Implementation

```python
import math
from typing import List


def max_diff(new_c: List[List[float]],
             c:     List[List[float]]) -> float:
    """
    Return the maximum absolute element-wise difference between two
    k-by-dims matrices of centroid coordinates.

    Args:
        new_c: updated centroids, shape (k, dims)
        c:     previous centroids, shape (k, dims)

    Returns:
        float: max |new_c[i][j] - c[i][j]| over all i, j
    """
    k    = len(new_c)
    dims = len(new_c[0])

    max_val = 0.0
    for i in range(k):
        for j in range(dims):
            diff = abs(new_c[i][j] - c[i][j])
            if diff > max_val:
                max_val = diff

    return max_val


def max_diff_numpy(new_c, c):
    """
    Vectorised variant using NumPy — equivalent result.
    Useful when k*dims is large (>= a few hundred elements).
    """
    import numpy as np
    return float(np.max(np.abs(np.array(new_c) - np.array(c))))


# ── driver ────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    # Example 1
    new1 = [[1.0, 2.0, 3.0],
            [4.0, 5.0, 6.0]]
    old1 = [[1.1, 1.8, 3.5],
            [3.9, 5.2, 5.8]]
    result1 = max_diff(new1, old1)
    print(f"Example 1: max_diff = {result1:.4f}  (expected 0.5000)")
    assert abs(result1 - 0.5) < 1e-6

    # Example 2
    new2 = [[0.0,  1.0,  2.0,  3.0],
            [4.0,  5.0,  6.0,  7.0],
            [8.0,  9.0, 10.0, 11.0]]
    old2 = [[0.5,  0.8,  2.0,  3.3],
            [4.1,  5.0,  5.7,  7.2],
            [7.6,  9.4, 10.1, 10.9]]
    result2 = max_diff(new2, old2)
    print(f"Example 2: max_diff = {result2:.4f}  (expected 0.5000)")
    assert abs(result2 - 0.5) < 1e-6

    print("All assertions passed.")
```

---

## 6. Dry Run with Multiple Examples

### Example 1 — k=2, dims=3 (full trace)

```
i=0, j=0: |1.0 - 1.1| = 0.1,  max_val = max(0.0, 0.1) = 0.1
i=0, j=1: |2.0 - 1.8| = 0.2,  max_val = max(0.1, 0.2) = 0.2
i=0, j=2: |3.0 - 3.5| = 0.5,  max_val = max(0.2, 0.5) = 0.5  ← peak
i=1, j=0: |4.0 - 3.9| = 0.1,  max_val = max(0.5, 0.1) = 0.5  (no change)
i=1, j=1: |5.0 - 5.2| = 0.2,  max_val = max(0.5, 0.2) = 0.5  (no change)
i=1, j=2: |6.0 - 5.8| = 0.2,  max_val = max(0.5, 0.2) = 0.5  (no change)

Return 0.5 ✓
```

### Example 2 — k=3, dims=4 (full trace)

```
i=0, j=0: |0.0 - 0.5| = 0.5   → max=0.5  ← set on first cell!
i=0, j=1: |1.0 - 0.8| = 0.2   → no change
i=0, j=2: |2.0 - 2.0| = 0.0   → no change
i=0, j=3: |3.0 - 3.3| = 0.3   → no change
i=1, j=0: |4.0 - 4.1| = 0.1   → no change
i=1, j=1: |5.0 - 5.0| = 0.0   → no change
i=1, j=2: |6.0 - 5.7| = 0.3   → no change
i=1, j=3: |7.0 - 7.2| = 0.2   → no change
i=2, j=0: |8.0 - 7.6| = 0.4   → no change
i=2, j=1: |9.0 - 9.4| = 0.4   → no change
i=2, j=2: |10.0-10.1| = 0.1   → no change
i=2, j=3: |11.0-10.9| = 0.1   → no change

Return 0.5 ✓
```

### Example 3 — already converged (all zeros)

```
newC == C exactly (no movement this iteration).

Every |newC[i][j] - C[i][j]| = 0.0
max_val stays 0.0 throughout.
Return 0.0

Convergence test: 0.0 < epsilon (e.g. 0.001) → STOP.
```

### Mini-Example — k=2, dims=2 (smallest meaningful case)

```
newC = [[1.0, 2.0],     C = [[1.5, 2.0],
        [3.0, 4.0]]          [3.0, 5.0]]

|diff| matrix:
  ┌──────────┬──────────┬──────────┐
  │          │  dim 0   │  dim 1   │
  ├──────────┼──────────┼──────────┤
  │cluster 0 │  0.5  ★  │  0.0     │
  │cluster 1 │  0.0     │  1.0  ★★ │
  └──────────┴──────────┴──────────┘

Iteration table:
  iter (i,j)   diff   max_val   updated?
  ────────────────────────────────────────
   1   (0,0)   0.5    0.5         ✓
   2   (0,1)   0.0    0.5         ✗
   3   (1,0)   0.0    0.5         ✗
   4   (1,1)   1.0    1.0  ★★     ✓ (winner replaced late)

Result: 1.0
```

### Example 4 — k=1, dims=1 (edge case)

```
newC = [[7.5]]
C    = [[7.5]]
diff  = 0.0
Return 0.0

newC = [[7.5]]
C    = [[3.0]]
diff  = 4.5
Return 4.5
```

---

## 7. Complexity Analysis

```
┌──────────────────────────────────────────────────────────────┐
│  Time:   O(k × dims)                                         │
│          One subtraction + fabsf + comparison per element.   │
│          All arithmetic is O(1) per cell.                    │
│                                                              │
│  Space:  O(1) extra                                          │
│          Only `max_val` and loop counters.                   │
│          No auxiliary matrix needed.                         │
│                                                              │
│  Typical values in firmware:                                 │
│    k=4..10,  dims=3..6  →  at most 60 float ops per call    │
│    Runs on the DSP in well under 1 microsecond.              │
└──────────────────────────────────────────────────────────────┘
```

---

## 8. Follow-up / Optimization — Per-Row Max Variant

**Question:** How would you modify `max_diff` to return the per-cluster
(per-row) maximum change, so you can check convergence independently for
each cluster?

**Answer:** Return an array of size k, where `result[i]` is the maximum
absolute difference across the `dims` dimensions of cluster i.

```c
/*
 * max_diff_per_cluster — per-row maximum absolute difference
 *
 * @param  result  output array of size k; result[i] = max over dims
 */
void max_diff_per_cluster(const float newC[][16],
                          const float C[][16],
                          int k, int dims,
                          float result[])
{
    int i, j;
    for (i = 0; i < k; i++) {
        result[i] = 0.0f;
        for (j = 0; j < dims; j++) {
            float diff = fabsf(newC[i][j] - C[i][j]);
            if (diff > result[i]) result[i] = diff;
        }
    }
}
```

### Use Case: Per-Cluster Early-Stop

```
Suppose k=5 clusters, epsilon=0.01:

  After iteration 7:
  result[] = [0.001, 0.000, 0.050, 0.000, 0.002]
                ✓      ✓       ✗      ✓      ✓
              converged?       not yet!

  Clusters 0,1,3,4 have converged but cluster 2 has not.

  With per-cluster convergence you can:
  a) Continue iterating only cluster 2 (freeze others) → faster convergence.
  b) Flag cluster 2 as an outlier region needing more data.
  c) Debug: identify which cluster is "stuck" in a flat region of the data.
```

```python
def max_diff_per_cluster(new_c: List[List[float]],
                         c:     List[List[float]]) -> List[float]:
    """
    Return per-row maximum absolute difference.
    result[i] = max_j |new_c[i][j] - c[i][j]|
    """
    k    = len(new_c)
    dims = len(new_c[0])
    result = [0.0] * k
    for i in range(k):
        for j in range(dims):
            d = abs(new_c[i][j] - c[i][j])
            if d > result[i]:
                result[i] = d
    return result


# Convergence check with per-cluster logic:
def kmeans_converged(new_c, c, epsilon=0.001):
    per_row = max_diff_per_cluster(new_c, c)
    print("Per-cluster max diffs:", [f"{v:.4f}" for v in per_row])
    return all(v < epsilon for v in per_row)
```

### Global vs Per-Cluster: At-a-Glance

```
┌─────────────────────────────┬────────────────────────────────┐
│  Global max_diff            │  Per-cluster max_diff          │
├─────────────────────────────┼────────────────────────────────┤
│ Returns single float        │ Returns array of k floats      │
│ Simple threshold test       │ Fine-grained convergence info  │
│ Must run until ALL converge │ Can freeze converged clusters  │
│ O(k × dims) time            │ O(k × dims) time               │
│ O(1) space                  │ O(k) space for result array    │
│ Typical in firmware         │ Useful in iterative analytics  │
└─────────────────────────────┴────────────────────────────────┘
```

### Edge Case — NaN, Inf, and Numerical Boundary

```
┌──────────────────────────────────────────────────────────────┐
│ EDGE CASE: empty matrices (k=0 or dims=0)                    │
│   Outer/inner loop body never executes → return 0.0.         │
│   Caller sees "converged" → dangerous if interpreted as      │
│   "no work done"; production code asserts k>=1, dims>=1.     │
│                                                              │
│ EDGE CASE: NaN in newC[i][j]                                 │
│   fabsf(NaN - x) = NaN. Comparison NaN > max_val is FALSE,   │
│   so NaN is silently ignored. The convergence test passes,   │
│   masking a numerical-instability bug. Production hardens    │
│   with isnan() checks before update_centroids.               │
│                                                              │
│ EDGE CASE: +Inf or -Inf differences                          │
│   |Inf - x| = Inf, propagates as max_val=Inf.                │
│   Inf < ε is FALSE → never converges (intended: signal a     │
│   blown-up centroid update).                                 │
│                                                              │
│ EDGE CASE: subnormal floats near 0                           │
│   |1e-40 - 0| ≈ 1e-40, well below any reasonable ε; no       │
│   denormal-flush issue because we only compare, not multiply.│
└──────────────────────────────────────────────────────────────┘
```

### Three-Way Approach Comparison

```
╔═══════════════════════╦═══════════════╦═══════════════╦═══════════════╗
║                       ║ L∞ (max-abs,  ║ L2  (RMS or   ║ Per-cluster   ║
║                       ║  this Q)      ║ Euclidean Σ²) ║ L∞ array      ║
╠═══════════════════════╬═══════════════╬═══════════════╬═══════════════╣
║ Returns               ║ scalar        ║ scalar        ║ k floats      ║
║ Time / element        ║ |sub|, cmp    ║ sub, sqr, sum ║ |sub|, cmp    ║
║ sqrt cost             ║ none          ║ 1 per call    ║ none          ║
║ Sensitivity to outlier║ HIGH (worst)  ║ averaged      ║ HIGH per row  ║
║ Branch-free SIMD      ║ ✓ (vmax,vabs) ║ ✓ (vmla,vsqrt)║ ✓             ║
║ Memory                ║ O(1)          ║ O(1)          ║ O(k)          ║
║ Typical use           ║ firmware k-mn ║ ML training   ║ debug/diagnos ║
║ Bound on Euclidean    ║ ε·sqrt(dims)  ║ ε exact       ║ per-row ε     ║
╚═══════════════════════╩═══════════════╩═══════════════╩═══════════════╝
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Streaming a "running max" is the universal reduction│
│ pattern: identity = 0, op = max, monoidal → trivial │
│ to parallelise (split rows across SIMD lanes, then  │
│ reduce-max across lanes).                           │
└─────────────────────────────────────────────────────┘
```

---

## 9. Connection to Production Code

The source file `sns_odp_bgf_clustering_algo.c` (Behavioral Geofence — BGF)
implements a lightweight k-means variant on the Qualcomm ADSP to cluster
GPS-derived location data **entirely on the device**, without uploading raw
coordinates to the cloud.

The BGF algorithm:
1. Maintains k=4..8 clusters of (latitude, longitude) pairs.
2. After each new GPS fix is assigned to a cluster, recomputes centroids.
3. Calls `max_diff(new_centroids, old_centroids, k, 2)` to decide whether
   the clusters are stable enough to declare them "home", "work", or other
   significant places.
4. When a cluster converges (max_diff < 5 metres in the normalised coordinate
   space), it is promoted to a **geofence boundary** and the HLOS is notified.

The firmware uses `fabsf` (not `sqrtf`) deliberately: computing Euclidean
distance per cluster would cost k square-root operations per iteration.
The max-absolute-difference check is a conservative but computationally cheap
proxy: if the maximum coordinate component change is below ε, the Euclidean
movement is also below ε × sqrt(dims) — still a useful bound for geofence
purposes where the threshold ε is set conservatively large (~10 metres).
