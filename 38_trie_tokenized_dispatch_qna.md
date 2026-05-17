# Q38: Trie for Tokenized Command Dispatch

**Difficulty:** Medium
**Topic:** Trie, prefix tree, command dispatch, tokenized strings
**Source:** Google Pigweed `pw_tokenizer/` — `TokenDatabase`; Linux `net/ipv4/fib_trie.c` (LC-trie)

---

## 1. Problem Statement

An embedded DSP control interface receives ASCII command strings over UART/SPI. Each command maps to a handler function. At boot, 10 commands are registered. At runtime, command strings arrive and must be dispatched to the correct handler with O(L) time complexity where L is the command string length.

**Implement a trie-based command dispatcher:**

```c
/* Node type: 26 children (lowercase a-z only) */
typedef void (*handler_fn)(void);

struct TrieNode {
    struct TrieNode *children[26];
    handler_fn       handler;    /* non-NULL if this node ends a command */
    int              is_end;     /* 1 if a valid command ends here */
};

/* API */
struct TrieNode *trie_new_node(void);
void             trie_insert(struct TrieNode *root, const char *cmd, handler_fn fn);
handler_fn       trie_lookup(struct TrieNode *root, const char *cmd);
int              trie_prefix_match(struct TrieNode *root, const char *prefix,
                                   char results[][64], int max_results);
void             trie_free(struct TrieNode *root);
```

**DSP command table (10 commands):**

```
"set_gain"       -> handle_set_gain()
"set_freq"       -> handle_set_freq()
"set_mute"       -> handle_set_mute()
"get_status"     -> handle_get_status()
"get_gain"       -> handle_get_gain()
"get_freq"       -> handle_get_freq()
"reset"          -> handle_reset()
"dump_regs"      -> handle_dump_regs()
"calibrate"      -> handle_calibrate()
"selftest"       -> handle_selftest()
```

**Tasks:**

1. Calculate memory usage for the 10-command trie (node count, bytes).
2. Implement `trie_insert`, `trie_lookup`, and `trie_prefix_match` in C.
3. Implement the same in Python.
4. Show the trie structure for the "set_*" and "get_*" command families (ASCII art).
5. Show why O(L) beats O(L log n) BST lookup for this use case.
6. Implement a memory-efficient variant using a flat node pool (no `malloc` per node).

**Constraints:**

- Only lowercase ASCII letters (a-z) and underscore (`_`) are valid characters. Use a 27-child array (26 letters + 1 underscore at index 26).
- Commands are at most 63 characters long.
- Maximum 64 nodes in the trie (flat pool variant).
- `trie_lookup` must return NULL for unknown commands.
- `trie_prefix_match` must collect all commands with the given prefix.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
   ┌──────────────────────────────────────────────────────────────┐
   │              TRIE COMMAND DISPATCH PIPELINE                  │
   └──────────────────────────────────────────────────────────────┘

   ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌──────────┐
   │  UART /    │──▶│  Tokenize   │──▶│  trie_     │──▶│  handler │
   │  RPC byte  │   │  command    │   │  lookup()  │   │  fn()    │
   │  stream    │   │  (\r-term'd)│   │  O(L)      │   │  invoked │
   └────────────┘   └────────────┘   └────────────┘   └──────────┘
                                            │
                                            ▼
                                     ┌─────────────┐
                                     │ Walk trie   │
                                     │ char-by-    │
                                     │ char from   │
                                     │ root via    │
                                     │ children[i] │
                                     └─────────────┘
                                            │
                              ┌─────────────┼──────────────┐
                              ▼             ▼              ▼
                       ┌───────────┐ ┌──────────┐ ┌─────────────┐
                       │ NULL ptr  │ │ at end & │ │ at end but  │
                       │ → unknown │ │ is_end=1 │ │ is_end=0    │
                       │   command │ │ → return │ │ → prefix-   │
                       │   (-EINVAL│ │   handler│ │   only,NULL │
                       └───────────┘ └──────────┘ └─────────────┘

   Build phase (boot):     Dispatch phase (runtime, hot path):
     trie_insert × N        trie_lookup × per-frame
     O(N * Lavg) total      O(L) deterministic
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ Trie lookup cost depends only on the input          │
   │ string length L, not on the number of stored        │
   │ commands n. Adding the 1000th command does not      │
   │ slow down the lookup of the 1st.                    │
   └─────────────────────────────────────────────────────┘

### 2.0.1 State-evolution diagram (incremental trie growth)

```
Initially empty:               After insert "set":
   ┌──────┐                       ┌──────┐
   │ root │                       │ root │
   └──────┘                       └──┬───┘
                                     │ s
                                     ▼
                                  ┌──────┐
                                  │  s   │
                                  └──┬───┘
                                     │ e
                                     ▼
                                  ┌──────┐
                                  │  se  │
                                  └──┬───┘
                                     │ t
                                     ▼
                                  ┌──────┐
                                  │ set* │  is_end=1 (handler stored)
                                  └──────┘

After insert "setting" (extends "set"):
   ┌──────┐
   │ root │
   └──┬───┘
      │ s
      ▼
   ┌──────┐
   │  s   │
   └──┬───┘
      │ e
      ▼
   ┌──────┐
   │  se  │
   └──┬───┘
      │ t
      ▼
   ┌──────┐
   │ set* │  is_end still 1 — "set" remains a valid command
   └──┬───┘
      │ t                        ← brand new path begins here
      ▼
   ┌──────┐
   │ sett │
   └──┬───┘
      │ i
      ▼
   ┌────────┐
   │ setti  │
   └──┬─────┘
      │ n
      ▼
   ┌─────────┐
   │ settin  │
   └──┬──────┘
      │ g
      ▼
   ┌──────────┐
   │settling*│ is_end=1
   └──────────┘

After insert "set_gain": "set_*" prefix path branches at [set]:
   ┌──────┐
   │ set* │
   ├──────┤
   │ children:                   │
   │   't' → [sett] → ... → [setting*]
   │   '_' → [set_] → ... → [set_gain*]   ← divergence
   └──────────────────────────────────────────┘

DIVERGENCE diagram for set/setting/set_gain:
                 [set*]
                /     \
           't' /       \ '_'
              /         \
          [sett]      [set_]
              \         |
            'i'        'g'
              \         |
            [setti]   [set_g]
              \         |
            'n'        'a'
              \         |
            [settin]  [set_ga]
              \         |
            'g'        'i'
              \         |
         [setting*] [set_gai]
                       |
                      'n'
                       |
                  [set_gain*]
```

### 2.1 Why a trie?

A trie (prefix tree) stores strings by their characters rather than by a hash or comparison key. Each edge represents one character; each path from root to a marked leaf represents a stored string.

| Structure | Lookup | Insert | Prefix match | Notes |
|---|---|---|---|---|
| Linear scan | O(L*n) | O(1) | O(L*n) | n=commands, L=length |
| Sorted array + binary search | O(L log n) | O(n) | O(L log n + k) | k=matches |
| Hash map | O(L) avg | O(L) | O(L*n) worst | No prefix support |
| BST (by strcmp) | O(L log n) | O(L log n) | O(L log n + k) | |
| Trie | O(L) | O(L) | O(L + k) | Best for prefix ops |

For a 10-command set with max length 12, the trie gives deterministic O(12) lookup regardless of n. As commands grow to 10 000, the trie remains O(L) while BST degrades to O(L * 13).

### 2.2 Trie node structure

Each node has one child pointer per valid character. For 26 lowercase letters + underscore = 27 possible children. If `children[i]` is non-NULL, there is at least one stored string that passes through this node via character `i`.

```
Character index mapping:
  'a' - 'z'  ->  0 - 25
  '_'        ->  26   (underscore for commands like "set_gain")
```

### 2.3 Memory estimate

```
Node size = 27 * sizeof(pointer) + sizeof(handler_fn) + sizeof(int)
          = 27 * 8 + 8 + 4  = 216 + 12 = 228 bytes  (64-bit system)
          = 27 * 4 + 4 + 4  = 108 + 8  = 116 bytes  (32-bit embedded)

Nodes in trie for 10 commands:
  Shared prefix "set_" accounts for 4 nodes shared across 3 "set_" commands.
  Shared prefix "get_" accounts for 4 nodes shared across 3 "get_" commands.

Rough node count: total unique character nodes = number of distinct
  prefixes. For 10 short commands averaging 9 chars, with prefix sharing,
  approximately 50-60 nodes.

Memory: 60 nodes * 116 bytes = ~7 KB  (32-bit embedded)
        60 nodes * 228 bytes = ~14 KB (64-bit)

For 64-node flat pool (32-bit): 64 * 116 = 7424 bytes = ~7.3 KB (static allocation).
```

---

## 3. Visual Walkthrough

### 3.1 Trie for "set_*" commands

```
                     [root]
                    /   |  ...
                  's'  'g'  'r'  'd'  'c'  ...
                   |
                  [s]
                   |  'e'
                  [se]
                   |  't'
                  [set]
                   |  '_'
                  [set_]
               /    |    \
             'g'   'f'   'm'
              |     |     |
           [set_g] [set_f] [set_m]
              |      |       |
             'a'    'r'     'u'
              |      |       |
           [set_ga] ...   [set_mu]
              |              |
             'i'            't'
              |              |
           [set_gai]        [set_mut]
              |              |
             'n'            'e'
              |              |
           [set_gain]*    [set_mute]*    <- * = is_end, handler set
```

### 3.2 Trie for "get_*" commands

```
                  [root]
                   | 'g'
                  [g]
                   | 'e'
                  [ge]
                   | 't'
                  [get]
                   | '_'
                  [get_]
               /    |    \
             's'   'g'   'f'
              |     |     |
         [get_s]  [get_g] [get_f]
              |     |       |
             't'   'a'     'r'
              ...   |      ...
                   'i'
                    |
                   'n'
                    |
                 [get_gain]*
```

### 3.3 Prefix match for "set_"

```
Query: trie_prefix_match(root, "set_")

1. Walk trie to node representing "set_".
2. DFS from that node, collecting all paths to is_end nodes.

Traversal from [set_] node:
  -> 'g' -> 'a' -> 'i' -> 'n' -> END: "set_gain"    (collect)
  -> 'f' -> 'r' -> 'e' -> 'q' -> END: "set_freq"    (collect)
  -> 'm' -> 'u' -> 't' -> 'e' -> END: "set_mute"    (collect)

Result: ["set_gain", "set_freq", "set_mute"]  -- 3 matches
```

### 3.4 Lookup failure path

```
Query: trie_lookup(root, "set_volume")  -- not in trie

Walk: root -> s -> e -> t -> _ -> v -> NULL  (no 'v' child at [set_])

At [set_] node: children['v'-'a'] = children[21] = NULL
-> Return NULL immediately at depth 5.
-> O(5) steps — does NOT scan all 10 commands.
```

### 3.5 Flat pool layout (memory-efficient variant)

```
Static array: TrieNode pool[64];
int pool_used = 0;

pool[0] = root node (all children NULL, handler NULL)
pool[1] = 's' child of root
pool[2] = 'g' child of root
...
pool[k] = allocated on first insert that needs it

Children pointers become array indices (or direct pointers into pool[]).
No malloc/free; entire trie lives in one static array.
```

---

## 4. Approach & Algorithm

### trie_insert(root, cmd, fn)

```
node = root
for each character c in cmd:
    idx = char_to_index(c)        // 'a'->0, 'b'->1, ..., '_'->26
    if node->children[idx] == NULL:
        node->children[idx] = trie_new_node()
    node = node->children[idx]
node->is_end  = 1
node->handler = fn
```

Time: O(L) where L = strlen(cmd). One node allocated per new prefix character.

### trie_lookup(root, cmd)

```
node = root
for each character c in cmd:
    idx = char_to_index(c)
    if node->children[idx] == NULL:
        return NULL               // prefix not found: unknown command
    node = node->children[idx]
if node->is_end:
    return node->handler
return NULL                       // prefix exists but not a complete command
```

Time: O(L). Returns NULL if any character in cmd is missing from the trie.

### trie_prefix_match(root, prefix, results, max)

```
// Phase 1: walk to the node representing prefix
node = root
for each character c in prefix:
    idx = char_to_index(c)
    if node->children[idx] == NULL:
        return 0               // no commands with this prefix
    node = node->children[idx]

// Phase 2: DFS from that node, collecting full command strings
dfs(node, prefix_buf, depth, results, &count, max)
  if node->is_end: results[count++] = prefix_buf[0..depth]
  for i in 0..26:
    if node->children[i] != NULL:
        prefix_buf[depth] = index_to_char(i)
        dfs(node->children[i], prefix_buf, depth+1, ...)
```

Time: O(L + k) where L = prefix length, k = total characters in all matching commands.

---

## 5. Annotated Solution

### C Solution

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define ALPHA_SIZE  27    /* a-z (0-25) + underscore (26) */
#define MAX_CMD_LEN 64

typedef void (*handler_fn)(void);

struct TrieNode {
    struct TrieNode *children[ALPHA_SIZE];
    handler_fn       handler;   /* set if this node terminates a command */
    int              is_end;    /* 1 if a complete command ends here */
};

/* -----------------------------------------------------------------
 * char_to_idx: map a valid command character to a child array index.
 * 'a'..'z' -> 0..25
 * '_'      -> 26
 * Returns -1 for invalid characters.
 * ----------------------------------------------------------------- */
static int char_to_idx(char c)
{
    if (c >= 'a' && c <= 'z') return c - 'a';
    if (c == '_')              return 26;
    return -1;   /* invalid character */
}

static char idx_to_char(int idx)
{
    if (idx < 26) return (char)('a' + idx);
    return '_';
}

/* -----------------------------------------------------------------
 * trie_new_node: allocate and zero-initialize a new trie node.
 *
 * In the flat pool variant (see below), this becomes an array
 * slot assignment instead of malloc.
 * ----------------------------------------------------------------- */
struct TrieNode *trie_new_node(void)
{
    struct TrieNode *n = calloc(1, sizeof(*n));
    /* calloc zeroes memory: all children are NULL, handler NULL, is_end 0 */
    return n;
}

/* -----------------------------------------------------------------
 * trie_insert(root, cmd, fn)
 *
 * Walk (and extend) the trie along each character of cmd.
 * Mark the final node with is_end=1 and store the handler.
 *
 * Duplicate inserts overwrite the previous handler (last-writer wins).
 * ----------------------------------------------------------------- */
void trie_insert(struct TrieNode *root, const char *cmd, handler_fn fn)
{
    struct TrieNode *node = root;
    int              idx;

    while (*cmd) {
        idx = char_to_idx(*cmd);
        if (idx < 0) {
            fprintf(stderr, "trie_insert: invalid char '%c'\n", *cmd);
            return;
        }

        /* Create child node on demand (lazy allocation) */
        if (node->children[idx] == NULL)
            node->children[idx] = trie_new_node();

        node = node->children[idx];
        cmd++;
    }

    /* Mark this node as the end of a valid command */
    node->is_end  = 1;
    node->handler = fn;
}

/* -----------------------------------------------------------------
 * trie_lookup(root, cmd) -> handler_fn or NULL.
 *
 * Walks the trie along cmd. Returns the handler if cmd is an exact
 * match for a stored command, NULL otherwise.
 *
 * O(L) time — no comparisons between commands, only indexed lookups.
 * ----------------------------------------------------------------- */
handler_fn trie_lookup(struct TrieNode *root, const char *cmd)
{
    struct TrieNode *node = root;
    int              idx;

    while (*cmd) {
        idx = char_to_idx(*cmd);
        if (idx < 0 || node->children[idx] == NULL)
            return NULL;   /* unknown character or missing prefix */
        node = node->children[idx];
        cmd++;
    }

    /* Must be an exact command, not just a prefix */
    return node->is_end ? node->handler : NULL;
}

/* -----------------------------------------------------------------
 * _dfs_collect: depth-first traversal from 'node', collecting all
 * complete commands into the 'results' array.
 *
 * buf[]   : accumulates characters of the current path
 * depth   : current depth in buf (number of chars so far)
 * count   : pointer to the result count (updated in place)
 * max     : maximum number of results to collect
 * ----------------------------------------------------------------- */
static void _dfs_collect(struct TrieNode *node,
                         char buf[], int depth,
                         char results[][MAX_CMD_LEN], int *count, int max)
{
    int i;

    if (*count >= max) return;   /* result buffer full */

    if (node->is_end) {
        /* Terminate the string and copy into results */
        buf[depth] = '\0';
        strncpy(results[*count], buf, MAX_CMD_LEN - 1);
        (*count)++;
    }

    /* Recurse into all non-NULL children */
    for (i = 0; i < ALPHA_SIZE; i++) {
        if (node->children[i] != NULL) {
            buf[depth] = idx_to_char(i);
            _dfs_collect(node->children[i], buf, depth + 1,
                         results, count, max);
        }
    }
}

/* -----------------------------------------------------------------
 * trie_prefix_match(root, prefix, results, max_results)
 *
 * Find all commands in the trie that begin with 'prefix'.
 * Stores up to max_results complete command strings in results[][].
 * Returns the number of matches found.
 *
 * Two phases:
 *   1. Walk trie to the node representing 'prefix' — O(|prefix|).
 *   2. DFS from that node collecting all terminal paths — O(total chars in matches).
 * ----------------------------------------------------------------- */
int trie_prefix_match(struct TrieNode *root, const char *prefix,
                      char results[][MAX_CMD_LEN], int max_results)
{
    struct TrieNode *node = root;
    char             buf[MAX_CMD_LEN];
    int              depth = 0;
    int              count = 0;
    int              idx;
    const char      *p = prefix;

    /* Phase 1: navigate to the prefix node */
    while (*p) {
        idx = char_to_idx(*p);
        if (idx < 0 || node->children[idx] == NULL)
            return 0;   /* prefix not in trie */
        buf[depth++] = *p;
        node = node->children[idx];
        p++;
    }

    /* Phase 2: collect all commands rooted at this node */
    _dfs_collect(node, buf, depth, results, &count, max_results);
    return count;
}

/* -----------------------------------------------------------------
 * trie_free: recursively free all nodes in the trie.
 * (Not needed in the flat pool variant — the pool is static.)
 * ----------------------------------------------------------------- */
void trie_free(struct TrieNode *node)
{
    int i;
    if (!node) return;
    for (i = 0; i < ALPHA_SIZE; i++)
        trie_free(node->children[i]);
    free(node);
}

/* =================================================================
 * FLAT POOL VARIANT (no dynamic allocation)
 *
 * Suitable for bare-metal embedded targets where malloc is
 * unavailable or undesirable (e.g., Hexagon ADSP, Cortex-M).
 *
 * All nodes come from a statically allocated pool.
 * The pool index acts as the "pointer".
 * ================================================================= */
#define POOL_SIZE 64

struct PoolTrieNode {
    int        children[ALPHA_SIZE];   /* index into pool; -1 = no child */
    handler_fn handler;
    int        is_end;
};

static struct PoolTrieNode pool[POOL_SIZE];
static int pool_used = 0;

/* Allocate one node from the pool; return its index. */
static int pool_alloc(void)
{
    int idx;
    if (pool_used >= POOL_SIZE) return -1;   /* pool exhausted */
    idx = pool_used++;
    memset(&pool[idx], 0, sizeof(pool[idx]));
    /* Initialize children to -1 (no child) */
    for (int i = 0; i < ALPHA_SIZE; i++)
        pool[idx].children[i] = -1;
    return idx;
}

/* pool_insert: same as trie_insert but uses pool indices. */
void pool_insert(int root_idx, const char *cmd, handler_fn fn)
{
    int cur = root_idx;
    int cidx;

    while (*cmd) {
        cidx = char_to_idx(*cmd);
        if (cidx < 0) return;
        if (pool[cur].children[cidx] == -1) {
            int new_node = pool_alloc();
            if (new_node < 0) return;   /* pool exhausted */
            pool[cur].children[cidx] = new_node;
        }
        cur = pool[cur].children[cidx];
        cmd++;
    }
    pool[cur].is_end  = 1;
    pool[cur].handler = fn;
}

/* pool_lookup: same as trie_lookup but uses pool indices. */
handler_fn pool_lookup(int root_idx, const char *cmd)
{
    int cur = root_idx;
    int cidx;

    while (*cmd) {
        cidx = char_to_idx(*cmd);
        if (cidx < 0 || pool[cur].children[cidx] == -1)
            return NULL;
        cur = pool[cur].children[cidx];
        cmd++;
    }
    return pool[cur].is_end ? pool[cur].handler : NULL;
}

/* -----------------------------------------------------------------
 * Example DSP handler stubs and usage
 * ----------------------------------------------------------------- */
void handle_set_gain(void)   { printf("set_gain\n");   }
void handle_set_freq(void)   { printf("set_freq\n");   }
void handle_set_mute(void)   { printf("set_mute\n");   }
void handle_get_status(void) { printf("get_status\n"); }
void handle_get_gain(void)   { printf("get_gain\n");   }
void handle_get_freq(void)   { printf("get_freq\n");   }
void handle_reset(void)      { printf("reset\n");      }
void handle_dump_regs(void)  { printf("dump_regs\n");  }
void handle_calibrate(void)  { printf("calibrate\n");  }
void handle_selftest(void)   { printf("selftest\n");   }

int main(void)
{
    struct TrieNode *root = trie_new_node();
    handler_fn fn;
    char results[16][MAX_CMD_LEN];
    int  n;

    /* Register all DSP commands */
    trie_insert(root, "set_gain",   handle_set_gain);
    trie_insert(root, "set_freq",   handle_set_freq);
    trie_insert(root, "set_mute",   handle_set_mute);
    trie_insert(root, "get_status", handle_get_status);
    trie_insert(root, "get_gain",   handle_get_gain);
    trie_insert(root, "get_freq",   handle_get_freq);
    trie_insert(root, "reset",      handle_reset);
    trie_insert(root, "dump_regs",  handle_dump_regs);
    trie_insert(root, "calibrate",  handle_calibrate);
    trie_insert(root, "selftest",   handle_selftest);

    /* Dispatch a received command */
    fn = trie_lookup(root, "set_gain");
    if (fn) fn();   /* prints: set_gain */

    /* Unknown command */
    fn = trie_lookup(root, "set_volume");
    printf("set_volume: %s\n", fn ? "found" : "not found");   /* not found */

    /* Prefix match: all "get_" commands */
    n = trie_prefix_match(root, "get_", results, 16);
    printf("Commands starting with 'get_': %d\n", n);
    for (int i = 0; i < n; i++)
        printf("  %s\n", results[i]);

    trie_free(root);
    return 0;
}
```

### Python Solution

```python
ALPHA_SIZE = 27   # a-z (0-25) + underscore (26)
MAX_CMD_LEN = 64


def char_to_idx(c: str) -> int:
    """
    Map a command character to a children array index.
    'a'..'z' -> 0..25, '_' -> 26.
    Returns -1 for invalid characters.

    Used by insert, lookup, and prefix_match to translate
    each character of a command string into an array index.
    """
    if 'a' <= c <= 'z':
        return ord(c) - ord('a')
    if c == '_':
        return 26
    return -1


def idx_to_char(idx: int) -> str:
    """Reverse of char_to_idx."""
    if idx < 26:
        return chr(ord('a') + idx)
    return '_'


class TrieNode:
    """
    Trie node for embedded command dispatch.

    children[i] : child node for character i (None = no child).
    handler      : callable invoked when this node ends a command.
    is_end       : True if a complete command terminates here.

    Memory (CPython): ~400 bytes per node (list of 27 Nones).
    Memory (C, 32-bit): 27*4 + 4 + 4 = 116 bytes per node.
    """
    __slots__ = ('children', 'handler', 'is_end')

    def __init__(self):
        self.children = [None] * ALPHA_SIZE
        self.handler  = None
        self.is_end   = False


def trie_insert(root: TrieNode, cmd: str, fn) -> None:
    """
    Insert command string cmd into the trie with handler fn.

    Walks (and lazily extends) the trie one character at a time.
    Each new path segment creates exactly one new node.

    Time:  O(L) where L = len(cmd).
    Space: O(L) new nodes in the worst case (no shared prefix).
           O(1) new nodes if cmd is a prefix-extension of an existing command.
    """
    node = root
    for c in cmd:
        idx = char_to_idx(c)
        if idx < 0:
            raise ValueError(f"Invalid character '{c}' in command '{cmd}'")
        if node.children[idx] is None:
            node.children[idx] = TrieNode()
        node = node.children[idx]

    node.is_end  = True
    node.handler = fn


def trie_lookup(root: TrieNode, cmd: str):
    """
    Look up cmd in the trie.

    Returns the registered handler if cmd is an exact match,
    or None if cmd is unknown or only a prefix of a stored command.

    Time: O(L) — one array index operation per character.
    Compare to a dict lookup: O(L) average with hash collisions possible.
    The trie has strictly deterministic O(L) with no worst-case hash collisions.
    """
    node = root
    for c in cmd:
        idx = char_to_idx(c)
        if idx < 0 or node.children[idx] is None:
            return None   # unknown character or missing prefix node
        node = node.children[idx]

    return node.handler if node.is_end else None


def trie_prefix_match(root: TrieNode, prefix: str) -> list:
    """
    Find all commands in the trie that start with prefix.

    Returns a list of (command_string, handler) tuples.

    Algorithm:
      Phase 1 — O(|prefix|): walk to the prefix node.
      Phase 2 — O(total chars in all matching commands): DFS collection.

    Used for tab-completion in a DSP control CLI, or for broadcasting
    to all "set_*" commands when a group reset is requested.
    """
    node = root

    # Phase 1: navigate to the end of the prefix
    for c in prefix:
        idx = char_to_idx(c)
        if idx < 0 or node.children[idx] is None:
            return []   # prefix not in trie
        node = node.children[idx]

    # Phase 2: collect all complete commands reachable from here
    results = []

    def dfs(cur_node: TrieNode, path: str):
        if cur_node.is_end:
            results.append((path, cur_node.handler))
        for i in range(ALPHA_SIZE):
            if cur_node.children[i] is not None:
                dfs(cur_node.children[i], path + idx_to_char(i))

    dfs(node, prefix)
    return results


def build_dsp_trie() -> TrieNode:
    """
    Build and return a trie loaded with the 10 DSP commands.

    Demonstrates how trie_insert, trie_lookup, and trie_prefix_match
    are used in a real DSP control interface.
    """
    def make_handler(name: str):
        def handler():
            print(f"Executing: {name}")
        handler.__name__ = f"handle_{name}"
        return handler

    commands = [
        "set_gain", "set_freq", "set_mute",
        "get_status", "get_gain", "get_freq",
        "reset", "dump_regs", "calibrate", "selftest",
    ]

    root = TrieNode()
    for cmd in commands:
        trie_insert(root, cmd, make_handler(cmd))
    return root


def count_nodes(root: TrieNode) -> int:
    """Count total nodes in the trie (for memory analysis)."""
    if root is None:
        return 0
    total = 1
    for child in root.children:
        total += count_nodes(child)
    return total


if __name__ == "__main__":
    root = build_dsp_trie()

    print(f"Total nodes in trie: {count_nodes(root)}")

    # Exact lookup
    fn = trie_lookup(root, "set_gain")
    if fn:
        fn()   # Executing: set_gain

    # Unknown command
    fn = trie_lookup(root, "set_volume")
    print(f"set_volume: {'found' if fn else 'not found'}")

    # Prefix match: all "set_" commands
    matches = trie_prefix_match(root, "set_")
    print(f"\nCommands with prefix 'set_': {len(matches)}")
    for cmd, _ in matches:
        print(f"  {cmd}")

    # Prefix match: all "get_" commands
    matches = trie_prefix_match(root, "get_")
    print(f"\nCommands with prefix 'get_': {len(matches)}")
    for cmd, _ in matches:
        print(f"  {cmd}")

    # Prefix match: all commands (empty prefix = all)
    matches = trie_prefix_match(root, "")
    print(f"\nAll commands: {len(matches)}")
    for cmd, _ in sorted(matches):
        print(f"  {cmd}")
```

---

## 6. Dry Run

### Insert "set_gain"

```
root (depth 0)
  -> children['s'-'a'] = children[18]: create node [s]
  -> [s].children['e'-'a'] = children[4]: create [se]
  -> [se].children['t'-'a'] = children[19]: create [set]
  -> [set].children['_'] = children[26]: create [set_]
  -> [set_].children['g'-'a'] = children[6]: create [set_g]
  -> [set_g].children['a'-'a'] = children[0]: create [set_ga]
  -> [set_ga].children['i'-'a'] = children[8]: create [set_gai]
  -> [set_gai].children['n'-'a'] = children[13]: create [set_gain]
[set_gain].is_end = 1, handler = handle_set_gain
Nodes created: 8
```

### Insert "set_freq" (shares prefix "set_")

```
root -> [s] -> [se] -> [set] -> [set_]   <- all 4 nodes ALREADY EXIST (no alloc)
  -> [set_].children['f'-'a'] = children[5]: create [set_f]   <- new
  -> [set_f].children['r'-'a']:             create [set_fr]   <- new
  -> [set_fr].children['e'-'a']:            create [set_fre]  <- new
  -> [set_fre].children['q'-'a']:           create [set_freq] <- new
[set_freq].is_end = 1, handler = handle_set_freq
Nodes created: 4 (only the suffix "freq" is new)
```

### Lookup "get_freq"

```
Step 1: root.children['g'-'a'] = children[6]  -> node [g]
Step 2: [g].children['e'-'a']  = children[4]  -> node [ge]
Step 3: [ge].children['t'-'a'] = children[19] -> node [get]
Step 4: [get].children['_']    = children[26] -> node [get_]
Step 5: [get_].children['f'-'a'] = children[5] -> node [get_f]
Step 6: [get_f].children['r'-'a']              -> node [get_fr]
Step 7: [get_fr].children['e'-'a']             -> node [get_fre]
Step 8: [get_fre].children['q'-'a']            -> node [get_freq]
End of string: [get_freq].is_end = 1 -> return handle_get_freq
Total steps: 8 (= strlen("get_freq"))
```

### Lookup "set_volume" (not in trie)

```
Step 1: root -> [s]
Step 2: [s]  -> [se]
Step 3: [se] -> [set]
Step 4: [set] -> [set_]
Step 5: [set_].children['v'-'a'] = children[21] = NULL
-> Return NULL at depth 5. Done.
Total steps: 5. No scan of the other 9 commands.
```

### Prefix match "get_"

```
Phase 1 (walk to "get_"):
  root -> [g] -> [ge] -> [get] -> [get_]   (4 steps)

Phase 2 (DFS from [get_]):
  Visit [get_]:   is_end=0, path="get_"
  -> child 'f' (5): path="get_f"
      -> child 'r' (17): "get_fr"
          -> child 'e' (4): "get_fre"
              -> child 'q' (16): "get_freq"
                  is_end=1 -> collect "get_freq"
  -> child 'g' (6): path="get_g"
      -> child 'a' (0): "get_ga"
          -> child 'i' (8): "get_gai"
              -> child 'n' (13): "get_gain"
                  is_end=1 -> collect "get_gain"
  -> child 's' (18): path="get_s"
      -> child 't' (19): "get_st"
          -> ... -> "get_status"
              is_end=1 -> collect "get_status"

Result: ["get_freq", "get_gain", "get_status"]  (3 matches)
```

### Step-by-step trace table: cumulative trie growth across all 10 commands

| # | Command       | Reused nodes (existing prefix) | New nodes added | Total nodes |
|---|---------------|--------------------------------|-----------------|-------------|
| 1 | set_gain      | 1 (root)                       | 8               | 9           |
| 2 | set_freq      | 5 (root + s,e,t,_)             | 4 (f,r,e,q)     | 13          |
| 3 | set_mute      | 5 (root + s,e,t,_)             | 4 (m,u,t,e)     | 17          |
| 4 | get_status    | 1 (root)                       | 10              | 27          |
| 5 | get_gain      | 5 (root + g,e,t,_)             | 4 (g,a,i,n)     | 31          |
| 6 | get_freq      | 5 (root + g,e,t,_)             | 4 (f,r,e,q)     | 35          |
| 7 | reset         | 1 (root)                       | 5 (r,e,s,e,t)   | 40          |
| 8 | dump_regs     | 1 (root)                       | 9               | 49          |
| 9 | calibrate     | 1 (root)                       | 9               | 58          |
|10 | selftest      | 2 (root + s)                   | 7 (e,l,f,t,e,s,t)| 65          |

Total: 65 nodes for 10 DSP commands (avg compression ≈ 27 % from
shared "set_" / "get_" prefixes).

Memory at 116 B/node (32-bit): 65 * 116 ≈ 7.5 KB

### Mini-Example: 4-command CLI ["on", "off", "ok", "open"]

```
Insert "on":
  root --o--> [o] --n--> [on*]
Insert "off":
  root --o--> [o] --n--> [on*]
                  --f--> [of] --f--> [off*]
Insert "ok":
  root --o--> [o] --n--> [on*]
                  --f--> [of] --f--> [off*]
                  --k--> [ok*]
Insert "open" (extends [o] - [op] is new branch):
  root --o--> [o] --n--> [on*]
                  --f--> [of] --f--> [off*]
                  --k--> [ok*]
                  --p--> [op] --e--> [ope] --n--> [open*]

Final structure (8 internal + 1 root = 9 nodes for 4 commands):

                      [root]
                         │ 'o'
                         ▼
                       [o]
                  ┌────┬────┬────┐
                'n' 'f' 'k' 'p'
                  │   │   │   │
                [on*][of][ok*][op]
                       │       │
                      'f'     'e'
                       │       │
                     [off*]  [ope]
                               │ 'n'
                               ▼
                            [open*]

trie_lookup("of") returns NULL (is_end=0 at [of]; valid only as prefix).
trie_lookup("on") returns handler at [on*].
trie_lookup("ope") returns NULL (intermediate node).
trie_prefix_match("o") returns ["on","off","ok","open"] (4 matches via DFS).
```

### Edge cases

#### "set" is a prefix of "setting"

```
Sequence:
   trie_insert(root, "set",     handle_set);
   trie_insert(root, "setting", handle_setting);

After both inserts:
   root --s--> [s] --e--> [se] --t--> [set*]    ← is_end=1 (handle_set)
                                       │ 't'
                                       ▼
                                     [sett]
                                       │ 'i'
                                       ▼
                                    [setti]
                                       │ 'n'
                                       ▼
                                   [settin]
                                       │ 'g'
                                       ▼
                                  [setting*]    ← is_end=1 (handle_setting)

Both are independently valid commands. Lookup behavior:
   trie_lookup("set")     → handle_set     (node at depth 3, is_end=1)
   trie_lookup("setting") → handle_setting (depth 7, is_end=1)
   trie_lookup("setti")   → NULL           (depth 5, is_end=0; prefix only)
   trie_lookup("setx")    → NULL           (children[x] is NULL at [set])
   trie_prefix_match("set") returns BOTH "set" and "setting".

The is_end flag (separate from the children pointers) is what allows
the trie to distinguish "stored word" vs "prefix on the way to a
longer stored word".
```

#### Empty-string lookup

```
trie_lookup(root, ""):
   while *cmd loop never executes (cmd is "\0" immediately).
   Returns root->is_end ? root->handler : NULL.

If the application has not inserted "" as a command, root.is_end = 0
and lookup correctly returns NULL.

trie_prefix_match(root, "") returns ALL stored commands (DFS from
root collects every is_end node). Useful for "list all commands"
in a help screen.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ Trie nodes carry TWO independent pieces of state:   │
   │ (a) child pointers (which letters can follow), and  │
   │ (b) is_end (whether the path-so-far is itself a     │
   │ valid command). This separation is what makes       │
   │ "set" coexist with "setting" without conflict.      │
   └─────────────────────────────────────────────────────┘

---

## 7. Complexity Analysis

| Operation | Time | Space | Notes |
|---|---|---|---|
| `trie_insert` | O(L) | O(L) | L = command length; O(1) space if prefix already exists |
| `trie_lookup` | O(L) | O(1) | One indexed array lookup per character; no string comparisons |
| `trie_prefix_match` | O(L + S) | O(D) | S = total chars in all matching commands; D = max depth (recursion stack) |
| `trie_free` | O(N * A) | O(D) | N = nodes, A = ALPHA_SIZE = 27; DFS traversal |
| Build (10 commands) | O(sum L_i) | O(N) | N = total unique prefix nodes |
| Memory (10 commands, 32-bit) | -- | ~7 KB | ~60 nodes * 116 bytes |
| Memory (flat pool, 64 nodes, 32-bit) | -- | 7424 B | Static; no fragmentation |

**Trie vs alternatives for 10 commands of avg length 9:**

| Structure | Lookup time (L=9, n=10) | Prefix match |
|---|---|---|
| Linear scan | 90 comparisons (10 * 9) | 90 * n |
| Binary search (sorted) | ~36 char compares (4 * 9) | Harder |
| Hash map | ~9 hash + compare | O(n) scan needed |
| Trie | 9 array lookups | O(9 + k * avg_len) |

For n=1000 commands, the trie stays at 9 array lookups; linear scan is 9000 compares; BST is ~90 (9 * log2 1000).

---

## 8. Follow-up / Optimization

### Comparison/tradeoff table: trie vs hash map vs BST

```
┌─────────────────┬──────────────┬──────────────┬─────────────────┐
│ Property        │ Trie         │ Hash map     │ BST (strcmp)    │
├─────────────────┼──────────────┼──────────────┼─────────────────┤
│ Lookup time     │ O(L)         │ O(L) avg     │ O(L * log n)    │
│ Lookup worst    │ O(L)         │ O(L * n)     │ O(L * n)        │
│                 │ deterministic│ (hash colli- │ (degenerate)    │
│                 │              │  sions)      │                 │
│ Insert time     │ O(L)         │ O(L) avg     │ O(L * log n)    │
│ Memory per node │ A * ptr +    │ key + value  │ key + 2 ptrs    │
│                 │ flags        │ slot         │                 │
│ Space (n words, │ O(N_uniq_pre-│ O(n * Lavg)  │ O(n * Lavg)     │
│  Lavg)          │  fix_chars)  │              │                 │
│ Prefix match    │ O(L + k)     │ O(n * L)     │ O(L log n + k)  │
│                 │ (DFS sub-    │ (full scan)  │ (range query    │
│                 │ tree)        │              │  on sorted keys)│
│ Cache locality  │ Poor (each   │ Good (one    │ Poor (pointer   │
│                 │ char = ptr   │ slot read)   │ chasing)        │
│                 │ deref)       │              │                 │
│ Order traversal │ Sorted       │ No order     │ Sorted          │
│                 │ (alphabetical│              │                 │
│                 │ DFS)         │              │                 │
│ Memory waste    │ High (sparse │ Low (load    │ Low             │
│ for sparse      │ children     │ factor 0.7)  │                 │
│ alphabet        │ arrays)      │              │                 │
│ Best for        │ Tab          │ Exact-match  │ Range queries   │
│                 │ completion,  │ dispatch     │ on sorted text  │
│                 │ longest      │ where space  │                 │
│                 │ match (IP    │ matters more │                 │
│                 │ routing)     │ than time    │                 │
└─────────────────┴──────────────┴──────────────┴─────────────────┘

A = alphabet size (27 for our DSP commands)
L = lookup string length
n = number of stored commands
k = number of prefix matches returned

For our 10-command DSP CLI:
   Trie:    7 KB,  ~9 cycles per char × L = ~80 cycles per lookup
   Hash:    1.5 KB, hash + strcmp ≈ 100 cycles
   BST:     1.5 KB, ~3 strcmp × L ≈ 250 cycles

Trie wins on prefix-match (tab completion). Hash wins on memory.
For embedded firmware with deterministic latency, trie is preferred.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ A trie trades memory for *prefix* support — if      │
   │ tab-completion or longest-match (IP routing,        │
   │ tokenized config) is needed, a trie is the only     │
   │ structure with native O(L+k) prefix queries.        │
   └─────────────────────────────────────────────────────┘

### Patricia trie (compressed trie)

When many commands share long unique suffixes, each suffix becomes a chain of single-child nodes, wasting memory. A Patricia (compressed) trie collapses single-child chains into edge labels:

```
Standard trie for "calibrate":
  [c]-[a]-[l]-[i]-[b]-[r]-[a]-[t]-[e]  (9 nodes, no sharing)

Patricia trie edge: [c] --"alibrate"--> [calibrate*]
  Just 2 nodes! The label "alibrate" is stored on the edge.
```

Linux's `net/ipv4/fib_trie.c` uses the LC-trie (Level Compressed trie) variant, which further compresses by grouping consecutive bits of IP addresses into multi-bit branch nodes. This reduces tree height from 32 levels (one per bit) to ~6-8 levels for typical routing tables.

### Pigweed `pw_tokenizer` connection

Google Pigweed's `pw_tokenizer` module replaces string literals in embedded firmware with 32-bit token hashes at compile time. The `TokenDatabase` maps 32-bit tokens back to strings for log decoding on the host. The database is stored in a compact binary format (not a trie), but the lookup concept is the same: O(log n) binary search on sorted token arrays.

The trie approach in this problem is used in Pigweed's command module (`pw_console` / `pw_rpc`) for tab-completion of RPC method names, following exactly the `trie_prefix_match` algorithm.

### Memory reduction: bit-indexed children

For a very small alphabet (e.g., hexadecimal = 16 chars), replace the 27-pointer array with a 27-bit presence bitmask + compact array of only the non-NULL children:

```c
struct CompactTrieNode {
    uint32_t    present;           /* bitmask: bit i set if children[i] exists */
    struct CompactTrieNode **children;  /* array of only the non-NULL children */
    handler_fn  handler;
    int         is_end;
};
```

`popcount(present & ((1 << idx) - 1))` gives the index into the compact array. Memory per node: 4 + k*8 + 4 + 4 bytes where k = number of present children. For a sparse trie (few commands), this can reduce memory by 10x.

---

## 9. Connection to Production Code

**Google Pigweed `pw_tokenizer/token_database.cc`:**

Pigweed's `TokenDatabase` is a read-only trie-like structure compiled into firmware flash. At compile time, all log message strings are replaced with 32-bit CRC tokens. The host-side `pw_tokenizer` tool uses a database file (CSV or binary) to reverse-decode tokens back to strings. The binary format stores sorted token entries for O(log n) binary search — essentially a flattened, read-only trie optimized for direct memory mapping.

On-device, the `pw_console` interactive shell uses a prefix trie exactly as implemented here to support tab-completion of RPC method names (e.g., typing "Echo." and pressing Tab completes to "EchoService.Echo").

**Linux `net/ipv4/fib_trie.c`:**

The Linux IPv4 routing table is an LC-trie over the 32-bit IP address space. Each `fib_trie_node` stores a `pos` (bit position) and `bits` (number of bits at this node), allowing multi-bit branching. `fib_lookup()` — called on every IP packet routing decision — performs an O(32/bits) = O(6-8) node traversal, dramatically faster than the O(log n) = O(24) steps a plain BST would require for a table of 16 million routes.

**Key production code pattern (command dispatch):**

```c
/* Embedded UART command dispatcher using the trie */
void uart_dispatch_command(const char *line)
{
    handler_fn fn = trie_lookup(&g_cmd_trie, line);
    if (fn) {
        fn();
    } else {
        uart_puts("Unknown command: ");
        uart_puts(line);
        uart_puts("\r\n");
    }
}
```

This pattern appears in Qualcomm ADSP diagnostic command handlers, where incoming diag packets carry a command tag string that is dispatched to the appropriate subsystem handler. The trie ensures O(L) dispatch regardless of how many commands are registered, which is critical in an interrupt-driven diagnostic path where latency matters.
