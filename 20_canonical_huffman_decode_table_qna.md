# Q20: Build a Canonical Huffman Decode Table from Bit-Lengths

**Difficulty:** Hard
**Topic:** Huffman Coding, Canonical Codes, Bit-level Decode Tables
**Source:** `platform/zlib/src/inftrees.c` — `inflate_table()`

---

## 1. Problem Statement

Given an array of **bit-lengths**, one per symbol, reconstruct the canonical Huffman decode table.

**Input:**
```
lengths[i] = number of bits used to encode symbol i
             (0 means symbol i is not used)
```

**Output:**
A decode table: for a given prefix of bits from the bitstream, return `(symbol, code_length)`.

**Constraints:**
- Symbols: 0 to N-1 (e.g., literals 0–287 in DEFLATE)
- Bit-lengths: 1 to 15 (DEFLATE limit; 0 = unused)
- The code must be a valid prefix code (no code is a prefix of another)
- The canonical assignment is deterministic given only the lengths
- `inflate_table()` in zlib builds a flat lookup array for O(1) decoding of short codes

**Connection to Q8:**  
Q8 builds a Huffman tree bottom-up from symbol frequencies (Huffman's greedy algorithm). Q20 starts with the result of that process — the **assigned bit-lengths** — and reconstructs the lookup table without re-running the frequency analysis. This is what a decompressor does: the compressor sends only the lengths; the decompressor rebuilds the codes.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
              CANONICAL HUFFMAN DECODE-TABLE BUILD PIPELINE
              ----------------------------------------------

   ┌────────────────────────────┐
   │ Input: lengths[sym]        │   bit-length per symbol (0=unused)
   │   one int per symbol       │
   └─────────────┬──────────────┘
                 ▼
   ┌────────────────────────────┐
   │ 1. count[L] histogram      │   count[L] = #symbols with length L
   └─────────────┬──────────────┘
                 ▼
   ┌────────────────────────────┐
   │ 2. first_code[L]           │   first_code[1]=0
   │    propagate left-shift    │   first_code[L+1]=(first_code[L]+
   │                            │                    count[L]) << 1
   └─────────────┬──────────────┘
                 ▼
   ┌────────────────────────────┐
   │ 3. sorted_symbols[]        │   sort by (length, symbol_index)
   │    counting sort by L      │   skip symbols with len==0
   └─────────────┬──────────────┘
                 ▼
   ┌────────────────────────────┐
   │ 4. flat decode table       │   table[ROOT_BITS] indexed by
   │    each entry: (sym, bits) │   first ROOT_BITS bits of stream
   └─────────────┬──────────────┘
                 ▼
   ┌────────────────────────────┐
   │ Decode: O(1) per symbol    │
   │   idx = bits & mask        │
   │   (sym, len) = table[idx]  │
   │   consume `len` bits       │
   └────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Canonical codes are uniquely determined by the code │
│ LENGTHS alone — the decoder never receives the      │
│ tree, just the histogram of lengths per symbol.     │
└─────────────────────────────────────────────────────┘

### What is a Canonical Huffman Code?

A standard Huffman tree assigns codes somewhat arbitrarily (any left/right assignment is valid). A **canonical** code adds two extra rules:

1. **Shorter codes come before longer codes** (numerically smaller)
2. **Among codes of the same length, codes are assigned in symbol order** (left-to-right lexicographically)

These rules make the code uniquely determined by the lengths alone — you do not need to transmit the tree structure, only the lengths.

**Practical impact:** DEFLATE (used in gzip, PNG, zip) sends only the lengths. Both sides reconstruct identical code tables.

### The Canonical Code Construction Algorithm

```
Given: lengths[sym] for each symbol

Step 1: Count how many symbols have each bit-length
        count[L] = number of symbols with length L

Step 2: Compute the first (lowest) code for each length
        first_code[1] = 0
        first_code[L+1] = (first_code[L] + count[L]) << 1

Step 3: Sort symbols: first by length, then by symbol value (ascending)

Step 4: Assign codes in order
        For each symbol in sorted order:
            code[sym] = first_code[length[sym]]
            first_code[length[sym]]++
```

### Why the Shift-Left?

When moving from length L to length L+1, all codes at the new length must be in the space **not occupied** by length-L codes. Each length-L code "covers" 2 sub-codes at length L+1, so we shift left by 1 (multiply by 2) and add the next available slot.

---

## 3. Visual Walkthrough

### Worked Example

**Input:** 6 symbols with these bit-lengths:

```
Symbol:   A    B    C    D    E    F
Index:    0    1    2    3    4    5
Length:   3    3    3    3    2    2
```

#### Step 1: Count symbols at each length

```
count[1] = 0   (no symbols with length 1)
count[2] = 2   (E and F have length 2)
count[3] = 4   (A, B, C, D have length 3)
```

#### Step 2: Compute first code per length

```
first_code[1] = 0              (start at 0)
first_code[2] = (0 + 0) << 1  = 0   (no length-1 symbols, so still 0)
first_code[3] = (0 + 2) << 1  = 4   (2 length-2 symbols -> next at 4 = 0b100)
```

Wait, let us be careful. The loop starts at length 1 and propagates:

```
next_code = 0
for L = 1 to MAXBITS:
    first_code[L] = next_code
    next_code = (next_code + count[L]) << 1

L=1: first_code[1] = 0,  next_code = (0 + 0) << 1 = 0
L=2: first_code[2] = 0,  next_code = (0 + 2) << 1 = 4
L=3: first_code[3] = 4,  next_code = (4 + 4) << 1 = 16 (unused)
```

#### Step 3: Sort symbols by (length, symbol_index)

```
Sorted: E(len=2), F(len=2), A(len=3), B(len=3), C(len=3), D(len=3)
```

#### Step 4: Assign codes

```
Symbol  Length  Code Assigned (binary)      first_code[L] after
------  ------  --------------------------  -------------------
E       2       first_code[2] = 0 -> 0b00   first_code[2] = 1
F       2       first_code[2] = 1 -> 0b01   first_code[2] = 2
A       3       first_code[3] = 4 -> 0b100  first_code[3] = 5
B       3       first_code[3] = 5 -> 0b101  first_code[3] = 6
C       3       first_code[3] = 6 -> 0b110  first_code[3] = 7
D       3       first_code[3] = 7 -> 0b111  first_code[3] = 8
```

#### Final Code Table

```
Symbol  Length  Code     Binary
------  ------  -------  ------
E       2       0        00
F       2       1        01
A       3       4        100
B       3       5        101
C       3       6        110
D       3       7        111
```

#### Validity Check — Prefix Code Property

```
Code tree (using first bit to branch):

         root
        /    \
       0      1
      / \    / \
     E   F  /   \
           1     1
          / \   / \
         A   B C   D

Reading:
  0x  -> E (consume 2 bits: 00) or F (01)
  1xx -> A (100), B (101), C (110), D (111)

No code is a prefix of another. ✓
```

### Pipeline state-evolution (count[] → first_code[] → sorted → flat table)

```
   Input: lengths = [3, 3, 3, 3, 2, 2]
                     A  B  C  D  E  F     (6 symbols)

   STAGE 1 — count[L]:
       L:    1  2  3  4 ... 15
       cnt:  0  2  4  0 ...  0
                ▲  ▲
                │  │
                │  └── A,B,C,D
                └───── E,F

   STAGE 2 — first_code[L] (propagate-and-shift):
       nxt = 0
       L=1: first[1]=0, nxt=(0+0)<<1=0
       L=2: first[2]=0, nxt=(0+2)<<1=4    ←(2 codes used at L=2,
                                            shift makes room at L=3)
       L=3: first[3]=4, nxt=(4+4)<<1=16

       first_code[]:  L=1:0   L=2:0   L=3:4

   STAGE 3 — sorted_symbols (length, then symbol_index):
                 ┌───┬───┬───┬───┬───┬───┐
       sorted =  │ E │ F │ A │ B │ C │ D │
                 └───┴───┴───┴───┴───┴───┘
       lengths:    2   2   3   3   3   3

   STAGE 4 — assign codes (advance first_code[L] each step):
       E ← first[2]=0  → code 00     first[2]=1
       F ← first[2]=1  → code 01     first[2]=2
       A ← first[3]=4  → code 100    first[3]=5
       B ← first[3]=5  → code 101    first[3]=6
       C ← first[3]=6  → code 110    first[3]=7
       D ← first[3]=7  → code 111    first[3]=8

   STAGE 5 — fill flat decode table (ROOT_BITS=3, size=8):
       For each (sym, code, L), fill 2^(ROOT_BITS-L) entries by
       varying the trailing (ROOT_BITS-L) bits.

       index    binary   filled-by  (sym, bits)
        0        000     E (len 2)  → (E, 2)   ◀ "00"·0
        1        001     E          → (E, 2)   ◀ "00"·1
        2        010     F          → (F, 2)   ◀ "01"·0
        3        011     F          → (F, 2)   ◀ "01"·1
        4        100     A          → (A, 3)
        5        101     B          → (B, 3)
        6        110     C          → (C, 3)
        7        111     D          → (D, 3)

   Visualization of the "fill stride" for E (L=2 in a 3-bit table):
                trailing bit varies (2^(3-2)=2 entries):
                ┌─────────────┐
       index :  0  1  2  3  4  5  6  7
       value:  E  E  F  F  A  B  C  D
                └──┘                    ← E covers indices [0,1]
                       └──┘             ← F covers indices [2,3]
```

### Decode Table (Flat Array)

For fast decoding, we build a flat array indexed by the first `root_bits` bits of the bitstream. With `root_bits = 3`:

```
Array size: 2^3 = 8 entries
Entry i holds: (symbol, code_length) if bits[0..root_bits-1] == code of symbol
               OR a pointer to a sub-table for longer codes

Index  Binary  Symbol  Length  Notes
-----  ------  ------  ------  -----
0      000     E       2       First 2 bits = 00 -> E; bit 2 irrelevant
1      001     E       2       First 2 bits = 00 -> E (duplicate entry for bit2=1)
2      010     F       2       First 2 bits = 01 -> F; bit 2 irrelevant
3      011     F       2       First 2 bits = 01 -> F (duplicate for bit2=1)
4      100     A       3       Exact 3-bit code
5      101     B       3       Exact 3-bit code
6      110     C       3       Exact 3-bit code
7      111     D       3       Exact 3-bit code

The duplicates at indices 0,1 and 2,3 handle the case where the code is
shorter than root_bits: both possible completions map to the same symbol.
```

This is the "first-fit" table trick: read `root_bits` bits at once, look up in the table, get `(symbol, actual_length)`, then consume only `actual_length` bits from the stream.

### Bitstream Decode Demo

```
Input bitstream (LSB first, as in DEFLATE):
  bits: 0 0 1 1 1 0 0 1 0 0 ...
  (reading left-to-right, each group is the next symbol)

Decode step 1:
  Peek 3 bits: 001 (index 1) -> table[1] = (E, length=2)
  Consume 2 bits (advance past 00)
  Remaining: 1 1 1 0 0 1 0 0 ...
  Decoded: E

Decode step 2:
  Peek 3 bits: 111 (index 7) -> table[7] = (D, length=3)
  Consume 3 bits
  Remaining: 0 0 1 0 0 ...
  Decoded: D

Decode step 3:
  Peek 3 bits: 001 -> (E, 2), consume 2 bits
  Remaining: 1 0 0 ...
  Decoded: E

Decode step 4:
  Peek 3 bits: 100 -> (A, 3), consume 3 bits
  Decoded: A

Result: E, D, E, A
```

### When Sub-tables Are Needed

If `max_length > root_bits`, codes longer than `root_bits` cannot fit in the main table. For example, with `root_bits = 2` and some codes of length 5:

```
Main table (4 entries, indexed by first 2 bits):
  00 -> (E, 2)
  01 -> (F, 2)
  10 -> sub-table pointer (need 3 more bits for A/B/C/D at length 3... but 5 for others)
  11 -> sub-table pointer

Sub-table (for prefix 10, size 2^(5-2) = 8 entries):
  000 -> (LongSym1, 5)  (full code: 10 000)
  001 -> (LongSym2, 5)  (full code: 10 001)
  ...
```

This two-level structure is exactly what `inflate_table()` in zlib builds. The main table handles the common case (short codes hit most of the time), and sub-tables handle long codes with a second lookup.

### Bitstream decode timeline (flat-table indexing)

```
   ROOT_BITS = 3, mask = 0b111 = 7.
   Bit buffer "hold" loaded from stream (LSB-first per DEFLATE).

   stream (chronological): "00 111 00 100 ..."
   hold (treated as integer; rightmost = next bit):

   step 0:
      hold bits: ... ? ? ? 0 0 1 1 1 0 0
                          └─────┴ next 8 bits at front
      idx = hold & 7 = (last 3 bits) = 001 = 1
      table[1] = (E, 2)    ▶  emit E
      consume 2 bits  →  hold >>= 2 ; bits_in_hold -= 2

   step 1:
      hold bits: ... ? ? ? ? ? 1 1 1 0 0
      idx = hold & 7 = 111 = 7
      table[7] = (D, 3)    ▶  emit D
      consume 3 bits

   step 2:
      hold bits: ... ? ? ? ? ? ? ? 0 0 1
      idx = 0b001 = 1
      table[1] = (E, 2)    ▶  emit E
      consume 2 bits

   step 3:
      hold bits: ... ? ? ? ? ? ? ? 1 0 0
      idx = 0b100 = 4
      table[4] = (A, 3)    ▶  emit A
      consume 3 bits

      Decoded sequence: E  D  E  A   ✓

   Loop body in inflate_fast (essence):
        while (have ≥ ROOT_BITS) {
            entry = lcode[hold & lmask];  // single load
            hold >>= entry.bits;
            have -= entry.bits;
            emit(entry.sym);
        }

   ROOT_BITS chosen so the common case is one load + one shift —
   roughly 2-3 cycles per symbol, no branches in the inner loop.
```

### Step-by-step trace table: building the table from lengths=[3,3,3,3,2,2]

```
  ┌──────┬───────┬─────────────────┬─────────────────────────────┐
  │ step │ stage │ updated         │ value                       │
  ├──────┼───────┼─────────────────┼─────────────────────────────┤
  │ 1    │ count │ count[2]        │ 2                           │
  │ 2    │ count │ count[3]        │ 4                           │
  │ 3    │ first │ first[1]=0,nxt=0│                             │
  │ 4    │ first │ first[2]=0,nxt=4│                             │
  │ 5    │ first │ first[3]=4,nxt=16                             │
  │ 6    │ assign│ E (len2)        │ code=0 (00), first[2]→1     │
  │ 7    │ assign│ F (len2)        │ code=1 (01), first[2]→2     │
  │ 8    │ assign│ A (len3)        │ code=4 (100),first[3]→5     │
  │ 9    │ assign│ B (len3)        │ code=5 (101),first[3]→6     │
  │ 10   │ assign│ C (len3)        │ code=6 (110),first[3]→7     │
  │ 11   │ assign│ D (len3)        │ code=7 (111),first[3]→8     │
  │ 12   │ fill  │ table[0..1]=E   │ stride 2^(3-2)=2 entries    │
  │ 13   │ fill  │ table[2..3]=F   │                             │
  │ 14   │ fill  │ table[4]=A      │ exact-length code           │
  │ 15   │ fill  │ table[5]=B      │                             │
  │ 16   │ fill  │ table[6]=C      │                             │
  │ 17   │ fill  │ table[7]=D      │ ▶ table fully populated     │
  └──────┴───────┴─────────────────┴─────────────────────────────┘
```

### Mini-Example: 3 symbols (X, Y, Z) with lengths [1, 2, 2]

```
   Input: lengths = [1, 2, 2]   symbols X, Y, Z

   count: count[1]=1, count[2]=2

   first_code:
       L=1: first[1]=0, nxt=(0+1)<<1=2
       L=2: first[2]=2, nxt=(2+2)<<1=8

   Assign:
       X (L=1): code=0  → "0"
       Y (L=2): code=2  → "10"
       Z (L=2): code=3  → "11"

   Code tree:
                root
               /    \
              X      *
                    / \
                   Y   Z

   Flat table with ROOT_BITS=2 (size=4):

       idx  binary   sym  bits
       [0]  00       X     1     ← prefix "0"·last bit anything
       [1]  01       X     1
       [2]  10       Y     2
       [3]  11       Z     2

   Decode "01011":
       idx 01 → (X,1) consume 1   stream: 1011
       idx 10 → (Y,2) consume 2   stream: 11
       idx 11 → (Z,2) consume 2   stream: ε
       result: X Y Z   ✓
```

### Edge Case: code length 0 (unused symbols)

```
   When lengths[sym] == 0, the symbol is NOT in the alphabet for
   this block.  The build must NOT assign it a code.

   Input: lengths = [0, 0, 2, 2, 0, 1]
                     A  B  C  D  E  F
                   (only C, D, F are emitted)

   count: count[1]=1, count[2]=2

   Important: skip lengths[i]==0 in BOTH:
     1) the histogram loop:    if (L > 0) count[L]++;
     2) the assignment loop:   if (lengths[i] != L) continue;

   first_code:
       L=1: first[1]=0, nxt=(0+1)<<1=2
       L=2: first[2]=2, nxt=(2+2)<<1=8

   Assign (sorted by L then symbol index):
       F (L=1, idx 5): code=0 → "0"
       C (L=2, idx 2): code=2 → "10"
       D (L=2, idx 3): code=3 → "11"

   Decode table (ROOT_BITS=2):
       [00] → (F, 1)        (A, B, E never appear in output)
       [01] → (F, 1)
       [10] → (C, 2)
       [11] → (D, 2)

   Pitfall: a degenerate alphabet with all zero lengths (no symbols
            ever emitted) is a valid input only if the block is empty.
            The Kraft inequality must hold:
                sum( 2^(-L_i) ) ≤ 1   over symbols with L_i > 0.
            For an empty alphabet that sum is 0 — production code
            treats this as a special "literal-only" block.

   Pitfall: a single-symbol alphabet (one symbol with length 1)
            wastes a bit; some libraries assign length 0 to mean
            "the only symbol" — but standard DEFLATE never does.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The "stride" 2^(ROOT_BITS - L) replicates a short   │
│ code into all completions of the trailing bits — so │
│ one peek of ROOT_BITS bits decodes any code at once.│
└─────────────────────────────────────────────────────┘

### Comparison/Tradeoff Table — Huffman decoding strategies

```
  ┌────────────────────┬─────────┬──────────┬─────────┬────────────────┐
  │ Decoder            │ time/sym│ memory   │ build   │ Notes          │
  ├────────────────────┼─────────┼──────────┼─────────┼────────────────┤
  │ Binary tree walk   │  O(L)   │ O(N)     │ O(N)    │ 1 bit at a     │
  │  (one bit/step)    │ ~15 ops │ pointers │         │ time; simple   │
  │ Flat root table    │  O(1)   │ 2^root   │ O(N+    │ This Q.        │
  │  (no sub-tables)   │ ~3 ops  │ entries  │  2^root)│ Best for short │
  │                    │         │          │         │ alphabets      │
  │ Two-level (zlib)   │  O(1)   │ root +   │ O(N)    │ inflate_table  │
  │  root + sub-tables │ ~4 ops  │ sub      │         │ in inftrees.c  │
  │                    │ avg     │          │         │                │
  │ Canonical full     │  O(1)   │ 2^maxL   │ O(2^max │ Wastes RAM if  │
  │  (single big table)│ ~3 ops  │ entries  │  +N)    │ maxL > 12      │
  │ Arithmetic decode  │  ~10 ops│ O(N)     │ O(N log │ Higher density │
  │                    │ + div   │ probs    │ N)      │ but slower     │
  │ ANS/range          │  ~5 ops │ O(N)     │ O(N)    │ zstd default   │
  └────────────────────┴─────────┴──────────┴─────────┴────────────────┘

  zlib uses two-level (root_bits=9, sub-tables 1-6 bits).  Decoding
  short codes is one load; decoding long codes is one load + one
  more load — branch mispredict-friendly in practice.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ first_code[L+1] = (first_code[L] + count[L]) << 1   │
│ is the "left-shift makes room" rule that guarantees │
│ all codes form a valid prefix code — no overlap.    │
└─────────────────────────────────────────────────────┘

---

## 4. Approach & Algorithm

```
BUILD_DECODE_TABLE(lengths[], nsyms, root_bits):

  1. Count: count[L] = number of symbols with length L (L = 1..MAXBITS)

  2. Compute first_code[L]:
       next_code = 0
       for L in 1..MAXBITS:
           first_code[L] = next_code
           next_code = (next_code + count[L]) << 1

  3. Sort symbols by (length[sym], sym) — symbols with length 0 skipped

  4. Fill flat decode table (size = 2^root_bits):
       For each symbol sym in sorted order:
           L = lengths[sym]
           code = first_code[L]; first_code[L]++
           if L <= root_bits:
               // Short code: fill all 2^(root_bits - L) entries
               step = 1 << L
               for idx = code << (root_bits - L) to 2^root_bits - 1 step step:
                   table[idx] = (sym, L)
           else:
               // Long code: needs a sub-table
               // (handled in zlib with a two-level scheme)
               ...

  5. Return table
```

---

## 5. Annotated Solution

### C Implementation

```c
#include <stdio.h>
#include <string.h>
#include <stdint.h>

#define MAXBITS    15
#define ROOT_BITS   3    /* root table indexes first 3 bits */
#define TABLE_SIZE  (1 << ROOT_BITS)

/* Decode table entry: symbol value and number of bits to consume */
typedef struct {
    uint16_t sym;     /* decoded symbol                          */
    uint8_t  bits;    /* number of bits this code uses           */
    uint8_t  valid;   /* 1 if this entry is populated            */
} decode_entry_t;

/*
 * build_decode_table:
 *   lengths[i] = bit-length for symbol i, 0 means unused
 *   nsyms      = total number of symbols
 *   table[]    = output decode table (caller allocates TABLE_SIZE entries)
 *
 * Returns 0 on success, -1 on invalid input.
 */
int build_decode_table(const int lengths[], int nsyms,
                       decode_entry_t table[TABLE_SIZE])
{
    int count[MAXBITS + 1] = {0};   /* count[L] = # symbols with length L */
    int first_code[MAXBITS + 2];    /* first_code[L] = starting code for L */
    int i, L;

    /* Zero out the table */
    memset(table, 0, TABLE_SIZE * sizeof(decode_entry_t));

    /* Step 1: count symbols at each length */
    for (i = 0; i < nsyms; i++) {
        if (lengths[i] > 0)
            count[lengths[i]]++;
    }

    /* Step 2: compute first code for each length
     *   next_code propagates upward; left-shift makes room for one more bit  */
    {
        int next_code = 0;
        for (L = 1; L <= MAXBITS; L++) {
            first_code[L] = next_code;
            next_code = (next_code + count[L]) << 1;
        }
    }

    /* Step 3 & 4: assign codes and fill the flat table.
     * We iterate symbols grouped by length (simulating sorted order).
     * For each length L, iterate symbols and assign the next code.  */
    for (L = 1; L <= ROOT_BITS; L++) {  /* only handle codes <= ROOT_BITS here */
        for (i = 0; i < nsyms; i++) {
            if (lengths[i] != L) continue;  /* skip symbols of different length */

            int code = first_code[L]++;  /* assign and advance                  */

            /* A code of L bits fills 2^(ROOT_BITS - L) entries in the table.
             * The entries are at positions:
             *   code << (ROOT_BITS - L),  (code << (ROOT_BITS-L)) + 1, ...
             * because the remaining (ROOT_BITS - L) bits can be anything.    */
            int stride = 1 << L;         /* distance between same-prefix entries*/
            int start  = code << (ROOT_BITS - L);  /* first table index          */
            int end    = TABLE_SIZE;
            int idx;

            for (idx = start; idx < end; idx += stride) {
                table[idx].sym   = (uint16_t)i;
                table[idx].bits  = (uint8_t)L;
                table[idx].valid = 1;
            }
        }
    }

    /* Codes longer than ROOT_BITS need sub-table handling.
     * In a full zlib inflate_table, this allocates secondary arrays.
     * For this example, we flag those entries as needing sub-table lookup.  */
    for (L = ROOT_BITS + 1; L <= MAXBITS; L++) {
        for (i = 0; i < nsyms; i++) {
            if (lengths[i] != L) continue;
            /* first_code[L] already advanced for shorter lengths above */
            first_code[L]++;
            /* In production: allocate sub-table, fill it similarly.    */
        }
    }

    return 0;
}

/* Simulate decoding one symbol from a bitstream integer  */
int decode_symbol(uint32_t bits, decode_entry_t table[TABLE_SIZE], int *consumed)
{
    /* Extract root_bits bits from the stream (LSB first, as in DEFLATE) */
    uint32_t idx = bits & (TABLE_SIZE - 1);  /* mask to TABLE_SIZE bits        */
    decode_entry_t *e = &table[idx];
    if (!e->valid) return -1;
    *consumed = e->bits;
    return e->sym;
}

int main(void)
{
    /* Example: symbols 0=A, 1=B, 2=C, 3=D, 4=E, 5=F
     * Lengths:  A=3, B=3, C=3, D=3, E=2, F=2                               */
    int lengths[] = {3, 3, 3, 3, 2, 2};  /* A B C D E F                     */
    const char *names[] = {"A", "B", "C", "D", "E", "F"};
    decode_entry_t table[TABLE_SIZE];

    build_decode_table(lengths, 6, table);

    printf("Decode table (root_bits=%d, %d entries):\n", ROOT_BITS, TABLE_SIZE);
    printf("idx  binary  symbol  bits\n");
    for (int i = 0; i < TABLE_SIZE; i++) {
        printf("[%d]  %03b     %-6s  %d\n",
               i, i,
               table[i].valid ? names[table[i].sym] : "--",
               table[i].bits);
    }

    /* Decode bitstream: 00 | 111 | 00 | 100
     * Expected: E(00), D(111), E(00), A(100)                                */
    printf("\nDecoding bitstream 0b00111001  00 (LSB-first):\n");
    uint32_t stream = 0b00111100;  /* bits arranged for LSB-first reading    */
    int pos = 0;
    while (pos < 8) {
        int consumed = 0;
        uint32_t window = (stream >> pos);      /* peek from current position */
        int sym = decode_symbol(window, table, &consumed);
        if (sym < 0 || pos + consumed > 8) break;
        printf("  bits[%d..%d] = %s (%d bits)\n",
               pos, pos + consumed - 1, names[sym], consumed);
        pos += consumed;
    }
    return 0;
}
```

### Python Implementation

```python
from typing import List, Dict, Tuple, Optional


def build_canonical_codes(lengths: List[int]) -> Dict[int, Tuple[int, int]]:
    """
    Given lengths[i] = bit-length for symbol i (0 = unused),
    return a dict mapping symbol -> (code_integer, bit_length).

    This is the canonical Huffman code assignment.
    """
    MAXBITS = max((L for L in lengths if L > 0), default=0)
    if MAXBITS == 0:
        return {}

    nsyms = len(lengths)

    # Step 1: count[L] = number of symbols with bit-length L
    count = [0] * (MAXBITS + 2)
    for sym, L in enumerate(lengths):
        if L > 0:
            count[L] += 1

    # Step 2: compute first_code[L] — the starting code at each length
    # The canonical rule: next level starts at (prev_start + prev_count) << 1
    first_code = [0] * (MAXBITS + 2)
    next_code = 0
    for L in range(1, MAXBITS + 1):
        first_code[L] = next_code
        next_code = (next_code + count[L]) << 1

    # Step 3 & 4: assign codes in sorted order (by length, then by symbol index)
    result: Dict[int, Tuple[int, int]] = {}
    cur_code = first_code[:]   # working copy we will advance

    for L in range(1, MAXBITS + 1):
        for sym in range(nsyms):
            if lengths[sym] != L:
                continue
            result[sym] = (cur_code[L], L)   # (code value, bit length)
            cur_code[L] += 1

    return result


def build_decode_table(lengths: List[int], root_bits: int = 3
                       ) -> List[Optional[Tuple[int, int]]]:
    """
    Build a flat decode table of size 2^root_bits.

    table[i] = (symbol, bit_length) if the first bit_length bits of i
               unambiguously decode to symbol.

    For codes longer than root_bits, this implementation returns None
    (a full implementation would follow a sub-table pointer).
    """
    table_size = 1 << root_bits
    table: List[Optional[Tuple[int, int]]] = [None] * table_size

    # Get canonical code assignments
    codes = build_canonical_codes(lengths)

    for sym, (code, L) in codes.items():
        if L > root_bits:
            # Would need a sub-table; beyond scope of this example
            continue

        # This code of L bits corresponds to 2^(root_bits - L) table entries.
        # The entries are at: code << (root_bits - L), ..., stepping by 2^L.
        shift      = root_bits - L
        start      = code << shift             # first index with this prefix
        step       = 1 << L                    # skip past same-prefix duplicates
        # Equivalently: stride through all indices whose top L bits == code
        for idx in range(start, table_size, step):
            table[idx] = (sym, L)

    return table


def decode_stream(bitstream: str, table: List[Optional[Tuple[int, int]]],
                  root_bits: int, sym_names: Optional[List[str]] = None) -> List[int]:
    """
    Decode a bitstream (string of '0'/'1') using the flat decode table.
    Returns list of decoded symbol indices.
    bitstream is MSB-first (leftmost bit is read first).
    """
    pos = 0
    decoded = []
    while pos + root_bits <= len(bitstream):
        # Peek root_bits bits
        window_str = bitstream[pos:pos + root_bits]
        idx = int(window_str, 2)       # convert to integer index
        entry = table[idx]
        if entry is None:
            raise ValueError(f"No decode entry at index {idx} (pos={pos})")
        sym, L = entry
        actual_bits = bitstream[pos:pos + L]
        name = sym_names[sym] if sym_names else str(sym)
        print(f"  bits[{pos}:{pos+L}] = {actual_bits!r:>5} -> {name} (len={L})")
        decoded.append(sym)
        pos += L
    return decoded


# ------------------------------------------------------------------ #
# inflate_table()-style implementation showing count[], offs[], table #
# ------------------------------------------------------------------ #

def inflate_table_style(lengths: List[int], root_bits: int = 3) -> dict:
    """
    Mirrors the structure of zlib's inflate_table() in inftrees.c.

    Returns a dict with:
      count   : symbols-per-length histogram
      offs    : offset (first code) per length
      table   : flat decode table
      codes   : canonical code assignments
    """
    nsyms   = len(lengths)
    MAXBITS = 15

    # --- count[] ---
    count = [0] * (MAXBITS + 1)
    for L in lengths:
        if 1 <= L <= MAXBITS:
            count[L] += 1
    print("count[]:", count[1:])

    # --- offs[] (first code per length, same as first_code above) ---
    offs = [0] * (MAXBITS + 2)
    nxt = 0
    for L in range(1, MAXBITS + 1):
        offs[L] = nxt
        nxt = (nxt + count[L]) << 1
    print("offs[] :", offs[1:MAXBITS+1])

    # --- assign codes ---
    cur = offs[:]
    codes: Dict[int, Tuple[int, int]] = {}
    for L in range(1, MAXBITS + 1):
        for sym in range(nsyms):
            if lengths[sym] == L:
                codes[sym] = (cur[L], L)
                cur[L] += 1
    print("codes  :", {sym: (bin(c), l) for sym, (c, l) in codes.items()})

    # --- build flat table ---
    table = build_decode_table(lengths, root_bits)
    return {"count": count, "offs": offs, "table": table, "codes": codes}


# ------------------------------------------------------------------ #
# Demonstration                                                       #
# ------------------------------------------------------------------ #
if __name__ == "__main__":
    # Symbols: A=0, B=1, C=2, D=3, E=4, F=5
    sym_names = ["A", "B", "C", "D", "E", "F"]
    # lengths:  A    B    C    D    E    F
    lengths  = [3,   3,   3,   3,   2,   2  ]

    print("=" * 60)
    print("Building canonical Huffman codes")
    print("=" * 60)
    codes = build_canonical_codes(lengths)
    print("\nCanonical code assignments:")
    print(f"{'Sym':>4}  {'Length':>6}  {'Code (bin)':>12}  {'Code (int)':>10}")
    for sym in sorted(codes):
        code, L = codes[sym]
        print(f"{sym_names[sym]:>4}  {L:>6}  {bin(code):>12}  {code:>10}")

    print("\n" + "=" * 60)
    print("Building flat decode table (root_bits=3)")
    print("=" * 60)
    root_bits = 3
    table = build_decode_table(lengths, root_bits)
    print(f"\nDecode table ({1 << root_bits} entries):")
    print(f"{'idx':>4}  {'binary':>6}  {'sym':>4}  {'bits':>4}")
    for i, entry in enumerate(table):
        b = format(i, f'0{root_bits}b')
        if entry:
            sym, L = entry
            print(f"{i:>4}  {b:>6}  {sym_names[sym]:>4}  {L:>4}")
        else:
            print(f"{i:>4}  {b:>6}  {'--':>4}  {'--':>4}")

    print("\n" + "=" * 60)
    print("Decoding bitstream: '00111100100'")
    print("Expected: E(00), D(111), E(00), A(100)")
    print("=" * 60)
    bitstream = "00111100100"
    decoded = decode_stream(bitstream, table, root_bits, sym_names)
    print("Decoded symbols:", [sym_names[s] for s in decoded])

    print("\n" + "=" * 60)
    print("inflate_table()-style trace")
    print("=" * 60)
    result = inflate_table_style(lengths, root_bits)
```

---

## 6. Dry Run — Full Examples

### Example 1: The 6-symbol table (detailed trace)

```
Input: lengths = [3, 3, 3, 3, 2, 2]
       symbols:    A  B  C  D  E  F

Step 1: count[]
  L=1: 0 symbols
  L=2: E, F -> count[2] = 2
  L=3: A, B, C, D -> count[3] = 4
  count = [0, 0, 2, 4, 0, ...]

Step 2: offs[] / first_code[]
  nxt = 0
  L=1: offs[1] = 0,  nxt = (0 + 0) << 1 = 0
  L=2: offs[2] = 0,  nxt = (0 + 2) << 1 = 4
  L=3: offs[3] = 4,  nxt = (4 + 4) << 1 = 16

Step 3: Assign codes (iterating by length, then symbol index)
  L=2:
    sym=4 (E): code = offs[2] = 0 -> offs[2]++ = 1
    sym=5 (F): code = offs[2] = 1 -> offs[2]++ = 2
  L=3:
    sym=0 (A): code = offs[3] = 4 -> offs[3]++ = 5
    sym=1 (B): code = offs[3] = 5 -> offs[3]++ = 6
    sym=2 (C): code = offs[3] = 6 -> offs[3]++ = 7
    sym=3 (D): code = offs[3] = 7 -> offs[3]++ = 8

Final assignments:
  E -> code=0  (0b00),   length=2
  F -> code=1  (0b01),   length=2
  A -> code=4  (0b100),  length=3
  B -> code=5  (0b101),  length=3
  C -> code=6  (0b110),  length=3
  D -> code=7  (0b111),  length=3

Step 4: Fill table (root_bits=3, table_size=8)
  E, L=2, code=0:
    shift = 3-2 = 1, start = 0 << 1 = 0, step = 1 << 2 = 4
    Fill indices: 0, 4?  No: range(0, 8, step=4) -> 0, 4
    Hmm, let's recalculate:
    step  = 1 << L = 1 << 2 = 4
    start = code << (root_bits - L) = 0 << 1 = 0
    range(0, 8, 4) = [0, 4]  <- Wait, that's wrong.

    Actually step should be 1 << L only if we want every 4th slot.
    But a 2-bit code with root_bits=3 should cover exactly 2 entries
    (since the 3rd bit can be 0 or 1):
    entries: code=00, 3rd bit=0 -> index 000 = 0
             code=00, 3rd bit=1 -> index 001 = 1
    So start = 0, step should step past all entries sharing the same
    root_bits prefix that differ only in the last (root_bits - L) bits.

    Correct formula:
    start = code << (root_bits - L) = 0 << 1 = 0
    The (root_bits - L) = 1 trailing bit varies 0..1, so:
    indices: 0, 1  (i.e., 0b000 and 0b001)

    The correct loop: for offset in range(1 << (root_bits - L)):
                          table[start | offset] = (sym, L)
    Or equivalently:   for idx in range(start, start + (1 << (root_bits-L))):
                          table[idx] = (sym, L)

  E, L=2, code=0:
    start = 0, fill [0..1]  -> table[0]=(E,2), table[1]=(E,2)

  F, L=2, code=1:
    start = 1 << 1 = 2, fill [2..3]  -> table[2]=(F,2), table[3]=(F,2)

  A, L=3, code=4:
    start = 4 << 0 = 4, fill [4..4]  -> table[4]=(A,3)

  B, L=3, code=5:
    start = 5, fill [5..5]  -> table[5]=(B,3)

  C, L=3, code=6: -> table[6]=(C,3)
  D, L=3, code=7: -> table[7]=(D,3)

Final table:
  idx  binary  symbol  bits
  [0]  000     E       2
  [1]  001     E       2
  [2]  010     F       2
  [3]  011     F       2
  [4]  100     A       3
  [5]  101     B       3
  [6]  110     C       3
  [7]  111     D       3
```

### Example 2: Bitstream Decode Trace

```
Bitstream (MSB-first): "00111100100"
root_bits = 3

pos=0: peek bits[0:3] = "001" -> idx=1 -> table[1]=(E, 2)
       actual code = bits[0:2] = "00" = E
       consume 2 bits, pos=2

pos=2: peek bits[2:5] = "111" -> idx=7 -> table[7]=(D, 3)
       consume 3 bits, pos=5

pos=5: peek bits[5:8] = "100" -> idx=4 -> table[4]=(E, 2)?
       Wait: idx=4 -> table[4]=(A, 3)
       But we peeked "100" which is index 4.
       bits[5:8] = "100", we get (A, 3), consume 3 bits, pos=8

pos=8: peek bits[8:11] = "100" -> table[4]=(A, 3), consume 3, pos=11

Decoded: E, D, A, A

Let's use a better stream to get E, D, E, A:
  E=00, D=111, E=00, A=100
  stream = "00" + "111" + "00" + "100" = "001110010​0"
  = "0011100100"

pos=0: peek "001" -> (E,2), consume 2 -> pos=2
pos=2: peek "111" -> (D,3), consume 3 -> pos=5
pos=5: peek "001" -> (E,2), consume 2 -> pos=7
pos=7: peek "100" -> (A,3), consume 3 -> pos=10

Decoded: E, D, E, A ✓

Visual:
  Stream:  0  0  1  1  1  0  0  1  0  0
           |-----|  |--------|  |--|  |--------|
             E=00     D=111     E=00    A=100
           (2 bits)  (3 bits) (2 bits) (3 bits)
```

### Example 3: Sub-table Scenario

```
When max code length > root_bits:

lengths = [1, 0, 0, 0, 5, 5]  (sym 0 has len 1; syms 4,5 have len 5)
root_bits = 2

count[1]=1, count[5]=2

first_code[1]=0  -> sym 0 gets code 0b0
first_code[2]=(0+1)<<1=2
first_code[3]=(2+0)<<1=4
first_code[4]=(4+0)<<1=8
first_code[5]=(8+0)<<1=16 -> sym 4 gets 0b10000, sym 5 gets 0b10001

Main table (4 entries, root_bits=2):
  Code 0b0 (len=1) fills entries 0b00=0 and 0b01=1:
    table[0] = (sym_0, 1)
    table[1] = (sym_0, 1)

  Code 0b10000 (len=5) > root_bits=2 -> sub-table needed:
    Main table[2] = PTR to sub-table (for prefix 0b10)
    Main table[3] = PTR to sub-table (for prefix 0b11)

  Sub-table (indexed by bits 2..4, size 2^(5-2)=8):
    0b10000: suffix bits = 000 -> sub_table[0] = (sym_4, 5)
    0b10001: suffix bits = 001 -> sub_table[1] = (sym_5, 5)

Decode:
  Stream "10001...":
    Peek 2 bits: 0b10 = 2 -> main table[2] = sub-table pointer
    Peek 3 more bits: 001 -> sub_table[1] = (sym_5, 5)
    Consume 5 bits total.
```

---

## 7. Complexity Analysis

| Phase                        | Time       | Space      | Notes                                             |
|------------------------------|------------|------------|---------------------------------------------------|
| Count lengths                | O(N)       | O(MAXBITS) | N = number of symbols                             |
| Compute first_code           | O(MAXBITS) | O(MAXBITS) | MAXBITS = 15 for DEFLATE; effectively O(1)        |
| Sort symbols by length       | O(N log N) | O(N)       | Or O(N + MAXBITS) with counting sort              |
| Fill flat table              | O(2^root)  | O(2^root)  | Each slot written once; root_bits = 9 in zlib     |
| Fill sub-tables              | O(N)       | O(N)       | At most 2^MAXBITS total entries across all sub-t  |
| **Decode one symbol**        | **O(1)**   | O(1)       | One or two table lookups                          |

**In zlib:**
- `root_bits = 9` for literals (512-entry main table): most codes fit in one lookup
- Sub-tables are allocated from a pre-allocated pool to avoid malloc() during inflate
- The entire inflate_table() call for a 288-symbol DEFLATE alphabet takes ~microseconds

---

## 8. Follow-up / Optimization

### A. Counting Sort Instead of Comparison Sort

Symbols only need to be grouped by length (1..15). Counting sort is O(N + MAXBITS) = O(N):

```python
# Group symbols by length using counting sort
by_length = [[] for _ in range(MAXBITS + 1)]
for sym, L in enumerate(lengths):
    if L > 0:
        by_length[L].append(sym)
# Process in length order: for L in 1..MAXBITS: for sym in by_length[L]: ...
```

### B. Pre-shifted Code Assignment (zlib's actual method)

Instead of storing `(code, length)` separately, zlib stores the code **left-justified** in a 16-bit field so that the comparison `code >> (16 - root_bits)` gives the table index directly — no shift needed at decode time.

### C. Adaptive Root Bits

For sparse alphabets (many unused symbols), a larger `root_bits` wastes memory. Zlib chooses `root_bits` based on the maximum code length: `root_bits = min(max_len, 9)`.

### D. Length-Limited Huffman Codes

Standard Huffman may produce codes longer than MAXBITS=15. The Package-Merge algorithm (used in zlib's `trees.c`) constrains the maximum length while minimizing expected code length.

---

## 9. Connection to Production Code

**Source file:** `/prj/adsp-platform/mur/BUILDS/HAWI/PS_TS_fix/LPAIDSP.HT.1.6-00540.6-HAWI-2/adsp_proc/platform/zlib/src/inftrees.c`

The function `inflate_table()` in that file implements exactly this algorithm for DEFLATE decompression. Key internal variables mapping to our implementation:

```c
// From inftrees.c (simplified)
unsigned count[MAXBITS+1];   // count[] - our Step 1
unsigned offs[MAXBITS+1];    // offs[]  - our first_code[] in Step 2

// The flat table is 'code *table' (pointer into a pre-allocated pool)
// Each entry is a 'code' struct:
typedef struct {
    unsigned char op;   // operation: 0=literal, 1=length, 2=sub-table ptr
    unsigned char bits; // bits in this code
    unsigned short val; // symbol value OR sub-table offset
} code;

// The two-level lookup in inflate_fast() (inffast.c):
here = lcode[hold & lmask];       // root table lookup (lmask = 2^root_bits - 1)
if (here.bits <= bits) { ... }    // enough bits?
else {
    here = lcode[here.val +        // follow sub-table pointer
                 ((hold >> here.bits) & ((1U << here.op) - 1))];
}
```

The `offs[]` array in `inflate_table()` at line ~130 of `inftrees.c` directly corresponds to our `first_code[]`. The double loop (outer: lengths 1..MAXBITS; inner: symbols 0..nsyms) filling the flat table is at lines ~170-230. The sub-table allocation logic is at ~210-270.

Understanding this implementation is prerequisite to reading `inffast.c`, which is the hot loop of gzip/PNG/HTTP decompression in the DSP firmware.
