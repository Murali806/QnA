# Q56 — Topological Sort and Critical Path in a Build Dependency DAG

**Difficulty:** Medium
**Source:** Google Bazel `src/main/cpp/blaze_util.cc` — build target dependency resolution; Linux `kernel/module/main.c` — module load order; LLVM pass ordering (`llvm/lib/IR/PassManager.cpp`)
**Topic:** Topological Sort, DAG Scheduling, Critical Path, Kahn's Algorithm

---

## 1. Problem Statement

### Formal Definition

Given a Directed Acyclic Graph (DAG) G = (V, E) where:
- Each vertex v has a **duration** `d[v]` (e.g., compile time in seconds)
- Each directed edge `(u, v)` means "u must complete before v can start"
- The graph has N vertices and M edges

**Part A — Topological Sort (Kahn's Algorithm):**
Find a linear ordering of all vertices such that for every edge `(u, v)`, u appears before v.
Detect whether a cycle exists (if result contains fewer than N nodes, a cycle was found).

**Part B — Critical Path:**
Compute `earliest_finish[v]` for every vertex (the earliest possible time at which v can finish, assuming optimal scheduling of predecessors). The **critical path** is the longest path through the DAG from any source to any sink. Its length equals the minimum total project duration.

```
earliest_finish[v] = d[v]  +  max{ earliest_finish[u]  for all (u,v) in E }
                   = d[v]                               if v has no predecessors
```

The **slack** of a vertex measures how much it can be delayed without extending the project:
```
latest_start[v]  = latest_finish[v] - d[v]
latest_finish[v] = min{ latest_start[w]  for all (v,w) in E }
                 = project_duration       if v has no successors
slack[v]         = latest_start[v] - (earliest_finish[v] - d[v])
                 = latest_start[v] - earliest_start[v]
```
Vertices with `slack[v] == 0` lie on the critical path.

### Constraints

- 1 ≤ N ≤ 10^5 vertices (build targets), 0 ≤ M ≤ 5×10^5 edges
- 1 ≤ d[v] ≤ 10^4 (duration in arbitrary units)
- Graph is guaranteed to be a DAG for Part B (Part A detects cycles)
- All edges represent "hard" dependencies (cannot start until predecessor finishes)

### What Are We Computing?

```
TOPOLOGICAL SORT:   A build order that respects all dependencies.
                    Multiple valid orderings usually exist.
                    Kahn's: BFS on in-degrees; DFS-based: post-order reverse.

CRITICAL PATH:      The bottleneck chain of tasks.
                    No matter how many parallel machines you have,
                    the project CANNOT finish faster than the critical-path length.
                    Reducing any non-critical task has ZERO effect on total time.
```

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│            TOPO SORT + CRITICAL PATH PIPELINE                    │
└──────────────────────────────────────────────────────────────────┘

   ┌────────────┐    ┌────────────┐    ┌────────────┐
   │  PARSE     │    │  BUILD     │    │  COMPUTE   │
   │  BUILD     │───►│  ADJACENCY│───►│ IN-DEGREES │
   │  RULES     │    │  LIST      │    │            │
   └────────────┘    └────────────┘    └─────┬──────┘
                                              │
                                              ▼
                                       ┌────────────┐
                                       │  SEED Q    │
                                       │ in-deg = 0 │
                                       └─────┬──────┘
                                              │
                       ┌──────────────────────┼─────────────────┐
                       ▼                      ▼                 ▼
                ┌────────────┐         ┌────────────┐    ┌────────────┐
                │  KAHN BFS  │         │  CYCLE?    │    │ TOPO ORDER │
                │  pop, emit│────────►│  cnt < N ? │───►│   READY    │
                │  decrement │         │  YES: FAIL │    │            │
                └─────┬──────┘         └────────────┘    └─────┬──────┘
                      │                                          │
                      └──────────────────────────────────────────┤
                                                                  ▼
                                                          ┌────────────┐
                                                          │  FORWARD   │
                                                          │  PASS      │
                                                          │  (ef[v])   │
                                                          └─────┬──────┘
                                                                 │
                                                                 ▼
                                                          ┌────────────┐
                                                          │  BACKWARD  │
                                                          │  PASS      │
                                                          │  (ls[v])   │
                                                          └─────┬──────┘
                                                                 │
                                                                 ▼
                                                          ┌────────────┐
                                                          │ SLACK = 0  │
                                                          │ → CRITICAL │
                                                          │   PATH     │
                                                          └────────────┘

  Two problems share ONE substrate (the topo order):
    Topo sort gives a SAFE order; critical path tells you the BOTTLENECK.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Topological order is the substrate on which DP for  │
│ critical path runs in O(V+E): processing in topo    │
│ order means every predecessor's ef[u] is final when │
│ we compute ef[v].                                   │
└─────────────────────────────────────────────────────┘

### Why Build Systems Need Topological Sort

```
A build system such as Bazel or Make maintains a dependency graph:
  - Node  = a build target (library, binary, test)
  - Edge  = a dependency (target A needs target B to be built first)

Without topological sort: a target might be compiled before one of its
headers is generated, producing a broken build.

Topological sort gives a SAFE BUILD ORDER.
Because the graph is a DAG (circular dependencies are rejected at
rule-evaluation time), a valid order always exists.

Example from Linux kernel module loading (modules.dep):
  module_A depends on module_B, module_C
  module_B depends on module_D
  modprobe resolves the dependency graph and loads in topological order:
    D → B → C → A  (or D → C → B → A — both are valid)
```

### Why Critical Path Matters

```
Suppose you have a 7-target build graph and unlimited CPU cores.
The BEST you can do is process independent targets in parallel.
The WORST case is determined by the longest sequential dependency chain.

Example: if A(3s) → C(2s) → F(4s) is a chain:
  Total time >= 3 + 2 + 4 = 9 s  regardless of how many cores you have.
  Buying 100 more servers does not help compile F faster if C is not done,
  and C cannot start until A finishes.

Critical path analysis tells you EXACTLY which targets are the bottleneck.
Only optimizing (caching, parallelizing) critical-path targets speeds up
the build. Non-critical targets have slack and can be deferred.
```

---

## 3. Kahn's Algorithm: Key Idea

```
IN-DEGREE of a node = number of edges coming INTO it
                    = number of prerequisites that must finish first

OBSERVATION:
  A node with in-degree 0 has no unmet prerequisites → can run immediately.

KAHN'S ALGORITHM:
  1. Compute in_degree[v] for all v.
  2. Enqueue all v with in_degree[v] == 0.
  3. While queue not empty:
       u = dequeue
       append u to topological order
       for each neighbor w of u:
           in_degree[w] -= 1
           if in_degree[w] == 0: enqueue w
  4. If len(topo_order) < N: graph has a cycle (some nodes were never
     reachable because their in-degree never reached 0).

CYCLE DETECTION:
  A cycle means nodes in the cycle are forever "waiting" for each other.
  Their in-degrees never reach 0, so they never enter the queue.
  After the loop, if |topo_order| < N, the missing nodes form cycles.
```

---

## 4. Visual Walkthrough

### The Build Graph: 7 Targets

```
NODE  Duration(s)   Meaning
 A       3          Core library compile
 B       5          Another library compile
 C       2          Module that needs A
 D       1          Shared helper, needs A and B
 E       3          Module that needs B
 F       4          Final binary, needs C
 G       2          Final test, needs D and E

EDGES (u → v means "v depends on u"):
  A → C
  A → D
  B → D
  B → E
  C → F
  D → G
  E → G

GRAPH PICTURE:

    A(3)─────────►C(2)────────►F(4)
      \                         
       \──────────►D(1)─────────►G(2)
                   ▲             ▲
    B(5)───────────┘             │
      \                          │
       \──────────►E(3)──────────┘

Sources (in-degree 0): A, B
Sinks   (out-degree 0): F, G
```

### Computing In-Degrees

```
Vertex   Incoming Edges       in_degree
  A      (none)                   0
  B      (none)                   0
  C      A→C                      1
  D      A→D, B→D                 2
  E      B→E                      1
  F      C→F                      1
  G      D→G, E→G                 2
```

### Kahn's BFS Trace

```
Initial queue (in_degree == 0): [A, B]
topo_order = []

STEP 1: dequeue A (in_degree=0)
  topo_order = [A]
  Process A's neighbors: C, D
    in_degree[C]: 1 → 0  → enqueue C
    in_degree[D]: 2 → 1
  queue = [B, C]

STEP 2: dequeue B (in_degree=0)
  topo_order = [A, B]
  Process B's neighbors: D, E
    in_degree[D]: 1 → 0  → enqueue D
    in_degree[E]: 1 → 0  → enqueue E
  queue = [C, D, E]

STEP 3: dequeue C (in_degree=0)
  topo_order = [A, B, C]
  Process C's neighbors: F
    in_degree[F]: 1 → 0  → enqueue F
  queue = [D, E, F]

STEP 4: dequeue D (in_degree=0)
  topo_order = [A, B, C, D]
  Process D's neighbors: G
    in_degree[G]: 2 → 1
  queue = [E, F]

STEP 5: dequeue E (in_degree=0)
  topo_order = [A, B, C, D, E]
  Process E's neighbors: G
    in_degree[G]: 1 → 0  → enqueue G
  queue = [F, G]

STEP 6: dequeue F (in_degree=0)
  topo_order = [A, B, C, D, E, F]
  No neighbors.
  queue = [G]

STEP 7: dequeue G (in_degree=0)
  topo_order = [A, B, C, D, E, F, G]
  No neighbors.
  queue = []

Result: [A, B, C, D, E, F, G]  — valid topological order
        len = 7 == N  →  no cycle detected
```

### Critical Path Computation

```
FORWARD PASS: earliest_finish[v] = d[v] + max(earliest_finish[predecessors])
Process in topological order: A, B, C, D, E, F, G

  earliest_start[v]  = max(earliest_finish[u]) for all predecessors u
                     = 0 if no predecessors

  A: no preds  → earliest_start=0  earliest_finish = 0+3 = 3
  B: no preds  → earliest_start=0  earliest_finish = 0+5 = 5
  C: preds={A} → earliest_start=3  earliest_finish = 3+2 = 5
  D: preds={A,B} → earliest_start=max(3,5)=5  earliest_finish = 5+1 = 6
  E: preds={B} → earliest_start=5  earliest_finish = 5+3 = 8
  F: preds={C} → earliest_start=5  earliest_finish = 5+4 = 9
  G: preds={D,E} → earliest_start=max(6,8)=8  earliest_finish = 8+2 = 10

PROJECT DURATION = max(earliest_finish[sinks]) = max(9, 10) = 10 seconds

BACKWARD PASS: latest_start[v]
Process in REVERSE topological order: G, F, E, D, C, B, A

  latest_finish[v] = project_duration  if no successors
                   = min(latest_start[w]) for all successors w

  G: no succs  → latest_finish=10  latest_start = 10-2 = 8   slack = 8-8=0  *CRITICAL*
  F: no succs  → latest_finish=10  latest_start = 10-4 = 6   slack = 6-5=1
  E: succs={G} → latest_finish=latest_start[G]=8  latest_start=8-3=5  slack=5-5=0  *CRITICAL*
  D: succs={G} → latest_finish=latest_start[G]=8  latest_start=8-1=7  slack=7-5=2
  C: succs={F} → latest_finish=latest_start[F]=6  latest_start=6-2=4  slack=4-3=1
  B: succs={D,E} → latest_finish=min(7,5)=5  latest_start=5-5=0  slack=0-0=0  *CRITICAL*
  A: succs={C,D} → latest_finish=min(4,7)=4  latest_start=4-3=1  slack=1-0=1

SLACK TABLE:
  Vertex  earliest_start  earliest_finish  latest_start  latest_finish  slack  critical?
    A          0               3               1              4           1       no
    B          0               5               0              5           0      YES
    C          3               5               4              6           1       no
    D          5               6               7              8           2       no
    E          5               8               5              8           0      YES
    F          5               9               6             10           1       no
    G          8              10               8             10           0      YES

CRITICAL PATH: B → E → G   (length = 5+3+2 = 10 seconds)

INTERPRETATION:
  The bottleneck chain is: compile library B, then module E, then run test G.
  Even with unlimited cores, the project takes at least 10 seconds.
  The A→C→F chain (3+2+4=9s) has 1 second of slack throughout.
  The A→D→G chain has even more slack.
  Only optimizing B, E, or G shortens the overall build.
```

### Critical Path Highlighted

```
    A(3)─────────►C(2)────────►F(4)
      \              [slack=1]  [slack=1]
       \──────────►D(1)─────────►G(2)★
    [slack=1]       [slack=2]
    B(5)★──────────────────────────────
      \
       \──────────►E(3)★────────►G(2)★

★ = critical path node (slack = 0)
Critical path: B(5) → E(3) → G(2) = 10 seconds total
```

### State-Evolution Diagram: Kahn Tick-Off (7 Steps)

```
LEGEND: [X]=in queue, ✓=processed, →=pending, (#)=current in-degree

INITIAL:                       AFTER STEP 1 (pop A):
   [A](0)  [B](0)                ✓A      [B](0)
   →C(1)   →D(2)  →E(1)          [C](0)  →D(1)   →E(1)
   →F(1)   →G(2)                 →F(1)   →G(2)

AFTER STEP 2 (pop B):          AFTER STEP 3 (pop C):
   ✓A      ✓B                    ✓A      ✓B      ✓C
   [C](0)  [D](0)  [E](0)        ✓        [D](0)  [E](0)
   →F(1)   →G(2)                 [F](0)  →G(2)

AFTER STEP 4 (pop D):          AFTER STEP 5 (pop E):
   ✓A ✓B ✓C ✓D                   ✓A ✓B ✓C ✓D ✓E
   [E](0)  [F](0)  →G(1)         [F](0)  [G](0)

AFTER STEP 6 (pop F):          AFTER STEP 7 (pop G):
   ✓A ✓B ✓C ✓D ✓E ✓F             ✓A ✓B ✓C ✓D ✓E ✓F ✓G
   [G](0)                        (queue empty, all done)

Final order: A B C D E F G   (7 nodes, 7 = N → no cycle)
```

### Critical Path Overlay With Double Arrows

```
NORMAL EDGES with → ; CRITICAL EDGES with ⇒ (slack=0 chain)

           ┌─────┐         ┌─────┐         ┌─────┐
           │ A(3)│ ──────► │ C(2)│ ──────► │ F(4)│   ← non-critical chain
           └──┬──┘         └─────┘         └─────┘     (slack 1 throughout)
              │
              │ ──────►   ┌─────┐
              │           │ D(1)│ ──────► ┌─────┐
              │           └─────┘     ┌──►│ G(2)│★
           ┌──┴──┐ ⇒⇒⇒⇒⇒ ┌─────┐ ⇒⇒⇒│   └─────┘
           │ B(5)│★      │ E(3)│★    │
           └─────┘       └─────┘     │
                                      │
   CRITICAL CHAIN ★:  B(5) ⇒ E(3) ⇒ G(2)   total = 10 s
```

### Gantt Chart: Parallel vs Serial Execution

```
SERIAL (1 worker):  total = 3+5+2+1+3+4+2 = 20 s
Time:  0   2   4   6   8   10  12  14  16  18  20
       |───|───|───|───|───|───|───|───|───|───|
worker:[A][   B   ][C][D][ E ][   F   ][G]

PARALLEL (unlimited workers): total = 10 s (= critical path)
Time:  0   1   2   3   4   5   6   7   8   9   10
       |───|───|───|───|───|───|───|───|───|───|
slot1: [   A(3)   ]   [  C(2)  ]    [    F(4)    ]   ◄ slack 1
slot2: [        B(5)         ]★[ E(3)  ]★          ◄ on critical path
slot3:                    [D]                      ◄ slack 2
slot4:                        ──────────► [ G(2) ]★  ◄ critical sink

★ = critical path; the 10s floor cannot be beaten
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Parallelism cannot beat the critical path. With ∞   │
│ cores you still pay max(longest chain). Speed up a  │
│ non-critical task → ZERO improvement to wall time.  │
└─────────────────────────────────────────────────────┘

### Step-by-Step Trace Table: All Phases

```
Phase 1 — Build in-degrees:
  v: A B C D E F G
  d: 0 0 1 2 1 1 2

Phase 2 — Kahn BFS:
┌─────┬────────┬──────────┬───────────────────────┬──────────────┐
│Step │ Pop    │ topo[]   │ Decrements            │ Queue after  │
├─────┼────────┼──────────┼───────────────────────┼──────────────┤
│  1  │  A     │ A        │ C:1→0(en), D:2→1      │ [B,C]        │
│  2  │  B     │ AB       │ D:1→0(en), E:1→0(en)  │ [C,D,E]      │
│  3  │  C     │ ABC      │ F:1→0(en)             │ [D,E,F]      │
│  4  │  D     │ ABCD     │ G:2→1                 │ [E,F]        │
│  5  │  E     │ ABCDE    │ G:1→0(en)             │ [F,G]        │
│  6  │  F     │ ABCDEF   │ (no out-edges)        │ [G]          │
│  7  │  G     │ ABCDEFG  │ (no out-edges)        │ []           │
└─────┴────────┴──────────┴───────────────────────┴──────────────┘

Phase 3 — Forward DP (ef[v]):
┌─────┬─────┬────────────────────┬────┬────┐
│ v   │ d   │ preds (ef values)  │ es │ ef │
├─────┼─────┼────────────────────┼────┼────┤
│ A   │ 3   │ {} → 0             │ 0  │ 3  │
│ B   │ 5   │ {} → 0             │ 0  │ 5  │
│ C   │ 2   │ {A:3}              │ 3  │ 5  │
│ D   │ 1   │ {A:3,B:5}          │ 5  │ 6  │
│ E   │ 3   │ {B:5}              │ 5  │ 8  │
│ F   │ 4   │ {C:5}              │ 5  │ 9  │
│ G   │ 2   │ {D:6,E:8}          │ 8  │ 10 │
└─────┴─────┴────────────────────┴────┴────┘
project_duration = max(ef) = 10

Phase 4 — Backward DP (ls[v]) in REVERSE topo:
┌─────┬─────┬────────────────────┬────┬────┐
│ v   │ d   │ succs (ls values)  │ lf │ ls │
├─────┼─────┼────────────────────┼────┼────┤
│ G   │ 2   │ {} → 10            │ 10 │ 8  │
│ F   │ 4   │ {} → 10            │ 10 │ 6  │
│ E   │ 3   │ {G:8}              │ 8  │ 5  │
│ D   │ 1   │ {G:8}              │ 8  │ 7  │
│ C   │ 2   │ {F:6}              │ 6  │ 4  │
│ B   │ 5   │ {D:7,E:5}          │ 5  │ 0  │
│ A   │ 3   │ {C:4,D:7}          │ 4  │ 1  │
└─────┴─────┴────────────────────┴────┴────┘

Phase 5 — Slack & critical:
  slack[v] = ls[v] - es[v]
   A:1  B:0★  C:1  D:2  E:0★  F:1  G:0★
  Critical path = B → E → G  (length 10)
```

### Sequence/Timeline Diagram: Build Pipeline With Workers

```
WORKERS:  W1, W2, W3 (3 parallel slots; idle = blocked or done)

t=0  W1│■A■■                 W2│■■■■■B■■■■■               W3│idle
     1 │■A■■                   │■■■■■B■■■■■                 │idle
     2 │■A■■  done@3           │■■■■■B■■■■■                 │idle
     3 │■C■  (A done → C ok)   │■■■■■B■■■■■                 │■D■  (A,B done → D)
     4 │■C■  done@5            │■■■■■B■■■■■  done@5         │ done@4 (D=1s)
     5 │■■F■■                  │■■E■■                       │idle (G blocked)
     6 │■■F■■                  │■■E■■                       │idle
     7 │■■F■■                  │■■E■■  done@8 ★            │idle
     8 │■■F■■  done@9          │ ───────► hands off to G ─► │■G■
     9 │ idle                  │ idle                       │■G■
    10 │ idle                  │ idle                       │ done@10★

★ = critical path completion. Even with W3 idle for 4 seconds, the
    chain B(5)→E(3)→G(2)=10 dictates total wall time. Adding more
    workers gives ZERO benefit beyond 3 here.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Slack measures "wiggle room": you may delay node v  │
│ by up to slack[v] without extending the project.    │
│ Critical-path nodes have slack = 0 → ANY delay      │
│ extends the build.                                  │
└─────────────────────────────────────────────────────┘

---

## 4b. Two Smaller Worked Examples

### Example A — 4-Node Diamond DAG

```
Graph:
              ┌──────┐
              │ A(2) │
              └──┬┬──┘
                 │└────────┐
                 ▼         ▼
              ┌──────┐  ┌──────┐
              │ B(4) │  │ C(1) │
              └──┬───┘  └───┬──┘
                 │          │
                 └────┬─────┘
                      ▼
                  ┌──────┐
                  │ D(3) │
                  └──────┘

Edges: A→B, A→C, B→D, C→D
in-degree: A=0, B=1, C=1, D=2
Kahn order: A, B, C, D   (or A, C, B, D)

Forward (ef):
  A: 2; B: 2+4=6; C: 2+1=3; D: max(6,3)+3 = 9
project = 9

Backward (ls):
  D: 9-3=6;  B: 6-4=2;  C: 6-1=5;  A: min(2,5)-2 = 0

Slack:  A:0★  B:0★  C: 5-2 = 3   D:0★
Critical path: A ⇒ B ⇒ D   (length 2+4+3 = 9)

Gantt (2 workers):
  t:  0  1  2  3  4  5  6  7  8  9
  W1: [A(2)][   B(4)   ][  D(3) ]★
  W2:       [C]  idle    idle (D waits for B)
```

### Example B — 5-Node Mixed DAG

```
Graph (durations in []):
                 ┌──────┐
                 │ S[1] │  ← single source
                 └─┬─┬──┘
                   │ │
        ┌──────────┘ └──────────┐
        ▼                       ▼
     ┌──────┐                ┌──────┐
     │ X[4] │                │ Y[2] │
     └──┬───┘                └─┬─┬──┘
        │                      │ │
        └────►┌──────┐◄────────┘ │
              │ M[2] │            │
              └──┬───┘            │
                 │                │
                 ▼                ▼
              ┌──────┐         ┌──────┐
              │ T1[1]│         │ T2[3]│   ← two sinks
              └──────┘         └──────┘

Edges: S→X, S→Y, X→M, Y→M, M→T1, Y→T2
Topo: S, X, Y, M, T1, T2  (one valid order)

Forward ef:
  S=1; X=1+4=5; Y=1+2=3; M=max(5,3)+2=7; T1=7+1=8; T2=3+3=6

project = max(ef sinks) = max(8, 6) = 8

Backward ls (reverse topo):
  T2: 8-3=5;  T1: 8-1=7
  M: 7-2 = 5
  Y: min(ls_M, ls_T2) - 2 = min(5,5) - 2 = 3
  X: ls_M - 4 = 5-4 = 1
  S: min(ls_X, ls_Y) - 1 = min(1,3) - 1 = 0

Slack:  S:0★  X:0★  Y:0  M:0★  T1:0★  T2:2
Critical path: S ⇒ X ⇒ M ⇒ T1   (length 1+4+2+1 = 8)
```

---

## 4c. Edge Cases

### Edge Case 1 — Cycle Detection (Algorithm Fails)

```
Cyclic graph:  A → B → C → A

  in-degree initial:  A=1, B=1, C=1
  No node has in-degree 0 → queue starts EMPTY.
  Loop never executes; topo = []
  len(topo)=0 < N=3  →  CYCLE DETECTED.

The 3 nodes still in the residual graph form the cycle.
Bazel reports them as "circular dependency: A → B → C → A".

DFS variant: visit(A) → GRAY(A); visit(B) → GRAY(B); visit(C) →
visit(A) → A is GRAY → BACK-EDGE → cycle!
```

### Edge Case 2 — Multiple Sources / Multiple Sinks

```
   ┌──────┐    ┌──────┐    ┌──────┐
   │ S1[1]│    │ S2[2]│    │ S3[1]│   ← 3 independent sources
   └──┬───┘    └──┬───┘    └──┬───┘
      │           │           │
      └────┬──────┴───────────┘
           ▼
        ┌──────┐
        │ M[3] │
        └──┬───┘
       ┌───┴────┐
       ▼        ▼
    ┌──────┐ ┌──────┐
    │T1[1] │ │T2[2] │   ← 2 sinks
    └──────┘ └──────┘

  Multiple zero-in-degree → seed queue = [S1,S2,S3]
  All can run in parallel as wave 0.
  ef[M] = max(1,2,1) + 3 = 5
  ef[T1] = 6, ef[T2] = 7
  project_duration = max(6,7) = 7
  Critical path: S2 ⇒ M ⇒ T2  (2+3+2 = 7)
```

### Edge Case 3 — Single-Node Graph

```
   ┌──────┐
   │ X[5] │
   └──────┘

  N=1, E=0
  in-degree[X]=0 → queue=[X]
  pop X → topo=[X]; queue empty.
  len(topo)=1=N → no cycle.
  ef[X]=5, ls[X]=5, slack=0.
  Critical path: just X. project_duration = 5.

  Edge cases sanity check:
    No sources ⇒ no zero-in-degree ⇒ either cycle or empty graph.
    No sinks   ⇒ all nodes have outgoing ⇒ cycle (in finite graph).
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Kahn's gives cycle detection FOR FREE: if           │
│ |topo| < N, the un-emitted nodes form one or more   │
│ cycles. No second pass needed.                      │
└─────────────────────────────────────────────────────┘

---

## 4d. Comparison & Trade-off Tables

### Topo Sort Algorithms

```
┌────────────────┬────────┬─────────┬──────────┬───────────────────────┐
│ Algorithm      │ Time   │ Space   │ Cycle    │ Best For              │
│                │        │         │ Detect   │                       │
├────────────────┼────────┼─────────┼──────────┼───────────────────────┤
│ Kahn (BFS)     │ O(V+E) │ O(V+E)  │ Built-in │ Build systems,        │
│                │        │         │ (cnt<N)  │ parallel waves        │
├────────────────┼────────┼─────────┼──────────┼───────────────────────┤
│ DFS post-order │ O(V+E) │ O(V+E)  │ GRAY     │ Recursive AST passes, │
│                │        │ (stack) │ back-edge│ LLVM pass scheduling  │
├────────────────┼────────┼─────────┼──────────┼───────────────────────┤
│ Parallel topo  │ O(V+E/p│ O(V+E)  │ same as  │ GPU build graphs,     │
│ (wave-based)   │ )      │         │ Kahn     │ many-core schedulers  │
├────────────────┼────────┼─────────┼──────────┼───────────────────────┤
│ Pearce-Kelly   │ O(k)   │ O(V+E)  │ on add   │ INCREMENTAL: IDE      │
│ (incremental)  │ /edge  │         │          │ build graphs (Gradle) │
└────────────────┴────────┴─────────┴──────────┴───────────────────────┘
```

### Sequential vs Parallel Scheduling

```
┌──────────────────┬─────────────┬─────────────┬──────────────┐
│ Strategy         │ Wall Time   │ CPU Use     │ When to Use  │
├──────────────────┼─────────────┼─────────────┼──────────────┤
│ Sequential topo  │ Σ d[v]      │ 1 core      │ Tiny builds, │
│                  │             │             │ debugging    │
├──────────────────┼─────────────┼─────────────┼──────────────┤
│ Parallel waves   │ Σ max(wave) │ Bursty      │ Make -jN     │
├──────────────────┼─────────────┼─────────────┼──────────────┤
│ Greedy (Kahn Q   │ ≥ critical  │ Steady,     │ Bazel/Ninja, │
│ as ready-pool)   │ path length │ near-optim. │ best in prac.│
├──────────────────┼─────────────┼─────────────┼──────────────┤
│ Optimal (NP-hard │ = critical  │ requires    │ Theoretical  │
│ list scheduling) │ path        │ ∞ cores     │ lower bound  │
└──────────────────┴─────────────┴─────────────┴──────────────┘
```

### Critical Path vs Longest Path vs PERT

```
┌────────────────────┬────────────────────────────────────────────┐
│ Concept            │ Meaning                                    │
├────────────────────┼────────────────────────────────────────────┤
│ Longest path (DAG) │ Pure graph property: max over all paths    │
│                    │ of sum of edge/node weights.               │
├────────────────────┼────────────────────────────────────────────┤
│ Critical path      │ Longest path interpreted as project        │
│ (CPM)              │ duration; uses node durations + slack.     │
├────────────────────┼────────────────────────────────────────────┤
│ PERT               │ Critical path with PROBABILISTIC durations.│
│                    │ Each node has (optimistic, likely,         │
│                    │ pessimistic); compute expected value and   │
│                    │ variance. Used in project management.      │
└────────────────────┴────────────────────────────────────────────┘
```

---

## 5. Approach and Algorithm

### Kahn's Topological Sort

```
KAHN_TOPO(adj, N):
  in_degree[0..N-1] = 0
  for u in 0..N-1:
      for v in adj[u]:
          in_degree[v] += 1

  queue = all u with in_degree[u] == 0
  topo = []
  while queue not empty:
      u = queue.pop_front()
      topo.append(u)
      for v in adj[u]:
          in_degree[v] -= 1
          if in_degree[v] == 0:
              queue.push(v)

  if len(topo) < N:
      return CYCLE_DETECTED
  return topo
```

### Critical Path via DP on Topological Order

```
CRITICAL_PATH(topo, adj, radj, duration, N):
  # Forward pass
  ef[v] = 0 for all v
  for v in topo:
      es = max(ef[u] for u in radj[v])   # 0 if no preds
      ef[v] = es + duration[v]

  project_duration = max(ef[v] for v in sinks)

  # Backward pass
  ls[v] = project_duration for all v
  for v in reversed(topo):
      lf = min(ls[w] for w in adj[v])    # project_duration if no succs
      ls[v] = lf - duration[v]

  # Slack and critical path
  critical = []
  for v in topo:
      es = ef[v] - duration[v]           # reconstruct earliest_start
      slack = ls[v] - es
      if slack == 0:
          critical.append(v)

  return ef, ls, critical, project_duration
```

### DFS-Based Alternative (used in LLVM pass ordering)

```
DFS_TOPO(adj, N):
  WHITE=0, GRAY=1, BLACK=2
  color[v] = WHITE for all v
  topo = []

  def visit(u):
      if color[u] == GRAY: raise CycleError
      if color[u] == BLACK: return
      color[u] = GRAY           # mark as "in current DFS path"
      for v in adj[u]:
          visit(v)
      color[u] = BLACK          # mark as fully processed
      topo.append(u)            # add AFTER all descendants

  for u in 0..N-1:
      if color[u] == WHITE:
          visit(u)

  return reversed(topo)         # reverse post-order = topological order

WHY IT WORKS:
  A node is appended AFTER all its dependencies have been appended.
  Reversing places it BEFORE its dependencies in the final order.
  GRAY cycle detection: if we reach a GRAY node, we found a back-edge → cycle.
```

---

## 6. Annotated Solution

### C Implementation (Embedded / Firmware Style)

```c
/*
 * topo_critical_path.c
 *
 * Kahn's topological sort + critical path via forward/backward DP.
 * Suitable for DSP firmware: no dynamic allocation beyond fixed arrays.
 *
 * Usage in Linux module loading (kernel/module/main.c):
 *   - modules.dep encodes the adjacency list
 *   - modprobe calls load_module() in topological order
 *   - Each module's init() must complete before dependent modules load
 */

#include <stdio.h>
#include <string.h>
#include <limits.h>

#define MAX_NODES  64
#define MAX_EDGES  256

typedef struct {
    int to;
    int next;  /* index of next edge in adjacency list (linked-list via array) */
} Edge;

typedef struct {
    Edge edges[MAX_EDGES];
    int  head[MAX_NODES];    /* head[u] = index of first edge from u, -1 if none */
    int  rhead[MAX_NODES];   /* reverse adjacency for backward pass */
    int  edge_cnt;
    int  redge_cnt;
    Edge redges[MAX_EDGES];
} Graph;

void graph_init(Graph *g, int N) {
    g->edge_cnt  = 0;
    g->redge_cnt = 0;
    for (int i = 0; i < N; i++) {
        g->head[i]  = -1;
        g->rhead[i] = -1;
    }
}

void graph_add_edge(Graph *g, int u, int v) {
    /* Forward edge u -> v */
    g->edges[g->edge_cnt].to   = v;
    g->edges[g->edge_cnt].next = g->head[u];
    g->head[u] = g->edge_cnt++;

    /* Reverse edge v -> u (for backward DP pass) */
    g->redges[g->redge_cnt].to   = u;
    g->redges[g->redge_cnt].next = g->rhead[v];
    g->rhead[v] = g->redge_cnt++;
}

/*
 * kahn_topo - Kahn's BFS topological sort.
 *
 * Returns number of nodes in topo_out.
 * If return value < N, graph has a cycle.
 */
int kahn_topo(const Graph *g, int N, int topo_out[MAX_NODES]) {
    int in_degree[MAX_NODES] = {0};
    int queue[MAX_NODES];
    int qhead = 0, qtail = 0;
    int cnt = 0;

    /* Compute in-degrees */
    for (int u = 0; u < N; u++) {
        for (int e = g->head[u]; e != -1; e = g->edges[e].next) {
            in_degree[g->edges[e].to]++;
        }
    }

    /* Seed queue with zero-in-degree nodes */
    for (int u = 0; u < N; u++) {
        if (in_degree[u] == 0)
            queue[qtail++] = u;
    }

    while (qhead < qtail) {
        int u = queue[qhead++];
        topo_out[cnt++] = u;

        for (int e = g->head[u]; e != -1; e = g->edges[e].next) {
            int v = g->edges[e].to;
            if (--in_degree[v] == 0)
                queue[qtail++] = v;
        }
    }

    return cnt;  /* cnt < N means cycle detected */
}

/*
 * critical_path - Forward/backward DP on topological order.
 *
 * ef[v]       = earliest finish time of v
 * ls[v]       = latest start  time of v
 * slack[v]    = latest_start - earliest_start = ls[v] - (ef[v] - duration[v])
 * is_critical = (slack[v] == 0)
 *
 * Returns total project duration.
 */
int critical_path(
    const Graph *g,
    const int topo[MAX_NODES],
    const int duration[MAX_NODES],
    int N,
    int ef[MAX_NODES],
    int ls[MAX_NODES],
    int slack[MAX_NODES])
{
    int project_duration;

    /* ---- Forward pass: compute earliest_finish[] ---- */
    for (int i = 0; i < N; i++) ef[i] = 0;

    for (int i = 0; i < N; i++) {
        int v = topo[i];
        int es = 0;  /* earliest start = max(ef[predecessors]) */

        /* Scan reverse adjacency: predecessors of v */
        for (int e = g->rhead[v]; e != -1; e = g->redges[e].next) {
            int u = g->redges[e].to;
            if (ef[u] > es) es = ef[u];
        }
        ef[v] = es + duration[v];
    }

    /* Project duration = max ef among all sinks */
    project_duration = 0;
    for (int v = 0; v < N; v++) {
        if (ef[v] > project_duration) project_duration = ef[v];
    }

    /* ---- Backward pass: compute latest_start[] ---- */
    for (int i = 0; i < N; i++) ls[i] = project_duration;

    /* Process in reverse topological order */
    for (int i = N-1; i >= 0; i--) {
        int v = topo[i];
        int lf = project_duration;  /* latest finish = min(ls[successors]) */

        for (int e = g->head[v]; e != -1; e = g->edges[e].next) {
            int w = g->edges[e].to;
            if (ls[w] < lf) lf = ls[w];
        }
        ls[v] = lf - duration[v];
    }

    /* ---- Compute slack ---- */
    for (int v = 0; v < N; v++) {
        int es = ef[v] - duration[v];  /* earliest start */
        slack[v] = ls[v] - es;
    }

    return project_duration;
}

/* ---- Demo ---- */
int main(void) {
    /* 7-node build graph: A=0, B=1, C=2, D=3, E=4, F=5, G=6 */
    const char *name[]     = {"A","B","C","D","E","F","G"};
    const int   duration[] = {  3,  5,  2,  1,  3,  4,  2};
    const int N = 7;

    Graph g;
    graph_init(&g, N);
    graph_add_edge(&g, 0, 2);  /* A → C */
    graph_add_edge(&g, 0, 3);  /* A → D */
    graph_add_edge(&g, 1, 3);  /* B → D */
    graph_add_edge(&g, 1, 4);  /* B → E */
    graph_add_edge(&g, 2, 5);  /* C → F */
    graph_add_edge(&g, 3, 6);  /* D → G */
    graph_add_edge(&g, 4, 6);  /* E → G */

    int topo[MAX_NODES];
    int cnt = kahn_topo(&g, N, topo);
    if (cnt < N) { printf("Cycle detected!\n"); return 1; }

    printf("Topological order: ");
    for (int i = 0; i < cnt; i++) printf("%s ", name[topo[i]]);
    printf("\n\n");

    int ef[MAX_NODES], ls[MAX_NODES], slack[MAX_NODES];
    int dur = critical_path(&g, topo, duration, N, ef, ls, slack);

    printf("Project duration: %d seconds\n\n", dur);
    printf("%-6s  %-3s  %-4s  %-4s  %-4s  %-5s  %s\n",
           "Node","Dur","EF","LS","Slack","ES","Critical?");
    for (int v = 0; v < N; v++) {
        int es = ef[v] - duration[v];
        printf("%-6s  %-3d  %-4d  %-4d  %-5d  %-4d  %s\n",
               name[v], duration[v], ef[v], ls[v], slack[v], es,
               slack[v] == 0 ? "YES ***" : "no");
    }
    return 0;
}
```

### Python Implementation

```python
from collections import deque
from typing import List, Dict, Tuple, Optional


def kahn_topo(adj: Dict[int, List[int]], N: int) -> Optional[List[int]]:
    """
    Kahn's algorithm for topological sort.

    Args:
        adj: adjacency list, adj[u] = list of v where edge u→v exists
        N:   number of nodes (0-indexed, 0..N-1)

    Returns:
        Topological ordering as list of node indices,
        or None if graph contains a cycle.
    """
    in_degree = [0] * N
    for u in range(N):
        for v in adj.get(u, []):
            in_degree[v] += 1

    # Seed with all zero-in-degree nodes
    queue = deque(u for u in range(N) if in_degree[u] == 0)
    topo = []

    while queue:
        u = queue.popleft()
        topo.append(u)
        for v in adj.get(u, []):
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)

    return topo if len(topo) == N else None   # None = cycle detected


def critical_path(
    adj:      Dict[int, List[int]],
    radj:     Dict[int, List[int]],
    duration: List[int],
    N:        int,
    topo:     List[int]
) -> Tuple[int, List[int], List[int], List[int], List[int]]:
    """
    Compute critical path via forward/backward DP on topological order.

    Returns:
        (project_duration, earliest_finish, latest_start, slack, critical_nodes)
    """
    INF = float('inf')

    # ---- Forward pass: earliest_finish[v] ----
    ef = [0] * N
    for v in topo:
        # earliest_start = maximum ef over all predecessors
        es = max((ef[u] for u in radj.get(v, [])), default=0)
        ef[v] = es + duration[v]

    project_duration = max(ef)

    # ---- Backward pass: latest_start[v] ----
    # Initialize: every node can start at the latest by project_duration - d[v]
    ls = [project_duration - duration[v] for v in range(N)]

    for v in reversed(topo):
        # latest_finish = minimum latest_start among successors
        lf = min((ls[w] for w in adj.get(v, [])), default=project_duration)
        ls[v] = lf - duration[v]

    # ---- Slack and critical path ----
    slack = [ls[v] - (ef[v] - duration[v]) for v in range(N)]
    critical = [v for v in range(N) if slack[v] == 0]

    return project_duration, ef, ls, slack, critical


# ==============================
# DEMO
# ==============================
if __name__ == "__main__":
    # 7-node build graph: A=0, B=1, C=2, D=3, E=4, F=5, G=6
    NAMES    = ["A", "B", "C", "D", "E", "F", "G"]
    DURATION = [  3,   5,   2,   1,   3,   4,   2]
    N = 7

    adj = {
        0: [2, 3],   # A → C, D
        1: [3, 4],   # B → D, E
        2: [5],      # C → F
        3: [6],      # D → G
        4: [6],      # E → G
    }

    # Build reverse adjacency for backward pass
    radj: Dict[int, List[int]] = {v: [] for v in range(N)}
    for u, neighbors in adj.items():
        for v in neighbors:
            radj[v].append(u)

    print("=== Topological Sort (Kahn's Algorithm) ===\n")
    topo = kahn_topo(adj, N)
    if topo is None:
        print("Cycle detected! No valid build order exists.")
    else:
        print("Topological order:", " → ".join(NAMES[v] for v in topo))

    print("\n=== Critical Path Analysis ===\n")
    dur, ef, ls, slack, critical = critical_path(adj, radj, DURATION, N, topo)

    print(f"Project duration: {dur} seconds\n")
    print(f"{'Node':<6} {'Dur':>4} {'ES':>4} {'EF':>4} {'LS':>4} {'Slack':>6}  Critical?")
    print("-" * 50)
    for v in range(N):
        es = ef[v] - DURATION[v]
        marker = "*** YES" if slack[v] == 0 else "no"
        print(f"{NAMES[v]:<6} {DURATION[v]:>4} {es:>4} {ef[v]:>4} {ls[v]:>4} {slack[v]:>6}  {marker}")

    print(f"\nCritical path nodes: {' → '.join(NAMES[v] for v in critical)}")
    cp_len = sum(DURATION[v] for v in critical)
    print(f"Critical path length: {cp_len} s (== project duration: {dur} s)")

    # ---- Cycle detection demo ----
    print("\n=== Cycle Detection Demo ===")
    cyclic_adj = {0: [1], 1: [2], 2: [0]}  # A→B→C→A: cycle!
    result = kahn_topo(cyclic_adj, 3)
    print(f"3-node cycle graph topo result: {result}  (None = cycle detected)")
```

---

## 7. Dry Run

### Full Kahn's Trace on the 7-Node Graph

```
INITIAL STATE:
  in_degree: A=0, B=0, C=1, D=2, E=1, F=1, G=2
  queue:     [A, B]  (all zero-in-degree)
  topo:      []

ITERATION 1: pop A
  topo = [A]
  neighbors of A: C, D
    in_degree[C]: 1 → 0 → enqueue C
    in_degree[D]: 2 → 1
  queue = [B, C]

ITERATION 2: pop B
  topo = [A, B]
  neighbors of B: D, E
    in_degree[D]: 1 → 0 → enqueue D
    in_degree[E]: 1 → 0 → enqueue E
  queue = [C, D, E]

ITERATION 3: pop C
  topo = [A, B, C]
  neighbors of C: F
    in_degree[F]: 1 → 0 → enqueue F
  queue = [D, E, F]

ITERATION 4: pop D
  topo = [A, B, C, D]
  neighbors of D: G
    in_degree[G]: 2 → 1
  queue = [E, F]

ITERATION 5: pop E
  topo = [A, B, C, D, E]
  neighbors of E: G
    in_degree[G]: 1 → 0 → enqueue G
  queue = [F, G]

ITERATION 6: pop F
  topo = [A, B, C, D, E, F]
  no neighbors
  queue = [G]

ITERATION 7: pop G
  topo = [A, B, C, D, E, F, G]
  no neighbors
  queue = []

RESULT: topo = [A, B, C, D, E, F, G]
        len=7 == N=7  →  no cycle
```

### Forward Pass Trace

```
Process each v in topo order, compute ef[v] = duration[v] + max(ef[preds])

v=A: preds={}      es = 0          ef[A] = 0+3 = 3
v=B: preds={}      es = 0          ef[B] = 0+5 = 5
v=C: preds={A}     es = ef[A]=3    ef[C] = 3+2 = 5
v=D: preds={A,B}   es = max(3,5)=5 ef[D] = 5+1 = 6
v=E: preds={B}     es = ef[B]=5    ef[E] = 5+3 = 8
v=F: preds={C}     es = ef[C]=5    ef[F] = 5+4 = 9
v=G: preds={D,E}   es = max(6,8)=8 ef[G] = 8+2 = 10

Project duration = max(9, 10) = 10
```

### Backward Pass Trace

```
Process each v in REVERSE topo order, ls[v] = lf - duration[v]
where lf = min(ls[succs]) or project_duration if no succs

v=G: succs={}      lf = 10         ls[G] = 10-2 = 8
v=F: succs={}      lf = 10         ls[F] = 10-4 = 6
v=E: succs={G}     lf = ls[G]=8    ls[E] = 8-3  = 5
v=D: succs={G}     lf = ls[G]=8    ls[D] = 8-1  = 7
v=C: succs={F}     lf = ls[F]=6    ls[C] = 6-2  = 4
v=B: succs={D,E}   lf = min(7,5)=5 ls[B] = 5-5  = 0
v=A: succs={C,D}   lf = min(4,7)=4 ls[A] = 4-3  = 1
```

### Slack Computation and Critical Path

```
slack[v] = ls[v] - earliest_start[v]  where earliest_start[v] = ef[v] - duration[v]

v=A: es=0, ls=1  → slack=1  (NOT critical)
v=B: es=0, ls=0  → slack=0  (CRITICAL ★)
v=C: es=3, ls=4  → slack=1  (NOT critical)
v=D: es=5, ls=7  → slack=2  (NOT critical)
v=E: es=5, ls=5  → slack=0  (CRITICAL ★)
v=F: es=5, ls=6  → slack=1  (NOT critical)
v=G: es=8, ls=8  → slack=0  (CRITICAL ★)

CRITICAL PATH: B → E → G  (duration 5+3+2 = 10 seconds)

GANTT CHART (optimal parallel schedule):
Time: 0   1   2   3   4   5   6   7   8   9   10
      |---|---|---|---|---|---|---|---|---|---|---|
  A:  [   A(3)   ]                               slack 1→can shift by 1
  B:  [       B(5)       ]★★★                   slack 0→cannot shift
  C:              [  C(2) ]                      slack 1
  D:                      [D]                    slack 2
  E:                      [    E(3)  ]★★★        slack 0
  F:                      [       F(4)      ]    slack 1
  G:                                  [ G(2)]★★★  slack 0

If we speed up B by 1s (make it 4s instead of 5s):
  New critical path: A(3)→C(2)→F(4) = 9s   (F becomes the bottleneck)
  Project duration drops from 10s to 9s.
```

---

## 8. Complexity Analysis

### Time Complexity

```
KAHN'S TOPOLOGICAL SORT:
  Building in_degree[]:    O(V + E)   (iterate all edges)
  BFS loop:                O(V + E)   (each node dequeued once, each edge decremented once)
  TOTAL:                   O(V + E)

DFS-BASED TOPOLOGICAL SORT:
  Same complexity:         O(V + E)
  Each node visited once (WHITE→GRAY→BLACK)

CRITICAL PATH (forward + backward DP):
  Forward pass:            O(V + E)   (each edge examined once for max(ef[preds]))
  Backward pass:           O(V + E)   (each edge examined once for min(ls[succs]))
  TOTAL:                   O(V + E)

OVERALL:                   O(V + E)   — linear in the size of the graph
```

### Space Complexity

```
in_degree[]:     O(V)
BFS queue:       O(V)   (at most V nodes enqueued)
topo order:      O(V)
ef[], ls[]:      O(V) each
adj / radj:      O(V + E)

TOTAL:           O(V + E)
```

### Comparison of Approaches

```
ALGORITHM         TIME      SPACE    CYCLE DETECT   NOTES
Kahn's (BFS)      O(V+E)    O(V+E)   Yes            Iterative; easy to implement
DFS post-order    O(V+E)    O(V+E)   Yes (GRAY)     Recursive; needs care for large V
Brute-force perms O(V!×V)   O(V)     N/A            Useless for any real graph
Critical path DP  O(V+E)    O(V+E)   Needs topo     Requires valid topo order first
Bellman-Ford      O(V×E)    O(V)     No (DAG only)  Overkill for DAGs
```

### Why Kahn's is Preferred in Build Systems

```
1. CYCLE DETECTION is built in: if the build graph has a circular
   dependency (A depends on B, B depends on A), the queue empties
   before all nodes are processed and len(topo) < N.
   Bazel reports "cycle in dependency graph" with the unprocessed nodes.

2. STABLE ORDERING: Using a stable sort on the initial zero-in-degree
   set makes builds deterministic (same inputs → same build order).

3. PARALLELISM HINT: All nodes currently in the queue have all
   their prerequisites met and can be built IN PARALLEL.
   Modern build systems (Ninja, Bazel) use this to schedule
   parallel jobs: dequeue ALL zero-in-degree nodes and dispatch
   them simultaneously to a thread pool.
```

---

## 9. Follow-Up and Optimization

### 1. Parallel Build Scheduling Using the Queue

```python
def parallel_build_waves(adj, N):
    """
    Group nodes into 'waves': all nodes in the same wave can execute in parallel.
    Returns list of waves, each wave a list of nodes that can run concurrently.
    """
    in_degree = [0] * N
    for u in range(N):
        for v in adj.get(u, []):
            in_degree[v] += 1

    waves = []
    current_wave = [u for u in range(N) if in_degree[u] == 0]

    while current_wave:
        waves.append(current_wave)
        next_wave = []
        for u in current_wave:
            for v in adj.get(u, []):
                in_degree[v] -= 1
                if in_degree[v] == 0:
                    next_wave.append(v)
        current_wave = next_wave

    return waves

# For our example: waves = [[A,B], [C,D,E], [F,G]]
# (A and B in parallel; then C, D, E in parallel; then F and G in parallel)
```

### 2. Finding ALL Critical Paths

```
There may be multiple critical paths (same max length).
After computing slack[], trace backward from any sink with slack=0:
  At each critical node v, follow the predecessor u with:
    ef[u] == ef[v] - duration[v]   AND   slack[u] == 0
  All such traces give critical paths.

In our example there is exactly one critical path: B→E→G.
But if ef[A]=5 and slack[A]=0, then A→D→G would also be critical.
```

### 3. Weighted Edges (Setup Time / Transfer Time)

```
In some DAGs, edges have weights too (e.g., data transfer latency
between nodes in a distributed build system):

  earliest_finish[v] = d[v] + max(ef[u] + weight(u,v) for (u,v) in E)

The algorithm remains O(V+E); just replace ef[u] with ef[u]+w(u,v)
in the max computation.
```

### 4. Incremental Topological Sort (Pearce-Kelly Algorithm)

```
In large build systems, targets change frequently.
Re-running Kahn's from scratch after each edit is wasteful.

Pearce-Kelly algorithm maintains topological order incrementally:
  - Adding an edge (u, v) is O(k) where k = nodes in the affected region
  - Adding a node is O(1)
  - Detecting cycles is O(k)

Used in: IntelliJ IDEA's build system, Gradle's task graph.
Trade-off: more complex implementation, but O(k) << O(V+E) for small edits.
```

### 5. LLVM Pass Ordering

```
LLVM uses topological sort to order compiler transformation passes:
  Each pass declares its prerequisites (required analyses):
    - LoopInfoWrapperPass requires DominatorTree
    - ScalarEvolution requires LoopInfo + DominatorTree
    - ...

llvm/lib/IR/PassManager.cpp uses DFS-based topo sort to build
the pass execution schedule. The DFS variant is preferred because:
  1. Post-order DFS naturally gives reverse-dependency order
  2. LLVM's pass graph can have multiple independent subgraphs;
     DFS from each unvisited root discovers all of them
  3. Critical path is less important here (passes are sequential),
     but the dependency ordering is critical for correctness.
```

---

## 10. Connection to Production Code

### Linux `modules.dep` and `modprobe`

```
The file /lib/modules/$(uname -r)/modules.dep encodes the module
dependency DAG as an adjacency list:

  kernel/drivers/net/ethernet/intel/igb/igb.ko:
      kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko
      kernel/net/core/net.ko

When you run `modprobe igb`:
  1. Parse modules.dep to build the adjacency list
  2. Run topological sort on the reachable subgraph
  3. Call init_module() for each module in topological order
  4. If a module's init() fails, stop (its dependents cannot load)

The actual topo sort in kernel/module/main.c is DFS-based:
  finit_module() is called in DFS post-order, which is exactly the
  reverse of topological order → each module loads before its dependents.
```

### Google Bazel Build Target Resolution

```
In Bazel's src/main/cpp/blaze_util.cc and src/main/java/...ActionGraph:

  BuildTargetGraph.topologicalOrder() runs Kahn's algorithm on the
  target dependency graph. The result drives:

  1. ANALYSIS PHASE: targets are analyzed in topo order so that
     dependencies' rule attributes are available when analyzing dependents.

  2. EXECUTION PHASE: actions (compile, link, etc.) are dispatched
     in topo order. Independent actions run in parallel (current
     queue front), giving optimal parallelism automatically.

  3. REMOTE CACHING: Bazel computes action digests in topo order;
     cache hits on predecessors allow their dependents to run sooner.

CRITICAL PATH in Bazel:
  Bazel's --profile flag generates a JSON trace that shows the
  critical path of the most recent build. Engineers use this to
  identify which targets to optimize (cache, split, precompile).
  This is exactly the critical path algorithm described above.
```

### DSP Firmware: Module Initialization Order

```
In Qualcomm ADSP firmware, sensor algorithm modules have
initialization dependencies:
  - sns_cal_algo must init before sns_sensor_fusion
  - sns_sensor_fusion must init before sns_activity_recognition
  - sns_timer and sns_registry must init before all others

The build system (cmake/SCons) determines the link order using topo sort.
At boot, the ADSP runs module init() calls in the topologically sorted
order encoded in the linker script's .init_array section.

The critical path determines ADSP boot latency:
  If sns_registry_init() takes 50ms and blocks 5 downstream modules,
  any optimization to registry init directly reduces boot time.
  Optimizing a non-critical init() (e.g., a leaf module) has no effect.

PRACTICAL IMPACT:
  Bazel build with 1000 targets:
    Sequential: sum of all durations (potentially hours)
    Parallel (unlimited cores): critical path length (often 3-5 minutes)
    Actual build: bottlenecked by critical path and available CPU cores
  Identifying and caching the 5 critical-path targets can cut build
  time by 60% with zero change to non-critical targets.
```

---

## 11. Interview Tips

1. **Know both topo sort algorithms.** Kahn's (BFS/in-degree) is iterative and detects cycles naturally. DFS post-order is recursive and elegant. Both are O(V+E). Interviewers often ask for one, then ask how to implement the other.

2. **Cycle detection for free.** In Kahn's: if `len(topo) < N` after the loop, nodes with non-zero in-degree are in a cycle. In DFS: reaching a GRAY node means a back-edge (cycle). Always mention this.

3. **Critical path requires two passes.** Forward pass computes `earliest_finish[]`. Backward pass computes `latest_start[]`. Slack = LS - ES. Nodes with slack 0 are on the critical path. Draw the table.

4. **Critical path = lower bound on project duration.** No amount of parallelism can beat it. This is the key insight for build system optimization.

5. **Connect to real systems.** Build systems (Make, Bazel, Ninja), Linux module loading (`modprobe`), task scheduling (CPM/PERT in project management), and LLVM pass ordering all use topological sort. Mentioning these signals breadth of systems knowledge.

6. **Parallelism hint from Kahn's queue.** At each step, ALL nodes in the queue are ready to run simultaneously. This is how build systems extract maximum parallelism: dispatch the entire current wave to the thread pool.
