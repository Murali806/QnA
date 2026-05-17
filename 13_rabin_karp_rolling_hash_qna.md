# Q&A 13 — Rolling Hash (Rabin-Karp) Substring Search

**Source:** `platform/zlib/src/deflate.c` — `UPDATE_HASH` macro
**Difficulty:** Hard
**Topics:** String search, polynomial hashing, sliding window, hash collision, DEFLATE compression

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

**Part A — Classic Rabin-Karp:**
Given a text string `T` of length `n` and a pattern string `P` of length `m`, find ALL starting indices where `P` appears in `T`.

- Naive approach is O(n*m). Design an O(n+m) expected-time algorithm using rolling hash.
- Handle hash collisions correctly (verify on hash match).
- Use BASE=31, MOD=10^9+7.

**Part B — DEFLATE Hash:**
The `UPDATE_HASH` macro in zlib's `deflate.c` hashes 3-byte strings for LZ77 match-finding:

```c
#define UPDATE_HASH(s,h,c) \
    (h = (((h) << s->hash_shift) ^ (c)) & s->hash_mask)
```

Where `hash_shift = 5`, `hash_mask = 0x7FFF` (15-bit, 32768 buckets).

- Trace the hash values for the string "abcabc" step by step.
- Explain why this is NOT a true rolling hash but still enables fast match-finding.
- Analyze collision behavior on pathological inputs (e.g., repeated zeros).

**Constraints:**
- 1 ≤ |P| ≤ |T| ≤ 10^5
- Characters are ASCII printable (range 0x20–0x7E).
- Must handle multiple occurrences.
- Must handle hash collisions gracefully.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────────┐
│  RABIN-KARP - ROLLING HASH SEARCH PIPELINE                       │
└──────────────────────────────────────────────────────────────────┘

  ┌─────────────┐    ┌──────────────┐
  │ pattern P   │    │ text T       │  precompute phase
  │ length m    │    │ length n     │  O(m)
  └──────┬──────┘    └──────┬───────┘
         │                  │
         ▼                  ▼
  ┌─────────────────────────────────┐
  │ hash_P = poly_hash(P)           │  pattern hash (constant)
  │ hash_W = poly_hash(T[0..m-1])   │  initial window hash
  │ HIGH_POW = BASE^(m-1) mod MOD   │  precomputed multiplier
  └────────────────┬────────────────┘
                   │
                   ▼  for i = 0..n-m   ┌─────────────────────┐
  ┌────────────────────────────────┐  │ ROLL UPDATE (O(1)): │
  │ if hash_W == hash_P:           │  │ remove T[i] left    │
  │   if T[i..i+m-1] == P: MATCH ✓ │◀─│ add T[i+m] right    │
  │   else: collision ✗            │  │ hash_W mod MOD      │
  └────────────────┬───────────────┘  └─────────────────────┘
                   │ slide right by 1                ▲
                   └─────────────────────────────────┘
                   │
                   ▼
              ┌─────────┐
              │ matches │   list of starting indices
              └─────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The window's hash is updated in O(1) per shift -    │
│ NOT recomputed from scratch. This is the "rolling". │
└─────────────────────────────────────────────────────┘

### 2.1 Why String Matching Is Hard

String matching appears trivial but has a well-known worst case:

```
Text:     a a a a a a a a a a a a a a a b   (n=16)
Pattern:  a a a a a a a a b                  (m=9)

Naive must check at each of the n-m+1=8 starting positions,
and each check may scan all m=9 characters before finding a mismatch.
Total comparisons: 8 × 9 = 72  →  O(n*m)

For large inputs (n=10^6, m=500): 500,000,000 comparisons — too slow!
```

### 2.2 Rolling Hash Intuition

The key insight: if we could compare P against a window of T in O(1) instead of O(m), we'd get O(n) total.

We can't compare characters in O(1), but we CAN compare **hash values** in O(1). If the hashes differ, the strings definitely differ. If they match, we verify (rare if hash is good).

```
Sliding window of width m across T:
                    ┌───┐
T: a b c x y z a b │c a│ b c ...
                    └───┘
     window moves right one character at a time.
     
For each position, we need hash(T[i..i+m-1]).
Computing from scratch: O(m) per position.
Rolling update:          O(1) per position.  ← Rabin-Karp
```

### 2.3 Polynomial Rolling Hash

Define hash of string s[0..m-1] as:

```
hash(s) = s[0]*BASE^(m-1) + s[1]*BASE^(m-2) + ... + s[m-1]*BASE^0  (mod MOD)

Think of it like a number in base BASE:
  "abc" with BASE=256 is literally the 3-digit base-256 number 'a','b','c'

Example: BASE=10, s="123"
  hash = 1*100 + 2*10 + 3*1 = 123  ← literally the number!
```

Rolling update when sliding window right by 1:

```
Old window: s[i], s[i+1], ..., s[i+m-1]
New window: s[i+1], s[i+2], ..., s[i+m]

hash_new = (hash_old - s[i] * BASE^(m-1)) * BASE + s[i+m]
            ↑ remove contribution              ↑ add new rightmost char
              of leftmost char

Why this works (algebraically):
  hash_old = s[i]*B^(m-1) + s[i+1]*B^(m-2) + ... + s[i+m-1]*B^0

  hash_old - s[i]*B^(m-1) = s[i+1]*B^(m-2) + ... + s[i+m-1]*B^0

  (...) * B = s[i+1]*B^(m-1) + ... + s[i+m-1]*B^1

  (...) * B + s[i+m] = s[i+1]*B^(m-1) + ... + s[i+m-1]*B^1 + s[i+m]*B^0
                     = hash(s[i+1..i+m])  ✓
```

---

## 3. Visual Walkthrough

### 3.0 State-Evolution: Rolling Hash Window Sliding Across Text

```
T = "abcabc"   P = "abc"  (m=3, BASE=31, MOD=10^9+7)
hash(P) = 96354     HIGH_POW = 31^2 = 961

┌──────┬─────────────────────────┬──────────┬─────────┐
│ Step │ Window cursor over text │ hash_W   │ Verdict │
├──────┼─────────────────────────┼──────────┼─────────┤
│ i=0  │ ▶a  b  c  a  b  c       │  96354   │ MATCH ✓ │
│      │ [a, b, c]                │          │ at 0    │
├──────┼─────────────────────────┼──────────┼─────────┤
│ i=1  │   a▶ b  c  a  b  c       │          │         │
│      │   roll: -a (97), +a (97) │          │         │
│      │   [b, c, a]              │  97344   │ ✗ skip  │
├──────┼─────────────────────────┼──────────┼─────────┤
│ i=2  │   a  b▶ c  a  b  c       │          │         │
│      │   roll: -b (98), +b (98) │          │         │
│      │   [c, a, b]              │  98244   │ ✗ skip  │
├──────┼─────────────────────────┼──────────┼─────────┤
│ i=3  │   a  b  c▶ a  b  c       │          │         │
│      │   roll: -c (99), +c (99) │          │         │
│      │   [a, b, c]              │  96354   │ MATCH ✓ │
│      │                          │          │ at 3    │
└──────┴─────────────────────────┴──────────┴─────────┘

Hash transitions visualized:
  96354 ──[roll]──▶ 97344 ──[roll]──▶ 98244 ──[roll]──▶ 96354
   ↑                                                       ↑
   └───────── cycle: hash returns to original ─────────────┘
   (because text "abc" repeats periodically)
```

### 3.0.1 Step-by-Step Trace Table (Window Slide Arithmetic)

```
┌────┬─────────┬────────────────────────────────────────┬────────┐
│ i  │ window  │ Roll computation                       │ hash_W │
├────┼─────────┼────────────────────────────────────────┼────────┤
│ 0  │ "abc"   │ initial: 97*961 + 98*31 + 99           │ 96354  │
│ 1  │ "bca"   │ (96354 - 97*961)*31 + 97 = 3137*31+97  │ 97344  │
│ 2  │ "cab"   │ (97344 - 98*961)*31 + 98 = 3166*31+98  │ 98244  │
│ 3  │ "abc"   │ (98244 - 99*961)*31 + 99 = 3105*31+99  │ 96354  │
└────┴─────────┴────────────────────────────────────────┴────────┘
```

### 3.0.2 Sequence/Timeline: Text Scan Showing Matches

```
Text: a b c a b c a b c a b d a b c
Idx:  0 1 2 3 4 5 6 7 8 9 ...    14
Pat:  a b c

Time ───────────────────────────────────────────────────────▶

i=0  [abc]                        ──▶ hash match ✓ verify ✓ MATCH
i=1   [bca]                       ──▶ hash mismatch
i=2    [cab]                      ──▶ hash mismatch
i=3     [abc]                     ──▶ hash match ✓ verify ✓ MATCH
i=4      [bca]                    ──▶ hash mismatch
i=5       [cab]                   ──▶ hash mismatch
i=6        [abc]                  ──▶ hash match ✓ verify ✓ MATCH
i=7         [bca]                 ──▶ hash mismatch
i=8          [cab]                ──▶ hash mismatch
i=9           [abd]               ──▶ hash mismatch
i=10           [bda]              ──▶ hash mismatch
i=11            [dab]             ──▶ hash mismatch
i=12             [abc]            ──▶ hash match ✓ verify ✓ MATCH

Matches reported: [0, 3, 6, 12]  ✓
Verifications:    4 (one per real match - no collisions in this case)
```

### 3.1 Naive Approach - O(|T|*|P|) Worst Case

```
T = "a a a a a a a b"   (indices 0-7)
P = "a a a a b"          (length 5)

Step 1: align at i=0
  T[0..4]: a a a a a
  P[0..4]: a a a a b
           ✓ ✓ ✓ ✓ ✗   ← fail at position 4
  
Step 2: align at i=1
  T[1..5]: a a a a a
  P[0..4]: a a a a b
           ✓ ✓ ✓ ✓ ✗   ← fail at position 4

Step 3: align at i=2
  T[2..6]: a a a a a
  P[0..4]: a a a a b
           ✓ ✓ ✓ ✓ ✗   ← fail at position 4

Step 4: align at i=3 (= n-m = 8-5 = 3)
  T[3..7]: a a a a b
  P[0..4]: a a a a b
           ✓ ✓ ✓ ✓ ✓   ← MATCH at index 3

Total char comparisons: 4+4+4+5 = 17  (≈ n*m/2 for this case)
Asymptotic worst case:  O(n*m)
```

### 3.2 Rolling Hash — Sliding Window Visualization

```
T = "abcabcabc"   (n=9)
P = "abc"          (m=3)
BASE=31, MOD=10^9+7

Pre-compute: hash(P) = ord('a')*31^2 + ord('b')*31 + ord('c')
                     = 97*961 + 98*31 + 99
                     = 93217 + 3038 + 99
                     = 96354

HIGH_POW = BASE^(m-1) = 31^2 = 961 (precomputed, used to remove leftmost)

Window slides:
  ┌─────────────────────────────────────────────────────┐
  │ i=0: window covers T[0..2] = "abc"                  │
  │                                                     │
  │   a  b  c  a  b  c  a  b  c                         │
  │  [■  ■  ■]                   window width=3         │
  │   0  1  2  3  4  5  6  7  8                         │
  │                                                     │
  │  hash = 97*961 + 98*31 + 99 = 96354 == hash(P) ✓   │
  │  Verify: T[0..2]=="abc"=="abc" → MATCH at 0         │
  └─────────────────────────────────────────────────────┘
  
  ┌─────────────────────────────────────────────────────┐
  │ i=1: slide right, window covers T[1..3] = "bca"     │
  │                                                     │
  │   a  b  c  a  b  c  a  b  c                         │
  │     [■  ■  ■]                                       │
  │   0  1  2  3  4  5  6  7  8                         │
  │                                                     │
  │  Remove 'a' (T[0]=97), add 'a' (T[3]=97):          │
  │  hash = (96354 - 97*961) * 31 + 97   mod MOD        │
  │       = (96354 - 93217) * 31 + 97                   │
  │       = 3137 * 31 + 97                              │
  │       = 97247 + 97 = 97344                          │
  │                                                     │
  │  97344 ≠ 96354 → skip (no verify needed)            │
  └─────────────────────────────────────────────────────┘
  
  ┌─────────────────────────────────────────────────────┐
  │ i=2: window covers T[2..4] = "cab"                  │
  │                                                     │
  │   a  b  c  a  b  c  a  b  c                         │
  │        [■  ■  ■]                                    │
  │   0  1  2  3  4  5  6  7  8                         │
  │                                                     │
  │  Remove 'b' (T[1]=98), add 'b' (T[4]=98):          │
  │  hash = (97344 - 98*961) * 31 + 98   mod MOD        │
  │       = (97344 - 94178) * 31 + 98                   │
  │       = 3166 * 31 + 98                              │
  │       = 98146 + 98 = 98244                          │
  │                                                     │
  │  98244 ≠ 96354 → skip                               │
  └─────────────────────────────────────────────────────┘
  
  ┌─────────────────────────────────────────────────────┐
  │ i=3: window covers T[3..5] = "abc"                  │
  │                                                     │
  │   a  b  c  a  b  c  a  b  c                         │
  │           [■  ■  ■]                                 │
  │   0  1  2  3  4  5  6  7  8                         │
  │                                                     │
  │  Remove 'c' (T[2]=99), add 'c' (T[5]=99):          │
  │  hash = (98244 - 99*961) * 31 + 99   mod MOD        │
  │       = (98244 - 95139) * 31 + 99                   │
  │       = 3105 * 31 + 99                              │
  │       = 96255 + 99 = 96354                          │
  │                                                     │
  │  96354 == hash(P) ✓                                 │
  │  Verify: T[3..5]=="abc"=="abc" → MATCH at 3         │
  └─────────────────────────────────────────────────────┘
  
  (i=4,5: hashes differ — skip)
  
  i=6: MATCH at 6  (symmetric to i=0,3)
  
Result: matches at indices [0, 3, 6]
```

### 3.3 DEFLATE-Specific Hash (`UPDATE_HASH`)

```c
// From zlib deflate.c:
// hash_shift = 5
// hash_mask  = 0x7FFF  (= 32767, 15 bits)
//
// UPDATE_HASH(s, h, c):
//   h = ((h << hash_shift) ^ c) & hash_mask
//   h = ((h << 5) ^ c) & 0x7FFF
```

Tracing "abcabc" through `UPDATE_HASH`:

```
Character codes: a=97, b=98, c=99

Hash state h (always 15-bit, masked after each step):

Feed 'a' (first char of first window):
  h_start = 0
  h = ((0 << 5) ^ 97) & 0x7FFF
  h = (0 ^ 97) & 32767
  h = 97 & 32767 = 97

Feed 'b' (second char):
  h = ((97 << 5) ^ 98) & 0x7FFF
  h = (3104 ^ 98) & 32767
    = 3042 & 32767
    = 3042
  
  Check: 3104 = 0b110000100000
                 98 = 0b001100010
         XOR       = 0b111100110010 = 3122? Let me recompute:
  
  97 << 5 = 3104 = 0000110000100000b
         98 =     0000000001100010b
  XOR =           0000110001000010b = 3138
  
  3138 & 0x7FFF = 3138  (well within 15 bits)
  
  So h = 3138

Feed 'c' (third char — this is the hash for the 3-byte window "abc"):
  h = ((3138 << 5) ^ 99) & 0x7FFF
    = (100416 ^ 99) & 32767
  
  100416 = 0x18840 = 0001_1000_1000_0100_0000b
       99 = 0x63   = 0000_0000_0110_0011b
  XOR    = 100419 ? Let's do it:
  
  100416 in hex = 0x18840
       99       = 0x00063
  XOR            = 0x18823 = 100387
  
  100387 & 0x7FFF:
  0x7FFF = 32767 = 0b0111_1111_1111_1111
  100387 = 0x18823 = 0b1_1000_1000_0010_0011
  & 0x7FFF:           0b0_1000_1000_0010_0011 = 0x0823 = ... 
  
  Wait, let me be more careful:
  100387 mod 32768:
  100387 / 32768 = 3 remainder 100387 - 98304 = 2083
  
  h = 2083

  So hash of "abc" window = 2083 in zlib's scheme.

Now slide to "bca": we start fresh accumulation from 'b':
  h = ((0 << 5) ^ 98) & 0x7FFF = 98
  h = ((98 << 5) ^ 99) & 0x7FFF
    = (3136 ^ 99) & 32767
    3136 = 0xC40, 99 = 0x63, XOR = 0xC23 = 3107
  h = 3107
  h = ((3107 << 5) ^ 97) & 0x7FFF
    = (99424 ^ 97) & 32767
    99424 = 0x184A0, 97 = 0x61, XOR = 0x184C1 = 99521? 
    99521 mod 32768 = 99521 - 3*32768 = 99521 - 98304 = 1217
  h = 1217

  hash("bca") = 1217 ≠ hash("abc") = 2083  ← no collision here

Why only 3-byte hash?
  zlib chose 3 bytes because:
  1. LZ77 minimum match length = 3 (standard for DEFLATE).
  2. With hash_shift=5 and 3 characters:
     - Final hash uses bits from all 3 characters.
     - Hash space 2^15 = 32768 is small but fast (fits in L1 cache).
  3. NOT a true rolling hash: zlib re-hashes from scratch at each 
     position (only feeding 3 chars into UPDATE_HASH).
     The "rolling" part is that it accumulates character by character,
     not that it can slide incrementally.
```

---

## 4. Approach & Algorithm

### Rabin-Karp Algorithm

```
rabin_karp(T, P):
  n = len(T), m = len(P)
  if m > n: return []
  
  Precompute:
    HIGH_POW = BASE^(m-1) mod MOD    // for removing leftmost char
    hash_P = polynomial_hash(P)      // hash of pattern
    hash_W = polynomial_hash(T[0:m]) // hash of first window
  
  results = []
  
  for i in range(n - m + 1):
    if hash_W == hash_P:
      if T[i:i+m] == P:              // verify to avoid false positives
        results.append(i)
    
    if i < n - m:                    // slide window right
      hash_W = (hash_W - ord(T[i]) * HIGH_POW % MOD + MOD) % MOD
      hash_W = (hash_W * BASE + ord(T[i+m])) % MOD
  
  return results

Key invariant: hash_W always equals hash(T[i..i+m-1]) at loop iteration i.
```

### Why Two Modular Hash Values Instead of One?

```
Using two independent hashes with different (BASE, MOD) pairs reduces
the collision probability from 1/MOD to 1/(MOD1 * MOD2).

Single hash: collision prob ≈ 1/10^9  per position
Double hash: collision prob ≈ 1/10^18 per position (essentially zero)

Trade-off: 2× computation for near-zero false positives.
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <stdint.h>

#define BASE   31LL
#define MOD    1000000007LL  /* 10^9 + 7, a large prime */
#define MAXN   100001

/*
 * Compute (base^exp) mod m using fast exponentiation.
 * Time: O(log exp)
 */
static long long pow_mod(long long base, long long exp, long long mod) {
    long long result = 1;
    base %= mod;
    while (exp > 0) {
        if (exp & 1) result = result * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return result;
}

/*
 * rabin_karp:
 *   Find all occurrences of pattern P in text T.
 *   Returns array of starting indices; *count = number of matches.
 *   Caller must free() the returned array.
 *
 * Algorithm:
 *   1. Compute hash(P) and hash(T[0..m-1]) from scratch.
 *   2. For each window position i:
 *        a. Compare hashes.
 *        b. If equal, verify with strcmp (handles collision).
 *        c. Roll the hash right by one character.
 *
 * Rolling update formula:
 *   hash_new = ((hash_old - T[i]*HIGH_POW) * BASE + T[i+m]) mod MOD
 */
int *rabin_karp(const char *T, const char *P, int *count) {
    int n = (int)strlen(T);
    int m = (int)strlen(P);
    *count = 0;

    if (m > n) return NULL;

    /* Allocate result array (at most n-m+1 matches) */
    int *results = (int *)malloc((size_t)(n - m + 1) * sizeof(int));
    if (!results) return NULL;

    /* Precompute BASE^(m-1) mod MOD */
    long long high_pow = pow_mod(BASE, m - 1, MOD);

    /* Compute hash(P) and hash(T[0..m-1]) */
    long long hash_p = 0, hash_w = 0;
    for (int i = 0; i < m; i++) {
        hash_p = (hash_p * BASE + (P[i] - 'a' + 1)) % MOD;
        hash_w = (hash_w * BASE + (T[i] - 'a' + 1)) % MOD;
    }
    /* Note: using (c - 'a' + 1) maps 'a'→1, ..., 'z'→26
     * This avoids the zero-value problem: "a" and "" would both hash to 0
     * if we used (c - 'a') directly.                                      */

    /* Slide window */
    for (int i = 0; i <= n - m; i++) {
        if (hash_w == hash_p) {
            /* Hash match: verify to rule out collision */
            if (strncmp(T + i, P, (size_t)m) == 0) {
                results[(*count)++] = i;
            }
        }
        /* Roll: remove T[i], add T[i+m] */
        if (i < n - m) {
            hash_w = (hash_w
                      - (long long)(T[i] - 'a' + 1) * high_pow % MOD
                      + MOD) % MOD;   /* +MOD prevents negative result */
            hash_w = (hash_w * BASE
                      + (T[i + m] - 'a' + 1)) % MOD;
        }
    }
    return results;
}

/* ── DEFLATE UPDATE_HASH ─────────────────────────────────────── */

#define HASH_SHIFT 5
#define HASH_MASK  0x7FFF   /* 15-bit hash, 32768 buckets */

/*
 * Compute the zlib 3-byte hash for the window at position `pos` in buf.
 * Returns hash value in [0, HASH_MASK].
 *
 * This mirrors deflate.c's initialization loop:
 *   h = buf[0]; UPDATE_HASH(s, h, buf[1]); UPDATE_HASH(s, h, buf[2]);
 */
unsigned int zlib_hash3(const unsigned char *buf) {
    unsigned int h = 0;
    h = (h << HASH_SHIFT) ^ buf[0];
    h = (h << HASH_SHIFT) ^ buf[1];
    h = (h << HASH_SHIFT) ^ buf[2];
    return h & HASH_MASK;
}

/* ── Demo ───────────────────────────────────────────────────── */

int main(void) {
    /* Rabin-Karp demo */
    const char *T = "abcabcabc";
    const char *P = "abc";
    int count = 0;
    int *res = rabin_karp(T, P, &count);

    printf("Text:    \"%s\"\n", T);
    printf("Pattern: \"%s\"\n", P);
    printf("Matches at: ");
    for (int i = 0; i < count; i++) printf("%d ", res[i]);
    printf("\n");
    free(res);

    /* DEFLATE hash demo */
    const unsigned char *text = (const unsigned char *)"abcabc";
    printf("\nDEFLATE UPDATE_HASH trace:\n");
    for (int i = 0; i + 2 < 6; i++) {
        printf("  hash(\"%c%c%c\") = %u\n",
               text[i], text[i+1], text[i+2],
               zlib_hash3(text + i));
    }
    return 0;
}
```

### Python Implementation (Full Rabin-Karp)

```python
"""
Rabin-Karp rolling hash substring search.
Implements the full algorithm with:
  - Polynomial rolling hash (BASE=31, MOD=10^9+7)
  - O(1) window slide
  - Collision verification
  - Double-hash variant for near-zero false positives
"""

BASE = 31
MOD  = 10**9 + 7
# For double-hashing (optional):
BASE2 = 37
MOD2  = 10**9 + 9


def poly_hash(s: str, base: int = BASE, mod: int = MOD) -> int:
    """
    Compute polynomial hash of string s:
      hash = s[0]*BASE^(m-1) + s[1]*BASE^(m-2) + ... + s[m-1]  (mod MOD)
    
    Horner's method (numerically stable, O(m)):
      hash = ((s[0]*B + s[1])*B + s[2])*B + ... + s[m-1]
    """
    h = 0
    for c in s:
        # ord(c) - ord('a') + 1  maps 'a'->1, 'b'->2, ...
        # +1 avoids hash("a...") == hash("") == 0 trap
        h = (h * base + (ord(c) - ord('a') + 1)) % mod
    return h


def rabin_karp(T: str, P: str) -> list[int]:
    """
    Find all starting indices where P occurs in T.

    Sliding window (m=len(P), visualized for T="abcabc", P="ab"):

      T: a b c a b c
         [■ ■]          i=0: hash("ab") == hash(P)? check
           [■ ■]        i=1: hash("bc")? 
             [■ ■]      i=2: hash("ca")?
               [■ ■]    i=3: hash("ab") == hash(P)? check
                 [■ ■]  i=4: hash("bc")?

    Returns list of 0-based starting indices.
    """
    n, m = len(T), len(P)
    if m == 0:
        return list(range(n + 1))  # empty pattern matches everywhere
    if m > n:
        return []

    # HIGH_POW = BASE^(m-1) mod MOD  (used to remove leftmost character)
    high_pow = pow(BASE, m - 1, MOD)

    # Compute hash(P) and hash of first window T[0..m-1]
    hash_p = poly_hash(P)
    hash_w = poly_hash(T[:m])

    results = []

    for i in range(n - m + 1):
        # Step 1: compare hashes (O(1))
        if hash_w == hash_p:
            # Step 2: verify on hash match (handles collisions)
            if T[i:i+m] == P:           # O(m) but rare
                results.append(i)

        # Step 3: roll the window right by one character
        #   Remove T[i] (leftmost), add T[i+m] (new rightmost)
        if i < n - m:
            left_val  = ord(T[i])     - ord('a') + 1
            right_val = ord(T[i + m]) - ord('a') + 1

            hash_w = (hash_w - left_val * high_pow % MOD + MOD) % MOD
            # +MOD ensures non-negative before next mod
            hash_w = (hash_w * BASE + right_val) % MOD

    return results


def rabin_karp_double_hash(T: str, P: str) -> list[int]:
    """
    Double-hash variant: maintains two independent hashes.
    Collision probability drops to ~1/10^18 per window.

    Both hashes must agree for a "hit"; only then do we verify.
    In practice, verification becomes essentially never needed.
    """
    n, m = len(T), len(P)
    if m > n:
        return []

    hp1 = pow(BASE,  m - 1, MOD)
    hp2 = pow(BASE2, m - 1, MOD2)

    def char_val(c): return ord(c) - ord('a') + 1

    # Compute both hashes for P and first window
    def init_hash(s, base, mod):
        h = 0
        for c in s: h = (h * base + char_val(c)) % mod
        return h

    hp = (init_hash(P, BASE, MOD), init_hash(P, BASE2, MOD2))
    hw = [init_hash(T[:m], BASE, MOD), init_hash(T[:m], BASE2, MOD2)]

    results = []
    for i in range(n - m + 1):
        if (hw[0], hw[1]) == hp:          # both hashes match
            if T[i:i+m] == P:             # verify (almost never needed)
                results.append(i)
        if i < n - m:
            lv = char_val(T[i])
            rv = char_val(T[i + m])
            hw[0] = (hw[0] - lv * hp1 % MOD  + MOD)  % MOD
            hw[0] = (hw[0] * BASE  + rv) % MOD
            hw[1] = (hw[1] - lv * hp2 % MOD2 + MOD2) % MOD2
            hw[1] = (hw[1] * BASE2 + rv) % MOD2
    return results


def zlib_update_hash(h: int, c: int,
                     hash_shift: int = 5,
                     hash_mask: int = 0x7FFF) -> int:
    """
    Mimics DEFLATE's UPDATE_HASH macro:
      h = ((h << hash_shift) ^ c) & hash_mask
    """
    return ((h << hash_shift) ^ c) & hash_mask


def zlib_hash3(window: bytes, pos: int,
               hash_shift: int = 5,
               hash_mask: int = 0x7FFF) -> int:
    """
    Compute the 3-byte DEFLATE hash at position `pos` in `window`.
    Equivalent to calling UPDATE_HASH 3 times.
    """
    h = 0
    h = zlib_update_hash(h, window[pos],     hash_shift, hash_mask)
    h = zlib_update_hash(h, window[pos + 1], hash_shift, hash_mask)
    h = zlib_update_hash(h, window[pos + 2], hash_shift, hash_mask)
    return h


# ── Demo ──────────────────────────────────────────────────────

if __name__ == "__main__":
    T = "abcabcabc"
    P = "abc"

    print("=" * 60)
    print(f"Text:    {T!r}")
    print(f"Pattern: {P!r}")
    print(f"Matches (single hash): {rabin_karp(T, P)}")
    print(f"Matches (double hash): {rabin_karp_double_hash(T, P)}")

    print("\nHash trace:")
    m = len(P)
    high_pow = pow(BASE, m - 1, MOD)
    h = poly_hash(T[:m])
    for i in range(len(T) - m + 1):
        window = T[i:i+m]
        match = "*** MATCH" if h == poly_hash(P) else ""
        print(f"  i={i}: hash({window!r}) = {h:10d}  {match}")
        if i < len(T) - m:
            lv = ord(T[i])     - ord('a') + 1
            rv = ord(T[i + m]) - ord('a') + 1
            h  = (h - lv * high_pow % MOD + MOD) % MOD
            h  = (h * BASE + rv) % MOD

    print("\nDEFLATE UPDATE_HASH trace on b\"abcabc\":")
    buf = b"abcabc"
    for i in range(len(buf) - 2):
        h3 = zlib_hash3(buf, i)
        print(f"  hash3('{chr(buf[i])}{chr(buf[i+1])}{chr(buf[i+2])}') "
              f"= {h3:5d} (0x{h3:04X})")
```

---

## 6. Dry Run with Multiple Examples

### Mini-Example: Tiny Text "ababab" / Pattern "ab"

```
T = "ababab"  P = "ab"   (n=6, m=2)
BASE=31, MOD=10^9+7
HIGH_POW = 31^1 = 31

hash(P) = 1*31 + 2 = 33    (using 'a'=1, 'b'=2 mapping)
hash(T[0..1]) = "ab" = 33

Slide trace:
┌────┬──────┬─────────────────────────────────┬─────────┐
│ i  │ win  │ Computation                     │ Verdict │
├────┼──────┼─────────────────────────────────┼─────────┤
│ 0  │ "ab" │ initial 33                      │ ✓ MATCH │
│ 1  │ "ba" │ (33 - 1*31)*31 + 1 = 2*31+1=63  │ ✗       │
│ 2  │ "ab" │ (63 - 2*31)*31 + 2 = 1*31+2=33  │ ✓ MATCH │
│ 3  │ "ba" │ (33 - 1*31)*31 + 1 = 63          │ ✗       │
│ 4  │ "ab" │ 33                              │ ✓ MATCH │
└────┴──────┴─────────────────────────────────┴─────────┘

Matches: [0, 2, 4]  ✓
The hash oscillates between 33 ("ab") and 63 ("ba") periodically.
```

### Edge Case: Empty Pattern / Pattern Longer Than Text / Single Char

```
EDGE A - Pattern longer than text (m > n):
  T="abc", P="abcd"
  Loop: range(n-m+1) = range(0) → never executes
  Result: [] ✓

EDGE B - Empty pattern (m=0):
  Convention varies. Common policy:
    - Return all positions [0..n] (every position is a match)
    - OR return error (depends on API contract)

EDGE C - Pattern equals text (m == n):
  T="abc", P="abc"
  Loop iterates exactly once at i=0.
  Compute initial hash; compare; verify.
  Result: [0] ✓

EDGE D - Single char (m=1):
  T="banana", P="a"
  HIGH_POW = 31^0 = 1
  Roll: hash_W = (hash_W - T[i]) * 31 + T[i+1]
        but for m=1, roll just becomes hash_W = T[i+1]
  Equivalent to a linear scan.

EDGE E - All-same character (worst case for hash distribution):
  T="aaaa...a" (n chars), P="aa..a" (m chars)
  Every window has the same hash → every position triggers verification
  Time: O(n*m) - rolling hash provides no benefit here!
  This is why competitive programming uses double hashing.

EDGE F - Hash overflow (numerical):
  Without (val + MOD) % MOD trick, subtraction can go negative
  in two's-complement, then become huge unsigned → wrong hash.
  ALWAYS add MOD before final mod to keep value non-negative.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Hash equality is necessary but NOT sufficient -     │
│ ALWAYS verify on hash match to avoid false matches  │
│ from collisions.                                    │
└─────────────────────────────────────────────────────┘

### Tradeoff Comparison: Rabin-Karp vs KMP vs Boyer-Moore vs Naive

```
┌─────────────────┬────────────┬────────────┬─────────┬──────────────┐
│ Algorithm       │ Best       │ Worst      │ Preproc.│ Best for     │
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ Naive           │ O(n)       │ O(n*m)     │ None    │ Tiny m, code │
│                 │            │            │         │ simplicity   │
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ Rabin-Karp      │ O(n+m)     │ O(n*m)     │ O(m)    │ Multi-pattern│
│ (rolling hash)  │ expected   │ pathologic │         │ same length  │
│                 │            │ inputs     │         │ Plagiarism   │
│                 │            │            │         │ detect       │
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ KMP             │ O(n+m)     │ O(n+m)     │ O(m)    │ Single pat,  │
│ (failure func)  │ guaranteed │ guaranteed │ failure │ streaming    │
│                 │            │            │ table   │ never restart│
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ Boyer-Moore     │ O(n/m)     │ O(n*m)     │ O(m+Σ)  │ Long pattern │
│ (skip table)    │ sublinear! │ rare       │         │ large alpha. │
│                 │            │            │         │ grep / find  │
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ Aho-Corasick    │ O(n+sum|P|)│ same       │ O(sum|P│ Many patterns│
│ (multi-pattern) │            │            │ + Σ)    │ IDS/AV scan  │
├─────────────────┼────────────┼────────────┼─────────┼──────────────┤
│ Z-algorithm     │ O(n+m)     │ O(n+m)     │ O(m)    │ Educational; │
│                 │            │            │         │ z-array uses │
└─────────────────┴────────────┴────────────┴─────────┴──────────────┘

Decision matrix:
  Long pattern, English text       → Boyer-Moore (BMH variant in grep)
  Streaming/networked data         → KMP (no backtracking)
  Many patterns simultaneously     → Aho-Corasick (suffix automaton)
  Same-length patterns, K≤100      → Rabin-Karp (hash set lookup)
  Sliding window over content      → Rabin (the hash itself, not search)
                                       e.g. rsync, dedup, CDN cache
```

### Example 1: "abcabcabc" searching for "abc"

```
T = "abcabcabc"  (n=9)
P = "abc"         (m=3)
BASE=31, MOD=10^9+7
HIGH_POW = 31^2 = 961

hash(P) = 97*961 + 98*31 + 99
        = 93217 + 3038 + 99 = 96354

Window trace:
┌───┬──────────┬──────────┬────────────────────────────────────────┐
│ i │ window   │  hash_W  │ action                                 │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 0 │ "abc"    │  96354   │ == hash(P) ✓ → verify → MATCH at 0    │
│   │          │          │ roll: remove 'a'(97), add 'a'(T[3]=97)│
│   │          │          │ h = (96354-97*961)*31+97               │
│   │          │          │   = (96354-93217)*31+97                │
│   │          │          │   = 3137*31+97 = 97344                 │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 1 │ "bca"    │  97344   │ ≠ hash(P) → skip                      │
│   │          │          │ roll: remove 'b'(98), add 'b'(T[4]=98)│
│   │          │          │ h = (97344-98*961)*31+98               │
│   │          │          │   = (97344-94178)*31+98                │
│   │          │          │   = 3166*31+98 = 98244                 │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 2 │ "cab"    │  98244   │ ≠ hash(P) → skip                      │
│   │          │          │ roll: remove 'c'(99), add 'c'(T[5]=99)│
│   │          │          │ h = (98244-99*961)*31+99               │
│   │          │          │   = (98244-95139)*31+99                │
│   │          │          │   = 3105*31+99 = 96354                 │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 3 │ "abc"    │  96354   │ == hash(P) ✓ → verify → MATCH at 3    │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 4 │ "bca"    │  97344   │ ≠ hash(P) → skip                      │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 5 │ "cab"    │  98244   │ ≠ hash(P) → skip                      │
├───┼──────────┼──────────┼────────────────────────────────────────┤
│ 6 │ "abc"    │  96354   │ == hash(P) ✓ → verify → MATCH at 6    │
└───┴──────────┴──────────┴────────────────────────────────────────┘

Result: [0, 3, 6]
Verifications triggered: 3 (one per actual match — no false positives here)
```

### Example 2: Hash Collision Scenario

```
Contrived example to show that collisions require verification:

T = "aaaa"   P = "bb"   (hypothetically hash("aa") == hash("bb"))
          
Even if hash("aa") == hash("bb"):
  strncmp("aa", "bb") → -1 ≠ 0   → no match reported
  
This is why verification is MANDATORY, not optional.

In practice with MOD=10^9+7:
  False positive rate ≈ 1/10^9 per window position.
  For n=10^6 positions: expected 0.001 false verifications total.
```

### Example 3: DEFLATE Hash Collision Analysis

```
All-zero input: buf = b"\x00" * 32768

hash3(buf, 0) = UPDATE_HASH(UPDATE_HASH(UPDATE_HASH(0, 0), 0), 0)
             = ((((0<<5)^0)<<5)^0)<<5)^0 & 0x7FFF
             = 0

hash3(buf, 1) = same calculation, same result = 0
hash3(buf, 2) = 0
...
hash3(buf, i) = 0  for ALL i

All 32768 positions map to bucket 0!
Hash table: bucket[0] → chain of 32768 nodes

match_finding degenerates:
  Each position must walk entire chain!
  → O(n^2) in worst case

zlib's fix: max_chain_length parameter (default: 32 or 128 depending
  on compression level). Limits chain walk even at the cost of
  missing some matches.
  
  // deflate.c: while (--chain_length != 0) { ... search chain ... }
```

---

## 7. Complexity Analysis

```
Rabin-Karp:
─────────────────────────────────────────────────────────────
Phase          Time           Notes
─────────────────────────────────────────────────────────────
Precompute     O(m)           hash(P), hash(first window), HIGH_POW
Window slide   O(n-m+1)       one O(1) roll per position
Verification   O(m) each      only on hash match
─────────────────────────────────────────────────────────────
Total (best / avg)  O(n+m)    assuming few collisions
Total (worst case)  O(n*m)    if ALL windows have matching hash
                              (pathological input + bad hash)
─────────────────────────────────────────────────────────────

Space:  O(1) extra  (no array needed, just a few variables)

Comparison:
  KMP:          O(n+m) worst case, O(n+m) build failure function
  Boyer-Moore:  O(n/m) best case, O(n*m) worst, O(m+alphabet) space
  Rabin-Karp:   O(n+m) expected, simple rolling hash
  Aho-Corasick: O(n + sum(|patterns|)) for MULTIPLE patterns

For DEFLATE specifically:
  Hash compute: O(1) per position (fixed 3-char window)
  Match search: O(chain_length) per position, chain_length ≤ 32 (capped)
  Overall:      O(n) amortized with chain length cap
```

---

## 8. Follow-up / Optimization

### Q: How to handle Unicode / arbitrary bytes?

```python
# Instead of (ord(c) - ord('a') + 1), use ord(c) directly (0-255)
# But then BASE must exceed 255 to avoid collisions between "AB" and "BA":

# "AB" = 65*BASE + 66
# "BA" = 66*BASE + 65
# These are equal only if 65*BASE + 66 ≡ 66*BASE + 65 (mod MOD)
#                          i.e.,  BASE ≡ 1 (mod MOD)
# BASE=31 << 256 is fine for ASCII range.
# For full Unicode, still fine: BASE=31, only hash values matter.
```

### Q: Double hashing vs single hashing — when to use which?

```
Application              Recommendation
──────────────────────────────────────────────────────────────────
Competitive programming  Double hash (avoids anti-hash tests)
Production search        Single hash + verify (simpler, fast enough)
Security-critical code   Don't use rolling hash at all! Use
                         cryptographic pattern matching (rare need).
DEFLATE compression      zlib's 3-byte XOR hash (fast, good enough
                         for compression — false positives just mean
                         we verify a match that isn't there, no harm)
──────────────────────────────────────────────────────────────────
```

### Q: What is the best BASE and MOD choice?

```
MOD:  Large prime.  10^9+7 and 10^9+9 are both standard.
      Must fit in long long: 2 * MOD^2 < 2^63 ≈ 9.2 * 10^18
      Check: 2 * (10^9+7)^2 = 2 * 10^18 ≈ 2*10^18 < 9.2*10^18  ✓

BASE: Should exceed the alphabet size.
      For lowercase: BASE=31 (> 26)  standard choice
      For ASCII:     BASE=131 (prime > 128)
      For bytes:     BASE=257 (prime > 256)
      
      Avoid BASE=1 (trivially: hash(s) = sum(chars) mod MOD, many collisions)
      Avoid powers of 2 (correlates with MOD if MOD is also a power of 2)
```

### Q: Multi-pattern search (find K patterns simultaneously)?

```
Naive approach: run Rabin-Karp K times → O(K * (n+m))

Better: Aho-Corasick automaton → O(n + sum(|patterns|) + matches)
  Build a trie of all patterns, add failure links.
  Walk T once through the automaton.
  Used in: grep -F, network intrusion detection, antivirus scanners.

For moderate K (say K < 100) with same-length patterns:
  Store all pattern hashes in a hash set.
  One pass through T, one roll per position, O(1) set lookup.
  → O(n + K*m) build + O(n) scan.
```

---

## 9. Connection to Production Code

### zlib `deflate.c` — LZ77 Match Finding

The complete flow in zlib's LZ77 stage:

```
For each input position i:
  1. Compute 3-byte hash: h = UPDATE_HASH(h, input[i+2])
  2. Look up hash table: prev_pos = head[h]  (most recent position with same hash)
  3. Walk chain from prev_pos: check if T[prev_pos..prev_pos+MIN_MATCH-1]
     actually equals T[i..i+MIN_MATCH-1]  (verify the match!)
  4. If verified, try to extend the match as far as possible.
  5. If match len >= MIN_MATCH (3): emit (distance, length) pair
     Else: emit literal

Hash table structure (deflate_state):
  head[h]    : most recent position with hash h       (array of 32768)
  prev[pos]  : previous position with same hash       (circular buffer)
  
  Conceptually: head[h] → pos_k → pos_{k-1} → ... → oldest_pos
                These form the "hash chain" for bucket h.
```

```c
// Simplified from deflate.c:
#define INSERT_STRING(s, str, match_head) \
    (UPDATE_HASH(s, s->ins_h, s->window[(str) + (MIN_MATCH-1)]), \
     match_head = s->prev[(str) & s->w_mask] = s->head[s->ins_h], \
     s->head[s->ins_h] = (Pos)(str))
```

This macro:
1. Updates the rolling hash `ins_h` with the new character.
2. Saves the old head of the chain into `match_head` (for searching).
3. Inserts the current position at the head of the chain.

### Real-World Rolling Hash Users

```
Application           Hash Used                       Purpose
─────────────────────────────────────────────────────────────────────
zlib/gzip             3-byte XOR hash (UPDATE_HASH)   LZ77 match finding
rsync                 Adler-32 rolling hash            Block deduplication
bup / LBFS            Rabin fingerprint               Content-defined chunking
Rabin-Karp in grep    Polynomial hash                 Multi-pattern search
Java String.hashCode  31*h + c (Horner's method)      Not rolling, but same form
PostgreSQL pg_trgm    Trigram hash                    Similarity search index
─────────────────────────────────────────────────────────────────────
```

### Rabin Fingerprinting (Content-Defined Chunking)

```
Used by rsync, bup, Perkeep for deduplication:

Instead of fixed-size blocks, split data at "fingerprint boundaries":
  if rolling_hash(window) & MASK == MAGIC:
    here is a chunk boundary

Window size typically 48 bytes; MASK chosen for desired average chunk size.
This ensures that inserting/deleting bytes only affects nearby chunks,
not all subsequent chunks (unlike fixed-size splitting).

                        ▼ boundary (hash & MASK == MAGIC)
data: ████████████████████ | █████████████ | ███████████████████
      chunk 1 (var size)     chunk 2          chunk 3

After inserting bytes in chunk 1:
      ████████████████████████ | █████████████ | ███████████████████
      chunk 1' (grew)            chunk 2 (UNCHANGED!)
```

---

*End of Q&A 13 — Rolling Hash (Rabin-Karp) Substring Search*
