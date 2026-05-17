# File 6: LZ77 Sliding-Window Hash String Matching (DEFLATE-style)

**Source:** `platform/zlib/src/deflate.c`
**Topic:** Hash-chain-based longest-match search — the core of LZ77 / DEFLATE compression
**Difficulty:** HARD

---

## Table of Contents

1. Problem Statement
2. Understanding the Problem
3. Visual Walkthrough
4. Approach & Algorithm
5. Annotated Solution (C and Python)
6. Dry Run with Multiple Examples
7. Complexity Analysis
8. Follow-up / Optimization
9. Connection to Production Code

---

## 1. Problem Statement

### Part A — Core Coding Question

Implement `longest_match(s, cur, head, prev, W, max_chain)`:

Given a string `s` and a current position `cur`, find the longest substring
`s[cur..cur+L-1]` that also occurs earlier in `s` at some position `p`
where `0 <= p < cur` and `cur - p <= W` (within the sliding window of size W).

Use the hash-chain data structures `head[]` and `prev[]` to limit the search.

Return `(best_length, best_distance)` where `distance = cur - p`.

**Constraints:**
- 1 <= len(s) <= 32768 (typical DEFLATE window)
- W = 32768 (sliding window size, must be power of 2)
- max_chain: maximum number of hash chain nodes to inspect (e.g., 32..4096)
- MIN_MATCH = 3, MAX_MATCH = 258 (DEFLATE spec)
- Return (0, 0) if no match of length >= MIN_MATCH found

### Part B — Data Structure Question

Explain the `head[]` and `prev[]` arrays and the `UPDATE_HASH` macro.
Show how they are built and queried.

---

## 2. Understanding the Problem

### A) What is LZ77 Compression?

LZ77 (Lempel-Ziv 1977) replaces repeated substrings with back-references:
instead of emitting literal bytes, emit `(distance, length)` pairs.

```
Input string: "abcabcabc"
               0123456789

Position 0-2:  "abc" → no previous occurrence → emit literals a, b, c
Position 3-5:  "abc" → found at pos 0, distance=3, length=3 → emit (3,3)
Position 6-8:  "abc" → found at pos 3, distance=3, length=3 → or pos 0, dist=6

Compressed output: [a][b][c][(dist=3,len=3)][(dist=3,len=3)]
  = 3 literals + 2 back-references  vs  9 literals raw
```

Visual "look-back window":

```
Already processed (sliding window, last W chars):
                                              current pos
                                                  ↓
  ... [x][x][a][b][c][a][b][c][a][b][c][?][?][a][b][c]...
              ↑           ↑
              pos=0        pos=3

  At cur=6:
    s[6..8] = "abc"
    s[3..5] = "abc" → match! distance=3, length=3
    s[0..2] = "abc" → match! distance=6, length=3 (same length, longer dist)

  BUT: we could also notice s[6..11] = "abcabc" matches s[0..5] → length=6!

  LZ77 "greedy" match: always find the LONGEST possible back-reference.
  In DEFLATE, longer matches save more bits.
```

The key challenge: **finding the longest match efficiently**.

Naive approach: compare s[cur..] with every position in the last W characters.
Cost: O(W * MAX_MATCH) per position. For a 32KB window: 32768 * 258 ≈ 8M ops.
At 100MB/s input, that's 800 billion ops/second needed. Far too slow.

**Solution: Hash chains.** Hash the next 3 bytes to quickly find candidate positions.

---

### Big-Picture Flow — LZ77 Encoder at One Position

```
┌────────────────────────────────────────────────────────────────────────┐
│                        LZ77 ENCODER MAIN LOOP                          │
└────────────────────────────────────────────────────────────────────────┘

   ┌──────────────────────────┐
   │  Input byte stream s[]   │
   │  cur = current position  │
   └─────────────┬────────────┘
                 │
                 ▼
   ┌──────────────────────────┐      ┌──────────────────────────┐
   │  UPDATE_HASH (rolling)   │─────▶│  ins_h = hash(s[cur..+2])│
   │   1 multiply + 1 XOR     │      └─────────────┬────────────┘
   └──────────────────────────┘                    │
                                                   ▼
   ┌──────────────────────────┐      ┌──────────────────────────┐
   │  prev[cur & WMASK] =     │◀─────│  cur_match = head[ins_h] │
   │     head[ins_h]          │      │  (first chain candidate) │
   │  head[ins_h] = cur       │      └─────────────┬────────────┘
   │   (INSERT_STRING)        │                    │
   └──────────────────────────┘                    ▼
                                     ┌──────────────────────────┐
                                     │  longest_match():        │
                                     │  walk chain ≤ max_chain  │
                                     │  fast-reject by best_len │
                                     │  return (best_len, dist) │
                                     └─────────────┬────────────┘
                                                   │
                                       best_len ≥ 3│  best_len < 3
                                ┌──────────────────┴──────────────────┐
                                ▼                                     ▼
                  ┌──────────────────────────┐         ┌──────────────────────────┐
                  │ Emit (dist, len) token   │         │ Emit literal s[cur]      │
                  │ cur += len               │         │ cur += 1                 │
                  └─────────────┬────────────┘         └─────────────┬────────────┘
                                │                                    │
                                └────────────────┬───────────────────┘
                                                 ▼
                                       ┌─────────────────┐
                                       │ Huffman encode  │
                                       │ token stream    │
                                       └─────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The hash chain turns "find longest repeated 3-byte  │
│ substring" from O(W) into O(C) by visiting only     │
│ positions that already share a 3-byte prefix.       │
└─────────────────────────────────────────────────────┘
```

---

### B) Hash Chain Data Structures

The key insight: if s[p..p+2] == s[cur..cur+2], then the 3-byte hash of both
positions is the same. So we only need to compare positions that share the same hash.

```
head[h]   = most recently seen position where 3-byte hash equals h
prev[p]   = previous position that had the same 3-byte hash as position p
            (stored modulo W, i.e., prev[p & w_mask])
NIL       = 0 (sentinel meaning "no previous position")
```

These two arrays form **singly linked lists** (called chains) indexed by hash:

```
Hash table (head[]):                    Chain arrays (prev[]):

  Hash h₀: head[h₀] ──────────────┐    prev[]:
  Hash h₁: head[h₁] ─────┐        │    ┌─────┬─────┬─────┬─────┬─────┐
  Hash h₂: NIL            │        │    │ ... │  0  │ ... │  p1 │ ... │
  ...                     │        │    └─────┴─────┴─────┴─────┴─────┘
                          │        │          ↑           ↑
                          p2      p3          pos 2       pos 3

  head[h₁] = p2  →  prev[p2] = NIL          (p2 is the only occurrence)
  head[h₀] = p3  →  prev[p3] = p1  →  prev[p1] = NIL   (chain of 2)
```

**Concrete example** with s = "abcabc":

```
s:         a  b  c  a  b  c
position:  0  1  2  3  4  5

3-byte windows:
  pos 0: s[0..2] = "abc" → hash = H_abc
  pos 1: s[1..3] = "bca" → hash = H_bca
  pos 2: s[2..4] = "cab" → hash = H_cab
  pos 3: s[3..5] = "abc" → hash = H_abc  ← same as pos 0!

After inserting pos 0: head[H_abc] = 0,  prev[0] = NIL
After inserting pos 1: head[H_bca] = 1,  prev[1] = NIL
After inserting pos 2: head[H_cab] = 2,  prev[2] = NIL
After inserting pos 3: head[H_abc] = 3,  prev[3] = 0   ← chain: 3 → 0
```

Hash table and chain state after processing all of "abcabc":

```
head[] table:
  ┌────────┬───────────────────────────┐
  │ Hash   │  head value (most recent) │
  ├────────┼───────────────────────────┤
  │ H_abc  │  3                        │
  │ H_bca  │  4                        │
  │ H_cab  │  5 (if string was longer) │
  │ others │  NIL (0)                  │
  └────────┴───────────────────────────┘

prev[] array (size W, indexed by pos & w_mask):
  ┌─────┬─────┬─────┬─────┬─────┬─────┐
  │  0  │  1  │  2  │  3  │  4  │  5  │  ← position index
  ├─────┼─────┼─────┼─────┼─────┼─────┤
  │  0  │  0  │  0  │  0  │  0  │  0  │
  └─────┴─────┴─────┴─────┴─────┴─────┘
              ↑           ↑
     prev[0]=NIL        prev[3]=0  ← links pos 3 back to pos 0

Chain for H_abc:
  head[H_abc]=3 ──→ prev[3]=0 ──→ prev[0]=NIL (end of chain)
```

---

### C) The Rolling Hash (UPDATE_HASH Macro)

```c
#define UPDATE_HASH(s, h, c)  (h = (((h) << s->hash_shift) ^ (c)) & s->hash_mask)
```

This is a **polynomial rolling hash** that incorporates one new byte `c` at a time.

In zlib with default settings:
- `hash_shift` = `(hash_bits + MIN_MATCH - 1) / MIN_MATCH` = `(15+2)/3` = 5 (for 15-bit hash)
- `hash_mask`  = `hash_size - 1` = `32767` = `0x7FFF`

Step-by-step for the 3-byte string "abc" (a=97, b=98, c=99):

```
Initial state: h = 0

Step 1: Process byte 'a' (97 = 0x61):
  h = ((0 << 5) ^ 97) & 0x7FFF
  h = (0 ^ 97) & 0x7FFF
  h = 97 & 0x7FFF
  h = 97  (= 0x0061)

Step 2: Process byte 'b' (98 = 0x62):
  h = ((97 << 5) ^ 98) & 0x7FFF
  h = (3104 ^ 98) & 0x7FFF
  h = 3202 & 0x7FFF          (3104 = 0x0C20, 98 = 0x0062, XOR = 0x0C42 = 3138? let's be precise)

  97 = 0b_0000_0110_0001
  97<<5 = 0b_0000_1100_0010_0000 = 0x0C20 = 3104
  3104 ^ 98:
    3104 = 0b_0000_1100_0010_0000
      98 = 0b_0000_0000_0110_0010
    XOR  = 0b_0000_1100_0100_0010 = 0x0C42 = 3138
  h = 3138 & 0x7FFF = 3138  (already < 32768)

Step 3: Process byte 'c' (99 = 0x63):
  h = ((3138 << 5) ^ 99) & 0x7FFF
  3138 = 0x0C42
  3138 << 5 = 0x18840 = 100416
  100416 ^ 99 = 100416 ^ 0x63 = 100387... let's compute:
    100416 = 0x18840
        99 = 0x00063
       XOR = 0x18823 = 100387
  h = 100387 & 0x7FFF = 100387 & 32767
    100387 = 3 * 32768 + 2083 = 98304 + 2083, so:
    100387 % 32768 = 100387 - 3*32768 = 100387 - 98304 = 2083
  h = 2083  ← final hash for "abc"

Summary:
  h₀ = 0     (start)
  h₁ = 97    (after 'a')
  h₂ = 3138  (after 'ab')
  h₃ = 2083  (after 'abc')  ← this is head_index for the hash chain
```

The beauty of this hash: to process the NEXT position (shift window by 1 byte),
we just call `UPDATE_HASH(h, new_byte)` — we do NOT recompute from scratch.

```
Sliding window hash update:
  Position p: hash("abc") = 2083
  Position p+1: hash("bcd") = UPDATE_HASH(2083, d_value)

  Only ONE multiply+XOR+mask to advance the hash by one position.
  No need to re-examine 'b' and 'c'.
```

---

## 3. Visual Walkthrough

### Finding Longest Match at pos=6 in "abcabcabc"

```
s = "abcabcabc"
     012345678

We are at cur=6. We want to find the longest match for s[6..] = "abc...".

Step 0: Compute hash of s[6..8] = "abc"
  UPDATE_HASH starting fresh (or continuing from prev):
  h = hash("abc") = 2083  (same as before, same 3 bytes)

Step 1: Look up head[2083]
  head[2083] = 3   (most recent position with same hash, inserted earlier)

Step 2: Try candidate pos=3
  Compare s[6..] with s[3..]:
  s[6]=a vs s[3]=a ✓
  s[7]=b vs s[4]=b ✓
  s[8]=c vs s[5]=c ✓
  s[9]=(end) — string ends, match length = 3
  distance = 6 - 3 = 3

  best_length = 3, best_distance = 3

                ┌── match ──┐
  s: a b c a b c a b c
     0 1 2 3 4 5 6 7 8
             ↑       ↑
             p=3     cur=6   distance=3, length=3

Step 3: Follow chain: prev[3] = 0
  Try candidate pos=0
  Compare s[6..] with s[0..]:
  s[6]=a vs s[0]=a ✓
  s[7]=b vs s[1]=b ✓
  s[8]=c vs s[2]=c ✓
  s[9]=(end) vs s[3]=a — s ends at 9, match length = 3 still
  Wait — s has length 9, so s[6..8] = "abc", length 3.
  Still length = 3 (same), distance = 6.

  Hmm, same length. But in a longer string like "abcabcabcabc":

Step 3 (revised, longer string "abcabcabc..."):
  s = "abcabcabcabcabc"  (length 15, cur=6)
  Compare s[6..] with s[0..]:
  s[6]=a  vs s[0]=a  ✓
  s[7]=b  vs s[1]=b  ✓
  s[8]=c  vs s[2]=c  ✓
  s[9]=a  vs s[3]=a  ✓
  s[10]=b vs s[4]=b  ✓
  s[11]=c vs s[5]=c  ✓
  s[12]=a vs s[6]=a  ✓  ← can match forward into not-yet-compressed region!
  ...
  Continue until mismatch or MAX_MATCH=258

  This is the "lazy match" or "overlapping match" feature of LZ77:
  you CAN reference a match that overlaps with the current position.

  ┌────────────── match (distance=6) ─────────────────┐
  s: a b c a b c a b c a b c ...
     0 1 2 3 4 5 6 7 8 9 ...
                     ↑
                     cur=6

Step 4: Follow chain: prev[0] = NIL → stop

Result: best_length=3, best_distance=3 (or 6, same length)
  → emit back-reference (distance=3, length=3)
```

### State-Evolution: Sliding Window + Hash Chain Across 5 Byte Positions

Trace `s = "abcabcabc"` byte-by-byte. Snapshot of hash chains after each
INSERT_STRING. (Showing only `H_abc`, `H_bca`, `H_cab` — the only live hashes.)

```
                pos 0       pos 1       pos 2       pos 3       pos 4
─────────────────────────────────────────────────────────────────────────
trigram        "abc"       "bca"       "cab"       "abc"       "bca"
hash           H_abc       H_bca       H_cab       H_abc       H_bca

head[H_abc]:    0           0           0           3           3
head[H_bca]:   NIL          1           1           1           4
head[H_cab]:   NIL         NIL          2           2           2

prev[0]:       NIL         NIL         NIL         NIL         NIL
prev[1]:        ─          NIL         NIL         NIL         NIL
prev[2]:        ─           ─          NIL         NIL         NIL
prev[3]:        ─           ─           ─           0           0
prev[4]:        ─           ─           ─           ─           1

Chain for H_abc:  ─ ─→ {0} ─→ {0} ─→ {0} ─→ {3→0} ─→ {3→0}
                                              ▲          ▲
                                       NEW LINK!   chain depth = 2
```

Sliding window view (window slides forward, oldest bytes drop off):

```
After pos 4 inserted:
  window: [a][b][c][a][b][c][a][b][c]    full window content
          ─0──1──2──3──4──5──6──7──8─    position
                            ▲
                       cur (next to compress)

Hash chain queries at cur=4 want positions p where s[p..p+2] = s[4..6]="bca":
  head[H_bca] = 4 (just inserted pos 4 itself? No — INSERT_STRING runs
  for cur AFTER lookup, see deflate.c flow). Actual chain candidates: {1}.
```

### Sequence/Timeline: Encoder Pipeline (read → hash → match → emit)

```
TIME ──▶
        ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
T0:     │ READ │  │      │  │      │  │      │  │      │  byte 'a' fetched
        └──────┘  └──────┘  └──────┘  └──────┘  └──────┘
        ┌──────┐  ┌──────┐
T1:     │ READ │  │ HASH │            byte 'b' fetched, hash rolling
        └──────┘  └──────┘
        ┌──────┐  ┌──────┐  ┌──────┐
T2:     │ READ │  │ HASH │  │INSERT│  byte 'c'; hash 'abc'; insert pos 0
        └──────┘  └──────┘  └──────┘
        ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
T3:     │ READ │  │ HASH │  │INSERT│  │MATCH │  byte 'a' (pos 3); query head[H_abc]=0
        └──────┘  └──────┘  └──────┘  └──────┘
        ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
T4:     │ READ │  │ HASH │  │INSERT│  │MATCH │  │EMIT  │  emit (dist=3, len=6) token
        └──────┘  └──────┘  └──────┘  └──────┘  └──────┘
        ▲                                       ▲
        Front-of-pipe: bytes streaming in       Tail: tokens streaming out

Stage timing (zlib level 6, typical x86):
  READ        ~1 cycle (cache hit)
  HASH        ~3 cycles (shift+XOR+AND)
  INSERT      ~5 cycles (2 memory writes + chain link)
  MATCH       ~30-300 cycles (chain depth × per-byte compare)
  EMIT        ~10 cycles (Huffman lookup + bit pack)

Critical path: MATCH dominates → max_chain knob controls speed/ratio.
```

### Chain Walk Diagram

```
Before cur=6:
  head[H_abc] = 3
  prev[3]     = 0
  prev[0]     = NIL=0

Query at cur=6:
  cur_match = head[H_abc] = 3
        ┌──────────────────┐
        │ Try pos=3:        │
        │  s[6..8]=="abc"? │
        │  match=3          │
        └──────────────────┘
        cur_match = prev[3] = 0
        ┌──────────────────┐
        │ Try pos=0:        │
        │  s[6..8]=="abc"? │
        │  match=3          │
        └──────────────────┘
        cur_match = prev[0] = 0 = NIL → STOP

chain_length counter:  started=max_chain, decremented each step
  If chain gets too long: cut off early (speed vs. ratio tradeoff)
```

---

## 4. Approach & Algorithm

### INSERT_STRING macro (zlib source)

```c
#define INSERT_STRING(s, str, match_head) \
   (UPDATE_HASH(s, s->ins_h, s->window[(str) + (MIN_MATCH-1)]), \
    match_head = s->prev[(str) & s->w_mask] = s->head[s->ins_h], \
    s->head[s->ins_h] = (Pos)(str))
```

This does three things atomically:
1. `UPDATE_HASH(h, window[str+2])` — advance the rolling hash with 3rd byte
2. `prev[str & w_mask] = head[h]` — link new position to previous same-hash pos
3. `head[h] = str` — update head to current position

### longest_match algorithm (zlib pseudocode)

```
longest_match(s, cur_match):
  best_len   = s->prev_length       // "warm start" from lazy matching
  chain_len  = s->max_chain_length  // budget for chain walk
  limit      = max(0, cur - MAX_DIST)  // don't go too far back
  scan       = s->window + s->strstart  // pointer to current string

  do:
    match = s->window + cur_match     // pointer to candidate

    // Fast reject: check last byte of best match to avoid long comparison
    if match[best_len] != scan[best_len]: continue

    // Compare byte by byte from the start
    len = compare(scan, match, MAX_MATCH)

    if len > best_len:
      best_len = len
      best_distance = strstart - cur_match
      if len >= nice_match: break    // good enough, stop early

    cur_match = prev[cur_match & w_mask]  // follow chain
    chain_len -= 1

  while cur_match > limit && chain_len > 0

  return min(best_len, lookahead)
```

### Key Optimization: Two-byte fast reject

```c
if (match[best_len]   != scan_end  ||
    match[best_len-1] != scan_end1 ||
    *match            != *scan)
    continue;
```

Before comparing all bytes, check if the last byte of the current best match
and the first byte match. This skips most chain candidates in O(1).

---

## 5. Annotated Solution (C and Python)

### C — Minimal self-contained implementation

```c
#include <stdint.h>
#include <string.h>

#define MIN_MATCH  3
#define MAX_MATCH  258
#define WBITS      15
#define WSIZE      (1 << WBITS)          /* 32768 */
#define WMASK      (WSIZE - 1)
#define HASH_BITS  15
#define HASH_SIZE  (1 << HASH_BITS)      /* 32768 */
#define HASH_MASK  (HASH_SIZE - 1)
#define HASH_SHIFT ((HASH_BITS + MIN_MATCH - 1) / MIN_MATCH)  /* 5 for 15-bit */
#define NIL        0

typedef uint16_t Pos;  /* position in window */

typedef struct {
    const uint8_t *window;  /* input string (sliding window) */
    uint32_t       strstart;/* current position in window */
    uint32_t       lookahead;/* bytes available from strstart */
    int            prev_length;/* best match length from previous step */
    int            nice_match;  /* stop if match >= this length */
    uint32_t       match_start; /* position of best match (OUTPUT) */
    Pos            head[HASH_SIZE]; /* head of hash chains */
    Pos            prev[WSIZE];     /* previous same-hash positions */
    uint32_t       ins_h;       /* current running hash */
} deflate_state_mini;

/* Advance the rolling hash by one byte c */
static inline void update_hash(deflate_state_mini *s, uint8_t c) {
    s->ins_h = (((s->ins_h) << HASH_SHIFT) ^ (c)) & HASH_MASK;
}

/*
 * Insert string at position str into the hash table.
 * match_head is set to the PREVIOUS head (i.e., the previous position
 * that had the same hash, which becomes our first chain candidate).
 */
static inline Pos insert_string(deflate_state_mini *s, uint32_t str) {
    Pos match_head;
    /* Roll in the 3rd byte of the new trigram */
    update_hash(s, s->window[str + MIN_MATCH - 1]);
    /* Link: new node's prev = old head; new head = current position */
    match_head = s->prev[str & WMASK] = s->head[s->ins_h];
    s->head[s->ins_h] = (Pos)str;
    return match_head;
}

/*
 * longest_match
 *
 * Find the longest match for window[strstart..] among positions in the
 * hash chain starting at cur_match.
 *
 * Returns the match length (0 if none). Sets s->match_start.
 *
 * max_chain: how many chain nodes to inspect (compression quality knob)
 */
int longest_match(deflate_state_mini *s, Pos cur_match, int max_chain) {
    const uint8_t *scan   = s->window + s->strstart;  /* current string */
    const uint8_t *match;                              /* candidate string */
    int len;                                           /* match length */
    int best_len = s->prev_length;                     /* best so far */
    int nice     = s->nice_match;

    /* Don't search too far back (outside window) */
    uint32_t limit = (s->strstart > (uint32_t)(WSIZE - MAX_MATCH))
                     ? s->strstart - (WSIZE - MAX_MATCH) : NIL;

    /* Precompute last byte of current best match for fast reject */
    uint8_t scan_end   = scan[best_len];
    uint8_t scan_end1  = scan[best_len - 1];

    if ((uint32_t)nice > s->lookahead) nice = (int)s->lookahead;

    do {
        if (cur_match <= limit) break;  /* too far back */

        match = s->window + cur_match;

        /*
         * Fast reject: if the byte at position best_len (the current best
         * match endpoint) differs, this candidate can't be better.
         * Also check first bytes to avoid even starting the scan.
         */
        if (match[best_len]   != scan_end  ||
            match[best_len-1] != scan_end1 ||
            *match            != *scan     ||
            *++match          != scan[1])
        {
            cur_match = s->prev[cur_match & WMASK];
            if (--max_chain == 0) break;
            continue;
        }

        /* Count matching bytes from position 2 onward */
        {
            const uint8_t *s1 = scan + 2;
            const uint8_t *s2 = match + 1;  /* already incremented by ++match */
            while (*s1 == *s2 && s1 < scan + MAX_MATCH) { s1++; s2++; }
            len = (int)(s1 - scan);          /* total match length */
        }

        if (len > best_len) {
            s->match_start = cur_match;      /* record where best match is */
            best_len = len;
            if (len >= nice) break;          /* good enough, stop */

            /* Update fast-reject bytes for next iteration */
            scan_end  = scan[best_len];
            scan_end1 = scan[best_len - 1];
        }

        cur_match = s->prev[cur_match & WMASK];
    } while (--max_chain > 0);

    return (best_len >= MIN_MATCH) ? best_len : 0;
}
```

### Python — Clean educational implementation

```python
MIN_MATCH  = 3
MAX_MATCH  = 258
WBITS      = 15
WSIZE      = 1 << WBITS          # 32768
WMASK      = WSIZE - 1
HASH_BITS  = 15
HASH_SIZE  = 1 << HASH_BITS      # 32768
HASH_MASK  = HASH_SIZE - 1
HASH_SHIFT = (HASH_BITS + MIN_MATCH - 1) // MIN_MATCH   # = 5
NIL        = 0


def update_hash(h, c):
    """
    Roll one byte c into hash h.
    Uses polynomial hash: h = (h << HASH_SHIFT) XOR c, masked to HASH_BITS.

    This is the UPDATE_HASH macro from deflate.c:
      h = (((h) << hash_shift) ^ (c)) & hash_mask
    """
    return (((h << HASH_SHIFT) ^ c) & HASH_MASK)


def build_hash_tables(s):
    """
    Build head[] and prev[] tables for string s.

    Returns:
        head: dict mapping hash -> most recent position
        prev: list of size len(s), prev[p] = previous position with same hash
    """
    n = len(s)
    head = [NIL] * HASH_SIZE       # head[hash] = most recent position
    prev = [NIL] * (n + WSIZE)     # prev[p] = previous same-hash position

    h = 0
    # Prime the hash with the first MIN_MATCH-1 bytes
    for i in range(MIN_MATCH - 1):
        if i < n:
            h = update_hash(h, s[i])

    # Insert each position
    for i in range(n - MIN_MATCH + 1):
        # Advance hash with 3rd byte of trigram s[i..i+2]
        h = update_hash(h, s[i + MIN_MATCH - 1])

        # Link new position into the chain
        prev[i] = head[h]          # new node's prev = old head
        head[h] = i                # update head to current position

    return head, prev


def longest_match(s, cur, head, prev, max_chain=128, nice_match=MAX_MATCH):
    """
    Find the longest match for s[cur..] among previous positions in window.

    Args:
        s          : full input string (bytes or string)
        cur        : current position (we want to match s[cur..])
        head       : head[hash] = most recent position with that hash
        prev       : prev[p] = previous position with same hash as p
        max_chain  : max chain nodes to inspect (speed vs. ratio tradeoff)
        nice_match : stop early if match >= this length

    Returns:
        (best_length, best_distance) or (0, 0) if no match
    """
    n = len(s)

    if cur + MIN_MATCH > n:
        return (0, 0)

    # Compute hash of the current trigram s[cur..cur+2]
    h = 0
    for i in range(MIN_MATCH):
        h = update_hash(h, ord(s[cur + i]) if isinstance(s, str) else s[cur + i])

    # Start of chain
    cur_match = head[h]

    best_len      = MIN_MATCH - 1    # best match length found so far
    best_distance = 0                # distance of best match

    # Limit: don't look back more than WSIZE positions
    limit = max(NIL, cur - WSIZE + MAX_MATCH)

    steps = 0

    while cur_match > limit and cur_match != NIL and steps < max_chain:
        steps += 1

        # Check: is this candidate within window?
        if cur - cur_match > WSIZE:
            break

        #
        # Fast reject: before comparing all bytes, check if the byte at
        # position best_len matches.  If the current candidate can't extend
        # our current best, skip it immediately.
        #
        # In zlib C code:
        #   if (match[best_len] != scan_end) continue;
        #
        cand_end_pos = cur_match + best_len
        scan_end_pos = cur + best_len
        if (cand_end_pos < n and scan_end_pos < n and
                s[cand_end_pos] != s[scan_end_pos]):
            cur_match = prev[cur_match]
            continue

        # Count matching bytes
        length = 0
        max_possible = min(MAX_MATCH, n - cur, n - cur_match)
        while length < max_possible and s[cur + length] == s[cur_match + length]:
            length += 1

        if length > best_len:
            best_len      = length
            best_distance = cur - cur_match

            if length >= nice_match:
                break    # good enough, stop early

        # Follow chain to next candidate
        cur_match = prev[cur_match]

    if best_len >= MIN_MATCH:
        return (best_len, best_distance)
    else:
        return (0, 0)


def lz77_compress(s, max_chain=128):
    """
    Simple LZ77 compressor using hash chains.
    Returns list of literals and (dist, len) back-reference tuples.

    Example:
        lz77_compress("abcabcabc")
        → ['a','b','c', (3,3), (3,3)]  or similar
    """
    if isinstance(s, str):
        data = [ord(c) for c in s]
    else:
        data = list(s)

    n = len(data)
    head, prev = build_hash_tables(data)

    output = []
    pos = 0

    while pos < n:
        if pos + MIN_MATCH > n:
            # Not enough bytes left for a match
            output.append(('literal', data[pos]))
            pos += 1
            continue

        length, distance = longest_match(data, pos, head, prev, max_chain)

        if length >= MIN_MATCH:
            output.append(('match', distance, length))
            pos += length
        else:
            output.append(('literal', data[pos]))
            pos += 1

    return output


# ── Demo ──────────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    s = "abcabcabcabc"
    print(f"Input: {s!r} (len={len(s)})")
    result = lz77_compress(s)
    print("LZ77 output:")
    for token in result:
        if token[0] == 'literal':
            print(f"  literal: {chr(token[1])!r}")
        else:
            _, dist, length = token
            print(f"  back-ref: dist={dist}, len={length}  "
                  f"(reproduces {s[-(dist):-(dist)+length] if dist <= len(s) else '?'!r})")
```

---

## 6. Dry Run with Multiple Examples

### Example 1: Simple repeated string "aaaa"

```
s = "aaaa"
     0123

Building hash tables:
  h = 0
  Prime with s[0]='a'(97): h = update_hash(0,  97) = (0^97)&mask   = 97
  Prime with s[1]='a'(97): h = update_hash(97, 97) = (97<<5^97)&mask
                             = (3104^97)&mask = 3201&0x7FFF = 3201

  Insert pos=0: trigram='aaa', h=update_hash(3201,97)
    h = ((3201<<5)^97)&mask = (102432^97)&mask = 102529&32767 = 102529%32768
    102529 = 3*32768+225, so h = 225
    prev[0] = head[225] = NIL = 0
    head[225] = 0

  Insert pos=1: trigram='aaa', same h=225
    prev[1] = head[225] = 0
    head[225] = 1

  (Only pos 0 and 1 can be inserted: n-MIN_MATCH+1 = 4-3+1 = 2 positions)

Chain state after build:
  head[225] = 1
  prev[1]   = 0
  prev[0]   = 0  (= NIL)

Query at cur=2 (want to compress s[2..]):
  h of "aaa" = 225
  cur_match = head[225] = 1

  Try pos=1:
    compare s[2..] with s[1..]:
    s[2]='a' == s[1]='a' ✓
    s[3]='a' == s[2]='a' ✓
    end of string → length=2 (< MIN_MATCH=3)... 
    
    Wait: compare up to min(MAX_MATCH, n-cur=2, n-1=3)=2
    length=2 < MIN_MATCH → not good enough

  Follow chain: prev[1]=0, try pos=0:
    compare s[2..] with s[0..]:
    s[2]='a' == s[0]='a' ✓
    s[3]='a' == s[1]='a' ✓
    end of s[2..] at n=4 → length=2
    Still 2, no good.

  prev[0]=0=NIL → stop

  No match of length >= 3. Emit literals 'a','a'.

Output for "aaaa": [lit:'a', lit:'a', lit:'a', lit:'a']
  (Ironic: "aaaa" compresses poorly with LZ77 because we need 3 bytes of history
   before we can reference back. "aaaaaaa" would compress: aaa then (dist=1,len=4))
```

### Example 2: "abcabcabc" — the classic case

```
s = "abcabcabc"  (length 9)
     012345678

Building hash tables (key chains):
  hash("abc") = h_abc = 2083  (computed earlier)
  hash("bca") = h_bca = ?     (different)
  hash("cab") = h_cab = ?     (different)

  pos 0: trigram "abc" → h=h_abc, prev[0]=NIL,        head[h_abc]=0
  pos 1: trigram "bca" → h=h_bca, prev[1]=NIL,        head[h_bca]=1
  pos 2: trigram "cab" → h=h_cab, prev[2]=NIL,        head[h_cab]=2
  pos 3: trigram "abc" → h=h_abc, prev[3]=0,           head[h_abc]=3
  pos 4: trigram "bca" → h=h_bca, prev[4]=1,           head[h_bca]=4
  pos 5: trigram "cab" → h=h_cab, prev[5]=2,           head[h_cab]=5
  pos 6: trigram "abc" → h=h_abc, prev[6]=3,           head[h_abc]=6

Hash table for H_abc chain after pos 6:
  head[h_abc] = 6
  Chain: 6 → prev[6]=3 → prev[3]=0 → prev[0]=NIL

Compression:

  pos=0,1,2: no prior history → emit literals 'a','b','c'

  pos=3: query hash("abc")=h_abc
    head[h_abc] = 0 (at this point, only pos 0 was inserted)
    
    Actual state at pos=3:
      head[h_abc] = 0
      Try pos=0: compare s[3..8] with s[0..5]:
        s[3]='a'==s[0]='a' ✓
        s[4]='b'==s[1]='b' ✓
        s[5]='c'==s[2]='c' ✓
        s[6]='a'==s[3]='a' ✓  ← OVERLAPPING MATCH!
        s[7]='b'==s[4]='b' ✓
        s[8]='c'==s[5]='c' ✓
        end of s[3..8] → length=6!

      best_len=6, dist=3

    No more chain (prev[0]=NIL).
    Emit back-reference: (dist=3, len=6)

  pos=9: done.

Output: ['a','b','c', (dist=3, len=6)]
  = 3 literals + 1 back-reference
  vs 9 literals raw

The decoder reconstructs s[3..8] by copying 6 bytes starting 3 positions back:
  Buffer: [a][b][c][?][?][?][?][?][?]
           0  1  2  3  4  5  6  7  8
  Copy from pos 0, length 6:
    buf[3] = buf[0] = 'a'   → [a][b][c][a]
    buf[4] = buf[1] = 'b'   → [a][b][c][a][b]
    buf[5] = buf[2] = 'c'   → [a][b][c][a][b][c]
    buf[6] = buf[3] = 'a'   ← uses just-written buf[3]!
    buf[7] = buf[4] = 'b'
    buf[8] = buf[5] = 'c'
  Result: "abcabcabc" ✓
```

### Example 3: Hash Collision

```
Suppose two different trigrams "xyz" and "pqr" happen to hash to the same value H.

s = "xyzABC...pqrXYZ"
     012345    9...

After processing:
  pos=0: h=H, head[H]=0, prev[0]=NIL
  pos=9: h=H (collision!), head[H]=9, prev[9]=0

When we're at cur=12 and hash(s[12..14]) = H:
  Try pos=9: compare s[12..] with s[9..]:
    If s[9..11]="pqr" and s[12..14]="pqr": REAL match
    If s[9..11]="pqr" but s[12..14]!="pqr": mismatch at first byte → skip fast

  Try pos=0: compare s[12..] with s[0..]:
    If s[0..2]="xyz" but s[12..14]="pqr": mismatch → skip fast

Collision effect: we spend 2 chain steps instead of 0.
Hash quality matters! Poor hash → long chains → slow compression.

zlib hash analysis:
  Hash table size: 32768 = 2^15
  3-byte alphabet: 256^3 = 16,777,216 possible trigrams
  Load factor at typical text: ~1 collision per 0.5 positions
  Average chain depth: O(W / HASH_SIZE) = 32768/32768 = 1 → excellent!
```

### Step-by-Step Trace Table — Compressing "abcabcabc" (cur 0..8)

| cur | byte | h (after UPDATE_HASH) | head[h] before | chain walked | best_len | best_dist | emit                |
|-----|------|------------------------|----------------|--------------|----------|-----------|---------------------|
|  0  |  a   | priming                | —              | —            | —        | —         | literal 'a'         |
|  1  |  b   | priming                | —              | —            | —        | —         | literal 'b'         |
|  2  |  c   | H_abc=2083             | NIL            | (none)       | 0        | 0         | literal 'c'         |
|  3  |  a   | H_bca                  | NIL            | (none)       | 0        | 0         | literal 'a'         |
|  4  |  b   | H_cab                  | NIL            | (none)       | 0        | 0         | literal 'b'         |
|  5  |  c   | H_abc=2083             | 0              | {0}          | 6        | 3         | (dist=3, len=6) ▶▶▶ |
|  9  |  —   | (cur skipped to 9 after 6-byte match) | — | —            | —        | —         | done                |

After emitting the (3,6) back-reference at cur=5, the encoder advances by 6,
landing at cur=9 (end of input). Total output: 5 literals + 1 back-reference.

### Mini-Example — `s = "thethethat"` (10 bytes)

```
s:        t  h  e  t  h  e  t  h  a  t
position: 0  1  2  3  4  5  6  7  8  9

Trigrams + hashes:
  pos 0: "the"   → H_the
  pos 1: "het"   → H_het
  pos 2: "eth"   → H_eth
  pos 3: "the"   → H_the   ← chain link to pos 0
  pos 4: "het"   → H_het   ← chain link to pos 1
  pos 5: "eth"   → H_eth   ← chain link to pos 2
  pos 6: "tha"   → H_tha
  pos 7: "hat"   → H_hat

Compression walk:
  cur=0,1,2: literals 't','h','e'
  cur=3: query head[H_the]=0 (after pos 0 inserted)
         compare s[3..]="thethat" vs s[0..]="thethethat"
         t=t ✓ h=h ✓ e=e ✓ t=t ✓ h=h ✓ e=e ✓ a≠t ✗
         → match length 6 at distance 3
         → emit (dist=3, len=6); cur += 6 → cur=9
  cur=9: 1 byte left (< MIN_MATCH) → literal 't'

Output: ['t','h','e', (3,6), 't']
        3 literals + 1 back-ref + 1 literal vs 10 raw bytes.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Overlapping matches (distance < length) are the     │
│ secret to compressing repetitive runs: LZ77 can     │
│ reference bytes IT IS CURRENTLY WRITING, turning    │
│ "aaaaaaa" into one (1,6) token.                     │
└─────────────────────────────────────────────────────┘
```

---

## 7. Complexity Analysis

### Time Complexity

```
Let:
  n = input length
  W = window size (32768)
  C = max_chain length (compression level dependent)
  L = average match length found

Per-position work:
  - Hash computation: O(1) (rolling hash, single UPDATE_HASH)
  - Chain walk: O(C) in worst case, O(W/HASH_SIZE) = O(1) on average
  - Per-candidate comparison: O(L) bytes

Total: O(n * C * L_max) worst case, O(n * L) average

For DEFLATE default (level 6): C = 128, L_max = 258
  Worst case: O(n * 128 * 258) ≈ 33000n
  Average case: O(n * 1 * L) ≈ O(n)
```

### Space Complexity

```
head[]:    HASH_SIZE × sizeof(Pos) = 32768 × 2 = 64 KB
prev[]:    WSIZE     × sizeof(Pos) = 32768 × 2 = 64 KB
window[]:  2 × WSIZE × 1 byte     = 65536     = 64 KB (double buffer)

Total: ~192 KB for the core data structures
```

### Hash Quality Analysis

```
For 3-byte hash with HASH_BITS=15:
  Possible hash values: 2^15 = 32768
  Possible 3-byte sequences: 256^3 = 16.7M

  If input is uniformly random:
    Expected chain length = W / HASH_SIZE = 32768 / 32768 = 1
    Probability of collision = W / 2^24 ≈ 0.002 → very low

  For natural language or binary data:
    Common trigrams ("the", "ing", " a ", 0x00000000, etc.) have long chains
    max_chain limits damage → at most C steps per position
```

### Comparison: Compression Levels

```
Level | max_chain | good_length | nice_length | Speed    | Ratio
------+-----------+-------------+-------------+----------+-------
  1   |     4     |     4       |     8       | fastest  | worst
  2   |     8     |     4       |    16       |          |
  3   |    16     |     4       |    32       |          |
  4   |    32     |     4       |    16       |          |
  5   |    64     |     8       |    16       |          |
  6   |   128     |     8       |    32       | default  | good
  7   |   128     |     8       |    128      |          |
  8   |   128     |    32       |   128       |          |
  9   |   256     |    32       |   258       | slowest  | best
```

---

## 8. Follow-up / Optimization

### Comparison: LZ77 vs LZ78 vs RLE vs LZ4 vs Zstd

| Property              | RLE              | LZ77 (zlib)         | LZ78 / LZW       | LZ4              | Zstd              |
|-----------------------|------------------|---------------------|------------------|------------------|-------------------|
| Match unit            | run of equal bytes | (dist, len) pair  | dictionary index | (dist, len) pair | (dist, len) + entropy stage |
| Match search          | trivial scan     | hash chain (max_chain) | dictionary trie | single hash slot | hash chain + repcodes |
| Decoder state         | none             | sliding window     | dictionary       | sliding window   | window + FSE/Huff tables |
| Compression ratio     | poor (only runs) | very good          | good             | moderate         | best (modern SOTA) |
| Encode speed          | fastest          | moderate (default) | slow             | very fast        | fast              |
| Decode speed          | very fast        | fast               | fast             | extremely fast   | very fast         |
| Memory (encoder)      | O(1)             | ~192 KB            | dictionary-size  | ~16 KB           | ~MB-scale         |
| Worst-case behavior   | expands runs     | bounded by max_chain | dict overflow  | O(1) per byte    | bounded           |
| Production niche      | bitmap fax       | DEFLATE / gzip / PNG | GIF / .Z       | network / RAM    | filesystem / dist |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ LZ4 = "1 hash slot, take what you find"             │
│ zlib = "hash chain, search up to max_chain"         │
│ Zstd = "zlib + repcode reuse + entropy compression" │
│ Same back-reference idea, different time budgets.   │
└─────────────────────────────────────────────────────┘
```

### Edge Case: Match That Crosses the Window Slide Boundary

```
What happens when a match's distance is RIGHT AT the window edge (W=32768)?

  Suppose strstart = 50000, and a chain candidate exists at position 17000.
  distance = 50000 - 17000 = 33000  ← exceeds W=32768!

  longest_match() guards this with the `limit` variable:
    limit = max(NIL, strstart - WSIZE + MAX_MATCH)
          = max(0, 50000 - 32768 + 258)
          = 17490

  When the chain walk reaches cur_match = 17000:
    cur_match (17000) ≤ limit (17490)  → break out of loop
    → candidate rejected even though hash matches.

  Why this matters:
    The decoder maintains only the last W bytes. Referencing further back
    would require data the decoder has discarded → corruption.

  Subtle bug pattern (asked in interviews):
    A naive implementation that walks `prev[cur_match]` until prev=NIL
    might find an in-bounds chain candidate AFTER an out-of-bounds one.
    The correct behavior is to STOP at the first out-of-bounds candidate
    (chain entries are monotonically decreasing in position).

  zlib's actual behavior: when sliding the window, it walks head[] and prev[]
  and decrements all positions by W. Entries that go negative are clamped to
  NIL. After slide, the chain self-cleans during normal walk.
```

### Q: Why is the hash 3 bytes (MIN_MATCH=3)?

The minimum match length in DEFLATE is 3 bytes (shorter matches aren't worth the
overhead of encoding a back-reference). So the hash must cover exactly
MIN_MATCH bytes to guarantee that candidates have at least those bytes in common.

If we used a 2-byte hash, we'd get more false positives (more collision chain
steps with no actual match). If we used a 4-byte hash, we'd miss matches where
only the first 3 bytes agree (and the 4th byte differs).

### Q: What is "lazy matching" and why does zlib use it?

In basic LZ77 (greedy), when you find a match at pos P, you immediately emit it
and advance by `match_length`. But a longer match might be found starting at P+1.

"Lazy" evaluation: before emitting the match at P, look ahead to P+1 and see if
a longer match starts there.

```
s = "aababc..."
     01234567

At pos=0: best match for "aab" → length 1 (maybe "a" repeats somewhere)
At pos=1: best match for "aba" → length 4 (maybe "abab" found somewhere)

Lazy: don't commit to pos=0's match yet; if pos=1 has a better match,
emit literal(s[0]) then the better match from pos=1.

This typically gains 1-3% compression ratio at cost of ~2x chain walks.
```

### Q: How does the window "slide"?

When the input is longer than W=32768, the window slides:
- Copy the last W bytes to the start of the buffer
- Update all positions in head[] and prev[] by subtracting W
- Entries that go negative (old positions outside window) become NIL

This is the `deflate_slide_hash` function in zlib.

### Q: Could a hash table of pairs (hash, position) replace the chain?

Yes — this is the "hash match" approach used by LZ4 and Snappy.
Trade-off:
- LZ4 hash: O(1) lookup, only checks ONE candidate → faster but lower ratio
- zlib chain: O(C) lookup, checks up to C candidates → slower but higher ratio

```
LZ4 hash approach:
  hashtable[hash] = most_recent_position (single entry, no chain)
  → O(1) per position, O(n) total

zlib chain approach:
  hashtable[hash] = head of linked list of positions
  → O(C) per position, O(n*C) total, but C << W so much faster than naive O(W)
```

---

## 9. Connection to Production Code

### Where This Lives

```
platform/zlib/src/deflate.c

Key macros and functions:
  Line 167: #define UPDATE_HASH(s,h,c)  (h = (((h)<<s->hash_shift) ^ (c)) & s->hash_mask)
  Line 181: #define INSERT_STRING(s, str, match_head) ...
  Line 291: s->hash_mask = s->hash_size - 1;
  Line 291: s->hash_shift = ((s->hash_bits+MIN_MATCH-1)/MIN_MATCH);
  Line 1146: local uInt longest_match(s, cur_match)
```

### System Context

```
ADSP sensor processor compresses data before sending over IPC:

  Sensor readings (raw)
         │
         ▼  deflate_compress()
  ┌─────────────────────────────────────────────────────┐
  │  Build hash tables (head[], prev[])                 │
  │  For each position:                                 │
  │    INSERT_STRING → UPDATE_HASH → link chain         │
  │    longest_match → walk chain → find best match     │
  │    Emit literal or (dist, len) token                │
  └─────────────────────────────────────────────────────┘
         │
         ▼  Huffman encode the tokens
         │
         ▼  DEFLATE bitstream
```

### Why This Matters in an Interview

This is one of the most elegant data structures in production code:
- `head[]` = indexed by hash → O(1) chain start
- `prev[]` = linked list embedded in an array → no malloc, O(1) insert
- Rolling hash → O(1) per-byte hash advance (no full recomputation)
- max_chain cap → controllable time-quality tradeoff

The same pattern appears in:
- **Rabin-Karp string search**: rolling hash for pattern matching
- **Rsync**: rolling hash to find block boundaries in delta sync
- **Git**: content-addressable storage uses SHA-1 of content
- **Btrfs/ZFS**: rolling hash for deduplication

The hash-chain idea recurs whenever you need to search for repeated content
in a stream with bounded lookahead.
