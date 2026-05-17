# Q&A: Sort Array While Tracking Original Indices

**Source:** `qsh_algorithms/odp/behavioral_geofence/src/sns_odp_bgf_clustering_algo.c` — `sort_counts()`
**Difficulty:** MEDIUM
**Tags:** Sorting, Index Tracking, Bubble Sort, Merge Sort, Argsort, In-Place, Companion Arrays

---

## 1. Problem Statement

Given a float array `counts` of length N and a companion integer array `idx` (initially `idx[i] = i`), sort `counts` in **descending order** while keeping `idx` in sync — so that after sorting, `idx[k]` contains the original index of the element now at position `k`.

**Constraints:**
- 1 <= N <= 20 (production: max clusters K = 20)
- counts[i] >= 0.0 (visit counts are non-negative)
- Both arrays must be modified in-place.
- Stable sort preferred (equal counts preserve original relative order).
- Production code uses bubble sort (O(N^2)) — acceptable for small N.
- Optimised variant should use merge sort or heap sort (O(N log N)).

**Example:**
```
Input:
  counts = [3.5, 1.2, 4.8, 2.0]
  idx    = [0,   1,   2,   3  ]

Output (descending):
  counts = [4.8, 3.5, 2.0, 1.2]
  idx    = [2,   0,   3,   1  ]

Interpretation: the element originally at index 2 (count=4.8) is now rank 0.
                the element originally at index 0 (count=3.5) is now rank 1.
```

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│  SORT-WITH-INDEX-TRACKING - END-TO-END PIPELINE                  │
└──────────────────────────────────────────────────────────────────┘

   ┌─────────────┐
   │ counts[N]   │   raw visit counts per cluster (unsorted)
   │ idx[N]=i    │   companion array, identity permutation
   └──────┬──────┘
          │
          ▼
   ┌──────────────────────┐
   │ INIT idx[i] = i      │   establish identity mapping
   └──────┬───────────────┘
          │
          ▼
   ┌──────────────────────────────────────────────────┐
   │ BUBBLE PASS k = 0..N-2                           │
   │ ┌──────────────────────────────────────────┐     │
   │ │ for j = 0..N-2-k:                        │     │
   │ │   if counts[j] < counts[j+1]:            │     │
   │ │     swap(counts[j], counts[j+1])  ◀──┐   │     │
   │ │     swap(idx[j],    idx[j+1])     ◀──┤   │     │
   │ │                       (PAIRED SWAP)──┘   │     │
   │ └──────────────────────────────────────────┘     │
   └──────┬───────────────────────────────────────────┘
          │
          ▼
   ┌──────────────────────┐      ┌────────────────────────┐
   │ counts sorted desc   │      │ idx is the permutation │
   │ idx[k] = orig index  │ ───▶ │ used to reorder         │
   │       of rank-k elt  │      │ companion data         │
   └──────────────────────┘      └────────┬───────────────┘
                                          │
                                          ▼
                              ┌──────────────────────────┐
                              │ output[k] = data[idx[k]] │
                              │ (single permutation pass)│
                              └──────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Every swap MUST be paired - sort the index array    │
│ as a side-effect of sorting the data array.         │
└─────────────────────────────────────────────────────┘

### 2a. Why track original indices?

Sorting a single array is trivial. The challenge here is maintaining a **correspondence** between multiple parallel arrays. In the behavioral geofence context:

```
Before sort:
  cluster index:   0        1        2        3
  visit count:    3.5      1.2      4.8      2.0
  centroid:       C0       C1       C2       C3
  place label:    "Home"   "Gym"    "Work"  "Cafe"

After sort by count (descending):
  rank:            0        1        2        3
  visit count:    4.8      3.5      2.0      1.2
  cluster index:   2        0        3        1
  centroid:       C2       C0       C3       C1
  place label:    "Work"  "Home"  "Cafe"   "Gym"

The application layer receives:
  output_api[0] = clusters[idx[0]] = clusters[2] = Work
  output_api[1] = clusters[idx[1]] = clusters[0] = Home
  ...
```

The `idx` array acts as an **indirection layer**: sort it alongside counts so we know which original cluster each rank corresponds to.

### 2b. The companion-array sorting pattern

This pattern is universal in systems programming:

```
Pattern: Sort array A while keeping array B (and C, D...) in sync.

Most general approach:
  1. Create pairs: [(A[i], B[i], i) for all i]
  2. Sort pairs by A[i]
  3. Unpack back into A and B

Or: argsort A to get permutation P, then apply P to both A and B.

In-place variant (for bubble/insertion sort):
  Every time you swap A[i] with A[j], ALSO swap B[i] with B[j].
  The swap operations stay in sync automatically.
```

### 2c. Visual: what a swap looks like

```
Before swap at positions i=1, j=2:
  counts: [3.5 | 1.2 | 4.8 | 2.0]
               i=1   i=2
  idx:    [0   |  1  |  2  |  3 ]

Step: counts[1] < counts[2], so SWAP both arrays:
  counts: [3.5 | 4.8 | 1.2 | 2.0]   ← values swapped
  idx:    [0   |  2  |  1  |  3 ]   ← indices swapped in sync
               i=1   i=2
```

---

## 3. Visual Walkthrough

### State-Evolution: data[] and idx[] Across 4 Swap Operations

```
Tracking arrays through every swap during a descending bubble sort.
Initial: counts=[3.5, 1.2, 4.8, 2.0], idx=[0, 1, 2, 3]

┌─────────┬─────────────────────────┬─────────────────────────┐
│ Swap #  │ counts[]                │ idx[]                   │
├─────────┼─────────────────────────┼─────────────────────────┤
│ START   │ [3.5][1.2][4.8][2.0]    │ [ 0 ][ 1 ][ 2 ][ 3 ]    │
│         │       ▶j=1  ▶j+1=2      │                         │
│ Swap 1  │ counts[1]<counts[2]:    │ swap idx[1]<->idx[2]    │
│ (j=1,2) │ swap 1.2<->4.8          │                         │
│         │ [3.5][4.8][1.2][2.0] ✓  │ [ 0 ][ 2 ][ 1 ][ 3 ] ✓  │
├─────────┼─────────────────────────┼─────────────────────────┤
│         │            ▶j=2  ▶j+1=3 │                         │
│ Swap 2  │ counts[2]<counts[3]:    │ swap idx[2]<->idx[3]    │
│ (j=2,3) │ swap 1.2<->2.0          │                         │
│         │ [3.5][4.8][2.0][1.2] ✓  │ [ 0 ][ 2 ][ 3 ][ 1 ] ✓  │
├─────────┼─────────────────────────┼─────────────────────────┤
│         │  ▶j=0  ▶j+1=1           │                         │
│ Swap 3  │ counts[0]<counts[1]:    │ swap idx[0]<->idx[1]    │
│ (j=0,1) │ swap 3.5<->4.8          │                         │
│         │ [4.8][3.5][2.0][1.2] ✓  │ [ 2 ][ 0 ][ 3 ][ 1 ] ✓  │
├─────────┼─────────────────────────┼─────────────────────────┤
│ Swap 4  │ (no more swaps needed - │ array is sorted)        │
│         │ [4.8][3.5][2.0][1.2] ✓  │ [ 2 ][ 0 ][ 3 ][ 1 ] ✓  │
└─────────┴─────────────────────────┴─────────────────────────┘

INVARIANT after every swap:
  counts[k] is the value originally at position idx[k]
  i.e., original[idx[k]] == counts[k]   for all k
```

### Step-by-Step Trace Table (Bubble Pass 1)

```
┌─────┬──────────┬─────────────────────┬──────────┬─────────────┐
│ Pos │ Compare  │ counts[j], counts[j+1] │ Action   │ State after │
├─────┼──────────┼─────────────────────┼──────────┼─────────────┤
│ j=0 │ 3.5 ?  1.2 │ 3.5 > 1.2           │ ✗ NO SWAP│ [3.5,1.2,4.8,2.0]│
│ j=1 │ 1.2 ?  4.8 │ 1.2 < 4.8           │ ✓ SWAP   │ [3.5,4.8,1.2,2.0]│
│ j=2 │ 1.2 ?  2.0 │ 1.2 < 2.0           │ ✓ SWAP   │ [3.5,4.8,2.0,1.2]│
└─────┴──────────┴─────────────────────┴──────────┴─────────────┘
```

### Full Bubble Sort - Descending, 4 Elements

```
Initial state:
  counts = [3.5,  1.2,  4.8,  2.0]
  idx    = [0,    1,    2,    3  ]

============================
PASS 1 (i=0): bubble largest to front
============================

Step 1: Compare pos 0 and 1
  counts[0]=3.5 vs counts[1]=1.2
  3.5 > 1.2 → descending order → NO SWAP
  counts = [3.5,  1.2,  4.8,  2.0]   (unchanged)
  idx    = [0,    1,    2,    3  ]

Step 2: Compare pos 1 and 2
  counts[1]=1.2 vs counts[2]=4.8
  1.2 < 4.8 → SWAP (want larger first)
  counts = [3.5,  4.8,  1.2,  2.0]
  idx    = [0,    2,    1,    3  ]
          ↑ 2 and 1 swapped in idx ↑

Step 3: Compare pos 2 and 3
  counts[2]=1.2 vs counts[3]=2.0
  1.2 < 2.0 → SWAP
  counts = [3.5,  4.8,  2.0,  1.2]
  idx    = [0,    2,    3,    1  ]
                        ↑ 3 and 1 swapped ↑

End of Pass 1:
  counts = [3.5,  4.8,  2.0,  1.2]
  idx    = [0,    2,    3,    1  ]
  Note: 4.8 bubbled to pos 1 (not pos 0 yet — we sort descending
        and bubble passes push large values to the LEFT in my trace above?
        Actually bubble sort for descending: we swap when left < right.)

  Status: 1.2 (smallest) is now fixed at the end ✓

============================
PASS 2 (i=1): fix second-largest at pos 1
============================

Step 1: Compare pos 0 and 1
  counts[0]=3.5 vs counts[1]=4.8
  3.5 < 4.8 → SWAP
  counts = [4.8,  3.5,  2.0,  1.2]
  idx    = [2,    0,    3,    1  ]
           ↑ 2 and 0 swapped in idx ↑

Step 2: Compare pos 1 and 2
  counts[1]=3.5 vs counts[2]=2.0
  3.5 > 2.0 → descending order → NO SWAP
  counts = [4.8,  3.5,  2.0,  1.2]   (unchanged)
  idx    = [2,    0,    3,    1  ]

  (pos 3 already fixed — skip)

End of Pass 2:
  counts = [4.8,  3.5,  2.0,  1.2]
  idx    = [2,    0,    3,    1  ]
  Status: 1.2 and 2.0 are fixed ✓

============================
PASS 3 (i=2): verify remaining
============================

Step 1: Compare pos 0 and 1
  counts[0]=4.8 vs counts[1]=3.5
  4.8 > 3.5 → NO SWAP

  Nothing swapped in this pass → array is sorted → EARLY EXIT

============================
FINAL STATE:
  counts = [4.8,  3.5,  2.0,  1.2]
  idx    = [2,    0,    3,    1  ]

Verification:
  idx[0]=2 → original counts[2]=4.8 ✓ (now at rank 0)
  idx[1]=0 → original counts[0]=3.5 ✓ (now at rank 1)
  idx[2]=3 → original counts[3]=2.0 ✓ (now at rank 2)
  idx[3]=1 → original counts[1]=1.2 ✓ (now at rank 3)
```

---

## 4. Approach & Algorithm

### 4a. Bubble Sort with Companion Array

```
Algorithm: bubble_sort_descending_with_idx
==========================================
INPUT:  counts[0..n-1], idx[0..n-1]  (idx initially = [0,1,2,...,n-1])
OUTPUT: counts sorted descending, idx reordered in sync

for i from 0 to n-2:             // n-1 passes
    swapped = false
    for j from 0 to n-2-i:      // inner loop shrinks each pass
        if counts[j] < counts[j+1]:     // descending: swap if out of order
            swap(counts[j], counts[j+1])
            swap(idx[j],    idx[j+1])   // CRITICAL: sync companion array
            swapped = true
    if not swapped:
        break                     // early exit if no swaps in a pass

Correctness: Each pass moves the current maximum to its final position.
             The idx array faithfully tracks every element movement.
```

### 4b. Merge Sort with Companion Array

```
Algorithm: merge_sort_descending_with_idx (recursive)
=======================================================

merge_sort(counts, idx, left, right):
    if left >= right: return              // base case: 0 or 1 element

    mid = (left + right) / 2
    merge_sort(counts, idx, left, mid)    // sort left half
    merge_sort(counts, idx, mid+1, right) // sort right half
    merge(counts, idx, left, mid, right)  // merge two sorted halves

merge(counts, idx, left, mid, right):
    // Create temporary copies of both sub-arrays (both counts AND idx)
    L_counts = counts[left..mid]
    R_counts = counts[mid+1..right]
    L_idx    = idx[left..mid]
    R_idx    = idx[mid+1..right]

    i=0, j=0, k=left
    while i < len(L) and j < len(R):
        if L_counts[i] >= R_counts[j]:   // descending: take larger first
            counts[k] = L_counts[i]
            idx[k]    = L_idx[i]
            i++
        else:
            counts[k] = R_counts[j]
            idx[k]    = R_idx[j]
            j++
        k++

    // Copy remaining elements
    while i < len(L): counts[k]=L_counts[i], idx[k]=L_idx[i]; i++; k++
    while j < len(R): counts[k]=R_counts[j], idx[k]=R_idx[j]; j++; k++
```

---

## 5. Annotated Solutions

### 5a. C Implementation (Bubble Sort — matching production style)

```c
/*
 * sort_counts_bubble - Sort float array descending with companion int array.
 *
 * This mirrors the sort_counts() function in sns_odp_bgf_clustering_algo.c.
 * Production uses bubble sort because N (number of clusters) is at most 20,
 * making O(N^2) acceptable.
 *
 * Parameters:
 *   counts : float array to sort in descending order (modified in place)
 *   idx    : companion integer array (modified in place, same swaps as counts)
 *   n      : number of elements
 */
void sort_counts_bubble(float *counts, int *idx, int n) {
    int i, j;
    int swapped;

    for (i = 0; i < n - 1; i++) {
        swapped = 0;

        /*
         * Inner loop: bubble largest remaining element to position i.
         * Upper bound shrinks by 1 each pass (last i elements are sorted).
         */
        for (j = 0; j < n - 1 - i; j++) {
            /*
             * Descending sort: swap when left element is SMALLER than right.
             * For ascending sort, swap when left > right.
             */
            if (counts[j] < counts[j + 1]) {
                /* Swap counts — standard temp-variable swap */
                float tmp_count = counts[j];
                counts[j]       = counts[j + 1];
                counts[j + 1]   = tmp_count;

                /*
                 * Swap idx — MUST mirror every swap in counts.
                 * This is the key to maintaining the bijection between
                 * rank position and original index.
                 */
                int tmp_idx = idx[j];
                idx[j]      = idx[j + 1];
                idx[j + 1]  = tmp_idx;

                swapped = 1;
            }
        }

        /* Early exit optimisation: if no swaps occurred in this pass,
         * the array is fully sorted. Saves up to O(N) iterations. */
        if (!swapped) {
            break;
        }
    }
}

/*
 * sort_counts_init_idx - Initialise the idx companion array.
 * Called before sort_counts_bubble() when idx needs to be reset.
 *
 * After this call, idx[i] = i for all i.
 */
void sort_counts_init_idx(int *idx, int n) {
    int i;
    for (i = 0; i < n; i++) {
        idx[i] = i;
    }
}

/*
 * Usage example:
 *   float counts[] = {3.5f, 1.2f, 4.8f, 2.0f};
 *   int   idx[]    = {0, 1, 2, 3};
 *   sort_counts_bubble(counts, idx, 4);
 *   // counts = {4.8, 3.5, 2.0, 1.2}
 *   // idx    = {2, 0, 3, 1}
 */
```

### 5b. C Implementation (Merge Sort — optimised variant)

```c
#include <string.h>   /* for memcpy */
#include <stdlib.h>   /* for malloc/free */

/*
 * merge_helper - Merge two sorted sub-arrays in descending order.
 * Both counts[] and idx[] are merged in sync.
 */
static void merge_helper(float *counts, int *idx,
                         int left, int mid, int right,
                         float *tmp_counts, int *tmp_idx) {
    int i = left, j = mid + 1, k = left;

    /* Merge phase: pick the larger of the two front elements */
    while (i <= mid && j <= right) {
        if (counts[i] >= counts[j]) {
            tmp_counts[k] = counts[i];
            tmp_idx[k]    = idx[i];
            i++;
        } else {
            tmp_counts[k] = counts[j];
            tmp_idx[k]    = idx[j];
            j++;
        }
        k++;
    }
    /* Copy remaining elements from left sub-array */
    while (i <= mid) {
        tmp_counts[k] = counts[i];
        tmp_idx[k]    = idx[i];
        i++; k++;
    }
    /* Copy remaining elements from right sub-array */
    while (j <= right) {
        tmp_counts[k] = counts[j];
        tmp_idx[k]    = idx[j];
        j++; k++;
    }
    /* Copy merged result back to original arrays */
    memcpy(counts + left, tmp_counts + left, (right - left + 1) * sizeof(float));
    memcpy(idx    + left, tmp_idx    + left, (right - left + 1) * sizeof(int));
}

static void merge_sort_helper(float *counts, int *idx, int left, int right,
                               float *tmp_counts, int *tmp_idx) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    merge_sort_helper(counts, idx, left,    mid,   tmp_counts, tmp_idx);
    merge_sort_helper(counts, idx, mid + 1, right, tmp_counts, tmp_idx);
    merge_helper(counts, idx, left, mid, right, tmp_counts, tmp_idx);
}

void sort_counts_merge(float *counts, int *idx, int n) {
    float *tmp_counts = (float *)malloc(n * sizeof(float));
    int   *tmp_idx    = (int   *)malloc(n * sizeof(int));
    if (!tmp_counts || !tmp_idx) { free(tmp_counts); free(tmp_idx); return; }

    merge_sort_helper(counts, idx, 0, n - 1, tmp_counts, tmp_idx);

    free(tmp_counts);
    free(tmp_idx);
}
```

### 5c. Python — Multiple Approaches

```python
from typing import List, Tuple
import copy

# -----------------------------------------------------------------------
# Approach 1: Bubble sort (matching C production code)
# -----------------------------------------------------------------------
def bubble_sort_descending_with_idx(counts: List[float],
                                     idx: List[int]) -> None:
    """
    Sort `counts` descending in-place, keeping `idx` in sync.
    Modifies both lists in place. O(n^2) time, O(1) extra space.

    Parameters
    ----------
    counts : list of float — values to sort (descending)
    idx    : list of int   — companion index array, modified in sync
    """
    n = len(counts)
    assert len(idx) == n, "counts and idx must be same length"

    for i in range(n - 1):           # n-1 passes
        swapped = False
        for j in range(n - 1 - i):   # inner loop shrinks each pass
            # Descending: swap if left element is SMALLER
            if counts[j] < counts[j + 1]:
                # Swap counts
                counts[j], counts[j + 1] = counts[j + 1], counts[j]
                # Swap idx — mirror every swap in counts
                idx[j],    idx[j + 1]    = idx[j + 1],    idx[j]
                swapped = True
        if not swapped:
            break     # Early exit: no swaps → already sorted


# -----------------------------------------------------------------------
# Approach 2: Merge sort (O(n log n), with companion array)
# -----------------------------------------------------------------------
def merge_sort_descending_with_idx(counts: List[float],
                                    idx: List[int],
                                    left: int = 0,
                                    right: int = None) -> None:
    """
    Recursive merge sort — descending — keeping idx in sync.
    O(n log n) time, O(n) extra space for merge buffers.
    """
    if right is None:
        right = len(counts) - 1

    if left >= right:
        return  # Base case: 0 or 1 element

    mid = left + (right - left) // 2

    # Sort each half
    merge_sort_descending_with_idx(counts, idx, left, mid)
    merge_sort_descending_with_idx(counts, idx, mid + 1, right)

    # Merge the two sorted halves
    _merge(counts, idx, left, mid, right)


def _merge(counts: List[float], idx: List[int],
           left: int, mid: int, right: int) -> None:
    """
    Merge counts[left..mid] and counts[mid+1..right] in descending order.
    idx is kept in sync with every element movement.
    """
    # Temporary copies (both counts and idx sub-arrays)
    L_c = counts[left : mid + 1][:]
    R_c = counts[mid + 1 : right + 1][:]
    L_i = idx[left : mid + 1][:]
    R_i = idx[mid + 1 : right + 1][:]

    i, j, k = 0, 0, left

    while i < len(L_c) and j < len(R_c):
        if L_c[i] >= R_c[j]:       # >= for stable descending sort
            counts[k] = L_c[i];  idx[k] = L_i[i];  i += 1
        else:
            counts[k] = R_c[j];  idx[k] = R_i[j];  j += 1
        k += 1

    while i < len(L_c):
        counts[k] = L_c[i];  idx[k] = L_i[i];  i += 1;  k += 1
    while j < len(R_c):
        counts[k] = R_c[j];  idx[k] = R_i[j];  j += 1;  k += 1


# -----------------------------------------------------------------------
# Approach 3: Python's argsort — cleanest, most idiomatic
# -----------------------------------------------------------------------
def argsort_descending(counts: List[float]) -> List[int]:
    """
    Return indices that would sort `counts` in descending order.
    This is equivalent to numpy's argsort with a reversal.

    Example:
      counts = [3.5, 1.2, 4.8, 2.0]
      → sorted indices = [2, 0, 3, 1]  (4.8 first, 1.2 last)
    """
    # Key: sort (value, original_index) pairs by value descending
    # The lambda returns (-count) to achieve descending sort with
    # Python's default ascending sorted().
    indexed = sorted(enumerate(counts), key=lambda pair: pair[1], reverse=True)
    sorted_idx    = [pair[0] for pair in indexed]
    sorted_counts = [pair[1] for pair in indexed]
    return sorted_counts, sorted_idx


def apply_argsort(counts: List[float], idx: List[int]) -> Tuple[List[float], List[int]]:
    """
    Compute argsort of counts, apply to both counts and idx.
    Returns NEW sorted copies (not in-place).
    """
    n = len(counts)
    # argsort: perm[k] = original index of element at rank k
    perm = sorted(range(n), key=lambda i: counts[i], reverse=True)
    sorted_counts = [counts[perm[k]] for k in range(n)]
    sorted_idx    = [idx[perm[k]]    for k in range(n)]
    return sorted_counts, sorted_idx


# -----------------------------------------------------------------------
# Demonstration and verification
# -----------------------------------------------------------------------
def demo():
    print("=" * 60)
    print("Example: counts=[3.5, 1.2, 4.8, 2.0], idx=[0,1,2,3]")
    print("=" * 60)

    # Test bubble sort
    counts1 = [3.5, 1.2, 4.8, 2.0]
    idx1    = [0, 1, 2, 3]
    print("\nBubble Sort (in-place):")
    print(f"  Before: counts={counts1}, idx={idx1}")
    bubble_sort_descending_with_idx(counts1, idx1)
    print(f"  After:  counts={counts1}, idx={idx1}")

    # Test merge sort
    counts2 = [3.5, 1.2, 4.8, 2.0]
    idx2    = [0, 1, 2, 3]
    print("\nMerge Sort (in-place):")
    print(f"  Before: counts={counts2}, idx={idx2}")
    merge_sort_descending_with_idx(counts2, idx2)
    print(f"  After:  counts={counts2}, idx={idx2}")

    # Test argsort
    counts3 = [3.5, 1.2, 4.8, 2.0]
    idx3    = [0, 1, 2, 3]
    print("\nArgsort (new lists):")
    print(f"  Before: counts={counts3}, idx={idx3}")
    counts3_s, idx3_s = apply_argsort(counts3, idx3)
    print(f"  After:  counts={counts3_s}, idx={idx3_s}")

    # Verify all three methods agree
    assert counts1 == counts2 == counts3_s, "Mismatch in sorted counts!"
    assert idx1    == idx2    == idx3_s,    "Mismatch in sorted idx!"
    print("\nAll three methods produce identical results. ✓")

    # Demonstrate production use case
    print("\n" + "=" * 60)
    print("Production use case: reorder clusters by visit count")
    print("=" * 60)
    clusters = [
        {"label": "Home", "centroid": [1,1,0,0]},
        {"label": "Gym",  "centroid": [0,1,1,0]},
        {"label": "Work", "centroid": [0,0,1,1]},
        {"label": "Cafe", "centroid": [1,0,0,1]},
    ]
    visit_counts = [15.0, 3.0, 10.0, 5.0]
    idx = list(range(len(clusters)))

    print(f"\nBefore sort:")
    for i in range(len(clusters)):
        print(f"  idx={i}: {clusters[i]['label']}, visits={visit_counts[i]}")

    bubble_sort_descending_with_idx(visit_counts, idx)

    print(f"\nAfter sort (most visited first):")
    for rank in range(len(clusters)):
        original_idx = idx[rank]
        print(f"  Rank {rank}: {clusters[original_idx]['label']}, "
              f"visits={visit_counts[rank]}")


if __name__ == "__main__":
    demo()
```

---

## 6. Dry Run with Multiple Examples

### Mini-Example: 3-Element Quick Trace

```
Tiny case to memorize the pattern:

Initial: counts=[1.0, 3.0, 2.0], idx=[0, 1, 2]

Pass 1:
  j=0: 1.0 < 3.0 → SWAP
       counts=[3.0, 1.0, 2.0], idx=[1, 0, 2]
  j=1: 1.0 < 2.0 → SWAP
       counts=[3.0, 2.0, 1.0], idx=[1, 2, 0]

Pass 2:
  j=0: 3.0 > 2.0 → no swap
  → swapped=False → EARLY EXIT

FINAL: counts=[3.0, 2.0, 1.0], idx=[1, 2, 0]
       rank 0 → original idx 1 ✓
       rank 1 → original idx 2 ✓
       rank 2 → original idx 0 ✓
```

### Edge Case: Single-Element / Empty Input

```
Edge case A - N=0 (empty array):
  counts = [] , idx = []
  Outer loop bound: i in range(0-1) = empty
  → no iterations, returns immediately ✓

Edge case B - N=1 (single element):
  counts = [42.0], idx = [0]
  Outer loop bound: i in range(0..-1) = empty
  → no iterations, returns immediately ✓
  Result: counts=[42.0], idx=[0] (unchanged)

Edge case C - All equal values (boundary for stability):
  counts = [5.0, 5.0, 5.0, 5.0]
  idx    = [0,   1,   2,   3  ]
  Pass 1: every compare hits "5.0 < 5.0" = false → NO SWAPS
  swapped=false → EARLY EXIT after pass 1
  Result: idx unchanged → [0,1,2,3] (stable!) ✓

Edge case D - Reverse-sorted (worst case input):
  counts = [1.0, 2.0, 3.0, 4.0]  (ascending; we want descending)
  idx    = [0,   1,   2,   3  ]
  N-1 passes needed, each does N-1-i swaps
  Total swaps = N*(N-1)/2 = 6 for N=4
  Final: counts=[4.0,3.0,2.0,1.0], idx=[3,2,1,0]
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Empty/single-element inputs are handled by the loop │
│ bounds themselves - no special-case code needed.    │
└─────────────────────────────────────────────────────┘

### Tradeoff Comparison: Index Tracking vs Companion Struct vs Handle/ID

```
┌──────────────────────┬─────────────┬──────────────┬────────────────┐
│ Approach             │ Memory       │ Cache Locality│ Sort Cost      │
├──────────────────────┼─────────────┼──────────────┼────────────────┤
│ Companion idx[]      │ +N*4 bytes   │ ✓ tight (2   │ 2 swaps/comp   │
│ (this Q&A)           │              │ small arrays)│ (data + idx)   │
├──────────────────────┼─────────────┼──────────────┼────────────────┤
│ Companion struct     │ Same as data │ ✗ wider data │ 1 swap/comp    │
│ {key, payload}[]     │ + payload    │ moves more   │ (struct copy   │
│                      │              │ bytes        │ may be large)  │
├──────────────────────┼─────────────┼──────────────┼────────────────┤
│ Handle / ID with     │ +N*4 bytes   │ ✗ pointer    │ 1 ptr swap/cmp │
│ pointer indirection  │ + indirection│ chase / cache│ (cheap) but    │
│                      │              │ misses       │ load to compare│
├──────────────────────┼─────────────┼──────────────┼────────────────┤
│ argsort() permutation│ +N*4 bytes   │ ✓ best - data│ Indirect access│
│ (compute then apply) │ (just perm)  │ untouched    │ during compare │
└──────────────────────┴─────────────┴──────────────┴────────────────┘

Recommendation:
  Small payload (< 16 bytes):    Companion struct (1 swap)
  Large payload (> 64 bytes):    Handle/argsort (avoid copies)
  Small N + multiple parallel    Companion idx[] (this Q&A pattern -
   companion arrays:             one sort drives reorder of all)
```

### Example 2: 5 Elements with Ties

```
Initial:
  counts = [5.0, 3.0, 5.0, 1.0, 3.0]
  idx    = [0,   1,   2,   3,   4  ]
  (counts[0] == counts[2] and counts[1] == counts[4])

============================
PASS 1:
============================
  j=0: counts[0]=5.0 vs counts[1]=3.0 → 5.0 > 3.0 → NO SWAP
  j=1: counts[1]=3.0 vs counts[2]=5.0 → 3.0 < 5.0 → SWAP
    counts=[5.0, 5.0, 3.0, 1.0, 3.0], idx=[0,2,1,3,4]
  j=2: counts[2]=3.0 vs counts[3]=1.0 → 3.0 > 1.0 → NO SWAP
  j=3: counts[3]=1.0 vs counts[4]=3.0 → 1.0 < 3.0 → SWAP
    counts=[5.0, 5.0, 3.0, 3.0, 1.0], idx=[0,2,1,4,3]

End of Pass 1: 1.0 fixed at pos 4 ✓

============================
PASS 2:
============================
  j=0: 5.0 vs 5.0 → equal → NO SWAP (stable: idx[0]=0 stays before idx[1]=2)
  j=1: 5.0 vs 3.0 → NO SWAP
  j=2: 3.0 vs 3.0 → equal → NO SWAP (stable: idx[2]=1 stays before idx[3]=4)

End of Pass 2: 1.0 already fixed, 3.0 fixed ✓

============================
PASS 3:
============================
  j=0: 5.0 vs 5.0 → NO SWAP

No swaps → EARLY EXIT

============================
FINAL:
  counts = [5.0,  5.0,  3.0,  3.0,  1.0]
  idx    = [0,    2,    1,    4,    3  ]

Interpretation:
  Rank 0: original idx 0, count=5.0  (tie-winner: lower original index first)
  Rank 1: original idx 2, count=5.0
  Rank 2: original idx 1, count=3.0  (tie-winner: lower original index first)
  Rank 3: original idx 4, count=3.0
  Rank 4: original idx 3, count=1.0

Stable sort property: for equal counts, the element with the lower
original index appears earlier in the sorted result. ✓
```

### Example 3: Already Sorted (Best Case for Bubble Sort)

```
Initial:
  counts = [10.0, 7.0, 4.0, 2.0]
  idx    = [0,    1,   2,   3  ]

PASS 1:
  j=0: 10.0 > 7.0 → NO SWAP
  j=1: 7.0  > 4.0 → NO SWAP
  j=2: 4.0  > 2.0 → NO SWAP
  swapped = False → EARLY EXIT after just 1 pass!

FINAL (unchanged):
  counts = [10.0, 7.0, 4.0, 2.0]
  idx    = [0,    1,   2,   3  ]

Cost: O(N) comparisons (N-1 comparisons in 1 pass) — optimal for sorted input.
```

### Example 4: Merge Sort Trace

```
merge_sort([2.0, 4.8, 1.2, 3.5], [1, 2, 0, 3], left=0, right=3)

Divide:
  Left half:  [2.0, 4.8], [1,2]   → merge_sort(left=0, right=1)
  Right half: [1.2, 3.5], [0,3]   → merge_sort(left=2, right=3)

Solving left half: merge_sort([2.0, 4.8], [1,2], 0, 1)
  Divide: [2.0],[1] and [4.8],[2]
  Merge:  4.8 > 2.0 → take 4.8 first
  Result: counts[0..1]=[4.8,2.0], idx[0..1]=[2,1]

Solving right half: merge_sort([1.2, 3.5], [0,3], 2, 3)
  Divide: [1.2],[0] and [3.5],[3]
  Merge:  3.5 > 1.2 → take 3.5 first
  Result: counts[2..3]=[3.5,1.2], idx[2..3]=[3,0]

State before final merge:
  counts = [4.8, 2.0, 3.5, 1.2]
  idx    = [2,   1,   3,   0  ]
            ↑←  sorted  →↑  ↑← sorted →↑

Final merge: merge([4.8,2.0],[2,1], [3.5,1.2],[3,0])
  i=0, j=2, k=0:
    counts[0]=4.8 vs counts[2]=3.5 → 4.8 >= 3.5 → take left
    result[0]=4.8, idx[0]=2;  i=1

  i=1, j=2, k=1:
    counts[1]=2.0 vs counts[2]=3.5 → 2.0 < 3.5 → take right
    result[1]=3.5, idx[1]=3;  j=3

  i=1, j=3, k=2:
    counts[1]=2.0 vs counts[3]=1.2 → 2.0 >= 1.2 → take left
    result[2]=2.0, idx[2]=1;  i=2

  i=2 > mid=1, copy remaining right:
    result[3]=1.2, idx[3]=0

FINAL:
  counts = [4.8, 3.5, 2.0, 1.2]
  idx    = [2,   3,   1,   0  ]

Wait — this differs from the bubble sort result (idx=[2,0,3,1]).
That's because the initial idx was [1,2,0,3] not [0,1,2,3]!
Let me redo with the standard initial idx=[0,1,2,3]:

merge_sort([3.5, 1.2, 4.8, 2.0], [0,1,2,3], 0, 3)
Left:  merge_sort([3.5,1.2],[0,1],0,1) → [3.5,1.2],[0,1] (3.5>1.2, no swap)
Right: merge_sort([4.8,2.0],[2,3],2,3) → [4.8,2.0],[2,3] (4.8>2.0, no swap)

State: counts=[3.5,1.2,4.8,2.0], idx=[0,1,2,3]

Final merge([3.5,1.2],[0,1], [4.8,2.0],[2,3]):
  3.5 vs 4.8 → take 4.8 → result[0]=4.8, idx[0]=2
  3.5 vs 2.0 → take 3.5 → result[1]=3.5, idx[1]=0
  1.2 vs 2.0 → take 2.0 → result[2]=2.0, idx[2]=3
  copy 1.2   →            result[3]=1.2, idx[3]=1

FINAL:
  counts = [4.8, 3.5, 2.0, 1.2]
  idx    = [2,   0,   3,   1  ]   ✓ matches bubble sort result
```

---

## 7. Python's argsort — One-Liner

```python
# Method 1: sorted with key and enumerate
counts = [3.5, 1.2, 4.8, 2.0]
sorted_pairs = sorted(enumerate(counts), key=lambda x: x[1], reverse=True)
sorted_idx    = [p[0] for p in sorted_pairs]   # [2, 0, 3, 1]
sorted_counts = [p[1] for p in sorted_pairs]   # [4.8, 3.5, 2.0, 1.2]

# Method 2: numpy argsort (if numpy available)
import numpy as np
arr = np.array([3.5, 1.2, 4.8, 2.0])
perm = np.argsort(arr)[::-1]           # argsort gives ascending; reverse for descending
# perm = [2, 0, 3, 1]
sorted_arr = arr[perm]                 # [4.8, 3.5, 2.0, 1.2]

# How argsort works internally:
#   argsort(arr) returns permutation P such that arr[P] is sorted ascending.
#   arr = [3.5, 1.2, 4.8, 2.0]
#   P   = [1, 3, 0, 2]  (ascending: 1.2 at idx 1, 2.0 at idx 3, ...)
#   arr[P] = [1.2, 2.0, 3.5, 4.8]  ✓
#   Reverse: P[::-1] = [2, 0, 3, 1]  → descending order

# One-liner to sort ANY companion arrays using the same permutation:
counts = [3.5, 1.2, 4.8, 2.0]
labels = ["A", "B", "C", "D"]
perm = sorted(range(len(counts)), key=lambda i: counts[i], reverse=True)
sorted_counts = [counts[i] for i in perm]   # [4.8, 3.5, 2.0, 1.2]
sorted_labels = [labels[i] for i in perm]   # ['C', 'A', 'D', 'B']
# Works for arbitrarily many companion arrays with the SAME permutation.
```

---

## 8. Production Use: Reordering Output API Array

```
Production pattern in sns_odp_bgf_clustering_algo.c:

STEP 1 — Sort counts with companion idx array:
  counts = [15.0, 3.0, 10.0, 5.0]  (visit counts for clusters 0,1,2,3)
  idx    = [0,    1,   2,    3   ]  (initialised)
  sort_counts(counts, idx, n_clusters)
  → counts = [15.0, 10.0, 5.0, 3.0]
  → idx    = [0,    2,    3,   1  ]

STEP 2 — Use idx to reorder output_api:
  for (rank = 0; rank < n_clusters; rank++) {
      int cluster_id = idx[rank];            // original cluster index
      output_api[rank] = clusters[cluster_id];  // copy cluster data by rank
  }

  output_api[0] = clusters[0]  (Home, 15 visits)  ← most visited
  output_api[1] = clusters[2]  (Work, 10 visits)
  output_api[2] = clusters[3]  (Cafe,  5 visits)
  output_api[3] = clusters[1]  (Gym,   3 visits)  ← least visited

ASCII diagram:
  clusters[]:         [Home] [Gym]  [Work] [Cafe]
  idx after sort:     [  0,    2,     3,     1  ]
                         |     |      |      |
  output_api[]:       [Home] [Work] [Cafe] [Gym]
  (sorted by visits)    15     10     5     3

This pattern avoids copying the (potentially large) cluster data during
sorting — only the lightweight idx array is moved, and a single final
pass constructs the output in the correct order.
```

---

## 9. Complexity Analysis

```
+--------------------+----------+-----------+---------+-----------+
| Algorithm          | Best     | Average   | Worst   | Space     |
+--------------------+----------+-----------+---------+-----------+
| Bubble sort        | O(n)     | O(n^2)    | O(n^2)  | O(1)      |
| Insertion sort     | O(n)     | O(n^2)    | O(n^2)  | O(1)      |
| Selection sort     | O(n^2)   | O(n^2)    | O(n^2)  | O(1)      |
| Merge sort         | O(n logn)| O(n logn) | O(n logn)| O(n)     |
| Heap sort          | O(n logn)| O(n logn) | O(n logn)| O(1)     |
| Tim sort (Python)  | O(n)     | O(n logn) | O(n logn)| O(n)     |
| Counting sort (int)| O(n+k)   | O(n+k)    | O(n+k)  | O(k)      |
+--------------------+----------+-----------+---------+-----------+

For n=K (number of clusters), K<=20:
  Bubble sort worst case: 20^2 = 400 comparisons → trivially fast.
  Merge sort saves: 20*log2(20) ≈ 86 comparisons.
  At K=20 the crossover barely matters.

When does sorting algorithm choice matter?
  n < 16:   Insertion sort wins (cache-friendly, low constant)
  n < 128:  Bubble/insertion OK; merge sort marginal benefit
  n > 128:  Merge sort or Tim sort strongly preferred
  n > 1000: For K-means with many clusters, heap sort preferred
            (O(1) extract-min as you process)

+------------------+------------------+
| K (clusters)     | Recommended sort |
+------------------+------------------+
| K <= 10          | Bubble (simple)  |
| 10 < K <= 100    | Insertion sort   |
| 100 < K <= 10000 | Merge sort       |
| K > 10000        | Heap sort / Tim  |
+------------------+------------------+

ADSP production: K=10-20 → Bubble sort is the correct choice.
```

---

## 10. Follow-up / Optimization

### Q: What if we only need the top-M clusters (M < K)?

```
Partial sort — find M largest elements without fully sorting:

Option A: Selection (O(M*K)):
  for m in range(M):
      max_pos = argmax(counts[m:])
      swap(counts[m], counts[max_pos])
      swap(idx[m],    idx[max_pos])
  Time: O(M*K) — good when M << K

Option B: nth_element + partial_sort (C++ STL):
  nth_element in O(K) puts the Mth element in its correct position.
  Then sort just the first M elements in O(M log M).
  Total: O(K + M log M)

Option C: Min-heap of size M (O(K log M)):
  Maintain a min-heap of the M highest-count clusters.
  Process each cluster in O(log M).
  Final extract gives sorted top-M in O(M log M).
```

### Q: How to handle float precision in comparisons?

```
Floating-point counts can be equal to machine epsilon but not bitwise equal.
Production code often uses:
  if (counts[j] < counts[j+1] - EPSILON):
      swap(...)

Or for visit counts (integers stored as float):
  Actually visit counts ARE integers in the production code — they're
  stored as uint32_t and cast to float for the sort comparison.
  Integer equality is exact → no epsilon needed.

If true floating-point: use a stable sort with epsilon-based tie-breaking
to avoid non-deterministic ordering across runs.
```

### Q: Is there a sort-free alternative?

```
For K <= 20, we can use an insertion-based structure:
  Maintain a sorted list (descending) at all times.
  On each visit assignment: update the count for one cluster,
  then find its new rank with one linear scan.

  Cost: O(K) per visit update (find insertion point and shift).
  Eliminates the need for a sort at output time entirely.
  Total cost: O(N * K) where N = number of visits.

This is FASTER than the sort-at-output approach when:
  N * K_update < K * K_sort
  where K_update ≈ K (linear scan) and K_sort ≈ K (bubble sort)
  → Always approximately the same cost. Prefer whichever is simpler.

Production choice: sort at output time (less code complexity,
  sort is called only when outputting results to the app layer,
  not on every visit update).
```

---

## 11. Connection to Production Code

```
sns_odp_bgf_clustering_algo.c — sort_counts() function:

  /* Sort clusters by visit count, descending.
   * Also reorder all companion data arrays. */
  static void sort_counts(bgf_algo_state_t *state) {
      int   idx[BGF_MAX_CLUSTERS];
      float cnt[BGF_MAX_CLUSTERS];
      int   n = state->n_clusters;
      int   i, j;

      /* Initialise index array */
      for (i = 0; i < n; i++) {
          idx[i] = i;
          cnt[i] = (float)state->clusters[i].visit_count;
      }

      /* Bubble sort (descending) with companion idx array */
      for (i = 0; i < n - 1; i++) {
          for (j = 0; j < n - 1 - i; j++) {
              if (cnt[j] < cnt[j + 1]) {
                  float tmp_f = cnt[j]; cnt[j] = cnt[j+1]; cnt[j+1] = tmp_f;
                  int   tmp_i = idx[j]; idx[j] = idx[j+1]; idx[j+1] = tmp_i;
              }
          }
      }

      /* Reorder output API using idx permutation */
      for (i = 0; i < n; i++) {
          state->output_api[i] = state->clusters[idx[i]];
      }
  }

  Note: The sort operates on a COPY of the counts (cnt[]) and a fresh
  idx[] array. The original state->clusters[] array is NOT sorted in place.
  Instead, a fresh output_api[] is filled using the idx permutation.

  This preserves the internal cluster indexing (important because
  on-going visit assignments use cluster indices that must not change).

  Call site in the main algorithm loop:
    bgf_update_visit(state, wifi_scan);   // update one cluster
    sort_counts(state);                    // rerank output
    bgf_emit_output(state);               // send to app layer
```
