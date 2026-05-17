# Q55 — Beam Search Decoding

**Difficulty:** Hard
**Source:** Meta wav2vec2 decoder; Google TFLite ASR `tensorflow/lite/kernels/ctc_beam_search_decoder.cc`; speech recognition, machine translation, code generation
**Topic:** Beam Search, Sequence Decoding, ASR/NLP, Priority Queue

---

## 1. Problem Statement

### Formal Definition

Given a `log_probs_matrix` of shape `(T, V)` where `log_probs_matrix[t][v]` is the log-probability of emitting vocabulary token `v` at timestep `t`, find the sequence of tokens (length ≤ `max_len`) that maximizes the total log-probability across the sequence.

```
Greedy decoding (beam_width=1):
  At each step t: pick argmax_v log_probs[t][v]
  Fast, but provably suboptimal — can miss the globally best sequence.

Beam search (beam_width=K):
  Maintain K partial hypotheses (beams) at each step.
  At each step: expand each beam by ALL V vocabulary tokens → K×V candidates.
  Prune to top K by cumulative log-prob.
  Return the highest-scoring complete sequence.
```

### Constraints

- 1 ≤ T ≤ 10,000 (timesteps, e.g., audio frames)
- 1 ≤ V ≤ 50,000 (vocabulary size)
- 1 ≤ K ≤ 100 (beam width)
- log_probs[t] is a proper log-probability distribution (log-sum-exp ≈ 0 for each t)
- Each hypothesis stores cumulative log-prob, NOT just the last token's prob
- CTC variant: vocabulary includes a blank token; consecutive identical tokens and blanks are collapsed

### Key Formula

```
For a beam hypothesis h with token sequence [v_0, v_1, ..., v_{t-1}]:
  score(h) = sum_{t'=0}^{t-1} log_probs[t'][v_{t'}]
           = log P(v_0) + log P(v_1 | v_0) + ...   (in autoregressive LM)
           = sum of log-probs along the chosen path   (in frame-independent case)

Numerically: always work in log domain.
  - log(p1 * p2) = log(p1) + log(p2)   ← no underflow
  - Never multiply probabilities; always add log-probs
```

---

## 2. Understanding the Problem from Scratch

### 2.0 Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│        BEAM SEARCH DECODING — high-level pipeline               │
└─────────────────────────────────────────────────────────────────┘

   model output:  log_probs[T][V]
                       │
                       ▼
   ┌──────────────────────────────────────────────────────┐
   │  Initialize beams = { (score=0.0, tokens=[]) }       │
   └──────────────────────┬───────────────────────────────┘
                          │
                          ▼
                ┌─────────────────────────────────┐
   FOR t = 0   │  EXPAND  : for each beam,        │  K beams
   ..T-1:      │            try every v in V       │   ×
   ┌────────▶  │            → K·V candidates       │   V tokens
   │           ├─────────────────────────────────┤
   │           │  SCORE   : score = beam.score    │
   │           │            + log_probs[t][v]      │
   │           ├─────────────────────────────────┤
   │           │  PRUNE   : keep top K by score   │  heap (size K)
   │           │            (length-norm OFF here) │
   │           └────────────┬────────────────────┘
   │                        │
   │                        ▼
   │          early-exit if all beams complete
   │                        │
   └────────────────────────┘
                            │
                            ▼
   ┌──────────────────────────────────────────────────────┐
   │  Re-rank completed beams (apply length norm here)    │
   │  Return tokens of best hypothesis.                   │
   └──────────────────────────────────────────────────────┘

   K=1 collapses to greedy decoding.   Time: O(K·V·T·log K).
```

### Why Greedy Fails

Consider a 2-step, 3-token problem (tokens: a=0, b=1, END=2):

```
log_probs[t=0]:  a=-0.1,  b=-3.0,  END=-10  (step 0: 'a' is very likely)
log_probs[t=1]:  a=-5.0,  b=-5.0,  END=-0.1  (step 1: END is very likely given 'a')
                                              (but what if 'b' unlocks something?)

Greedy:
  t=0: pick 'a' (highest at t=0)  → score so far: -0.1
  t=1: pick END                   → total: -0.1 + (-0.1) = -0.2

But suppose log_probs were from an autoregressive LM:
  log_probs[t=1 | prefix='b']: END=-0.05  (much better end given 'b')
  Then sequence 'b END' = -3.0 + (-0.05) = -3.05  (still worse than -0.2 here)

Real example where greedy fails:
  log_probs[t=0]:  a=-0.5,  b=-0.6   (a slightly better)
  log_probs[t=1]:  END=-0.1 given 'b', END=-5.0 given 'a'  (b leads to much better end)

  Greedy: a → END = -0.5 + (-5.0) = -5.5   (bad!)
  Beam:   b → END = -0.6 + (-0.1) = -0.7   (much better)
  Greedy committed to 'a' at step 0 and got trapped.
```

### Frame-Independent vs Autoregressive

```
FRAME-INDEPENDENT (CTC, wav2vec2):
  log_probs[t][v] depends only on t, NOT on previous tokens.
  Beam search can precompute the full matrix before decoding.
  Each expansion: new_score = beam.score + log_probs[t][v]

AUTOREGRESSIVE (GPT, seq2seq):
  log_probs[t][v] = f(prefix_tokens, context) — must run model to get them.
  Beam search interleaves model forward passes with beam pruning.
  Much more expensive: K model forward passes per step.
  This file focuses on the precomputed matrix case.
```

### Beam Search as Best-First Search

```
Think of beam search as a pruned BFS over a sequence trellis:

               t=0          t=1          t=2
             ┌──────┐     ┌──────┐     ┌──────┐
  Beam K=3:  │  a   │────▶│  aa  │────▶│ aab  │
             │  b   │     │  ab  │     │ ab   │
             │  c   │     │  b   │     │ ba   │
             └──────┘     └──────┘     └──────┘
                 expand        prune        expand
                 K×V           top K        K×V

At each step:
  1. Expand: for each of K beams, try all V tokens → K×V candidates
  2. Score: candidate.score = beam.score + log_probs[t][new_token]
  3. Prune: keep only the top K candidates (by score)
  4. Advance t
```

---

## 3. Visual Walkthrough: 4-Step Trace

### 3.0 Beam tree (K=3, V=4, partial hypotheses surviving each step)

```
                            t=0                   t=1                  t=2
                       ┌──────────┐         ┌──────────────┐    ┌────────────────┐
                       │  Expand  │         │   Expand     │    │   Expand       │
   (root)              │  K=1×V=4 │         │  K=3 × V=4   │    │  K=3 × V=4     │
   score=0.0           │ → 4 cand │         │ → 12 cand    │    │ → 12 cand      │
       │               └──────────┘         └──────────────┘    └────────────────┘
       │
       ▼
   ┌──────┐  +a:-0.5 ─▶ [a]  -0.5 ✓ ────┬─▶ [a,b] -1.0 ✓  ─┬─▶ [a,b,c]   -1.5 ✓
   │ root │  +b:-0.8 ─▶ [b]  -0.8 ✓ ────┤   [a,a] -1.5 ✓  ├─▶ [a,b,END] -1.8 ✓
   └──────┘  +c:-1.2 ─▶ [c]  -1.2 ✓ ────┤   [a,END] -2.0 ✗│   [b,b,c]   -1.8 ✓
             +END:-5.0─▶ [END] -5.0 ✗   │   [b,b]  -1.3 ✓ │   ↑ pruned beams
                          ✗ pruned      │   [b,a] -1.8 ✗  │     marked ✗
                                        │   [b,c] -2.8 ✗  │
                                        │   [c,b]  -1.7 ✗ │
                                        │   ...others ✗   │
                                        └─ Top-K=3 survive┘

           t=3 (final):  [a,b,c,END]  -1.6  ←  WINNER
                         [a,b,END]    already complete (-1.8)
                         [b,b,c,END]  -1.9

LEGEND:
  ✓ = survived to next step (kept in top-K)
  ✗ = pruned candidate (dropped because score < K-th best)

The tree branches by V at each step but is immediately pruned to K leaves.
This is what gives O(K·V·T) — NOT O(V^T).
```

### 3.0b Beam-by-step table (timestep × surviving beams)

```
┌──────┬────────────────────────────────────────────────────────────────┐
│ step │    surviving beams (K=3, sorted by score, ✗ = pruned)          │
├──────┼────────────────────────────────────────────────────────────────┤
│ t=0  │ 1. [a]    -0.5                                                 │
│      │ 2. [b]    -0.8                                                 │
│      │ 3. [c]    -1.2                                                 │
│      │    [END]  -5.0  ✗ (dropped, score below top-3)                 │
├──────┼────────────────────────────────────────────────────────────────┤
│ t=1  │ 1. [a,b]  -1.0                                                 │
│      │ 2. [b,b]  -1.3                                                 │
│      │ 3. [a,a]  -1.5                                                 │
│      │    [c,b]   -1.7  ✗                                             │
│      │    [b,a]   -1.8  ✗                                             │
│      │    [a,END] -2.0  ✗ (complete but lower than partials)          │
├──────┼────────────────────────────────────────────────────────────────┤
│ t=2  │ 1. [a,b,c]    -1.5                                             │
│      │ 2. [a,b,END]  -1.8   ◀ COMPLETE — moved to "completed" pool    │
│      │ 3. [b,b,c]    -1.8                                             │
│      │    [a,a,c]    -2.0  ✗                                          │
│      │    [b,b,END]  -2.1  ✗                                          │
├──────┼────────────────────────────────────────────────────────────────┤
│ t=3  │ 1. [a,b,c,END]  -1.6   ◀ WINNER (best complete)                │
│      │ 2. [b,b,c,END]  -1.9                                           │
│      │    [a,b,END]    -1.8  (already complete)                       │
└──────┴────────────────────────────────────────────────────────────────┘
```

### 3.0c Timestep-by-timestep beam evolution timeline

```
TIME ────────────────────────────────────────────────────────────────▶

  t=0          t=1            t=2             t=3
   │            │              │               │
   ▼            ▼              ▼               ▼
┌──────┐    ┌─────────┐    ┌──────────┐    ┌───────────┐
│init  │───▶│ K=3     │───▶│ K=3      │───▶│ K=3       │
│{(),0}│    │[a]-0.5  │    │[a,b]-1.0 │    │[a,b,c,    │
│      │    │[b]-0.8  │    │[b,b]-1.3 │    │ END] -1.6 │
│      │    │[c]-1.2  │    │[a,a]-1.5 │    │ ...       │
└──────┘    └─────────┘    └──────────┘    └───────────┘
              ▲                  ▲                ▲
              │                  │                │
        +log_probs[0]      +log_probs[1]    +log_probs[2]
              ▲                  ▲                ▲
              prune              prune           prune
              4→3                12→3            12→3

Per-step work:
  expand : K · V scalar adds (broadcast log_probs row)
  prune  : top-K via heap of size K  → O(KV log K)
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ The beam never grows: it expands to K·V then prunes back    │
│ to K every step. That's why the total work is O(K·V·T) —   │
│ NOT O(V^T) as exhaustive search would be.                   │
└─────────────────────────────────────────────────────────────┘
```

### Setup

```
Vocabulary: {a=0, b=1, c=2, END=3}   V=4
Beam width K=3, T=4 timesteps

log_probs matrix (T=4, V=4):
         a      b      c    END
t=0:  [-0.5, -0.8, -1.2, -5.0]    ← a most likely at t=0
t=1:  [-1.0, -0.5, -2.0, -1.5]    ← b most likely at t=1
t=2:  [-2.0, -1.0, -0.5, -0.8]    ← c most likely at t=2
t=3:  [-5.0, -5.0, -5.0, -0.1]    ← END almost certain at t=3

Note: these are log-probs, so lower (more negative) = less likely.
```

### Step-by-Step Beam Trace

```
INITIAL STATE (before t=0):
  Beams: { (score=0.0, tokens=[]) }   ← one empty hypothesis

──────────────────────────────────────────────────────────────
STEP t=0: Expand 1 beam × 4 vocab = 4 candidates
──────────────────────────────────────────────────────────────

  [] + a → score = 0.0 + (-0.5) = -0.5   ← tokens: [a]
  [] + b → score = 0.0 + (-0.8) = -0.8   ← tokens: [b]
  [] + c → score = 0.0 + (-1.2) = -1.2   ← tokens: [c]
  [] + END → score = 0.0 + (-5.0) = -5.0  (complete, but very bad)

  Top K=3 survivors (prune END here since K=3 and 3 non-END exist):
  ┌─────────────────────────────────┐
  │ 1. [a]     score = -0.5        │  ← BEST
  │ 2. [b]     score = -0.8        │
  │ 3. [c]     score = -1.2        │
  └─────────────────────────────────┘

──────────────────────────────────────────────────────────────
STEP t=1: Expand 3 beams × 4 vocab = 12 candidates
──────────────────────────────────────────────────────────────

  [a] + a   → -0.5 + (-1.0) = -1.5
  [a] + b   → -0.5 + (-0.5) = -1.0   ← best so far
  [a] + c   → -0.5 + (-2.0) = -2.5
  [a] + END → -0.5 + (-1.5) = -2.0   (complete sequence [a,END])

  [b] + a   → -0.8 + (-1.0) = -1.8
  [b] + b   → -0.8 + (-0.5) = -1.3
  [b] + c   → -0.8 + (-2.0) = -2.8
  [b] + END → -0.8 + (-1.5) = -2.3   (complete sequence [b,END])

  [c] + a   → -1.2 + (-1.0) = -2.2
  [c] + b   → -1.2 + (-0.5) = -1.7
  [c] + c   → -1.2 + (-2.0) = -3.2
  [c] + END → -1.2 + (-1.5) = -2.7   (complete sequence [c,END])

  All 12 sorted by score:
    -1.0  [a,b]       ← BEST
    -1.3  [b,b]
    -1.5  [a,a]
    -1.7  [c,b]
    -1.8  [b,a]
    -2.0  [a,END]  ← complete
    -2.2  [c,a]
    -2.3  [b,END]  ← complete
    ... etc.

  Top K=3 survivors (skip complete sequences or include, policy-dependent):
  ┌─────────────────────────────────┐
  │ 1. [a,b]   score = -1.0        │  ← BEST
  │ 2. [b,b]   score = -1.3        │
  │ 3. [a,a]   score = -1.5        │
  └─────────────────────────────────┘

──────────────────────────────────────────────────────────────
STEP t=2: Expand 3 beams × 4 vocab = 12 candidates
──────────────────────────────────────────────────────────────

  [a,b] + a   → -1.0 + (-2.0) = -3.0
  [a,b] + b   → -1.0 + (-1.0) = -2.0
  [a,b] + c   → -1.0 + (-0.5) = -1.5   ← best
  [a,b] + END → -1.0 + (-0.8) = -1.8   (complete [a,b,END])

  [b,b] + c   → -1.3 + (-0.5) = -1.8
  [b,b] + END → -1.3 + (-0.8) = -2.1   (complete [b,b,END])

  [a,a] + c   → -1.5 + (-0.5) = -2.0
  [a,a] + END → -1.5 + (-0.8) = -2.3   (complete [a,a,END])
  ... (others score worse)

  Top K=3 survivors:
  ┌─────────────────────────────────┐
  │ 1. [a,b,c]     score = -1.5    │
  │ 2. [a,b,END]   score = -1.8    │  ← complete!
  │ 3. [b,b,c]     score = -1.8    │
  └─────────────────────────────────┘

──────────────────────────────────────────────────────────────
STEP t=3: Expand × 4 vocab again
──────────────────────────────────────────────────────────────

  [a,b,c]   + END → -1.5 + (-0.1) = -1.6   ← almost complete
  [a,b,END] is already complete (was at t=2)
  [b,b,c]   + END → -1.8 + (-0.1) = -1.9

FINAL ANSWER: highest-scoring complete sequence = [a, b, c, END]
  score = -1.5 + (-0.1) = -1.6

Compare to greedy:
  t=0: pick a (-0.5)
  t=1: pick b (-0.5)
  t=2: pick c (-0.5)
  t=3: pick END (-0.1)
  Greedy total = -1.6   ← greedy happens to match here!

(In practice, greedy fails when the locally best token at some step
 leads to a poor continuation; the example above shows how the beam
 explores [b,b,...] and [a,a,...] as alternatives that greedy would miss.)
```

### 3.1 Mini-Example: K=2, V=3, T=2 (small fits-in-head)

```
Vocab: a=0, b=1, END=2          K=2 beam width

log_probs:
   t=0:  a=-0.5,  b=-0.6,  END=-3.0
   t=1:  a=-2.0,  b=-2.0,  END=-0.2

Step t=0 — expand 1 beam × 3 = 3 candidates:
   [a]   -0.5    ✓ (top-K)
   [b]   -0.6    ✓ (top-K)
   [END] -3.0    ✗ (complete but pruned)

Step t=1 — expand 2 beams × 3 = 6 candidates:
   [a,a]   -2.5
   [a,b]   -2.5
   [a,END] -0.7  ✓ COMPLETE
   [b,a]   -2.6
   [b,b]   -2.6
   [b,END] -0.8  ✓ COMPLETE

Top-K=2 by score: { [a,END]=-0.7,  [b,END]=-0.8 }

Final answer: [a, END] with score -0.7.
Greedy would get the same here (a-best at t=0, END-best at t=1).
The beam value shows up when the best-at-t=0 leads to a bad t=1.
```

### 3.2 Edge cases

```
EDGE CASE A — Greedy decoding (K=1) vs full beam
================================================
K=1: at every step keep only argmax.
  Pro:  O(V·T) time, no heap, trivial code.
  Con:  greedy commits to locally best token even if it dooms later steps.

K=V: equivalent to exhaustive enumeration (slow but optimal).
K=V^T: exhaustive search; provably optimal but exponential time.

Sweet spot for production ASR/MT:
   character-level CTC : K = 10–30
   subword (BPE) MT    : K = 4–10
   image captioning    : K = 3–5
   LLM generation      : K = 1–4 (sampling preferred over beam)

EDGE CASE B — Length normalization
==================================
Without normalization, longer sequences are unfairly penalised because
each extra token adds another negative log-prob:

  short [a,END]:        score = -0.5 + (-0.5) = -1.0
  long  [a,b,c,d,END]:  score = -0.5·5         = -2.5    (always worse)

Normalize at FINAL ranking only:
  score_norm(h) = h.score / |h|^alpha,    alpha ≈ 0.7

This keeps pruning fair during search (pruning by raw score) while
still allowing a longer "good" hypothesis to win at the end.

EDGE CASE C — Tied scores
=========================
When two candidates have IDENTICAL scores, tie-breaking should be:
  1. Prefer COMPLETE hypotheses (END seen) — avoids zombie partials
  2. Prefer LONGER (resolves more of the input)
  3. Prefer LEXICOGRAPHIC token order (deterministic for tests)

Without explicit tie-break, results become non-deterministic across
heap implementations and are a reproducibility headache in CI.
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ Length normalization MUST be applied only at final ranking, │
│ never during beam pruning — otherwise short complete        │
│ hypotheses wrongly evict promising long partial ones.       │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Comparison: decoding strategies

```
┌────────────────┬─────────┬──────────────┬───────────────┬──────────────┐
│ Strategy       │ Cost    │ Diversity    │ Best for      │ Risk          │
├────────────────┼─────────┼──────────────┼───────────────┼──────────────┤
│ Greedy (K=1)   │ O(VT)   │ none         │ low-latency,  │ stuck on     │
│                │         │              │ high-conf     │ local opt    │
│ Beam search K  │ O(KVT)  │ low          │ ASR, MT,      │ short-seq    │
│                │         │              │ deterministic │ bias         │
│ Sampling (T)   │ O(VT)   │ high         │ creative gen, │ off-topic    │
│ (temperature)  │         │              │ chatbots      │ wandering    │
│ Top-k sampling │ O(VT)   │ medium       │ LLM creative  │ k tuning     │
│                │         │              │ writing       │              │
│ Top-p (nucleus)│ O(VT)   │ med-high     │ LLM general   │ p tuning;    │
│                │         │              │ purpose       │ long tails   │
│ Beam + len-nrm │ O(KVT)  │ low          │ MT/ASR with   │ extra        │
│                │         │              │ length bias   │ alpha hyper  │
│ Diverse beam   │ O(KVT)  │ medium       │ N-best lists, │ similarity   │
│                │         │              │ ensembles     │ metric tune  │
│ MCTS / A*      │ O(?)    │ high         │ planning,     │ heuristic    │
│                │         │              │ code gen      │ design       │
└────────────────┴─────────┴──────────────┴───────────────┴──────────────┘

Decision matrix:
  Need exact best score → Beam K=large + length norm
  Need diverse outputs  → Top-p sampling or diverse beam
  Latency-critical      → Greedy (K=1)
  Long-form LLM gen     → Top-p (p≈0.9) + repetition penalty
```

```
┌─────────────────────────────────────────────────────────────┐
│ KEY INSIGHT                                                 │
│ Beam search trades log K factor for log-likelihood. Past    │
│ K≈10–20 the marginal score gain per added beam is tiny;    │
│ tuning length-norm alpha matters MORE than going wider.     │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Approach & Algorithm

### Beam Search Algorithm

```
BEAM_SEARCH(log_probs, V, K, max_len):

1. Initialize:
   beams = [Hypothesis(score=0.0, tokens=[])]

2. For each timestep t in 0..T-1:
   candidates = []

   For each beam in beams:
     If beam is complete (last token = END): carry it forward as-is
     For each vocab token v in 0..V-1:
       new_score = beam.score + log_probs[t][v]
       new_tokens = beam.tokens + [v]
       candidates.append(Hypothesis(new_score, new_tokens))

   Sort candidates by score (descending)
   beams = candidates[0:K]     ← keep only top K

3. After T steps (or max_len): return beams[0].tokens
   (the hypothesis with the highest score)

KEY PROPERTIES:
  - Time: O(K * V * T)  — K beams, V expansions, T steps
  - Space: O(K * T)     — store K beam token sequences, each length T
  - When K=1: reduces to greedy decoding
  - When K=V^T: equivalent to exhaustive search (exact optimal)
```

### Heap-Based Implementation

```
Instead of sorting K*V candidates (O(KV log KV)):
Use a max-heap of size K (O(KV log K)):

For each timestep:
  Push all K*V candidates onto a heap, keeping only top K.
  Or: use heapq.nlargest(K, candidates) — O(KV log K).

For V=50000, K=10:
  Sort: 500,000 * log(500,000) ≈ 9.5M ops
  Heap-K: 500,000 * log(10) ≈ 1.66M ops
  ≈ 6x speedup just from using the right data structure.
```

---

## 5. Annotated Solution — Python

```python
import heapq
from dataclasses import dataclass, field
from typing import List, Tuple, Optional

@dataclass
class Hypothesis:
    """A single beam hypothesis: partial decoded sequence + score."""
    score: float            # cumulative log-probability (higher is better)
    tokens: List[int]       # decoded token indices so far
    is_complete: bool = False  # True when END token appended

    def __lt__(self, other):
        # heapq is a min-heap; negate score to get max-heap behavior
        return self.score > other.score


def beam_search_decode(
    log_probs_matrix: List[List[float]],
    vocab_size: int,
    beam_width: int,
    max_len: int,
    end_token: int = -1,
) -> List[int]:
    """
    Beam search decoding over a precomputed log_probs_matrix.

    Args:
        log_probs_matrix: shape (T, V) — log P(vocab[v] | timestep t)
                          Each row should be a valid log-prob distribution
                          (log-sum-exp of each row ≈ 0).
        vocab_size:       V — number of vocabulary tokens
        beam_width:       K — number of beams to maintain
        max_len:          maximum sequence length before forced stop
        end_token:        token index for END/EOS (-1 = no end token)

    Returns:
        List of token indices representing the best decoded sequence.
    """
    T = len(log_probs_matrix)

    # Initialize with one empty beam
    beams: List[Hypothesis] = [Hypothesis(score=0.0, tokens=[])]
    completed: List[Hypothesis] = []

    for t in range(min(T, max_len)):
        candidates: List[Hypothesis] = []

        for beam in beams:
            if beam.is_complete:
                # Complete hypotheses don't expand; carry them forward
                candidates.append(beam)
                continue

            # Expand this beam by all V tokens
            for v in range(vocab_size):
                new_score = beam.score + log_probs_matrix[t][v]
                new_tokens = beam.tokens + [v]
                is_complete = (v == end_token)
                candidates.append(Hypothesis(
                    score=new_score,
                    tokens=new_tokens,
                    is_complete=is_complete,
                ))

        # Keep only top K candidates (heap of size K)
        # heapq.nlargest uses a min-heap of size K for O(N log K)
        beams = heapq.nlargest(beam_width, candidates, key=lambda h: h.score)

        # Collect completed hypotheses
        newly_complete = [h for h in beams if h.is_complete]
        completed.extend(newly_complete)

        # If all beams are complete, stop early
        if all(h.is_complete for h in beams):
            break

    # If no complete hypotheses, take the best partial one
    all_final = completed + [h for h in beams if not h.is_complete]
    if not all_final:
        return []

    best = max(all_final, key=lambda h: h.score)
    return best.tokens


def beam_search_with_length_norm(
    log_probs_matrix: List[List[float]],
    vocab_size: int,
    beam_width: int,
    max_len: int,
    end_token: int,
    alpha: float = 0.7,
) -> List[int]:
    """
    Beam search with length normalization.

    Raw beam search score = sum of log-probs = log P(tokens).
    For long sequences this sum grows (becomes more negative or more positive)
    compared to short sequences, biasing the beam toward shorter outputs.

    Length normalization: score / (length ^ alpha)
      alpha=0: no normalization (raw log-prob, prefers short)
      alpha=1: normalize by full length (penalizes long sequences)
      alpha=0.6-0.8: empirically good for ASR/MT (Bahdanau et al. 2017)

    Scoring is done at END token time; during search we rank by raw score.
    At the end, re-rank completed hypotheses by length-normalized score.
    """
    T = len(log_probs_matrix)
    beams = [Hypothesis(score=0.0, tokens=[])]
    completed = []

    for t in range(min(T, max_len)):
        candidates = []

        for beam in beams:
            if beam.is_complete:
                candidates.append(beam)
                continue

            for v in range(vocab_size):
                new_score = beam.score + log_probs_matrix[t][v]
                new_tokens = beam.tokens + [v]
                is_complete = (v == end_token)
                candidates.append(Hypothesis(
                    score=new_score,
                    tokens=new_tokens,
                    is_complete=is_complete,
                ))

        beams = heapq.nlargest(beam_width, candidates, key=lambda h: h.score)
        completed.extend(h for h in beams if h.is_complete)

        if all(h.is_complete for h in beams):
            break

    all_final = completed if completed else beams

    def normalized_score(h: Hypothesis) -> float:
        length = max(len(h.tokens), 1)
        return h.score / (length ** alpha)

    best = max(all_final, key=normalized_score)
    return best.tokens


# ─────────────────────────────────────────────────────────────────────────────
# Greedy baseline for comparison
# ─────────────────────────────────────────────────────────────────────────────

def greedy_decode(
    log_probs_matrix: List[List[float]],
    max_len: int,
    end_token: int = -1,
) -> List[int]:
    """Greedy decoding: argmax at each step. Beam search with width=1."""
    result = []
    for t, lp in enumerate(log_probs_matrix[:max_len]):
        best_v = max(range(len(lp)), key=lambda v: lp[v])
        result.append(best_v)
        if best_v == end_token:
            break
    return result


# ─────────────────────────────────────────────────────────────────────────────
# Demo
# ─────────────────────────────────────────────────────────────────────────────

if __name__ == "__main__":
    import math

    # 4-timestep example from the visual walkthrough
    # Vocab: a=0, b=1, c=2, END=3
    log_probs = [
        [-0.5, -0.8, -1.2, -5.0],   # t=0
        [-1.0, -0.5, -2.0, -1.5],   # t=1
        [-2.0, -1.0, -0.5, -0.8],   # t=2
        [-5.0, -5.0, -5.0, -0.1],   # t=3
    ]
    vocab = ['a', 'b', 'c', 'END']
    V = 4
    END = 3

    print("=== Greedy decode ===")
    g = greedy_decode(log_probs, max_len=10, end_token=END)
    print(f"  Tokens: {[vocab[t] for t in g]}")
    print(f"  Score:  {sum(log_probs[t][g[t]] for t in range(len(g))):.4f}")

    print("\n=== Beam search K=3 ===")
    for k in [1, 2, 3]:
        b = beam_search_decode(log_probs, V, beam_width=k, max_len=10, end_token=END)
        score = sum(log_probs[t][b[t]] for t in range(len(b)))
        print(f"  K={k}: {[vocab[t] for t in b]} score={score:.4f}")

    print("\n=== Length normalization (alpha=0.7) ===")
    b_norm = beam_search_with_length_norm(log_probs, V, 3, 10, END, alpha=0.7)
    print(f"  Best (len-norm): {[vocab[t] for t in b_norm]}")

    # Demonstrate greedy failure scenario
    print("\n=== Greedy failure example ===")
    #  At t=0: 'a' slightly better (-0.5 vs -0.6)
    #  At t=1: 'END' after 'b' is -0.05, after 'a' is -5.0
    lp_fail = [
        [-0.5, -0.6, -5.0, -5.0],   # t=0: a slightly better than b
        [-5.0, -5.0, -5.0, -0.05],  # t=1: END great after 'b', terrible after 'a'
    ]
    # Note: in frame-independent decoding both beams see the same log_probs.
    # In autoregressive LM the probs would differ. Here we show the concept:
    g2 = greedy_decode(lp_fail, max_len=5, end_token=3)
    b2 = beam_search_decode(lp_fail, 4, beam_width=2, max_len=5, end_token=3)
    g_score = sum(lp_fail[t][g2[t]] for t in range(len(g2)))
    b_score = sum(lp_fail[t][b2[t]] for t in range(len(b2)))
    print(f"  Greedy: {[vocab[t] for t in g2]} score={g_score:.4f}")
    print(f"  Beam:   {[vocab[t] for t in b2]} score={b_score:.4f}")
    if b_score > g_score:
        print("  --> Beam search found a better sequence than greedy!")
```

---

## 6. Annotated Solution — C

```c
/*
 * beam_search.c — Beam search decoder for frame-independent log-probs
 *
 * Mirrors the structure of:
 *   tensorflow/lite/kernels/ctc_beam_search_decoder.cc
 *   Meta wav2vec2 C++ decoder
 *
 * Uses a fixed-size max-heap to maintain the K-best beams at each step.
 * Memory: stack-allocated for embedded use (no malloc in hot path).
 */

#include <stdint.h>
#include <stddef.h>
#include <float.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>

#define MAX_BEAMS    16
#define MAX_VOCAB    128
#define MAX_LEN      64

typedef struct {
    float  score;            /* cumulative log-probability */
    int    tokens[MAX_LEN];  /* decoded token indices      */
    int    length;           /* number of tokens so far    */
    int    complete;         /* 1 if END was the last token */
} Beam;

/* ─────────────────────────────────────────────────────────────────────────── */
/* Min-heap over Beams (keyed by score), used to maintain top-K               */
/* ─────────────────────────────────────────────────────────────────────────── */

typedef struct {
    Beam   data[MAX_BEAMS * MAX_VOCAB + 1];  /* +1 for 1-indexed heap */
    int    size;
} BeamHeap;

static void heap_push(BeamHeap *h, const Beam *b) {
    /* Standard min-heap insertion */
    int i = ++h->size;
    h->data[i] = *b;
    /* Sift up */
    while (i > 1 && h->data[i].score < h->data[i/2].score) {
        Beam tmp = h->data[i]; h->data[i] = h->data[i/2]; h->data[i/2] = tmp;
        i /= 2;
    }
}

static void heap_pop(BeamHeap *h) {
    h->data[1] = h->data[h->size--];
    int i = 1;
    for (;;) {
        int smallest = i;
        int l = 2*i, r = 2*i+1;
        if (l <= h->size && h->data[l].score < h->data[smallest].score) smallest = l;
        if (r <= h->size && h->data[r].score < h->data[smallest].score) smallest = r;
        if (smallest == i) break;
        Beam tmp = h->data[i]; h->data[i] = h->data[smallest]; h->data[smallest] = tmp;
        i = smallest;
    }
}

/* Keep only the top-K beams: push each candidate, pop min when size > K */
static void heap_push_topk(BeamHeap *h, const Beam *b, int K) {
    if (h->size < K) {
        heap_push(h, b);
    } else if (b->score > h->data[1].score) {
        /* New beam is better than the worst in the heap */
        h->data[1] = *b;  /* replace min */
        /* Sift down to restore heap property */
        int i = 1;
        for (;;) {
            int smallest = i;
            int l = 2*i, r = 2*i+1;
            if (l <= h->size && h->data[l].score < h->data[smallest].score) smallest = l;
            if (r <= h->size && h->data[r].score < h->data[smallest].score) smallest = r;
            if (smallest == i) break;
            Beam tmp = h->data[i]; h->data[i] = h->data[smallest]; h->data[smallest] = tmp;
            i = smallest;
        }
    }
    /* else: new beam is worse than worst in heap; discard */
}

/* ─────────────────────────────────────────────────────────────────────────── */
/* Main beam search function                                                    */
/* ─────────────────────────────────────────────────────────────────────────── */

/**
 * beam_search_decode - Decode using beam search.
 *
 * @param log_probs   [in]  shape (T, V) — log_probs[t*V + v] = log P(v | t)
 * @param T           [in]  number of timesteps
 * @param V           [in]  vocabulary size
 * @param K           [in]  beam width
 * @param max_len     [in]  maximum output sequence length
 * @param end_token   [in]  EOS token index (-1 if none)
 * @param out_tokens  [out] best decoded sequence
 * @param out_len     [out] length of decoded sequence
 * @return            score (log-prob) of best sequence
 */
float beam_search_decode(
    const float *log_probs, int T, int V, int K, int max_len, int end_token,
    int *out_tokens, int *out_len)
{
    /* Active beams: stored in a static array, swapped each step */
    static Beam active[MAX_BEAMS];
    static Beam next_active[MAX_BEAMS];
    int n_active = 0;

    /* Initialize: one empty beam */
    memset(&active[0], 0, sizeof(Beam));
    active[0].score = 0.0f;
    active[0].length = 0;
    active[0].complete = 0;
    n_active = 1;

    int best_complete_idx = -1;
    float best_complete_score = -FLT_MAX;

    for (int t = 0; t < T && t < max_len; t++) {
        const float *lp = log_probs + t * V;  /* row t of log_probs matrix */

        /* Use a min-heap of size K to track top-K candidates */
        static BeamHeap topk_heap;
        topk_heap.size = 0;

        for (int bi = 0; bi < n_active; bi++) {
            Beam *beam = &active[bi];

            if (beam->complete) {
                /* Complete beams carry forward unchanged */
                heap_push_topk(&topk_heap, beam, K);
                continue;
            }

            /* Expand this beam by every token v */
            for (int v = 0; v < V && v < MAX_VOCAB; v++) {
                Beam cand;
                cand.score    = beam->score + lp[v];
                cand.length   = beam->length + 1;
                cand.complete = (v == end_token) ? 1 : 0;
                if (cand.length > MAX_LEN) continue;   /* length guard */

                memcpy(cand.tokens, beam->tokens, beam->length * sizeof(int));
                cand.tokens[beam->length] = v;

                heap_push_topk(&topk_heap, &cand, K);
            }
        }

        /* Extract top-K from heap into next_active */
        n_active = topk_heap.size;
        for (int i = 0; i < n_active; i++) {
            next_active[i] = topk_heap.data[i + 1];  /* heap is 1-indexed */
        }
        memcpy(active, next_active, n_active * sizeof(Beam));

        /* Track best complete hypothesis */
        for (int i = 0; i < n_active; i++) {
            if (active[i].complete && active[i].score > best_complete_score) {
                best_complete_score = active[i].score;
                best_complete_idx = i;
            }
        }

        /* Early exit: all beams complete */
        int all_done = 1;
        for (int i = 0; i < n_active; i++)
            if (!active[i].complete) { all_done = 0; break; }
        if (all_done) break;
    }

    /* Return best complete, or best partial if none complete */
    Beam *best = NULL;
    if (best_complete_idx >= 0) {
        best = &active[best_complete_idx];
    } else {
        float best_score = -FLT_MAX;
        for (int i = 0; i < n_active; i++) {
            if (active[i].score > best_score) {
                best_score = active[i].score;
                best = &active[i];
            }
        }
    }

    if (!best) { *out_len = 0; return -FLT_MAX; }

    *out_len = best->length;
    memcpy(out_tokens, best->tokens, best->length * sizeof(int));
    return best->score;
}

/* ─────────────────────────────────────────────────────────────────────────── */
/* Demo                                                                         */
/* ─────────────────────────────────────────────────────────────────────────── */

int main(void) {
    static const char *VOCAB[] = {"a", "b", "c", "END"};
    int V = 4, T = 4, K = 3, END_TOKEN = 3;

    /* Log-probs from the visual walkthrough */
    float lp[4][4] = {
        {-0.5f, -0.8f, -1.2f, -5.0f},
        {-1.0f, -0.5f, -2.0f, -1.5f},
        {-2.0f, -1.0f, -0.5f, -0.8f},
        {-5.0f, -5.0f, -5.0f, -0.1f},
    };

    int out_tokens[MAX_LEN];
    int out_len = 0;
    float score = beam_search_decode(
        &lp[0][0], T, V, K, MAX_LEN, END_TOKEN, out_tokens, &out_len);

    printf("Beam search K=%d result: ", K);
    for (int i = 0; i < out_len; i++)
        printf("%s%s", VOCAB[out_tokens[i]], i < out_len-1 ? " " : "");
    printf("  (score=%.4f)\n", score);

    return 0;
}
```

---

## 7. CTC Beam Search

### What CTC Is

CTC (Connectionist Temporal Classification) is used in ASR (wav2vec2, DeepSpeech) when the output sequence is much shorter than the input frames. The key difference from standard decoding:

```
STANDARD DECODING:
  T output frames → T tokens (1-to-1)

CTC DECODING:
  T output frames → shorter token sequence
  Collapsing rules:
    1. Remove all blank tokens (reserved token index, e.g., 0)
    2. Merge consecutive identical non-blank tokens
  Example: [a, a, BLANK, b, b, BLANK, c] → [a, b, c]
```

### Why Two Beam Types Are Needed

```
During CTC beam search, each beam must track TWO probabilities:

  P_b(prefix, t)   = probability that the best path ending with a BLANK
                     at time t collapses to this prefix

  P_nb(prefix, t)  = probability that the best path ending with a NON-BLANK
                     at time t collapses to this prefix

Why the distinction matters:

Suppose current prefix is "ab" and we consider extending to "ab" at next step.
  Case A: last frame was blank 'b' (P_b active)
    New token 'b' → extends to "abb", which collapses to "ab" (same prefix).
    This contributes to P_nb of "ab" in the next step.

  Case B: last frame was non-blank 'b' (P_nb active)
    New token 'b' → this is a REPEAT, which collapses to "ab" (same prefix).
    This contributes to P_nb of "ab" in the next step.

  Case C: new token is blank
    New blank → prefix stays "ab" but P_b is updated.

Without tracking both types, we cannot determine whether a repeated token
is a continuation (same collapse) or a genuine new character.
```

### CTC Beam State Diagram

```
State for each hypothesis at each timestep:

  (prefix_str, P_b, P_nb)

Transition rules (extending prefix p by token c at time t):
  Let p_last = last character of p (or None if empty)

  CASE 1: c == BLANK
    P_b(p, t+1)  += (P_b(p, t) + P_nb(p, t)) * prob(BLANK, t+1)
    (blank can follow anything; prefix is unchanged)

  CASE 2: c == p_last  (repeat of last character)
    P_nb(p, t+1) += P_b(p, t) * prob(c, t+1)
    (only valid if preceded by blank; non-blank repeat from P_nb stays as p)
    P_nb(p, t+1) += P_nb(p, t) * prob(c, t+1)
    (non-blank to same non-blank: CTC merges them, prefix unchanged)

  CASE 3: c != p_last  (new character, c != BLANK)
    new_prefix = p + c
    P_nb(new_prefix, t+1) += (P_b(p, t) + P_nb(p, t)) * prob(c, t+1)
    (new character extends the prefix)

Final score for prefix p: P_b(p, T) + P_nb(p, T)
```

### CTC Beam Search Pseudocode

```python
def ctc_beam_search(log_probs, K, blank=0):
    """
    log_probs: (T, V) — CTC output log-probabilities (each row is V tokens incl. blank)
    K: beam width
    blank: index of blank token (usually 0 or V-1)
    """
    from collections import defaultdict
    import math

    NEG_INF = float('-inf')

    def log_sum_exp(a, b):
        # Numerically stable log(exp(a) + exp(b))
        if a == NEG_INF: return b
        if b == NEG_INF: return a
        if a > b: return a + math.log1p(math.exp(b - a))
        return b + math.log1p(math.exp(a - b))

    T = len(log_probs)

    # Dictionary: prefix (tuple) -> [log_p_blank, log_p_nonblank]
    # Initialize: empty prefix, all probability in blank state
    beams = {(): [0.0, NEG_INF]}   # p_blank=log(1.0)=0, p_nb=log(0)=-inf

    for t in range(T):
        new_beams = defaultdict(lambda: [NEG_INF, NEG_INF])

        for prefix, (p_b, p_nb) in beams.items():
            p_total = log_sum_exp(p_b, p_nb)

            for v in range(len(log_probs[t])):
                log_p = log_probs[t][v]

                if v == blank:
                    # Blank: prefix unchanged, goes to blank state
                    new_beams[prefix][0] = log_sum_exp(
                        new_beams[prefix][0], p_total + log_p)

                elif len(prefix) > 0 and prefix[-1] == v:
                    # Repeat of last char:
                    #   From blank state: genuine new char (extends prefix? No — same char)
                    #   Wait: p[-1]==v and we emit v:
                    #     if came from p_b: blank separates them, so new char is added
                    #     But v == prefix[-1], so new_prefix = prefix (merged)
                    #   Actually: if last-in-prefix == v, then emitting v again:
                    #     from blank → adds another v → but merges → prefix unchanged
                    #     from non-blank → just extends the existing v → prefix unchanged
                    new_beams[prefix][1] = log_sum_exp(
                        new_beams[prefix][1], p_b + log_p)   # blank → same-char
                    new_beams[prefix][1] = log_sum_exp(
                        new_beams[prefix][1], p_nb + log_p)  # nonblank → same-char (merged)

                else:
                    # New different character: extends prefix
                    new_prefix = prefix + (v,)
                    new_beams[new_prefix][1] = log_sum_exp(
                        new_beams[new_prefix][1], p_total + log_p)

        # Prune to top K by total probability (log_sum_exp of both states)
        beams = dict(sorted(
            new_beams.items(),
            key=lambda x: log_sum_exp(x[1][0], x[1][1]),
            reverse=True
        )[:K])

    # Best final prefix
    best_prefix = max(beams, key=lambda p: log_sum_exp(beams[p][0], beams[p][1]))
    return list(best_prefix)
```

---

## 8. Dry Run: Greedy vs Beam Search

### Example Where Greedy Fails (Autoregressive LM)

```
Vocab: [a=0, b=1, END=2], V=3, T=2, K=2

Imagine an autoregressive model where:
  P(token | previous tokens)

  At t=0 (no prefix):
    log P(a) = -0.5
    log P(b) = -0.6
    log P(END) = -5.0

  At t=1 | prefix = [a]:    ← greedy chose a
    log P(a) = -0.5
    log P(b) = -0.5
    log P(END) = -4.0        ← END after 'a' is expensive

  At t=1 | prefix = [b]:    ← beam kept b as an alternative
    log P(a) = -5.0
    log P(b) = -5.0
    log P(END) = -0.1        ← END after 'b' is nearly free

Greedy decoding:
  t=0: pick a (score -0.5 > -0.6)
  t=1: pick best given [a] → a or b (both -0.5) or END (-4.0)
       greedy picks a or b; say picks a
  t=1: best complete from [a] is [a,END] = -0.5 + (-4.0) = -4.5

Beam search (K=2):
  t=0: beams = {[a]: -0.5, [b]: -0.6}
  t=1 expansion:
    [a] → [a,END] = -4.5  (complete)
    [b] → [b,END] = -0.6 + (-0.1) = -0.7  (complete!)
  Top-2: [b,END]=-0.7  >  [a,END]=-4.5

Beam search returns [b, END] with score -0.7.
Greedy returns [a, ...] with score at best -4.5.

Difference: 3.8 nats ≈ factor of 45 in probability space.
```

---

## 9. Length Normalization

### The Problem

```
Without normalization, longer sequences always score lower (more negative)
because each additional token adds a (typically negative) log-prob.

Example:
  Short sequence [a, END]: score = -0.5 + (-0.5) = -1.0   (length 2)
  Long sequence  [a, b, c, d, END]: score = -0.5 * 5 = -2.5   (length 5)

Beam search will prefer [a, END] not because it is a better sequence,
but simply because it is shorter. This causes ASR systems to output
too-short transcriptions and MT systems to output too-short translations.
```

### The Fix

```
Length-normalized score = raw_score / (length ^ alpha)

alpha = 0.0:  no normalization (standard beam search, prefers short)
alpha = 1.0:  full normalization (per-token average log-prob)
alpha = 0.7:  empirically best for many ASR/MT tasks (Google NMT paper)

Example with alpha=0.7:
  Short  [a, END]:            score = -1.0 / (2^0.7) = -1.0 / 1.625 = -0.615
  Long   [a, b, c, d, END]:   score = -2.5 / (5^0.7) = -2.5 / 3.089 = -0.809

After normalization, shorter is still "better" here, but the gap is smaller.
If the long sequence had score -1.5 instead of -2.5:
  Long (normalized): -1.5 / 3.089 = -0.486  >  -0.615 (short)
  Long would WIN after normalization, correctly.
```

### Implementation Note

```
IMPORTANT: length normalization is applied at FINAL RANKING only,
not during beam pruning. During search, use raw scores to prune.
Only re-rank at the end (when comparing complete hypotheses).

Reason: if you normalize during search, a short completed beam like
[a, END] with normalized score -0.5 would dominate a partial beam
[a, b, c, ...] with normalized score -0.6, even though the partial
beam may complete to a much better sequence.
```

---

## 10. Complexity Analysis

```
BEAM SEARCH (frame-independent, precomputed log_probs):
  Per timestep: K beams × V expansions = K×V candidates
  Prune to top K: O(K×V × log K) using heap of size K
  Total time: O(K × V × T × log K)
  Space: O(K × T) to store K beam token sequences

  Production numbers (ASR):
    K=10, V=29 (character-level), T=1000:
      Per step: 10×29 = 290 candidates, pruned to 10
      Total: 290 × 1000 = 290,000 operations
      Extremely fast.

    K=100, V=50000 (word-level BPE), T=200:
      Per step: 100×50000 = 5M candidates, pruned to 100
      Total: 5M × 200 = 1B operations
      Requires optimization (vocabulary pruning, hash-beam).

GREEDY COMPARISON:
  K=1: O(V × T) — no pruning needed, just argmax per step
  Much faster but may produce suboptimal sequences.

CTC BEAM SEARCH:
  Additional cost: prefix dictionary lookups per step
  Typically O(K × V × T) but with larger constants for dict management
  Practical K=100-300 for character-level CTC; V=29 for English chars.

SPACE TRADE-OFF:
  Storing full token sequences: O(K × T) tokens
  Alternative: store parent pointers (as in trie-based beam)
    → O(K + total_nodes) where nodes are shared path prefixes
    → Significantly smaller for large T or shared prefixes
```

---

## 11. Follow-Up / Optimization

### 1. Vocabulary Pruning Before Expansion

Instead of expanding all V tokens per beam, first select the top-N tokens per timestep (from the log_probs row), then expand only those N tokens for each of the K beams:

```
Top-N candidates at time t = argpartition(-log_probs[t], N)[:N]
Then expand K beams × N tokens instead of K × V.
For V=50000, N=50, K=100: 5M → 5K expansions per step.
```

### 2. Batched Beam Search (GPU)

On GPU, all K beams are expanded in parallel as a matrix multiply:

```
log_probs[t] is (V,) → broadcast to (K, V) = K copies
Add beam scores (K,) to get (K, V) candidate scores
TopK over (K*V) using GPU sort primitives
```

### 3. Diverse Beam Search

Standard beam search often produces K near-identical sequences (small local variations). Diverse beam search penalizes hypotheses that are similar to already-selected beams:

```
score_diverse(h) = score(h) - lambda * similarity(h, selected_beams)
```

Useful for generating diverse candidates in MT, image captioning, ASR N-best lists.

---

## 12. Connection to Production Code

### TFLite CTC Beam Search Decoder

```cpp
// tensorflow/lite/kernels/ctc_beam_search_decoder.cc

// The TFLite CTC beam decoder maintains a map from prefix -> (p_blank, p_nonblank)
// exactly as described in section 7 (CTC Beam Search).
//
// Key data structure:
//   std::map<std::vector<int>, std::pair<float, float>> beam_probs;
//                  ↑ token prefix         ↑ (log_p_b, log_p_nb)
//
// At each timestep, it:
//   1. Iterates over all beams (up to K)
//   2. For each beam, iterates over all vocabulary tokens
//   3. Applies CTC transition rules (blank/repeat/new-char)
//   4. Prunes beams to top K using a sorted list
//
// The blank collapsing and repeat-merging logic corresponds exactly
// to the ctc_beam_search() Python pseudocode in section 7.
```

### wav2vec2 Beam Decoder

```
In Meta's wav2vec2 C++ decoder:

1. The model outputs log_probs of shape (T, V) where V includes
   a special BLANK token (typically index 0).

2. The beam decoder wraps a KenLM language model:
   score(beam) = acoustic_score + alpha * lm_score + beta * len
   where:
     acoustic_score = sum of log_probs from wav2vec2
     lm_score = KenLM 4-gram language model log-prob
     alpha, beta = tunable weights

3. This is exactly the length normalization framework:
   beta * len penalizes short sequences (positive beta encourages longer output).

4. Beam width K=50-200 for production quality ASR.
   Reducing to K=10 gives 5x speedup with ~1-3% WER degradation.
```

### Design Decisions Summary

| Decision | Reason |
|---|---|
| Log-domain scores | Prevents underflow; log(p1*p2*...) stays in float32 range |
| Heap for top-K pruning | O(N log K) vs O(N log N) full sort; K << N |
| Length normalization at end only | Pruning with normalized scores drops long sequences prematurely |
| CTC two-state beam (blank/nonblank) | Required for correct probability accumulation under CTC collapsing |
| Separate completed beam pool | Ensures END-terminated hypotheses can still be beaten by longer partial beams |

---

## 13. Interview Tips

1. **Start with greedy.** Explain it as beam_width=1. Show why it fails on a 2-step example where the locally best first token leads to a terrible second token.

2. **State the invariant.** At each timestep, the beam contains the K highest-scoring partial hypotheses seen so far. This invariant is what makes the algorithm correct (it can find the global optimum for any finite K equal to the branching factor).

3. **Time complexity is O(KVT).** Not O(K^T). The K*V expansion happens at each step, then immediately prunes back to K. The beam does NOT grow exponentially.

4. **For CTC, explain the two-state beam.** The blank/non-blank distinction is the trickiest part and the most likely follow-up question. Draw the state machine: blank stays on prefix, non-blank extends or repeats.

5. **Length normalization trade-off.** Mention that `alpha=0.7` is empirically validated (Google NMT 2016 paper), and that applying normalization only at the final re-ranking step (not during pruning) avoids prematurely killing long partial hypotheses.

6. **Greedy is exact when log_probs are conditionally independent.** In frame-independent models (CTC, frame-level classifiers), greedy is not provably bad — but the CTC beam collapse rules mean even "independent" frames interact through the blank collapsing, making beam search useful.
