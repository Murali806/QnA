# Q28 — Viterbi Algorithm for HMM Sequence Decoding

**Difficulty:** Hard
**Source:** `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` — `ar_stochastic_sampler_top()` / `ar_stochastic_sampler_bottom()`
**Topic:** Dynamic Programming, Hidden Markov Models, Sequence Decoding

---

## 1. Problem Statement

### Formal Definition

Given a Hidden Markov Model (HMM) with:
- **S** hidden states (e.g., Still=0, Walk=1, Run=2)
- **T** time steps (observations)
- **Initial probability** π[s]: probability of starting in state s
- **Transition probability** A[s][s']: probability of transitioning from state s to state s'
- **Emission probability** B[s][t]: probability of producing observation at time t given state s

Find the **most likely sequence of hidden states** (the Viterbi path) that explains the observed sequence.

### Constraints

- 2 ≤ S ≤ 20 (typical HMM sizes for embedded activity recognition)
- 1 ≤ T ≤ 1000 (sequence length, can be long — log domain needed)
- 0 < π[s] ≤ 1, sum(π) = 1
- 0 < A[s][s'] ≤ 1, sum over s' = 1 for each s
- 0 < B[s][t] ≤ 1 for all s, t
- **Must use log-domain arithmetic** to prevent floating-point underflow for T > ~50

### Production HMM Parameters (activity recognition firmware)
```
Transition: A[s][s]  = 0.9   (self-loop — activity tends to persist)
            A[s][s'] = 0.1 / (S-1)  for s' != s  (uniform change probability)

States: S=4 → Walk, Run, Still, Drive
Observations: features extracted from accelerometer + gyroscope at 25 Hz
```

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌───────────────────────────────────────────────────────────────┐
│              VITERBI HMM DECODING PIPELINE                    │
└───────────────────────────────────────────────────────────────┘

  Observations (sensor features)         HMM parameters
  o_0  o_1  o_2 ... o_{T-1}              pi[s], A[s][s'], B[s][t]
   │    │    │      │                       │
   ▼    ▼    ▼      ▼                       │
  ┌──────────────────────────┐              │
  │   FORWARD PASS (DP)      │ ◀────────────┘
  │   v[s][t]  = max_{s'} [  │   build trellis with
  │     v[s'][t-1]*A[s'][s]  │   MAX aggregation
  │   ] * B[s][t]            │
  │   bp[s][t] = argmax_{s'} │   record backpointers
  └──────────────────────────┘
              │
              ▼ at t=T-1
  ┌──────────────────────────┐
  │  argmax over states      │   pick best terminal cell
  │  s* = argmax v[s][T-1]   │
  └──────────────────────────┘
              │
              ▼ traceback
  ┌──────────────────────────┐
  │  TRACEBACK (linear)      │   follow bp pointers
  │  path[T-1] = s*          │   right-to-left
  │  path[t]   = bp[path[    │
  │              t+1]][t+1]  │
  └──────────────────────────┘
              │
              ▼
  Decoded path: s_0 -> s_1 -> ... -> s_{T-1}
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Viterbi exploits optimal substructure: the best     │
│ path ending at (s, t) only depends on the best path │
│ to each predecessor at t-1, never on HOW we got     │
│ there. This collapses S^T enumeration into S^2 * T. │
└─────────────────────────────────────────────────────┘

### Trellis Diagram with States on Y, Time on X

```
States ▲
       │
Run    ●─────●─────●─────●            (S=3 states stacked)
       │\   /│\   /│\   /│
       │ \ / │ \ / │ \ / │
       │  X  │  X  │  X  │            transitions: every state at t
       │ / \ │ / \ │ / \ │            connects to every state at t+1
Walk   ●─────●─────●─────●
       │\   /│\   /│\   /│
       │ \ / │ \ / │ \ / │
       │  X  │  X  │  X  │
       │ / \ │ / \ │ / \ │
Still  ●─────●─────●─────●
       │
       └─────┴─────┴─────┴────▶ time
       t=0   t=1   t=2   t=3

Each node (s, t) carries v[s][t] = best log-prob ending at s at time t.
Each in-edge to (s, t) carries log A[s'][s] (transition cost).
Each node also gets log B[s][t] (emission cost) added on entry.
```

### Best Path Lit Up with Arrows + Backpointers

```
   For S=3, T=4 with the worked example below, the Viterbi path
   stays in 'Still' the entire time:

States ▲
       │
Run    ●     ●     ●     ●
       │     │     │     │
       │     │     │     │
Walk   ●     ●     ●     ●
       │     │     │     │
       │     │     │     │
Still  ●═══▶●═══▶●═══▶●        ◀── BEST PATH (highlighted)
       │
       └─────┴─────┴─────┴────▶
       t=0   t=1   t=2   t=3

Backpointer table (bp[s][t] = predecessor at t-1):

              t=0   t=1     t=2     t=3
        Still  -   Still   Still   Still   ◀ traceback follows these
        Walk   -   Walk    Walk    Still
        Run    -   Still   Still   Still

Traceback steps (right-to-left):
  s* = argmax v[:][3] = Still
  path[3] = Still
  path[2] = bp[Still][3] = Still
  path[1] = bp[Still][2] = Still
  path[0] = bp[Still][1] = Still
  Decoded: Still -> Still -> Still -> Still
```

### Sequence Timeline: Cell Update Order

```
Forward pass sweep:
  Outer loop: t = 0, 1, 2, ..., T-1   (left to right)
  Inner loop: s = 0, 1, ..., S-1      (each state at column t)
  Each cell: scan all S predecessors  (S muls + S-1 compares)

Time:  t=0      t=1            t=2            t=3
       ───      ───            ───            ───
       init     update         update         update
       v[*][0]  v[*][1]:       v[*][2]:       v[*][3]:
                read v[*][0]   read v[*][1]   read v[*][2]
                write v[*][1]  write v[*][2]  write v[*][3]

Each timestep: S * S = S^2 max-add ops.
Total forward: S^2 * T ops.
Traceback: T linear lookups (no max).

Diagnostic counter timeline (S=3, T=4):
  t=0: 3 init ops
  t=1: 9 max-adds + 3 emissions
  t=2: 9 max-adds + 3 emissions
  t=3: 9 max-adds + 3 emissions
  ────────────────────────────
  Total: 39 ops + 4 traceback steps
```

### What is a Hidden Markov Model?

Think of it as a machine with two layers:

```
HIDDEN LAYER (we cannot observe directly):
  State_0 ──→ State_1 ──→ State_2 ──→ ... ──→ State_{T-1}
  (Still)     (Walk)      (Walk)              (Still)

OBSERVATION LAYER (sensor readings we DO observe):
  Obs_0       Obs_1       Obs_2               Obs_{T-1}
  (low accel) (med accel) (med accel)         (low accel)
     ↑            ↑           ↑                    ↑
  emitted by   emitted by  emitted by           emitted by
  State_0      State_1     State_2              State_{T-1}
```

The model is "hidden" because we observe the sensor data but NOT the activity states. Our goal is to INFER the activity sequence.

### Why Viterbi (and not brute force)?

Brute force enumeration of all state sequences: O(S^T) — for S=4, T=100, that's 4^100 ≈ 10^60 sequences. Completely intractable.

Viterbi exploits **optimal substructure**: the best path to state s at time t only depends on the best path to each state at time t-1, not on HOW we got to t-1.

### Real-World Use Cases

| Domain | States | Observations |
|---|---|---|
| Activity recognition (this firmware) | Walk/Run/Still/Drive | Accelerometer features |
| Speech recognition | Phoneme units | MFCC acoustic features |
| Part-of-speech tagging | Noun/Verb/Adj/... | Words in a sentence |
| Gene finding | Coding/Non-coding | DNA base pairs |
| Network fault detection | Normal/Degraded/Failed | Packet loss rates |

---

## 3. Visual Walkthrough

### The Trellis (Lattice) Diagram

The core data structure is a **trellis** — a grid where rows are states and columns are time steps. Every node holds the best probability of reaching that (state, time) combination.

```
TRELLIS for S=3, T=4:

         t=0          t=1          t=2          t=3
         init         step         step         step

Still ●──────────→Still ●──────────→Still ●──────────→Still ●
  0   |\ 0.1      0.8|\ 0.1      0.8|\ 0.1      0.8|\
      | \             | \             | \             |
      |  \0.1         |  \0.1         |  \0.1         |
Walk  ●──────────→Walk  ●──────────────→Walk  ●──────────→Walk  ●
  1   |\ 0.1      0.8|\ 0.1      0.8|\ 0.1      0.8|\
      | \             | \             | \             |
      |  \0.1         |  \0.1         |  \0.1         |
Run   ●──────────→Run   ●──────────────→Run   ●──────────→Run   ●
  2

Arrows represent transition probabilities:
  Diagonal arrow from Still→Walk: A[Still][Walk] = 0.1
  Self arrow Still→Still:         A[Still][Still] = 0.8
  Each node is weighted by the emission B[s][t]
```

### Viterbi DP Recurrence

```
viterbi[s][t] = max probability of ANY path that ends in state s at time t

Base case (t=0):
  viterbi[s][0] = π[s] * B[s][0]

Recurrence (t > 0):
  viterbi[s][t] = B[s][t] * max_{s'} ( viterbi[s'][t-1] * A[s'][s] )
                    ↑                         ↑
               emission at               best predecessor
               current step              times transition

Backpointer:
  backptr[s][t] = argmax_{s'} ( viterbi[s'][t-1] * A[s'][s] )

Path extraction:
  Start at s* = argmax_s viterbi[s][T-1]
  Trace back: path[T-1]=s*, path[t]=backptr[path[t+1]][t+1]
```

---

## 4. Approach and Algorithm

### Algorithm Steps

```
VITERBI(π, A, B, S, T):

1. INITIALIZE (t=0):
   for s in 0..S-1:
       viterbi[s][0] = π[s] * B[s][0]
       backptr[s][0] = -1  (no predecessor)

2. FILL TABLE (t=1..T-1):
   for t in 1..T-1:
       for s in 0..S-1:
           best_prev = -1
           best_prob = -inf
           for ss in 0..S-1:
               prob = viterbi[ss][t-1] * A[ss][s]
               if prob > best_prob:
                   best_prob = prob
                   best_prev = ss
           viterbi[s][t] = B[s][t] * best_prob
           backptr[s][t] = best_prev

3. FIND BEST FINAL STATE:
   best_final = argmax_s viterbi[s][T-1]

4. TRACEBACK:
   path[T-1] = best_final
   for t from T-2 down to 0:
       path[t] = backptr[path[t+1]][t+1]

5. RETURN path
```

### Time and Space Complexity

- **Time:** O(S² × T) — for each of T steps, for each of S states, we check S predecessors
- **Space:** O(S × T) for the DP table and backpointer table (can reduce to O(S) if we stream, but need O(S×T) for traceback)

---

## 5. Full Worked Example

### Setup: S=3, T=4

```
States: Still=0, Walk=1, Run=2

Transition matrix A:
         to Still  to Walk  to Run
from Still:  0.8     0.1     0.1
from Walk:   0.1     0.8     0.1
from Run:    0.1     0.1     0.8

Emission matrix B[state][time]:
         t=0    t=1    t=2    t=3
Still:   0.7    0.4    0.5    0.6
Walk:    0.2    0.4    0.3    0.3
Run:     0.1    0.2    0.2    0.1

Initial probabilities:
π = [0.6, 0.3, 0.1]
```

### Step 1: Initialize t=0

```
viterbi[Still][0] = π[Still] * B[Still][0] = 0.6 * 0.7 = 0.420
viterbi[Walk][0]  = π[Walk]  * B[Walk][0]  = 0.3 * 0.2 = 0.060
viterbi[Run][0]   = π[Run]   * B[Run][0]   = 0.1 * 0.1 = 0.010

backptr[*][0] = -1 (no predecessor)

Trellis at t=0:
  Still: 0.420   ←── highest (correct: started still with low acceleration)
  Walk:  0.060
  Run:   0.010
```

### Step 2: Fill t=1 (B[:,1] = [0.4, 0.4, 0.2])

For each destination state, find the best source:

```
--- Destination: Still ---
  from Still: 0.420 * A[Still][Still] = 0.420 * 0.8 = 0.3360  ←── MAX
  from Walk:  0.060 * A[Walk][Still]  = 0.060 * 0.1 = 0.0060
  from Run:   0.010 * A[Run][Still]   = 0.010 * 0.1 = 0.0010
  best_prev = Still (0.3360)
  viterbi[Still][1] = B[Still][1] * 0.3360 = 0.4 * 0.3360 = 0.13440
  backptr[Still][1] = Still

--- Destination: Walk ---
  from Still: 0.420 * A[Still][Walk] = 0.420 * 0.1 = 0.0420   ←── MAX
  from Walk:  0.060 * A[Walk][Walk]  = 0.060 * 0.8 = 0.0480   ←── MAX
  from Run:   0.010 * A[Run][Walk]   = 0.010 * 0.1 = 0.0010
  best_prev = Walk (0.0480)
  viterbi[Walk][1] = B[Walk][1] * 0.0480 = 0.4 * 0.0480 = 0.01920
  backptr[Walk][1] = Walk

--- Destination: Run ---
  from Still: 0.420 * A[Still][Run] = 0.420 * 0.1 = 0.0420   ←── MAX
  from Walk:  0.060 * A[Walk][Run]  = 0.060 * 0.1 = 0.0060
  from Run:   0.010 * A[Run][Run]   = 0.010 * 0.8 = 0.0080
  best_prev = Still (0.0420)
  viterbi[Run][1] = B[Run][1] * 0.0420 = 0.2 * 0.0420 = 0.00840
  backptr[Run][1] = Still

Trellis at t=1:
  Still: 0.13440   ←── highest
  Walk:  0.01920
  Run:   0.00840
```

### Step 3: Fill t=2 (B[:,2] = [0.5, 0.3, 0.2])

```
--- Destination: Still ---
  from Still: 0.13440 * 0.8 = 0.10752  ←── MAX
  from Walk:  0.01920 * 0.1 = 0.00192
  from Run:   0.00840 * 0.1 = 0.00084
  viterbi[Still][2] = 0.5 * 0.10752 = 0.05376
  backptr[Still][2] = Still

--- Destination: Walk ---
  from Still: 0.13440 * 0.1 = 0.01344
  from Walk:  0.01920 * 0.8 = 0.01536  ←── MAX
  from Run:   0.00840 * 0.1 = 0.00084
  viterbi[Walk][2] = 0.3 * 0.01536 = 0.004608
  backptr[Walk][2] = Walk

--- Destination: Run ---
  from Still: 0.13440 * 0.1 = 0.01344  ←── MAX
  from Walk:  0.01920 * 0.1 = 0.00192
  from Run:   0.00840 * 0.8 = 0.00672
  viterbi[Run][2] = 0.2 * 0.01344 = 0.002688
  backptr[Run][2] = Still

Trellis at t=2:
  Still: 0.05376   ←── highest
  Walk:  0.004608
  Run:   0.002688
```

### Step 4: Fill t=3 (B[:,3] = [0.6, 0.3, 0.1])

```
--- Destination: Still ---
  from Still: 0.05376 * 0.8 = 0.043008  ←── MAX
  from Walk:  0.004608 * 0.1 = 0.0004608
  from Run:   0.002688 * 0.1 = 0.0002688
  viterbi[Still][3] = 0.6 * 0.043008 = 0.0258048
  backptr[Still][3] = Still

--- Destination: Walk ---
  from Still: 0.05376 * 0.1 = 0.005376  ←── MAX
  from Walk:  0.004608 * 0.8 = 0.003686
  from Run:   0.002688 * 0.1 = 0.0002688
  viterbi[Walk][3] = 0.3 * 0.005376 = 0.001613
  backptr[Walk][3] = Still

--- Destination: Run ---
  from Still: 0.05376 * 0.1 = 0.005376  ←── MAX
  from Walk:  0.004608 * 0.1 = 0.0004608
  from Run:   0.002688 * 0.8 = 0.002150
  viterbi[Run][3] = 0.1 * 0.005376 = 0.0005376
  backptr[Run][3] = Still

Trellis at t=3:
  Still: 0.0258048   ←── highest
  Walk:  0.001613
  Run:   0.0005376
```

### Step 5: Traceback

```
Best final state: argmax = Still (0.0258048)

t=3: state = Still
t=2: state = backptr[Still][3] = Still
t=1: state = backptr[Still][2] = Still
t=0: state = backptr[Still][1] = Still (or back to t=0 directly)

Decoded path: Still → Still → Still → Still
```

This makes sense: the model starts with high probability in Still (π=0.6, B[Still][0]=0.7 is highest), the self-transition is strong (0.8), and Still has the highest emissions at t=1,2,3.

### Complete Trellis Summary

```
STATE \ TIME    t=0        t=1         t=2          t=3
Still         0.42000    0.13440     0.05376      0.02580  ←← BEST AT EVERY STEP
Walk          0.06000    0.01920     0.00461      0.00161
Run           0.01000    0.00840     0.00269      0.00054

BACKPOINTERS:
STATE \ TIME    t=0    t=1     t=2     t=3
Still          -1     Still   Still   Still
Walk           -1     Walk    Walk    Still
Run            -1     Still   Still   Still

DECODED PATH: Still(0) → Still(0) → Still(0) → Still(0)
```

---

## 6. Log-Domain Arithmetic — Critical for Production

### The Underflow Problem

```
Consider T=500 steps, mostly self-transitions:
  probability product ~ 0.9^500

In float32:
  0.9^10   = 0.3487
  0.9^50   = 0.00515
  0.9^100  = 2.66e-5
  0.9^200  = 7.1e-10
  0.9^500  = UNDERFLOW to 0.0  (float32 min ~1.18e-38)

The Viterbi DP multiplies many such probabilities together!
After ~150 steps, all viterbi values become exactly 0.0 in float32.
```

### The Fix: Log Domain

```
Replace multiplication with addition:
  log(a * b) = log(a) + log(b)

Replace max of products with max of sums:
  log(max_s' (viterbi[s'][t-1] * A[s'][s])) = max_s' (log_viterbi[s'][t-1] + log A[s'][s])

Log-domain Viterbi:
  log_viterbi[s][t] = log B[s][t] + max_{s'} (log_viterbi[s'][t-1] + log A[s'][s])

Example with t=500, self-loop 0.9:
  Probability: 0.9^500 = 0 (underflows)
  Log:         500 * log(0.9) = 500 * (-0.10536) = -52.68  (perfectly representable!)

log(0.9) = -0.10536
log(0.9) * 500 = -52.68   →   representable as float32 (range ~-87 to +87)
log(0.9) * 3000 = -316     →   still representable as float64
```

---

## 7. Annotated Solution

### Python Implementation

```python
import numpy as np
import math

def viterbi(pi, A, B):
    """
    Viterbi algorithm for HMM sequence decoding.
    Uses log-domain to prevent underflow.

    Args:
        pi: array of shape (S,) — initial state probabilities
        A:  array of shape (S, S) — transition matrix A[from][to]
        B:  array of shape (S, T) — emission probabilities B[state][time]

    Returns:
        path: list of T state indices — the most likely sequence
        log_prob: log-probability of the best path
    """
    S = len(pi)
    T = B.shape[1]

    # Convert to log domain upfront — avoids repeated log() calls
    log_pi = np.log(pi)          # shape (S,)
    log_A  = np.log(A)           # shape (S, S)
    log_B  = np.log(B)           # shape (S, T)

    # DP tables in log domain
    # log_viterbi[s][t] = log-probability of the best path ending at state s at time t
    log_viterbi = np.full((S, T), -np.inf)

    # backptr[s][t] = which state at t-1 led to the best path ending at state s at time t
    # (use -1 for t=0 since there is no predecessor)
    backptr = np.full((S, T), -1, dtype=int)

    # ---- BASE CASE: t=0 ----
    # No transition at t=0; just initial prob * emission
    log_viterbi[:, 0] = log_pi + log_B[:, 0]
    # backptr[:,0] stays -1

    # ---- RECURRENCE: t=1..T-1 ----
    for t in range(1, T):
        for s in range(S):
            # For each predecessor state ss, compute:
            #   score = log_viterbi[ss][t-1] + log_A[ss][s]
            # We want the ss that maximizes this, then add log emission for state s at time t

            # Vectorized: all S predecessors at once
            scores = log_viterbi[:, t-1] + log_A[:, s]
            # log_A[:, s] is the column for destination s: log_A[ss][s] for each ss

            best_prev = np.argmax(scores)         # the best predecessor state
            best_score = scores[best_prev]         # its log-probability

            # Multiply by emission (add in log domain)
            log_viterbi[s, t] = log_B[s, t] + best_score
            backptr[s, t] = best_prev

    # ---- FIND BEST FINAL STATE ----
    best_final_state = np.argmax(log_viterbi[:, T-1])
    best_log_prob    = log_viterbi[best_final_state, T-1]

    # ---- TRACEBACK ----
    path = [0] * T
    path[T-1] = best_final_state
    for t in range(T-2, -1, -1):
        # Follow the backpointer from the state we chose at t+1
        path[t] = backptr[path[t+1], t+1]

    return path, best_log_prob


# ---- TEST WITH THE WORKED EXAMPLE ----
if __name__ == "__main__":
    # State names for display
    STATE_NAMES = ["Still", "Walk", "Run"]

    # Transition matrix A[from][to]
    A = np.array([
        [0.8, 0.1, 0.1],   # from Still
        [0.1, 0.8, 0.1],   # from Walk
        [0.1, 0.1, 0.8],   # from Run
    ])

    # Emission matrix B[state][time]
    B = np.array([
        [0.7, 0.4, 0.5, 0.6],   # Still
        [0.2, 0.4, 0.3, 0.3],   # Walk
        [0.1, 0.2, 0.2, 0.1],   # Run
    ])

    # Initial probabilities
    pi = np.array([0.6, 0.3, 0.1])

    path, log_prob = viterbi(pi, A, B)

    print("Decoded path:", " -> ".join(STATE_NAMES[s] for s in path))
    print("Log-probability of path:", round(log_prob, 6))
    print("Probability of path:", math.exp(log_prob))

    # Print the full DP table for inspection
    S = len(pi)
    T = B.shape[1]
    log_pi = np.log(pi)
    log_A  = np.log(A)
    log_B  = np.log(B)
    log_v  = np.full((S, T), -np.inf)
    bp     = np.full((S, T), -1, dtype=int)
    log_v[:, 0] = log_pi + log_B[:, 0]
    for t in range(1, T):
        for s in range(S):
            scores = log_v[:, t-1] + log_A[:, s]
            bp_s = np.argmax(scores)
            log_v[s, t] = log_B[s, t] + scores[bp_s]
            bp[s, t] = bp_s

    print("\nViterbi DP table (log domain):")
    header = "State       " + "  ".join(f"t={t:<6}" for t in range(T))
    print(header)
    for s in range(S):
        row = f"{STATE_NAMES[s]:<10}  " + "  ".join(f"{log_v[s,t]:7.4f}" for t in range(T))
        print(row)

    print("\nViterbi DP table (probability domain):")
    print(header)
    for s in range(S):
        row = f"{STATE_NAMES[s]:<10}  " + "  ".join(f"{math.exp(log_v[s,t]):7.5f}" for t in range(T))
        print(row)

    print("\nBackpointer table:")
    print(header)
    for s in range(S):
        row = f"{STATE_NAMES[s]:<10}  " + "  ".join(
            f"{'  -1  ' if bp[s,t]==-1 else STATE_NAMES[bp[s,t]]:<7}" for t in range(T))
        print(row)
```

### C Implementation (Embedded / Firmware Style)

```c
/*
 * viterbi.c — Viterbi algorithm for HMM sequence decoding
 *
 * Production usage: sns_ar_algo_stage2_inference.c
 * Uses log-domain to prevent float underflow on long sequences.
 *
 * All arrays are stack-allocated with compile-time bounds to fit
 * in the DSP TCM (Tightly Coupled Memory) on ADSP targets.
 */

#include <stdint.h>
#include <float.h>   /* FLT_MAX */
#include <math.h>    /* logf, fmaxf */
#include <string.h>  /* memset */

/* Compile-time HMM dimensions */
#define MAX_STATES   8
#define MAX_TIME     128

/* Sentinel for "no predecessor" */
#define NO_PRED  (-1)

/**
 * viterbi_decode - Find most likely state sequence using Viterbi algorithm.
 *
 * @param log_pi   [in]  log(initial probabilities), shape [S]
 * @param log_A    [in]  log(transition matrix), shape [S][S], row=from, col=to
 * @param log_B    [in]  log(emission probabilities), shape [S][T]
 * @param S        [in]  number of states
 * @param T        [in]  number of time steps
 * @param path_out [out] decoded state sequence, shape [T]
 * @return         log-probability of best path
 */
float viterbi_decode(
    const float log_pi[MAX_STATES],
    const float log_A[MAX_STATES][MAX_STATES],
    const float log_B[MAX_STATES][MAX_TIME],
    int S, int T,
    int   path_out[MAX_TIME])
{
    /* DP tables — stack allocated, fixed size */
    float log_v[MAX_STATES][MAX_TIME];   /* log-Viterbi values          */
    int   backptr[MAX_STATES][MAX_TIME]; /* backpointer (predecessor)    */

    int   s, ss, t;
    float score, best_score;
    int   best_prev, best_final;

    /* --- BASE CASE: t=0 --- */
    for (s = 0; s < S; s++) {
        /* log(pi[s]) + log(B[s][0]) — initial prob times emission */
        log_v[s][0]   = log_pi[s] + log_B[s][0];
        backptr[s][0] = NO_PRED;
    }

    /* --- RECURRENCE: t=1..T-1 --- */
    for (t = 1; t < T; t++) {
        for (s = 0; s < S; s++) {
            /* Find best predecessor ss for destination state s */
            best_score = -FLT_MAX;
            best_prev  = 0;

            for (ss = 0; ss < S; ss++) {
                /*
                 * Score of path: log_viterbi at previous step
                 *              + log transition prob (ss -> s)
                 *
                 * Note: log_A[ss][s] = log of probability of
                 *       transitioning FROM state ss TO state s
                 */
                score = log_v[ss][t-1] + log_A[ss][s];

                if (score > best_score) {
                    best_score = score;
                    best_prev  = ss;
                }
            }

            /* Multiply by emission probability (add in log domain) */
            log_v[s][t]   = log_B[s][t] + best_score;
            backptr[s][t] = best_prev;
        }
    }

    /* --- FIND BEST FINAL STATE --- */
    best_score = -FLT_MAX;
    best_final = 0;
    for (s = 0; s < S; s++) {
        if (log_v[s][T-1] > best_score) {
            best_score = log_v[s][T-1];
            best_final = s;
        }
    }

    /* --- TRACEBACK --- */
    path_out[T-1] = best_final;
    for (t = T-2; t >= 0; t--) {
        /*
         * Follow backpointers: the state at time t+1 tells us
         * which state at time t was its best predecessor.
         */
        path_out[t] = backptr[path_out[t+1]][t+1];
    }

    return best_score;  /* log-probability of decoded path */
}


/* ---- Example usage ---- */
#include <stdio.h>

int main(void)
{
    int   S = 3, T = 4;
    int   s, t;
    float log_v_path;
    int   path[MAX_TIME];

    static const char *STATE_NAMES[] = {"Still", "Walk", "Run"};

    /* Transition matrix (log domain) */
    float log_A[MAX_STATES][MAX_STATES] = {
        /* to: Still    Walk    Run  */
        { -0.2231f, -2.3026f, -2.3026f },  /* from Still: 0.8, 0.1, 0.1 */
        { -2.3026f, -0.2231f, -2.3026f },  /* from Walk */
        { -2.3026f, -2.3026f, -0.2231f },  /* from Run  */
    };

    /* Emission matrix B[state][time] (log domain) */
    float log_B[MAX_STATES][MAX_TIME] = {
        /* t=0       t=1       t=2       t=3   */
        { -0.3567f, -0.9163f, -0.6931f, -0.5108f },  /* Still: 0.7,0.4,0.5,0.6 */
        { -1.6094f, -0.9163f, -1.2040f, -1.2040f },  /* Walk:  0.2,0.4,0.3,0.3 */
        { -2.3026f, -1.6094f, -1.6094f, -2.3026f },  /* Run:   0.1,0.2,0.2,0.1 */
    };

    /* Initial probabilities (log domain): pi=[0.6, 0.3, 0.1] */
    float log_pi[MAX_STATES] = { -0.5108f, -1.2040f, -2.3026f };

    log_v_path = viterbi_decode(log_pi, log_A, log_B, S, T, path);

    printf("Decoded path: ");
    for (t = 0; t < T; t++) {
        printf("%s", STATE_NAMES[path[t]]);
        if (t < T-1) printf(" -> ");
    }
    printf("\nLog-probability: %f\n", log_v_path);

    return 0;
}
```

---

## 8. Dry Run: Additional Examples

### Mini-Example: 2-State HMM, T=3 (Small Trellis)

```
States: Still=0, Walk=1
A = [[0.9, 0.1],   # from Still
     [0.1, 0.9]]   # from Walk
B = [[0.7, 0.4, 0.2],   # Still emissions at t=0,1,2
     [0.3, 0.6, 0.8]]   # Walk emissions
pi = [0.5, 0.5]

Trellis (rendered small):

       t=0       t=1       t=2
       ───       ───       ───
Still  0.350     0.126     0.0227
       (init)     ▲           ▲
                  │           │
       0.5*0.7   max         max
                                │
Walk   0.150     0.081     0.0584
       (init)     ▲           ▲
       0.5*0.3   max         max

Step-by-step trace table:

t  s     predecessor  prev_v   A[prev][s]   prod      B[s][t]   v[s][t]   bp
─  ─────  ──────────   ──────   ──────────   ──────   ───────   ───────   ──
0  Still   -            -         -           -        0.7       0.350    -
0  Walk    -            -         -           -        0.3       0.150    -
1  Still   Still       0.350    0.9         0.315
           Walk        0.150    0.1         0.015
                                            ▲ MAX=0.315 -> *0.4 = 0.126   Still
1  Walk    Still       0.350    0.1         0.035
           Walk        0.150    0.9         0.135
                                            ▲ MAX=0.135 -> *0.6 = 0.081   Walk
2  Still   Still       0.126    0.9         0.1134
           Walk        0.081    0.1         0.0081
                                            ▲ MAX=0.1134 -> *0.2 = 0.0227 Still
2  Walk    Still       0.126    0.1         0.0126
           Walk        0.081    0.9         0.0729
                                            ▲ MAX=0.0729 -> *0.8 = 0.0584 Walk

Final: argmax v[:][2] = Walk (0.0584 > 0.0227)
Traceback: path[2]=Walk, path[1]=bp[Walk][2]=Walk, path[0]=bp[Walk][1]=Walk
Decoded: Walk -> Walk -> Walk

Despite tied initial pi, the strong Walk emissions at t=1,2 win out.
```

### Edge Case: Tied Probabilities (Multiple Optimal Paths)

```
Construct an HMM where two paths have identical Viterbi probability:

S=2, T=2, pi = [0.5, 0.5]
A = [[0.5, 0.5],
     [0.5, 0.5]]    (uniform: any transition equally likely)
B = [[0.5, 0.5],
     [0.5, 0.5]]    (uniform emissions)

Then ALL 4 paths have probability:
  0.5 (pi) * 0.5 (B[s0][0]) * 0.5 (A) * 0.5 (B[s1][1]) = 0.0625

Trellis:
  v[Still][0] = 0.25, v[Walk][0] = 0.25
  v[Still][1] = max(0.25*0.5, 0.25*0.5)*0.5 = 0.0625  -- TIE!
  v[Walk][1]  = max(0.25*0.5, 0.25*0.5)*0.5 = 0.0625

Tie-breaking strategy in code:
  if (score > best_score)          // strict ">" -> first predecessor wins
      best_score = score; best_prev = ss;

This gives DETERMINISTIC but ARBITRARY tie-breaking. Production
implementations may:
  - Tag the bp with a list of equally-good predecessors -> find ALL paths
  - Add tiny perturbation noise to break ties stochastically
  - Use lexicographic ordering on state index

Implication: when many paths tie, "the Viterbi path" is not unique;
report the count of optimal paths or fall back to forward-backward
to surface the uncertainty.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Viterbi commits to ONE path (joint MAP). When the   │
│ posterior is multimodal or has ties, that single    │
│ choice can be misleading. Use forward-backward for  │
│ marginal MAP or sampling for distributional output. │
└─────────────────────────────────────────────────────┘

### Comparison Table: Viterbi vs Forward-Backward

```
┌──────────────────┬────────────────────┬────────────────────┐
│ ASPECT           │ VITERBI            │ FORWARD-BACKWARD   │
├──────────────────┼────────────────────┼────────────────────┤
│ Aggregation      │ MAX                │ SUM                │
│ Output           │ Single best path   │ Marginal posterior │
│                  │ (joint MAP)        │ gamma[s][t]        │
│ Question         │ "What sequence?"   │ "P(state_t = s)?"  │
│ Time             │ O(S^2 * T)         │ O(S^2 * T)         │
│ Space            │ O(S * T) + bp      │ O(S * T)           │
│ Backpointers     │ Required           │ Not required       │
│ Future info used │ NO (at decision)   │ YES (smoothing)    │
│ Underflow?       │ Yes -> log domain  │ Yes -> normalize   │
│ Ties             │ Arbitrary winner   │ Spread mass evenly │
│ Use case         │ Hard classification│ Uncertainty est.,  │
│                  │ POS tagging,       │ Baum-Welch (EM),   │
│                  │ speech decoding    │ smoothed inference │
└──────────────────┴────────────────────┴────────────────────┘
```

### Example 2: Transitioning Activity

Suppose the accelerometer suddenly shows high motion at t=2. We change B to reflect this:

```
B (modified):
         t=0    t=1    t=2    t=3
Still:   0.7    0.6    0.1    0.2
Walk:    0.2    0.3    0.5    0.6
Run:     0.1    0.1    0.4    0.2

π = [0.6, 0.3, 0.1]

t=0:
  Still: 0.6*0.7 = 0.420  ←← BEST
  Walk:  0.3*0.2 = 0.060
  Run:   0.1*0.1 = 0.010

t=1 (high B[Still][1]=0.6 → Still still dominates):
  Still: 0.8*0.420*0.6 = 0.2016  ←← BEST
  Walk:  0.8*0.060*0.3 + small contributions = 0.0144
  Run:   similar, tiny

t=2 (B[Still][2]=0.1, B[Walk][2]=0.5, B[Run][2]=0.4 → motion!):
  Still: 0.2016*0.8*0.1 = 0.01613  (low emission penalizes this)
  Walk:  max(0.2016*0.1, 0.0144*0.8, ...) * 0.5
       = 0.0144*0.8 * 0.5 = 0.00576   <-- Walk starts competing
  Run:   0.2016*0.1*0.4 = 0.008064

  Actually: Still: 0.01613, Walk(from Still): 0.01008, Run(from Still): 0.008064

  NOTE: Even with motion, Still barely wins due to strong self-transition 0.8

t=3 (motion persists, B[Walk][3]=0.6):
  Walk will now win, having accumulated probability mass

Decoded path might be: Still → Still → Still → Walk
         (transition detected one step late — characteristic of strong self-loops)
```

### Example 3: Short Sequence T=2, All States Equal

```
π = [0.33, 0.33, 0.34]
A = uniform (A[s][s']=0.333 for all)
B:  t=0: [0.5, 0.3, 0.2]    t=1: [0.1, 0.6, 0.3]

t=0:
  Still: 0.33*0.5 = 0.165  ←← BEST at t=0
  Walk:  0.33*0.3 = 0.099
  Run:   0.34*0.2 = 0.068

t=1:
  Still: 0.333 * max(0.165, 0.099, 0.068) * 0.1
       = 0.333 * 0.165 * 0.1 = 0.00549
  Walk:  0.333 * 0.165 * 0.6 = 0.03296  ←← BEST (came from Still)
  Run:   0.333 * 0.165 * 0.3 = 0.01648

backptr[Walk][1] = Still

Decoded path: Still → Walk
(Correct: observation changed from favoring Still to favoring Walk)
```

---

## 9. Complexity Analysis

### Time Complexity

```
Initialization: O(S) — one assignment per state at t=0
Recurrence: O(S² × T) — for each of T steps, for each of S states,
                         search S predecessors
Traceback: O(T) — linear scan back through T steps

TOTAL: O(S² × T)

Production numbers:
  S=4, T=25 (1-second window at 25 Hz): 4² × 25 = 400 operations
  S=4, T=250 (10-second window):        4² × 250 = 4000 operations
  → Extremely fast on even embedded DSP
```

### Space Complexity

```
DP table: O(S × T) — S states × T time steps
Backpointer: O(S × T) — same size
Log probabilities: O(S × S) for A, O(S × T) for B

TOTAL: O(S × T)

Memory-optimized streaming version (when T is very long):
  - Only keep LAST column of DP table: O(S)
  - But then we CANNOT traceback!
  - Divide-and-conquer Viterbi: O(S × T) time, O(S × log T) space
```

### Comparison with Alternatives

| Algorithm | Time | Space | Output |
|---|---|---|---|
| Brute force | O(S^T) | O(T) | Best path |
| Viterbi | O(S² × T) | O(S × T) | Best path |
| Forward-backward | O(S² × T) | O(S × T) | All marginal posteriors |
| Beam search Viterbi | O(k × S × T) | O(k × T) | Approximate best path |

---

## 10. Follow-Up and Optimization

### 1. Beam Search Viterbi

For large S, keep only the top-k states at each step:

```
Instead of: for s in 0..S-1 (all S states)
Use:        beam = top_k states from previous step (k << S)

Reduces time from O(S²T) to O(k×S×T) — important when S=100+ (speech)
```

### 2. Scaling (Alternative to Log Domain)

Instead of log, scale the DP table at each step to prevent underflow:

```c
/* After computing viterbi[:,t], divide all by the max */
float scale_factor = max(viterbi[:,t]);
for (s in 0..S-1): viterbi[s][t] /= scale_factor;
log_total_scale += log(scale_factor);   /* accumulate for final log-prob */
```

This avoids log/exp and is faster on chips without FPU log support.

### 3. Viterbi vs Forward-Backward vs Stochastic Sampling

```
VITERBI:
  Finds: argmax_path P(path | observations)
  = The single MOST PROBABLE sequence
  Use when: you want a definitive answer ("user is walking")

FORWARD-BACKWARD:
  Computes: P(state_t = s | ALL observations) for each t, s
  = Marginal probability at each timestep
  Use when: you want uncertainty estimates ("70% likely walking")

STOCHASTIC SAMPLING (used in production firmware):
  Samples: a path from P(path | observations)
  = A random path, weighted by its posterior probability
  Use when: Monte Carlo integration, approximating distributions,
            estimating expected values over uncertainty

Why production uses stochastic sampling:
  1. Multiple samples → approximate the full posterior distribution
  2. Can estimate P(user walks > 5 min) by fraction of samples where this is true
  3. More robust to model mismatch than hard MAP decisions
  4. Naturally integrates over uncertainty (handles ambiguous observations)
```

### 4. Viterbi in Compressed Arithmetic (Embedded Optimization)

Production DSP code often uses Q-format fixed-point:

```c
/* Instead of float log, use Q8.24 fixed-point */
/* log(0.9) ≈ -0.10536 → in Q8.24: -1769472 */
int32_t log_A_fixed[S][S];  /* Q8.24 format */

/* Addition replaces multiply; max stays max */
int32_t score_fixed = log_v_fixed[ss][t-1] + log_A_fixed[ss][s];
```

---

## 11. Connection to Production Code

### `sns_ar_algo_stage2_inference.c`

The Viterbi structure maps directly to the stochastic sampler:

```c
/* ar_stochastic_sampler_top() runs the FORWARD pass:
 *
 * for each time step t:
 *   for each state s:
 *     past_message[s] = sum_{ss} p_forward[ss][t-1] * A[ss][s]
 *     alpha[s][t] = log_likelihood[s] + log(past_message[s])
 *
 * This is structurally identical to Viterbi, but uses SUM instead of MAX.
 * (Forward algorithm computes P(obs_0..t, state_t=s) summed over all paths,
 *  Viterbi computes the MAX path probability reaching state s at time t.)
 */
```

### Key Differences: Firmware vs Textbook

| Aspect | Textbook Viterbi | Production Firmware |
|---|---|---|
| Initial state | π[s] given | Uniform (all states equally likely initially) |
| Emissions | Pre-computed B[s][t] matrix | Computed online from classifier scores |
| Transition | Fixed A matrix | Fixed A, tuned: self=0.9, change=0.033 |
| Domain | Log probabilities | Log probabilities (to avoid underflow) |
| Decoding | Exact Viterbi | Stochastic sampling (Gibbs-like) |
| Output | Best path | Sampled path (for posterior estimation) |

### Hyperparameter Tuning: Self-Transition Probability

```
A[s][s] = 0.9 means: "once you detect an activity,
           it must persist for ~10 steps before changing"

Time constant ~ 1 / (1 - 0.9) = 10 steps
At 25 Hz: 10/25 = 0.4 seconds of "inertia"

If you see flickering classifications (Still→Walk→Still per frame),
INCREASE self-transition: 0.9 → 0.95 → 0.99

If transitions are detected too slowly,
DECREASE: 0.9 → 0.8 → 0.7
```

---

## 12. Interview Tips

1. **Always mention log domain** — interviewers testing HMM knowledge specifically look for this. "We use log-probabilities to prevent underflow for long sequences."

2. **Draw the trellis** — it shows you understand the DP structure, not just the math.

3. **Distinguish Viterbi from forward algorithm** — Viterbi uses MAX, forward uses SUM. Same structure, different aggregation.

4. **Traceback is not optional** — many candidates forget that storing backpointers is essential for recovering the path (not just the probability).

5. **Time complexity is O(S² × T)** — not O(S × T). The S² comes from checking all S predecessors for each of S states.

6. **Be ready for follow-up**: "How would you handle a new unseen state?" — answer: add a small uniform escape probability to the transition matrix.
