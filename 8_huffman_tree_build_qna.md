# Q&A: Huffman Tree Build with Min-Heap (HARD)

**Source:** `platform/zlib/src/trees.c` — `build_tree()` / `pqdownheap()`
**Difficulty:** HARD
**Tags:** Greedy, Min-Heap, Priority Queue, Compression, DEFLATE

---

## 1. Problem Statement

Given a set of symbols and their frequencies, build an optimal prefix-free binary code (Huffman code) that minimises the total number of bits required to encode a message. Implement the construction using a min-heap (priority queue), reproduce the `pqdownheap` sift-down operation from zlib's `trees.c`, and output the bit-length for every symbol.

**Constraints:**
- 2 <= number of symbols <= 286 (DEFLATE literal/length alphabet)
- 1 <= frequency[i] <= 2^31 - 1
- DEFLATE caps bit-lengths at **15**; longer codes must be re-distributed using the length-limiting algorithm (Package-Merge / Larmore-Hirschberg).
- The heap is **1-indexed** (index 0 is unused), matching the zlib convention.
- Internal (virtual) nodes are allocated beyond the original symbol array.

---

## 2. Understanding the Problem

### 2a. What is a prefix-free code?

A prefix-free (or prefix) code assigns a unique binary string to every symbol such that no code is a prefix of another. This means a decoder can parse a bit-stream greedily without look-ahead.

```
Prefix-free — OK:            NOT prefix-free — BROKEN:
  A → 0                        A → 0
  B → 10                       B → 01
  C → 110                      C → 0  ← prefix of A!
  D → 111
```

### 2b. Why Huffman is optimal

David Huffman proved (1952) that the greedy strategy of always merging the two least-frequent nodes produces the shortest expected code length among all prefix-free codes:

```
  Expected bits = Sum_i ( freq[i] * depth[i] )
```

The merge step ensures that the two rarest symbols share the deepest level, minimising the weighted sum.

### 2c. The min-heap as a priority queue

A **min-heap** is a complete binary tree stored as a flat array where `heap[i] <= heap[2i]` and `heap[i] <= heap[2i+1]`. The minimum is always at `heap[1]` (1-indexed).

```
Heap invariant (1-indexed):

Index:   1    2    3    4    5    6
Array: [ _  | 1  | 3  | 2  | 9  | 7  | 8 ]
              |         |
              +-- heap[1] = global minimum
                         +-- parent of heap[4] is heap[2]

Tree representation:
             1          <- heap[1]
           /   \
          3     2       <- heap[2], heap[3]
         / \   /
        9   7 8         <- heap[4..6]
```

Two core operations:

| Operation | Description                         | Complexity |
|-----------|-------------------------------------|------------|
| `pqdownheap` (sift-down) | Push root down until heap property holds | O(log n) |
| `pqremove`  (extract-min) | Swap root with last, shrink, sift-down | O(log n) |
| `pqinsert`  (insert)      | Append, sift-up                           | O(log n) |

---

### Big-Picture Flow — Huffman Build End-to-End

```
┌────────────────────────────────────────────────────────────────────────┐
│                  HUFFMAN TREE BUILD — TOP-LEVEL FLOW                   │
└────────────────────────────────────────────────────────────────────────┘

   ┌──────────────────────────┐
   │ INPUT:                   │
   │ freq[symbol] for         │
   │ each symbol in alphabet  │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐
   │ PHASE 1: Build min-heap  │
   │ ─ insert each non-zero   │
   │   freq symbol            │
   │ ─ heapify bottom-up      │
   │   (pqdownheap from n/2)  │
   │ heap[1] = global min     │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐  ◀──── repeat (n−1) times
   │ PHASE 2: Merge loop      │
   │  m1 = extract_min()      │
   │  m2 = extract_min()      │
   │  internal = m1+m2        │
   │  insert internal         │
   └────────────┬─────────────┘
                │  heap_size == 1
                ▼
   ┌──────────────────────────┐
   │ heap[1] = ROOT           │
   │ tree complete            │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐
   │ PHASE 3: DFS for codes   │
   │ left edge → '0' bit      │
   │ right edge → '1' bit     │
   │ depth = bit_len[symbol]  │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐
   │ PHASE 4 (DEFLATE only):  │
   │ if any bit_len > 15:     │
   │   redistribute via       │
   │   Package-Merge          │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐
   │ OUTPUT: bit_len[i]       │
   │ → canonical code derived │
   │   from lengths only      │
   └──────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Greedy works because two least-frequent symbols     │
│ must be siblings at maximum depth in any optimal    │
│ prefix code (exchange argument). Merge them first.  │
└─────────────────────────────────────────────────────┘
```

---

## 3. Visual Walkthrough — pqdownheap

`pqdownheap` is the key internal function in zlib. It takes a node at position `k` and sifts it downward until the heap property is restored.

```
Before sift-down of root:
heap = [_, 10, 2, 8, 5, 6, 9]   (1-indexed, root=heap[1]=10 is too large)

         10          <- out of place
        /  \
       2    8
      / \  /
     5   6 9

Step 1: Compare children of heap[1]=10
        left  = heap[2] = 2
        right = heap[3] = 8
        min child = 2 at pos 2
        10 > 2 → SWAP heap[1] and heap[2]
heap = [_, 2, 10, 8, 5, 6, 9]

          2
        /  \
      10    8         <- 10 sifted down to pos 2
      / \  /
     5   6 9

Step 2: Continue sifting heap[2]=10 down
        left  = heap[4] = 5
        right = heap[5] = 6
        min child = 5 at pos 4
        10 > 5 → SWAP heap[2] and heap[4]
heap = [_, 2, 5, 8, 10, 6, 9]

          2
        /  \
       5    8
      / \  /
    10   6 9          <- 10 sifted to pos 4

Step 3: heap[4]=10, children would be heap[8] and heap[9] — out of bounds (n=6)
        No children → STOP

Final heap: [_, 2, 5, 8, 10, 6, 9]

          2
        /  \
       5    8
      / \  /
    10   6 9          <- valid min-heap
```

---

## 4. Approach & Algorithm

```
Algorithm: Huffman Tree Build
==============================
INPUT:  symbols with frequencies freq[0..n-1]
OUTPUT: bit_len[i] for each symbol i

Phase 1 — Build initial min-heap
  for each symbol i with freq[i] > 0:
      insert into heap
  heapify via bottom-up pqdownheap calls

Phase 2 — Extract and merge until one node remains
  while heap_size > 1:
      m1 = extract_min()       // least frequent
      m2 = extract_min()       // second least
      create internal node p with freq[p] = freq[m1] + freq[m2]
      set p.left = m1, p.right = m2
      insert p into heap

Phase 3 — Assign bit-lengths via tree walk
  DFS from root:
      each left edge adds 0 bit, depth increases by 1
      each right edge adds 1 bit, depth increases by 1
      at leaf: bit_len[symbol] = current depth

Phase 4 (DEFLATE only) — Cap bit-lengths at 15
  If any bit_len > 15, apply Package-Merge algorithm to
  redistribute lengths while maintaining optimality.
```

**Heap sift-down pseudo-code (pqdownheap):**

```
pqdownheap(heap, heap_size, k):
    v = heap[k]                    // save displaced node
    j = 2*k                        // left child
    while j <= heap_size:
        if j < heap_size and freq[heap[j+1]] < freq[heap[j]]:
            j++                    // right child is smaller
        if freq[v] <= freq[heap[j]]:
            break                  // v is in the right place
        heap[k] = heap[j]          // pull child up
        k = j
        j = 2*k
    heap[k] = v                    // place v in final position
```

---

### State-Evolution: Min-Heap Across 4 Extract+Combine Operations

Frequencies: A=5, B=2, C=1, D=3, E=8 (5 leaves → 4 merges to root).

Show the heap array (1-indexed) BEFORE and AFTER each merge step.

```
                                        TREE-VIEW (above)
                                        HEAP-ARRAY (below)

──────────────────────────────────────────────────────────────────────────
INITIAL HEAP after heapify of {A=5, B=2, C=1, D=3, E=8}
──────────────────────────────────────────────────────────────────────────
            C(1)
           /    \
        D(3)    B(2)        ◀── note: B<D but both kids of C, OK heap
       /   \
      E(8) A(5)

heap[]: [_, C(1), D(3), B(2), E(8), A(5)]            heap_size=5

──────────────────────────────────────────────────────────────────────────
STEP 1:  extract_min C(1), extract_min B(2) → make CB(3), reinsert
──────────────────────────────────────────────────────────────────────────
After extract C(1): move A(5) to root, sift down:
    [_, D(3), A(5), B(2), E(8)]    size=4
    A(5)>min(child) → swap with B(2):
    [_, D(3), A(5), B(2), E(8)] → swap pos 1↔3 not needed; recompute
    Actually: sift(A(5) at 1): kids D(3), B(2) → min B(2) at 3
    swap → [_, B(2), A(5), D(3), E(8)]; then at pos 3 no kids → stop

After extract B(2): move E(8) to root, sift down:
    [_, A(5), D(3), E(8)]   wait — kids of pos 1 are A(5) and D(3)
    sift(E(8) at 1): min child A(5) at 2 → swap:
    [_, A(5), E(8), D(3)]   size=3

Insert CB(3): append → [_, A(5), E(8), D(3), CB(3)]  size=4
sift up from 4: parent E(8)>CB(3) → swap → [_, A(5), CB(3), D(3), E(8)]
                parent A(5)>CB(3)? 5>3 → swap → [_, CB(3), A(5), D(3), E(8)]
                                                          ▲
                                                       new root

heap after STEP 1:  [_, CB(3), A(5), D(3), E(8)]      heap_size=4

         CB(3)
        /     \
      A(5)    D(3)
      /
   E(8)

──────────────────────────────────────────────────────────────────────────
STEP 2:  extract_min CB(3), extract_min D(3) → make CBD(6), reinsert
──────────────────────────────────────────────────────────────────────────
After extract CB(3): [_, E(8), A(5), D(3)] → sift(E(8)): min(A,D)=D(3) → swap
                     → [_, D(3), A(5), E(8)]   size=3
After extract D(3): [_, E(8), A(5)] → sift(E(8)): kids A(5) → swap
                     → [_, A(5), E(8)]   size=2

Insert CBD(6): append → [_, A(5), E(8), CBD(6)] size=3
sift up: parent at 1 = A(5) ≤ CBD(6) → no swap

heap after STEP 2:  [_, A(5), E(8), CBD(6)]    heap_size=3

       A(5)
       /  \
    E(8)  CBD(6)

──────────────────────────────────────────────────────────────────────────
STEP 3:  extract_min A(5), extract_min CBD(6) → make ACBD(11), reinsert
──────────────────────────────────────────────────────────────────────────
After extract A(5): [_, CBD(6), E(8)]  size=2
After extract CBD(6): [_, E(8)]       size=1

Insert ACBD(11): append → [_, E(8), ACBD(11)]    size=2
sift up: parent E(8) ≤ ACBD(11) → no swap

heap after STEP 3:  [_, E(8), ACBD(11)]    heap_size=2

──────────────────────────────────────────────────────────────────────────
STEP 4:  extract_min E(8), extract_min ACBD(11) → ROOT EACBD(19)
──────────────────────────────────────────────────────────────────────────
heap empty.  TREE COMPLETE — root has freq 19 = sum of all input freqs.

Final tree:
                  EACBD(19)
                 /         \
              E(8)         ACBD(11)
                          /        \
                       A(5)        CBD(6)
                                   /    \
                                D(3)    CB(3)
                                        /    \
                                     C(1)    B(2)
```

### Step-by-Step Trace Table — Heap State Across 4 Merges

| Step | Extracted m1 | Extracted m2 | Merged node f | Heap after insert (1-indexed)         | heap_size |
|------|--------------|--------------|---------------|----------------------------------------|-----------|
| init | —            | —            | —             | `[_, C(1), D(3), B(2), E(8), A(5)]`    | 5         |
|  1   | C(1)         | B(2)         | CB(3)         | `[_, CB(3), A(5), D(3), E(8)]`         | 4         |
|  2   | CB(3)        | D(3)         | CBD(6)        | `[_, A(5), E(8), CBD(6)]`              | 3         |
|  3   | A(5)         | CBD(6)       | ACBD(11)      | `[_, E(8), ACBD(11)]`                  | 2         |
|  4   | E(8)         | ACBD(11)     | EACBD(19)=ROOT| `[_]`                                  | 0 (done)  |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Each merge replaces 2 heap entries with 1, so the   │
│ heap shrinks by exactly 1 per round. n leaves →     │
│ n-1 merges → exactly n-1 internal nodes and 1 root. │
└─────────────────────────────────────────────────────┘
```

---

## 5. Annotated Solution

### 5a. C Implementation (pqdownheap — matching zlib style)

```c
/*
 * pqdownheap - Restore the heap property from position k downward.
 * heap[]  : 1-indexed array of node indices
 * freq[]  : frequency of each node (leaf or internal)
 * n       : current heap size
 * k       : starting position (root = 1)
 *
 * Mirrors zlib trees.c pqdownheap() macro expansion.
 */
void pqdownheap(int *heap, long *freq, int n, int k) {
    int v = heap[k];        /* Save the node being sifted down */
    int j = k << 1;         /* Left child index (k * 2) */

    while (j <= n) {
        /*
         * Pick the smaller of two children.
         * j+1 is the right child; if it exists and is smaller, use it.
         */
        if (j < n && freq[heap[j + 1]] < freq[heap[j]]) {
            j++;            /* Prefer right child */
        }

        /* If v is already <= the smaller child, heap property holds */
        if (freq[v] <= freq[heap[j]]) {
            break;
        }

        /*
         * Pull the smaller child up one level.
         * We do NOT write v yet — we carry it in the variable
         * and only write it once at the final resting position.
         * This is the "hole" technique: one write per level instead of
         * a full swap (two writes).
         */
        heap[k] = heap[j];
        k = j;
        j = k << 1;
    }

    heap[k] = v;            /* Place v at its correct position */
}

/* Build the Huffman tree for n symbols stored in freq[0..n-1].
 * Returns bit_len[i] for each symbol i.
 * Internal nodes are allocated in freq[n], freq[n+1], ...
 */
void build_huffman(long *freq, int n, int *bit_len) {
    int heap[2 * n + 2];    /* 1-indexed heap, size at most 2n nodes */
    int parent[2 * n + 2];  /* parent[i] = parent of node i, -1 if none */
    int which_child[2 * n + 2]; /* 0=left, 1=right */
    int heap_size = 0;
    int next_node = n;      /* Next available internal node index */

    /* --- Phase 1: Build initial heap --- */
    for (int i = 0; i < n; i++) {
        if (freq[i] > 0) {
            heap[++heap_size] = i;
            parent[i] = -1;
        }
    }
    /* Heapify bottom-up: start from last non-leaf */
    for (int k = heap_size / 2; k >= 1; k--) {
        pqdownheap(heap, freq, heap_size, k);
    }

    /* --- Phase 2: Extract-and-merge loop --- */
    while (heap_size > 1) {
        /* Extract minimum */
        int m1 = heap[1];
        heap[1] = heap[heap_size--];
        pqdownheap(heap, freq, heap_size, 1);

        /* Extract second minimum */
        int m2 = heap[1];
        heap[1] = heap[heap_size--];
        pqdownheap(heap, freq, heap_size, 1);

        /* Create internal node */
        int p = next_node++;
        freq[p] = freq[m1] + freq[m2];
        parent[m1] = p;  which_child[m1] = 0;  /* m1 is left child  */
        parent[m2] = p;  which_child[m2] = 1;  /* m2 is right child */
        parent[p] = -1;

        /* Insert internal node back into heap */
        heap[++heap_size] = p;
        /* Sift up: sift down from parent positions */
        int k = heap_size;
        while (k > 1) {
            int pk = k / 2;
            if (freq[heap[pk]] <= freq[heap[k]]) break;
            int tmp = heap[pk]; heap[pk] = heap[k]; heap[k] = tmp;
            k = pk;
        }
    }

    /* --- Phase 3: Assign bit lengths via tree walk --- */
    /* Use the parent[] links — walk each leaf up to root counting depth */
    for (int i = 0; i < n; i++) {
        if (freq[i] == 0) { bit_len[i] = 0; continue; }
        int depth = 0;
        int node = i;
        while (parent[node] != -1) {
            depth++;
            node = parent[node];
        }
        bit_len[i] = depth;
    }
}
```

### 5b. Python Implementation (complete, step-by-step comments)

```python
import heapq
from collections import defaultdict

class HuffmanNode:
    """
    Represents either a leaf (symbol node) or an internal (merged) node.
    We implement __lt__ so Python's heapq (min-heap) can compare nodes.
    """
    def __init__(self, freq, symbol=None, left=None, right=None):
        self.freq   = freq      # Frequency / weight of this node
        self.symbol = symbol    # None for internal nodes
        self.left   = left      # Left child (assigned code bit 0)
        self.right  = right     # Right child (assigned code bit 1)

    def __lt__(self, other):
        # Min-heap: smaller frequency has higher priority
        # Tie-break by symbol name to get deterministic results
        if self.freq != other.freq:
            return self.freq < other.freq
        # Use symbol or empty string for internal nodes
        s_self  = self.symbol  or ""
        s_other = other.symbol or ""
        return s_self < s_other

    def __repr__(self):
        if self.symbol:
            return f"Leaf({self.symbol}={self.freq})"
        return f"Node(freq={self.freq})"


def build_huffman_tree(freq_table: dict) -> HuffmanNode:
    """
    Build a Huffman tree from a frequency table {symbol: frequency}.

    Returns the root HuffmanNode of the completed tree.

    Algorithm (greedy, O(n log n)):
    1. Create one leaf node per symbol, push all onto a min-heap.
    2. While heap has more than one node:
         a. Pop two minimum-frequency nodes m1, m2.
         b. Create internal node with freq = freq(m1) + freq(m2).
         c. Push internal node back onto heap.
    3. Remaining single node is the root.
    """
    # ----------------------------------------------------------------
    # Step 1: Initialise the min-heap with one leaf per symbol
    # ----------------------------------------------------------------
    heap = []
    for symbol, freq in sorted(freq_table.items()):   # sorted for determinism
        node = HuffmanNode(freq=freq, symbol=symbol)
        heapq.heappush(heap, node)
        # Heap state after each push is maintained automatically by heapq

    print(f"\n[build_huffman_tree] Initial heap ({len(heap)} leaves):")
    _print_heap(heap)

    step = 0
    # ----------------------------------------------------------------
    # Step 2: Merge loop
    # ----------------------------------------------------------------
    while len(heap) > 1:
        step += 1

        # Extract the two nodes with lowest frequency
        m1 = heapq.heappop(heap)   # absolute minimum
        m2 = heapq.heappop(heap)   # second minimum

        # Create internal node: m1 is left child (edge = '0'),
        #                        m2 is right child (edge = '1')
        internal = HuffmanNode(
            freq   = m1.freq + m2.freq,
            left   = m1,
            right  = m2
        )

        print(f"\n  Step {step}: Merge {m1} + {m2} -> internal(freq={internal.freq})")

        # Re-insert the merged node
        heapq.heappush(heap, internal)
        print(f"  Heap now: {[str(n) for n in heap]}")

    # ----------------------------------------------------------------
    # Step 3: The last element is the root
    # ----------------------------------------------------------------
    root = heap[0]
    print(f"\n[build_huffman_tree] Root: {root}")
    return root


def assign_codes(root: HuffmanNode) -> dict:
    """
    DFS traversal to assign binary codes to each leaf symbol.
    Left edge  -> append '0'
    Right edge -> append '1'
    Returns {symbol: (code_string, bit_length)}
    """
    codes = {}

    def dfs(node, current_code):
        if node is None:
            return
        if node.symbol is not None:
            # Leaf node: record the code
            codes[node.symbol] = (current_code or "0", len(current_code or "0"))
            return
        # Traverse left (0) and right (1)
        dfs(node.left,  current_code + "0")
        dfs(node.right, current_code + "1")

    dfs(root, "")
    return codes


def assign_bit_lengths(root: HuffmanNode) -> dict:
    """Return {symbol: bit_length} without storing the actual codes."""
    lengths = {}
    def dfs(node, depth):
        if node is None:
            return
        if node.symbol is not None:
            lengths[node.symbol] = depth if depth > 0 else 1
            return
        dfs(node.left,  depth + 1)
        dfs(node.right, depth + 1)
    dfs(root, 0)
    return lengths


def huffman_encode(freq_table: dict):
    """
    Top-level driver: build tree, assign codes, print bit-length table.
    """
    root   = build_huffman_tree(freq_table)
    codes  = assign_codes(root)

    print("\n--- Bit-Length Table ---")
    print(f"{'Symbol':<10} {'Freq':<8} {'Code':<12} {'Bits'}")
    print("-" * 40)
    total_bits = 0
    for sym in sorted(codes):
        code, length = codes[sym]
        freq = freq_table[sym]
        total_bits += freq * length
        print(f"{sym:<10} {freq:<8} {code:<12} {length}")
    print(f"\nTotal encoded bits: {total_bits}")
    optimal = sum(f * l for (_, (_, l)) in codes.items()
                  for f in [freq_table[_]])
    print(f"(Shannon entropy lower bound: "
          f"{sum(-freq_table[s]/sum(freq_table.values())*__import__('math').log2(freq_table[s]/sum(freq_table.values())) for s in freq_table):.3f} bits/symbol)")
    return codes


def _print_heap(heap):
    """Pretty-print heap array."""
    arr = ["_"] + [str(n) for n in heap]   # 1-indexed display
    print(f"  Array (1-indexed): {arr}")


# -----------------------------------------------------------------------
# pqdownheap — standalone implementation matching zlib's C function
# -----------------------------------------------------------------------

def pqdownheap(heap: list, freq: list, heap_size: int, k: int):
    """
    Restore the min-heap property starting at position k (1-indexed).

    heap      : list of node-indices (1-indexed, heap[0] unused)
    freq      : freq[node_index] gives the frequency of that node
    heap_size : number of valid elements (heap[1..heap_size])
    k         : position to start sifting from

    The 'hole' technique: we save the displaced value in v,
    and only write it once at the final position, avoiding
    one assignment per swap.
    """
    v = heap[k]          # Node being displaced
    j = k * 2            # Left child of k

    while j <= heap_size:
        # ---- Pick the smaller of two children ----
        if j < heap_size and freq[heap[j + 1]] < freq[heap[j]]:
            j += 1       # Right child is smaller; use it

        # ---- Check if v belongs here ----
        if freq[v] <= freq[heap[j]]:
            break        # Heap property satisfied; stop

        # ---- Pull child up (no full swap — just fill the hole) ----
        heap[k] = heap[j]
        k = j
        j = k * 2

    heap[k] = v          # Place v at its final resting position


if __name__ == "__main__":
    # ---- Example 1 ----
    print("=" * 60)
    print("EXAMPLE 1: A=5, B=2, C=1, D=3")
    print("=" * 60)
    huffman_encode({"A": 5, "B": 2, "C": 1, "D": 3})

    # ---- Example 2 ----
    print("\n" + "=" * 60)
    print("EXAMPLE 2: A=10, B=6, C=5, D=4, E=3")
    print("=" * 60)
    huffman_encode({"A": 10, "B": 6, "C": 5, "D": 4, "E": 3})
```

---

## 6. Dry Run with Multiple Examples

---

### Example 1: A=5, B=2, C=1, D=3

#### A) Initial Min-Heap Construction

Insert symbols in order of frequency (after heapify):

```
Symbols inserted: C(1), B(2), D(3), A(5)

Heap array (1-indexed):
  Index:  [0]  [1]  [2]  [3]  [4]
  Node:   [ _ | C(1)| B(2)| D(3)| A(5)]
                 ^
              heap[1] = minimum = C(1)

Heap tree:
         C(1)         <- root (minimum)
        /    \
      B(2)   D(3)
      /
    A(5)

Parent-child relationships (1-indexed):
  heap[1]=C  parent of heap[2]=B and heap[3]=D
  heap[2]=B  parent of heap[4]=A
```

#### B) Extraction Steps

```
===========================================================
STEP 1: Extract C(1) [minimum] and B(2) [new minimum]
===========================================================

After extracting C(1):
  Move heap[4]=A(5) to heap[1], shrink to size 3
  Sift down A(5) from position 1:
    children: heap[2]=B(2), heap[3]=D(3) → min is B(2)
    A(5) > B(2) → swap: heap=[_,B(2),A(5),D(3)]
    children of pos 2: heap[4] doesn't exist → STOP

Heap after removing C(1): [_, B(2), A(5), D(3)]
         B(2)
        /    \
      A(5)   D(3)

Extract B(2) [new minimum]:
  Move heap[3]=D(3) to heap[1], shrink to size 2
  Sift down D(3) from position 1:
    only child: heap[2]=A(5)
    D(3) < A(5) → no swap → STOP

Heap after removing B(2): [_, D(3), A(5)]
         D(3)
        /
      A(5)

Create internal node CB with freq = 1+2 = 3
  CB.left = C(1), CB.right = B(2)

Internal node tree so far:
    CB(3)
   /    \
 C(1)  B(2)

Insert CB(3) into heap [_, D(3), A(5)]:
  Append: [_, D(3), A(5), CB(3)]  heap_size=3
  Sift up CB(3) from pos 3:
    parent = heap[1]=D(3), freq(CB)=3, freq(D)=3 → tie, no swap

Heap after Step 1: [_, D(3), A(5), CB(3)]
         D(3)
        /    \
      A(5)   CB(3)

===========================================================
STEP 2: Extract D(3) and CB(3)
===========================================================

Extract D(3):
  Move CB(3) to root, sift down CB(3):
    children: A(5) — CB(3) <= A(5) → no swap
  Heap: [_, CB(3), A(5)]
         CB(3)
        /
      A(5)

Extract CB(3):
  Move A(5) to root, heap: [_, A(5)]

Create internal node DCB with freq = 3+3 = 6
  DCB.left = D(3), DCB.right = CB(3)

Partial tree:
       DCB(6)
      /      \
    D(3)    CB(3)
            /   \
          C(1)  B(2)

Insert DCB(6) into heap [_, A(5)]:
  Append: [_, A(5), DCB(6)], heap_size=2
  Sift up DCB(6) from pos 2:
    parent = A(5), freq(DCB)=6 > freq(A)=5 → no swap

Heap after Step 2: [_, A(5), DCB(6)]
         A(5)
        /
      DCB(6)

===========================================================
STEP 3: Extract A(5) and DCB(6)
===========================================================

Extract A(5): heap=[_, DCB(6)], size=1
Extract DCB(6): heap=[], size=0

Create root node ADCB with freq = 5+6 = 11
  root.left = A(5), root.right = DCB(6)

HEAP NOW EMPTY — tree is complete.
```

#### C) Final Huffman Tree with Code Assignment

```
                    ADCB(11)
                   /         \
               A(5)           DCB(6)
               (code=0)      /       \
                          D(3)       CB(3)
                          (code=10) /     \
                                  C(1)   B(2)
                                (code=110)(code=111)

Edge labels: left=0, right=1

Traversal:
  ADCB → left  → A    : code = "0"    length = 1
  ADCB → right → DCB
    DCB → left  → D   : code = "10"   length = 2
    DCB → right → CB
      CB → left  → C  : code = "110"  length = 3
      CB → right → B  : code = "111"  length = 3
```

#### D) Bit-Length Table — Example 1

```
+--------+------+-------+------+-------------+
| Symbol | Freq | Code  | Bits | Freq * Bits |
+--------+------+-------+------+-------------+
|   A    |   5  |   0   |  1   |      5      |
|   B    |   2  |  111  |  3   |      6      |
|   C    |   1  |  110  |  3   |      3      |
|   D    |   3  |  10   |  2   |      6      |
+--------+------+-------+------+-------------+
| TOTAL  |  11  |       |      |     20      |
+--------+------+-------+------+-------------+

Shannon entropy H = -(5/11)log2(5/11) - (2/11)log2(2/11)
                    - (1/11)log2(1/11) - (3/11)log2(3/11)
                  ≈ 1.789 bits/symbol
Total optimal = 11 * 1.789 ≈ 19.68 bits  (Huffman gives 20 — within 1 bit)
```

---

### Example 2: A=10, B=6, C=5, D=4, E=3

#### A) Initial Min-Heap Construction

```
Symbols sorted by freq: E(3), D(4), C(5), B(6), A(10)

Build heap bottom-up (heapify, not sorted insert):
Array: [_, E(3), D(4), C(5), B(6), A(10)]

Check from i = floor(5/2) = 2 down to 1:
  i=2: heap[2]=D(4), children: heap[4]=B(6), heap[5]=A(10) → D(4)<B(6) → no swap
  i=1: heap[1]=E(3), children: heap[2]=D(4), heap[3]=C(5) → E(3)<D(4) → no swap

Min-heap already valid (array happened to be sorted by freq)!

Heap array (1-indexed):
  [_, E(3), D(4), C(5), B(6), A(10)]

Heap tree:
           E(3)            <- root = minimum
          /    \
       D(4)    C(5)
       /  \
    B(6)  A(10)
```

#### B) Extraction Steps — Example 2

```
===========================================================
STEP 1: Extract E(3) and D(4) → merge to ED(7)
===========================================================

After extracting E(3):
  Move A(10) to root, sift down:
    children: D(4), C(5) → min D(4) at pos 2
    A(10)>D(4) → swap: [_,D(4),A(10),C(5),B(6)]
    At pos 2: children B(6) — A(10)>B(6) → swap
    [_,D(4),B(6),C(5),A(10)]
  Heap: [_, D(4), B(6), C(5), A(10)]

Extract D(4):
  Move A(10) to root, sift down:
    children: B(6), C(5) → min C(5) at pos 3
    A(10)>C(5) → swap: [_,C(5),B(6),A(10)]
  Heap: [_, C(5), B(6), A(10)]

Create ED(7): left=E(3), right=D(4)
Insert ED(7): [_, C(5), B(6), A(10), ED(7)]
Sift up ED(7) from pos 4:
  parent=B(6), ED(7)>B(6) → no swap

Heap after Step 1: [_, C(5), B(6), A(10), ED(7)]

         C(5)
        /    \
      B(6)   A(10)
      /
    ED(7)

Partial tree built:
    ED(7)
   /    \
 E(3)  D(4)

===========================================================
STEP 2: Extract C(5) and B(6) → merge to CB(11)
===========================================================

Extract C(5): Move ED(7) to root, sift down:
  children: B(6), A(10) → min B(6)
  ED(7)>B(6) → swap: [_,B(6),ED(7),A(10)]
  At pos 2: no children (size=3, 2*2=4>3) → STOP
  Heap: [_, B(6), ED(7), A(10)]

Extract B(6): Move A(10) to root, sift down:
  child: ED(7) — A(10)>ED(7) → swap: [_,ED(7),A(10)]
  Heap: [_, ED(7), A(10)]

Create CB(11): left=C(5), right=B(6)
Insert CB(11): [_, ED(7), A(10), CB(11)]
Sift up from pos 3:
  parent=ED(7), CB(11)>ED(7) → no swap

Heap: [_, ED(7), A(10), CB(11)]

       ED(7)
      /     \
   A(10)   CB(11)

Partial trees:
  ED(7)            CB(11)
 /    \            /    \
E(3)  D(4)       C(5)  B(6)

===========================================================
STEP 3: Extract ED(7) and A(10) → merge to EDA(17)
===========================================================

Extract ED(7): Move CB(11) to root, sift down:
  child: A(10) — CB(11)>A(10) → swap: [_,A(10),CB(11)]
  Heap: [_, A(10), CB(11)]

Extract A(10): Heap: [_, CB(11)]

Create EDA(17): left=ED(7), right=A(10)
Insert: [_, CB(11), EDA(17)]
Sift up from pos 2: parent CB(11) < EDA(17) → no swap

Heap: [_, CB(11), EDA(17)]
         CB(11)
        /
      EDA(17)

===========================================================
STEP 4: Extract CB(11) and EDA(17) → ROOT = CBEDA(28)
===========================================================

Create ROOT(28): left=CB(11), right=EDA(17)
Heap size = 1 → DONE.
```

#### C) Final Tree & Code Assignment — Example 2

```
                        ROOT(28)
                       /         \
                  CB(11)          EDA(17)
                 /     \         /      \
              C(5)    B(6)    ED(7)    A(10)
                              /   \
                            E(3)  D(4)

Edge labels: left=0, right=1

Traversal:
  ROOT → left  → CB
    CB  → left  → C   : code = "00"   length = 2
    CB  → right → B   : code = "01"   length = 2
  ROOT → right → EDA
    EDA → left  → ED
      ED → left  → E  : code = "100"  length = 3
      ED → right → D  : code = "101"  length = 3
    EDA → right → A   : code = "11"   length = 2
```

#### D) Bit-Length Table — Example 2

```
+--------+------+-------+------+-------------+
| Symbol | Freq | Code  | Bits | Freq * Bits |
+--------+------+-------+------+-------------+
|   A    |  10  |  11   |  2   |     20      |
|   B    |   6  |  01   |  2   |     12      |
|   C    |   5  |  00   |  2   |     10      |
|   D    |   4  |  101  |  3   |     12      |
|   E    |   3  |  100  |  3   |      9      |
+--------+------+-------+------+-------------+
| TOTAL  |  28  |       |      |     63      |
+--------+------+-------+------+-------------+

Weighted average = 63/28 ≈ 2.25 bits/symbol
Shannon entropy  = 2.235 bits/symbol (Huffman achieves near-optimal)
```

---

### Mini-Example — Three-Symbol Worst Case

```
Input: X=1, Y=1, Z=2

Initial heap:  [_, X(1), Y(1), Z(2)]    (1-indexed)

         X(1)
        /    \
      Y(1)   Z(2)

Step 1: extract X(1), extract Y(1) → merge XY(2)
  After 2 extracts: heap=[_, Z(2)]
  Insert XY(2): heap=[_, Z(2), XY(2)]
  Sift up: parent Z(2) ≤ XY(2) → no swap
  heap=[_, Z(2), XY(2)]   size=2

         Z(2)
        /
     XY(2)

Step 2: extract Z(2), extract XY(2) → ROOT ZXY(4)
  heap empty.  Tree complete.

Final tree:
            ZXY(4)
           /     \
        Z(2)    XY(2)
                /   \
             X(1)   Y(1)

Codes:  Z='0' (1 bit), X='10' (2 bits), Y='11' (2 bits)
Total bits = 2*1 + 1*2 + 1*2 = 6 bits

Notice: with only 3 symbols, the tree is unavoidably unbalanced —
two of them MUST share the deepest level. This is the "two-leaf
exchange" intuition behind the optimality proof.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Tie-breaking matters for reproducibility. zlib uses │
│ secondary ordering on heap depth/symbol id; without │
│ it, two encoders may produce different (equally     │
│ optimal) trees that won't decode each other.        │
└─────────────────────────────────────────────────────┘
```

---

## 7. pqdownheap — Detailed Example on Specific Array

```
Input (1-indexed):  heap = [_, 10, 2, 8, 5, 6, 9]
                                 ^- root is out of place
freq[node] = node  (node value = its own frequency for this demo)

         10
        /  \
       2    8
      / \  /
     5   6 9

Call pqdownheap(heap, freq, heap_size=6, k=1):

Iteration 1:
  v = 10, j = 2 (left child)
  j < n (2 < 6) and freq[heap[3]]=8 vs freq[heap[2]]=2 → 8 > 2, no j++
  j stays at 2 (left child = 2)
  freq[v]=10 > freq[heap[2]]=2 → DO NOT break
  heap[1] = heap[2] = 2        (pull child 2 up into position 1)
  k = 2, j = 4

  heap: [_, 2, 10, 8, 5, 6, 9]
            ^-- filled

         2
        / \
      10   8        <- 10 now at pos 2 (the "hole")
      / \ /
     5  6 9

Iteration 2:
  v = 10 (still held), j = 4 (left child of pos 2)
  j < n (4 < 6) and freq[heap[5]]=6 vs freq[heap[4]]=5 → 6 > 5, no j++
  j stays at 4 (smaller child = 5 at pos 4)
  freq[v]=10 > freq[heap[4]]=5 → DO NOT break
  heap[2] = heap[4] = 5        (pull child 5 up into position 2)
  k = 4, j = 8

  heap: [_, 2, 5, 8, 10, 6, 9]
               ^-- filled

         2
        / \
       5   8        <- 5 pulled up
      / \ /
    10  6 9         <- "hole" at pos 4

Iteration 3:
  v = 10, j = 8 (left child of pos 4)
  j=8 > heap_size=6 → EXIT WHILE LOOP

Place v: heap[4] = 10

Final: heap = [_, 2, 5, 8, 10, 6, 9]

         2
        / \
       5   8
      / \ /
    10  6 9         <- valid min-heap!

Note: Only 3 writes total (vs 6 writes for naive swap-based approach).
      This is the "hole" optimisation in zlib.
```

---

## 8. Complexity Analysis

```
+-------------------------------+--------------------+--------------------+
| Operation                     | Time Complexity    | Space Complexity   |
+-------------------------------+--------------------+--------------------+
| Build initial heap (heapify)  | O(n)               | O(n)               |
| Extract-min                   | O(log n)           | O(1)               |
| Insert (pqinsert + sift-up)   | O(log n)           | O(1)               |
| pqdownheap (sift-down)        | O(log n)           | O(1)               |
| Full Huffman build (n symbols)| O(n log n)         | O(n)               |
| Code assignment (tree walk)   | O(n)               | O(depth) = O(n)    |
+-------------------------------+--------------------+--------------------+

Overall: O(n log n) time, O(n) space.

Merge loop executes exactly n-1 times (n leaves → 1 root).
Each merge does 2 extractions + 1 insertion = O(log n) each.
Total merge cost: (n-1) * O(log n) = O(n log n).
```

---

## 9. DEFLATE Bit-Length Cap at 15

DEFLATE (RFC 1951) requires all bit-lengths <= 15 because it encodes lengths in 4 bits (values 0-15).

### Why can Huffman exceed 15?

In the worst case, Huffman tree depth is O(n). The Fibonacci sequence maximises depth:

```
Worst case frequencies: 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, ...
  (each freq = sum of two smaller ones — tree is maximally unbalanced)

For n=16 Fibonacci symbols, the deepest leaf has depth 15 — just barely OK.
For n=17, depth can reach 16 — TOO DEEP for DEFLATE.
```

### Length-Limiting Algorithm (Package-Merge)

The **Package-Merge** algorithm (Larmore & Hirschberg, 1990) produces length-limited Huffman codes in O(nL) time where L is the maximum length limit.

```
Key insight: Instead of working with a tree, work with sorted lists of
"packages" (pairs of nodes) at each bit-level.

Level 0: [sym0, sym1, sym2, ..., sym_{n-1}]   (individual symbols)
Level 1: package adjacent pairs from level 0 + individual symbols
Level 2: package adjacent pairs from level 1 + individual symbols
...
Level L-1: repeat

The number of times symbol i appears across all levels
determines its bit-length.

Practical implementation in zlib: gen_bitlen() in trees.c
  - Assigns lengths based on tree topology
  - If any length > max_length (15), redistributes bits by
    "moving" a leaf from deepest level to shallowest available
```

### zlib's actual approach — overflow redistribution

```c
/* From zlib trees.c gen_bitlen() (paraphrased): */
if (overflow > 0) {
    /* Find two nodes to split: one at max_length, one at max_length-1 */
    do {
        bits = max_length - 1;
        while (bl_count[bits] == 0) bits--;
        bl_count[bits]--;           /* move one node from bits to bits+1 */
        bl_count[bits + 1] += 2;    /* two new nodes at depth bits+1 */
        bl_count[max_length]--;     /* one less node at max depth */
        overflow -= 2;
    } while (overflow > 0);
}
```

This ensures the Kraft inequality Sum(2^{-len_i}) <= 1 still holds, preserving decodability while capping all lengths at 15.

---

## 10. Follow-up / Optimization

### Comparison: Huffman vs Arithmetic vs ANS Coding vs Range Coding

| Property                  | Huffman           | Arithmetic Coding  | ANS (FSE/tANS)     | Range Coding        |
|---------------------------|-------------------|---------------------|---------------------|---------------------|
| Bits per symbol           | ⌈-log₂(p)⌉ (integer) | -log₂(p) (fractional) | -log₂(p) (fractional) | -log₂(p)           |
| Compression ratio         | suboptimal (rounding) | optimal             | optimal (~Shannon)  | optimal             |
| Encoder speed             | very fast (table lookup) | slow (multiply+divide) | very fast (table)   | slow                |
| Decoder speed             | very fast         | slow                | very fast (LUT)     | medium              |
| Adaptability              | static / rebuilt block | streaming model    | streaming           | streaming           |
| Patent landscape          | free              | historically encumbered | free               | free                |
| Use cases                 | DEFLATE, JPEG, MP3 | JBIG, CABAC (H.264) | Zstd, LZFSE, JPEG-XL | bzip2 (final stage) |
| Granularity               | per-symbol bits   | bit-level           | tabled state machine | byte-level          |
| Hardware acceleration     | trivial (LUT)     | hard (long mults)   | LUT-friendly        | medium              |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Huffman's "integer bits" rounding costs ≤ 1 bit per │
│ symbol — negligible for skewed distributions but    │
│ painful for near-uniform ones (e.g., encrypted      │
│ data, where arithmetic/ANS pull ahead).             │
└─────────────────────────────────────────────────────┘
```

### Edge Case: Single-Symbol Alphabet

```
Suppose freq = {A: 100} — only one distinct symbol.

Naive Huffman:
  Heap has 1 node from start: [_, A(100)]
  while heap_size > 1: ← loop never executes
  Tree = single leaf A.
  bit_len[A] = 0  ← encoding A takes ZERO bits!

Problem: a 0-bit code is meaningless — decoder cannot distinguish
the start/end of A's code. Encoded message has 0 bytes regardless of length.

DEFLATE workaround (zlib trees.c):
  if (heap_len < 2) {
      while (heap_len < 2) {
          int new = s->heap[++s->heap_len] = (max_code < 2 ? ++max_code : 0);
          tree[new].Freq = 1;
      }
  }
  → injects a SECOND dummy symbol with freq=1 to force a 2-leaf tree:
        ROOT
       /    \
    A(100) dummy(1)
  Now bit_len[A]=1, bit_len[dummy]=1. Encoded message uses 1 bit per A.

Edge case: zero-frequency symbols
  Symbols with freq=0 are NEVER inserted into the heap (Phase 1 check).
  Their bit_len[] stays at 0 → not encoded at all.
  But the LENGTH ALPHABET still needs to know the bit-length is 0,
  which is itself Huffman-encoded — DEFLATE represents this as
  the "code-length 0" symbol in the run-length-encoded length list.
```

### Q: Can we do better than O(n log n)?

For integer frequencies in [1..C], we can use two queues in O(n):

```
Two-queue algorithm (van Leeuwen):
  Q1: original symbols sorted by frequency (O(n) if pre-sorted)
  Q2: newly created internal nodes (always inserted in non-decreasing order)

  Repeat n-1 times:
    Pick 2 minimums from fronts of Q1 and Q2 (O(1) each)
    Merge and append to Q2

  Total: O(n) comparisons, O(n) time given sorted input.
```

### Q: Canonical Huffman codes

zlib does NOT store the actual Huffman tree — it stores only the **bit-lengths**. The receiver can reconstruct the canonical code:

```
Rule: Given bit-lengths, assign codes in symbol order, shortest first,
      incrementing by 1 and left-shifting when moving to longer length.

bit_lengths: A=2, B=2, C=3, D=3

Sorted by length then symbol:
  (2, A), (2, B), (3, C), (3, D)

Canonical code assignment:
  A → 00          (start at 0b00 for length 2)
  B → 01          (increment)
  C → 100         (shift left: 0b01+1=0b10 → 0b100 for length 3)
  D → 101         (increment)
```

This means the compressed stream only needs to send the length array, saving significant overhead compared to sending the full tree.

---

## 11. Connection to Production Code

### In zlib `trees.c`:

```
build_tree(s, desc)
  └── Uses s->heap[1..s->heap_len] (1-indexed min-heap of tree_desc)
  └── pqdownheap(s, tree, k) for each non-leaf during heapify
  └── The heap stores indices into tree[] (ct_data array)
  └── Frequencies in tree[i].Freq, bit-lengths in tree[i].Len
  └── After build_tree(): calls gen_bitlen() to flatten to lengths
  └── Then build_bl_tree() encodes the length alphabet itself
      (Huffman of Huffman — the "code length alphabet" in DEFLATE)

DEFLATE symbol tables:
  Literal/length alphabet: 0-285  (286 symbols, lengths 1-15)
  Distance alphabet:        0-29   (30 symbols, lengths 1-15)
  Code-length alphabet:     0-18   (19 symbols, lengths 0-7)
```

### In the ADSP pedometer / audio codec context:

Huffman coding appears in:
1. **Audio codec frames** — variable-rate coding of spectral coefficients
2. **Compressed sensor payloads** — SNS protocol compression before transport
3. **Firmware image compression** — zlib deflate for OTA update packages

The `pqdownheap` function you will encounter in embedded zlib ports may use:
- Fixed-point arithmetic instead of floating-point
- Sentinel values at heap[0] to avoid bounds checks in the inner loop
- The SMALLEST macro to compare both frequency AND symbol value for tie-breaking (ensures canonical trees are reproducible across platforms)
