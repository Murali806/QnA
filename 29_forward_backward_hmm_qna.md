# Q29 — Forward-Backward Algorithm for HMM State Posteriors

**Difficulty:** Hard
**Source:** `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` — `ar_stochastic_sampler_top()` (forward pass) and the stochastic backward sampling pass
**Topic:** Dynamic Programming, Hidden Markov Models, Posterior Inference, Monte Carlo Sampling

---

## 1. Problem Statement

### Formal Definition

Given an HMM with S states, T observations, transition matrix A, and emission probabilities B[s][t], compute:

```
gamma[s][t] = P(state_t = s | obs_0, obs_1, ..., obs_{T-1})
```

This is the **smoothed posterior** — the probability that the hidden state at time t is s, given ALL observations (past AND future).

### Constraints

- 2 ≤ S ≤ 20 (embedded firmware)
- 1 ≤ T ≤ 1000
- Transition matrix: A[s][s] (self-loop), A[s][s'] (cross-state)
- Emission likelihoods: L[s][t] = P(obs_t | state=s) provided by the upstream classifier
- **Production variant:** instead of exact backward pass, use stochastic backward SAMPLING to approximate the posterior

### What is "Smoothing" vs "Filtering" vs "Decoding"?

```
FILTERING (forward only):
  alpha[s][t] = P(state_t=s | obs_0..obs_t)     ← only uses PAST
  = online processing, real-time feasible

SMOOTHING (forward-backward):
  gamma[s][t] = P(state_t=s | obs_0..obs_{T-1}) ← uses PAST + FUTURE
  = requires full sequence, post-hoc analysis

DECODING (Viterbi):
  path* = argmax_path P(path | obs_0..obs_{T-1}) ← single best joint sequence
  = finds the MAP sequence, not marginal posteriors

SAMPLING (stochastic backward):
  path ~ P(path | obs_0..obs_{T-1})              ← random sample from posterior
  = Monte Carlo approximation to full distribution
```

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌────────────────────────────────────────────────────────────────┐
│                FORWARD-BACKWARD HMM PIPELINE                   │
└────────────────────────────────────────────────────────────────┘

  Observations o_0..o_{T-1}, transition A, emissions L
           │
           ▼
  ┌──────────────────────┐                ┌──────────────────────┐
  │  FORWARD PASS  ──▶   │                │ BACKWARD PASS  ◀──   │
  │  alpha[s][t] =       │                │ beta[s][t] =         │
  │   L[s][t] *          │                │   sum_{ss}(          │
  │   sum_{ss}(          │                │    A[s][ss]*         │
  │    alpha[ss][t-1]*   │                │    L[ss][t+1]*       │
  │    A[ss][s])         │                │    beta[ss][t+1])    │
  │  base: alpha[s][0]=  │                │ base: beta[s][T-1]=1 │
  │     pi*L[s][0]       │                │                      │
  │  L-to-R sweep        │                │  R-to-L sweep        │
  └──────────────────────┘                └──────────────────────┘
            │                                       │
            ▼                                       ▼
            ┌───────────────────────────────────────┐
            │  POSTERIOR (smoothed)                 │
            │  gamma[s][t] = alpha[s][t]*beta[s][t] │
            │              ────────────────────     │
            │              sum_{ss} same product    │
            └───────────────────────────────────────┘
                                │
                                ▼
              Per-step posterior P(state_t = s | all obs)
              Use for: smoothing, Baum-Welch E-step,
                       confidence reporting, MCMC sampling
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Forward sums over all paths arriving at (s, t);     │
│ backward sums over all paths leaving (s, t).        │
│ Their elementwise product gives the marginal        │
│ probability of being in state s at time t given     │
│ both past and future evidence.                      │
└─────────────────────────────────────────────────────┘

### Trellis with Both alpha and beta Overlaid

```
States ▲                                    alpha sweep ──▶
       │                                    beta sweep  ◀──
Walk   ●═════════●═════════●═════════●
       │  α=0.3  │ α=0.44  │ α=0.77  │ α at each cell
       │  β=0.41 │ β=0.74  │ β=1.00  │ β at each cell
       │  γ=0.56 │ γ=0.69  │ γ=0.77  │ γ = α*β (normalized)
       │\       /│\       /│\       /│
       │ \     / │ \     / │ \     / │
       │  \   /  │  \   /  │  \   /  │
       │   \ /   │   \ /   │   \ /   │
       │    X    │    X    │    X    │
       │   / \   │   / \   │   / \   │
       │  /   \  │  /   \  │  /   \  │
       │ /     \ │ /     \ │ /     \ │
Still  ●═════════●═════════●═════════●
       │  α=0.7  │ α=0.56  │ α=0.23  │
       │  β=0.14 │ β=0.26  │ β=1.00  │
       │  γ=0.44 │ γ=0.31  │ γ=0.23  │
       │
       └─────────┴─────────┴─────────┴───▶ time
       t=0       t=1       t=2

LEGEND:
  alpha (forward)  flows left-to-right, accumulating PAST evidence
  beta  (backward) flows right-to-left, accumulating FUTURE evidence
  gamma = alpha * beta / Z     -- per-column normalization Z
```

### Step-by-Step Trace: Forward Pass (S=2, T=3 example)

```
t  s      sum_{ss}(p_fwd[ss][t-1]*A[ss][s])    L[s][t]   alpha[s][t]   norm
─  ─────  ─────────────────────────────────    ───────   ───────────   ─────
0  Still  (init: pi=0.5)                       0.7       0.350         /1.0
0  Walk   (init: pi=0.5)                       0.3       0.150
                                                          sum=0.500    p_fwd
                                                          /0.5         [0.7,0.3]
1  Still  0.7*0.9 + 0.3*0.1 = 0.66             0.4       0.264
1  Walk   0.7*0.1 + 0.3*0.9 = 0.34             0.6       0.204
                                                          sum=0.468    p_fwd
                                                          /0.468       [0.564,
                                                                        0.436]
2  Still  0.564*0.9 + 0.436*0.1 = 0.5513       0.2       0.1103
2  Walk   0.564*0.1 + 0.436*0.9 = 0.4487       0.8       0.3590
                                                          sum=0.4692   p_fwd
                                                          /0.4692      [0.235,
                                                                        0.765]
```

### Step-by-Step Trace: Backward Pass

```
t  s      sum_{ss}(A[s][ss]*L[ss][t+1]*beta[ss][t+1])     beta[s][t]
─  ─────  ────────────────────────────────────────────    ──────────
2  Still  (base)                                          1.000
2  Walk   (base)                                          1.000
1  Still  0.9*0.2*1 + 0.1*0.8*1 = 0.18 + 0.08             0.260
1  Walk   0.1*0.2*1 + 0.9*0.8*1 = 0.02 + 0.72             0.740
0  Still  0.9*0.4*0.260 + 0.1*0.6*0.740                   0.138
            = 0.0936 + 0.0444
0  Walk   0.1*0.4*0.260 + 0.9*0.6*0.740                   0.410
            = 0.0104 + 0.3996
```

### Sequence Diagram: Cell Update Order (T=3, S=2)

```
PHASE 1: Forward sweep (left to right)
  ┌──────────────────────────────────────┐
  │ t=0: init alpha[Still], alpha[Walk]  │
  │      normalize column                │
  │ t=1: read t=0 alphas + A             │
  │      compute alpha[s=Still],[s=Walk] │
  │      normalize column                │
  │ t=2: read t=1 alphas + A             │
  │      compute alpha at t=2            │
  │      normalize column                │
  └──────────────────────────────────────┘

PHASE 2: Backward sweep (right to left)
  ┌──────────────────────────────────────┐
  │ t=2: init beta[Still]=beta[Walk]=1   │
  │ t=1: read t=2 betas + A + L[:,2]     │
  │      compute beta[s=Still],[s=Walk]  │
  │ t=0: read t=1 betas + A + L[:,1]     │
  │      compute beta at t=0             │
  └──────────────────────────────────────┘

PHASE 3: Posterior gamma
  ┌──────────────────────────────────────┐
  │ for t in 0..T-1:                     │
  │   gamma[s][t] = alpha*beta           │
  │   normalize column to sum to 1       │
  └──────────────────────────────────────┘

Total cells touched: 2 * S * T (forward + backward) + S*T (gamma)
                   = O(S*T) memory, O(S^2 * T) time.
```

### Intuition: Why Do We Need Future Information?

Suppose you are reviewing a day's worth of sensor data. At time t=50, the sensor reading is ambiguous — could be Still or Walking. If you know that at t=51 through t=60 the user was clearly Running (high acceleration), you should revise your estimate at t=50 toward Walking (it is unlikely to go Still → Run with no Walking transition).

The **backward pass** propagates this future evidence backward in time, allowing each time step to incorporate information from ALL observations.

```
FORWARD message (alpha):     ──→ ──→ ──→ ──→
Carries information from PAST to PRESENT

BACKWARD message (beta):     ←── ←── ←── ←──
Carries information from FUTURE to PRESENT

Posterior = forward × backward (normalized):
  gamma[s][t] ∝ alpha[s][t] * beta[s][t]
```

### Use Cases

| Use Case | Algorithm | Why |
|---|---|---|
| Real-time activity detection | Forward (filtering) | No future data available |
| Post-hoc activity analysis | Forward-Backward (smoothing) | All data available |
| Activity recognition firmware | Forward + stochastic backward | Approximate posterior, low memory |
| Training HMM (Baum-Welch) | Forward-Backward | Needed for E-step |
| Fault diagnosis (historical) | Forward-Backward | Review complete logs |

---

## 3. The Forward Algorithm

### Definition

```
alpha[s][t] = P(obs_0, obs_1, ..., obs_t, state_t = s)
            = joint probability of all observations up to t
              AND being in state s at time t
```

Note: this is NOT yet normalized. We normalize to get the filtering distribution.

### Recurrence

```
BASE (t=0):
  alpha[s][0] = pi[s] * L[s][0]
  (initial prob × emission likelihood at t=0)

RECURRENCE (t>0):
  alpha[s][t] = L[s][t] * sum_{ss} ( alpha[ss][t-1] * A[ss][s] )
                  ↑                       ↑
             emission at t        sum over all predecessors ss:
                                  (probability mass at ss at t-1)
                                  × (transition ss → s)

The SUM (not MAX) distinguishes forward from Viterbi.
```

### Production Code Variant (Uniform Prior)

```c
/* ar_stochastic_sampler_top() — production forward pass */
/* t=0: no initial pi, treat all states equally (uniform) */
for (s = 0; s < S; s++) {
    alpha[s][0] = log_likelihood[s][0];   /* emission only */
}
normalize(alpha[:,0]);   /* divide by sum so it sums to 1 */

/* t>0: forward recurrence */
for (t = 1; t < T; t++) {
    for (s = 0; s < S; s++) {
        /* past_message = sum_{ss} p_forward[ss][t-1] * A[ss][s] */
        float past_msg = 0.0f;
        for (ss = 0; ss < S; ss++) {
            past_msg += p_forward[ss][t-1] * A[ss][s];
        }
        alpha[s][t] = log_likelihood[s][t] + log(past_msg);
        p_forward[s][t] = exp(alpha[s][t]);
    }
    normalize(p_forward[:,t]);   /* maintain numerical stability */
}
```

---

## 4. The Backward Algorithm

### Definition

```
beta[s][t] = P(obs_{t+1}, obs_{t+2}, ..., obs_{T-1} | state_t = s)
           = probability of all FUTURE observations
             given that state at time t is s
```

### Recurrence

```
BASE (t=T-1):
  beta[s][T-1] = 1.0  for all s
  (no future observations; probability is 1 regardless of state)

RECURRENCE (t = T-2 down to 0):
  beta[s][t] = sum_{ss} ( A[s][ss] * L[ss][t+1] * beta[ss][t+1] )
                            ↑             ↑              ↑
                       transition:     emission at    backward
                       s → ss          next step      message
                                       from ss

Goes BACKWARDS in time, from T-2 down to 0.
```

### Posterior (Smoothed)

```
gamma[s][t] = alpha[s][t] * beta[s][t]
              ─────────────────────────
              sum_{ss} alpha[ss][t] * beta[ss][t]

The denominator = P(all observations) = constant w.r.t. s
```

---

## 5. Visual Walkthrough

### Setup: S=2, T=3

```
States: Still=0, Walk=1

Transition:
  A[Still][Still] = 0.9,  A[Still][Walk] = 0.1
  A[Walk][Still]  = 0.1,  A[Walk][Walk]  = 0.9

Observation likelihoods L[state][time]:
  L[Still][0]=0.7, L[Still][1]=0.4, L[Still][2]=0.2
  L[Walk][0] =0.3, L[Walk][1] =0.6, L[Walk][2] =0.8

Initial (uniform): pi[Still]=0.5, pi[Walk]=0.5
```

### Forward Trellis (alpha values)

```
              t=0              t=1               t=2
              ────             ────              ────

             alpha             alpha             alpha
Still=0  0.5*0.7=0.350  ────→ [computed]  ────→ [computed]
             ╲  ╲               ╲  ╲               ╲
              ╲0.1             0.1╲ 0.9            ...
               ╲  0.9              ╲
Walk=1   0.5*0.3=0.150  ────→ [computed]  ────→ [computed]

Arrow labels: left arrow = self-transition (0.9)
              crossing arrow = cross-transition (0.1)
              then multiply by L[s][t]

Normalization constant at t=0: 0.350 + 0.150 = 0.500
  p_forward[Still][0] = 0.350 / 0.500 = 0.700
  p_forward[Walk][0]  = 0.150 / 0.500 = 0.300
```

### Step-by-Step Forward Computation

```
==== t=0 (uniform prior) ====

  alpha[Still][0] = L[Still][0] = 0.7
  alpha[Walk][0]  = L[Walk][0]  = 0.3
  sum = 1.0
  p_forward[Still][0] = 0.7,  p_forward[Walk][0] = 0.3

==== t=1 ====

  past_message for Still:
    = p_fwd[Still][0] * A[Still][Still]  +  p_fwd[Walk][0] * A[Walk][Still]
    = 0.7 * 0.9                          +  0.3 * 0.1
    = 0.63 + 0.03 = 0.66

  past_message for Walk:
    = p_fwd[Still][0] * A[Still][Walk]   +  p_fwd[Walk][0] * A[Walk][Walk]
    = 0.7 * 0.1                          +  0.3 * 0.9
    = 0.07 + 0.27 = 0.34

  alpha[Still][1] = L[Still][1] * past_msg[Still] = 0.4 * 0.66 = 0.264
  alpha[Walk][1]  = L[Walk][1]  * past_msg[Walk]  = 0.6 * 0.34 = 0.204

  sum = 0.264 + 0.204 = 0.468
  p_forward[Still][1] = 0.264 / 0.468 = 0.5641
  p_forward[Walk][1]  = 0.204 / 0.468 = 0.4359

==== t=2 ====

  past_message for Still:
    = p_fwd[Still][1] * 0.9  +  p_fwd[Walk][1] * 0.1
    = 0.5641 * 0.9           +  0.4359 * 0.1
    = 0.5077 + 0.04359 = 0.5513

  past_message for Walk:
    = p_fwd[Still][1] * 0.1  +  p_fwd[Walk][1] * 0.9
    = 0.5641 * 0.1           +  0.4359 * 0.9
    = 0.05641 + 0.3923 = 0.4487

  alpha[Still][2] = L[Still][2] * 0.5513 = 0.2 * 0.5513 = 0.11026
  alpha[Walk][2]  = L[Walk][2]  * 0.4487 = 0.8 * 0.4487 = 0.35896

  sum = 0.11026 + 0.35896 = 0.46922
  p_forward[Still][2] = 0.11026 / 0.46922 = 0.2350
  p_forward[Walk][2]  = 0.35896 / 0.46922 = 0.7650

FORWARD PASS SUMMARY:
  t=0: p_fwd = [0.700, 0.300]   (Still more likely at t=0)
  t=1: p_fwd = [0.564, 0.436]   (Still still leads but Walk growing)
  t=2: p_fwd = [0.235, 0.765]   (Walk now dominant — high emission)
```

### Backward Pass (Exact)

```
==== t=2 (base case) ====
  beta[Still][2] = 1.0
  beta[Walk][2]  = 1.0

==== t=1 ====
  beta[Still][1] = sum_{ss} A[Still][ss] * L[ss][2] * beta[ss][2]
                 = A[Still][Still]*L[Still][2]*1 + A[Still][Walk]*L[Walk][2]*1
                 = 0.9*0.2*1 + 0.1*0.8*1
                 = 0.18 + 0.08 = 0.26

  beta[Walk][1]  = A[Walk][Still]*L[Still][2]*1 + A[Walk][Walk]*L[Walk][2]*1
                 = 0.1*0.2*1 + 0.9*0.8*1
                 = 0.02 + 0.72 = 0.74

==== t=0 ====
  beta[Still][0] = A[Still][Still]*L[Still][1]*beta[Still][1]
                 + A[Still][Walk] *L[Walk][1] *beta[Walk][1]
                 = 0.9*0.4*0.26 + 0.1*0.6*0.74
                 = 0.09360 + 0.04440 = 0.1380

  beta[Walk][0]  = A[Walk][Still]*L[Still][1]*beta[Still][1]
                 + A[Walk][Walk] *L[Walk][1] *beta[Walk][1]
                 = 0.1*0.4*0.26 + 0.9*0.6*0.74
                 = 0.01040 + 0.39960 = 0.4100

BACKWARD PASS SUMMARY:
  t=2: beta = [1.000, 1.000]
  t=1: beta = [0.260, 0.740]
  t=0: beta = [0.138, 0.410]
```

### Posterior (Smoothed) Computation

```
gamma[s][t] = alpha_unnorm[s][t] * beta[s][t]  (then normalize)

Note: here alpha_unnorm uses the UNNORMALIZED forward values
      (cumulative probabilities, not per-step normalized)

Let's use the normalized p_forward * likelihood product approach:

gamma[s][t] ∝ p_forward[s][t] * beta[s][t]

t=0:
  gamma_unnorm[Still][0] = 0.700 * 0.138 = 0.09660
  gamma_unnorm[Walk][0]  = 0.300 * 0.410 = 0.12300
  sum = 0.2196
  gamma[Still][0] = 0.09660 / 0.2196 = 0.4399
  gamma[Walk][0]  = 0.12300 / 0.2196 = 0.5601

t=1:
  gamma_unnorm[Still][1] = 0.5641 * 0.260 = 0.14667
  gamma_unnorm[Walk][1]  = 0.4359 * 0.740 = 0.32257
  sum = 0.4692
  gamma[Still][1] = 0.14667 / 0.4692 = 0.3126
  gamma[Walk][1]  = 0.32257 / 0.4692 = 0.6874

t=2:
  gamma_unnorm[Still][2] = 0.2350 * 1.000 = 0.2350
  gamma_unnorm[Walk][2]  = 0.7650 * 1.000 = 0.7650
  sum = 1.0 (already normalized because beta=1 at T-1)
  gamma[Still][2] = 0.2350
  gamma[Walk][2]  = 0.7650

POSTERIOR SUMMARY (smoothed):
  t=0: P(Still)=0.44, P(Walk)=0.56
  t=1: P(Still)=0.31, P(Walk)=0.69
  t=2: P(Still)=0.24, P(Walk)=0.77

Compare to FORWARD-ONLY (filtering):
  t=0: P(Still)=0.70, P(Walk)=0.30   ← very different at t=0!
  t=1: P(Still)=0.56, P(Walk)=0.44
  t=2: P(Still)=0.24, P(Walk)=0.77   ← same (no future after T-1)

The backward pass moved probability mass TOWARD WALK at t=0 and t=1
because knowing that future observations strongly favored Walk,
we now believe the user was likely already walking earlier.
```

---

## 6. Stochastic Backward Sampling (Production Variant)

### Why Sampling Instead of Exact Backward?

```
EXACT backward: requires storing beta[S][T] — O(S×T) memory
SAMPLING:       requires only O(S) memory — sequential, streaming

For embedded DSP (ADSP), memory is precious.
Storing a full beta table for T=250, S=4 = 1000 floats = 4KB
  → feasible, but sampling has other advantages

STATISTICAL ADVANTAGES of sampling:
  1. Generates diverse paths — captures multi-modal distributions
  2. Can run multiple chains → Monte Carlo estimate of full posterior
  3. Naturally accounts for uncertainty (vs hard MAP decision)
  4. Can estimate quantities like P(Walk > 5 consecutive steps)
     by simply counting samples
```

### The Sampling Algorithm

```
STOCHASTIC BACKWARD SAMPLING:

1. Run full forward pass → store p_forward[S][T]

2. At t=T-1:
   state[T-1] = sample from categorical(p_forward[:,T-1])

3. For t = T-2 down to 0:
   Compute unnormalized backward scores:
     score[s] = p_forward[s][t] * A[s][state[t+1]]
                    ↑                      ↑
                forward prob       transition to the
                at time t          state we ALREADY sampled
                                   at time t+1

   Normalize: score[s] /= sum(score)
   state[t] = sample from categorical(score)

4. Return sampled path: state[0], state[1], ..., state[T-1]
```

### Why This Works: Posterior Factorization

```
P(state_0..T-1 | obs) = P(state_{T-1} | obs)
                       × P(state_{T-2} | state_{T-1}, obs)
                       × P(state_{T-3} | state_{T-2}, state_{T-1}, obs)
                       × ...

Due to the Markov property:
  P(state_t | state_{t+1}, ..., state_{T-1}, obs)
  = P(state_t | state_{t+1}, obs_0..obs_t)
                    ↑
              only need the NEXT sampled state + forward info up to t

This is exactly what our score computes:
  score[s] ∝ p_forward[s][t] * A[s][state[t+1]]
           = P(obs_0..t, state_t=s) * P(state_{t+1} | state_t=s)
           ∝ P(state_t=s | obs_0..t, state_{t+1})
```

### Worked Example: Stochastic Backward Sampling

```
Using the S=2, T=3 example from above.

FORWARD PASS (already computed):
  p_forward[:,0] = [0.700, 0.300]
  p_forward[:,1] = [0.564, 0.436]
  p_forward[:,2] = [0.235, 0.765]

BACKWARD SAMPLING:

---- t=2: sample from p_forward[:,2] ----
  p_forward[:,2] = [0.235, 0.765]
  Suppose random draw gives: state[2] = Walk (1)  (76.5% chance)

---- t=1: compute score given state[2]=Walk ----
  score[Still] = p_fwd[Still][1] * A[Still][Walk]
               = 0.564 * 0.1 = 0.0564

  score[Walk]  = p_fwd[Walk][1]  * A[Walk][Walk]
               = 0.436 * 0.9 = 0.3924

  sum = 0.4488
  P(Still at t=1 | sampled Walk at t=2) = 0.0564 / 0.4488 = 0.1257
  P(Walk  at t=1 | sampled Walk at t=2) = 0.3924 / 0.4488 = 0.8743

  Suppose random draw gives: state[1] = Walk (1)  (87.4% chance)

---- t=0: compute score given state[1]=Walk ----
  score[Still] = p_fwd[Still][0] * A[Still][Walk]
               = 0.700 * 0.1 = 0.0700

  score[Walk]  = p_fwd[Walk][0]  * A[Walk][Walk]
               = 0.300 * 0.9 = 0.2700

  sum = 0.3400
  P(Still at t=0 | Walk at t=1) = 0.0700 / 0.3400 = 0.2059
  P(Walk  at t=0 | Walk at t=1) = 0.2700 / 0.3400 = 0.7941

  Suppose random draw gives: state[0] = Walk (1)  (79.4% chance)

SAMPLED PATH: Walk → Walk → Walk

This path is consistent: observations strongly favor Walk at all 3 steps,
and strong self-transition (0.9) makes Walk→Walk→Walk highly probable.
```

### Sampling Distribution Visualization

```
If we run 1000 samples from the stochastic backward pass, we expect:

Paths and their approximate frequencies (for this example):
  Still→Still→Still:  very rare (low emission for Still at t=2)
  Still→Still→Walk:   rare
  Still→Walk→Walk:    moderate (~8%)
  Walk→Still→Walk:    very rare (penalized by two 0.1 transitions)
  Walk→Walk→Walk:     most common (~55%)
  Walk→Walk→Still:    rare
  Walk→Still→Still:   very rare
  Still→Walk→Still:   very rare

The distribution reflects:
  1. Observations pulling toward Walk at t=1,2 (high L[Walk])
  2. Still plausible at t=0 (L[Still][0]=0.7 > L[Walk][0]=0.3)
  3. Strong self-transitions discouraging state changes
```

---

## 7. Annotated Solution

### Python: Full Forward-Backward (Exact)

```python
import numpy as np

def forward_backward(L, A, pi=None):
    """
    Forward-backward algorithm for HMM state posteriors.

    Args:
        L:   array shape (S, T) — emission likelihoods L[state][time]
        A:   array shape (S, S) — transition matrix A[from][to]
        pi:  array shape (S,)   — initial state probs (None = uniform)

    Returns:
        gamma:   shape (S, T) — posterior P(state_t=s | all obs)
        alpha:   shape (S, T) — forward probabilities (unnormalized cumulative)
        beta:    shape (S, T) — backward probabilities
        log_likelihood: log P(all observations)
    """
    S, T = L.shape

    # Use uniform initial if not provided
    if pi is None:
        pi = np.ones(S) / S

    # ==============================
    # FORWARD PASS
    # ==============================
    alpha = np.zeros((S, T))
    scales = np.zeros(T)    # scaling factors for numerical stability

    # t=0: initialize
    alpha[:, 0] = pi * L[:, 0]
    scales[0] = alpha[:, 0].sum()
    alpha[:, 0] /= scales[0]   # normalize to prevent underflow

    # t=1..T-1: recurrence
    for t in range(1, T):
        for s in range(S):
            # Sum over all predecessors
            # alpha[ss][t-1] * A[ss][s] for each ss
            alpha[s, t] = L[s, t] * np.dot(alpha[:, t-1], A[:, s])
            # A[:, s] is column s of A = transition probabilities INTO state s

        scales[t] = alpha[:, t].sum()
        alpha[:, t] /= scales[t]   # normalize

    # Log-likelihood = sum of log scale factors
    log_likelihood = np.sum(np.log(scales))

    # ==============================
    # BACKWARD PASS
    # ==============================
    beta = np.zeros((S, T))

    # t=T-1: base case
    beta[:, T-1] = 1.0

    # t=T-2..0: recurrence (going backwards)
    for t in range(T-2, -1, -1):
        for s in range(S):
            # beta[s][t] = sum_{ss} A[s][ss] * L[ss][t+1] * beta[ss][t+1]
            # A[s, :] is row s of A = transitions FROM state s
            beta[s, t] = np.dot(A[s, :] * L[:, t+1], beta[:, t+1])

        # Scale beta by same factor used in forward pass to keep consistent
        beta[:, t] /= scales[t+1]

    # ==============================
    # POSTERIOR (SMOOTHED)
    # ==============================
    # gamma[s][t] ∝ alpha[s][t] * beta[s][t]
    gamma = alpha * beta
    # Normalize each time step
    gamma /= gamma.sum(axis=0, keepdims=True)   # shape (S, T), normalized per column

    return gamma, alpha, beta, log_likelihood


def stochastic_backward_sample(p_forward, A, rng=None):
    """
    Stochastic backward sampling given pre-computed forward pass.
    Used in production firmware (ar_stochastic_sampler_bottom).

    Args:
        p_forward: shape (S, T) — normalized forward probabilities
                   (p_forward[:, t] sums to 1 for each t)
        A:         shape (S, S) — transition matrix A[from][to]
        rng:       numpy random generator (for reproducibility)

    Returns:
        path: list of T state indices — one sample from the posterior
    """
    if rng is None:
        rng = np.random.default_rng()

    S, T = p_forward.shape
    path = np.zeros(T, dtype=int)

    # ---- Sample at t=T-1 from the forward distribution ----
    # p_forward[:, T-1] IS the smoothed posterior at the final step
    # (there's no future, so forward = posterior at the last step)
    path[T-1] = rng.choice(S, p=p_forward[:, T-1])

    # ---- Backward sampling: t=T-2 down to 0 ----
    for t in range(T-2, -1, -1):
        next_state = path[t+1]

        # Unnormalized score:
        #   score[s] = p_forward[s][t] * A[s][next_state]
        # Explanation:
        #   p_forward[s][t] ∝ P(obs_0..t, state_t=s)
        #   A[s][next_state] = P(state_{t+1}=next_state | state_t=s)
        #   Product ∝ P(state_t=s | obs_0..t, state_{t+1}=next_state)
        scores = p_forward[:, t] * A[:, next_state]
        # A[:, next_state] = column next_state of A = P(next_state | each source state)

        # Normalize to get valid probability distribution
        scores_sum = scores.sum()
        if scores_sum > 0:
            scores /= scores_sum
        else:
            scores = np.ones(S) / S   # fallback: uniform (shouldn't happen)

        path[t] = rng.choice(S, p=scores)

    return path.tolist()


# ==============================
# DEMO
# ==============================
if __name__ == "__main__":
    STATE_NAMES = ["Still", "Walk"]
    S, T = 2, 3

    # Transition matrix
    A = np.array([
        [0.9, 0.1],   # from Still
        [0.1, 0.9],   # from Walk
    ])

    # Emission likelihoods L[state][time]
    L = np.array([
        [0.7, 0.4, 0.2],   # Still
        [0.3, 0.6, 0.8],   # Walk
    ])

    # Run forward-backward
    gamma, alpha, beta, logL = forward_backward(L, A, pi=None)

    print("=== Forward-Backward Results ===\n")
    print("Posterior gamma[s][t] = P(state_t=s | all obs):")
    print(f"{'':10}", end="")
    for t in range(T): print(f"  t={t}  ", end="")
    print()
    for s in range(S):
        print(f"{STATE_NAMES[s]:<10}", end="")
        for t in range(T): print(f"  {gamma[s,t]:.4f}", end="")
        print()

    print(f"\nLog P(observations) = {logL:.4f}")
    print(f"Most likely state at each step: "
          + " -> ".join(STATE_NAMES[np.argmax(gamma[:, t])] for t in range(T)))

    print("\n=== Stochastic Backward Sampling (10 samples) ===")
    # Need normalized forward probs
    p_fwd = alpha.copy()   # already normalized during forward pass

    rng = np.random.default_rng(seed=42)
    for i in range(10):
        path = stochastic_backward_sample(p_fwd, A, rng=rng)
        path_str = " -> ".join(STATE_NAMES[s] for s in path)
        print(f"  Sample {i+1}: {path_str}")

    print("\n=== Marginal MAP vs Viterbi comparison ===")
    # Marginal MAP: argmax at each t independently
    mmap_path = [np.argmax(gamma[:, t]) for t in range(T)]
    print(f"Marginal MAP (FB): "
          + " -> ".join(STATE_NAMES[s] for s in mmap_path))
    # (Viterbi would be imported from Q28 solution)
```

### C Implementation (Embedded Firmware Style)

```c
/*
 * forward_backward.c — Forward-backward for HMM state posteriors
 *
 * Implements:
 *   ar_stochastic_sampler_top()   → forward pass  (normalized)
 *   ar_stochastic_sampler_bottom() → backward sampling
 *
 * Memory layout matches production firmware constraints.
 */

#include <stdint.h>
#include <math.h>
#include <string.h>
#include <stdio.h>

#define MAX_STATES  8
#define MAX_TIME    256

/* Simple linear congruential RNG for embedded use */
static uint32_t _rng_state = 0xDEADBEEF;
static float rng_float(void) {
    _rng_state = _rng_state * 1664525u + 1013904223u;
    return (float)(_rng_state >> 8) / (float)(1 << 24);
}

/* Categorical sample: given probs[S] (normalized), return sampled index */
static int categorical_sample(const float *probs, int S) {
    float u = rng_float();
    float cumsum = 0.0f;
    int s;
    for (s = 0; s < S-1; s++) {
        cumsum += probs[s];
        if (u < cumsum) return s;
    }
    return S-1;   /* last state (handles rounding) */
}

/**
 * forward_pass - Run forward algorithm, store normalized forward probs.
 *
 * @param L          [in]  emission likelihoods, shape [S][T]
 * @param A          [in]  transition matrix A[from][to], shape [S][S]
 * @param S          [in]  number of states
 * @param T          [in]  number of time steps
 * @param p_forward  [out] normalized forward probs, shape [S][T]
 */
void forward_pass(
    const float L[MAX_STATES][MAX_TIME],
    const float A[MAX_STATES][MAX_STATES],
    int S, int T,
    float p_forward[MAX_STATES][MAX_TIME])
{
    int s, ss, t;
    float sum;

    /* t=0: initialize with emission only (uniform prior) */
    sum = 0.0f;
    for (s = 0; s < S; s++) {
        p_forward[s][0] = L[s][0];   /* uniform prior: pi[s]=1/S cancels in normalization */
        sum += p_forward[s][0];
    }
    /* Normalize at t=0 */
    for (s = 0; s < S; s++) {
        p_forward[s][0] /= sum;
    }

    /* t=1..T-1: forward recurrence */
    for (t = 1; t < T; t++) {
        sum = 0.0f;
        for (s = 0; s < S; s++) {
            /* past_message = sum_{ss} p_forward[ss][t-1] * A[ss][s] */
            float past_msg = 0.0f;
            for (ss = 0; ss < S; ss++) {
                past_msg += p_forward[ss][t-1] * A[ss][s];
                /* A[ss][s] = probability of transition from ss to s */
            }
            /* Multiply by emission likelihood for state s at time t */
            p_forward[s][t] = L[s][t] * past_msg;
            sum += p_forward[s][t];
        }
        /* Normalize at each time step to prevent underflow */
        for (s = 0; s < S; s++) {
            p_forward[s][t] /= sum;
        }
    }
}

/**
 * stochastic_backward_sample - Sample a state path from the posterior.
 * Uses pre-computed forward probabilities.
 *
 * @param p_forward  [in]  normalized forward probs from forward_pass()
 * @param A          [in]  transition matrix A[from][to]
 * @param S          [in]  number of states
 * @param T          [in]  number of time steps
 * @param path_out   [out] sampled state sequence, shape [T]
 */
void stochastic_backward_sample(
    const float p_forward[MAX_STATES][MAX_TIME],
    const float A[MAX_STATES][MAX_STATES],
    int S, int T,
    int path_out[MAX_TIME])
{
    int s, t, next_state;
    float scores[MAX_STATES];
    float sum;

    /* Sample at t=T-1 from marginal forward distribution */
    /* (the forward prob at the last step IS the smoothed posterior) */
    path_out[T-1] = categorical_sample(p_forward[0] + (T-1)*0,
                                        /* trick: pass column T-1 */
                                        S);
    /* Cleaner: build a temp array for the last column */
    {
        float last_col[MAX_STATES];
        for (s = 0; s < S; s++) last_col[s] = p_forward[s][T-1];
        path_out[T-1] = categorical_sample(last_col, S);
    }

    /* Backward sampling: t=T-2 down to 0 */
    for (t = T-2; t >= 0; t--) {
        next_state = path_out[t+1];   /* the state we sampled at t+1 */
        sum = 0.0f;

        for (s = 0; s < S; s++) {
            /*
             * score[s] = p_forward[s][t] * A[s][next_state]
             *
             * Proportional to P(state_t=s | obs_0..t, state_{t+1}=next_state)
             * The transition A[s][next_state] connects our candidate state s
             * to the state we already committed to at t+1.
             */
            scores[s] = p_forward[s][t] * A[s][next_state];
            sum += scores[s];
        }

        /* Normalize to get valid probability distribution */
        if (sum > 0.0f) {
            for (s = 0; s < S; s++) scores[s] /= sum;
        } else {
            for (s = 0; s < S; s++) scores[s] = 1.0f / S;  /* fallback */
        }

        path_out[t] = categorical_sample(scores, S);
    }
}

/* ---- Test ---- */
int main(void) {
    int S=2, T=3;
    int s, t, i;
    static const char *NAMES[] = {"Still","Walk"};

    float A[MAX_STATES][MAX_STATES] = {
        {0.9f, 0.1f},   /* from Still */
        {0.1f, 0.9f},   /* from Walk  */
    };
    float L[MAX_STATES][MAX_TIME] = {
        {0.7f, 0.4f, 0.2f},   /* Still */
        {0.3f, 0.6f, 0.8f},   /* Walk  */
    };

    float p_fwd[MAX_STATES][MAX_TIME];
    int   path[MAX_TIME];

    forward_pass(L, A, S, T, p_fwd);

    printf("Forward probabilities:\n");
    for (t=0; t<T; t++) {
        printf("  t=%d: Still=%.4f  Walk=%.4f\n", t, p_fwd[0][t], p_fwd[1][t]);
    }

    printf("\nStochastic backward samples:\n");
    for (i=0; i<10; i++) {
        stochastic_backward_sample(p_fwd, A, S, T, path);
        printf("  Sample %2d: ", i+1);
        for (t=0; t<T; t++) printf("%s%s", NAMES[path[t]], t<T-1?" -> ":"");
        printf("\n");
    }
    return 0;
}
```

---

## 8. Dry Run: Additional Examples

### Mini-Example: Independent 2-State HMM, T=3

```
Setup chosen so the math is round: equal pi, opposing emission patterns.

S=2 (Still=0, Walk=1), T=3
A = [[0.5, 0.5], [0.5, 0.5]]   (uniform — no temporal preference)
L = [[0.9, 0.5, 0.1],          # Still emissions
     [0.1, 0.5, 0.9]]          # Walk emissions
pi = [0.5, 0.5]

FORWARD (with normalization):
  t=0: alpha = pi*L[:,0] = [0.45, 0.05]  -> norm /0.50 -> [0.9, 0.1]
  t=1: alpha[Still] = 0.5 * (0.9*0.5 + 0.1*0.5) = 0.5 * 0.5 = 0.25
       alpha[Walk]  = 0.5 * (0.9*0.5 + 0.1*0.5) = 0.5 * 0.5 = 0.25
       norm /0.50 -> p_fwd = [0.5, 0.5]    (uniform A erases past)
  t=2: alpha[Still] = 0.1 * (0.5*0.5 + 0.5*0.5) = 0.1 * 0.5 = 0.05
       alpha[Walk]  = 0.9 * (0.5*0.5 + 0.5*0.5) = 0.9 * 0.5 = 0.45
       norm /0.50 -> p_fwd = [0.1, 0.9]

BACKWARD (unnormalized):
  t=2: beta = [1, 1]
  t=1: beta[Still] = 0.5*0.1*1 + 0.5*0.9*1 = 0.05 + 0.45 = 0.50
       beta[Walk]  = 0.5*0.1*1 + 0.5*0.9*1 = 0.50 (same — uniform A)
  t=0: beta[Still] = 0.5*0.5*0.50 + 0.5*0.5*0.50 = 0.25
       beta[Walk]  = 0.5*0.5*0.50 + 0.5*0.5*0.50 = 0.25

POSTERIOR (gamma = alpha * beta, then normalize columns):
  t=0:  [0.9*0.25, 0.1*0.25] = [0.225, 0.025] -> [0.9, 0.1]
  t=1:  [0.5*0.5,  0.5*0.5 ] = [0.25, 0.25 ]  -> [0.5, 0.5]
  t=2:  [0.1*1.0,  0.9*1.0 ] = [0.1, 0.9]     -> [0.1, 0.9]

INTERPRETATION:
  Because A is uniform, gamma simply mirrors the emission pattern.
  The smoothed posterior at t=1 is genuinely 50/50 -- ambiguous.
```

### Edge Case: Numerical Underflow at Long Sequences

```
PROBLEM: products of probabilities collapse to 0 in float32.

Consider T=300 with most emissions ~ 0.1:
  alpha[s][t] ~ 0.5 * 0.1^t
  At t=40:  0.1^40 = 1e-40   <-- below float32 min (1.18e-38)
  All alpha values become exactly 0.0
  Gamma denominator (sum of alpha*beta) = 0/0 = NaN -> CORRUPTION

RESCUE STRATEGY 1: Per-column rescaling (used in production)
  After computing alpha[:,t], divide by sum so column sums to 1:
     scale[t] = sum(alpha[:,t])
     alpha[:,t] /= scale[t]
     log_likelihood += log(scale[t])    # accumulate log-likelihood
  Then beta is rescaled by the SAME scale[t] in lockstep.
  Gamma is invariant to per-column scaling -> identical answer.

RESCUE STRATEGY 2: Pure log-domain (more careful)
  Work entirely with log alpha and log beta.
  Forward sum becomes: log alpha[s][t] = log L[s][t]
                                       + logsumexp_{ss}(
                                           log alpha[ss][t-1]
                                         + log A[ss][s])
  logsumexp(x) = max(x) + log(sum(exp(x - max(x))))
  More expensive (one log+exp per node), but numerically pristine.

PRODUCTION FIRMWARE choice:
  Per-column rescaling is faster (no log/exp on hot path) and
  loses no precision because the ratio gamma[s][t] / sum is what
  matters, and ratios are scale-invariant.

EXAMPLE OF UNDERFLOW PROTECTION:
  T=300, S=4, raw probs underflow at t~80.
  Rescaled: alpha sums to 1.0 every step; log_likelihood accumulates
  to -650 (perfectly representable as float32).
  Net answer: identical gamma, no NaN.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Per-step rescaling is mathematically equivalent to  │
│ working in the log domain for posterior computation │
│ but is dramatically faster on hardware without log  │
│ accelerators -- the log_likelihood is recovered as  │
│ the sum of log(scale[t]) across all timesteps.      │
└─────────────────────────────────────────────────────┘

### Comparison Table: Forward-Backward vs Forward-Only

```
┌────────────────────┬─────────────────────┬─────────────────────┐
│ ASPECT             │ FORWARD-ONLY        │ FORWARD-BACKWARD    │
│                    │ (filtering)         │ (smoothing)         │
├────────────────────┼─────────────────────┼─────────────────────┤
│ Output             │ P(s_t | obs_0..t)   │ P(s_t | obs_0..T-1) │
│ Uses future info?  │ NO                  │ YES                 │
│ When applicable    │ Real-time, online   │ Post-hoc, offline   │
│ Latency            │ 0 (causal)          │ Full sequence wait  │
│ Memory             │ O(S) streaming      │ O(S * T) full       │
│                    │ O(S * T) if log     │                     │
│ Time               │ O(S^2 * T)          │ O(S^2 * T)          │
│                    │ (one pass)          │ (two passes)        │
│ Accuracy           │ Lower (no future    │ Higher (smooths     │
│                    │ context)            │ ambiguous regions)  │
│ Use cases          │ Live activity       │ Post-hoc replay,    │
│                    │ classification,     │ Baum-Welch (EM),    │
│                    │ Kalman filtering,   │ confidence reports, │
│                    │ streaming inference │ MCMC sampling base  │
│ Typical mistake    │ Reports spurious    │ N/A (smoothed)      │
│                    │ transitions at      │                     │
│                    │ ambiguous moments   │                     │
└────────────────────┴─────────────────────┴─────────────────────┘
```

### Example 2: Abrupt State Change

```
S=2 (Still=0, Walk=1), T=4
A = [[0.9, 0.1], [0.1, 0.9]]  (strong self-loops)

Likelihoods:
  t=0: L=[0.8, 0.2]   → strong Still signal
  t=1: L=[0.7, 0.3]   → still Still
  t=2: L=[0.1, 0.9]   → strong Walk signal
  t=3: L=[0.05,0.95]  → very strong Walk

FORWARD PASS (normalized):
  t=0: [0.80, 0.20]   (Still dominates)
  t=1: [0.84, 0.16]   (self-loop reinforces Still)
  t=2: [0.13, 0.87]   (Walk emission flips the distribution)
  t=3: [0.01, 0.99]   (Walk overwhelmingly dominant)

BACKWARD PASS (beta, unnormalized, scaled):
  t=3: [1.000, 1.000]
  t=2: beta[Still][2] = 0.9*0.05*1 + 0.1*0.95*1 = 0.045+0.095 = 0.140
       beta[Walk][2]  = 0.1*0.05*1 + 0.9*0.95*1 = 0.005+0.855 = 0.860
  t=1: beta[Still][1] = 0.9*0.1*0.140 + 0.1*0.9*0.860
                      = 0.01260 + 0.07740 = 0.09000
       beta[Walk][1]  = 0.1*0.1*0.140 + 0.9*0.9*0.860
                      = 0.00140 + 0.69660 = 0.69800
  t=0: beta[Still][0] = 0.9*0.7*0.09000 + 0.1*0.3*0.69800
                      = 0.05670 + 0.02094 = 0.07764
       beta[Walk][0]  = 0.1*0.7*0.09000 + 0.9*0.3*0.69800
                      = 0.00630 + 0.18846 = 0.19476

POSTERIOR gamma (unnorm = alpha * beta, then normalize):
  t=0: [0.80*0.07764, 0.20*0.19476] = [0.06211, 0.03895] → [0.615, 0.385]
  t=1: [0.84*0.090,   0.16*0.698  ] = [0.07560, 0.11168] → [0.404, 0.596]
  t=2: [0.13*0.140,   0.87*0.860  ] = [0.01820, 0.74820] → [0.024, 0.976]
  t=3: [0.01*1.000,   0.99*1.000  ] = [0.01000, 0.99000] → [0.010, 0.990]

Key insight: At t=1, the smoothed posterior gives Walk=0.596,
whereas the filtered (forward-only) posterior gave Walk=0.16.
Future observations (t=2,3) shift our belief that the user was
ALREADY transitioning to Walk at t=1.
```

### Example 3: Three Samples from Stochastic Backward

```
Using Example 2 above (forward pass completed).
p_forward[:,3] = [0.01, 0.99]

Sample 1:
  t=3: sample Walk (99% chance)
  t=2: score[Still]=0.13*A[Still→Walk]=0.13*0.1=0.013
       score[Walk] =0.87*A[Walk→Walk] =0.87*0.9=0.783
       → [0.016, 0.984] → sample Walk
  t=1: score[Still]=0.84*0.1=0.084, score[Walk]=0.16*0.9=0.144 → [0.368,0.632] → sample Walk
  t=0: score[Still]=0.80*0.1=0.08, score[Walk]=0.20*0.9=0.18 → [0.308,0.692] → sample Walk
  PATH: Walk→Walk→Walk→Walk

Sample 2 (rare):
  t=3: sample Walk
  t=2: sample Walk (same as above, very likely)
  t=1: sample Walk
  t=0: this time random lands in Still zone (30.8% chance)
  PATH: Still→Walk→Walk→Walk

Sample 3 (very rare):
  t=3: sample Walk
  t=2: sample Walk
  t=1: sample Still (36.8% chance)
  t=0: score[Still]=0.80*A[Still→Still]=0.80*0.9=0.720
       score[Walk] =0.20*A[Walk→Still] =0.20*0.1=0.020
       → [0.973, 0.027] → sample Still
  PATH: Still→Still→Walk→Walk
```

---

## 9. Comparison: Viterbi vs Forward-Backward vs Stochastic Sampling

```
SCENARIO: User goes Still for 3 steps, then ambiguous for 2 steps, then Walk for 3 steps.

             t=0   t=1   t=2   t=3   t=4   t=5   t=6   t=7
Observation:  S     S     S     ???   ???   W     W     W
              (clear)           (50/50)     (clear)

VITERBI output:
  Still Still Still  Still Still  Walk Walk Walk
              ↑ chooses MAP path — avoids the transition until forced

FORWARD-BACKWARD output:
  gamma[Still]: 0.99  0.99  0.99  0.60  0.40  0.05  0.01  0.01
  gamma[Walk]:  0.01  0.01  0.01  0.40  0.60  0.95  0.99  0.99
  → Smooth transition at t=3,4 — shows uncertainty

STOCHASTIC SAMPLING (100 samples):
  ~70% of samples: Still Still Still Still Walk Walk Walk Walk
  ~15% of samples: Still Still Still Walk Walk Walk Walk Walk
  ~10% of samples: Still Still Still Still Still Walk Walk Walk
  ~5%  of samples: other

WHICH IS BETTER?

  Viterbi:  "User was definitely doing this sequence"
            → Good for categorical output, bad for uncertainty

  F-B:      "At t=3, user was 60% likely Still, 40% Walk"
            → Good for uncertainty reporting, risk assessment

  Sampling: "Here are 100 plausible scenarios"
            → Good for estimating complex quantities:
              P(transition at t≤3) = fraction of samples with first Walk at t≤3
              E[time in Walk] = mean walk steps across samples
```

---

## 10. Complexity Analysis

```
FORWARD PASS:
  Per time step: S² multiplications (all predecessor×transition pairs) + S additions
  Total: O(S² × T) time,  O(S × T) space (storing p_forward)

BACKWARD PASS (exact):
  Same structure as forward: O(S² × T) time,  O(S × T) space

STOCHASTIC SAMPLING:
  Uses stored p_forward: O(S × T) time for sampling (no S² — just S per step)
  Total with forward: O(S² × T) time (dominated by forward pass)
  Space advantage: O(S × T) but no need to store beta table

COMBINED:
  Exact forward-backward:     O(S² × T) time,  O(S × T) space
  Forward + stochastic sample: O(S² × T) time,  O(S × T) space (same)
  K stochastic samples:        O(S² × T + K×S×T) time ← forward done once, sample K times

PRACTICAL: for S=4, T=250:
  Forward pass:  4×4×250 = 4000 multiply-add operations
  Backward:      same
  Sampling once: 4×250 = 1000 operations
  → Extremely fast; entire inference < 1ms on any modern processor
```

---

## 11. Follow-Up and Optimization

### 1. Scaling Instead of Log for Forward Pass

The normalization at each step (as done above) prevents underflow without needing log/exp:

```python
# After computing alpha[:, t]:
scale = alpha[:, t].sum()
alpha[:, t] /= scale
log_likelihood += np.log(scale)   # accumulate for final probability
```

This is what the production firmware does — avoids log/exp overhead.

### 2. Online (Streaming) Forward Pass

The forward pass is **causal** — alpha[:,t] depends only on alpha[:,t-1]:

```
Memory: only need alpha[:,t-1] and alpha[:,t] → O(S) instead of O(S×T)

BUT: you lose the ability to do backward pass or sampling over the full history.
     Production firmware keeps full T×S table for the backward sampling step.
```

### 3. Baum-Welch: Learning HMM Parameters

Forward-backward is the core of the Baum-Welch algorithm (EM for HMMs) used to TRAIN the model:

```
E-step: run forward-backward → compute gamma[s][t] and xi[s][s'][t]
        (xi = joint posterior of consecutive states)
M-step: re-estimate A, B, pi from the expected counts

This is how the firmware's transition matrix A=[self=0.9, change=0.1]
was originally learned from labeled activity data.
```

---

## 12. Connection to Production Code

### What `ar_stochastic_sampler_top()` Does

```c
/*
 * Production forward pass in sns_ar_algo_stage2_inference.c:
 *
 * For each time step t:
 *   For each state s:
 *     past_message[s] = sum_{ss} p_forward[ss][t-1] * A[ss][s]
 *     alpha[s][t] = log_likelihood[s][t] + log(past_message[s])
 *     p_forward[s][t] = exp(alpha[s][t])    <- exponentiate for use in sum
 *   normalize p_forward[:,t]
 *
 * The "log_likelihood[s][t]" comes from the STAGE 1 classifier — a neural
 * network or decision tree that outputs P(obs_t | state=s) for each state.
 * These are the EMISSION probabilities.
 *
 * This is exactly alpha[s][t] = L[s][t] * sum_{ss} alpha[ss][t-1] * A[ss][s]
 * = the standard forward algorithm, just written with log for the emission.
 */
```

### What `ar_stochastic_sampler_bottom()` Does

```c
/*
 * Production backward sampling in sns_ar_algo_stage2_inference.c:
 *
 * Start at t=N_samples-1: sample from p_forward[:,T-1]
 * For t=T-2 down to 0:
 *   score[s] = p_forward[s][t] * A[s][sampled_state_at_t+1]
 *   normalize score
 *   state[t] = sample from score
 *
 * Runs multiple times (MCMC chains) to get multiple samples.
 * The final activity label is the MODE across samples.
 */
```

### Production Design Decisions

| Decision | Reason |
|---|---|
| Normalize at each forward step | Prevent float32 underflow for long sequences |
| Stochastic sampling over exact backward | O(S×T) sampling is faster than O(S²×T) exact backward; multiple samples give posterior distribution |
| Uniform initial prior (no π) | Activity at session start is unknown; avoids bias |
| Strong self-loop A[s][s]=0.9 | Prevents rapid flickering; enforces temporal smoothness |
| Log-domain emission, linear-domain for transition message | Balances precision and speed; transition sum is small (S=4) |

---

## 13. Interview Tips

1. **Know the three quantities:** alpha (forward), beta (backward), gamma (posterior). Interviewers will test whether you can define each precisely.

2. **Forward uses SUM, Viterbi uses MAX** — this is the single most important distinction. Same recurrence structure, different aggregation operator.

3. **Normalization is mandatory** — explain why: products of probabilities underflow. Normalize at each time step and track the scale factors for log-likelihood.

4. **Stochastic sampling is not just "random"** — it samples from the posterior distribution. Each sample is a valid hypothesis about what the user was doing.

5. **Marginal MAP vs joint MAP** — forward-backward gives per-step argmax (marginal MAP); Viterbi gives the globally most likely path (joint MAP). These can differ! Example: gamma says "Walk at t=3 is most likely" but the Viterbi path might have "Still at t=3" because that fits better with the surrounding context.
