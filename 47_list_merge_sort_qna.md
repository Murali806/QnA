# Q47 — Linked List Merge Sort (Linux list_sort)

**Difficulty:** Medium
**Source:** Linux `lib/list_sort.c` — `list_sort()`; used for VMA list sort, dentry children, driver probe ordering
**Topic:** Linked list merge sort, bottom-up iterative, O(n log n) time, O(1) space

---

## 1. Problem Statement

Implement merge sort on a linked list using the **bottom-up iterative** approach:

```
merge(l1, l2, cmp)   → merge two sorted lists into one sorted list
list_sort(head, cmp) → sort a singly-linked list in-place, O(n log n) time,
                        O(1) extra space (no recursion, no auxiliary array)
```

Then:
1. Trace sort of `[5, 3, 8, 1, 9, 2, 7, 4]` showing each merge pass.
2. Prove O(n log n) time and O(1) space for the iterative bottom-up approach.
3. Show how Linux `list_sort` uses a small array `pending[MAX_LIST_LENGTH_BITS]` to avoid recursion and merge in the natural order.
4. Extend to a **doubly-linked list** (update `prev` pointers after merge).

### Constraints

- No auxiliary array — sort entirely using the existing `next` pointers.
- No recursion — use an explicit stack/array of pending sublists.
- The comparator `cmp(a, b)` returns negative if a < b, 0 if equal, positive if a > b.
- Stable sort: equal elements must preserve their original relative order.

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│              LIST_SORT BOTTOM-UP MERGE PIPELINE                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   input list (head)                                              │
│         │                                                        │
│         ▼                                                        │
│   ┌──────────────┐  for each node    ┌──────────────────────┐   │
│   │  scan loop   │──────────────────▶│ pending[] (binary    │   │
│   │  cur=head…   │   isolate 1-node  │   counter array)     │   │
│   └──────────────┘                   │  pending[k] = run 2^k│   │
│                                      └──────────┬───────────┘   │
│                                                 │                │
│                               carry up bits     ▼                │
│                                      ┌──────────────────────┐   │
│                                      │ merge(pending[i],    │   │
│                                      │       carry)         │   │
│                                      │ until pending[i]==NULL│  │
│                                      └──────────┬───────────┘   │
│                                                 │                │
│                                                 ▼                │
│                                      ┌──────────────────────┐   │
│                            DRAIN ──▶ │ merge all remaining  │   │
│                                      │ pending[k] from low  │   │
│                                      │ to high              │   │
│                                      └──────────┬───────────┘   │
│                                                 ▼                │
│                                          ┌──────────┐           │
│                                          │ sorted   │           │
│                                          │ list     │           │
│                                          └──────────┘           │
└──────────────────────────────────────────────────────────────────┘
```

### Why Not Quicksort on a Linked List?

Quicksort requires O(1) random access for efficient partitioning. On a linked list, finding the median pivot is O(n), and partitioning around a random element gives O(n^2) worst case without extra work. Merge sort is the natural choice because:
- Splitting a linked list at the midpoint is O(n) (fast/slow pointer).
- Merging two sorted lists is O(n) and uses only existing pointers.
- No random access is required.

### Top-Down vs. Bottom-Up

**Top-down recursive:**
```
sort(head):
    mid = find_middle(head)   → O(n/2) each call
    left  = sort(head)
    right = sort(mid)
    return merge(left, right)
```
Recursion depth = O(log n). Stack frames = O(log n). Acceptable for most use cases but problematic on embedded systems with small stacks.

**Bottom-up iterative (Linux approach):**
```
Pass 1: merge adjacent pairs    → runs of length 2
Pass 2: merge adjacent pairs    → runs of length 4
Pass 3: merge adjacent pairs    → runs of length 8
...
Pass k: merge adjacent pairs    → runs of length 2^k
Stop when one run covers all n elements.
```
O(1) extra space (only a fixed-size array of run pointers). No recursion. O(n log n) guaranteed.

### Linux list_sort Design

Linux `list_sort` uses a `pending[]` array indexed by the **number of trailing ones** in the count of processed nodes. This is equivalent to a binary counter: when node i is processed, it is merged into the pending list at the bit position of the lowest clear bit of i. This ensures that at any moment, `pending[k]` holds a sorted run of exactly `2^k` nodes (or is empty), guaranteeing O(n log n) total merge work.

```
pending[0]: run of size 1  (or empty)
pending[1]: run of size 2  (or empty)
pending[2]: run of size 4  (or empty)
...
pending[k]: run of size 2^k (or empty)
```

When a new node arrives:
- Set `pending[0]` = new node (single-element run).
- For each bit position i=0,1,...: if `pending[i]` is non-empty, merge `pending[i]` with `pending[i+1]`, store result in `pending[i+1]`, clear `pending[i]`. Stop at the first empty slot.

This is exactly how binary addition carries work — hence "binary merge sort".

### Stability

Merge sort is naturally stable if the merge step breaks ties in favor of the left list element. This preserves the original input order for equal keys — critical for Linux's use in VMA merging (where two VMAs with the same start address must retain their registration order) and `dentry` sort.

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ pending[k] holds a sorted run of EXACTLY 2^k nodes  │
│ (or is NULL) — equivalent to a binary counter where │
│ each "carry" is a merge of two same-size runs.      │
└─────────────────────────────────────────────────────┘
```

### State-Evolution Diagram: pending[] Filling Up

Tracking pending[] as nodes [5,3,8,1,9,2,7,4] are processed:

```
count  bits  pending[3] pending[2] pending[1] pending[0]   action
─────  ────  ─────────  ─────────  ─────────  ──────────  ────────────
  0    000      _          _          _          _         init
  1    001      _          _          _         [5]        place at 0
  2    010      _          _         [3,5]       _         carry: 0→1
  3    011      _          _         [3,5]      [8]        place at 0
  4    100      _         [1,3,5,8]   _          _         carry: 0→1→2
  5    101      _         [1,3,5,8]   _         [9]        place at 0
  6    110      _         [1,3,5,8]  [2,9]       _         carry: 0→1
  7    111      _         [1,3,5,8]  [2,9]      [7]        place at 0
  8   1000   [1,2,3,4,    _           _          _         carry:0→1→2→3
              5,7,8,9]
```

Pattern: pending[k] is non-empty iff bit k of `count` is set, and holds
a sorted run of 2^k items.

### Pass-by-Pass Merge Timeline (Sequence Diagram)

```
Time ──▶
                                                          DONE
Pass 0   [5][3][8][1][9][2][7][4]                          │
   │       \  /  \  /  \  /  \  /                          │
   ▼        ▼    ▼    ▼    ▼                               │
Pass 1   [3,5] [1,8] [2,9] [4,7]                           │
   │       \   /     \   /                                 │
   ▼        ▼         ▼                                    │
Pass 2   [1,3,5,8]  [2,4,7,9]                              │
   │           \    /                                      │
   ▼            ▼                                          │
Pass 3   [1,2,3,4,5,7,8,9] ───────────────────────────────▶│

Each pass: O(n) work (every element touched once)
Number of passes: ceil(log2 n) = 3 for n=8
Total: O(n log n)
```

### Step-by-Step Trace Table for the Carry Loop

Processing node 4 (count was 7=0b111 → becomes 8=0b1000):

```
| bit | pending[bit] before | carry in    | action       | pending[bit] after |
|-----|---------------------|-------------|--------------|--------------------|
|  0  | [7]                 | [4]         | merge → carry| NULL               |
|  1  | [2,9]               | [4,7]       | merge → carry| NULL               |
|  2  | [1,3,5,8]           | [2,4,7,9]   | merge → carry| NULL               |
|  3  | NULL                | [1,2,...,9] | place, stop  | [1,2,3,4,5,7,8,9]  |
```

Carry walks up exactly the trailing-ones of the previous count
(`7 = 0b111` → 3 trailing ones → 3 merges → land at bit 3).

### Mini-Example: Sort [4, 1, 3, 2]

```
Initial: 4 -> 1 -> 3 -> 2 -> NULL

Process 4 (count=1):  pending[0]=[4]
Process 1 (count=2):  carry=[1], merge([4],[1])=[1,4], pending[1]=[1,4]
Process 3 (count=3):  pending[0]=[3]
Process 2 (count=4):  carry=[2], merge([3],[2])=[2,3], carry=[2,3]
                      merge([1,4],[2,3])=[1,2,3,4], pending[2]=[1,2,3,4]

Drain: result=[1,2,3,4]
```

merge step trace for `[1,4]+[2,3]`:
```
1 vs 2 → pick 1   l1=[4]
4 vs 2 → pick 2   l2=[3]
4 vs 3 → pick 3   l2=NULL
append rest l1=[4]
→ [1,2,3,4] ✓
```

### Edge Cases

**Empty list (n=0):** `cur = head = NULL` → main while loop never executes →
all `pending[]` slots NULL → drain produces NULL. Returns NULL. Correct.

**Single element (n=1):** Loop processes once: `pending[0] = [x]`. Drain
unwinds to `result = merge(NULL, [x]) = [x]`. Returns `[x]`. Correct.

**Two-element list `[b, a]`:**
```
Process b: pending[0]=[b]
Process a: carry=[a], pending[0]=[b] non-empty
           merge([b],[a]) — cmp(b,a)>0 → pick a; tail.next=l1=[b]
           result=[a,b], pending[1]=[a,b]
Drain: returns [a,b]    ✓
```
The tie-break path (`cmp <= 0` picks l1) is never taken here, but stability
is preserved for equal keys (left wins).

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Always merging two SAME-size runs (2^k each) bounds │
│ each node's participation to at most log2(n) merges │
│ — this is the source of the O(n log n) tight bound. │
└─────────────────────────────────────────────────────┘
```

### Comparison Table: Sort Algorithms on Linked Lists

```
| Algorithm     | Time avg   | Time WC    | Space      | Stable | Notes        |
|---------------|------------|------------|------------|--------|--------------|
| Merge sort    | O(n log n) | O(n log n) | O(1) iter  | YES    | Linux choice |
|   bottom-up   |            |            | O(log n)rec|        |              |
| Quicksort     | O(n log n) | O(n^2)     | O(log n)   | NO     | Partition is |
|               |            |            |            |        | painful w/o  |
|               |            |            |            |        | random access|
| Heapsort      | O(n log n) | O(n log n) | O(n)       | NO     | Needs random |
|               |            |            |            |        | access; awk- |
|               |            |            |            |        | ward on list |
| Insertion srt | O(n^2)     | O(n^2)     | O(1)       | YES    | OK if n<32   |
| Timsort       | O(n)       | O(n log n) | O(n)       | YES    | Natural runs |
|   (natural)   |  best      |            |            |        | win on near- |
|               |            |            |            |        | sorted input |
```

---

## 3. Visual Walkthrough

### Sorting [5, 3, 8, 1, 9, 2, 7, 4]

Initial list:
```
5 -> 3 -> 8 -> 1 -> 9 -> 2 -> 7 -> 4 -> NULL
```

#### Pass 1: Merge pairs of size 1 into sorted pairs of size 2

```
Pair (5,3) → [3,5]
Pair (8,1) → [1,8]
Pair (9,2) → [2,9]
Pair (7,4) → [4,7]

After pass 1:
3->5->NULL   1->8->NULL   2->9->NULL   4->7->NULL
```

#### Pass 2: Merge pairs of size 2 into sorted runs of size 4

```
Merge [3,5] + [1,8]:
  compare 3 vs 1: pick 1
  compare 3 vs 8: pick 3
  compare 5 vs 8: pick 5
  remaining: 8
  → [1,3,5,8]

Merge [2,9] + [4,7]:
  compare 2 vs 4: pick 2
  compare 9 vs 4: pick 4
  compare 9 vs 7: pick 7
  remaining: 9
  → [2,4,7,9]

After pass 2:
1->3->5->8->NULL   2->4->7->9->NULL
```

#### Pass 3: Merge runs of size 4 into one sorted run of size 8

```
Merge [1,3,5,8] + [2,4,7,9]:
  1 vs 2: pick 1
  3 vs 2: pick 2
  3 vs 4: pick 3
  5 vs 4: pick 4
  5 vs 7: pick 5
  8 vs 7: pick 7
  8 vs 9: pick 8
  remaining: 9
  → [1,2,3,4,5,7,8,9]

Final: 1->2->3->4->5->7->8->9->NULL
```

### Binary-Counter (pending[]) Trace for [5,3,8,1]

```
Start: pending = [_, _, _, ...]   (all empty)

Process node 5 (count=1=0b001):
  pending[0] = [5]

Process node 3 (count=2=0b010):
  pending[0] = [3]
  pending[0] non-empty: merge pending[0]=[3] with pending[0]=[5] = [3,5]
  Actually: carry: merge new [3] with pending[0]=[5] → [3,5] → store in pending[1]
  pending[0] = empty, pending[1] = [3,5]

Process node 8 (count=3=0b011):
  pending[0] = [8]
  (bit 0 of count=3 is 1 → no carry yet; we just set pending[0]=[8])

Process node 1 (count=4=0b100):
  pending[0] = [1]
  bit 0: pending[0]=[8] non-empty → merge [1]+[8]=[1,8] → carry to bit 1
  pending[0] = empty
  bit 1: pending[1]=[3,5] non-empty → merge [1,8]+[3,5]=[1,3,5,8] → carry to bit 2
  pending[1] = empty, pending[2] = [1,3,5,8]

Final merge (drain): pending[2] = [1,3,5,8]
```

---

## 4. Approach and Algorithm

### merge(l1, l2, cmp)

```
Create dummy head sentinel.
tail = &dummy
while l1 != NULL and l2 != NULL:
    if cmp(l1, l2) <= 0:      # stable: left wins on tie
        tail.next = l1
        l1 = l1.next
    else:
        tail.next = l2
        l2 = l2.next
    tail = tail.next
tail.next = (l1 if l1 else l2)   # append remaining
return dummy.next
```

### list_sort (bottom-up iterative with pending[])

```
MAX_BITS = ceil(log2(n_max)) + 1
pending = [NULL] * MAX_BITS

cur = head
count = 0
while cur != NULL:
    next = cur.next
    cur.next = NULL          # isolate single-element run
    carry = cur
    for bit in 0..MAX_BITS-1:
        if pending[bit] is NULL:
            pending[bit] = carry
            break
        carry = merge(pending[bit], carry, cmp)
        pending[bit] = NULL
    count++
    cur = next

# Drain: merge all remaining pending runs
result = NULL
for bit in 0..MAX_BITS-1:
    if pending[bit] is not NULL:
        result = merge(pending[bit], result, cmp)   # merge in increasing size order

return result
```

### Doubly-Linked List Extension

After the sort, a single backward pass rebuilds `prev` pointers:

```
prev = NULL
cur  = result
while cur != NULL:
    cur.prev = prev
    prev     = cur
    cur      = cur.next
if prev:
    prev.next = head_sentinel   # reattach to sentinel tail
    head_sentinel.prev = prev
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>

/* ---- Singly-linked list node ---- */

typedef struct Node {
    int          val;
    struct Node *next;
} Node;

/* ---- Comparator: return negative if a < b, 0 if equal, positive if a > b ---- */

typedef int (*cmp_fn)(const Node *a, const Node *b);

static int int_cmp(const Node *a, const Node *b) {
    return a->val - b->val;
}

/* ---- merge: merge two sorted lists ---- */

static Node *merge(Node *l1, Node *l2, cmp_fn cmp) {
    Node  dummy;          /* sentinel head: avoids NULL checks */
    Node *tail = &dummy;
    dummy.next  = NULL;

    while (l1 && l2) {
        /* Stable: pick l1 on tie (cmp <= 0) */
        if (cmp(l1, l2) <= 0) {
            tail->next = l1;
            l1         = l1->next;
        } else {
            tail->next = l2;
            l2         = l2->next;
        }
        tail = tail->next;
    }
    tail->next = l1 ? l1 : l2;   /* append the non-empty remainder */
    return dummy.next;
}

/* ---- list_sort: bottom-up iterative with pending[] binary counter ---- */

#define MAX_BITS 32   /* enough for 2^32 elements */

Node *list_sort(Node *head, cmp_fn cmp) {
    Node *pending[MAX_BITS];
    for (int i = 0; i < MAX_BITS; i++) pending[i] = NULL;

    Node *cur = head;

    while (cur) {
        Node *nxt  = cur->next;
        cur->next  = NULL;       /* isolate this node into a single-element run */
        Node *carry = cur;

        /*
         * Binary-counter carry propagation:
         * Find the lowest bit position where pending[bit] is NULL.
         * Merge carry into each non-NULL pending slot on the way up.
         */
        for (int bit = 0; bit < MAX_BITS; bit++) {
            if (pending[bit] == NULL) {
                pending[bit] = carry;
                carry = NULL;
                break;
            }
            /* Merge the two same-size runs; carry the result upward */
            carry       = merge(pending[bit], carry, cmp);
            pending[bit] = NULL;
        }

        cur = nxt;
    }

    /* Drain: merge all remaining pending runs from smallest to largest.
     * Merging smaller runs into larger ones preserves stability. */
    Node *result = NULL;
    for (int bit = 0; bit < MAX_BITS; bit++) {
        if (pending[bit]) {
            result = merge(pending[bit], result, cmp);
        }
    }

    return result;
}

/* ---- Doubly-linked list extension: rebuild prev pointers ---- */

typedef struct DNode {
    int           val;
    struct DNode *next;
    struct DNode *prev;
} DNode;

static int dnode_cmp(const Node *a, const Node *b) {
    return ((DNode *)a)->val - ((DNode *)b)->val;
}

static void rebuild_prev(DNode *head) {
    DNode *prev = NULL;
    DNode *cur  = head;
    while (cur) {
        cur->prev = prev;
        prev      = cur;
        cur       = cur->next;
    }
}

/* ---- Helpers ---- */

static Node *make_list(int *arr, int n) {
    Node *head = NULL, *tail = NULL;
    for (int i = 0; i < n; i++) {
        Node *nd = malloc(sizeof(Node));
        nd->val  = arr[i];
        nd->next = NULL;
        if (!head) head = tail = nd;
        else { tail->next = nd; tail = nd; }
    }
    return head;
}

static void print_list(Node *head) {
    for (Node *cur = head; cur; cur = cur->next)
        printf("%d%s", cur->val, cur->next ? " -> " : "\n");
}

/* ---- Demo ---- */

int main(void) {
    int arr[] = {5, 3, 8, 1, 9, 2, 7, 4};
    int n     = sizeof(arr) / sizeof(arr[0]);

    Node *head = make_list(arr, n);
    printf("Before: "); print_list(head);

    head = list_sort(head, int_cmp);
    printf("After:  "); print_list(head);

    /* Verify */
    int prev_val = INT32_MIN;
    for (Node *cur = head; cur; cur = cur->next) {
        if (cur->val < prev_val) { printf("SORT ERROR\n"); return 1; }
        prev_val = cur->val;
    }
    printf("Sort verified OK\n");
    return 0;
}
```

### Python

```python
from __future__ import annotations
from typing import Optional, Callable


class Node:
    """Singly-linked list node."""
    def __init__(self, val: int):
        self.val:  int           = val
        self.next: Optional[Node] = None

    def __repr__(self) -> str:
        return f"Node({self.val})"


# ---- merge: merge two sorted singly-linked lists ----

def merge(l1: Optional[Node], l2: Optional[Node],
          cmp: Callable) -> Optional[Node]:
    """
    Merge two sorted lists into one sorted list.
    Stable: l1 wins on tie (cmp(l1,l2) <= 0 picks l1).
    Returns the head of the merged list.
    """
    dummy = Node(0)         # sentinel head: avoids special-casing first node
    tail  = dummy

    while l1 and l2:
        if cmp(l1, l2) <= 0:
            tail.next = l1
            l1        = l1.next
        else:
            tail.next = l2
            l2        = l2.next
        tail = tail.next

    tail.next = l1 if l1 else l2   # append the non-exhausted list
    return dummy.next


# ---- list_sort: bottom-up iterative using pending[] binary counter ----

MAX_BITS = 32   # supports up to 2^32 elements

def list_sort(head: Optional[Node],
              cmp: Callable = None) -> Optional[Node]:
    """
    Sort a singly-linked list in O(n log n) time and O(1) extra space.
    Uses the bottom-up binary-counter merge technique from Linux list_sort.
    """
    if cmp is None:
        cmp = lambda a, b: (a.val > b.val) - (a.val < b.val)

    pending = [None] * MAX_BITS    # pending[k] = sorted run of 2^k nodes

    cur = head
    while cur:
        nxt      = cur.next
        cur.next = None           # isolate into single-element run
        carry    = cur

        # Binary-counter carry: find lowest empty slot, merging on the way up
        for bit in range(MAX_BITS):
            if pending[bit] is None:
                pending[bit] = carry
                carry = None
                break
            carry       = merge(pending[bit], carry, cmp)
            pending[bit] = None

        cur = nxt

    # Drain: merge all non-empty pending runs, smallest first
    result = None
    for bit in range(MAX_BITS):
        if pending[bit] is not None:
            result = merge(pending[bit], result, cmp)

    return result


# ---- Doubly-linked list extension ----

class DNode:
    """Doubly-linked list node."""
    def __init__(self, val: int):
        self.val:  int            = val
        self.next: Optional[DNode] = None
        self.prev: Optional[DNode] = None

    def __repr__(self) -> str:
        return f"DNode({self.val})"


def rebuild_prev(head: Optional[DNode]) -> None:
    """
    After sorting (which only maintains next pointers),
    do a single forward pass to fix all prev pointers.
    O(n) time, O(1) space.
    """
    prev = None
    cur  = head
    while cur:
        cur.prev = prev
        prev     = cur
        cur      = cur.next


# ---- Helper: build list from array ----

def make_list(arr: list) -> Optional[Node]:
    if not arr:
        return None
    head = Node(arr[0])
    cur  = head
    for v in arr[1:]:
        cur.next = Node(v)
        cur      = cur.next
    return head


def list_to_array(head: Optional[Node]) -> list:
    result = []
    cur = head
    while cur:
        result.append(cur.val)
        cur = cur.next
    return result


# ---- Demo ----

if __name__ == "__main__":
    arr  = [5, 3, 8, 1, 9, 2, 7, 4]
    head = make_list(arr)

    print(f"Before: {list_to_array(head)}")
    head = list_sort(head)
    print(f"After:  {list_to_array(head)}")

    # Verify
    vals = list_to_array(head)
    assert vals == sorted(arr), f"Sort error: {vals}"
    print("Sort verified OK")
```

---

## 6. Dry Run

### Full Merge Pass Trace for [5, 3, 8, 1, 9, 2, 7, 4]

```
=== Pass 1 (run_size=1, merge pairs) ===

pending[] all empty.

Process 5: pending[0] = [5]
Process 3: pending[0]=[5] exists → merge([5],[3])=[3,5]; pending[0]=NULL, pending[1]=[3,5]
Process 8: pending[0] = [8]
Process 1: pending[0]=[8] exists → merge([8],[1])=[1,8]; carry=[1,8]
           pending[1]=[3,5] exists → merge([3,5],[1,8])=[1,3,5,8]; carry=[1,3,5,8]
           pending[2] = [1,3,5,8]

After 4 nodes: pending = [None, None, [1,3,5,8], ...]

Process 9: pending[0] = [9]
Process 2: pending[0]=[9] → merge([9],[2])=[2,9]; pending[1]=[2,9]
Process 7: pending[0] = [7]
Process 4: pending[0]=[7] → merge([7],[4])=[4,7]; carry=[4,7]
           pending[1]=[2,9] → merge([2,9],[4,7])=[2,4,7,9]; carry=[2,4,7,9]
           pending[2]=[1,3,5,8] → merge([1,3,5,8],[2,4,7,9])=[1,2,3,4,5,7,8,9]
           pending[3] = [1,2,3,4,5,7,8,9]

Drain: result = merge(None, [1,2,3,4,5,7,8,9]) = [1,2,3,4,5,7,8,9]
```

### merge([3,5], [1,8]) Step-by-Step

```
dummy -> NULL   tail = dummy

Round 1: cmp(3,1)=+2 > 0 → pick 1
  tail.next = [1],  l2 = [8]
  tail = [1]

Round 2: cmp(3,8)=-5 < 0 → pick 3
  tail.next = [3],  l1 = [5]
  tail = [3]

Round 3: cmp(5,8)=-3 < 0 → pick 5
  tail.next = [5],  l1 = NULL
  tail = [5]

l1=NULL, l2=[8]: tail.next = [8]

Result: dummy.next = [1] -> [3] -> [5] -> [8] -> NULL  ✓
```

---

## 7. Complexity Analysis

### Time Complexity: O(n log n)

**Number of merge passes:** With n elements, the bottom-up method performs ceil(log_2 n) passes. After pass k, every run has length 2^k.

**Work per pass:** Each pass merges all n elements exactly once (each element participates in exactly one merge operation per pass). Merging two runs of total length m costs O(m) comparisons.

**Total:** ceil(log_2 n) passes × O(n) work per pass = O(n log n).

**Formal argument for pending[]:**

Let T(n) = total number of comparisons. When node i is processed:
- It is merged into pending[0].
- If pending[0] was occupied, merge happens (2 elements → 2 comparisons + carry).
- If pending[1] was occupied, another merge (4 elements → 4 comparisons + carry).
- ...at most log_2(n) carries for any single node.

Total carries across all n nodes = sum of (number of set bits below highest bit) over all i from 1 to n = O(n log n).

### Space Complexity: O(1) Extra

`pending[]` has `MAX_BITS = 32` or `64` slots — a **constant** amount of space regardless of n (since n ≤ 2^64). No recursion stack. No auxiliary array. The only allocation is for nodes themselves, which were already allocated.

Compare to **top-down recursive**:
- Recursion depth = O(log n).
- Each recursive call uses O(1) stack space.
- Total stack: O(log n) — NOT O(1).

The bottom-up iterative approach achieves strict O(1) extra space.

### Stability Proof

In `merge(l1, l2, cmp)`, equal elements (`cmp(l1,l2) == 0`) always pick from `l1` (left list). Since bottom-up merge always merges earlier-seen runs as `l1` when runs are equal size, relative order of equal elements is preserved throughout all passes. This matches the standard stability requirement.

---

## 8. Follow-up / Optimization

### Natural Merge Sort (Timsort)

Standard bottom-up merge sort creates synthetic runs of size 1. **Natural merge sort** instead uses pre-existing ascending runs in the input:

```
scan input: find maximal ascending runs [5], [3,8], [1,9], [2,7], [4]
merge adjacent runs until one run remains
```

This degrades to O(n log n) worst case but achieves O(n) on nearly-sorted input. Timsort (Python's built-in sort) uses this approach with minimum run length of 32–64 elements.

### Linux list_sort: Handling Odd Lengths

When n is not a power of 2, the last "pass" has an odd number of runs. The pending[] approach handles this naturally: at drain time, a run of 2^k is merged with the accumulated result (which may be smaller). This is still O(n log n) because the merge work is proportional to the total number of elements, not to the number of runs.

### Doubly-Linked List: One Extra Pass

Rebuilding `prev` pointers requires one O(n) forward scan after sorting. This is unavoidable: the merge function reorders nodes, invalidating all `prev` pointers, and only after the final merge is the order known. Linux's `list_sort` uses exactly this strategy:

```c
/* lib/list_sort.c (simplified) */
void list_sort(struct list_head *head, cmp_func cmp) {
    /* ... bottom-up merge on next pointers ... */

    /* Final step: rebuild prev pointers in O(n) */
    struct list_head *tail = head;
    do {
        tail->next->prev = tail;
        tail = tail->next;
    } while (tail->next != head);
    tail->next->prev = tail;   /* head sentinel's prev = last node */
}
```

### Production Impact of Sorting Stability

Linux uses `list_sort` for **VMA (Virtual Memory Area) sorting** during `exec()`. Two VMAs can have the same `vm_start` (e.g., a zero-length VMA at a given address). Stability ensures these retain their original insertion order, preventing non-deterministic behavior in `/proc/<pid>/maps` output.

---

## 9. Connection to Production Code

From Linux `lib/list_sort.c`:

```c
/*
 * The pending array acts as a stack of sorted sublists.
 * pending[i] holds a sorted list of exactly 2^i elements, or is NULL.
 *
 * This is equivalent to the bottom digits of a binary counter:
 * processing the k-th element triggers merges at all bit positions
 * below the lowest zero bit of k.
 */
#define MAX_LIST_LENGTH_BITS 20   /* sufficient for up to 2^20 = 1M elements */

__attribute__((nonnull(2,3)))
void list_sort(void *priv, struct list_head *head,
               int (*cmp)(void *priv, const struct list_head *a,
                          const struct list_head *b))
{
    struct list_head *part[MAX_LIST_LENGTH_BITS+1]; /* pending[] */
    /* ... binary-counter merge loop ... */
}
```

**Production use cases:**
- `fs/dcache.c`: `dentry_children_sort()` — sorts child dentries for consistent `/proc` directory output.
- `mm/mmap.c`: `vma_link()` / sort after mmap — ensures VMA list is always sorted by `vm_start` for binary search in `find_vma()`.
- `drivers/base/dd.c`: `driver_probe_device()` — sorts devices before probe to ensure deterministic initialization order.

**Why O(1) space matters in the kernel:**
- `list_sort` may be called in contexts with strict stack limits (e.g., interrupt handlers, kernel threads with 8 KB stacks on arm32).
- The `MAX_LIST_LENGTH_BITS=20` array uses only 20 pointers = 160 bytes on a 64-bit system — completely negligible.
- Recursive merge sort with depth log_2(1M) = 20 levels would use 20 stack frames × ~64 bytes = 1280 bytes — acceptable but wasteful. The iterative approach uses less stack than even a single recursive call.
