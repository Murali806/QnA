# Q37: Red-Black Tree Insertion with Rebalancing

**Difficulty:** Hard
**Topic:** Red-black tree, rotations, rebalancing
**Source:** Linux `lib/rbtree.c` — `rb_insert_color()`; CFS scheduler `kernel/sched/fair.c` (vruntime); VMA management; timer heap

---

## 1. Problem Statement

A red-black tree (RBT) is a self-balancing BST that guarantees O(log n) insert, delete, and search by maintaining five invariants using node colors (red/black).

**Implement:**

```c
struct RBNode {
    int      key;
    struct RBNode *left, *right, *parent;
    int      color;   /* RED = 0, BLACK = 1 */
};

void left_rotate (struct RBNode **root, struct RBNode *x);
void right_rotate(struct RBNode **root, struct RBNode *x);
void rb_insert   (struct RBNode **root, int key);
void rb_fix_insert(struct RBNode **root, struct RBNode *z);
```

**Red-black tree invariants (must hold after every insertion):**

1. Every node is either RED or BLACK.
2. The root is BLACK.
3. Every leaf (NULL sentinel) is BLACK.
4. A RED node's children are both BLACK (no two consecutive RED nodes).
5. All simple paths from any node to its descendant NULL leaves contain the same number of BLACK nodes (black-height is uniform).

**Tasks:**

1. Implement `left_rotate` and `right_rotate`.
2. Implement `rb_fix_insert` covering all 4 cases (symmetric for left/right subtree of grandparent).
3. Show all 4 cases as ASCII diagrams.
4. Trace inserting keys `[10, 20, 30, 15, 25, 5]` step by step, drawing the tree after each insertion.
5. Implement in Python.

**Constraints:**

- Use a NULL sentinel for leaves (or simply NULL pointers treated as BLACK).
- No memory leaks: allocate with `malloc`, free with `free`.
- At most 2 rotations per insertion (amortized O(1) rotations).
- After all insertions, the tree must satisfy all five invariants.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
   ┌──────────────────────────────────────────────────────────────┐
   │            RED-BLACK TREE INSERTION PIPELINE                 │
   └──────────────────────────────────────────────────────────────┘

   ┌─────────────┐       ┌────────────┐       ┌──────────────┐
   │  rb_insert  │──────▶│ Phase 1:   │──────▶│ Phase 2:     │
   │  (root,key) │       │ BST descent│       │ link new red │
   └─────────────┘       │  O(log n)  │       │ leaf to tree │
                         └────────────┘       └──────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────┐
                                              │ Phase 3:     │
                                              │ rb_fix_insert│
                                              │ (z initially │
                                              │  RED)        │
                                              └──────────────┘
                                                      │
                              ┌───────────────────────┼─────────────────────┐
                              ▼                       ▼                     ▼
                      ┌──────────────┐      ┌──────────────┐      ┌─────────────┐
                      │ parent BLACK │      │ uncle RED    │      │ uncle BLACK │
                      │ → done       │      │ → Case 1     │      │ → Case 2/3  │
                      │ (root forced │      │   recolor    │      │   rotate    │
                      │  BLACK)      │      │   z = grandp │      │   + recolor │
                      └──────────────┘      │   loop again │      │   loop ends │
                                            └──────────────┘      └─────────────┘

   Invariants checked end-to-end:
     1. Every node RED or BLACK
     2. Root is BLACK
     3. NULL leaves are BLACK
     4. RED has no RED child (no double-red)
     5. Equal black-height on every root→leaf path
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ A new node is always inserted RED so that black-    │
   │ heights stay balanced for free; the only invariant  │
   │ that can break is the "no double-red" rule, and     │
   │ that is exactly what rb_fix_insert repairs.         │
   └─────────────────────────────────────────────────────┘

### 2.0.1 State-evolution: tree state after each insertion of [10,20,30,15,25,5]

```
Insert 10:                Insert 20:               Insert 30:
   ┌─────┐                ┌─────┐                  ┌─────┐
   │ 10B │                │ 10B │                  │ 20B │   <- left-rotate
   └─────┘                └──┬──┘                  ├─────┤      at 10 fixed
                             │ R                   │     │      double-red
                          ┌──┴──┐               ┌──┴┐ ┌──┴┐
                          │ 20R │               │10R│ │30R│
                          └─────┘               └───┘ └───┘

Insert 15 (uncle 30 RED → Case 1 recolor):
   Before fix:            After fix:
        20B                    20B
       /   \                  /   \
     10R   30R              10B   30B    <- both children ↓ BLACK
       \                      \
       15R                    15R        <- 15 stays RED, no rotation
       (double-red 10R-15R)

Insert 25 (parent 30B → no fix needed):
        20B
       /   \
     10B   30B
       \   /
      15R 25R

Insert 5 (parent 10B → no fix needed):
        20B
       /   \
     10B   30B
    /   \  /
   5R  15R 25R

Final inorder: 5R 10B 15R 20B 25R 30B  ✓ all 5 invariants hold
```

### 2.1 Why red-black trees?

A plain BST degenerates to a linked list when keys are inserted in sorted order (each new key becomes the rightmost child). Red-black trees prevent this by enforcing the black-height invariant, which limits the height to at most 2 * log2(n+1).

| Structure | Insert | Search | Worst-case height |
|---|---|---|---|
| Unsorted array | O(1) | O(n) | -- |
| Sorted array | O(n) | O(log n) | -- |
| BST (random) | O(log n) | O(log n) | O(n) degenerate |
| AVL tree | O(log n) | O(log n) | 1.44 * log2(n) |
| Red-black tree | O(log n) | O(log n) | 2 * log2(n+1) |

RBTs are preferred in kernel code over AVL trees because:
- RBTs require at most 2 rotations per insertion vs up to O(log n) for AVL.
- RBTs require at most 3 rotations per deletion (AVL: O(log n)).
- The Linux `lib/rbtree.c` implementation packs the color bit into the low bit of the parent pointer (since pointers are at least 4-byte aligned), saving one word per node.

### 2.2 The four insertion cases

After BST-inserting a RED node `z`:

| Case | Condition | Action |
|---|---|---|
| 1 | Uncle is RED | Recolor parent + uncle BLACK, grandparent RED; move `z` up to grandparent |
| 2 | Uncle is BLACK; `z` is "zig-zag" (inner child) | Rotate parent to convert to Case 3 |
| 3 | Uncle is BLACK; `z` is "zig-zig" (outer child) | Rotate grandparent + recolor |
| 4 | `z` is root | Color root BLACK (loop terminates) |

Cases 2 and 3 are symmetric for left/right depending on whether the parent is the grandparent's left or right child.

---

## 3. Visual Walkthrough

### 3.1 Left rotation on node x

```
Before left_rotate(root, x):          After:

        x                                   y
       / \                                 / \
      A   y           --->                x   C
         / \                             / \
        B   C                           A   B

x's right child (y) takes x's place.
x becomes y's left child.
y's old left child (B) becomes x's right child.
```

### 3.2 Right rotation on node y

```
Before right_rotate(root, y):          After:

        y                                   x
       / \                                 / \
      x   C           --->               A   y
     / \                                    / \
    A   B                                  B   C

Symmetric to left rotation.
```

### 3.3 Case 1 — Uncle is RED (recolor and rise)

```
        Gb                                  Gr       <- grandparent becomes RED
       /  \                                /  \
      Pr   Ur       --->                  Pb   Ub    <- parent & uncle -> BLACK
     /                                   /
    Zr                                  Zr

G = grandparent, P = parent, U = uncle, Z = inserted node.
Subscript r = RED, b = BLACK.

After recoloring, treat G as a newly inserted RED node and repeat from G.
This is the "rise" step: the fix propagates upward.
```

### 3.4 Case 2 — Uncle BLACK, zig-zag (inner child) — left-right

```
        Gb                                  Gb
       /  \                                /  \
      Pr   Ub      left_rotate(P)  -->    Zr   Ub    <- now Z is outer child
       \                                  /
        Zr                               Pr

After rotation, relabel: old P is now Z (newly inserted), old Z is now P.
Fall through to Case 3.
```

### 3.5 Case 3 — Uncle BLACK, zig-zig (outer child) — left-left

```
        Gb                                  Pb
       /  \                                /  \
      Pr   Ub    right_rotate(G)  -->     Zr   Gr    <- G becomes RED
     /            + recolor                    \
    Zr                                          Ub

P becomes new subtree root (BLACK). G becomes RED. Tree balanced.
Fix terminates (no further propagation).
```

### 3.6 Right-subtree symmetric cases (Cases 2R and 3R)

```
Case 2R (right-left):                   Case 3R (right-right):

     Gb                                      Gb
    /  \                                    /  \
   Ub   Pr                                 Ub   Pr
   /                                              \
  Zr                                              Zr

right_rotate(P) -> Case 3R              left_rotate(G) + recolor
```

---

## 4. Approach & Algorithm

### rb_fix_insert overall structure

```
while z->parent is RED:
    if z->parent is LEFT child of grandparent:
        uncle = grandparent->right
        if uncle is RED:          [Case 1] recolor, z = grandparent, continue
        else:
            if z is RIGHT child:  [Case 2] left_rotate(parent), z = z->parent
            [Case 3] right_rotate(grandparent), swap colors of parent/grandparent
            break
    else:                         [symmetric: parent is RIGHT child]
        uncle = grandparent->left
        if uncle is RED:          [Case 1R] recolor, z = grandparent, continue
        else:
            if z is LEFT child:   [Case 2R] right_rotate(parent), z = z->parent
            [Case 3R] left_rotate(grandparent), swap colors
            break
root->color = BLACK               [always enforce root is black]
```

---

## 5. Annotated Solution

### C Solution

```c
#include <stdio.h>
#include <stdlib.h>

#define RED   0
#define BLACK 1

struct RBNode {
    int           key;
    struct RBNode *left, *right, *parent;
    int           color;
};

/* -----------------------------------------------------------------
 * Helper: color of a node. NULL nodes are BLACK (invariant 3).
 * ----------------------------------------------------------------- */
static inline int color(struct RBNode *n)
{
    return (n == NULL) ? BLACK : n->color;
}

/* -----------------------------------------------------------------
 * left_rotate(root, x)
 *
 * Pivots x down-left, promoting x->right (call it y) in its place.
 * Preserves BST order: keys in B (y->left) satisfy x->key < B < y->key,
 * which is maintained when B moves to x->right.
 *
 *   Before:        After:
 *       x               y
 *      / \             / \
 *     A   y    -->    x   C
 *        / \         / \
 *       B   C       A   B
 * ----------------------------------------------------------------- */
void left_rotate(struct RBNode **root, struct RBNode *x)
{
    struct RBNode *y = x->right;   /* y is the right child of x */

    /* Step 1: y's left subtree (B) becomes x's right subtree */
    x->right = y->left;
    if (y->left != NULL)
        y->left->parent = x;       /* update B's parent pointer */

    /* Step 2: link y into x's former position */
    y->parent = x->parent;
    if (x->parent == NULL) {
        *root = y;                 /* x was root; y is new root */
    } else if (x == x->parent->left) {
        x->parent->left  = y;     /* x was a left child */
    } else {
        x->parent->right = y;     /* x was a right child */
    }

    /* Step 3: x becomes y's left child */
    y->left   = x;
    x->parent = y;
}

/* -----------------------------------------------------------------
 * right_rotate(root, y): symmetric mirror of left_rotate.
 *
 *   Before:        After:
 *       y               x
 *      / \             / \
 *     x   C    -->    A   y
 *    / \                 / \
 *   A   B               B   C
 * ----------------------------------------------------------------- */
void right_rotate(struct RBNode **root, struct RBNode *y)
{
    struct RBNode *x = y->left;    /* x is the left child of y */

    /* Step 1: x's right subtree (B) becomes y's left subtree */
    y->left = x->right;
    if (x->right != NULL)
        x->right->parent = y;

    /* Step 2: link x into y's former position */
    x->parent = y->parent;
    if (y->parent == NULL) {
        *root = x;
    } else if (y == y->parent->right) {
        y->parent->right = x;
    } else {
        y->parent->left  = x;
    }

    /* Step 3: y becomes x's right child */
    x->right  = y;
    y->parent = x;
}

/* -----------------------------------------------------------------
 * rb_fix_insert(root, z)
 *
 * Restores red-black properties after inserting z (initially RED).
 * Iterates upward through at most O(log n) recoloring steps (Case 1),
 * then terminates with at most 2 rotations (Cases 2 + 3 or 2R + 3R).
 *
 * Loop invariant: z is RED and z->parent is RED (double-red violation).
 * ----------------------------------------------------------------- */
void rb_fix_insert(struct RBNode **root, struct RBNode *z)
{
    struct RBNode *uncle;

    /* Loop while there is a double-red violation */
    while (z->parent != NULL && z->parent->color == RED) {

        struct RBNode *parent = z->parent;
        struct RBNode *grandp = parent->parent;   /* cannot be NULL:
                                                     root is always BLACK,
                                                     so a RED parent always
                                                     has a BLACK grandparent */

        if (parent == grandp->left) {
            /* ---- Parent is grandparent's LEFT child ---- */
            uncle = grandp->right;

            if (color(uncle) == RED) {
                /* Case 1: uncle is RED.
                 * Recolor: parent BLACK, uncle BLACK, grandparent RED.
                 * Move z up to grandparent and repeat. */
                parent->color = BLACK;
                uncle->color  = BLACK;
                grandp->color = RED;
                z = grandp;           /* rise: fix the double-red at grandp */

            } else {
                /* Uncle is BLACK: Cases 2 and 3. */

                if (z == parent->right) {
                    /* Case 2: z is the INNER (right) child — zig-zag.
                     * Left-rotate parent to convert to zig-zig (Case 3).
                     * After rotation, z and parent have swapped roles. */
                    z = parent;
                    left_rotate(root, z);   /* z now points to old parent */
                    parent = z->parent;     /* update parent after rotation */
                    grandp = parent->parent;
                }

                /* Case 3: z is the OUTER (left) child — zig-zig.
                 * Right-rotate grandparent; swap colors of parent and grandp.
                 * Parent takes grandp's position and becomes BLACK.
                 * Grandp becomes RED. Double-red is resolved. Loop exits. */
                parent->color = BLACK;
                grandp->color = RED;
                right_rotate(root, grandp);
                /* After this rotation, parent is the subtree root.
                 * The double-red violation is gone: parent is BLACK. */
            }

        } else {
            /* ---- Parent is grandparent's RIGHT child (symmetric) ---- */
            uncle = grandp->left;

            if (color(uncle) == RED) {
                /* Case 1R: symmetric recolor */
                parent->color = BLACK;
                uncle->color  = BLACK;
                grandp->color = RED;
                z = grandp;

            } else {
                if (z == parent->left) {
                    /* Case 2R: z is inner (left) child — zig-zag.
                     * Right-rotate parent. */
                    z = parent;
                    right_rotate(root, z);
                    parent = z->parent;
                    grandp = parent->parent;
                }

                /* Case 3R: z is outer (right) child — zig-zig.
                 * Left-rotate grandparent; swap colors. */
                parent->color = BLACK;
                grandp->color = RED;
                left_rotate(root, grandp);
            }
        }
    }

    /* Invariant 2: root is always BLACK.
     * Case 1 may propagate RED up to the root; force it BLACK. */
    (*root)->color = BLACK;
}

/* -----------------------------------------------------------------
 * rb_new_node - allocate and initialize a red node.
 * ----------------------------------------------------------------- */
static struct RBNode *rb_new_node(int key)
{
    struct RBNode *n = malloc(sizeof(*n));
    if (!n) return NULL;
    n->key    = key;
    n->color  = RED;       /* new nodes are always inserted as RED */
    n->left   = NULL;
    n->right  = NULL;
    n->parent = NULL;
    return n;
}

/* -----------------------------------------------------------------
 * rb_insert(root, key)
 *
 * Standard BST insertion followed by rb_fix_insert to restore
 * red-black properties.
 * ----------------------------------------------------------------- */
void rb_insert(struct RBNode **root, int key)
{
    struct RBNode *z = rb_new_node(key);
    struct RBNode *y = NULL;   /* will become z's parent */
    struct RBNode *x = *root;  /* walk pointer */

    /* Phase 1: standard BST insertion (find insertion point) */
    while (x != NULL) {
        y = x;
        if (z->key < x->key)
            x = x->left;
        else
            x = x->right;
    }

    /* Phase 2: link z into the tree */
    z->parent = y;
    if (y == NULL) {
        *root = z;             /* tree was empty */
    } else if (z->key < y->key) {
        y->left  = z;
    } else {
        y->right = z;
    }

    /* Phase 3: fix red-black properties */
    rb_fix_insert(root, z);
}

/* -----------------------------------------------------------------
 * Utility: inorder print (for verification)
 * ----------------------------------------------------------------- */
void inorder(struct RBNode *n)
{
    if (!n) return;
    inorder(n->left);
    printf("%d(%c) ", n->key, n->color == RED ? 'R' : 'B');
    inorder(n->right);
}
```

### Python Solution

```python
RED   = 0
BLACK = 1


class RBNode:
    """
    Red-black tree node.

    color : RED (0) or BLACK (1).
    In Linux lib/rbtree.c, the color bit is packed into the
    low bit of the parent pointer (since malloc alignment
    guarantees at least 4-byte alignment, so bit 0 is always 0).
    We use a separate field here for clarity.
    """
    def __init__(self, key: int):
        self.key    = key
        self.color  = RED       # new nodes are always RED
        self.left   = None
        self.right  = None
        self.parent = None

    def __repr__(self):
        c = 'R' if self.color == RED else 'B'
        return f"{self.key}{c}"


def _color(node) -> int:
    """NULL nodes are considered BLACK (invariant 3)."""
    return BLACK if node is None else node.color


def left_rotate(root_holder: list, x: RBNode):
    """
    Rotate x down-left, promoting x.right (y) into x's place.
    root_holder is a one-element list [root] so we can update root.

    Time: O(1) — only pointer updates, no traversal.
    """
    y = x.right

    # y's left subtree becomes x's right subtree
    x.right = y.left
    if y.left is not None:
        y.left.parent = x

    # y takes x's place in the tree
    y.parent = x.parent
    if x.parent is None:
        root_holder[0] = y          # x was root
    elif x is x.parent.left:
        x.parent.left  = y
    else:
        x.parent.right = y

    # x becomes y's left child
    y.left    = x
    x.parent  = y


def right_rotate(root_holder: list, y: RBNode):
    """
    Rotate y down-right, promoting y.left (x) into y's place.
    Symmetric to left_rotate.
    """
    x = y.left

    y.left = x.right
    if x.right is not None:
        x.right.parent = y

    x.parent = y.parent
    if y.parent is None:
        root_holder[0] = x
    elif y is y.parent.right:
        y.parent.right = x
    else:
        y.parent.left  = x

    x.right   = y
    y.parent  = x


def rb_fix_insert(root_holder: list, z: RBNode):
    """
    Restore red-black invariants after inserting z as a RED node.

    Iterates upward recoloring (Case 1) until a Case 2/3 rotation
    terminates the loop, or z reaches the root.

    At most 2 rotations total; at most O(log n) recolorings.
    """
    while z.parent is not None and z.parent.color == RED:
        parent = z.parent
        grandp = parent.parent   # exists: parent is RED, root is BLACK

        if parent is grandp.left:
            uncle = grandp.right

            if _color(uncle) == RED:
                # Case 1: uncle RED -> recolor and rise
                parent.color = BLACK
                uncle.color  = BLACK
                grandp.color = RED
                z = grandp          # continue loop from grandparent

            else:
                if z is parent.right:
                    # Case 2: zig-zag -> convert to zig-zig via rotation
                    z = parent
                    left_rotate(root_holder, z)
                    parent = z.parent
                    grandp = parent.parent

                # Case 3: zig-zig -> rotate grandparent + recolor
                parent.color = BLACK
                grandp.color = RED
                right_rotate(root_holder, grandp)

        else:  # parent is grandp.right (symmetric)
            uncle = grandp.left

            if _color(uncle) == RED:
                # Case 1R
                parent.color = BLACK
                uncle.color  = BLACK
                grandp.color = RED
                z = grandp

            else:
                if z is parent.left:
                    # Case 2R
                    z = parent
                    right_rotate(root_holder, z)
                    parent = z.parent
                    grandp = parent.parent

                # Case 3R
                parent.color = BLACK
                grandp.color = RED
                left_rotate(root_holder, grandp)

    # Root must always be BLACK (invariant 2)
    root_holder[0].color = BLACK


def rb_insert(root_holder: list, key: int):
    """
    Insert key into the red-black tree.
    root_holder = [root_node] or [None] for empty tree.
    """
    z = RBNode(key)
    y = None
    x = root_holder[0]

    # Phase 1: BST insert — find the correct leaf position
    while x is not None:
        y = x
        if z.key < x.key:
            x = x.left
        else:
            x = x.right

    # Phase 2: link z
    z.parent = y
    if y is None:
        root_holder[0] = z        # empty tree
    elif z.key < y.key:
        y.left  = z
    else:
        y.right = z

    # Phase 3: fix red-black invariants
    rb_fix_insert(root_holder, z)


def inorder(node, result=None):
    """Return sorted list of (key, color_char) tuples."""
    if result is None:
        result = []
    if node is None:
        return result
    inorder(node.left,  result)
    result.append((node.key, 'R' if node.color == RED else 'B'))
    inorder(node.right, result)
    return result


def verify_rbt(root) -> bool:
    """
    Verify all 5 red-black invariants.
    Returns True if the tree is a valid RBT.
    """
    def check(node):
        # Returns black-height of subtree rooted at node, or -1 on violation.
        if node is None:
            return 1   # NULL leaf counts as 1 black node

        # Invariant 4: RED node must have BLACK children
        if node.color == RED:
            if _color(node.left) == RED or _color(node.right) == RED:
                return -1

        lh = check(node.left)
        rh = check(node.right)
        if lh == -1 or rh == -1:
            return -1

        # Invariant 5: equal black-heights
        if lh != rh:
            return -1

        return lh + (1 if node.color == BLACK else 0)

    if root is None:
        return True
    if root.color != BLACK:   # invariant 2
        return False
    return check(root) != -1


if __name__ == "__main__":
    keys = [10, 20, 30, 15, 25, 5]
    root_holder = [None]
    for k in keys:
        rb_insert(root_holder, k)
        print(f"After inserting {k:2d}: {inorder(root_holder[0])}"
              f"  valid={verify_rbt(root_holder[0])}")
```

---

## 6. Dry Run

Inserting keys `[10, 20, 30, 15, 25, 5]` step by step.

### Insert 10

```
BST insert: root = 10 (RED).
rb_fix_insert: z=10, parent=NULL -> loop exits immediately.
Root forced BLACK.

Tree:
    10B
```

### Insert 20

```
BST insert: 20 > 10, so 10->right = 20 (RED).
rb_fix_insert: z=20, parent=10B. Parent is BLACK -> loop exits.

Tree:
    10B
      \
      20R
```

### Insert 30

```
BST insert: 30 > 10 > 20, so 20->right = 30 (RED).
rb_fix_insert: z=30R, parent=20R  -> double-red violation!

  grandp = 10B, parent = 20R (right child of grandp), uncle = 10->left = NULL (BLACK).
  uncle is BLACK, z=30 is right child of parent=20 -> Case 3R (zig-zig right).

Case 3R:
  parent (20) -> BLACK, grandp (10) -> RED, left_rotate(root, grandp=10).

  Before rotate:          After left_rotate(10):
      10B                       20B
        \                      /  \
        20R                  10R   30R
          \
          30R

Root = 20. Forced BLACK (already BLACK).

Tree:
      20B
     /  \
   10R  30R
```

### Insert 15

```
BST insert: 15 > 10, 15 < 20, so 10->right = 15 (RED).
rb_fix_insert: z=15R, parent=10R -> double-red!

  grandp=20B, parent=10R (left child of grandp), uncle=grandp->right=30R.
  Uncle is RED -> Case 1.

Case 1:
  parent(10) -> BLACK, uncle(30) -> BLACK, grandp(20) -> RED.
  z = grandp = 20.

  Loop check: z=20R, parent=NULL -> loop exits (20 is root).
  Root forced BLACK: 20 -> BLACK.

Tree:
      20B
     /  \
   10B  30B
     \
     15R
```

### Insert 25

```
BST insert: 25 > 20, 25 < 30, so 30->left = 25 (RED).
rb_fix_insert: z=25R, parent=30B. Parent is BLACK -> loop exits immediately.

Tree:
      20B
     /  \
   10B  30B
     \   /
    15R 25R
```

### Insert 5

```
BST insert: 5 < 20, 5 < 10, so 10->left = 5 (RED).
rb_fix_insert: z=5R, parent=10B. Parent is BLACK -> loop exits.

Final tree:
        20B
       /   \
     10B   30B
    /   \   /
   5R  15R 25R

Inorder: 5R 10B 15R 20B 25R 30B
All invariants satisfied:
  - Root 20 is BLACK. [inv 2]
  - No two consecutive RED nodes. [inv 4]
  - Black-height of every path = 2. [inv 5]
    Paths: 20->10->5->NULL: B+B+NULL=2, 20->10->15->NULL: B+B+NULL=2,
           20->30->25->NULL: B+B+NULL=2, 20->30->NULL: B+B=2. All equal.
```

### Step-by-step trace table for [10, 20, 30, 15, 25, 5]

| Step | Insert | BST parent | Parent color | Uncle color | Case      | Rotations | Recolors | Tree height |
|------|--------|------------|--------------|-------------|-----------|-----------|----------|-------------|
| 1    | 10     | NULL (root)| —            | —           | (root)    | 0         | 1 (B)    | 1           |
| 2    | 20     | 10B        | BLACK        | —           | none      | 0         | 0        | 2           |
| 3    | 30     | 20R        | RED          | NULL=BLACK  | Case 3R   | 1 (left)  | 2        | 2           |
| 4    | 15     | 10R        | RED          | 30R         | Case 1    | 0         | 3 (rise) | 3           |
| 5    | 25     | 30B        | BLACK        | —           | none      | 0         | 0        | 3           |
| 6    | 5      | 10B        | BLACK        | —           | none      | 0         | 0        | 3           |

Total work for 6 insertions: 1 rotation, 6 recolorings.

### Mini-Example: ascending insert [1, 2, 3, 4, 5]

```
Insert 1:    [1B]
Insert 2:    [1B]──R──[2R]      (parent BLACK; no fix)
Insert 3:    Case 3R left-rotate at 1:
                 [2B]
                 /  \
              [1R]  [3R]
Insert 4:    BST insert: 4 right child of 3.
             3 is RED, uncle 1 is RED → Case 1 recolor:
                 [2R]            then root forced BLACK:
                 /  \
              [1B]  [3B]                   [2B]
                      \                   /    \
                     [4R]              [1B]   [3B]
                                                \
                                               [4R]

Insert 5:    BST insert: 5 right child of 4.
             4 is RED, uncle of 5 (3.left = NULL) is BLACK → Case 3R
             at grandparent 3, left-rotate 3, recolor:
                 [2B]
                /    \
              [1B]   [4B]
                     /  \
                   [3R] [5R]

Final tree perfectly balanced; 5 ascending inserts → height 3.
A plain BST would have produced a chain of height 5.
```

### Edge cases

#### Insertion into empty tree

```
rb_insert(root_holder=[None], key=42):
   z = new RBNode(42, color=RED, parent=None)
   x = None  → loop skips
   y = None  → root_holder[0] = z  (z is now root, still RED)
   rb_fix_insert(root_holder, z):
     while z.parent is not None and ...   ← loop body never executes
                                             (z.parent is None)
   root_holder[0].color = BLACK            ← invariant 2 enforced
Result: a single BLACK node at the root. Black-height = 1.
```

#### Deletion (5 cases on a sibling-color basis)

```
rb_delete(root, z):
   1. BST-delete: find replacement y (in-order successor if z has 2 kids).
   2. Splice y out; let x take y's position.
   3. If y was BLACK, x carries an "extra black" → rb_delete_fixup(x).

rb_delete_fixup distinguishes 4 cases on the color of x's sibling w
(symmetric for left/right):

  Case 1: w is RED          → recolor + rotate to make sibling BLACK
                               (transforms to one of cases 2,3,4)
  Case 2: w BLACK, both     → recolor sibling RED, push the
          children BLACK      "extra black" up to x's parent
  Case 3: w BLACK, near     → rotate sibling to convert into Case 4
          child RED, far
          child BLACK
  Case 4: w BLACK, far      → rotate parent + recolor; done

  Maximum: 3 rotations per delete (vs 2 per insert).
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ Insertion fixes *one* property at a time            │
   │ (double-red), with a bounded constant of 2          │
   │ rotations; the recolor "rise" can travel O(log n)   │
   │ levels, but each rise is just three pointer-color   │
   │ writes — far cheaper than an AVL rebalance.         │
   └─────────────────────────────────────────────────────┘

---

## 7. Complexity Analysis

| Operation | Time | Space | Notes |
|---|---|---|---|
| `left_rotate` / `right_rotate` | O(1) | O(1) | 6 pointer updates; no traversal |
| `rb_fix_insert` (recolorings) | O(log n) | O(1) | Case 1 rises O(log n) times |
| `rb_fix_insert` (rotations) | O(1) amortized | O(1) | At most 2 rotations total |
| `rb_insert` total | O(log n) | O(1) | BST descent + fix |
| `rb_search` | O(log n) | O(1) | Standard BST search |
| `rb_delete` | O(log n) | O(1) | At most 3 rotations |
| Tree height | -- | -- | <= 2 * log2(n+1) |
| Memory per node | -- | O(1) | 4 pointers + 1 int = 40 bytes on 64-bit |

**Comparison after inserting 6 keys:**

```
Keys inserted in sorted order [5, 10, 15, 20, 25, 30]:
  Plain BST: linked list, height = 6, search = O(6) = O(n).
  RBT:       height <= 2*log2(7) = 5.6, height in practice = 4.
```

---

## 8. Follow-up / Optimization

### Comparison/tradeoff table: rbtree vs AVL vs B-tree

```
┌───────────────────┬───────────────┬──────────────┬─────────────────┐
│ Property          │ Red-Black     │ AVL          │ B-tree (order m)│
├───────────────────┼───────────────┼──────────────┼─────────────────┤
│ Worst-case height │ 2*log2(n+1)   │ 1.44*log2(n) │ log_⌈m/2⌉(n)    │
│ Insert rotations  │ ≤ 2           │ O(log n)     │ split chain     │
│ Delete rotations  │ ≤ 3           │ O(log n)     │ merge chain     │
│ Search comparisons│ ~2 log n      │ ~1.44 log n  │ log_⌈m/2⌉(n)*m  │
│ Cache locality    │ Poor (1 key/  │ Poor         │ Excellent (m    │
│                   │ node)         │              │ keys/node)      │
│ Best for          │ Frequent      │ Read-heavy   │ Disk / SSD I/O, │
│                   │ insert/delete │ (DB indices  │ very large sets │
│                   │ (kernel       │ in memory)   │ (filesystems,   │
│                   │ scheduler,    │              │ DB B+trees)     │
│                   │ VMA, timers)  │              │                 │
│ Color/balance bit │ 1 bit         │ 2 bits (bal  │ Implicit (split │
│                   │               │ factor -1..1)│ when overfull)  │
│ Linux usage       │ rbtree (CFS,  │ Not in       │ XFS B+trees,    │
│                   │ VMA, EPOLL)   │ kernel       │ ext4 htree      │
└───────────────────┴───────────────┴──────────────┴─────────────────┘

Why kernel chose RBT over AVL:
   - Kernel paths often re-balance on every enqueue/dequeue
     (CFS scheduler does this on every wakeup).
   - RBT's bounded ≤2 rotations per insert keeps the worst-case
     scheduling latency tight.
   - AVL's O(log n) rotations could spike under burst inserts.
```

### Linux kernel RBT: color packed into parent pointer

```c
/* linux/include/linux/rbtree.h */
struct rb_node {
    unsigned long  __rb_parent_color;   /* parent ptr + color in bit 0 */
    struct rb_node *rb_right;
    struct rb_node *rb_left;
};

#define rb_parent(r)   ((struct rb_node *)((r)->__rb_parent_color & ~3))
#define rb_color(r)    ((r)->__rb_parent_color & 1)
#define rb_is_red(r)   (!rb_color(r))
#define rb_is_black(r) (rb_color(r))
```

This saves 8 bytes per node (one pointer-sized word) by packing the 1-bit color into the always-zero low bit of the parent pointer. For a kernel with millions of RBT nodes (VMA tree, timer tree, CFS scheduler), this can save tens of megabytes.

### Augmented RBT: interval trees

Linux uses an augmented RBT for VMA overlap detection (`mm/interval_tree.c`):

```c
struct interval_tree_node {
    struct rb_node  rb;     /* embedded RBT node */
    unsigned long   start, last;
    unsigned long   __subtree_last;   /* max 'last' in this subtree */
};
```

Each node stores `__subtree_last` = the maximum `last` value in its subtree. This allows O(log n) overlap queries: "find any interval overlapping [lo, hi]" by pruning subtrees where `subtree_last < lo`.

### CFS scheduler usage

The Linux Completely Fair Scheduler (`kernel/sched/fair.c`) uses an RBT keyed by `vruntime` (virtual runtime in nanoseconds). The leftmost node (minimum `vruntime`) is the next task to run. Linux caches this leftmost pointer in `cfs_rq->rb_leftmost` to make `O(1)` task selection (no need to walk the tree; only updated on insert/delete).

---

## 9. Connection to Production Code

**Linux `lib/rbtree.c` — `rb_insert_color()`:**

The production function implements exactly the three cases described here. The key difference from our version is that `rb_insert_color()` does not allocate nodes — it operates on embedded `struct rb_node` fields within larger structures (e.g., `struct vm_area_struct` embeds `struct rb_node vm_rb`). This is the intrusive container pattern pervasive in the Linux kernel.

**CFS scheduler `kernel/sched/fair.c`:**

```c
/* Simplified CFS enqueue */
static void __enqueue_entity(struct cfs_rq *cfs_rq, struct sched_entity *se)
{
    struct rb_node **link = &cfs_rq->tasks_timeline.rb_node;
    struct rb_node  *parent = NULL;
    /* ... BST descent by se->vruntime ... */
    rb_link_node(&se->run_node, parent, link);
    rb_insert_color(&se->run_node, &cfs_rq->tasks_timeline);
}
```

`rb_insert_color` is our `rb_fix_insert`. `rb_link_node` is our BST insertion phase. The CFS tree is rebalanced on every task wakeup and context switch — demonstrating that the O(log n) / O(1)-rotation guarantee is critical for scheduling latency.

**VMA management `mm/mmap.c`:**

Each `vm_area_struct` is a node in a per-process RBT sorted by `vm_start` (start address). `find_vma(mm, addr)` does an RBT lookup in O(log n) to find the VMA containing an address — used on every page fault. With thousands of VMAs in a complex process, the O(n) cost of a sorted linked list would make page faults prohibitively expensive.
