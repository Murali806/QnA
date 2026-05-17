# Q57 — Graph Coloring and Register Allocation (Chaitin-Briggs Algorithm)

**Difficulty:** Hard
**Source:** LLVM `lib/CodeGen/RegAllocGreedy.cpp`; GCC `gcc/ira-color.cc`; Chaitin 1981 "Register Allocation via Coloring" (POPL)
**Topic:** Graph Coloring, Register Allocation, Interference Graph, Chaitin-Briggs, Spilling, Coalescing

---

## 1. Problem Statement

### Formal Definition

Given:
- A list of **variables** (also called virtual registers), each with a **live range** (the set of program points where the variable holds a live value)
- **k** physical registers available on the target machine
- Two variables **interfere** if their live ranges overlap at any program point (they cannot share the same physical register simultaneously)

**Task:** Assign each variable a physical register (color) such that no two interfering variables share the same register. If this is impossible with k registers, some variables must be **spilled** to memory.

This is equivalent to **k-coloring an interference graph** where:
- Nodes = variables (virtual registers)
- Edges = interference (live range overlap)
- Colors = physical registers (1..k)
- k-coloring = valid register assignment

### Constraints

```
Number of variables V:       1 ≤ V ≤ 10^4  (real function)
Number of physical registers k: typically 4-32 (x86: 16, ARM: 32, MIPS: 32)
Graph coloring is NP-complete in general.
Chaitin's greedy heuristic: polynomial time, not always optimal,
but excellent in practice for programs with regular structure.
```

### What Are We Computing?

```
REGISTER ALLOCATION:
  Replace every "virtual register" vN in the IR with a physical register
  rX (e.g., rax, rbx, r0, r1) such that:
    1. If two virtual registers are live at the same point, they get
       different physical registers (no conflict).
    2. The total number of physical registers used at any point ≤ k.
    3. Minimize the number of variables spilled to memory (spilling
       requires extra load/store instructions → slower code).

WHY GRAPH COLORING?
  If we model interference as a graph, register allocation becomes
  graph coloring. Graph coloring is NP-complete in general, but
  Chaitin's observation enables a greedy polynomial-time algorithm:
  "If a node has fewer than k neighbors, it can ALWAYS be colored
   regardless of how the neighbors are colored."
  This is the key insight driving the simplification step.
```

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│      CHAITIN-BRIGGS REGISTER ALLOCATION PIPELINE                 │
└──────────────────────────────────────────────────────────────────┘

   ┌───────────┐    ┌───────────┐    ┌───────────┐
   │  IR with  │    │ LIVENESS  │    │INTERFERENCE│
   │  vregs    │───►│ ANALYSIS  │───►│   GRAPH    │
   │ (∞ regs)  │    │ live[i]   │    │  build IG  │
   └───────────┘    └───────────┘    └─────┬─────┘
                                            │
                                            ▼
                                     ┌───────────┐
                                     │ COALESCE  │
                                     │ (Briggs/  │
                                     │  George)  │
                                     └─────┬─────┘
                                            │
              ┌─────────────────────────────┤
              ▼                              │
       ┌───────────┐                        │
       │ SIMPLIFY  │                        │
       │ deg(v)<k  │                        │
       │ → push    │                        │
       └─────┬─────┘                        │
             │ stuck?                        │
             ▼                               │
       ┌───────────┐                        │
       │ POTENTIAL │                        │
       │  SPILL    │                        │
       │ (heur cost│                        │
       │ /degree)  │                        │
       └─────┬─────┘                        │
             │  graph empty?                 │
             ▼                               │
       ┌───────────┐                        │
       │  SELECT   │                        │
       │ pop+color │                        │
       │ lowest    │                        │
       │ avail c   │                        │
       └─────┬─────┘                        │
             │  any actual spill?            │
             ▼                               │
       ┌───────────┐    yes    ┌───────────┐│
       │ SPILL     │──────────►│ INSERT    ││
       │ DETECTED  │           │ load/store│┘
       └─────┬─────┘           │ + REBUILD │
             │ no              └───────────┘
             ▼
       ┌───────────┐
       │  EMIT     │
       │  with     │
       │  pregs    │
       └───────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Chaitin's theorem: any node with degree < k is      │
│ ALWAYS colorable after its neighbors are colored.   │
│ This single fact converts NP-hard k-coloring into a │
│ greedy stack-based algorithm that's optimal for     │
│ chordal graphs (which compiler IGs nearly are).     │
└─────────────────────────────────────────────────────┘

### Live Ranges and Interference

```
A variable is "live" at a program point if it was assigned a value earlier
and that value will be READ again in the future.

EXAMPLE PROGRAM (SSA-style, each variable defined once):
  1:  a = ...
  2:  b = ...
  3:  c = a + b     ← a and b are read; c is defined
  4:  d = a * c     ← a and c are read; d is defined
  5:  e = b + d     ← b and d are read; e is defined
  6:  ret c + d + e ← c, d, e are read (last use)

LIVE RANGES (which lines each variable is alive):
  a: defined at 1, last used at 4  →  live at lines 1,2,3,4
  b: defined at 2, last used at 5  →  live at lines 2,3,4,5
  c: defined at 3, last used at 6  →  live at lines 3,4,5,6
  d: defined at 4, last used at 6  →  live at lines 4,5,6
  e: defined at 5, last used at 6  →  live at lines 5,6

TWO VARIABLES INTERFERE if their live ranges overlap:
  (overlap = both are alive at at least one common program point)
```

### Building the Interference Graph

```
LIVE AT EACH LINE:
  After line 1: {a}
  After line 2: {a, b}
  After line 3: {a, b, c}         ← a,b,c all live simultaneously
  After line 4: {b, c, d}         ← b,c,d all live simultaneously
  After line 5: {c, d, e}         ← c,d,e all live simultaneously
  After line 6: {}                 ← all consumed

INTERFERENCE PAIRS (variables alive at the same point):
  After line 2: {a,b} → a-b interfere
  After line 3: {a,b,c} → a-b, a-c, b-c interfere
  After line 4: {b,c,d} → b-c (already), b-d, c-d interfere
  After line 5: {c,d,e} → c-d (already), c-e, d-e interfere

COMPLETE INTERFERENCE GRAPH:
  Nodes: a, b, c, d, e
  Edges: a-b, a-c, b-c, b-d, c-d, c-e, d-e

DEGREE OF EACH NODE:
  a: neighbors {b, c}             → degree 2
  b: neighbors {a, c, d}          → degree 3
  c: neighbors {a, b, d, e}       → degree 4
  d: neighbors {b, c, e}          → degree 3
  e: neighbors {c, d}             → degree 2
```

### Why NP-Complete but Tractable in Practice

```
K-COLORABILITY IS NP-COMPLETE for general graphs.
But compiler interference graphs have special structure:
  1. They are "chordal" graphs (a proven property of properly
     constructed interference graphs) — chordal graphs can be
     optimally colored in polynomial time.
  2. In practice, most variables have short live ranges and few
     interferences, giving sparse graphs.
  3. Chaitin's greedy heuristic is optimal for chordal graphs.

This means: for well-structured programs (which compilers produce),
graph coloring register allocation is polynomial and near-optimal.
```

---

## 3. Chaitin's Key Theorem and Algorithm Overview

```
THEOREM (Chaitin 1981):
  If a node v in the interference graph has degree < k (fewer than k
  neighbors), then v can ALWAYS be colored with some color not used
  by its neighbors, regardless of how the neighbors are colored.

PROOF SKETCH:
  v has at most k-1 neighbors. Even if each neighbor takes a different
  color (worst case), at most k-1 colors are "forbidden" for v.
  Since we have k colors total, at least 1 color is always available.

CHAITIN'S ALGORITHM ("simplify → select → spill"):
  Phase 1 — SIMPLIFY:
    While any node v has degree < k:
      Push v onto the color_stack.
      Remove v and all its edges from the graph.
      (Removing v reduces the degree of v's neighbors → may enable
       more simplification.)

  Phase 2 — SPILL (if needed):
    If no node has degree < k (graph is k-colorable only if we're lucky):
      Pick a "spill candidate" (lowest spill cost heuristic).
      Mark it as "potential spill" and remove it.
      Continue simplification.

  Phase 3 — SELECT (re-add and color):
    Pop nodes from color_stack one at a time.
    For each node, re-insert it into the (partially colored) graph.
    Assign it the LOWEST color not used by any already-colored neighbor.
    If no color is available (all k colors taken by neighbors):
      This is an ACTUAL SPILL — generate load/store code and
      remove this variable's live range (it now lives in memory).
```

---

## 4. Visual Walkthrough

### Interference Graph for the Example (k=3)

```
INTERFERENCE GRAPH:
                     a
                    / \
                   /   \
                  b─────c
                  |  X  |
                  |      |
                  d─────e

Edges: a-b, a-c, b-c, b-d, c-d, c-e, d-e

Degrees:
  a: 2   b: 3   c: 4   d: 3   e: 2

With k=3 registers, we need to 3-color this graph.
```

### Chaitin Simplification Phase Trace (k=3)

```
INITIAL GRAPH:
  Nodes: {a(2), b(3), c(4), d(3), e(2)}   (number = current degree)
  k = 3; look for nodes with degree < 3

Round 1: a has degree 2 < 3  →  push a, remove a
  (removing a decreases degrees of b, c by 1)
  Stack: [a]
  Remaining degrees: b=2, c=3, d=3, e=2

  e has degree 2 < 3  →  push e, remove e
  (removing e decreases degrees of c, d by 1)
  Stack: [a, e]
  Remaining degrees: b=2, c=2, d=2

Round 2: b has degree 2 < 3  →  push b, remove b
  (removing b decreases degrees of c, d by 1)
  Stack: [a, e, b]
  Remaining degrees: c=1, d=1

  c has degree 1 < 3  →  push c, remove c
  (removing c decreases d's degree by 1)
  Stack: [a, e, b, c]
  Remaining degrees: d=0

  d has degree 0 < 3  →  push d, remove d
  Stack: [a, e, b, c, d]
  Remaining: empty

No spills needed! All nodes safely simplified.
```

### Select Phase: Coloring (pop stack, assign colors)

```
Colors: R1=1, R2=2, R3=3
Assigned = {}

POP d (degree 0 in residual, but we restore original edges):
  d's neighbors: b, c, e — none colored yet
  Assign d = R1 (lowest available)
  Assigned: {d:R1}

POP c:
  c's neighbors: a, b, d, e — d is colored R1
  Forbidden: {R1}
  Assign c = R2 (lowest not forbidden)
  Assigned: {d:R1, c:R2}

POP b:
  b's neighbors: a, c, d — c=R2, d=R1
  Forbidden: {R1, R2}
  Assign b = R3
  Assigned: {d:R1, c:R2, b:R3}

POP e:
  e's neighbors: c, d — c=R2, d=R1
  Forbidden: {R1, R2}
  Assign e = R3
  Assigned: {d:R1, c:R2, b:R3, e:R3}

POP a:
  a's neighbors: b, c — b=R3, c=R2
  Forbidden: {R2, R3}
  Assign a = R1
  Assigned: {d:R1, c:R2, b:R3, e:R3, a:R1}

FINAL ASSIGNMENT:
  a → R1    b → R3    c → R2    d → R1    e → R3

VERIFICATION (no two adjacent variables share a register):
  a(R1)-b(R3)  ✓ different
  a(R1)-c(R2)  ✓ different
  b(R3)-c(R2)  ✓ different
  b(R3)-d(R1)  ✓ different
  c(R2)-d(R1)  ✓ different
  c(R2)-e(R3)  ✓ different
  d(R1)-e(R3)  ✓ different

All constraints satisfied with exactly k=3 colors. No spills needed.
```

### Spill Scenario (k=2 registers, same graph)

```
With k=2: need to 2-color the graph.
The graph contains a triangle (a-b-c) → requires at least 3 colors.
Chaitin will detect this and spill one variable.

k=2, Simplify phase:
  Initial degrees: a=2, b=3, c=4, d=3, e=2
  Nodes with degree < 2: none (a has degree 2 = k, not < k!)

Wait: a has degree 2 = k = 2 → NOT < k → cannot safely remove!
All degrees ≥ k? Let's check:
  a=2 ≥ 2, b=3 ≥ 2, c=4 ≥ 2, d=3 ≥ 2, e=2 ≥ 2
  → ALL degrees ≥ k → no safe simplification possible immediately.

SPILL: Pick candidate with lowest spill cost.
  Heuristic: lowest (use_count / degree) → "not used often AND many conflicts"
  Assume all equal use counts; pick highest degree: c (degree 4).
  Mark c as potential spill, remove c.
  Remaining degrees: a=1, b=2, d=2, e=1

  a=1 < 2 → push a. Remove a. b=1, d=2, e=1.
  e=1 < 2 → push e. Remove e. b=1, d=1.
  b=1 < 2 → push b. Remove b. d=0.
  d=0 < 2 → push d.

Stack (bottom to top): [c(spill), a, e, b, d]

SELECT:
  pop d: no neighbors colored → assign d=R1
  pop b: neighbor d=R1 → assign b=R2
  pop e: neighbor d=R1 → forbidden={R1} → assign e=R2
  pop a: neighbor b=R2 → forbidden={R2} → assign a=R1
  pop c (spill candidate): neighbors a=R1,b=R2,d=R1,e=R2
    forbidden = {R1, R2} → all k=2 colors taken! → ACTUAL SPILL

c is spilled to memory. The compiler inserts:
  At definition of c: store [sp+offset], c_reg
  At each use of c:   c_reg = load [sp+offset]
  Now c's live range is broken into tiny fragments at each load,
  which no longer interfere with other variables.
```

### State-Evolution: Live-Range Table (rows=vars, cols=program points)

```
LIVE-RANGE TABLE for the running example:

        line:   1     2     3     4     5     6
              ┌─────┬─────┬─────┬─────┬─────┬─────┐
        a   : │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │     │     │   def@1, last-use@4
              ├─────┼─────┼─────┼─────┼─────┼─────┤
        b   : │     │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │     │   def@2, last-use@5
              ├─────┼─────┼─────┼─────┼─────┼─────┤
        c   : │     │     │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │   def@3, last-use@6
              ├─────┼─────┼─────┼─────┼─────┼─────┤
        d   : │     │     │     │ ▓▓▓ │ ▓▓▓ │ ▓▓▓ │   def@4, last-use@6
              ├─────┼─────┼─────┼─────┼─────┼─────┤
        e   : │     │     │     │     │ ▓▓▓ │ ▓▓▓ │   def@5, last-use@6
              └─────┴─────┴─────┴─────┴─────┴─────┘
                       │     │     │     │
        live count:    2     3     3     3      ← max live = 3 → need ≥3 regs
        live set:    {a,b}{a,b,c}{b,c,d}{c,d,e}

▓▓▓ = variable is live at this program point.
Two vars interfere ⇔ their ▓▓▓ overlaps in any column.
```

### State-Evolution: Building the Interference Graph Edge-by-Edge

```
STEP 1: Add nodes (no edges yet)
   (a)    (b)    (c)    (d)    (e)

STEP 2: Process column 2 live={a,b} → add a-b
   (a)─────(b)    (c)    (d)    (e)

STEP 3: Process column 3 live={a,b,c} → add a-c, b-c
            (a)
           /   \
          /     \
        (b)─────(c)    (d)    (e)

STEP 4: Process column 4 live={b,c,d} → add b-d, c-d
            (a)
           /   \
        (b)─────(c)
          \   / \
           \ /   \
           (d)    (e)

STEP 5: Process column 5 live={c,d,e} → add c-e, d-e
            (a)
           /   \
        (b)─────(c)
          \   / \\
           \ /   \\
           (d)────(e)

FINAL INTERFERENCE GRAPH (degrees): a:2, b:3, c:4, d:3, e:2
Edges: {a-b, a-c, b-c, b-d, c-d, c-e, d-e}
```

### State-Evolution: Simplification Stack (k=3)

```
ROUND-BY-ROUND DEGREE TABLE (a node enters stack when deg < k=3):

       │ a │ b │ c │ d │ e │ stack (top→right)
───────┼───┼───┼───┼───┼───┼───────────────────────
init   │ 2 │ 3 │ 4 │ 3 │ 2 │ []
push a │ - │ 2 │ 3 │ 3 │ 2 │ [a]            (a removed → b,c −1)
push e │ - │ 2 │ 2 │ 2 │ - │ [a, e]         (e removed → c,d −1)
push b │ - │ - │ 1 │ 1 │ - │ [a, e, b]      (b removed → c,d −1)
push c │ - │ - │ - │ 0 │ - │ [a, e, b, c]   (c removed → d −1)
push d │ - │ - │ - │ - │ - │ [a, e, b, c, d]  (graph empty)

NOW POP & COLOR (Select phase):

       │ a │ b │ c │ d │ e │ pop  │ forbidden │ assign
───────┼───┼───┼───┼───┼───┼──────┼───────────┼────────
pop d  │   │   │   │R1 │   │ d    │ {}        │ R1
pop c  │   │   │R2 │R1 │   │ c    │ {R1}      │ R2
pop b  │   │R3 │R2 │R1 │   │ b    │ {R1,R2}   │ R3
pop e  │   │R3 │R2 │R1 │R3 │ e    │ {R1,R2}   │ R3
pop a  │R1 │R3 │R2 │R1 │R3 │ a    │ {R2,R3}   │ R1

FINAL: a→R1, b→R3, c→R2, d→R1, e→R3   (3 colors used; no spill)
```

### Successful 3-Coloring vs Forced Spill at k=2 (visual contrast)

```
SUCCESS k=3:                       FAILURE k=2 (triangle a-b-c):
                                                   
            [R1]                              [R1]
            (a)                               (a)
           /   \                             /   \
        (b)─────(c)                       (b)─────(c)
       [R3]  X  [R2]                     [R2]  X  [??]
          \   / \\                          \   / \\
           \ /   \\                          \ /   \\
           (d)────(e)                       (d)────(e)
          [R1]   [R3]                      [SPILL] [??]
                                                   
          ✓ all neighbors                  ✗ triangle a-b-c forces 3
            distinctly colored               colors; with k=2 one
            with 3 colors                    of {a,b,c} must SPILL
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Briggs' optimistic coloring: even if a node could   │
│ not be SAFELY simplified (deg ≥ k at push time),    │
│ it may STILL get a color if its neighbors happen to │
│ collectively use < k distinct colors. So defer the  │
│ spill decision to Select — only "actual spills"     │
│ generate load/store code.                           │
└─────────────────────────────────────────────────────┘

---

## 4b. Per-Phase Trace Table (Sequence Diagram)

```
TIMELINE for k=3 example:

phase ────────► IG-build ─► simplify ─► (no spill) ─► select ─► (no coalesce
                                                                  needed)
                                                                  ─► EMIT

┌────────┬────────────────────────┬─────────────────────────────────┐
│ Phase  │ Action                 │ State after phase                │
├────────┼────────────────────────┼─────────────────────────────────┤
│ IG     │ scan live sets, add    │ G = ({a,b,c,d,e},                │
│ build  │ edges                  │      {a-b,a-c,b-c,b-d,c-d,       │
│        │                        │       c-e,d-e})                  │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Simp.  │ push a,e,b,c,d in      │ stack=[a,e,b,c,d]                │
│        │ that order             │ graph empty                      │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Spill  │ none required          │ no potential spills              │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Select │ pop d→R1, c→R2, b→R3,  │ all 5 vars colored, k=3 used     │
│        │ e→R3, a→R1             │                                  │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Coal.  │ no copies in this IR   │ unchanged                        │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Spill  │ no actual spills       │ DONE                             │
│ insert │                        │                                  │
└────────┴────────────────────────┴─────────────────────────────────┘

TIMELINE for k=2 (same example, forced spill):

┌────────┬────────────────────────┬─────────────────────────────────┐
│ Simp.  │ no node has deg < 2    │ stuck → potential spill         │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Spill  │ pick c (highest        │ stack=[c(spill)]                 │
│ pot.   │ degree, lowest weight) │                                  │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Simp.  │ now a,e,b,d all <2     │ stack=[c, a, e, b, d]            │
├────────┼────────────────────────┼─────────────────────────────────┤
│ Select │ pop d→R1, b→R2,        │ when popping c: forbidden=       │
│        │ e→R2, a→R1, c→???      │ {R1,R2}=all colors → ACTUAL SPILL│
├────────┼────────────────────────┼─────────────────────────────────┤
│ Insert │ store/reload c at use  │ c lives in memory; tiny vregs    │
│        │ sites; rebuild IG      │ replace c at each use            │
└────────┴────────────────────────┴─────────────────────────────────┘
```

---

## 4c. Two More Worked Examples

### Example A — Triangle K3 with k=2 (Forces Spill)

```
Three variables x,y,z all simultaneously live (e.g. classic 3-way swap):
            (x)
           /   \
         (y)───(z)        K3 complete graph

  Degrees: x=2, y=2, z=2. No node has deg < k=2.
  Simplify stuck immediately → POTENTIAL SPILL.

  Heuristic picks (say) z. Stack=[z(spill)].
  Remaining: x─y. Both deg=1 < 2.
    push x: stack=[z, x]; remaining {y(0)}.
    push y: stack=[z, x, y]; empty.

  SELECT:
    pop y: forbidden={} → R1
    pop x: forbidden={R1} → R2
    pop z: forbidden={R1, R2} = all 2 → ACTUAL SPILL.

  Result: x→R1, y→R1, z→SPILL.
  Wait — re-check: x→R2, y→R1 (above). Verify: x-y edge → R2≠R1 ✓.

  Lesson: any K_n needs n colors. K3 with k=2 → unavoidable spill.
```

### Example B — Ring K4 with k=2 (Forces Spill)

```
4-node ring (4-cycle):
       (p)───(q)
        │     │
       (s)───(r)

  Edges: p-q, q-r, r-s, s-p
  4-cycle is 2-COLORABLE (bipartite!): {p,r}=R1, {q,s}=R2.

  But add a chord p-r:
       (p)───(q)
        │\    │
        │ \   │
        │  \  │
       (s)───(r)

  Edges: p-q, q-r, r-s, s-p, p-r
  Now p-r-q forms a triangle → needs 3 colors → with k=2 spill required.

  Degrees: p=3, q=2, r=3, s=2. None < 2.
  Stuck → spill candidate p (highest deg).

  Stack=[p(spill)]. Remaining: q-r-s with q-r, r-s. Tree-like.
    push q (deg=1): stack=[p,q]
    push s (deg=1): stack=[p,q,s]
    push r (deg=0): stack=[p,q,s,r]

  SELECT:
    pop r: {} → R1
    pop s: {R1} → R2
    pop q: {R1} → R2
    pop p: forbidden={R2(q), R1(r), R2(s)} = {R1,R2} = full → ACTUAL SPILL

  Result: q,s→R2; r→R1; p→SPILL.
```

### Example C — Standard 5-Var with k=3 (No Spill)

```
Five variables forming a "star + edge" pattern:
              (a)
             / | \
            /  |  \
          (b) (c) (d)
            \  |  /
             \ | /
              (e)
              + edge b-d

  Edges: a-b,a-c,a-d,b-e,c-e,d-e, b-d
  Degrees: a=3, b=3, c=2, d=3, e=3

  k=3, simplify:
    c has deg 2 < 3 → push c. Remaining a:2, b:3, d:3, e:2 (a,e lose 1)
    a has deg 2 < 3 → push a. Remaining b:2, d:2, e:1
    e has deg 1 < 3 → push e. Remaining b:1, d:1
    b has deg 1 < 3 → push b. Remaining d:0
    d has deg 0 < 3 → push d.

  Stack=[c,a,e,b,d]

  SELECT:
    pop d: {} → R1
    pop b: nbrs colored: d=R1 → forbidden{R1} → R2
    pop e: nbrs colored: b=R2, d=R1 → forbidden{R1,R2} → R3
    pop a: nbrs colored: b=R2, d=R1 → forbidden{R1,R2} → R3
    pop c: nbrs colored: a=R3, e=R3 → forbidden{R3} → R1

  Result: a→R3, b→R2, c→R1, d→R1, e→R3   (k=3 sufficient, no spill)
```

---

## 4d. Edge Cases

### Edge Case 1 — Complete Graph K_n Needs Exactly n Colors

```
                (v1)
               / | \                K5: every pair interferes.
              /  |  \               Each vertex has deg = n-1.
            (v2)─┼─(v3)            Chromatic number χ(K_n) = n.
              \\ │ //
              (v4)─(v5)            With k = n-1: ALWAYS one spill
                                    (no n-1 distinct colors fit n vars
              (all pairs all                 sharing one program point).
               connected; n=5)

  Implication for compilers: if program has a point where n+1 vars are
  simultaneously live and target has n registers → at least 1 spill.
  This is a HARD lower bound; no algorithm can do better.
```

### Edge Case 2 — Bipartite Graph Always 2-Colorable

```
A bipartite interference graph (no odd cycles) is always 2-colorable.

  Example:  (a)───(b)        Two-side bipartition: U={a,c}, V={b,d}.
              \   / \         All edges cross U↔V.
               \ /   \        Color U=R1, V=R2.
              (c)───(d)       χ(G) = 2 always.

  Rare in practice (programs typically produce odd cycles via
  3+ simultaneously-live triples), but worth knowing as a sanity
  benchmark: if your interference graph is bipartite, k=2 suffices.
```

### Edge Case 3 — Coalescing Creates a New High-Degree Node

```
Suppose v=2 copy of u, and u, v don't interfere directly:
                                                 
    BEFORE coalesce:           AFTER coalesce (merge u,v → uv):
    (u)──(p)                   (uv)──(p)
      \                          \    \
      (v)──(q)                   (uv)──(q)
        \                              \
        (r)                            (r)
                                                 
    deg(u)=2, deg(v)=2          deg(uv) = |N(u) ∪ N(v)| 
                                       = 3 (p,q,r)

  Risk: if k=3 and uv now has deg=3, it may no longer be safely
  simplifiable, and we may have INTRODUCED a spill that wasn't
  needed before coalescing.

  TWO CONSERVATIVE TESTS prevent this:

  (a) BRIGGS' TEST:
       Coalesce u, v ⇔ the merged node (uv) has FEWER THAN k
       neighbors of degree ≥ k.
       Rationale: those low-degree neighbors will be simplified,
       reducing uv's effective degree below k → uv is safe.

  (b) GEORGE'S TEST (asymmetric):
       Coalesce u, v ⇔ EVERY neighbor of u with degree ≥ k is
       ALSO a neighbor of v.
       Rationale: u "doesn't add new high-deg constraints" beyond
       what v already has → safe.

  Most modern allocators try Briggs first (more permissive),
  falling back to George for precoloring constraints (e.g. fixed
  ABI registers).
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Coalescing tension: aggressive coalescing eliminates│
│ more copies but risks spills; conservative          │
│ coalescing (Briggs/George) provably never makes a   │
│ k-colorable program un-colorable. Always coalesce   │
│ conservatively in production allocators.            │
└─────────────────────────────────────────────────────┘

---

## 4e. Comparison & Trade-off Tables

### Allocator Comparison

```
┌─────────────────┬──────────┬──────────┬────────┬────────────────────┐
│ Allocator       │ Time     │ Spill    │ Speed  │ Used in            │
│                 │ Cmplxty  │ Quality  │        │                    │
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ Chaitin (1981)  │ O(V²+E)  │ Good     │ Slow   │ Original;          │
│                 │          │          │        │ educational        │
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ Chaitin-Briggs  │ O(V²+E)  │ Better   │ Slow   │ GCC ira-color.cc   │
│ (1994)          │          │ (~10-20% │        │                    │
│                 │          │ fewer)   │        │                    │
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ Linear Scan     │ O(N log  │ Worst    │ Fast   │ HotSpot JIT,       │
│ (Poletto/Sarkar)│  N)      │          │        │ early LLVM JIT     │
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ SSA-based       │ O(V+E)   │ Good     │ Fast   │ LLVM SSA RA,       │
│ (Hack/Goos)     │ optimal  │ chordal! │        │ research compilers │
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ PBQP (Partition-│ O(V³)    │ Best     │ Slow   │ LLVM RegAlloc-     │
│ ed Boolean      │ heuristic│ for      │        │ PBQP for irregular │
│ Quadratic Prog) │          │ ARM, x86 │        │ ISAs (ARM, Hexagon)│
├─────────────────┼──────────┼──────────┼────────┼────────────────────┤
│ RegAllocGreedy  │ ~O(V log │ Near-best│ Med.   │ LLVM default       │
│ (split+evict)   │ V)       │          │        │ (default since '11)│
└─────────────────┴──────────┴──────────┴────────┴────────────────────┘
```

### IG k-Coloring vs B-Coloring

```
┌──────────────┬────────────────────────────────────────────────────┐
│ k-coloring   │ Color graph using ≤ k colors. Decision problem:    │
│              │ does χ(G) ≤ k? NP-complete for general G.          │
├──────────────┼────────────────────────────────────────────────────┤
│ B-coloring   │ Stronger: each color must have a "b-vertex" — a    │
│              │ vertex of that color adjacent to all OTHER colors. │
│              │ The b-chromatic number χ_b(G) ≥ χ(G).              │
│              │ Used in research to bound chromatic invariants.    │
│              │ NOT used in production register allocation, but    │
│              │ explains why some heuristics (max-saturation) work.│
└──────────────┴────────────────────────────────────────────────────┘
```

### Spill Heuristics

```
┌──────────────────────┬────────────────────────────────────────────┐
│ Heuristic            │ Formula / Behavior                         │
├──────────────────────┼────────────────────────────────────────────┤
│ Highest degree       │ pick max(degree). Crude; ignores hotness.  │
├──────────────────────┼────────────────────────────────────────────┤
│ Chaitin classic      │ pick min(uses / degree). Approx "least     │
│                      │ benefit per conflict eliminated."          │
├──────────────────────┼────────────────────────────────────────────┤
│ Loop-weighted        │ weight = Σ uses_i × 10^(loop_depth_i).     │
│ (Bernstein 1989)     │ Very expensive to spill in hot loops.      │
├──────────────────────┼────────────────────────────────────────────┤
│ Use-density          │ uses / live_range_length.                  │
│ (Briggs)             │ Long-lived but rarely-used vars are good   │
│                      │ spill candidates.                          │
├──────────────────────┼────────────────────────────────────────────┤
│ Rematerialization-   │ Skip spilling if value is cheap to recom-  │
│ aware                │ pute (e.g., constants, address fold).      │
├──────────────────────┼────────────────────────────────────────────┤
│ Live range splitting │ Split a long live range at a cold point;   │
│ (LLVM RegAllocGreedy)│ each fragment is a smaller alloc problem.  │
└──────────────────────┴────────────────────────────────────────────┘
```

---

## 5. Approach and Algorithm

### Complete Chaitin-Briggs Algorithm

```
CHAITIN_COLOR(interference_graph, k):

  INPUT:
    interference_graph: adjacency set for each node
    k: number of available physical registers

  WHILE graph is not empty:

    Phase 1 — SIMPLIFY:
      WHILE any node v with degree(v) < k exists:
          push v onto color_stack
          remove v from graph (and all its edges)
                               ← degrees of neighbors decrease automatically

    Phase 2 — SPILL (only if Phase 1 stalled):
      IF graph not empty (all remaining nodes have degree >= k):
          v = spill_candidate(remaining_nodes)
              (heuristic: pick v minimizing spill_cost(v) / degree(v))
          mark v as "potential spill"
          push v onto color_stack
          remove v from graph

    REPEAT until graph empty.

  Phase 3 — SELECT:
    WHILE color_stack not empty:
        v = pop color_stack
        re-add v to graph with its original neighbors
        forbidden = {color[u] for u in neighbors(v) if u is colored}
        if |forbidden| < k:                        ← at least 1 color available
            color[v] = lowest color NOT in forbidden
        else:                                       ← all k colors taken
            color[v] = SPILLED                      ← actual spill confirmed
            generate load/store code for v
            (break v's live range at each use)

  RETURN color[] assignment

SPILL COST HEURISTIC:
  spill_cost(v) ≈ (number of uses of v in code) × (loop_nesting_depth)
  Spilling a variable inside a hot loop is expensive.
  Chaitin uses: spill_weight = uses / def_sites (loop-depth weighted).
  Pick spill candidate with LOWEST spill_weight.
```

### Chaitin vs Briggs Improvement

```
CHAITIN (1981):
  - Potential spills are selected before coloring.
  - If a potential spill gets colored in Select phase (lucky), no
    actual spill code is generated — this is called an "optimistic spill."

BRIGGS (1994) — key improvement:
  - Chaitin marks a node "spilled" eagerly if it cannot be simplified.
  - Briggs observes: even if a node cannot be safely simplified,
    it MIGHT still be colorable after its neighbors are removed.
    ("Optimistic coloring" — assume we'll find a color; try it during Select.)
  - If no color is found during Select → actual spill.
  - This reduces unnecessary spills compared to Chaitin's conservative approach.

RESULT: Briggs' improvement reduces spills by ~10-20% on average.
GCC and LLVM both implement the Briggs variant.
```

---

## 6. Annotated Solution

### Python Implementation

```python
from typing import Dict, Set, List, Optional, Tuple
from collections import defaultdict


def build_interference_graph(liveness_sets: List[Set[str]]) -> Dict[str, Set[str]]:
    """
    Build interference graph from per-instruction liveness sets.

    Args:
        liveness_sets: liveness_sets[i] = set of variables live AFTER instruction i

    Returns:
        interference: interference[v] = set of variables that interfere with v
    """
    interference: Dict[str, Set[str]] = defaultdict(set)

    for live_set in liveness_sets:
        live = list(live_set)
        # Every pair of simultaneously live variables interferes
        for i in range(len(live)):
            for j in range(i + 1, len(live)):
                u, v = live[i], live[j]
                interference[u].add(v)
                interference[v].add(u)

    return dict(interference)


def chaitin_color(
    interference: Dict[str, Set[str]],
    k: int,
    spill_cost: Optional[Dict[str, float]] = None
) -> Dict[str, Optional[int]]:
    """
    Chaitin-Briggs graph coloring register allocator.

    Args:
        interference: adjacency sets (interference[v] = set of interfering variables)
        k:            number of available physical registers
        spill_cost:   spill_cost[v] = cost of spilling v (default: 1.0 for all)

    Returns:
        color: color[v] = register number (1..k), or None if v is spilled
    """
    nodes = set(interference.keys())
    # Ensure all nodes appear even if they have no interferences
    for v, neighbors in interference.items():
        nodes.update(neighbors)

    if spill_cost is None:
        spill_cost = {v: 1.0 for v in nodes}

    # Work on a mutable copy of the graph
    # degree[v] = number of still-present neighbors
    graph: Dict[str, Set[str]] = {v: set(interference.get(v, set())) for v in nodes}

    color_stack: List[Tuple[str, bool]] = []  # (node, is_potential_spill)

    print(f"\n=== Chaitin Coloring (k={k}) ===")
    print(f"Nodes: {sorted(nodes)}")
    print(f"Edges: {[(u,v) for u in sorted(graph) for v in sorted(graph[u]) if u < v]}")

    # ---- Phases 1 & 2: Simplify and Spill ----
    iteration = 0
    while graph:
        iteration += 1
        # Phase 1: find a node with degree < k
        simplifiable = [v for v in graph if len(graph[v]) < k]

        if simplifiable:
            # Pick any (here: lowest degree for determinism)
            v = min(simplifiable, key=lambda x: len(graph[x]))
            is_spill = False
            print(f"  Iter {iteration}: SIMPLIFY {v} (degree={len(graph[v])})")
        else:
            # Phase 2: all degrees >= k, must spill
            # Pick spill candidate: minimizes spill_cost / degree
            v = min(graph.keys(),
                    key=lambda x: spill_cost.get(x, 1.0) / max(len(graph[x]), 1))
            is_spill = True
            print(f"  Iter {iteration}: POTENTIAL SPILL {v} (degree={len(graph[v])}, "
                  f"spill_weight={spill_cost.get(v,1.0)/len(graph[v]):.2f})")

        color_stack.append((v, is_spill))

        # Remove v from graph
        for neighbor in graph[v]:
            graph[neighbor].discard(v)
        del graph[v]

    # ---- Phase 3: Select (color by popping stack) ----
    print(f"\n  --- Select Phase ---")
    color: Dict[str, Optional[int]] = {}

    while color_stack:
        v, was_potential_spill = color_stack.pop()

        # Find which colors are used by already-colored neighbors
        forbidden: Set[int] = set()
        for neighbor in interference.get(v, set()):
            if neighbor in color and color[neighbor] is not None:
                forbidden.add(color[neighbor])

        # Assign lowest available color
        assigned = None
        for c in range(1, k + 1):
            if c not in forbidden:
                assigned = c
                break

        if assigned is not None:
            color[v] = assigned
            print(f"  Pop {v}: forbidden={sorted(forbidden)} → assign R{assigned}"
                  + (" (optimistic: potential spill → colored!)" if was_potential_spill else ""))
        else:
            color[v] = None  # actual spill
            print(f"  Pop {v}: forbidden={sorted(forbidden)} → *** SPILLED *** "
                  f"(all {k} colors taken by {sorted(forbidden)})")

    return color


def print_register_assignment(
    color: Dict[str, Optional[int]],
    interference: Dict[str, Set[str]]
) -> None:
    """Print the final register assignment and verify it."""
    print("\n=== Final Register Assignment ===")
    reg_names = {1: "R1/rax", 2: "R2/rbx", 3: "R3/rcx", 4: "R4/rdx"}

    for v in sorted(color.keys()):
        r = color[v]
        if r is not None:
            print(f"  {v} → {reg_names.get(r, f'R{r}')}")
        else:
            print(f"  {v} → SPILLED (load/store from stack)")

    # Verify: no two interfering variables have the same color
    print("\n=== Verification ===")
    ok = True
    for v in sorted(color.keys()):
        for u in sorted(interference.get(v, set())):
            if u > v and color[v] is not None and color[u] is not None:
                if color[v] == color[u]:
                    print(f"  CONFLICT: {v} and {u} both assigned R{color[v]}!")
                    ok = False
    if ok:
        print("  All interference constraints satisfied.")


# ==============================
# DEMO
# ==============================
if __name__ == "__main__":
    # Liveness sets after each instruction:
    # After 1: {a}
    # After 2: {a, b}
    # After 3: {a, b, c}
    # After 4: {b, c, d}
    # After 5: {c, d, e}
    liveness = [
        {"a"},
        {"a", "b"},
        {"a", "b", "c"},
        {"b", "c", "d"},
        {"c", "d", "e"},
    ]

    print("=== Building Interference Graph ===")
    ig = build_interference_graph(liveness)
    for v in sorted(ig):
        print(f"  {v}: interferes with {sorted(ig[v])}")

    # --- k=3: should color without spilling ---
    spill_cost = {"a": 2, "b": 3, "c": 4, "d": 2, "e": 1}
    color3 = chaitin_color(ig, k=3, spill_cost=spill_cost)
    print_register_assignment(color3, ig)

    # --- k=2: forces a spill ---
    print("\n" + "="*50)
    print("k=2: forcing a spill scenario")
    color2 = chaitin_color(ig, k=2, spill_cost=spill_cost)
    print_register_assignment(color2, ig)
```

### C Implementation (Compiler Back-End Style)

```c
/*
 * chaitin_color.c — Chaitin-Briggs graph coloring register allocator.
 *
 * Implements:
 *   1. Interference graph construction from liveness sets
 *   2. Chaitin simplify/spill/select algorithm
 *   3. Spill cost heuristic: uses/degree
 *
 * Used in:
 *   - GCC: gcc/ira-color.cc  (full Chaitin-Briggs with Briggs improvement)
 *   - LLVM: lib/CodeGen/RegAllocBasic.cpp (simplified; RegAllocGreedy is more complex)
 */

#include <stdio.h>
#include <string.h>
#include <stdbool.h>
#include <limits.h>

#define MAX_VARS 32
#define NO_COLOR  0   /* uncolored / spilled */

typedef struct {
    /* Adjacency matrix: interfere[i][j] = 1 if i and j interfere */
    bool interfere[MAX_VARS][MAX_VARS];
    /* Current degree in working graph (decreases as nodes are removed) */
    int  degree[MAX_VARS];
    /* Whether node is still present in working graph */
    bool present[MAX_VARS];
    int  N;  /* number of variables */
} IntfGraph;

/* Stack for color_stack during simplify/select */
typedef struct {
    int  node[MAX_VARS];
    bool potential_spill[MAX_VARS];
    int  top;
} ColorStack;

/* Initialize interference graph with N nodes */
void ig_init(IntfGraph *g, int N) {
    g->N = N;
    memset(g->interfere, 0, sizeof(g->interfere));
    memset(g->degree,    0, sizeof(g->degree));
    for (int i = 0; i < N; i++) g->present[i] = true;
}

/* Add an interference edge between u and v */
void ig_add_edge(IntfGraph *g, int u, int v) {
    if (!g->interfere[u][v]) {
        g->interfere[u][v] = g->interfere[v][u] = true;
        g->degree[u]++;
        g->degree[v]++;
    }
}

/*
 * Remove node v from the working graph.
 * Decrements degree of all its (present) neighbors.
 */
static void ig_remove(IntfGraph *g, int v) {
    g->present[v] = false;
    for (int u = 0; u < g->N; u++) {
        if (g->present[u] && g->interfere[v][u]) {
            g->degree[u]--;
        }
    }
}

/*
 * chaitin_color — main register allocation algorithm.
 *
 * @param g           interference graph
 * @param k           number of physical registers
 * @param spill_cost  estimated spill cost per variable
 * @param color_out   output: color_out[v] = register (1..k) or 0 if spilled
 *
 * Returns: number of variables spilled (0 = perfect coloring)
 */
int chaitin_color(
    IntfGraph *g,
    int k,
    const float spill_cost[MAX_VARS],
    int color_out[MAX_VARS])
{
    ColorStack  stk   = { .top = 0 };
    int  total_nodes  = g->N;
    int  removed_cnt  = 0;
    int  actual_spills = 0;

    memset(color_out, 0, MAX_VARS * sizeof(int));

    /* ---- Simplify + Spill ---- */
    while (removed_cnt < total_nodes) {
        int found_simplifiable = -1;

        /* Phase 1: find any node with degree < k */
        for (int v = 0; v < g->N; v++) {
            if (g->present[v] && g->degree[v] < k) {
                found_simplifiable = v;
                break;  /* take first found */
            }
        }

        if (found_simplifiable >= 0) {
            /* Simplify: safely push and remove */
            int v = found_simplifiable;
            stk.node[stk.top]           = v;
            stk.potential_spill[stk.top] = false;
            stk.top++;
            ig_remove(g, v);
            removed_cnt++;
        } else {
            /* Phase 2: all nodes have degree >= k; must spill */
            /* Spill candidate: minimizes spill_cost[v] / degree[v] */
            int   best_v    = -1;
            float best_w    = 1e30f;
            for (int v = 0; v < g->N; v++) {
                if (!g->present[v]) continue;
                float w = spill_cost[v] / (float)(g->degree[v] > 0 ? g->degree[v] : 1);
                if (w < best_w) {
                    best_w = w;
                    best_v = v;
                }
            }
            stk.node[stk.top]           = best_v;
            stk.potential_spill[stk.top] = true;
            stk.top++;
            ig_remove(g, best_v);
            removed_cnt++;
        }
    }

    /* ---- Select: pop stack and assign colors ---- */
    while (stk.top > 0) {
        stk.top--;
        int v = stk.node[stk.top];

        /* Find colors used by already-colored neighbors */
        bool forbidden[MAX_VARS + 1];  /* 1-indexed colors */
        memset(forbidden, 0, sizeof(forbidden));
        for (int u = 0; u < g->N; u++) {
            if (g->interfere[v][u] && color_out[u] != NO_COLOR) {
                forbidden[color_out[u]] = true;
            }
        }

        /* Assign lowest available color */
        int assigned = NO_COLOR;
        for (int c = 1; c <= k; c++) {
            if (!forbidden[c]) {
                assigned = c;
                break;
            }
        }

        if (assigned != NO_COLOR) {
            color_out[v] = assigned;
        } else {
            /* Actual spill: all k colors taken by neighbors */
            color_out[v] = NO_COLOR;
            actual_spills++;
        }
    }

    return actual_spills;
}

/* ---- Demo ---- */
int main(void) {
    const char *NAMES[] = {"a","b","c","d","e"};
    const int N = 5;
    /* a=0, b=1, c=2, d=3, e=4 */

    IntfGraph g;
    ig_init(&g, N);
    ig_add_edge(&g, 0, 1);  /* a-b */
    ig_add_edge(&g, 0, 2);  /* a-c */
    ig_add_edge(&g, 1, 2);  /* b-c */
    ig_add_edge(&g, 1, 3);  /* b-d */
    ig_add_edge(&g, 2, 3);  /* c-d */
    ig_add_edge(&g, 2, 4);  /* c-e */
    ig_add_edge(&g, 3, 4);  /* d-e */

    float spill_cost[MAX_VARS] = {2,3,4,2,1};  /* higher = more costly to spill */
    int   color[MAX_VARS];

    printf("=== Chaitin Coloring k=3 ===\n\n");
    int spills = chaitin_color(&g, 3, spill_cost, color);

    printf("\nRegister Assignment:\n");
    for (int v = 0; v < N; v++) {
        if (color[v])
            printf("  %s → R%d\n", NAMES[v], color[v]);
        else
            printf("  %s → SPILLED\n", NAMES[v]);
    }
    printf("Actual spills: %d\n\n", spills);

    /* Verify: no two interfering vars share a register */
    bool ok = true;
    for (int u = 0; u < N; u++) {
        for (int v = u+1; v < N; v++) {
            if (g.interfere[u][v] && color[u] && color[v] && color[u]==color[v]) {
                printf("CONFLICT: %s and %s both R%d!\n", NAMES[u], NAMES[v], color[u]);
                ok = false;
            }
        }
    }
    if (ok) printf("Verification: all constraints satisfied.\n");

    return 0;
}
```

---

## 7. Dry Run

### Simplify Phase: Step-by-Step Removal

```
INITIAL STATE (k=3):
  Graph:  a(2)-b(3)-c(4)-d(3)-e(2)
  Edges:  a-b, a-c, b-c, b-d, c-d, c-e, d-e
  degree: a=2, b=3, c=4, d=3, e=2

Nodes with degree < 3: a(2), e(2)
Pick a (first found):

STEP 1: Remove a
  Stack: [(a, spill=False)]
  Remove a → neighbors b,c lose 1 degree
  degree: b=2, c=3, d=3, e=2  (a removed)
  Nodes with degree < 3: b(2), e(2)

STEP 2: Remove b (first with degree < 3)
  Stack: [(a,F), (b,F)]
  Remove b → neighbors c,d lose 1 degree
  degree: c=2, d=2, e=2  (a,b removed)
  All remaining have degree < 3!

STEP 3: Remove c
  Stack: [(a,F), (b,F), (c,F)]
  Remove c → neighbors d,e lose 1 degree
  degree: d=1, e=1

STEP 4: Remove d
  Stack: [(a,F), (b,F), (c,F), (d,F)]
  Remove d → e loses 1 degree
  degree: e=0

STEP 5: Remove e
  Stack: [(a,F), (b,F), (c,F), (d,F), (e,F)]
  Graph empty.

No spill candidates were needed! All 5 nodes simplified safely.
```

### Select Phase: Popping Stack and Assigning Colors

```
Color stack (top at right, pop from right): [a, b, c, d, e]

POP e:
  Neighbors in interference graph: c, d
  Currently colored: none
  Forbidden: {}
  Assign e = R1 (lowest available)
  Assigned: {e:R1}

POP d:
  Neighbors: b, c, e
  Colored: e=R1
  Forbidden: {R1}
  Assign d = R2
  Assigned: {d:R2, e:R1}

POP c:
  Neighbors: a, b, d, e
  Colored: d=R2, e=R1
  Forbidden: {R1, R2}
  Assign c = R3
  Assigned: {c:R3, d:R2, e:R1}

POP b:
  Neighbors: a, c, d
  Colored: c=R3, d=R2
  Forbidden: {R2, R3}
  Assign b = R1
  Assigned: {b:R1, c:R3, d:R2, e:R1}

POP a:
  Neighbors: b, c
  Colored: b=R1, c=R3
  Forbidden: {R1, R3}
  Assign a = R2
  Assigned: {a:R2, b:R1, c:R3, d:R2, e:R1}

FINAL COLORING (one valid assignment):
  a → R2    b → R1    c → R3    d → R2    e → R1

Note: a and d both get R2, but they do NOT interfere (no a-d edge) → valid!
Similarly b and e both get R1, but they do NOT interfere (no b-e edge) → valid!

GENERATED ASSEMBLY (conceptual, x86-like):
  1: rax = ...            ; a → rax (R2)
  2: r1  = ...            ; b → r1  (R1)
  3: rcx = rax + r1       ; c → rcx (R3): reads a(rax), b(r1), writes c(rcx)
  4: rax = rax * rcx      ; d → rax (R2): reads a(rax), c(rcx), writes d(rax)
                          ; (a is dead after line 4, so rax can be reused for d)
  5: r1  = r1 + rax       ; e → r1  (R1): reads b(r1), d(rax), writes e(r1)
                          ; (b is dead after line 5, so r1 can be reused for e)
  6: ret rcx + rax + r1   ; reads c(rcx), d(rax), e(r1)

3 physical registers used. Optimal!
```

---

## 8. Coalescing: Eliminating Copy Instructions

### What is Coalescing?

```
A COPY INSTRUCTION (mov e, d) exists when:
  - The compiler assigns variable e the value of variable d
  - e and d will later be used independently

Example:
  e = d + 0  (identity copy, often produced by SSA phi-node removal)

If d and e can be assigned the SAME register, the copy is free:
  e → R1, d → R1  →  mov R1, R1  =  no-op  →  eliminate the copy

COALESCING is the process of merging copy-related nodes in the
interference graph, subject to the constraint that they don't interfere.

CONSERVATIVE COALESCING (Briggs 1994):
  Merge nodes u and v if the merged node has fewer than k neighbors
  with degree >= k. This guarantees the merged node is still simplifiable.
  (Safe: never requires an additional spill.)

AGGRESSIVE COALESCING (George-Appel 1996):
  Merge u and v if every neighbor of u that has degree >= k
  is also a neighbor of v. (May require splitting later if a spill results.)
```

### Coalescing Example

```
Suppose we have an extra variable e2 that is a copy of d:
  5: e2 = d          ← copy instruction
  6: e  = b + e2

New interference graph would have both e2 and d as nodes.
e2 is live at line 5 (after being defined).
d  is live at line 5 (used in the copy).
→ e2 and d ARE live at the same point, so they DO interfere.
→ Cannot coalesce e2 and d (they interfere).

Alternative scenario: suppose e2 = d is the LAST use of d.
Then d's live range ENDS at line 5 (the copy).
e2's live range STARTS at line 5.
At line 5: d is read (and dies), e2 is written.
→ d and e2 do NOT both appear in the live set simultaneously.
→ No interference edge between d and e2.
→ COALESCING LEGAL: merge d and e2 → both get the same register.
→ Copy instruction becomes mov RX, RX → eliminated!

PRACTICAL IMPACT:
  In SSA-based compilers (LLVM, GCC), phi-node elimination generates
  many copy instructions. Coalescing eliminates 30-60% of copies in
  typical code, significantly reducing register pressure and instruction count.
```

---

## 9. Complexity Analysis

```
INTERFERENCE GRAPH CONSTRUCTION:
  For each program point p, liveness set has at most V variables.
  Pairs of interfering variables: O(V²) per point, O(V² × program_length).
  In practice: O(V × E_cfg) where E_cfg = control flow graph edges.

CHAITIN SIMPLIFY/SPILL LOOP:
  Each iteration: scan all V nodes for degree < k → O(V)
  Each removal: update degrees of ≤ V neighbors → O(V)
  Total simplify: O(V²) worst case (V iterations × V scan)
  With adjacency list + degree tracking: O(V + E) amortized

CHAITIN SELECT (color assignment):
  Pop V nodes from stack → O(V)
  For each node: scan all V neighbors for forbidden colors → O(V)
  TOTAL: O(V²) in worst case, O(V + E) amortized with sets

OVERALL: O(V² + E)  or  O(V × (V + E) / V) = O(V + E) amortized

GRAPH COLORING (decision problem):
  NP-complete for general graphs.
  For chordal graphs (interference graphs from programs): O(V + E).
  For k ≤ 2: polynomial (2-colorability = bipartiteness check).
  For k ≥ 3: NP-complete in general.

WHY IT WORKS IN PRACTICE:
  Chaitin's greedy heuristic is O(V+E) and optimal for chordal graphs.
  Compiler-generated interference graphs are empirically near-chordal.
  Spill rate is typically < 5% of variables for well-written programs.
```

---

## 10. LLVM RegAllocGreedy vs Classic Chaitin

```
CLASSIC CHAITIN-BRIGGS            LLVM RegAllocGreedy
─────────────────────────         ──────────────────────────────────────────
Unit:       virtual register       Unit: live interval (contiguous range)
Data struct: interference graph    Data struct: sorted interval list
Sort:        graph simplification  Sort: by live interval START position
Coloring:    graph select phase    Coloring: linear scan + priority queue
Spill:       node removal          Spill: interval eviction + splitting
Coalesce:    graph merging         Coalesce: copy hint folding
Heuristic:   spill_cost/degree     Heuristic: interval weight = uses × freq

LINEAR SCAN (Poletto & Sarkar 1999) — intermediate approach:
  Intervals sorted by start position.
  Greedy assignment: for each new interval, assign a free register.
  If no register free: evict the interval with the latest end point.
  O(n log n) — much faster than graph coloring, less optimal.

LLVM RegAllocGreedy enhancements:
  1. EVICTION: if the new interval is "more important" than an active
     interval, evict the less important one (instead of spilling the new one).
  2. SPLITTING: instead of fully spilling a long interval, split it
     at a cheap point (e.g., across a cold code path). Each fragment
     is shorter and easier to allocate.
  3. REGION-BASED: uses machine block frequency info to prioritize
     allocating in hot code regions.
  4. REMATERIALIZATION: if a spilled variable can be cheaply recomputed
     (e.g., a constant), emit a recompute instead of a load.

PRACTICAL PERFORMANCE COMPARISON:
  Chaitin-Briggs:  fewer spills, but O(V²) build time; complex implementation
  Linear scan:     fast (used in JIT like early LLVM, Java HotSpot); more spills
  RegAllocGreedy:  best of both: fast with eviction/splitting; LLVM's default
```

---

## 11. Connection to Production Code

### GCC: `gcc/ira-color.cc`

```
GCC's Integrated Register Allocator (IRA) uses Chaitin-Briggs:

  ira_color() in ira-color.cc:
    1. color_allocno() for each allocno (allocation unit, similar to vreg)
    2. HARD_REG_SET used_hard_regs — bitmap of forbidden physical regs
    3. Iterates allocnos in "bucket" order (sorted by priority/spill cost)
    4. find_allocno_color() assigns a hard register from the available set

  SPILL HEURISTIC in GCC:
    Each allocno has a "priority" = uses × freq / (size × mem_optimized)
    Higher priority → allocate first → less likely to be spilled

  GCC's IRA is regional: splits the CFG into allocation regions,
  runs Chaitin-Briggs per region, then resolves boundaries.
  This handles large functions more efficiently than a monolithic pass.
```

### LLVM: `lib/CodeGen/RegAllocGreedy.cpp`

```
Key data structures in RegAllocGreedy:
  LiveIntervals &LIS           — maps virtual register → live interval
  MachineRegisterInfo &MRI     — virtual register information
  RegisterClassInfo RCI        — which physical regs are allocatable per class
  PriorityQueue<LiveInterval>  — sorted by spill weight (for eviction decisions)

Key methods:
  selectOrSplit(VirtReg, Hints) — main allocation entry per live interval
    1. Try to allocate using hints (preferred register from copy hints)
    2. Try each candidate physical register
    3. If interference: try to evict the interfering interval
    4. If eviction fails: try splitting at a cheaper point
    5. If splitting fails: spill

  calcSpillWeights() — computes spill weight as:
    weight = sum(use_frequency × loop_depth²) / interval_length
    High weight = very expensive to spill (used often in hot loops)

SPLITTING in RegAllocGreedy:
  A long live interval crossing a function call must be saved/restored.
  Instead: split the interval at the call site.
    Before call: spill to stack  (or callee-saved register)
    After  call: reload from stack (or callee-saved register)
  Each fragment is a shorter interval, potentially allocatable to a
  different register without crossing the problematic call boundary.
```

### DSP Firmware: Register Pressure in Hot Loops

```
In Qualcomm Hexagon DSP code (used in ADSP algorithms):
  - Hexagon has 32 general-purpose registers
  - VLIW: 4 instructions per packet; all must share the same register file
  - Nested sensor fusion loops have very high register pressure

Register allocation quality directly affects:
  1. SPILL COUNT: each spill = 1 store + 1 load = 2 extra instructions per use
  2. PACKET FILL: spill/reload instructions reduce packet utilization
     (fewer useful operations per cycle)

Chaitin-Briggs with loop-aware spill costs (spill_cost × loop_depth²)
is critical for Hexagon code quality:
  Variables used inside a loop: very expensive to spill (many load/stores)
  Variables used once outside a loop: cheap to spill if needed

LLVM's Hexagon backend (HexagonRegisterInfo.cpp) uses RegAllocGreedy
with target-specific hints to prefer certain registers for cross-packet
value passing, exploiting Hexagon's register forwarding hardware.
```

---

## 12. Interview Tips

1. **State the reduction clearly.** "Register allocation = k-coloring an interference graph where nodes are variables, edges are live-range overlaps, and colors are physical registers." This single sentence frames the whole problem.

2. **Know Chaitin's theorem cold.** "If a node has fewer than k neighbors, it can always be colored after its neighbors are colored." This is the entire theoretical basis for the simplification step. Derive it: at most k-1 colors are forbidden, and we have k colors available.

3. **Walk through all three phases.** Simplify (push low-degree nodes, remove from graph), Spill (remove high-degree candidate when stuck), Select (pop stack, assign lowest available color). The phasing is the algorithm.

4. **Explain why spills are "potential" until Select.** A node that couldn't be simplified might still be colorable if its neighbors happen to use fewer than k distinct colors. This is Briggs' "optimistic coloring" insight — a key improvement over Chaitin.

5. **Discuss coalescing naturally.** Copy instructions motivate coalescing. Two variables connected by a copy but not by an interference edge can share a register — the copy becomes a no-op. This bridges liveness analysis with code quality optimization.

6. **Know the modern alternative.** Linear scan is O(n log n) and used in JIT compilers (speed matters more than quality). RegAllocGreedy adds eviction and splitting to approach graph-coloring quality with near-linear-scan speed. This shows awareness of the quality-vs-compilation-speed trade-off.
