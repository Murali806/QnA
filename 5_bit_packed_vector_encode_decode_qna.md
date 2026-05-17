# File 5: Bit-Packed Boolean Vector Encoding / Decoding

**Source:** `qsh_algorithms/odp/behavioral_geofence/src/sns_odp_bgf_clustering_algo.c`
**Functions:** `encode_binary_vector()` / `decode_binary_vector()`
**Topic:** Pack a boolean array of length N into uint32_t words (LSB-first, 32 bits per word)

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

### Part A — Encoding

Given a boolean array `input[N]` (each element is 0 or 1), pack it into an array of
`uint32_t output[ceil(N/32)]` words using **LSB-first** order:

```
Bit i of the input array maps to:
  word index  = i / 32
  bit position = i % 32    (LSB = bit 0, MSB = bit 31)

Encoding rule:
  output[i/32] |= (input[i] << (i%32))
```

### Part B — Decoding

Given the packed `uint32_t input[W]` words and the original size N, reconstruct
`uint8_t output[N]`.

**Constraints:**
- 1 <= N <= 2^20
- Each input element is exactly 0 or 1
- word_size = 32 bits (uint32_t)
- The last word may be partially filled if N is not a multiple of 32

**Production constants (from `sns_odp_behavioral_geofence.h`):**
```c
#define SNS_ODP_BGF_WIFI_MAX_ID   128   // 128 WiFi AP slots
#define SNS_ODP_BGF_WWAN_MAX_ID    32   // 32  cell tower slots
#define SNS_ODP_BGF_GNSS_MAX_ID    64   // 64  GNSS feature slots
#define SNS_ODP_BGF_MAX_DIMS      224   // 128+32+64 = 224 boolean dimensions
#define SNS_ODP_BGF_ENCODING_SIZE  32   // bits per uint32_t word
#define SNS_ODP_BGF_ENCODED_DIMS    7   // ceil(224/32) = 7 words
```

---

## 2. Understanding the Problem

### Why Pack Bits?

A boolean value is logically 1 bit, but C stores it in at minimum 1 byte (8 bits).
An array of 224 booleans therefore uses 224 bytes if stored naively.

Packed into uint32_t words, the same data fits in 7 * 4 = 28 bytes — an **8x reduction**.

```
Naive storage:
  bool array[224]  →  224 bytes  (1 byte per bool, 7 bits wasted per element)

Packed storage:
  uint32_t word[7] →   28 bytes  (32 bools per word, 0 bits wasted)
```

This matters for:
- Memory-constrained embedded systems (ADSP sensor processor)
- Network bandwidth when transmitting presence vectors to the cloud
- Cache efficiency (7 cache words vs 224 bytes possibly spanning 4+ cache lines)

### The Bit Layout

Think of each `uint32_t` word as 32 individual bit slots, numbered 0 to 31:

```
  uint32_t word (32 bits):
  ┌────┬────┬────┬─────┬────┬────┬────┬────┐
  │b31 │b30 │b29 │ ... │ b3 │ b2 │ b1 │ b0 │
  └────┴────┴────┴─────┴────┴────┴────┴────┘
  MSB                                    LSB

  b0 is the LEAST SIGNIFICANT BIT (2^0 = 1)
  b31 is the MOST SIGNIFICANT BIT (2^31)
```

**LSB-first** means: the first boolean in the array goes into bit 0 (the LSB).

### The Mapping

```
Input index i  →  word[i/32], bit position (i%32)

i=0  → word[0], bit 0   (value 0x00000001 if set)
i=1  → word[0], bit 1   (value 0x00000002 if set)
i=2  → word[0], bit 2   (value 0x00000004 if set)
...
i=31 → word[0], bit 31  (value 0x80000000 if set)
i=32 → word[1], bit 0   (value 0x00000001 in word[1])
i=33 → word[1], bit 1
...
i=63 → word[1], bit 31
i=64 → word[2], bit 0
...
```

### Big-Picture Flow

```
   ┌──────────────────┐    ┌────────────────────────┐    ┌──────────────────┐
   │  ENCODE          │    │  for each input bit i: │    │  packed words    │
   │  bool[N]         │───▶│   w = i / 32           │───▶│  uint32_t[ceil   │
   │  (one byte each) │    │   b = i % 32           │    │   (N/32)]        │
   │                  │    │   out[w] |= bit << b   │    │  ~8x smaller     │
   └──────────────────┘    └────────────────────────┘    └────────┬─────────┘
                                                                  │
                                                                  ▼ wire/store
   ┌──────────────────┐    ┌────────────────────────┐    ┌──────────────────┐
   │  DECODE          │    │  for each word, each   │    │  bool[N]         │
   │  uint32_t[W]     │◀───│  bit: shift+mask OR    │◀───│  recovered       │
   │  N target size   │    │  subtract powers-of-2  │    │  (idempotent     │
   │                  │    │   (production)         │    │   roundtrip)     │
   └──────────────────┘    └────────────────────────┘    └──────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The whole pattern is one mantra:                    │
│   word = i / BITS,  bit = i % BITS                  │
│ — bitboards, Bloom filters, fd_set, IPv6 masks,     │
│ all use this same pair of lines.                    │
└─────────────────────────────────────────────────────┘
```

### State-Evolution Snapshot — encoding [1,0,1,1,0,1,0,0]

```
out[0] starts:  0000 0000

After i=0 (1):  0000 0001    after i=1 (0):  0000 0001  (no-op)
                       ▲                            ▲
                    bit 0 set                    no change

After i=2 (1):  0000 0101    after i=3 (1):  0000 1101
                     ▲                          ▲
                  bit 2 set                  bit 3 set

After i=4 (0):  0000 1101    after i=5 (1):  0010 1101
                (no-op)                       ▲
                                           bit 5 set

After i=6 (0):  0010 1101    after i=7 (0):  0010 1101
                                              = 0x2D  ✓
```

### Iteration Trace Table — encode [1,0,1,1,0,1,0,0]

```
┌──────┬─────┬───────────┬───────┬──────┬──────────────┬─────────────────┐
│ iter │  i  │ input[i]  │ w=i/8 │ b=i%8│ contribution │ out[0] running  │
├──────┼─────┼───────────┼───────┼──────┼──────────────┼─────────────────┤
│  1   │  0  │    1      │   0   │  0   │ 0x01         │ 0x01 = 00000001 │
│  2   │  1  │    0      │   0   │  1   │ 0x00 (skip)  │ 0x01 = 00000001 │
│  3   │  2  │    1      │   0   │  2   │ 0x04         │ 0x05 = 00000101 │
│  4   │  3  │    1      │   0   │  3   │ 0x08         │ 0x0D = 00001101 │
│  5   │  4  │    0      │   0   │  4   │ 0x00 (skip)  │ 0x0D            │
│  6   │  5  │    1      │   0   │  5   │ 0x20         │ 0x2D = 00101101 │
│  7   │  6  │    0      │   0   │  6   │ 0x00 (skip)  │ 0x2D            │
│  8   │  7  │    0      │   0   │  7   │ 0x00 (skip)  │ 0x2D ✓          │
└──────┴─────┴───────────┴───────┴──────┴──────────────┴─────────────────┘
```

---

## 3. Visual Walkthrough

We use **word_size=8** (imagine uint8_t instead of uint32_t) for diagram clarity.
The real code uses word_size=32.

### Input

```
input = [1, 0, 1, 1, 0, 1, 0, 0,    1, 1, 0, 0, 1, 0, 1, 1]
index:   0  1  2  3  4  5  6  7     8  9  10 11 12 13 14 15
         ←─── belongs to word[0] ──→  ←──── belongs to word[1] ───→
```

### Encoding Step by Step (word[0], bits 0..7)

For each input bit, we compute `(1 << (i % 8))` and OR it into the word:

```
i=0: input[0]=1 → (1<<0)=0b00000001 → word[0] |= 0b00000001
i=1: input[1]=0 → skip (0 contribution)
i=2: input[2]=1 → (1<<2)=0b00000100 → word[0] |= 0b00000100
i=3: input[3]=1 → (1<<3)=0b00001000 → word[0] |= 0b00001000
i=4: input[4]=0 → skip
i=5: input[5]=1 → (1<<5)=0b00100000 → word[0] |= 0b00100000
i=6: input[6]=0 → skip
i=7: input[7]=0 → skip

Final word[0]:
  bit7 bit6 bit5 bit4 bit3 bit2 bit1 bit0
    0    0    1    0    1    1    0    1
  = 0b00101101 = 0x2D = 45 (decimal)
```

Accumulation trace:

```
Start:      0b00000000
After i=0:  0b00000001   (set bit 0)
After i=2:  0b00000101   (set bit 2)
After i=3:  0b00001101   (set bit 3)
After i=5:  0b00101101   (set bit 5)
                ↑ bit 5
             ↑ bit 3
           ↑ bit 2
         ↑ bit 0
```

### Encoding Step by Step (word[1], bits 8..15)

```
i=8:  input[8]=1  → (1<<(8%8))=(1<<0)=0b00000001 → word[1] |= 0b00000001
i=9:  input[9]=1  → (1<<1)=0b00000010 → word[1] |= 0b00000010
i=10: input[10]=0 → skip
i=11: input[11]=0 → skip
i=12: input[12]=1 → (1<<4)=0b00010000 → word[1] |= 0b00010000
i=13: input[13]=0 → skip
i=14: input[14]=1 → (1<<6)=0b01000000 → word[1] |= 0b01000000
i=15: input[15]=1 → (1<<7)=0b10000000 → word[1] |= 0b10000000

Final word[1]:
  bit7 bit6 bit5 bit4 bit3 bit2 bit1 bit0
    1    1    0    1    0    0    1    1
  = 0b11010011 = 0xD3 = 211 (decimal)
```

### Final Packed Result

```
Packed output (2 bytes for N=16, word_size=8):
  ┌─────────────────────────────────────────────────────┐
  │  word[0] = 0x2D = 0b00101101                        │
  │  word[1] = 0xD3 = 0b11010011                        │
  └─────────────────────────────────────────────────────┘

Memory layout (little-endian, word_size=8):
  address: [0x00] [0x01]
  value:   [0x2D] [0xD3]
  bits:    b7..b0  b7..b0
            ↕       ↕
          inputs  inputs
          7..0    15..8
```

### Decoding — Production Method (Subtraction-Based)

The production code (`decode_binary_vector`) iterates exponents from 31 down to 0:

```c
for (exponent = 31; exponent >= 0; exponent--) {
    if (encoded_val >= (1 << exponent)) {
        output[32*word_index + exponent] = 1;
        encoded_val -= (1 << exponent);
    }
}
```

This is essentially **binary decomposition** (like converting to binary by repeated subtraction).

Walk through decoding word[0] = 0x2D = 45:

```
encoded_val = 45

exp=7: (1<<7)=128 > 45 → skip
exp=6: (1<<6)=64  > 45 → skip
exp=5: (1<<5)=32  <= 45 → output[5]=1, encoded_val = 45-32 = 13
exp=4: (1<<4)=16  > 13 → skip
exp=3: (1<<3)=8   <= 13 → output[3]=1, encoded_val = 13-8  = 5
exp=2: (1<<2)=4   <= 5  → output[2]=1, encoded_val = 5-4   = 1
exp=1: (1<<1)=2   > 1  → skip
exp=0: (1<<0)=1   <= 1  → output[0]=1, encoded_val = 1-1   = 0

Result: output[0]=1, output[2]=1, output[3]=1, output[5]=1
        (indices 1,4,6,7 remain 0)
        → [1,0,1,1,0,1,0,0] ✓ matches original bits 0..7
```

### Decoding — Simpler Shift-and-Mask Method

```c
for (bit = 0; bit < 32; bit++) {
    output[32*word_index + bit] = (word >> bit) & 1;
}
```

Walk through decoding word[0] = 0x2D = 0b00101101:

```
bit=0: (0b00101101 >> 0) & 1 = 0b00101101 & 1 = 1  → output[0]=1
bit=1: (0b00101101 >> 1) & 1 = 0b00010110 & 1 = 0  → output[1]=0
bit=2: (0b00101101 >> 2) & 1 = 0b00001011 & 1 = 1  → output[2]=1
bit=3: (0b00101101 >> 3) & 1 = 0b00000101 & 1 = 1  → output[3]=1
bit=4: (0b00101101 >> 4) & 1 = 0b00000010 & 1 = 0  → output[4]=0
bit=5: (0b00101101 >> 5) & 1 = 0b00000001 & 1 = 1  → output[5]=1
bit=6: (0b00101101 >> 6) & 1 = 0b00000000 & 1 = 0  → output[6]=0
bit=7: (0b00101101 >> 7) & 1 = 0b00000000 & 1 = 0  → output[7]=0

→ [1,0,1,1,0,1,0,0] ✓ same result, simpler code
```

---

## 4. Approach & Algorithm

### Encoding Algorithm

```
encode_binary_vector(input[N], output[ceil(N/32)]):
  1. Zero-initialize output array
  2. For i = 0 to N-1:
       a. word_index = i / 32          (which uint32_t word)
       b. bit_position = i % 32        (which bit within that word)
       c. output[word_index] |= (input[i] << bit_position)
  3. Return
```

Key insight: `(uint32_t)input[i]` is 0 or 1, so `input[i] << bit_position` produces
either 0 or a single set bit at the correct position. OR-ing it in sets that bit.

### Decoding Algorithm (Production — Subtraction)

```
decode_binary_vector(output[N], input[W], N, W):
  1. Zero-initialize output array
  2. For i = 0 to W-1:
       a. val = input[i]
       b. For exponent = 31 down to 0:
            if val >= (1 << exponent):
              output[32*i + exponent] = 1
              val -= (1 << exponent)
  3. Return
```

### Decoding Algorithm (Simpler — Shift-Mask)

```
decode_simple(output[N], input[W], N, W):
  1. For i = 0 to W-1:
       For bit = 0 to 31:
         idx = 32*i + bit
         if idx < N:
           output[idx] = (input[i] >> bit) & 1
  2. Return
```

### Edge Case: N not a multiple of 32

When N = 224, W = ceil(224/32) = 7.
- Words 0..5 are fully used (6 * 32 = 192 bits)
- Word 6 uses only bits 0..(224-192-1) = bits 0..31, but only first 32 are valid

Actually 224 = 7*32 exactly, so all words are full here.

Consider N = 250:
- W = ceil(250/32) = 8 words (need 7 full + 1 partial)
- Word 7 holds bits 224..249 = 26 bits
- Bits 26..31 of word[7] are garbage/zero (encoder left them 0)

```
N = 250 example:

word[0..6]: fully packed (32 bits each = 224 bits total)
word[7]:    partial
  ┌─────────────────────────────────────────────────────────────┐
  │ bit31 bit30 ... bit26 bit25 ... bit1 bit0                   │
  │   0     0  ...   0   valid ...  v    v                      │
  │   ↑─────────── UNUSED ──────↑  ↑── used (inputs 224..249)  │
  └─────────────────────────────────────────────────────────────┘

Decoder must guard: if (decoded_dimension < N) output[decoded_dimension] = 1;
```

The production code has exactly this guard:
```c
if(decoded_dimension < original_size) {
    output[decoded_dimension] = (uint8_t)1;
}
```

---

## 5. Annotated Solution (C and Python)

### C Implementation

```c
#include <stdint.h>
#include <string.h>

#define WORD_BITS 32u

/*
 * encode_binary_vector
 *
 * Pack a boolean uint8_t array of length N into uint32_t words.
 * Bit i of input goes to bit (i%32) of output[i/32].
 *
 * input  : boolean array [0,1,0,1,...], length original_size
 * output : packed uint32_t array, length encoded_size = ceil(N/32)
 *          MUST be zero-initialized by caller (or this function)
 */
static void encode_binary_vector(const uint32_t original_size,
                                 const uint32_t encoded_size,
                                 uint8_t *const input,
                                 uint32_t *const output)
{
    (void)encoded_size;  /* not needed; we index via original_size */

    uint32_t i;
    uint32_t exponent;          /* bit position within the word (0..31) */
    uint32_t encoded_dimension; /* word index */

    /* Defensive: zero the output so partial last word has clean high bits */
    memset(output, 0, sizeof(uint32_t) * ((original_size + 31) / 32));

    for(i = 0; i < original_size; i++)
    {
        /* Which bit position within a 32-bit word? */
        exponent = i % WORD_BITS;

        /* Which word does this bit belong to? */
        /* Production uses float division; integer division is cleaner:     */
        encoded_dimension = i / WORD_BITS;

        /*
         * Set bit `exponent` in the target word if input[i] is 1.
         * input[i] is 0 or 1, so (uint32_t)input[i] << exponent is
         * either 0 (no change) or (1 << exponent) (sets exactly one bit).
         */
        output[encoded_dimension] |= ((uint32_t)input[i]) << exponent;
    }
}

/*
 * decode_binary_vector  (production subtraction-based approach)
 *
 * Unpack uint32_t words back to a uint8_t boolean array.
 * Uses repeated subtraction of powers of 2 (binary decomposition).
 *
 * input         : packed uint32_t words, length encoded_size
 * output        : boolean array, length original_size (must be zero-init'd)
 * original_size : N (number of booleans)
 * encoded_size  : W = ceil(N/32) (number of uint32_t words)
 */
static void decode_binary_vector(const uint32_t original_size,
                                 const uint32_t encoded_size,
                                 uint32_t *const input,
                                 uint8_t  *const output)
{
    uint32_t i;
    int32_t  exponent;          /* counts from 31 down to 0 */
    uint32_t encoded_val;       /* copy of current word, decremented */
    uint16_t decoded_dimension; /* output index = 32*i + exponent */

    /* Zero-initialize output (caller may have dirty buffer) */
    memset(output, 0, original_size);

    for(i = 0; i < encoded_size; i++)
    {
        encoded_val = input[i]; /* local copy; we destructively subtract */

        /*
         * Iterate from the highest bit (31) down to 0.
         * For each exponent, check if the corresponding power-of-2
         * is <= remaining value.  If so, that bit is set.
         *
         * This is equivalent to: bit_set = (encoded_val >> exponent) & 1
         * but uses the subtraction idiom (common in firmware).
         */
        for(exponent = (int32_t)(WORD_BITS - 1); exponent >= 0; exponent--)
        {
            if(encoded_val >= (uint32_t)(1u << exponent))
            {
                /* This bit is set; map it back to output array index */
                decoded_dimension = (uint16_t)(WORD_BITS * i + (uint32_t)exponent);

                /* Guard: only write if within original array bounds */
                if(decoded_dimension < (uint16_t)original_size)
                {
                    output[decoded_dimension] = (uint8_t)1;
                }

                /* Remove this bit's contribution so lower bits can be found */
                encoded_val -= (1u << exponent);
            }
        }
    }
}

/*
 * decode_binary_vector_simple  (simpler shift-and-mask approach)
 *
 * More readable version using (word >> bit) & 1.
 * Functionally identical to the production version.
 */
static void decode_binary_vector_simple(const uint32_t original_size,
                                        const uint32_t encoded_size,
                                        uint32_t *const input,
                                        uint8_t  *const output)
{
    uint32_t i, bit, idx;

    memset(output, 0, original_size);

    for(i = 0; i < encoded_size; i++)
    {
        for(bit = 0; bit < WORD_BITS; bit++)
        {
            idx = WORD_BITS * i + bit;

            if(idx >= original_size) break; /* partial last word */

            /*
             * Shift the bit of interest to position 0, mask off all others.
             * Result is 0 or 1.
             */
            output[idx] = (uint8_t)((input[i] >> bit) & 1u);
        }
    }
}
```

### Python Implementation

```python
def encode_binary_vector(input_bits, N=None):
    """
    Pack a boolean list into uint32_t words (LSB-first).

    Args:
        input_bits: list of 0/1 values, length N
        N: number of bits (default: len(input_bits))

    Returns:
        list of uint32_t words (Python ints, 0..2^32-1)

    Example:
        encode_binary_vector([1,0,1,1,0,1,0,0, 1,1,0,0,1,0,1,1])
        → [0x2D, 0xD3]   (using word_size=8 for this example)
    """
    if N is None:
        N = len(input_bits)

    WORD_BITS = 32
    num_words = (N + WORD_BITS - 1) // WORD_BITS  # ceil(N/32)
    output = [0] * num_words

    for i in range(N):
        word_index    = i // WORD_BITS   # which word
        bit_position  = i  % WORD_BITS   # which bit within that word

        if input_bits[i]:               # only OR if bit is 1
            output[word_index] |= (1 << bit_position)

    return output


def decode_binary_vector_production(packed_words, N):
    """
    Decode using the production subtraction-based method.
    Mimics sns_odp_bgf_clustering_algo.c: decode_binary_vector()

    Args:
        packed_words: list of uint32_t words
        N: number of booleans in the original array

    Returns:
        list of 0/1 values, length N
    """
    WORD_BITS = 32
    output = [0] * N

    for i, word in enumerate(packed_words):
        val = word  # local mutable copy

        # Iterate from MSB (bit 31) down to LSB (bit 0)
        for exponent in range(WORD_BITS - 1, -1, -1):
            power = 1 << exponent
            if val >= power:
                # This bit is set in the packed word
                decoded_idx = WORD_BITS * i + exponent

                # Guard: skip bits beyond N (partial last word)
                if decoded_idx < N:
                    output[decoded_idx] = 1

                val -= power  # subtract to "consume" this bit

    return output


def decode_binary_vector_simple(packed_words, N):
    """
    Decode using the simpler shift-and-mask method.
    Functionally identical but easier to understand.

    Args:
        packed_words: list of uint32_t words
        N: number of booleans in original array

    Returns:
        list of 0/1 values, length N
    """
    WORD_BITS = 32
    output = [0] * N

    for i, word in enumerate(packed_words):
        for bit in range(WORD_BITS):
            idx = WORD_BITS * i + bit
            if idx >= N:
                break  # partial last word guard
            output[idx] = (word >> bit) & 1

    return output


# ── Roundtrip verification ──────────────────────────────────────────────────
if __name__ == "__main__":
    import random

    # Test 1: exact multiple of 32
    N = 64
    original = [random.randint(0, 1) for _ in range(N)]
    packed   = encode_binary_vector(original, N)
    decoded1 = decode_binary_vector_production(packed, N)
    decoded2 = decode_binary_vector_simple(packed, N)
    assert original == decoded1 == decoded2, "Test 1 FAILED"
    print(f"Test 1 (N={N}): PASS")

    # Test 2: not a multiple of 32
    N = 50
    original = [random.randint(0, 1) for _ in range(N)]
    packed   = encode_binary_vector(original, N)
    decoded1 = decode_binary_vector_production(packed, N)
    decoded2 = decode_binary_vector_simple(packed, N)
    assert original == decoded1 == decoded2, "Test 2 FAILED"
    print(f"Test 2 (N={N}): PASS")

    # Test 3: production constants (N=224, W=7)
    N = 224
    original = [random.randint(0, 1) for _ in range(N)]
    packed   = encode_binary_vector(original, N)
    assert len(packed) == 7, f"Expected 7 words, got {len(packed)}"
    decoded  = decode_binary_vector_simple(packed, N)
    assert original == decoded, "Test 3 FAILED"
    print(f"Test 3 (N={N}, W=7): PASS")
```

---

## 6. Dry Run with Multiple Examples

### Mini-Example — N=4, single nibble

Smallest non-trivial case. Words are still uint32_t but only 4 bits used.

```
Input:  [1, 0, 1, 1]   (N=4, ceil(4/32)=1 word)

Encoding:
  i=0: out[0] |= 1<<0 = 0x01
  i=1: skip
  i=2: out[0] |= 1<<2 = 0x04   → out[0] = 0x05
  i=3: out[0] |= 1<<3 = 0x08   → out[0] = 0x0D

Packed: out[0] = 0x0000000D  (only bottom 4 bits used)

Decoding (shift-mask), N=4 guard:
  bit=0: (0xD>>0)&1 = 1  out[0]=1
  bit=1: (0xD>>1)&1 = 0  out[1]=0
  bit=2: (0xD>>2)&1 = 1  out[2]=1
  bit=3: (0xD>>3)&1 = 1  out[3]=1
  bit=4: idx=4 >= N=4 → BREAK   (would have read 0 anyway)

Recovered: [1,0,1,1]  ✓ roundtrip identical
```

### Example 1: Small N=8 (single word, word_size=8 for illustration)

```
Input: [1, 0, 0, 0, 0, 0, 0, 1]   (only first and last bits set)
        i=0                  i=7

Encoding:
  i=0: exponent=0, word_idx=0 → output[0] |= (1<<0) = 0b00000001
  i=7: exponent=7, word_idx=0 → output[0] |= (1<<7) = 0b10000000

  output[0] = 0b10000001 = 0x81 = 129

Packed: [0x81]

Decoding (subtraction):
  val = 0x81 = 129
  exp=7: (1<<7)=128 <= 129 → output[7]=1, val=129-128=1
  exp=6..1: 64,32,16,8,4,2 all > 1 → skip
  exp=0: (1<<0)=1  <= 1  → output[0]=1, val=0

  output = [1,0,0,0,0,0,0,1] ✓
```

### Example 2: N=10 (partial second word)

```
Input: [1,1,1,1,1,1,1,1, 1,0]   (9 ones followed by one zero)
        ─── word[0] ───  word[1]

Encoding word[0]:
  bits 0..7 all set:
  output[0] = (1<<0)|(1<<1)|(1<<2)|(1<<3)|(1<<4)|(1<<5)|(1<<6)|(1<<7)
             = 0xFF = 255

Encoding word[1]:
  i=8: exponent=0, word_idx=1 → output[1] |= (1<<0) = 1
  i=9: input[9]=0 → no contribution

  output[1] = 0b00000001 = 0x01 = 1

Packed: [0xFF, 0x01]

Bit layout of word[1]:
  bit7 bit6 bit5 bit4 bit3 bit2 bit1 bit0
    0    0    0    0    0    0    0    1
    ←────────── UNUSED ──────────→  ↑
                                  input[8]=1

Decoding word[1] with N=10 guard:
  val = 0x01 = 1
  exp=7..1: all > 1, skip
  exp=0: 1 <= 1 → decoded_idx = 8*1+0 = 8 < 10 → output[8]=1, val=0
  (no exp would set idx=9..15 since those bits are 0 anyway)

  But if input[1] were 0b11111111 (bug: garbage in high bits):
    exp=7: 128 <= 255 → decoded_idx=8*1+7=15 >= 10 → GUARD FIRES, skip
    ... (correctly skipped)

Full output: [1,1,1,1,1,1,1,1, 1,0] ✓
```

### Example 3: Production Case — WiFi AP #47 Seen

This is the real use-case: a phone detects WiFi access point #47.
We need to set bit 47 in a 128-bit WiFi presence vector.

```
N = 128 (WiFi only), W = ceil(128/32) = 4 words

Scenario: Only AP #47 is visible.
  input = [0,0,...,0, 1, 0,...,0]
           ↑46 zeros  ↑i=47  ↑80 zeros

Encoding:
  Only i=47 matters:
    word_index   = 47 / 32 = 1
    bit_position = 47 % 32 = 15

  output[0] = 0x00000000  (bits 0..31, all APs 0..31 absent)
  output[1] = (1 << 15) = 0x00008000  (bit 15 set = AP #47 present)
  output[2] = 0x00000000  (APs 64..95 absent)
  output[3] = 0x00000000  (APs 96..127 absent)

Packed: [0x00000000, 0x00008000, 0x00000000, 0x00000000]

Bit layout of output[1] = 0x00008000:
  Bit: 31  30  29  28  27  26  25  24  23  22  21  20  19  18  17  16
       0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0

  Bit: 15  14  13  12  11  10   9   8   7   6   5   4   3   2   1   0
       1   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0
       ↑
       AP #47 is present (bit 15 of word 1 = global bit 47)

Memory savings:
  Naive: bool array[128] = 128 bytes
  Packed: uint32_t[4]    =  16 bytes   (8x compression)
```

### Example 4: N=224 Full Production Roundtrip

```
N = 224 (WiFi=128 + WWAN=32 + GNSS=64)
W = 7 uint32_t words

Suppose APs seen: WiFi#3, WiFi#100, WWAN#5, GNSS#2

Bit indices in the combined vector:
  WiFi#3   → input[3]    → word[0], bit 3
  WiFi#100 → input[100]  → word[3], bit 4   (100/32=3, 100%32=4)
  WWAN#5   → input[133]  → word[4], bit 5   (128+5=133, 133/32=4, 133%32=5)
  GNSS#2   → input[162]  → word[5], bit 2   (128+32+2=162, 162/32=5, 162%32=2)

Resulting words:
  word[0] = (1<<3)            = 0x00000008
  word[1] = 0
  word[2] = 0
  word[3] = (1<<4)            = 0x00000010
  word[4] = (1<<5)            = 0x00000020
  word[5] = (1<<2)            = 0x00000004
  word[6] = 0

Packed array (7 × 4 = 28 bytes):
  [0x00000008, 0x00000000, 0x00000000,
   0x00000010, 0x00000020, 0x00000004, 0x00000000]
```

---

## 7. Complexity Analysis

### Time Complexity

| Operation   | Loop structure          | Time      |
|-------------|-------------------------|-----------|
| Encoding    | Single loop over N bits | O(N)      |
| Decoding    | W words × 32 bits       | O(W) = O(N/32) = O(N) |

Both are linear in N. The constant factor for decoding is 32 iterations per word,
but this is a compile-time constant — the loop is unrollable.

### Space Complexity

| Storage        | Naive (bool array) | Packed (uint32_t) |
|----------------|-------------------|-------------------|
| N booleans     | N bytes            | ceil(N/32) × 4 bytes |
| N=224          | 224 bytes          | 7 × 4 = 28 bytes  |
| Compression ratio | 1x              | 8x                |

### Comparison: Production vs. Simple Decoder

```
Production (subtraction):
  - Inner loop: 32 iterations, each with compare + conditional subtract
  - Branch-heavy: CPU branch predictor may mispredict sparse vectors
  - Advantage: produces the bit positions in decreasing order (MSB first)
  - Suited for: finding highest set bit first (useful in priority scan)

Simple (shift-mask):
  - Inner loop: 32 iterations, each with shift + mask + store
  - Branch-free: compiler can auto-vectorize with SIMD
  - Advantage: simpler, predictable, no conditional jumps
  - Suited for: general decoding where all bits matter equally
```

---

## 8. Follow-up / Optimization

### Q: Can encoding be done without a loop?

For a very sparse boolean vector (few 1s), you can skip the loop and directly
compute word/bit from the set positions:

```python
def encode_sparse(set_indices, N):
    """Encode when only a few bits are set (sparse vector)."""
    W = (N + 31) // 32
    output = [0] * W
    for idx in set_indices:           # only iterate over set positions
        output[idx // 32] |= 1 << (idx % 32)
    return output
```

For the WiFi use-case, you often have only 5-15 visible APs out of 128,
so sparse encoding runs 10-30x faster than encoding all 128 bits.

### Q: Can we use SIMD to speed up encoding?

Yes. On ARM (the ADSP processor uses Hexagon, similar concept), you can load
8 booleans at a time and use a bit-pack instruction. In standard C:

```c
/* Process 8 booleans at once by multiplying with bit positions */
uint8_t pack8(uint8_t *b) {
    return b[0]|(b[1]<<1)|(b[2]<<2)|(b[3]<<3)|
           b[4]<<4)|(b[5]<<5)|(b[6]<<6)|(b[7]<<7);
}
```

On Hexagon DSP, `vpackeb` instructions pack 8 booleans per cycle.

### Q: What is the difference between LSB-first and MSB-first?

```
Input: [1,0,1,0,0,0,0,0]  (only bits 0 and 2 set)

LSB-first (production code):
  word = (1<<0)|(1<<2) = 0b00000101 = 5
  bit 0 of word = input[0] = 1  ← first input → lowest bit

MSB-first:
  word = (1<<7)|(1<<5) = 0b10100000 = 160
  bit 7 of word = input[0] = 1  ← first input → highest bit
```

LSB-first is more common in little-endian systems and in this production code.

### Q: What about using `__builtin_ctz` / `__builtin_clz` for decode?

For sparse bit extraction, use `__builtin_ctz` (count trailing zeros):

```c
void decode_sparse(uint32_t *words, uint32_t W, uint32_t N,
                   uint32_t *out_indices, uint32_t *out_count) {
    uint32_t count = 0;
    for (uint32_t i = 0; i < W; i++) {
        uint32_t w = words[i];
        while (w) {
            int bit = __builtin_ctz(w);  /* position of lowest set bit */
            uint32_t idx = 32*i + bit;
            if (idx < N) out_indices[count++] = idx;
            w &= w - 1;  /* clear lowest set bit (Brian Kernighan's trick) */
        }
    }
    *out_count = count;
}
```

This runs in O(number_of_set_bits) instead of O(N), perfect for sparse presence vectors.

### Q: How would you handle thread safety?

In the production code, `encode_binary_vector` is called while holding sensor
data locks. For concurrent updates (multiple threads setting AP bits), use
`atomic_fetch_or(&output[word_idx], 1u << bit_pos, memory_order_relaxed)`.

### Edge Case — N not multiple of 32, garbage in high bits

```
┌──────────────────────────────────────────────────────────────┐
│ EDGE CASE: N=33 (one bit spills into word[1])                │
│   ceil(33/32) = 2 words                                      │
│   word[0] holds bits 0..31; word[1] holds only bit 0 (i=32). │
│   Bits 1..31 of word[1] are UNUSED.                          │
│                                                              │
│   If decoder is called with stale word[1] = 0xFFFFFFFF       │
│   (caller did not zero-init), the N-guard saves us:          │
│     bit=0..31: idx=32+bit >= N=33 EXCEPT bit=0 (idx=32 OK)   │
│     The guard `if(idx<N) write` filters out bits 33..63.     │
│                                                              │
│   Without guard → buffer overflow, classic embedded bug.     │
│                                                              │
│ EDGE CASE: N=0  (empty vector)                               │
│   ceil(0/32)=0 words; encode loop runs 0 times; nothing      │
│   written. Decode loop runs 0 times. No-op, but caller must  │
│   not deref output[0].                                       │
│                                                              │
│ EDGE CASE: input[i] != 0 and != 1 (caller bug)               │
│   `(uint32_t)input[i] << bit_pos` for input[i]=2 (=0b10)     │
│   shifts a 2 into TWO bit positions, corrupting the encoding.│
│   Production hardens with `(input[i] ? 1u : 0u) << bit_pos`. │
│                                                              │
│ EDGE CASE: All zeros                                         │
│   Every word = 0; encode trivially leaves output zeroed.     │
│   Decode iterates 32 bits per word, finds none set, returns  │
│   all-zero array. Cost is still O(N) regardless of sparsity. │
│   (`__builtin_ctz` variant would skip to O(1).)              │
└──────────────────────────────────────────────────────────────┘
```

### State-Evolution Snapshots — Production Subtraction Decoder

Decoding word=0x2D (binary 00101101), exp counts down 7→0:

```
exp=7  exp=6  exp=5  exp=4  exp=3  exp=2  exp=1  exp=0
power  power  power  power  power  power  power  power
=128   =64    =32    =16    =8     =4     =2     =1
                ▲             ▲      ▲             ▲
                fits          fits   fits          fits

val: 45  →  45  →  45  →  13  →  13  →   5  →   1  →   1  →  0
                    -32            -8     -4              -1
out:                bit5           bit3   bit2            bit0
                    set            set    set             set
                    ★              ★      ★               ★
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The subtraction decoder is just BINARY DIVISION-    │
│ FREE EXPANSION: largest power-of-2 ≤ x marks a 1    │
│ bit, subtract, repeat. Mathematically identical to  │
│ (x>>i)&1 but historically cheaper than divide.      │
└─────────────────────────────────────────────────────┘
```

### Encode/Decode Approach Comparison

```
╔══════════════════════════╦═══════════════╦══════════════╦═══════════════╗
║                          ║ Loop          ║ Sparse       ║ SIMD/Hexagon  ║
║                          ║ shift+OR      ║ set-list     ║ vpackeb       ║
║                          ║ (this Q)      ║              ║               ║
╠══════════════════════════╬═══════════════╬══════════════╬═══════════════╣
║ Encode time              ║ O(N)          ║ O(popcount)  ║ O(N/W) vector ║
║ Decode time (full)       ║ O(N)          ║ O(N) (still) ║ O(N/W) vector ║
║ Decode time (sparse)     ║ O(N)          ║ O(popcount)  ║ same          ║
║ Code complexity          ║ low (~10 LOC) ║ low          ║ HIGH (intrns) ║
║ Branch-free              ║ ✓ shift-mask  ║ ✗            ║ ✓             ║
║ Cache behavior           ║ sequential    ║ random       ║ sequential    ║
║ Best for                 ║ general N     ║ very sparse  ║ throughput    ║
║                          ║               ║ (≪ N bits)   ║ wide vectors  ║
║ Hardware needed          ║ none          ║ ctz/clz nice ║ Hexagon HVX   ║
╚══════════════════════════╩═══════════════╩══════════════╩═══════════════╝
```

### Decode Method Comparison (within this file)

```
╔══════════════════════════╦══════════════╦══════════════════╗
║                          ║ Subtraction  ║ Shift-Mask       ║
║                          ║ (production) ║ (modern)         ║
╠══════════════════════════╬══════════════╬══════════════════╣
║ Inner op                 ║ cmp + sub    ║ shift + and      ║
║ Cycles per bit (typical) ║ 2-3 (branch) ║ 2 (branchless)   ║
║ Bit traversal order      ║ MSB → LSB    ║ LSB → MSB        ║
║ Vectorisable             ║ no (data dep)│ ✓ (bitsel SIMD)  ║
║ Readability              ║ harder       ║ easier           ║
║ When preferred           ║ legacy / no  ║ modern / SIMD    ║
║                          ║ shift unit   ║ available        ║
╚══════════════════════════╩══════════════╩══════════════════╝
```

---

## 9. Connection to Production Code

### Where This Lives

File: `qsh_algorithms/odp/behavioral_geofence/src/sns_odp_bgf_clustering_algo.c`

```
Constants (from sns_odp_behavioral_geofence.h):
  SNS_ODP_BGF_WIFI_MAX_ID   = 128   // 4 words
  SNS_ODP_BGF_WWAN_MAX_ID   =  32   // 1 word
  SNS_ODP_BGF_GNSS_MAX_ID   =  64   // 2 words
  SNS_ODP_BGF_MAX_DIMS      = 224   // 7 words total
  SNS_ODP_BGF_ENCODING_SIZE =  32   // bits per word
  SNS_ODP_BGF_ENCODED_DIMS  =   7   // packed array size
```

### The Full Pipeline

```
Phone sensor data:
  ┌─────────────────────────────────────────────────────────────────┐
  │  WiFi scan: APs #3, #47, #100 visible                          │
  │  WWAN scan: Cell tower #5 visible                              │
  │  GNSS: Feature #2 active                                       │
  └─────────────────────────────────────────────────────────────────┘
             │
             ▼  sns_odp_behavioral_geofence.c: preprocessing
  ┌─────────────────────────────────────────────────────────────────┐
  │  bool wifi_binary_vector[128] = {0,...,1(#3),...,1(#47),...}   │
  │  bool wwan_binary_vector[ 32] = {0,...,1(#5),...}              │
  │  bool gnss_binary_vector[ 64] = {0,0,1(#2),...}               │
  └─────────────────────────────────────────────────────────────────┘
             │
             ▼  get_binary_vector() → combines into single 224-bool array
  ┌─────────────────────────────────────────────────────────────────┐
  │  uint8_t binary_vector[224] = concatenation of above 3 arrays  │
  └─────────────────────────────────────────────────────────────────┘
             │
             ▼  encode_binary_vector(224, 7, binary_vector, encoded_vector)
  ┌─────────────────────────────────────────────────────────────────┐
  │  uint32_t encoded_vector[7]  ← 28 bytes, fits in 7 registers   │
  └─────────────────────────────────────────────────────────────────┘
             │
             ▼  Stored in circular buffer (sns_cbuffer)
  ┌─────────────────────────────────────────────────────────────────┐
  │  Each sample in the ring buffer: 7 × uint32_t = 28 bytes       │
  │  vs. naive 224 × uint8_t = 224 bytes (8x savings per sample)   │
  └─────────────────────────────────────────────────────────────────┘
             │
             ▼  decode_binary_vector() before clustering
  ┌─────────────────────────────────────────────────────────────────┐
  │  Back to float/uint8 for k-means distance computation          │
  └─────────────────────────────────────────────────────────────────┘
```

### Why Subtraction-Based Decode?

The production code uses the subtraction-based decoder because:
1. **Historical**: it mirrors how humans convert binary to decimal mentally
2. **MSB-first ordering**: iterating from exponent=31 downward naturally gives
   you the highest set bits first — useful if you want to find the most
   significant AP class first
3. **No multiply/divide**: on early embedded processors, `>>` was cheaper than
   division; the subtraction approach avoids all division

The simpler `(word >> bit) & 1` is equivalent and preferred in modern code.

### Interview Insight

This pattern appears in many real systems:
- **IPv6 subnet masks**: 128-bit masks packed into two uint64_t
- **Bloom filters**: M-bit presence array packed into ceil(M/64) uint64_t words
- **Chess engines**: 64-square board state as a single uint64_t (bitboard)
- **Linux kernel**: `fd_set` for select() is a 1024-bit array in 32 uint32_t words
- **Network protocols**: feature flags and capability bitmasks

The encode/decode pattern is always the same: `word = i/BITS`, `bit = i%BITS`.
Memorize this pair of lines — they appear in virtually every production codebase.
