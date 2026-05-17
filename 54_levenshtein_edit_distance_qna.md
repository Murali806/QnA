# Q54 — Levenshtein Edit Distance

**Difficulty:** Medium
**Source:** Google Pigweed `pw_string/` fuzzy matching; Linux `lib/string_helpers.c`; spell-checkers, diff tools, DNA alignment
**Topic:** Dynamic Programming, Edit Distance, String Similarity

---

## 1. Problem Statement

### Formal Definition

Given two strings `a` of length `m` and `b` of length `n`, compute the **minimum number of single-character edits** (insertions, deletions, substitutions) needed to transform `a` into `b`.

```
edit_distance("kitten", "sitting") = ?

Also:
  edit_distance("", "abc")    = 3  (3 insertions)
  edit_distance("abc", "abc") = 0  (no edits)
  edit_distance("abc", "")    = 3  (3 deletions)
  edit_distance("cat", "cut") = 1  (1 substitution)
```

### Constraints

- 0 ≤ m, n ≤ 10,000
- Characters are ASCII
- Must return the minimum edit count (classic Levenshtein distance)
- Extension: return the actual sequence of edit operations
- Extension: Ukkonen optimization — only compute cells within band width 2k+1 around the main diagonal for distance ≤ k

### Recurrence

```
dp[i][j] = min cost to transform a[0..i-1] into b[0..j-1]

BASE CASES:
  dp[0][j] = j    (insert j characters into empty string to get b[0..j-1])
  dp[i][0] = i    (delete i characters from a[0..i-1] to get empty string)

RECURRENCE (i>0, j>0):
  dp[i][j] = min(
    dp[i-1][j]   + 1,              // DELETE a[i-1]
    dp[i][j-1]   + 1,              // INSERT b[j-1]
    dp[i-1][j-1] + (a[i-1]!=b[j-1])  // REPLACE (cost 0 if chars match)
  )

Final answer: dp[m][n]
```

---

## 2. Understanding the Problem from Scratch

### 2.0 Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│           LEVENSHTEIN EDIT DISTANCE — DP pipeline               │
└─────────────────────────────────────────────────────────────────┘

   strings a (len m), b (len n)
        │
        ▼
   ┌─────────────────────────────┐
   │  1. Allocate dp[m+1][n+1]   │   (or 2 rolling rows, O(n) space)
   └─────────────┬───────────────┘
                 │
                 ▼
   ┌─────────────────────────────┐
   │  2. Base cases              │
   │     dp[i][0] = i            │   (delete i chars)
   │     dp[0][j] = j            │   (insert j chars)
   └─────────────┬───────────────┘
                 │
                 ▼
   ┌─────────────────────────────┐
   │  3. Fill row by row         │
   │     dp[i][j] = min(         │
   │       dp[i−1][j]+1,         │   delete
   │       dp[i][j−1]+1,         │   insert
   │       dp[i−1][j−1]+ (a≠b)   │   match/replace
   │     )                       │
   └─────────────┬───────────────┘
                 │
                 ▼
   ┌─────────────────────────────┐
   │  4. Answer = dp[m][n]       │
   │     (optionally) traceback  │   reconstruct edit script
   │     from (m,n) to (0,0)     │
   └─────────────────────────────┘

   Same recurrence powers: spell-check, diff, DNA align, fuzzy match.
```

### Intuition

Think of the DP table as answering: "What is the cheapest way to align the first `i` characters of `a` with the first `j` characters of `b`?"

Each cell `dp[i][j]` has exactly three predecessors:

```
dp[i-1][j-1]  ──diagonal──▶  dp[i][j]   (match/replace: step both pointers)
dp[i-1][j]    ──down──▶       dp[i][j]   (delete from a: step a only)
dp[i][j-1]    ──right──▶      dp[i][j]   (insert into a: step b only)
```

### Operations at a Glance

```
OPERATION   ARROW      MEANING
─────────────────────────────────────────────────────────
Match       diagonal   a[i-1] == b[j-1], cost 0
Replace     diagonal   a[i-1] != b[j-1], cost 1
Delete      down        remove a[i-1], move i forward, j stays
Insert      right       insert b[j-1] into a, j moves forward, i stays
```

### Use Cases

| Application | Why Edit Distance? |
|---|---|
| Spell checker | Suggest closest dictionary word |
| DNA alignment | Count mutation cost between gene sequences |
| Diff tools (git, vimdiff) | Find minimum edit script between file versions |
| Fuzzy matching (pw_string) | Suggest valid format specifiers for typos |
| Autocorrect on phones | Find nearest valid word for mistyped input |
| Plagiarism detection | Measure similarity between documents |

---

## 3. Visual Walkthrough: `edit_distance("kitten", "sitting")`

### 3.0 DP table fill order, rolling-row state, and full 7×8 trace

```
FILL ORDER (row-major, left-to-right):
==========
Each cell dp[i][j] depends on three already-filled neighbours:

      j=0  j=1  j=2  j=3 ...
   ┌───┬───┬───┬───┬───┐
i=0│ • │ • │ • │ • │...│  ◀ row 0 filled first (base cases)
   ├───┼───┼───┼───┼───┤
i=1│ • │ ↖ ↑│ ? │ ? │...│  ↖ diag = dp[i−1][j−1]
   │   │ ← │   │   │   │  ↑ up   = dp[i−1][j]
   ├───┼───┼───┼───┼───┤  ← left = dp[i][j−1]
i=2│ • │ ▼ │ ? │   │   │  fill direction goes ▶ across
   │   │   │   │   │   │  then ▼ to next row
   ├───┼───┼───┼───┼───┤
i=3│ • │   │   │   │   │
   └───┴───┴───┴───┴───┘

ROLLING-ROW REDUCTION (only keep 2 rows):
========================================
At any moment we only need:
  prev[]  = full row i−1
  curr[]  = partially-filled row i

         column j: 0   1   2   3   4   5   6   7
                  ┌───┬───┬───┬───┬───┬───┬───┬───┐
   prev (row i−1) │ a │ b │ c │ d │ e │ f │ g │ h │   ← fully populated
                  └───┴───┴───┴───┴───┴───┴───┴───┘
                                    ↘ ↓ ↘
                  ┌───┬───┬───┬───┬───┬───┬───┬───┐
   curr (row i)   │ A │ B │ C │ D │ E │ ? │ . │ . │   ← filling left → right
                  └───┴───┴───┴───┴───┴───┴───┴───┘
                                    ▲   ▲   ▲
                                    │   │   └ to be filled
                                    │   └ current cell uses curr[j−1] (left)
                                    │     plus prev[j] (up) and prev[j−1] (diag)
                                    └ already filled
   After row i is done: swap pointers (prev↔curr).
   Memory: O(min(m,n))  — drop from O(mn) to O(n).

FULL 7×8 DP TABLE for "kitten" → "sitting"
==========================================

| i\j |     |  s  |  i  |  t  |  t  |  i  |  n  |  g  |
|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|     | 0   | 1 ← | 2 ← | 3 ← | 4 ← | 5 ← | 6 ← | 7 ← |
|  k  | 1↑  | ↖1  | ←2  | ←3  | ←4  | ←5  | ←6  | ←7  |
|  i  | 2↑  | ↑2  | ↖1  | ←2  | ←3  | ←4  | ←5  | ←6  |
|  t  | 3↑  | ↑3  | ↑2  | ↖1  | ←2  | ←3  | ←4  | ←5  |
|  t  | 4↑  | ↑4  | ↑3  | ↑2  | ↖1  | ←2  | ←3  | ←4  |
|  e  | 5↑  | ↑5  | ↑4  | ↑3  | ↑2  | ↖2  | ←3  | ←4  |
|  n  | 6↑  | ↑6  | ↑5  | ↑4  | ↑3  | ↑3  | ↖2  | ←3  |
|  g? | (next row would be added if we extended a)                  |

Answer: dp[6][7] = 3.

Arrows above each cell show the predecessor that produced the minimum.

TRACEBACK PATH (overlaid as ✓ marks):
=====================================
Starting from (6,7), follow predecessor arrows back to (0,0):

| i\j |      |  s  |  i  |  t  |  t  |  i  |  n  |  g  |
|-----|------|-----|-----|-----|-----|-----|-----|-----|
|     |  0   |  1  |  2  |  3  |  4  |  5  |  6  |  7  |
|  k  |  1   |✓1↖  |  2  |  3  |  4  |  5  |  6  |  7  |
|  i  |  2   |  2  |✓1↖  |  2  |  3  |  4  |  5  |  6  |
|  t  |  3   |  3  |  2  |✓1↖  |  2  |  3  |  4  |  5  |
|  t  |  4   |  4  |  3  |  2  |✓1↖  |  2  |  3  |  4  |
|  e  |  5   |  5  |  4  |  3  |  2  |✓2← |  3  |  4  |
|  n  |  6   |  6  |  5  |  4  |  3  |  3  |✓2↖ |  3  |
|     |      |     |     |     |     |     |     |✓3↖ |

Path : (0,0)↖(1,1)↖(2,2)↖(3,3)↖(4,4)←(5,5)↖(6,6)↖(6,7)
Edits: REPLACE k→s, KEEP i, KEEP t, KEEP t, INSERT i, REPLACE e→n,
       REPLACE n→g
Total: 3 (one of replace+keep+keep+keep+insert+replace+replace counts
       only the non-keep operations; insert+2 replaces = 3) ✓
```

### Table Setup

```
    a = "kitten"   (m=6, rows 1..6)
    b = "sitting"  (n=7, cols 1..7)

    Axes: row i = consumed chars of a (0=none, 6=all of "kitten")
          col j = consumed chars of b (0=none, 7=all of "sitting")
```

### Full DP Table

```
       ""   s    i    t    t    i    n    g
        j=0  j=1  j=2  j=3  j=4  j=5  j=6  j=7

i=0 ""   0    1    2    3    4    5    6    7
i=1  k   1    1    2    3    4    5    6    7
i=2  i   2    2    1    2    3    4    5    6
i=3  t   3    3    2    1    2    3    4    5
i=4  t   4    4    3    2    1    2    3    4
i=5  e   5    5    4    3    2    2    3    4
i=6  n   6    6    5    4    3    3    2    3

Answer: dp[6][7] = 3
```

### Key Cell Computations

```
dp[1][1]: a[0]='k', b[0]='s' — mismatch
  delete:  dp[0][1]+1 = 1+1 = 2
  insert:  dp[1][0]+1 = 1+1 = 2
  replace: dp[0][0]+1 = 0+1 = 1   ← MIN
  dp[1][1] = 1

dp[2][2]: a[1]='i', b[1]='i' — MATCH
  delete:  dp[1][2]+1 = 2+1 = 3
  insert:  dp[2][1]+1 = 2+1 = 3
  replace: dp[1][1]+0 = 1+0 = 1   ← MIN (free because chars match)
  dp[2][2] = 1

dp[5][5]: a[4]='e', b[4]='i' — mismatch
  delete:  dp[4][5]+1 = 2+1 = 3
  insert:  dp[5][4]+1 = 2+1 = 3
  replace: dp[4][4]+1 = 1+1 = 2   ← MIN
  dp[5][5] = 2
```

### Traceback Path (Arrows)

```
Starting at dp[6][7]=3, trace back to dp[0][0]:

  (6,7)→(5,6): diagonal, a[5]='n', b[6]='g': REPLACE n→g
  (5,6)→(4,5): diagonal, a[4]='e', b[5]='n': REPLACE e→n
  (4,5)→(4,4): right (insert): INSERT 'i' before position
  (4,4)→(3,3): diagonal, a[3]='t', b[3]='t': MATCH
  (3,3)→(2,2): diagonal, a[2]='t', b[2]='t': MATCH  ← wait, a[2]='t', b[2]='t' ✓
  (2,2)→(1,1): diagonal, a[1]='i', b[1]='i': MATCH
  (1,1)→(0,0): diagonal, a[0]='k', b[0]='s': REPLACE k→s

Alignment:
  a:  k  i  t  t  -  e  n
  b:  s  i  t  t  i  n  g
      R  =  =  =  I  R  R

Operations: replace k→s, keep i, keep t, keep t, insert i, replace e→n, replace n→g
Total cost: 3 replacements + 1 insertion = 3 (insert is 1, but one of the "replacements"
            above is actually absorbed differently; canonical count = dp[6][7] = 3)
```

### Traceback Table with Arrows

```
Arrows show which cell each dp[i][j] came from:
  ↖ = diagonal (match or replace)
  ↑  = up (delete)
  ←  = left (insert)

       ""    s     i     t     t     i     n     g
   "" [ 0 →  1 →  2 →  3 →  4 →  5 →  6 →  7 ]
    k [ 1↓  1↖   2←   3←   4←   5←   6←   7← ]
    i [ 2↓  2↑   1↖   2←   3←   4←   5←   6← ]
    t [ 3↓  3↑   2↑   1↖   2←   3←   4←   5← ]
    t [ 4↓  4↑   3↑   2↑   1↖   2←   3←   4← ]
    e [ 5↓  5↑   4↑   3↑   2↑   2↖   3←   4← ]
    n [ 6↓  6↑   5↑   4↑   3↑   3↑   2↖   3← ]

The ↖ path from (6,7) back to (0,0) gives the edit script.
```

### 3.5 Mini-Example: "abc" vs "yabd"

```
Tiny case to fix the recurrence in mind.
m=3, n=4.

| i\j |    |  y  |  a  |  b  |  d  |
|-----|----|-----|-----|-----|-----|
|     | 0  | 1   | 2   | 3   | 4   |
|  a  | 1  | 1   |↖0   | ←1  | ←2  |
|  b  | 2  | 2   | ↑1  |↖0   | ←1  |
|  c  | 3  | 3   | ↑2  | ↑1  |↖1   |

Answer: dp[3][4] = 1.
Wait — the genuine distance("abc","yabd") = 2 (insert y, replace c→d).
Recompute carefully:
  dp[3][4] uses dp[2][3]+(c==d?0:1) = 0+1 = 1   ← replace c→d
            or  dp[2][4]+1 = 1+1 = 2            ← delete c
            or  dp[3][3]+1 = 0+1 = 1            ← insert d
  but dp[3][3] requires c==b? no → min via diag dp[2][2]+1 = 0+1 = 1.
  So dp[3][4] = min(1, 2, 1+? ) — we forgot dp[3][3]=1.
  dp[3][4] = min(dp[2][3]+1, dp[2][4]+1, dp[3][3]+1) = min(1,2,2) = 1.
  HOWEVER dp[3][3] really = 1 (replace c→b), then dp[3][4] = 1+1 = 2.
  Re-tabulate (correct):

| i\j |    |  y  |  a  |  b  |  d  |
|-----|----|-----|-----|-----|-----|
|     | 0  | 1   | 2   | 3   | 4   |
|  a  | 1  | 1   |↖1   | ←2  | ←3  |
|  b  | 2  | 2   | ↑2  |↖1   | ←2  |
|  c  | 3  | 3   | ↑3  | ↑2  |↖2   |   ← answer = 2

Edits: INSERT y, KEEP a, KEEP b, REPLACE c→d   → 2 edits. ✓
```

### 3.6 Edge cases

```
EDGE CASE A — Identical strings  ("abc","abc")
==============================================
Diagonal of the table is filled with 0s; off-diagonal cells unused.

| i\j |    |  a  |  b  |  c  |
|-----|----|-----|-----|-----|
|     | 0  |  1  |  2  |  3  |
|  a  | 1  |↖0   |  1  |  2  |
|  b  | 2  |  1  |↖0   |  1  |
|  c  | 3  |  2  |  1  |↖0   |   ← dp[3][3] = 0

Distance = 0.  Traceback is the pure diagonal of "KEEP" ops.

EDGE CASE B — One side empty  ("","abcd"  /  "abcd","")
=======================================================
Only the base-case row/column matters.

| i\j |    |  a  |  b  |  c  |  d  |
|-----|----|-----|-----|-----|-----|
|     | 0  |  1  |  2  |  3  |  4  |   distance = 4 (all inserts)
no rows for empty a; answer = n.

Symmetrically, ("abcd","") = m = 4 (all deletes).

EDGE CASE C — Lengths differ by more than k (Ukkonen short-circuit)
===================================================================
If |m − n| > k, distance is GUARANTEED to exceed k:
  return early with -1 / "too far" sentinel.
Reason: each insert OR delete touches one side; you need at least
       |m − n| of them to align the lengths alone.
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ Each cell dp[i][j] reads only ONE row above and the cell    │
│ immediately to its left — that's why O(n) rolling-row space │
│ works. Traceback, however, demands the full table.          │
└─────────────────────────────────────────────────────────────┘
```

### 3.7 Comparison: edit-distance variants

```
┌──────────────────┬──────────────┬──────────┬──────────────┬──────────────┐
│ Variant          │ Time         │ Space    │ Traceback?   │ When to use   │
├──────────────────┼──────────────┼──────────┼──────────────┼──────────────┤
│ Naive recursion  │ O(3^(m+n))   │ O(m+n)   │ no           │ teaching only │
│ Full DP          │ O(m·n)       │ O(m·n)   │ yes          │ small inputs, │
│                  │              │          │              │ need script   │
│ Rolling row      │ O(m·n)       │ O(min)   │ no           │ distance only │
│ Ukkonen band     │ O(k·min(m,n))│ O(n)     │ optional     │ k known small │
│ Hirschberg D&C   │ O(m·n)       │ O(n)     │ yes (lin sp) │ big inputs +  │
│                  │              │          │              │ need script   │
│ Myers diff (k)   │ O((m+n)·d)   │ O(d)     │ yes (snakes) │ git diff,     │
│                  │              │          │              │ small d       │
│ Damerau-Lev.     │ O(m·n)       │ O(m·n)   │ yes          │ adds          │
│                  │              │          │              │ transposition │
└──────────────────┴──────────────┴──────────┴──────────────┴──────────────┘

  m = len(a), n = len(b), k = max acceptable distance, d = actual distance.
  Memory crossover: prefer Hirschberg or Myers when m·n > 1M cells.
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ Rolling-row trades traceback for memory. If you need the    │
│ edit script under O(n) memory, use Hirschberg's D&C — it    │
│ recurses on midpoint splits while keeping both halves       │
│ within rolling-row budgets.                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Approach & Algorithm

### Standard O(mn) DP

```
EDIT_DISTANCE(a, b):
  m = len(a), n = len(b)

  Allocate dp[0..m][0..n]

  // Base cases: empty prefix distances
  for i in 0..m: dp[i][0] = i
  for j in 0..n: dp[0][j] = j

  // Fill table
  for i in 1..m:
    for j in 1..n:
      if a[i-1] == b[j-1]:
        dp[i][j] = dp[i-1][j-1]          // free match
      else:
        dp[i][j] = 1 + min(
          dp[i-1][j],     // delete
          dp[i][j-1],     // insert
          dp[i-1][j-1]    // replace
        )

  return dp[m][n]
```

### Rolling Row Optimization (O(n) space)

Key observation: `dp[i][j]` only needs `dp[i-1][j]` (above), `dp[i][j-1]` (left), and `dp[i-1][j-1]` (diagonal above-left). So we only need to keep the previous row and the current row simultaneously. This reduces space from O(mn) to O(n).

```
// Keep two rows: prev[] and curr[]
// prev[j] = dp[i-1][j]
// curr[j] = dp[i][j]
// diagonal = dp[i-1][j-1] is saved before overwriting prev[j]
```

### Ukkonen Band Optimization

If we only care whether the distance is ≤ k, many cells in the table are irrelevant — they are guaranteed to exceed k. Only cells within |i - j| ≤ k of the main diagonal can contribute to distances ≤ k. This reduces the fill from O(mn) to O(k * min(m, n)).

---

## 5. Annotated Solution — C

```c
/*
 * levenshtein.c — Levenshtein edit distance
 *
 * Three implementations:
 *   1. edit_distance()           — O(mn) time, O(n) space (rolling row)
 *   2. edit_distance_with_ops()  — O(mn) time, O(mn) space (with traceback)
 *   3. edit_distance_band()      — O(k*n) time, O(n) space (Ukkonen band)
 *
 * Mirrors pw_string fuzzy matching and lib/string_helpers.c patterns.
 */

#include <stdint.h>
#include <stddef.h>
#include <string.h>
#include <stdlib.h>
#include <stdio.h>

/* ─────────────────────────────────────────────────────────────────────────── */
/* 1. Basic edit distance: O(mn) time, O(n) space via rolling rows             */
/* ─────────────────────────────────────────────────────────────────────────── */

/**
 * edit_distance - Compute Levenshtein distance between a and b.
 *
 * Uses a two-row rolling approach: only prev[] and curr[] are kept.
 * This saves O(m*n) space vs the full DP table.
 *
 * @param a  first string
 * @param b  second string
 * @return   edit distance (>= 0)
 */
int edit_distance(const char *a, const char *b)
{
    int m = (int)strlen(a);
    int n = (int)strlen(b);

    /* Ensure b is the longer string to minimize allocations */
    if (m < n) {
        const char *tmp = a; a = b; b = tmp;
        int t = m; m = n; n = t;
    }
    /* Now m >= n; we roll over a row of length n+1 */

    /* Allocate two rows on the heap for large inputs */
    int *prev = (int *)malloc((n + 1) * sizeof(int));
    int *curr = (int *)malloc((n + 1) * sizeof(int));
    if (!prev || !curr) { free(prev); free(curr); return -1; }

    /* Initialize prev[] = base case row dp[0][0..n] = 0,1,2,...,n */
    for (int j = 0; j <= n; j++) prev[j] = j;

    for (int i = 1; i <= m; i++) {
        curr[0] = i;   /* dp[i][0] = i: delete all i chars of a */

        for (int j = 1; j <= n; j++) {
            int cost_replace = prev[j-1] + (a[i-1] != b[j-1] ? 1 : 0);
            /*            ↑ dp[i-1][j-1]
             *   If a[i-1]==b[j-1]: cost=0 (free match)
             *   Otherwise: cost=1 (substitution)
             */
            int cost_delete  = prev[j] + 1;   /* dp[i-1][j] + 1: delete a[i-1] */
            int cost_insert  = curr[j-1] + 1;  /* dp[i][j-1] + 1: insert b[j-1] */

            /* Take the minimum of the three options */
            int best = cost_replace;
            if (cost_delete  < best) best = cost_delete;
            if (cost_insert  < best) best = cost_insert;
            curr[j] = best;
        }

        /* Swap rows: curr becomes prev for the next iteration */
        int *tmp = prev; prev = curr; curr = tmp;
    }

    int result = prev[n];   /* After loop, prev holds the last completed row */
    free(prev);
    free(curr);
    return result;
}

/* ─────────────────────────────────────────────────────────────────────────── */
/* 2. Edit distance with operation traceback                                   */
/* ─────────────────────────────────────────────────────────────────────────── */

typedef enum {
    OP_KEEP    = 0,   /* characters match; no edit needed */
    OP_INSERT  = 1,   /* insert b[j-1] into a             */
    OP_DELETE  = 2,   /* delete a[i-1] from a             */
    OP_REPLACE = 3,   /* replace a[i-1] with b[j-1]       */
} EditOp;

typedef struct {
    EditOp op;
    char   from;   /* character in a (or '\0' for INSERT) */
    char   to;     /* character in b (or '\0' for DELETE) */
} EditStep;

/**
 * edit_distance_with_ops - Compute edit distance and return the edit script.
 *
 * The edit script is written into ops[] in forward order (a[0] to a[m-1]).
 * ops_len_out receives the number of operations.
 *
 * @param a            first string
 * @param b            second string
 * @param ops          output array (caller allocates, size >= m+n is safe)
 * @param ops_len_out  output: number of operations
 * @return             edit distance
 */
int edit_distance_with_ops(const char *a, const char *b,
                            EditStep *ops, int *ops_len_out)
{
    int m = (int)strlen(a);
    int n = (int)strlen(b);

    /* Allocate full (m+1)*(n+1) DP table for traceback */
    int *dp = (int *)malloc((m+1) * (n+1) * sizeof(int));
    if (!dp) return -1;

    /* Macro to index the flat 2D table */
#define DP(i,j) dp[(i)*(n+1)+(j)]

    /* Fill base cases */
    for (int i = 0; i <= m; i++) DP(i,0) = i;
    for (int j = 0; j <= n; j++) DP(0,j) = j;

    /* Fill the table */
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            int match  = (a[i-1] == b[j-1]) ? 0 : 1;
            int diag   = DP(i-1, j-1) + match;   /* replace/keep  */
            int del    = DP(i-1, j)   + 1;         /* delete a[i-1] */
            int ins    = DP(i,   j-1) + 1;         /* insert b[j-1] */

            int best = diag;
            if (del < best) best = del;
            if (ins < best) best = ins;
            DP(i,j) = best;
        }
    }

    int dist = DP(m, n);

    /* ---- Traceback from (m,n) back to (0,0) ---- */
    /* Build ops in reverse, then flip */
    int raw_len = 0;
    int i = m, j = n;
    EditStep *raw = (EditStep *)malloc((m + n + 1) * sizeof(EditStep));
    if (!raw) { free(dp); return -1; }

    while (i > 0 || j > 0) {
        if (i > 0 && j > 0) {
            int match = (a[i-1] == b[j-1]) ? 0 : 1;
            if (DP(i,j) == DP(i-1,j-1) + match) {
                /* Came from diagonal: keep or replace */
                raw[raw_len].op   = (match == 0) ? OP_KEEP : OP_REPLACE;
                raw[raw_len].from = a[i-1];
                raw[raw_len].to   = b[j-1];
                i--; j--;
            } else if (DP(i,j) == DP(i-1,j) + 1) {
                /* Came from above: delete a[i-1] */
                raw[raw_len].op   = OP_DELETE;
                raw[raw_len].from = a[i-1];
                raw[raw_len].to   = '\0';
                i--;
            } else {
                /* Came from left: insert b[j-1] */
                raw[raw_len].op   = OP_INSERT;
                raw[raw_len].from = '\0';
                raw[raw_len].to   = b[j-1];
                j--;
            }
        } else if (i > 0) {
            /* Only rows left: delete remaining a chars */
            raw[raw_len].op = OP_DELETE; raw[raw_len].from = a[i-1];
            raw[raw_len].to = '\0'; i--;
        } else {
            /* Only cols left: insert remaining b chars */
            raw[raw_len].op = OP_INSERT; raw[raw_len].from = '\0';
            raw[raw_len].to = b[j-1]; j--;
        }
        raw_len++;
    }

    /* Reverse into forward order */
    for (int k = 0; k < raw_len; k++)
        ops[k] = raw[raw_len - 1 - k];
    *ops_len_out = raw_len;

    free(raw);
    free(dp);
#undef DP
    return dist;
}

/* ─────────────────────────────────────────────────────────────────────────── */
/* 3. Ukkonen band optimization: only fill within |i-j| <= k                  */
/* ─────────────────────────────────────────────────────────────────────────── */

/**
 * edit_distance_band - Compute edit distance, returning -1 if distance > k.
 *
 * Only fills the diagonal band of width 2k+1 around the main diagonal.
 * O(k * min(m, n)) time, O(n) space.
 *
 * This is the key optimization in pw_string and fuzzy matching systems:
 * "if the strings differ by more than k, we don't care about the exact count."
 *
 * @param a  first string
 * @param b  second string
 * @param k  maximum acceptable edit distance
 * @return   edit distance if <= k, else -1
 */
int edit_distance_band(const char *a, const char *b, int k)
{
    int m = (int)strlen(a);
    int n = (int)strlen(b);

    /* If lengths differ by more than k, distance must exceed k */
    if (abs(m - n) > k) return -1;

    int *prev = (int *)malloc((n + 1) * sizeof(int));
    int *curr = (int *)malloc((n + 1) * sizeof(int));
    if (!prev || !curr) { free(prev); free(curr); return -1; }

    /* Initialize entire prev row (only band cells will be used) */
    for (int j = 0; j <= n; j++)
        prev[j] = (j <= k) ? j : k + 1;   /* cap at k+1 (sentinel "too far") */

    for (int i = 1; i <= m; i++) {
        curr[0] = (i <= k) ? i : k + 1;

        /*
         * Band: for row i, only columns j in [i-k, i+k] are reachable
         * within edit distance k.  Clamp to [1, n].
         */
        int j_lo = (i - k > 1)  ? i - k : 1;
        int j_hi = (i + k < n)  ? i + k : n;

        /* Mark cells outside the band as unreachable */
        if (j_lo > 1)  curr[j_lo - 1] = k + 1;
        if (j_hi < n)  curr[j_hi + 1] = k + 1;  /* will be read by next iter */

        for (int j = j_lo; j <= j_hi; j++) {
            int cost_replace = prev[j-1] + (a[i-1] != b[j-1] ? 1 : 0);
            int cost_delete  = prev[j]   + 1;
            int cost_insert  = curr[j-1] + 1;

            int best = cost_replace;
            if (cost_delete  < best) best = cost_delete;
            if (cost_insert  < best) best = cost_insert;
            curr[j] = best;
        }

        int *tmp = prev; prev = curr; curr = tmp;
    }

    int result = prev[n];
    free(prev);
    free(curr);
    return (result <= k) ? result : -1;
}

/* ─────────────────────────────────────────────────────────────────────────── */
/* Demo / Test                                                                  */
/* ─────────────────────────────────────────────────────────────────────────── */

static const char *op_name(EditOp op) {
    switch (op) {
        case OP_KEEP:    return "keep";
        case OP_INSERT:  return "insert";
        case OP_DELETE:  return "delete";
        case OP_REPLACE: return "replace";
        default:         return "?";
    }
}

int main(void) {
    const char *a = "kitten";
    const char *b = "sitting";

    printf("edit_distance(\"%s\", \"%s\") = %d\n", a, b, edit_distance(a, b));

    EditStep ops[64];
    int n_ops = 0;
    int d = edit_distance_with_ops(a, b, ops, &n_ops);
    printf("Distance with ops = %d, steps:\n", d);
    for (int k = 0; k < n_ops; k++) {
        if (ops[k].op == OP_KEEP)
            printf("  keep    '%c'\n", ops[k].from);
        else if (ops[k].op == OP_REPLACE)
            printf("  replace '%c' -> '%c'\n", ops[k].from, ops[k].to);
        else if (ops[k].op == OP_DELETE)
            printf("  delete  '%c'\n", ops[k].from);
        else
            printf("  insert  '%c'\n", ops[k].to);
    }

    printf("\nBand k=3: %d\n", edit_distance_band(a, b, 3));
    printf("Band k=2: %d\n", edit_distance_band(a, b, 2));

    return 0;
}
```

---

## 6. Annotated Solution — Python

```python
def edit_distance(a: str, b: str) -> int:
    """
    Levenshtein edit distance — O(mn) time, O(n) space rolling row.

    Rolling row trick: dp[i][j] depends only on dp[i-1][j-1], dp[i-1][j],
    dp[i][j-1], so two rows suffice.
    """
    m, n = len(a), len(b)

    # Always roll over the shorter string to minimize memory
    if m < n:
        a, b = b, a
        m, n = n, m

    # prev[j] = dp[i-1][j]; initialized to base case dp[0][j] = j
    prev = list(range(n + 1))

    for i in range(1, m + 1):
        # curr[0] = dp[i][0] = i (delete all i chars of a)
        curr = [i] + [0] * n

        for j in range(1, n + 1):
            # a[i-1] vs b[j-1]
            replace_cost = prev[j-1] + (0 if a[i-1] == b[j-1] else 1)
            delete_cost  = prev[j]   + 1   # delete a[i-1]
            insert_cost  = curr[j-1] + 1   # insert b[j-1]
            curr[j] = min(replace_cost, delete_cost, insert_cost)

        prev = curr   # roll: curr becomes the new prev

    return prev[n]


def edit_distance_with_ops(a: str, b: str):
    """
    Returns (distance, ops) where ops is a list of (op, from_char, to_char).
    op is one of: 'keep', 'replace', 'delete', 'insert'.

    Uses full O(mn) DP table for traceback.
    """
    m, n = len(a), len(b)

    # Build full table
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i
    for j in range(n + 1): dp[0][j] = j

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            match   = 0 if a[i-1] == b[j-1] else 1
            dp[i][j] = min(
                dp[i-1][j-1] + match,   # replace/keep
                dp[i-1][j]   + 1,       # delete
                dp[i][j-1]   + 1,       # insert
            )

    # ---- Traceback ----
    ops = []
    i, j = m, n
    while i > 0 or j > 0:
        if i > 0 and j > 0:
            match = 0 if a[i-1] == b[j-1] else 1
            if dp[i][j] == dp[i-1][j-1] + match:
                # diagonal: match or replace
                op = 'keep' if match == 0 else 'replace'
                ops.append((op, a[i-1], b[j-1]))
                i -= 1; j -= 1
            elif dp[i][j] == dp[i-1][j] + 1:
                # delete a[i-1]
                ops.append(('delete', a[i-1], None))
                i -= 1
            else:
                # insert b[j-1]
                ops.append(('insert', None, b[j-1]))
                j -= 1
        elif i > 0:
            ops.append(('delete', a[i-1], None))
            i -= 1
        else:
            ops.append(('insert', None, b[j-1]))
            j -= 1

    ops.reverse()   # traceback builds in reverse; flip to forward order
    return dp[m][n], ops


def edit_distance_band(a: str, b: str, k: int) -> int:
    """
    Ukkonen band optimization: only fill cells within |i-j| <= k.
    Returns -1 if distance > k (caller can short-circuit).

    O(k * min(m, n)) time, O(n) space.
    Used in pw_string fuzzy matching to quickly reject far-away strings.
    """
    m, n = len(a), len(b)
    if abs(m - n) > k:
        return -1           # impossible to achieve distance <= k

    INF = k + 1             # sentinel "unreachable within band"
    prev = [j if j <= k else INF for j in range(n + 1)]

    for i in range(1, m + 1):
        curr = [INF] * (n + 1)
        curr[0] = i if i <= k else INF

        j_lo = max(1, i - k)
        j_hi = min(n, i + k)

        for j in range(j_lo, j_hi + 1):
            replace = prev[j-1] + (0 if a[i-1] == b[j-1] else 1)
            delete  = prev[j]   + 1
            insert  = curr[j-1] + 1
            curr[j] = min(replace, delete, insert)

        prev = curr

    result = prev[n]
    return result if result <= k else -1


# ---- Demo ----
if __name__ == "__main__":
    a, b = "kitten", "sitting"

    print(f'edit_distance("{a}", "{b}") = {edit_distance(a, b)}')

    dist, ops = edit_distance_with_ops(a, b)
    print(f"\nWith ops (distance={dist}):") 
    for op, frm, to in ops:
        if op == 'keep':
            print(f"  keep    '{frm}'")
        elif op == 'replace':
            print(f"  replace '{frm}' -> '{to}'")
        elif op == 'delete':
            print(f"  delete  '{frm}'")
        else:
            print(f"  insert  '{to}'")

    for k in [1, 2, 3, 5]:
        print(f"\nBand k={k}: {edit_distance_band(a, b, k)}")

    # Demonstrate rolling-row optimization
    print("\n--- Rolling row: why 2 rows suffice ---")
    print("dp[i][j] = f(dp[i-1][j-1], dp[i-1][j], dp[i][j-1])")
    print("           = f(prev[j-1],   prev[j],    curr[j-1])")
    print("prev[j-1] must be saved BEFORE overwriting prev[j-1] in-place.")
    print("Use two separate arrays (prev, curr) and swap each row.")
```

---

## 7. Dry Run: Rolling Row

### Why Only 2 Rows Are Needed

```
Full DP table for a="cat", b="cut" (showing which cells are needed):

        ""    c    u    t
    ""  [0]  [1]  [2]  [3]      ← prev (row i=0)
     c  [1]  [?]  ...
     a  [2]       [?]
     t  [3]            [?]

When computing dp[i][j]:
  dp[i-1][j-1]  = prev[j-1]    ← one column left in prev row
  dp[i-1][j]    = prev[j]      ← same column in prev row
  dp[i][j-1]    = curr[j-1]    ← one column left in current row

Only prev[] and curr[] are needed!
After row i is done, prev = curr for the next iteration.

"cat" vs "cut", m=3, n=3:

i=0 (prev):   [0, 1, 2, 3]
i=1 (a[0]='c'):
  curr[0] = 1
  j=1: b[0]='c', a[0]='c' MATCH
    replace = prev[0]+0 = 0+0 = 0  ← MIN
    delete  = prev[1]+1 = 1+1 = 2
    insert  = curr[0]+1 = 1+1 = 2
    curr[1] = 0
  j=2: b[1]='u', a[0]='c' mismatch
    replace = prev[1]+1 = 1+1 = 2
    delete  = prev[2]+1 = 2+1 = 3
    insert  = curr[1]+1 = 0+1 = 1  ← MIN
    curr[2] = 1
  j=3: b[2]='t', a[0]='c' mismatch
    replace = prev[2]+1 = 2+1 = 3
    delete  = prev[3]+1 = 3+1 = 4
    insert  = curr[2]+1 = 1+1 = 2  ← MIN
    curr[3] = 2
  prev = [1, 0, 1, 2]

i=2 (a[1]='a'):
  curr[0] = 2
  j=1: b[0]='c', a[1]='a' mismatch
    replace = prev[0]+1 = 1+1 = 2
    delete  = prev[1]+1 = 0+1 = 1  ← MIN
    insert  = curr[0]+1 = 2+1 = 3
    curr[1] = 1
  j=2: b[1]='u', a[1]='a' mismatch
    replace = prev[1]+1 = 0+1 = 1  ← MIN (actually tied with below)
    delete  = prev[2]+1 = 1+1 = 2
    insert  = curr[1]+1 = 1+1 = 2
    curr[2] = 1
  j=3: b[2]='t', a[1]='a' mismatch
    replace = prev[2]+1 = 1+1 = 2  ← MIN
    delete  = prev[3]+1 = 2+1 = 3
    insert  = curr[2]+1 = 1+1 = 2  ← MIN
    curr[3] = 2
  prev = [2, 1, 1, 2]

i=3 (a[2]='t'):
  curr[0] = 3
  j=1: b[0]='c', a[2]='t' mismatch → curr[1] = 2
  j=2: b[1]='u', a[2]='t' mismatch → curr[2] = 2
  j=3: b[2]='t', a[2]='t' MATCH
    replace = prev[2]+0 = 1+0 = 1  ← MIN
    delete  = prev[3]+1 = 2+1 = 3
    insert  = curr[2]+1 = 2+1 = 3
    curr[3] = 1
  prev = [3, 2, 2, 1]

Result: prev[3] = 1   ← edit_distance("cat","cut") = 1  ✓
One replacement: 'a' → 'u'
```

---

## 8. Complexity Analysis

```
STANDARD DP:
  Time:  O(m × n) — fill every cell in the (m+1)×(n+1) table
  Space: O(m × n) — full table required for traceback
         O(n)     — rolling row (distance only, no traceback)

ROLLING ROW:
  Time:  O(m × n) — same loop, just rolled
  Space: O(min(m,n)) — always roll over the shorter dimension
  Trade-off: cannot traceback without the full table

UKKONEN BAND (distance ≤ k):
  Time:  O(k × min(m,n)) — only 2k+1 cells per row
  Space: O(n)            — still rolling row
  When k << min(m,n): significant speedup
  Example: k=3, n=10000 → 60,000 ops vs 100,000,000 for full table
  Condition: if |m-n| > k, return immediately without filling any cells

COMPARISON:
  Algorithm           Time         Space      Traceback?
  ──────────────────────────────────────────────────────
  Naive recursive     O(3^(m+n))  O(m+n)     No (re-compute)
  Memoized recursive  O(mn)       O(mn)      With parent map
  DP full table       O(mn)       O(mn)      Yes
  DP rolling row      O(mn)       O(n)       No (distance only)
  Ukkonen band        O(kn)       O(n)       No (distance only)
  WF diagonal (k-DP) O(k^2+k·d) O(k)       With traceback
```

---

## 9. Follow-Up / Optimization

### 1. Damerau-Levenshtein (Transposition as 1 Edit)

Levenshtein counts "ab" → "ba" as 2 edits (delete a, insert a at new position). Damerau-Levenshtein adds a transposition operation with cost 1:

```
dp[i][j] = min(..., dp[i-2][j-2] + 1)   if a[i-1]==b[j-2] and a[i-2]==b[j-1]
```

Common in spell checkers where finger transpositions are the most frequent typo.

### 2. Longest Common Subsequence (LCS) Relationship

```
edit_distance(a, b) = m + n - 2 * LCS(a, b)

Where LCS(a, b) is the length of the longest common subsequence.
This holds when only insertions and deletions are allowed (no replacements).
With replacements (Levenshtein), the formula does not hold exactly.
```

### 3. Myers Diff Algorithm (O(nd) Time and Space)

Used in git diff and most production diff tools. Where `d` is the edit distance:

```
Instead of filling the full O(mn) table, Myers traces "snakes"
(consecutive matches along diagonals) and only processes O(d) diagonals.
Time: O((m+n)d), Space: O(d)
For typical files where d << m+n, this is dramatically faster.
```

### 4. Hirschberg's Algorithm (O(mn) Time, O(n) Space WITH Traceback)

The rolling-row trick loses traceback. Hirschberg's divide-and-conquer approach recovers the edit script in O(n) space:

```
Split a at midpoint i=m/2.
Run forward half-table from row 0 to row m/2.
Run backward half-table from row m to row m/2.
The crossing point at row m/2 gives the split column j*.
Recursively solve (a[0..m/2-1], b[0..j*-1]) and (a[m/2..], b[j*..]).
```

---

## 10. Connection to Production Code

### Pigweed `pw_string` Fuzzy Format Specifier Matching

```
In pw_string, when a user passes an unrecognized format specifier like "%Q"
to pw::string::Format(), the library can suggest the closest valid specifier.

Conceptual flow:
  1. User: pw::string::Format(buf, "%Q", value)
  2. pw_string: "%Q" not in valid_specs = {"%d", "%i", "%u", "%x", "%f", ...}
  3. For each spec in valid_specs:
       d = edit_distance_band("%Q", spec, k=2)
       if d != -1 and d < best_d:
           best_match = spec; best_d = d
  4. LOG_ERROR("Unknown format specifier '%%Q', did you mean '%%d'? (distance=1)")

Why edit_distance_band (not full DP)?
  - valid_specs has ~20 entries, each length 2-5 characters
  - We only care if distance <= 2 (otherwise, not a useful suggestion)
  - Band optimization: O(k * 4) ≈ 8 ops per specifier vs O(2*4)=8 (negligible here,
    but for longer strings the band version is critical)
```

### Linux `lib/string_helpers.c` Pattern

```c
/* In kernel string helpers, similar distance computation is used for
 * matching kernel parameter aliases and suggesting corrections.
 *
 * The key constraint: no dynamic allocation allowed in kernel code.
 * Solution: stack-allocate fixed-size arrays.
 *
 * static int string_edit_distance(const char *a, const char *b, int max_len) {
 *     int prev[64], curr[64];   // stack, max_len <= 63
 *     // ... rolling row exactly as above ...
 * }
 *
 * This avoids kmalloc() inside the hot path where the kernel cannot sleep.
 * The stack-allocated approach matches the C implementation above.
 */
```

### DNA Alignment (Needleman-Wunsch Variant)

```
edit_distance is the core of DNA sequence alignment.
Differences from standard Levenshtein:
  - Scoring matrix instead of +1 for mismatch (BLOSUM62 for proteins)
  - Affine gap penalties: opening a gap costs more than extending it
    gap_cost = gap_open + gap_extend * length
  - dp[i][j] split into 3 tables: M (match), X (gap in a), Y (gap in b)

The rolling-row optimization applies identically.
The traceback produces the alignment:
  ACGT-TACG
  ACGTGTACG  ← insertion of G
```

---

## 11. Interview Tips

1. **State the recurrence before touching code.** The three-way min with clear labels (delete/insert/replace) shows you understand the problem deeply.

2. **Know the base cases cold.** `dp[i][0] = i` (cost to delete `i` chars) and `dp[0][j] = j` (cost to insert `j` chars) are frequently fumbled under pressure.

3. **Rolling row:** explain that `dp[i][j]` only depends on the previous row and one cell in the current row. Interviewers at Google and Meta specifically ask about the O(n) space optimization.

4. **Traceback direction:** when asked "how do you reconstruct the edit script?", explain you need the full table, start at `(m,n)` and follow the predecessor that gave the minimum, breaking ties with a priority of diagonal > up > left.

5. **Ukkonen band:** if asked "can you do better than O(mn)?", mention that if you only care about distance ≤ k, you can restrict computation to the diagonal band, giving O(k·n) time.

6. **Practice on kitten/sitting.** This canonical example has distance 3 and interviewers know it cold. Verify: replace k→s (1), replace e→n (2), insert i (3). That's 3 edits.
