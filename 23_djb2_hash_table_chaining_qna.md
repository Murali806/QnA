# Q23 — Hash Table with Separate Chaining (DJB2 Hash)

**Difficulty:** Medium
**Source:** `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` — `Hash()`, `find_node()`, `add_hash_node()`
**Topic:** Hash tables, hash functions, collision resolution via chaining, load factor, resize

---

## 1. Problem Statement

Design and implement a hash table with **separate chaining** for collision resolution, using the **DJB2** hash function.

### API

```
hash_table_init(table, num_buckets)          → initialize an empty table
hash_table_insert(table, key, value)         → insert or update (key, value)
hash_table_find(table, key) → value or NULL  → O(1) average lookup
hash_table_delete(table, key)                → remove entry by key
```

### Constraints

- Keys are null-terminated C strings.
- Values are opaque pointers (`void *`).
- Initial number of buckets is a power of two (e.g., 16 or 64).
- Collision resolution: **separate chaining** (each bucket is a linked list).
- Hash function: **DJB2** (see below).
- Duplicate insert on the same key must **update** the existing value (upsert semantics).
- Support **resize** (rehash) when load factor exceeds a threshold (e.g., 0.75).

---

## 2. Understanding the Problem

### Big-Picture Flow

```
┌───────────────────────────────────────────────────────────┐
│           HASH TABLE (DJB2 + CHAINING) FLOW               │
├───────────────────────────────────────────────────────────┤
│                                                           │
│   key (string) ─▶┌────────────────┐                       │
│                  │ DJB2 hash loop │                       │
│                  │ h = h*33 + c   │                       │
│                  └───────┬────────┘                       │
│                          ▼                                │
│                  ┌────────────────┐                       │
│                  │ idx = h & mask │                       │
│                  └───────┬────────┘                       │
│                          ▼                                │
│   bucket[idx] ─▶ [k1,v1] ─▶ [k2,v2] ─▶ ... ─▶ null        │
│                          │       walk chain               │
│                          ▼                                │
│   strcmp match? ──yes──▶ return / update value            │
│        │ no                                               │
│        ▼                                                  │
│   prepend new node (insert)        load > 0.75 ─▶ resize  │
└───────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Hash table = (cheap index from key) + (chain walk   │
│ for resolution). DJB2's quality keeps chains short  │
│ so the chain walk is the no-op fast path.           │
└─────────────────────────────────────────────────────┘

### What is a Hash Table?

A hash table gives O(1) average-case insert, lookup, and delete by using a **hash function** to map each key to an **array index** (bucket). When two keys map to the same bucket, a **collision** occurs and must be handled.

### Separate Chaining

Each bucket holds the **head of a linked list**. Colliding entries are chained together in that list.

```
Conceptual view (4 buckets):

bucket[0]:  →  NULL
bucket[1]:  →  [key="abc", val=42]  →  [key="xyz", val=99]  →  NULL
bucket[2]:  →  [key="def", val=7]   →  NULL
bucket[3]:  →  NULL
```

### DJB2 Hash Function

Invented by Daniel J. Bernstein. Begins with a magic seed (5381) and for each character applies:

```
hash = hash * 33 + c
```

which is expressed efficiently as `(hash << 5) + hash + c` (shift-and-add instead of multiply). The combination of the prime-like multiplier 33 and the initial seed produces an excellent avalanche effect: a single bit change in the input propagates through many output bits.

### Production Use-Case

In the Qualcomm ADSP boot loader, `DTBExtnLib` loads a Device Tree Binary (DTB). A DTB describes hardware: buses, peripherals, clocks, IRQs. Node paths like `"/soc/i2c@1000/sensor@20"` must be resolved **quickly** during boot. A hash table mapping path strings → tree node pointers enables O(1) lookup instead of O(n) linear scan.

---

## 3. Visual Walkthrough

### A) DJB2 Step-by-Step for `"abc"`

```
Initial: hash = 5381  (0x1505)

c = 'a' = 97
  hash = (5381 << 5) + 5381 + 97
       = 172192       + 5381 + 97
       =  177670

c = 'b' = 98
  hash = (177670 << 5) + 177670 + 98
       = 5685440        + 177670 + 98
       = 5863208

c = 'c' = 99
  hash = (5863208 << 5) + 5863208 + 99
       = 187622656       + 5863208 + 99
       = 193485963

Final hash("abc") = 193485963
bucket index      = 193485963 % num_buckets
For num_buckets=4: 193485963 % 4 = 3
```

### B) Hash Table with 4 Buckets — Steady State

```
   index
   ┌───┐
 0 │   │ → NULL
   ├───┤
 1 │   │ → [key="abc", val=42] → [key="xyz", val=99] → NULL
   ├───┤
 2 │   │ → [key="def", val=7]  → NULL
   ├───┤
 3 │   │ → NULL
   └───┘
```

### C) Collision Resolution — Prepend to Head

When `"ghi"` hashes to bucket 1, it is **prepended** to the head of that chain (O(1) insert):

```
Before inserting "ghi":
bucket[1] → [abc,42] → [xyz,99] → NULL

After inserting "ghi":
bucket[1] → [ghi,5] → [abc,42] → [xyz,99] → NULL
             ↑ new head
```

### D) Trace: Insert "abc", "def", "ghi", "jkl", "abc" (duplicate) into 4 Buckets

Assume these bucket assignments for illustration:

```
"abc" → bucket 3
"def" → bucket 2
"ghi" → bucket 3  (collision with "abc")
"jkl" → bucket 0
"abc" → bucket 3  (duplicate: UPDATE, not insert new node)
```

```
Step 1 — insert("abc", 42):
  bucket[3] → [abc, 42] → NULL

Step 2 — insert("def", 7):
  bucket[2] → [def, 7] → NULL

Step 3 — insert("ghi", 5):
  Collision on bucket 3 — prepend:
  bucket[3] → [ghi, 5] → [abc, 42] → NULL

Step 4 — insert("jkl", 11):
  bucket[0] → [jkl, 11] → NULL

Step 5 — insert("abc", 99)  ← DUPLICATE KEY:
  Walk chain in bucket[3]:
    [ghi,5]: key != "abc"  → advance
    [abc,42]: key == "abc" → UPDATE value: 42 → 99
  bucket[3] → [ghi, 5] → [abc, 99] → NULL
  (No new node allocated.)
```

Final state:

```
   ┌───┐
 0 │   │ → [jkl, 11] → NULL
   ├───┤
 1 │   │ → NULL
   ├───┤
 2 │   │ → [def, 7]  → NULL
   ├───┤
 3 │   │ → [ghi, 5]  → [abc, 99] → NULL
   └───┘
n = 4 items,  m = 4 buckets,  load factor α = 4/4 = 1.0
```

### E) Load Factor and DJB2 Distribution

```
α = n / m   (n = number of stored items, m = number of buckets)

α < 0.5  → fast, lots of empty buckets (memory wasteful)
α ≈ 0.75 → good balance (standard Java HashMap threshold)
α > 1.0  → chains grow long, O(α) average lookup

Expected chain length = α  (by Poisson argument for uniform hash)
```

**Why DJB2 distributes well:**

- Multiplier 33 = 2^5 + 1 spreads bits efficiently.
- The seed 5381 is chosen so that even single-character strings avoid bucket 0.
- Empirically tested: excellent distribution on short strings (URL paths, device node names).
- For DTB paths like `"/soc/i2c@1000"` the `@addr` suffix ensures sibling nodes differ quickly.

**Production DTB hierarchy** (up to 10 levels):

```
/
└── soc
    └── i2c@1000
        └── sensor@20
            └── interrupt-parent
```

The production code hashes the **full path string** so that nodes at different depths never collide merely due to a shared prefix. With a 64-bucket table and ~50 DTB nodes, α ≈ 0.78, giving average chain length < 1.

### F) Resize: Double Buckets, Rehash All

```
OLD TABLE (4 buckets):
  bucket[0] → [jkl, 11]
  bucket[1] → NULL
  bucket[2] → [def, 7]
  bucket[3] → [ghi, 5] → [abc, 99]

Trigger: α = 4/4 = 1.0  ≥  threshold 0.75  → RESIZE

NEW TABLE (8 buckets):
  Recompute bucket = hash(key) % 8 for every node:

  "jkl" → hash % 8 = (say) 4   →  bucket[4]
  "def" → hash % 8 = (say) 6   →  bucket[6]
  "ghi" → hash % 8 = (say) 3   →  bucket[3]
  "abc" → hash % 8 = (say) 7   →  bucket[7]

NEW TABLE:
  bucket[0] → NULL
  bucket[1] → NULL
  bucket[2] → NULL
  bucket[3] → [ghi, 5]
  bucket[4] → [jkl, 11]
  bucket[5] → NULL
  bucket[6] → [def, 7]
  bucket[7] → [abc, 99]

New α = 4/8 = 0.5  (chains shorter after resize)
```

Old bucket array is freed; table pointer updated to new array.

---

## 4. Approach and Algorithm

### State Evolution: 5 Inserts Across Buckets

Use 4 buckets and assume DJB2(key) % 4 yields the slots in column "h%4".

```
| step | key | h%4 | action          | resulting state                  |
|------|-----|-----|-----------------|----------------------------------|
| 1    | abc | 3   | new -> prepend  | b3: abc->null                    |
| 2    | def | 2   | new -> prepend  | b2: def->null                    |
| 3    | ghi | 3   | new (collide)   | b3: ghi->abc->null               |
| 4    | jkl | 0   | new -> prepend  | b0: jkl->null                    |
| 5    | abc | 3   | dup -> update   | b3: ghi->abc(99)->null           |
```

State diagram of buckets across 5 inserts:

```
After step 1:           After step 2:
  bucket[0] -> null       bucket[0] -> null
  bucket[1] -> null       bucket[1] -> null
  bucket[2] -> null       bucket[2] -> def
  bucket[3] -> abc        bucket[3] -> abc

After step 3:           After step 4:
  bucket[0] -> null       bucket[0] -> jkl
  bucket[1] -> null       bucket[1] -> null
  bucket[2] -> def        bucket[2] -> def
  bucket[3] -> ghi->abc   bucket[3] -> ghi->abc

After step 5 (update):
  bucket[0] -> jkl
  bucket[1] -> null
  bucket[2] -> def
  bucket[3] -> ghi -> abc(value updated 42->99)
```

### Chain Growth & Collision Handling

```
Visualize chain growth in bucket[3] as new colliding keys arrive:

  empty  : bucket[3] -> null
  +abc   : bucket[3] -> [abc,42] -> null
  +ghi   : bucket[3] -> [ghi,5]  -> [abc,42] -> null   (head insert)
  +pqr   : bucket[3] -> [pqr,1]  -> [ghi,5]  -> [abc,42] -> null
  +stu   : bucket[3] -> [stu,9]  -> [pqr,1]  -> [ghi,5] -> [abc,42] -> null

Lookup on a chain of length L: up to L strcmp() calls.
Expected L = alpha = n/m (Poisson model under uniform hash).
```

### Trace Table: Insert Iteration

```
| op           | idx | walk steps                  | mutation             |
|--------------|-----|-----------------------------|----------------------|
| ins(abc,42)  | 3   | head=null                   | b3.head = abc(42)    |
| ins(def,7)   | 2   | head=null                   | b2.head = def(7)     |
| ins(ghi,5)   | 3   | abc -> != ghi, end=null     | prepend ghi(5)       |
| ins(jkl,11)  | 0   | head=null                   | b0.head = jkl(11)    |
| ins(abc,99)  | 3   | ghi != abc; abc == abc      | abc.value = 99       |
```

### Sequence/Timeline: Find Walk

```
find("abc") with bucket[3] = ghi -> abc -> null

  hash(abc) ──▶ idx=3 ──▶ load bucket[3] head = ghi
  cmp(ghi,abc)?  no  ──▶ next = abc
  cmp(abc,abc)?  yes ──▶ return value 99

Time: O(L) where L = chain length at idx.
```

### Mini-Example: Find Followed by Delete

```
State: bucket[1] = [k1,A] -> [k2,B] -> [k3,C] -> null

find(k2): idx=1; ghi-walk: k1 != k2 -> k2 == k2 -> return B.

delete(k2):
  prev=null, cur=k1; k1 != k2  -> prev=k1, cur=k2
  k2 == k2 -> prev.next = cur.next (k3)
  free(k2 node)

After: bucket[1] = [k1,A] -> [k3,C] -> null
```

### Edge Case: Load Factor Exceeds Threshold -> Resize

```
Pre-resize:
  m=4 buckets, n=4 entries, alpha = 4/4 = 1.0  >  0.75
  bucket[0]=jkl  bucket[2]=def  bucket[3]=ghi -> abc

Trigger inside insert():
  if (alpha > 0.75) resize(2*m)

Resize(8):
  allocate new array of 8 nulls
  for each bucket b in [0..3]:
    for each node n in chain b:
      idx_new = djb2(n.key) % 8
      n.next = new[idx_new]
      new[idx_new] = n           (re-link, no malloc)
  free(old array)

Post-resize:
  m=8, alpha = 4/8 = 0.5
  Chains are at most 1 long for our 4 keys.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Resize cost (O(n)) amortizes to O(1) per insert     │
│ via geometric doubling — same argument as a vector  │
│ growing capacity 1->2->4->8->...                    │
└─────────────────────────────────────────────────────┘

### Comparison Table: Hash Functions

```
| Hash       | Speed  | Quality   | Hardware  | Use Case             |
|------------|--------|-----------|-----------|----------------------|
| DJB2       | fast   | good      | none      | strings, simple code |
| FNV-1a     | fast   | good      | none      | logs, tokenization   |
| MurmurHash3| medium | excellent | none      | general-purpose      |
| xxHash     | fast   | excellent | optional  | bulk hashing         |
| CRC32C     | fast   | medium    | SSE4.2    | checksums            |
```

Tradeoffs:
- DJB2: tiny code, hashable everywhere; weaker on adversarial keys
- FNV-1a: similar code size, slightly better avalanche (Q43 covers it)
- MurmurHash3: best non-crypto distribution; small extra code (Q44)
- DJB2 is the right choice in safety-critical boot code (DTBExtnLib)
  where key set is friendly and code size matters

## 4. Approach and Algorithm (continued)

### Data Structures

```
HashNode:  key (string), value (void*), next (HashNode*)
HashTable: buckets (array of HashNode* heads), num_buckets, num_items
```

### Algorithms

**Hash (DJB2):**
```
hash = 5381
for each char c in key:
    hash = (hash << 5) + hash + c
return hash % num_buckets
```

**Insert:**
```
idx = hash(key)
walk chain at buckets[idx]:
  if found node with same key → update value, return
if not found → allocate new node, prepend to buckets[idx]
num_items++
if load_factor > 0.75 → resize(2 * num_buckets)
```

**Find:**
```
idx = hash(key)
walk chain at buckets[idx]:
  if node.key == key → return node.value
return NULL
```

**Delete:**
```
idx = hash(key)
walk chain keeping prev pointer:
  if node.key == key:
    if prev → prev.next = node.next
    else     → buckets[idx] = node.next
    free node; num_items--; return
```

**Resize:**
```
old_buckets = buckets
old_num     = num_buckets
new table with 2*old_num buckets
for each bucket in old_buckets:
  for each node in chain:
    rehash into new table (insert node, do not allocate new nodes)
free old_buckets array
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>

/* ---- Node and Table types ---- */

typedef struct HashNode {
    char        *key;         /* heap-allocated copy of key string */
    void        *value;       /* opaque value */
    struct HashNode *next;    /* next node in chain (NULL = end) */
} HashNode;

typedef struct {
    HashNode   **buckets;     /* array of chain heads, length = num_buckets */
    size_t       num_buckets;
    size_t       num_items;
} HashTable;

#define LOAD_THRESHOLD 0.75

/* ---- DJB2 hash function ---- */

static size_t djb2(const char *str, size_t num_buckets) {
    uint64_t hash = 5381;          /* magic seed */
    int c;
    while ((c = (unsigned char)*str++)) {
        hash = ((hash << 5) + hash) + c;  /* hash * 33 + c */
    }
    return (size_t)(hash % (uint64_t)num_buckets);
}

/* ---- Initialize ---- */

int hash_table_init(HashTable *t, size_t num_buckets) {
    t->buckets = calloc(num_buckets, sizeof(HashNode *));
    if (!t->buckets) return -1;    /* allocation failure */
    t->num_buckets = num_buckets;
    t->num_items   = 0;
    return 0;
}

/* ---- Resize (internal) ---- */

static int hash_table_resize(HashTable *t, size_t new_size) {
    HashNode **new_buckets = calloc(new_size, sizeof(HashNode *));
    if (!new_buckets) return -1;

    /* Rehash every existing node into new array */
    for (size_t i = 0; i < t->num_buckets; i++) {
        HashNode *node = t->buckets[i];
        while (node) {
            HashNode *next = node->next;  /* save next before relinking */
            /* Compute new bucket index */
            size_t idx = djb2(node->key, new_size);
            /* Prepend into new chain */
            node->next = new_buckets[idx];
            new_buckets[idx] = node;
            node = next;
        }
    }
    free(t->buckets);            /* release old bucket array */
    t->buckets     = new_buckets;
    t->num_buckets = new_size;
    return 0;
}

/* ---- Insert / Update ---- */

int hash_table_insert(HashTable *t, const char *key, void *value) {
    size_t idx = djb2(key, t->num_buckets);

    /* Walk chain: if key exists, update in place */
    for (HashNode *n = t->buckets[idx]; n; n = n->next) {
        if (strcmp(n->key, key) == 0) {
            n->value = value;    /* upsert: update existing */
            return 0;
        }
    }

    /* Key not found: allocate a new node */
    HashNode *node = malloc(sizeof(HashNode));
    if (!node) return -1;
    node->key   = strdup(key);   /* own a copy of the key string */
    node->value = value;
    node->next  = t->buckets[idx];  /* prepend to chain head */
    t->buckets[idx] = node;
    t->num_items++;

    /* Resize when load factor exceeds threshold */
    double load = (double)t->num_items / (double)t->num_buckets;
    if (load > LOAD_THRESHOLD) {
        hash_table_resize(t, t->num_buckets * 2);
    }
    return 0;
}

/* ---- Find ---- */

void *hash_table_find(HashTable *t, const char *key) {
    size_t idx = djb2(key, t->num_buckets);
    for (HashNode *n = t->buckets[idx]; n; n = n->next) {
        if (strcmp(n->key, key) == 0) return n->value;  /* found */
    }
    return NULL;  /* not present */
}

/* ---- Delete ---- */

int hash_table_delete(HashTable *t, const char *key) {
    size_t idx = djb2(key, t->num_buckets);
    HashNode *prev = NULL;
    HashNode *node = t->buckets[idx];

    while (node) {
        if (strcmp(node->key, key) == 0) {
            /* Unlink: update predecessor or bucket head */
            if (prev) prev->next       = node->next;
            else      t->buckets[idx]  = node->next;
            free(node->key);   /* release key copy */
            free(node);        /* release node */
            t->num_items--;
            return 0;
        }
        prev = node;
        node = node->next;
    }
    return -1;  /* key not found */
}

/* ---- Destroy ---- */

void hash_table_destroy(HashTable *t) {
    for (size_t i = 0; i < t->num_buckets; i++) {
        HashNode *node = t->buckets[i];
        while (node) {
            HashNode *next = node->next;
            free(node->key);
            free(node);
            node = next;
        }
    }
    free(t->buckets);
    t->buckets     = NULL;
    t->num_buckets = 0;
    t->num_items   = 0;
}

/* ---- Demo ---- */

int main(void) {
    HashTable t;
    hash_table_init(&t, 4);

    int v1=42, v2=7, v3=5, v4=11, v5=99;
    hash_table_insert(&t, "abc", &v1);
    hash_table_insert(&t, "def", &v2);
    hash_table_insert(&t, "ghi", &v3);
    hash_table_insert(&t, "jkl", &v4);
    hash_table_insert(&t, "abc", &v5);  /* duplicate: updates v1→v5 */

    int *found = hash_table_find(&t, "abc");
    printf("abc → %d\n", found ? *found : -1);  /* 99 */

    hash_table_delete(&t, "def");
    printf("def → %s\n", hash_table_find(&t, "def") ? "found" : "not found");

    hash_table_destroy(&t);
    return 0;
}
```

### Python

```python
class HashNode:
    """Single node in a chain."""
    def __init__(self, key: str, value):
        self.key   = key
        self.value = value
        self.next  = None   # next node in the same bucket chain

class HashTable:
    LOAD_THRESHOLD = 0.75

    def __init__(self, num_buckets: int = 16):
        self.num_buckets = num_buckets
        self.buckets     = [None] * num_buckets  # each entry is chain head or None
        self.num_items   = 0

    # ---- DJB2 hash ----
    def _hash(self, key: str) -> int:
        h = 5381                          # magic seed
        for ch in key:
            h = ((h << 5) + h) + ord(ch) # h * 33 + c
            h &= 0xFFFFFFFFFFFFFFFF       # keep to 64 bits (simulate C uint64)
        return h % self.num_buckets

    # ---- Insert / Update ----
    def insert(self, key: str, value) -> None:
        idx  = self._hash(key)
        node = self.buckets[idx]

        # Walk chain: update if key already present
        while node:
            if node.key == key:
                node.value = value        # upsert: update existing value
                return
            node = node.next

        # Key is new: prepend new node to chain
        new_node      = HashNode(key, value)
        new_node.next = self.buckets[idx] # old head becomes new node's next
        self.buckets[idx] = new_node      # new node becomes bucket head
        self.num_items += 1

        # Resize if load factor too high
        if self.num_items / self.num_buckets > self.LOAD_THRESHOLD:
            self._resize(self.num_buckets * 2)

    # ---- Find ----
    def find(self, key: str):
        idx  = self._hash(key)
        node = self.buckets[idx]
        while node:
            if node.key == key:
                return node.value         # found
            node = node.next
        return None                       # not present

    # ---- Delete ----
    def delete(self, key: str) -> bool:
        idx  = self._hash(key)
        prev = None
        node = self.buckets[idx]
        while node:
            if node.key == key:
                # Unlink the node
                if prev:
                    prev.next = node.next
                else:
                    self.buckets[idx] = node.next  # update bucket head
                self.num_items -= 1
                return True
            prev = node
            node = node.next
        return False                      # key not found

    # ---- Resize ----
    def _resize(self, new_size: int) -> None:
        old_buckets      = self.buckets
        self.buckets     = [None] * new_size  # fresh bucket array
        self.num_buckets = new_size
        self.num_items   = 0                  # will be re-counted

        # Rehash every existing node
        for head in old_buckets:
            node = head
            while node:
                nxt = node.next       # save before relinking
                idx = self._hash(node.key)
                node.next = self.buckets[idx]  # prepend into new chain
                self.buckets[idx] = node
                self.num_items += 1
                node = nxt

    # ---- Debug print ----
    def dump(self) -> None:
        for i, head in enumerate(self.buckets):
            chain = []
            node = head
            while node:
                chain.append(f"[{node.key!r}:{node.value}]")
                node = node.next
            print(f"  bucket[{i}]: " + (" → ".join(chain) if chain else "NULL"))
        print(f"  load = {self.num_items}/{self.num_buckets} = "
              f"{self.num_items/self.num_buckets:.2f}")


# Demo
if __name__ == "__main__":
    t = HashTable(num_buckets=4)
    t.insert("abc", 42)
    t.insert("def", 7)
    t.insert("ghi", 5)
    t.insert("jkl", 11)
    t.insert("abc", 99)   # duplicate: updates 42 → 99
    t.dump()

    print("find abc:", t.find("abc"))   # 99
    t.delete("def")
    print("find def:", t.find("def"))   # None
```

---

## 6. Dry Run with Diagrams

### Example 1 — DJB2 collision on a 4-bucket table

Keys: `"abc"` (hash=193485963, 193485963%4=3), `"xyz"` (assume hash%4=3).

```
Insert "abc":
  bucket[3]: NULL → [abc,42] → NULL

Insert "xyz" (collides at bucket 3):
  walk chain: abc ≠ xyz → continue → end of chain
  prepend: bucket[3]: [xyz,99] → [abc,42] → NULL

find("abc"):
  idx=3, walk: xyz≠abc → abc==abc → return 42  ✓
```

### Example 2 — Duplicate key update

```
Initial: bucket[3] → [ghi,5] → [abc,42] → NULL

insert("abc", 99):
  idx=3
  walk: ghi≠abc → abc==abc → set value=99, RETURN (no new node)

After: bucket[3] → [ghi,5] → [abc,99] → NULL
       num_items unchanged
```

### Example 3 — Delete from middle of chain

```
State: bucket[3] → [ghi,5] → [abc,99] → [xyz,7] → NULL

delete("abc"):
  idx=3
  prev=NULL, node=[ghi,5]: key≠abc → prev=[ghi], node=[abc,99]
  key==abc → prev.next = node.next = [xyz,7]
  free [abc,99]

After: bucket[3] → [ghi,5] → [xyz,7] → NULL
```

---

## 7. Complexity Analysis

| Operation  | Average Case | Worst Case (all keys collide) |
|------------|-------------|-------------------------------|
| insert     | O(1 + α)    | O(n)                          |
| find       | O(1 + α)    | O(n)                          |
| delete     | O(1 + α)    | O(n)                          |
| resize     | O(n + m)    | O(n + m)                      |

- `α` = load factor = n/m. With α ≤ 0.75 and a good hash, average chain length ≈ 0.75.
- **Space:** O(n + m) — n nodes + m bucket-head pointers.
- Resize amortizes to O(1) per insert (doubling strategy → geometric series argument).

---

## 8. Follow-up / Optimization

### Open Addressing (Linear Probing)

Instead of linked chains, store all entries in the bucket array itself, probing forward on collision. Better cache locality but requires careful deletion (tombstones).

```
Probe sequence: (h + i) % m for i=0,1,2,...
```

### Robin Hood Hashing

Variant of linear probing: when inserting, if the new entry is "poorer" (farther from home) than the existing entry, swap them. Reduces variance in probe lengths.

### Power-of-Two Bucket Count + Bit-Mask

Replace `hash % m` with `hash & (m - 1)` when m is a power of two. Eliminates modulo (division), which is slow on embedded CPUs like the ADSP.

### Perfect Hashing (for Static Key Sets)

If the key set is known at compile time (e.g., all DTB node paths are fixed), a **minimal perfect hash** maps n keys to exactly n buckets with zero collisions and O(1) worst-case.

### String Interning

The production `DTBExtnLib` caches interned node-path strings so that pointer equality (`==`) can replace `strcmp` in the hash chain walk, saving O(len) per comparison.

---

## 9. Connection to Production Code

In `DTBExtnLib_node.c`:

```c
/* Production DJB2 (verbatim) */
uint64_t Hash(const char *str) {
    uint64_t hash = 5381;
    int c;
    while ((c = *str++))
        hash = ((hash << 5) + hash) + c;
    return hash;
}

/* Lookup: hash → bucket, walk chain */
DTBNode *find_node(HashTable *table, const char *path) {
    uint64_t idx = Hash(path) % table->num_buckets;
    for (HashNode *n = table->buckets[idx]; n; n = n->next)
        if (strcmp(n->key, path) == 0) return n->value;
    return NULL;
}
```

**Design rationale:**
- DTB is read-only after parsing, so no resize is needed at runtime — the table is sized once.
- Separate chaining is simpler to implement correctly without tombstones (important in safety-critical boot code).
- DJB2 requires no SIMD or hardware support; it runs correctly on any 64-bit ADSP core.
- The 10-level hierarchy means paths can be up to ~200 characters; DJB2's O(len) cost is acceptable since each path is hashed only once on insert.
