# Q30 — Backtracking: Enumerate All Paths Through an HMM State Lattice Above a Probability Threshold

**Difficulty:** Hard
**Source:** Motivated by `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` — state sequence enumeration
**Topic:** Backtracking, DFS with Pruning, Branch and Bound, HMM Lattice Search

---

## 1. Problem Statement

### Formal Definition

Given a Hidden Markov Model lattice with:
- **S** states, **T** time steps
- Transition log-probabilities: log A[s][s']
- Emission log-probabilities: log B[s][t]
- Threshold: θ (log-probability, e.g., -4.0)

Find **all** state sequences [s_0, s_1, ..., s_{T-1}] such that:

```
log P(sequence | observations)
  = log B[s_0][0]
  + sum_{t=1}^{T-1} ( log B[s_t][t] + log A[s_{t-1}][s_t] )
  >= θ
```

### Constraints

- 2 ≤ S ≤ 10
- 1 ≤ T ≤ 20 (small T — exponential growth makes large T infeasible even with pruning)
- All log-probabilities are negative (probabilities < 1)
- θ is a log-probability threshold (negative value, e.g., -4.0 means only sequences with probability ≥ e^{-4} ≈ 0.018 are accepted)
- **Pruning required:** worst case is S^T paths, which is 10^20 for S=10, T=20 — branch-and-bound pruning is essential

### What Are We Computing?

```
BRUTE FORCE: enumerate all S^T paths, evaluate each, keep those above θ
BACKTRACKING: DFS through the trellis, PRUNE branches whose best possible
              completion cannot reach θ

This is a "branch and bound" search over the lattice.
```

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌────────────────────────────────────────────────────────────────┐
│         BACKTRACKING + BRANCH-AND-BOUND OVER HMM LATTICE       │
└────────────────────────────────────────────────────────────────┘

   log A, log B, threshold theta
            │
            ▼
   ┌────────────────────────────────┐
   │  PRECOMPUTE max_remaining[t]   │  O(S*T) one-shot pass
   │   = best possible log-prob     │  admissible upper bound
   │     contribution from t+1..T-1 │  for pruning
   └────────────────────────────────┘
            │
            ▼
   ┌────────────────────────────────┐
   │  DFS(t, path, partial_lp)      │  Recursive backtracking
   │   for s in 0..S-1:             │
   │     extend path with s         │
   │     if partial+max_rem[t]      │
   │        < theta: PRUNE        ✗ │
   │     else: recurse              │
   │   undo extension (backtrack)   │
   └────────────────────────────────┘
            │
            ▼
   At t == T: leaf reached
   if partial_lp >= theta: emit path
            │
            ▼
   Sorted list of (path, log_prob) tuples,
   best path first.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Branch-and-bound prunes a subtree only when an      │
│ ADMISSIBLE upper bound proves no completion can     │
│ reach the threshold. Without admissibility, we      │
│ would discard valid paths -- correctness is lost.   │
└─────────────────────────────────────────────────────┘

### DFS State Tree with Pruning Markers

```
DFS over the S=2, T=3 lattice with theta = -4.0:

                          ROOT
                         /    \
                        /      \
                       /        \
                  [Still]      [Walk]
                  -0.5          -1.8
                  bound         bound
                  -1.71         -3.01
                   ✓             ✓
                  /  \           /  \
                 /    \         /    \
            [S,S]  [S,W]    [W,S]    [W,W]
            -2.71  -3.10    -6.20    -2.21
            bound  bound    bound    bound
            -3.51  -3.90    -7.00    -3.01
              ✓     ✓        ✗       ✓        ◀── [W,S,*] PRUNED ENTIRELY
             / \   / \     ─PRUNE─  / \           subtree (2 leaves) saved
            /   \ /   \             /   \
          [SSS][SSW][SWS][SWW]    [WWS][WWW]
          -3.61 -7.51 -6.21 -5.71 -5.31 -4.81
            ✓    ✗    ✗    ✗      ✗    ✗
          ▲
          └── ONLY VALID PATH (>= -4.0)

SEARCH-ORDER TRAVERSAL (numbered visit sequence):

   1. ROOT
   2. [S]
   3.   [S,S]
   4.     [S,S,S]   <- ✓ VALID (recorded)
   5.     [S,S,W]   <- ✗ leaf below theta
   6.   [S,W]
   7.     [S,W,S]   <- ✗ leaf below theta
   8.     [S,W,W]   <- ✗ leaf below theta
   9. [W]
  10.   [W,S]       <- ✗✗ PRUNE: bound -7.00 < -4.0, skip subtree
                       (saves visits to [W,S,S] and [W,S,W])
  11.   [W,W]
  12.     [W,W,S]   <- ✗ leaf below theta
  13.     [W,W,W]   <- ✗ leaf below theta

Total nodes visited: 12 internal+leaf  vs  14 (full DFS no pruning).
```

### Why Enumerate Instead of Just Find the Best?

The Viterbi algorithm finds the SINGLE best path. But in practice:

```
Activity Recognition Multi-Hypothesis Tracking:
  At any moment, the firmware maintains N candidate activity sequences
  (not just 1) to handle ambiguity.

  Example: user is doing a complex activity (Walking + Phone Pickup)
  The "best" path might be ambiguous between:
    [Walk, Walk, Walk, Reach, Walk]   log P = -2.3
    [Walk, Walk, Reach, Walk, Walk]   log P = -2.7
    [Walk, Reach, Walk, Walk, Walk]   log P = -2.5

  ALL of these are valid hypotheses. The system needs all paths above
  some confidence threshold to make a robust decision.

OTHER USE CASES:
  - Speech recognition: N-best list of transcriptions
  - Biological sequence analysis: all gene candidates above a score
  - Network routing: all paths above reliability threshold
  - DNA sequencing: all alignments above alignment score threshold
```

### The Lattice Structure

```
Each "path" is a sequence of state choices, one per time step:

         t=0        t=1        t=2
State 0: ●────────→ ●────────→ ●
         |\         |\         |\
         | \        | \        | \
         |  \       |  \       |  \
State 1: ●   \────→ ●   \────→ ●   \
         |\   \     |\   \     |\   \
         | \   \    | \   \    | \   \
         |  \   \   |  \   \   |  \   \
State 2: ●   ●   ●  ●   ●   ●  ●   ●   ●  ...

A PATH is one edge-sequence from left to right.
Total paths = S^T (each step, choose one of S states).
The weight of a path = sum of edge log-probabilities + node emission log-probs.
```

---

## 3. The Pruning Strategy: Branch and Bound

### Core Idea

At any partial path of length t+1, compute:

```
partial_log_prob(t) = sum_{i=0}^{t} log B[s_i][i]
                    + sum_{i=1}^{t} log A[s_{i-1}][s_i]

max_remaining(t)    = (T - 1 - t) steps remaining
                    × (best possible log B per step + best possible log A per step)
                    = (T - 1 - t) * (max_{s,j≥t+1} log B[s][j] + max_{s,s'} log A[s][s'])

PRUNING CONDITION:
  If partial_log_prob(t) + max_remaining(t) < θ:
      → Even the BEST possible completion of this path cannot reach θ
      → PRUNE: skip all S^{T-1-t} completions of this branch
```

### Tightening the Bound

The bound above is "globally optimal" max remaining. A tighter bound computes step-by-step:

```
For the remaining steps t+1, t+2, ..., T-1:
  max_possible[j] = max_s log B[s][j] + max_{s,s'} log A[s][s']
                    (or just max_s log B[s][j] for t+1 when transition already counted)

max_remaining_tight(t) = sum_{j=t+1}^{T-1} max_possible[j]
```

Precompute this for all t before starting DFS for O(T) lookup during pruning.

---

## 4. Visual Walkthrough

### Setup: S=2, T=3

```
States: Still=0, Walk=1
Threshold: θ = -4.0

Log-probabilities:
  log A[Still][Still] = log(0.9) = -0.105   (self-loop)
  log A[Still][Walk]  = log(0.1) = -2.303   (cross)
  log A[Walk][Still]  = log(0.1) = -2.303   (cross)
  log A[Walk][Walk]   = log(0.9) = -0.105   (self-loop)

Emissions log B[state][time]:
  t=0:  log B[Still][0] = -0.5   (B=0.607)
        log B[Walk][0]  = -1.8   (B=0.165)
  t=1:  log B[Still][1] = -2.1   (B=0.122)
        log B[Walk][1]  = -0.3   (B=0.741)
  t=2:  log B[Still][2] = -0.8   (B=0.449)
        log B[Walk][2]  = -2.5   (B=0.082)

Max remaining from step j:
  (max possible log B + max log A for one more step)
  max_possible[j] = max(log B[:,j]) + max log A
                  = max(log B[:,j]) + (-0.105)   ← self-loop is best transition

  max_possible[2] = max(-0.8, -2.5) + 0 = -0.8     (no transition needed at final step)
  max_possible[1] = max(-2.1, -0.3) + (-0.105) = -0.405
  max_possible[0] = max(-0.5, -1.8) + 0 = -0.5      (first step: no predecessor transition)

  Precomputed max_remaining[t] = sum_{j=t+1}^{T-1} max_possible[j]
    max_remaining[2] = 0           (nothing left after t=2)
    max_remaining[1] = max_possible[2] = -0.8
    max_remaining[0] = max_possible[1] + max_possible[2] = -0.405 + (-0.8) = -1.205
```

### Complete DFS Tree with Pruning

```
DFS TREE for S=2, T=3, θ=-4.0

Legend:
  ✓ = path complete and above threshold (add to results)
  ✗ = pruned or below threshold
  Numbers below each node: (partial_log_prob, lower_bound = partial + max_remaining)

ROOT (t=-1, partial=0.0)
│
├── [Still] t=0  partial = log B[Still][0] = -0.5
│           lower_bound = -0.5 + max_remaining[0] = -0.5 + (-1.205) = -1.705 > -4.0 → CONTINUE
│   │
│   ├── [Still,Still] t=1  partial = -0.5 + log A[S→S] + log B[Still][1]
│   │                             = -0.5 + (-0.105) + (-2.1) = -2.705
│   │         lower_bound = -2.705 + max_remaining[1] = -2.705 + (-0.8) = -3.505 > -4.0 → CONTINUE
│   │   │
│   │   ├── [Still,Still,Still] t=2  partial = -2.705 + (-0.105) + (-0.8) = -3.610
│   │   │                         -3.610 >= -4.0 → ✓ VALID PATH: [0,0,0]
│   │   │
│   │   └── [Still,Still,Walk] t=2  partial = -2.705 + (-2.303) + (-2.5) = -7.508
│   │                              -7.508 < -4.0 → ✗ BELOW THRESHOLD
│   │
│   └── [Still,Walk] t=1  partial = -0.5 + log A[S→W] + log B[Walk][1]
│                               = -0.5 + (-2.303) + (-0.3) = -3.103
│           lower_bound = -3.103 + (-0.8) = -3.903 > -4.0 → CONTINUE
│   │
│       ├── [Still,Walk,Still] t=2  partial = -3.103 + (-2.303) + (-0.8) = -6.206
│       │                           -6.206 < -4.0 → ✗ BELOW THRESHOLD
│       │                           (note: we don't prune here at t=2 since no remaining)
│       │
│       └── [Still,Walk,Walk] t=2  partial = -3.103 + (-0.105) + (-2.5) = -5.708
│                                  -5.708 < -4.0 → ✗ BELOW THRESHOLD
│
└── [Walk] t=0  partial = log B[Walk][0] = -1.8
            lower_bound = -1.8 + (-1.205) = -3.005 > -4.0 → CONTINUE
    │
    ├── [Walk,Still] t=1  partial = -1.8 + log A[W→S] + log B[Still][1]
    │                            = -1.8 + (-2.303) + (-2.1) = -6.203
    │         lower_bound = -6.203 + (-0.8) = -7.003 < -4.0 → ✗ PRUNED (entire subtree!)
    │         → Skip [W,S,S] and [W,S,W] without evaluating them
    │
    └── [Walk,Walk] t=1  partial = -1.8 + log A[W→W] + log B[Walk][1]
                               = -1.8 + (-0.105) + (-0.3) = -2.205
              lower_bound = -2.205 + (-0.8) = -3.005 > -4.0 → CONTINUE
        │
        ├── [Walk,Walk,Still] t=2  partial = -2.205 + (-2.303) + (-0.8) = -5.308
        │                          -5.308 < -4.0 → ✗ BELOW THRESHOLD
        │
        └── [Walk,Walk,Walk] t=2  partial = -2.205 + (-0.105) + (-2.5) = -4.810
                                   -4.810 < -4.0 → ✗ BELOW THRESHOLD
```

### Summary of Search

```
Without pruning: 2^3 = 8 paths evaluated
With pruning:
  - [W,S,?] branch: PRUNED after t=1 → saved 2 leaf evaluations
  - All leaves of [S,W,?]: evaluated but both below threshold
  - Total nodes visited: 10 (vs 14 without any pruning)

VALID PATHS (above threshold θ=-4.0):
  [Still, Still, Still]:  log P = -3.610 ✓

Only 1 path survives! This makes sense:
  - Walk at t=0 has low emission (-1.8) → hard to recover
  - Cross-transitions (-2.303) are very expensive
  - Still→Still→Still is the only path that avoids both penalties
```

### Visualization of Visited vs Pruned Nodes

```
SEARCH TREE (● = visited, ○ = pruned/never visited)

          ROOT
         /    \
      [S]      [W]
      (-0.5)   (-1.8)
      /    \     |    \
   [S,S]  [S,W] [W,S] [W,W]
  (-2.705)(-3.103) PRUNED (-2.205)
    / \    / \           / \
[SSS][SSW][SWS][SWW] [WWS][WWW]
  ✓   ✗    ✗   ✗      ✗    ✗
-3.61 -7.51 -6.21 -5.71 -5.31 -4.81

Nodes visited: 10 out of 14 possible
Pruning saved: visiting [W,S,S] and [W,S,W] → 2 nodes saved at leaves
               (plus the pruning test itself at [W,S])
```

---

## 5. Approach and Algorithm

### Algorithm

```
FIND_PATHS_ABOVE_THRESHOLD(A, B, S, T, θ):

Precompute:
  log_A[s][s'] = log(A[s][s']) for all s, s'
  log_B[s][t]  = log(B[s][t])  for all s, t
  max_remaining[t] = sum_{j=t+1}^{T-1} (max_s log_B[s][j] + best_log_A)
                   where best_log_A = max_{s,s'} log_A[s][s']
                   (= 0 at t=T-1; no future steps)

DFS(t, path, partial_log_prob):
  if t == T:
    if partial_log_prob >= θ: add path to results
    return

  for s in 0..S-1:
    # Compute log-probability of extending path with state s at time t
    emission_term = log_B[s][t]
    transition_term = (log_A[path[-1]][s]) if t > 0 else 0

    new_log_prob = partial_log_prob + emission_term + transition_term

    # Pruning: can the best possible completion reach θ?
    lower_bound = new_log_prob + max_remaining[t]
    if lower_bound >= θ:
      path.append(s)
      DFS(t+1, path, new_log_prob)
      path.pop()
    # else: prune this entire subtree
```

### Correctness of Pruning

The pruning is **correct** (never discards valid paths) because:

```
max_remaining[t] = maximum POSSIBLE log-probability contribution
                   from steps t+1 through T-1

If partial_log_prob + max_remaining[t] < θ:
   EVEN IF every future step chose the best possible state,
   we cannot reach θ.
   Therefore, NO completion of this partial path can be valid.
   → Safe to prune.
```

The key property: log-probabilities are all ≤ 0, and the bound is achievable (take the best state at each remaining step). This makes the bound admissible (never overestimates what's achievable).

---

## 6. Annotated Solution

### Python Implementation

```python
import math
from typing import List, Tuple


def find_paths_above_threshold(
    log_A: List[List[float]],  # log_A[from][to], shape (S, S)
    log_B: List[List[float]],  # log_B[state][time], shape (S, T)
    T: int,
    S: int,
    threshold: float           # log-probability threshold
) -> List[Tuple[List[int], float]]:
    """
    Find all state paths through an HMM lattice with log-probability >= threshold.
    Uses DFS with branch-and-bound pruning.

    Returns:
        List of (path, log_prob) tuples for all valid paths.
        Sorted in descending order of log_prob.
    """

    # ---- Precompute max_remaining[t] ----
    # = maximum possible log-prob contribution from steps t+1..T-1

    # Best transition log-prob: max over all (s, s') pairs
    best_log_A = max(log_A[s][ss] for s in range(S) for ss in range(S))

    # For each future step j, the best possible contribution:
    # max emission + best transition (transition cost is paid when ENTERING state j)
    best_at_step = []
    for j in range(T):
        max_emission = max(log_B[s][j] for s in range(S))
        if j == 0:
            # First step has no incoming transition
            best_at_step.append(max_emission)
        else:
            best_at_step.append(max_emission + best_log_A)

    # max_remaining[t] = sum of best_at_step for steps t+1..T-1
    # max_remaining[T-1] = 0 (no remaining steps)
    max_remaining = [0.0] * T
    # Build from right to left
    suffix_sum = 0.0
    for t in range(T-1, -1, -1):
        max_remaining[t] = suffix_sum
        suffix_sum += best_at_step[t]
    # Note: max_remaining[t] covers steps t+1 through T-1
    # (steps AFTER the current position t)

    # ---- DFS ----
    results = []
    node_count = [0]   # for counting visited nodes (diagnostic)

    def dfs(t: int, path: List[int], partial_log_prob: float):
        """
        t:               current time step (0-indexed)
        path:            states chosen so far (length t)
        partial_log_prob: log-probability accumulated so far (steps 0..t-1)
        """
        if t == T:
            # Path is complete
            if partial_log_prob >= threshold:
                results.append((path[:], partial_log_prob))
            return

        for s in range(S):
            node_count[0] += 1

            # Emission term: log P(obs_t | state=s)
            emission = log_B[s][t]

            # Transition term: log P(state=s | state=path[t-1])
            # (no transition at t=0 — no predecessor)
            transition = log_A[path[-1]][s] if t > 0 else 0.0

            # New partial log-probability after choosing state s at time t
            new_partial = partial_log_prob + emission + transition

            # ---- PRUNING CHECK ----
            # Lower bound on the best possible complete path through this node:
            #   lower_bound = new_partial + best possible remaining contribution
            lower_bound = new_partial + max_remaining[t]

            if lower_bound >= threshold:
                # This branch MIGHT produce a valid path — continue DFS
                path.append(s)
                dfs(t + 1, path, new_partial)
                path.pop()   # backtrack: undo the choice of state s
            # else: lower_bound < threshold → PRUNE the entire subtree

    # Start DFS from t=0 with empty path and zero log-probability
    dfs(0, [], 0.0)

    # Sort by descending log-probability (best path first)
    results.sort(key=lambda x: -x[1])

    print(f"Nodes visited: {node_count[0]} / {S**T} possible")
    return results


# ==============================
# DEMO
# ==============================
if __name__ == "__main__":
    import math

    STATE_NAMES = ["Still", "Walk"]
    S, T = 2, 3
    THETA = -4.0

    # Transition probabilities
    A = [
        [0.9, 0.1],   # from Still
        [0.1, 0.9],   # from Walk
    ]
    log_A = [[math.log(a) for a in row] for row in A]

    # Emission probabilities B[state][time]
    B = [
        [math.exp(-0.5), math.exp(-2.1), math.exp(-0.8)],   # Still
        [math.exp(-1.8), math.exp(-0.3), math.exp(-2.5)],   # Walk
    ]
    log_B = [
        [-0.5, -2.1, -0.8],   # Still: log B values directly
        [-1.8, -0.3, -2.5],   # Walk
    ]

    print(f"=== Finding all paths with log P >= {THETA} ===\n")
    print(f"S={S}, T={T}, threshold={THETA}")
    print(f"Total possible paths: {S**T} = {S}^{T}\n")

    results = find_paths_above_threshold(log_A, log_B, T, S, THETA)

    print(f"\nValid paths: {len(results)}")
    for path, log_prob in results:
        path_str = " -> ".join(STATE_NAMES[s] for s in path)
        print(f"  [{path_str}]  log P = {log_prob:.4f}  P = {math.exp(log_prob):.6f}")

    print("\n--- Showing all paths for comparison ---")
    # Brute force to verify
    from itertools import product
    all_paths = []
    for seq in product(range(S), repeat=T):
        lp = log_B[seq[0]][0]
        for t in range(1, T):
            lp += log_A[seq[t-1]][seq[t]] + log_B[seq[t]][t]
        all_paths.append((list(seq), lp))
    all_paths.sort(key=lambda x: -x[1])
    for path, lp in all_paths:
        marker = "✓" if lp >= THETA else "✗"
        path_str = " -> ".join(STATE_NAMES[s] for s in path)
        print(f"  {marker} [{path_str}]  log P = {lp:.4f}")
```

### C Implementation (Embedded / Firmware Style)

```c
/*
 * lattice_search.c — Backtracking search for all paths above threshold
 *                    in an HMM state lattice.
 *
 * Uses DFS with branch-and-bound pruning:
 *   If partial_log_prob + max_remaining[t] < threshold, prune subtree.
 *
 * Result collection: fixed-size array (caller provides MAX_RESULTS).
 * Memory: O(S*T) for precomputed bounds + O(T) for DFS stack.
 */

#include <stdint.h>
#include <float.h>
#include <string.h>
#include <stdio.h>
#include <math.h>

#define MAX_STATES   8
#define MAX_TIME     32
#define MAX_RESULTS  256

/* Structure to hold one valid path and its log-probability */
typedef struct {
    int   states[MAX_TIME];
    float log_prob;
} HmmPath;

/* DFS context — passed recursively (or stored as static for embedded use) */
typedef struct {
    const float (*log_A)[MAX_STATES];  /* log_A[from][to], shape [S][S] */
    const float (*log_B)[MAX_TIME];    /* log_B[state][time], shape [S][T] */
    float        max_remaining[MAX_TIME]; /* precomputed pruning bounds    */
    float        threshold;            /* log-prob threshold               */
    int          S;                    /* number of states                 */
    int          T;                    /* number of time steps             */
    HmmPath     *results;              /* output array of valid paths      */
    int         *n_results;            /* output count of valid paths      */
    int          max_results;          /* capacity of results array        */
    int          nodes_visited;        /* diagnostic counter               */
} DfsCtx;

/**
 * dfs_lattice - Recursive DFS with pruning.
 *
 * @param ctx         DFS context (thresholds, matrices, results)
 * @param t           Current time step (0 = root)
 * @param path        States chosen so far (length t)
 * @param partial_lp  Log-probability accumulated for steps 0..t-1
 */
static void dfs_lattice(DfsCtx *ctx, int t, int path[MAX_TIME], float partial_lp)
{
    int s;
    float emission, transition, new_partial, lower_bound;

    /* Base case: path complete */
    if (t == ctx->T) {
        if (partial_lp >= ctx->threshold) {
            if (*ctx->n_results < ctx->max_results) {
                /* Store this valid path */
                HmmPath *p = &ctx->results[*ctx->n_results];
                memcpy(p->states, path, ctx->T * sizeof(int));
                p->log_prob = partial_lp;
                (*ctx->n_results)++;
            }
        }
        return;
    }

    /* Try each state at time step t */
    for (s = 0; s < ctx->S; s++) {
        ctx->nodes_visited++;

        /* Emission contribution */
        emission = ctx->log_B[s][t];

        /* Transition contribution (no transition at t=0) */
        if (t > 0) {
            transition = ctx->log_A[path[t-1]][s];
        } else {
            transition = 0.0f;
        }

        new_partial = partial_lp + emission + transition;

        /*
         * PRUNING: compute lower bound on best possible full path
         * through this node.
         *
         * max_remaining[t] = maximum possible contribution from
         * steps t+1 through T-1 (precomputed).
         *
         * If even the BEST possible future cannot reach threshold,
         * skip this entire subtree.
         */
        lower_bound = new_partial + ctx->max_remaining[t];

        if (lower_bound >= ctx->threshold) {
            /* Extend path and recurse */
            path[t] = s;
            dfs_lattice(ctx, t + 1, path, new_partial);
            /* Backtrack: path[t] is overwritten on next iteration,
             * no explicit undo needed for the path array */
        }
        /* else: pruned — skip all S^(T-1-t) completions of this branch */
    }
}

/**
 * find_paths_above_threshold - Find all lattice paths above log-prob threshold.
 *
 * @param log_A        log-transition matrix, shape [S][S]
 * @param log_B        log-emission matrix, shape [S][T]
 * @param S            number of states
 * @param T            number of time steps
 * @param threshold    minimum log-probability for a path to be included
 * @param results      output array of valid paths
 * @param max_results  capacity of results array
 * @return             number of paths found
 */
int find_paths_above_threshold(
    const float log_A[MAX_STATES][MAX_STATES],
    const float log_B[MAX_STATES][MAX_TIME],
    int S, int T,
    float threshold,
    HmmPath *results,
    int max_results)
{
    DfsCtx ctx;
    int    path[MAX_TIME];
    int    n_results = 0;
    int    s, ss, t;
    float  best_log_A, best_emission_at_t, suffix_sum;

    /* ---- Precompute best_log_A = max over all transition log-probs ---- */
    best_log_A = -FLT_MAX;
    for (s = 0; s < S; s++) {
        for (ss = 0; ss < S; ss++) {
            if (log_A[s][ss] > best_log_A) best_log_A = log_A[s][ss];
        }
    }

    /*
     * Precompute max_remaining[t] = maximum possible log-prob from
     * steps t+1 through T-1.
     *
     * For step j (j > 0): best = max_s(log_B[s][j]) + best_log_A
     *                     (emission at j + best transition to reach j)
     * For step 0: no transition; best = max_s(log_B[s][0])
     *
     * max_remaining[t] = sum of best[j] for j = t+1 .. T-1
     */
    suffix_sum = 0.0f;
    /* Fill from right to left */
    ctx.max_remaining[T-1] = 0.0f;   /* nothing after last step */
    for (t = T-2; t >= 0; t--) {
        /* Best possible contribution AT step t+1 */
        best_emission_at_t = -FLT_MAX;
        for (s = 0; s < S; s++) {
            if (log_B[s][t+1] > best_emission_at_t) best_emission_at_t = log_B[s][t+1];
        }
        /* Add best transition (since t+1 > 0, a transition is needed) */
        suffix_sum += best_emission_at_t + best_log_A;
        ctx.max_remaining[t] = suffix_sum;
    }

    /* ---- Set up DFS context ---- */
    ctx.log_A        = log_A;
    ctx.log_B        = log_B;
    ctx.threshold    = threshold;
    ctx.S            = S;
    ctx.T            = T;
    ctx.results      = results;
    ctx.n_results    = &n_results;
    ctx.max_results  = max_results;
    ctx.nodes_visited = 0;

    /* ---- Run DFS from t=0 with empty path ---- */
    dfs_lattice(&ctx, 0, path, 0.0f);

    printf("Nodes visited: %d / %d (without pruning)\n",
           ctx.nodes_visited, (int)pow((double)S, (double)T));

    return n_results;
}

/* ---- Test ---- */
int main(void) {
    int   S=2, T=3;
    int   i, t;
    static const char *NAMES[] = {"Still","Walk"};

    /* log A: log(0.9)=-0.105, log(0.1)=-2.303 */
    float log_A[MAX_STATES][MAX_STATES] = {
        { -0.105f, -2.303f },   /* from Still */
        { -2.303f, -0.105f },   /* from Walk  */
    };
    float log_B[MAX_STATES][MAX_TIME] = {
        { -0.5f, -2.1f, -0.8f },   /* Still */
        { -1.8f, -0.3f, -2.5f },   /* Walk  */
    };

    HmmPath results[MAX_RESULTS];
    int n;

    printf("=== Lattice paths with log P >= -4.0 ===\n\n");
    n = find_paths_above_threshold(log_A, log_B, S, T, -4.0f, results, MAX_RESULTS);

    printf("\nValid paths: %d\n", n);
    for (i = 0; i < n; i++) {
        printf("  [");
        for (t = 0; t < T; t++) printf("%s%s", NAMES[results[i].states[t]], t<T-1?"->":"");
        printf("]  log P = %.4f\n", results[i].log_prob);
    }
    return 0;
}
```

---

## 7. Dry Run: Full Walkthrough of All 8 Paths

### Computing Every Path Manually

```
PATH EVALUATION (S=2, T=3):

Formula: log P = log_B[s0][0] + log_A[s0][s1] + log_B[s1][1] + log_A[s1][s2] + log_B[s2][2]

Shorthand: logB[s][t] from table, logA[s→s'] from transition

[S,S,S]: -0.5 + (-0.105) + (-2.1) + (-0.105) + (-0.8) = -3.610  ✓ >= -4.0
[S,S,W]: -0.5 + (-0.105) + (-2.1) + (-2.303) + (-2.5) = -7.508  ✗
[S,W,S]: -0.5 + (-2.303) + (-0.3) + (-2.303) + (-0.8) = -6.206  ✗
[S,W,W]: -0.5 + (-2.303) + (-0.3) + (-0.105) + (-2.5) = -5.708  ✗
[W,S,S]: -1.8 + (-2.303) + (-2.1) + (-0.105) + (-0.8) = -7.108  ✗
[W,S,W]: -1.8 + (-2.303) + (-2.1) + (-2.303) + (-2.5) = -11.006 ✗
[W,W,S]: -1.8 + (-0.105) + (-0.3) + (-2.303) + (-0.8) = -5.308  ✗
[W,W,W]: -1.8 + (-0.105) + (-0.3) + (-0.105) + (-2.5) = -4.810  ✗

RESULT: Only 1 path above threshold: [Still, Still, Still] with log P = -3.610
```

### DFS Call Stack Timeline

```
Time on x-axis = sequential DFS step (entry/exit events).
Stack depth on y-axis = current path length.

depth
  3 ┤                  ●─●         ●─●                 ●─●     ●─●
    │              [SSS][SSW]   [SWS][SWW]          [WWS][WWW]
  2 ┤            ●─────────●  ●─────────●  (PRUNE)  ●─────────●
    │           [S,S]     [S,W]                    [W,W]
  1 ┤        ●───────────────────●        ●─────────────────────●
    │       [S]                          [W]
  0 ┤  ●────────────────────────────────────────────────────────●
    │ ROOT
    └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──▶ event
       1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19

Event log (push = enter recursion, pop = backtrack):
    1: push ROOT
    2: push [S]                   stack: ROOT,[S]
    3: push [S,S]                 stack: ROOT,[S],[S,S]
    4: push [S,S,S]  -> EMIT      stack depth peaks at 3
    5: pop  [S,S,S]
    6: push [S,S,W]  -> reject
    7: pop  [S,S,W]
    8: pop  [S,S]
    9: push [S,W]
   10: push [S,W,S]  -> reject
   11: pop  [S,W,S]
   12: push [S,W,W]  -> reject
   13: pop  [S,W,W]
   14: pop  [S,W]
   15: pop  [S]
   16: push [W]
   17: would-push [W,S]: PRUNED (bound check fails) -- no actual push
   18: push [W,W]
   ... (continues)

PEAK STACK = T frames. Memory O(T), independent of S^T tree size.
This is the killer advantage of DFS over BFS/A* for very deep trees.
```

### Pruning Trace: Exact Nodes Visited by DFS

```
DFS execution trace (each → represents entering a node):

→ t=0, s=Still: partial=-0.5, bound=-0.5+(-1.205)=-1.705 >= -4.0 → enter
  → t=1, s=Still: partial=-2.705, bound=-2.705+(-0.8)=-3.505 >= -4.0 → enter
    → t=2, s=Still: partial=-3.610 → LEAF → -3.610 >= -4.0 → ✓ VALID
    ← backtrack to [S,S]
    → t=2, s=Walk: partial=-7.508 → LEAF → -7.508 < -4.0 → ✗ SKIP
    ← backtrack to [S]
  → t=1, s=Walk: partial=-3.103, bound=-3.103+(-0.8)=-3.903 >= -4.0 → enter
    → t=2, s=Still: partial=-6.206 → LEAF → -6.206 < -4.0 → ✗ SKIP
    ← backtrack to [S,W]
    → t=2, s=Walk: partial=-5.708 → LEAF → -5.708 < -4.0 → ✗ SKIP
    ← backtrack to []
→ t=0, s=Walk: partial=-1.8, bound=-1.8+(-1.205)=-3.005 >= -4.0 → enter
  → t=1, s=Still: partial=-6.203, bound=-6.203+(-0.8)=-7.003 < -4.0 → ✗ PRUNED
    (saves visiting [W,S,S] and [W,S,W])
  → t=1, s=Walk: partial=-2.205, bound=-2.205+(-0.8)=-3.005 >= -4.0 → enter
    → t=2, s=Still: partial=-5.308 → LEAF → -5.308 < -4.0 → ✗ SKIP
    ← backtrack to [W,W]
    → t=2, s=Walk: partial=-4.810 → LEAF → -4.810 < -4.0 → ✗ SKIP
    ← backtrack to []

NODES VISITED:  10  (DFS node entries)
WITHOUT PRUNING: 14 (6 internal + 8 leaf nodes in full tree)
SAVINGS: 4 nodes (the entire [W,S,?] subtree was pruned at t=1)
```

### Second Example: Lower Threshold (More Paths)

```
Same model, threshold θ = -6.0 (looser):

[S,S,S]: -3.610 ✓
[S,S,W]: -7.508 ✗
[S,W,S]: -6.206 ✗  (just below!)
[S,W,W]: -5.708 ✓
[W,S,S]: -7.108 ✗
[W,S,W]: -11.006 ✗
[W,W,S]: -5.308 ✓
[W,W,W]: -4.810 ✓

VALID PATHS (4 of 8):
  [S,S,S] = -3.610
  [W,W,W] = -4.810
  [W,W,S] = -5.308
  [S,W,W] = -5.708

DFS with θ=-6.0:
  Pruning is weaker: fewer branches cut
  [W,S,?] still gets pruned: bound=-7.003 < -6.0
  [S,W,S] is below threshold but only detected at the leaf
```

### Third Example: T=4 to Show More Pruning

```
Extend to T=4. Add t=3 emissions:
  log B[Still][3] = -0.4
  log B[Walk][3]  = -3.0
  max_remaining[2] = max(-0.4,-3.0) + best_log_A = -0.4 + (-0.105) = -0.505
  max_remaining[1] = max_remaining[2] + (max(-0.8,-2.5)+(-0.105)) = -0.505 + (-0.905) = -1.410
  max_remaining[0] = max_remaining[1] + (max(-2.1,-0.3)+(-0.105)) = -1.410 + (-0.405) = -1.815

θ = -5.0:

DFS prune at [Walk] t=0:
  bound = -1.8 + (-1.815) = -3.615 >= -5.0 → continue
DFS prune at [Walk, Still] t=1:
  partial = -1.8 + (-2.303) + (-2.1) = -6.203
  bound = -6.203 + (-1.410) = -7.613 < -5.0 → PRUNE entire [W,S,?,?] subtree!
  (saves 4 leaf nodes: [W,S,S,S], [W,S,S,W], [W,S,W,S], [W,S,W,W])
DFS prune at [Walk, Walk, Walk] t=2:
  partial = -1.8 + (-0.105) + (-0.3) + (-0.105) + (-2.5) = -4.810
  bound = -4.810 + (-0.505) = -5.315 < -5.0 → PRUNE [W,W,W,?] subtree!
  (saves 2 leaf nodes: [W,W,W,S], [W,W,W,W])
```

---

## 8. Complexity Analysis

### Mini-Example: Tighter HMM, S=2, T=3

```
Smaller HMM with sharper emissions to show effective pruning.

A = [[0.95, 0.05], [0.05, 0.95]]
log_A = [[-0.051, -2.996], [-2.996, -0.051]]

log_B (state x time):
  Still:  -0.2,  -0.4,  -0.3
  Walk:   -2.0,  -2.5,  -1.8

theta = -2.0 (very tight)

Best possible per-step contributions:
  best at t=0:  max(-0.2, -2.0) = -0.2 (no transition cost at root)
  best at t=1:  max(-0.4, -2.5) + (-0.051) = -0.451
  best at t=2:  max(-0.3, -1.8) + (-0.051) = -0.351

max_remaining[t]:
  max_remaining[2] = 0
  max_remaining[1] = -0.351
  max_remaining[0] = -0.351 + (-0.451) = -0.802

DFS trace:
  [S] partial=-0.2,  bound=-0.2 + (-0.802) = -1.002 >= -2.0  CONTINUE
    [S,S] partial=-0.2-0.051-0.4 = -0.651, bound=-0.651-0.351=-1.002  CONTINUE
      [S,S,S] partial=-0.651-0.051-0.3 = -1.002  ✓ VALID  (>=-2.0)
      [S,S,W] partial=-0.651-2.996-1.8 = -5.447  ✗ leaf reject
    [S,W] partial=-0.2-2.996-2.5 = -5.696, bound=-5.696-0.351=-6.047  PRUNE!
  [W] partial=-2.0, bound=-2.0-0.802 = -2.802  PRUNE! (cannot reach -2.0)

NODES VISITED: 4 internal + 2 leaves = 6 total (vs 14 full).
ONLY VALID PATH: [Still, Still, Still] with log P = -1.002.

Pruning effectiveness here: aggressive (cut entire [W] subtree at t=0).
```

### Edge Case: Threshold So Tight No Sequence Qualifies

```
Same setup as Mini-Example, but raise threshold:
  theta = -0.5  (extremely tight; only near-perfect paths pass)

DFS:
  [S] partial=-0.2, bound=-1.002 < -0.5  PRUNE!  ✗
  [W] partial=-2.0, bound=-2.802 < -0.5  PRUNE!  ✗

EVERY first-level branch pruned. Result: empty list of paths.

PRACTICAL HANDLING:
  In production, the caller should check len(results) == 0 and:
    - Lower theta adaptively (theta = viterbi_log_prob - delta)
    - Fall back to Viterbi to get at least one answer
    - Report "no path meets confidence threshold" upstream

  The DFS code itself is correct: it returned the truthful empty
  set. Empty result is a SIGNAL of overconstrained search, not a
  bug.

VERIFICATION: brute force confirms all 8 paths have log P < -0.5:
  [SSS] -1.002    [SSW] -5.447    [SWS] -8.396   [SWW] -7.196
  [WSS] -3.847    [WSW] ... etc, all below -0.5.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ An empty result set is a valid, correct answer --   │
│ not a failure. It tells the caller "no candidate    │
│ sequence is plausible at your confidence level".    │
│ The DFS terminates in O(S) steps when theta is      │
│ above even the root-level upper bound.              │
└─────────────────────────────────────────────────────┘

### Comparison Table: Multi-Hypothesis Search Strategies

```
┌────────────────┬─────────────────┬─────────────────┬───────────────┐
│ STRATEGY       │ TIME            │ OUTPUT          │ CONTROL KNOB  │
├────────────────┼─────────────────┼─────────────────┼───────────────┤
│ Full           │ O(S^T * T)      │ All paths,      │ None -- always│
│ enumeration    │ NO pruning      │ scored          │ exhaustive    │
│ (brute force)  │                 │                 │               │
├────────────────┼─────────────────┼─────────────────┼───────────────┤
│ Backtracking + │ O(S^T*T) worst  │ All paths >=    │ theta:        │
│ threshold      │ much faster on  │ theta, exact    │ tighter ->    │
│ prune          │ peaked dists    │ count           │ less work     │
│ (this Q)       │                 │                 │               │
├────────────────┼─────────────────┼─────────────────┼───────────────┤
│ Viterbi K-best │ O(S^2*T*K)      │ Top K paths,    │ K: how many   │
│ (lattice)      │ deterministic   │ ranked          │ to enumerate  │
│                │                 │                 │               │
├────────────────┼─────────────────┼─────────────────┼───────────────┤
│ Beam search    │ O(B*S*T)        │ Approx top-B    │ B: beam width │
│                │ deterministic   │ paths;          │ trades        │
│                │ near-linear     │ MAY MISS BEST   │ accuracy/time │
│                │ in T            │                 │               │
├────────────────┼─────────────────┼─────────────────┼───────────────┤
│ Stochastic     │ O(S^2*T + K*    │ K samples drawn │ K: # samples  │
│ sampling       │ S*T)            │ from posterior  │ for Monte     │
│ (production)   │                 │                 │ Carlo precision│
└────────────────┴─────────────────┴─────────────────┴───────────────┘

SELECTION RULES:
  Need exactness, small T:        backtracking + threshold
  Need top-K with guarantee:      Viterbi K-best
  Need fastest, T large, B small: beam search
  Need posterior distribution:    stochastic sampling
  Need ALL valid (debugging):     full enumeration
```

## 8. Complexity Analysis

### Time Complexity

```
WORST CASE (no pruning): O(S^T × T)
  - S^T leaf nodes, each takes O(T) to evaluate
  
TYPICAL CASE (with pruning):
  Depends on θ and the model. Tight θ → most branches pruned early.
  
If θ = max possible path - ε (near-optimal):
  Only O(S×T) branches survive → O(S×T) time (same as Viterbi)
  
If θ = -infinity (accept all):
  All S^T paths found → O(S^T × T) time (no pruning)

PRACTICAL GUIDELINE:
  For activity recognition with S=4, T=10:
    S^T = 4^10 = 1,048,576 paths without pruning
    With θ set to cut 99% of paths: ~10,000 nodes visited
  For S=2, T=3, example above: 10/14 = 71% of nodes visited
```

### Space Complexity

```
DFS stack depth: O(T) — at most T recursive frames
Path array: O(T) — current partial path
Precomputed bounds: O(T) — max_remaining array
Results storage: O(R × T) where R = number of valid paths

TOTAL: O(T + R×T) = O(R×T)

This is memory-efficient for embedded systems — no O(S×T) matrix needed
(unlike forward-backward which stores the full forward table).
```

### Comparison of Approaches

```
APPROACH          | Time           | Space        | Output
──────────────────|────────────────|──────────────|─────────────────────
Brute force       | O(S^T × T)     | O(T)         | All valid paths
Backtracking+prune| O(S^T × T)     | O(R×T+T)     | All valid paths
                  | (best case O(ST))               (exactly R paths)
Viterbi           | O(S² × T)      | O(S × T)     | 1 best path
Forward-Backward  | O(S² × T)      | O(S × T)     | Marginal posteriors
Beam search       | O(k × S × T)   | O(k × T)     | Top-k paths (approx)
A* on lattice     | O(S × T × logS)| O(S × T)     | Paths in best-first order
```

### Why Backtracking Beats Brute Force in Practice

```
Consider S=4, T=25 (1 second at 25 Hz):
  Without pruning: 4^25 ≈ 10^15 paths (utterly intractable!)
  
With strong transition matrix (self=0.9, change=0.033):
  Most paths involve many cross-transitions.
  Each cross-transition: log(0.033) ≈ -3.4
  After just 2 cross-transitions: -6.8 added to log-prob
  For θ = -20: any path with more than ~4 transitions is pruned early.
  
Result: only paths close to "pure" single-activity sequences survive.
For typical activity data, this means ~10-100 paths, not 10^15.

The pruning effectiveness scales with:
  1. How tight θ is (tighter = more pruning)
  2. How strong the self-transition is (larger A[s][s] = more pruning)
  3. How peaked the emissions are (larger max/min ratio = more pruning)
```

---

## 9. Follow-Up and Optimization

### 1. Adaptive Threshold

```python
# Instead of a fixed threshold, use the Viterbi probability - delta:
viterbi_log_prob, best_path = viterbi(log_A, log_B)
threshold = viterbi_log_prob - delta    # delta = allowable gap from best path

# This guarantees:
# - At least 1 path found (the Viterbi path)
# - All paths within delta of the best are enumerated
# - Number of results depends on delta, not a hard threshold
```

### 2. Best-First Search (A*)

```
Instead of DFS (arbitrary order), use a priority queue sorted by lower_bound:

priority_queue.push((lower_bound, partial_path))
while queue not empty:
    best_lb, path = queue.pop()
    if path is complete and path.log_prob >= threshold:
        results.append(path)
    else:
        expand path with all S children, compute their lower bounds
        push children above threshold into queue

ADVANTAGE: finds the BEST path first (useful for anytime algorithms)
DISADVANTAGE: O(R × log R) overhead for heap operations
```

### 3. Iterative Deepening for Memory-Constrained Embedded

```
DFS visits O(T) nodes at a time (stack depth), O(R×T) for results.
If R is large, results overflow memory.

Alternative: enumerate paths by decreasing log-probability:
  1. Find Viterbi path (best path)
  2. Find 2nd-best path (diverges from Viterbi at exactly one step)
  3. ... continue until log_prob < threshold

This is the "K-best paths" (Yen's algorithm adapted for DAG/trellis).
Memory: O(K×T) — proportional to K, not exponential.
```

### 4. Parallelism Across Starting States

```
The S root choices at t=0 are independent — can parallelize:
  Thread 0: DFS starting with s0=Still
  Thread 1: DFS starting with s0=Walk
  Thread 2: DFS starting with s0=Run
  ...
  Merge results.

This is trivially parallel with no shared mutable state.
On a multi-core DSP (e.g., ADSP with HVX), this gives near-linear speedup in S.
```

---

## 10. Connection to Production Code

### Activity Recognition Multi-Hypothesis Tracking

```
In sns_ar_algo_stage2_inference.c, the firmware maintains confidence scores
for each activity at each time step. When a new batch of sensor data arrives:

1. Run stochastic backward sampling N=50 times → 50 sampled paths
2. Count votes: which activity is most common at each time step?
3. Report the activity with plurality vote

The backtracking approach (this problem) provides an alternative:
  1. Run Viterbi to get best path → sets threshold = Viterbi_log_prob - delta
  2. Run DFS to enumerate all paths above threshold
  3. Weighted vote: each path's vote is weighted by exp(log_prob)
     → Bayesian model averaging
  4. More principled than plurality vote from random samples

WHY THE FIRMWARE USES SAMPLING INSTEAD OF BACKTRACKING:
  - Sampling is O(S×T) per sample → very fast
  - Backtracking is potentially exponential (if delta is large)
  - Embedded firmware has real-time constraints (25 Hz update)
  - For S=4, T=25, sampling 50 times: 4×25×50 = 5000 operations
  - Backtracking with delta=5: could visit millions of nodes
```

### Diagnostic Use Case for Backtracking

```
When developing / tuning the activity recognition model:

1. Collect labeled activity sequences from test users
2. For each sequence, run backtracking with theta = Viterbi_prob - 2.0
3. If only 1 path found: model is CONFIDENT → check if it's correct
4. If many paths found: model is AMBIGUOUS → examine why
   - Emissions too flat? (B[s][t] similar across states)
   - Transitions too loose? (A[s][s'] similar)
   - Missing features? (the observation doesn't distinguish activities)

The number of valid paths is a diagnostic signal for model confidence.
```

### Parameter Sensitivity

```
Threshold θ controls the trade-off:
  θ close to 0:        only near-certain paths (very few results)
  θ = Viterbi - 1.0:   paths within factor e^1 ≈ 2.7x of best
  θ = Viterbi - 5.0:   paths within factor e^5 ≈ 150x of best → many paths
  θ = -infinity:       all S^T paths

Transition matrix self-probability controls pruning effectiveness:
  A[s][s] = 0.9: each cross-transition costs log(0.1)=-2.3 → aggressive pruning
  A[s][s] = 0.5: uniform transitions, log(0.5)=-0.7 → weaker pruning

Setting A[s][s] higher (0.95, 0.99) makes the model prefer stable activities
and also makes the backtracking MORE efficient (more pruning).
```

---

## 11. Key Comparison: Three HMM Algorithms

```
VITERBI:
  Question answered: "What is the single most likely activity sequence?"
  Algorithm:         DP with MAX aggregation + backtrack
  Time/Space:        O(S²T) / O(ST)
  Output:            1 path
  Use case:          Real-time hard classification

FORWARD-BACKWARD:
  Question answered: "At each moment, what is the probability distribution
                      over activities?"
  Algorithm:         DP with SUM aggregation, forward then backward
  Time/Space:        O(S²T) / O(ST)
  Output:            Marginal posteriors gamma[S][T]
  Use case:          Uncertainty quantification, Baum-Welch training

BACKTRACKING WITH THRESHOLD:
  Question answered: "What are all plausible activity sequences?"
  Algorithm:         DFS with branch-and-bound pruning
  Time/Space:        O(S^T × T) worst / O(R×T) for R results
  Output:            All paths above threshold
  Use case:          Multi-hypothesis tracking, model debugging,
                     confidence estimation

STOCHASTIC SAMPLING (production firmware):
  Question answered: "What does the distribution of plausible sequences look like?"
  Algorithm:         Forward pass + stochastic backward
  Time/Space:        O(S²T + K×ST) / O(ST)
  Output:            K sample paths from the posterior
  Use case:          Fast posterior approximation with Monte Carlo
```

---

## 12. Interview Tips

1. **Recognize the backtracking template.** Every backtracking problem follows: choose → recurse → undo. The HMM lattice problem is just a weighted version where "undo" means pop the last state.

2. **The pruning condition must be admissible.** An admissible bound NEVER overestimates the best achievable future score. Our bound (max emissions + best transitions × remaining steps) is admissible because it uses the globally best values at each step.

3. **Precompute max_remaining.** Do NOT compute it inside the DFS loop — that makes it O(T) per node, turning an O(T) check into an O(T²) one. Precompute in O(T) before DFS.

4. **Compare to Viterbi.** Viterbi does one DP sweep and finds 1 path in O(S²T). Backtracking can find ALL paths but is exponential worst-case. The smart answer is: "Use Viterbi first to find the best path, then use the Viterbi log-prob as an anchor for the threshold in the backtracking search."

5. **Log domain is essential.** Products of probabilities underflow; sums of log-probabilities do not. The threshold θ is a log-probability (negative number). Always work in log space for HMM problems.

6. **Results are returned sorted.** Sort by descending log-probability so the caller gets the best paths first — useful if they only need the top-K.
