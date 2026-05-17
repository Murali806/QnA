# Bit Reversal of an N-bit Integer
### Interview Q&A — Firmware / DSP Algorithms Track
---

## 1. Problem Statement

Given a non-negative integer `x` and a bit-width `n`, **reverse the lowest `n`
bits** of `x` and return the result.

```
Constraints
───────────
• 0 ≤ n ≤ 32  (or 64 for wide variant)
• 0 ≤ x < 2^n  (only the lowest n bits are meaningful)
• Result fits in the same integer type as x
```

### Signature

```c
uint32_t bitrev(uint32_t x, int n);
```

### Examples

| Call | x (binary, n bits) | Expected result | Result (binary) |
|---|---|---|---|
| `bitrev(6, 4)` | `0110` | `6` | `0110` |
| `bitrev(13, 4)` | `1101` | `11` | `1011` |
| `bitrev(1, 8)` | `00000001` | `128` | `10000000` |

---

## 2. Understanding the Problem

### What Does "Reverse the Bits" Mean?

```
Example: x=13, n=4

Original bit pattern (MSB first, position 3..0):
  pos:   3   2   1   0
  bit:   1   1   0   1   ← this is the number 13 in 4-bit binary

Reversed (position 0 goes to position 3, etc.):
  pos:   3   2   1   0
  bit:   1   0   1   1   ← this is 11 in decimal

          ↑           ↑
     old bit[0]   old bit[3]
```

You are reading the n-bit number **in the opposite direction**, as if you
held the paper up to a mirror.

### Why Does This Matter in FFT?

The **Fast Fourier Transform (FFT)** uses the Cooley-Tukey butterfly algorithm
to compute an N-point DFT in O(N log N) instead of O(N²). The input indices
must be re-ordered in **bit-reversed order** before the butterflies are applied.

#### N=8 FFT — Bit Reversal Permutation

```
Index in binary (3 bits)    Bit-reversed    Decimal (reversed)
─────────────────────────────────────────────────────────────
  0   →   000       →       000       →   0
  1   →   001       →       100       →   4
  2   →   010       →       010       →   2
  3   →   011       →       110       →   6
  4   →   100       →       001       →   1
  5   →   101       →       101       →   5
  6   →   110       →       011       →   3
  7   →   111       →       111       →   7

So the input array x[0..7] is read in this permuted order:
  x[0], x[4], x[2], x[6], x[1], x[5], x[3], x[7]
```

Visually, the 8-point DFT splits recursively:

```
Level 0 (time domain, natural order):
  x[0] x[1] x[2] x[3] x[4] x[5] x[6] x[7]

Level 1 (split even/odd indices):
  x[0] x[2] x[4] x[6]    x[1] x[3] x[5] x[7]

Level 2 (split again):
  x[0] x[4]  x[2] x[6]   x[1] x[5]  x[3] x[7]

Level 3 (leaf nodes — fully split):
  x[0] x[4]  x[2] x[6]  x[1] x[5]  x[3] x[7]
   ↓    ↓     ↓    ↓      ↓    ↓     ↓    ↓
Reading left to right at the leaves:
   0    4     2    6      1    5     3    7
   ↑ this IS the bit-reversed order of indices 0..7 ↑
```

The bit-reversal permutation is exactly the leaf ordering after the recursive
even/odd splits. A fast in-place FFT reads the input in this permuted order.

### Big-Picture Flow

```
   ┌────────────────┐    ┌────────────────────────┐    ┌────────────────┐
   │  Input         │    │  REPEAT n times:       │    │  Output        │
   │  x (n bits)    │───▶│   bit = x & 1          │───▶│  y = reversed  │
   │  y = 0         │    │   y   = (y << 1) | bit │    │  n-bit value   │
   │                │    │   x   = x >> 1         │    │                │
   └────────────────┘    └────────────────────────┘    └────────────────┘
        ▲                        ▲                            ▲
   read LSBs of x          shift y up, OR new bit       y holds the
   one at a time           into y's new bit 0           reversed bits
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Reading bits of x from LSB→MSB and writing them to  │
│ y's LSB while shifting y left is exactly equivalent │
│ to copying x's bit[i] into y's bit[n-1-i]: a mirror.│
└─────────────────────────────────────────────────────┘
```

### State-Evolution Snapshots — bitrev(13, 4) = 1101

```
Iter:    0           1            2            3            4
        ─────       ─────        ─────        ─────        ─────
x:      1101        ▶0110        ▶0011        ▶0001        ▶0000
y:      0000        ▶0001        ▶0010        ▶0101        ▶1011
        (init)      (LSB=1)      (LSB=0)      (LSB=1)      (LSB=1)

         │            │             │             │             │
         │            ▼             ▼             ▼             ▼
         │      x's bit[0]    x's bit[1]    x's bit[2]    x's bit[3]
         │      lands in      lands in      lands in      lands in
         │      y's bit[0]    y's bit[1]    y's bit[2]    y's bit[3]
         │
         ▼
     start state                                        result = 0xB = 11
```

### Step-by-Step Trace Table — bitrev(13, 4)

```
┌──────┬───────────┬──────┬───────────┬───────────────────┬───────────┐
│ iter │ x before  │ x&1  │ y before  │ y = (y<<1)|(x&1)  │ x >>= 1   │
├──────┼───────────┼──────┼───────────┼───────────────────┼───────────┤
│  1   │ 1101 (13) │  1   │ 0000 (0)  │ 0001 (1)          │ 0110 (6)  │
│  2   │ 0110 ( 6) │  0   │ 0001 (1)  │ 0010 (2)          │ 0011 (3)  │
│  3   │ 0011 ( 3) │  1   │ 0010 (2)  │ 0101 (5)          │ 0001 (1)  │
│  4   │ 0001 ( 1) │  1   │ 0101 (5)  │ 1011 (11)         │ 0000 (0)  │
└──────┴───────────┴──────┴───────────┴───────────────────┴───────────┘
                                              ▲
                                         final y = 11 ✓
```

---

## 3. Visual Walkthrough

### bitrev(x=6, n=4): binary 0110

```
┌──────────────────────────────────────────────────────────────┐
│  Goal: reverse the 4 lowest bits of x=6                     │
│                                                              │
│  x = 6 in 4 bits:                                           │
│                                                              │
│   bit position:  3   2   1   0                               │
│                ┌───┬───┬───┬───┐                             │
│            x = │ 0 │ 1 │ 1 │ 0 │                             │
│                └───┴───┴───┴───┘                             │
│                                                              │
│  y starts at 0:                                              │
│   bit position:  3   2   1   0                               │
│                ┌───┬───┬───┬───┐                             │
│            y = │ 0 │ 0 │ 0 │ 0 │                             │
│                └───┴───┴───┴───┘                             │
└──────────────────────────────────────────────────────────────┘

Algorithm: loop n=4 times
  • Extract LSB of x  (x & 1)
  • Shift y left by 1 and OR in that bit  (y = (y<<1) | (x&1))
  • Shift x right by 1  (x >>= 1)

────────────────────────────────────────────────────────────────
Iteration 1 (i=0):
  x before:   0 1 1 0    (decimal 6)
  LSB of x:           0  ← extract
  y = (0000 << 1) | 0 = 0000
  x >>= 1:    0 0 1 1    (decimal 3)

  State after iter 1:
  x = │ 0 │ 0 │ 1 │ 1 │   y = │ 0 │ 0 │ 0 │ 0 │

────────────────────────────────────────────────────────────────
Iteration 2 (i=1):
  x before:   0 0 1 1    (decimal 3)
  LSB of x:           1  ← extract
  y = (0000 << 1) | 1 = 0001
  x >>= 1:    0 0 0 1    (decimal 1)

  State after iter 2:
  x = │ 0 │ 0 │ 0 │ 1 │   y = │ 0 │ 0 │ 0 │ 1 │

────────────────────────────────────────────────────────────────
Iteration 3 (i=2):
  x before:   0 0 0 1    (decimal 1)
  LSB of x:           1  ← extract
  y = (0001 << 1) | 1 = 0011
  x >>= 1:    0 0 0 0    (decimal 0)

  State after iter 3:
  x = │ 0 │ 0 │ 0 │ 0 │   y = │ 0 │ 0 │ 1 │ 1 │

────────────────────────────────────────────────────────────────
Iteration 4 (i=3):
  x before:   0 0 0 0    (decimal 0)
  LSB of x:           0  ← extract
  y = (0011 << 1) | 0 = 0110
  x >>= 1:    0 0 0 0

  State after iter 4:
  x = │ 0 │ 0 │ 0 │ 0 │   y = │ 0 │ 1 │ 1 │ 0 │

Result y = 0110 = 6  ✓  (6 is a palindrome in 4 bits)
```

---

### bitrev(x=13, n=4): binary 1101

```
x = 13 = 1 1 0 1  (4 bits)
y = 0  = 0 0 0 0

────────────────────────────────────────────────────────────────
Iteration 1:
  x = 1 1 0 1    LSB = 1
  y = (0000 << 1) | 1 = 0001
  x >>= 1 → 0 1 1 0  (decimal 6)

  x = │ 0 │ 1 │ 1 │ 0 │   y = │ 0 │ 0 │ 0 │ 1 │

────────────────────────────────────────────────────────────────
Iteration 2:
  x = 0 1 1 0    LSB = 0
  y = (0001 << 1) | 0 = 0010
  x >>= 1 → 0 0 1 1  (decimal 3)

  x = │ 0 │ 0 │ 1 │ 1 │   y = │ 0 │ 0 │ 1 │ 0 │

────────────────────────────────────────────────────────────────
Iteration 3:
  x = 0 0 1 1    LSB = 1
  y = (0010 << 1) | 1 = 0101
  x >>= 1 → 0 0 0 1  (decimal 1)

  x = │ 0 │ 0 │ 0 │ 1 │   y = │ 0 │ 1 │ 0 │ 1 │

────────────────────────────────────────────────────────────────
Iteration 4:
  x = 0 0 0 1    LSB = 1
  y = (0101 << 1) | 1 = 1011
  x >>= 1 → 0 0 0 0

  x = │ 0 │ 0 │ 0 │ 0 │   y = │ 1 │ 0 │ 1 │ 1 │

Result y = 1011 = 11  ✓
Verification: reverse of 1101 is 1011. Correct.
```

---

### bitrev(x=1, n=8): binary 00000001

```
x = 1 = 0 0 0 0 0 0 0 1  (8 bits)
y = 0 = 0 0 0 0 0 0 0 0

Only 2 interesting iterations are shown; others contribute 0:

Iteration 1:
  LSB of x = 1
  y = (00000000 << 1) | 1 = 00000001
  x >>= 1 → 00000000

Iterations 2-8:
  LSB of x = 0 each time
  y = (y << 1) | 0 = y shifted left (zero fills from right)

  After iter 2: y = 00000010
  After iter 3: y = 00000100
  After iter 4: y = 00001000
  After iter 5: y = 00010000
  After iter 6: y = 00100000
  After iter 7: y = 01000000
  After iter 8: y = 10000000

Result y = 10000000 = 128  ✓

Intuition: bit[0] (value 1) reverses to bit[7] (value 128).
```

---

## 4. Approach & Algorithm

### Iterative (O(n) loop)

```
BITREV(x, n):
──────────────────────────────────────────
y = 0
REPEAT n times:
    y = (y << 1) | (x & 1)   // shift y left, put LSB of x into y's LSB
    x >>= 1                   // remove processed bit from x
RETURN y
──────────────────────────────────────────

Think of it as: reading bits of x from right to left,
and writing them into y from right to left as well.
Because y is shifted left each time, each new bit lands
at position 0 and all previous bits shift up by one,
effectively writing them out in reversed order.
```

---

## 5. Annotated Solution

### C Implementation (matches firmware fft.c style)

```c
#include <stdint.h>

/*
 * bitrev — reverse the lowest n bits of x
 *
 * Used in fft.c to compute the bit-reversal permutation index
 * for the Cooley-Tukey in-place FFT.
 *
 * @param  x   input value (only bits [n-1:0] are meaningful)
 * @param  n   number of bits to reverse (n = log2(FFT_size))
 * @return     reversed n-bit value
 */
uint32_t bitrev(uint32_t x, int n)
{
    uint32_t y = 0;       /* accumulator for reversed bits */

    while (n--) {         /* iterate exactly n times */
        y  = (y << 1)     /* make room for the next bit on the right */
           | (x & 1u);    /* append LSB of x to y */
        x >>= 1;          /* discard the bit we just copied */
    }

    return y;
}

/*
 * Example usage: build a bit-reversed permutation table for N=8 FFT
 *
 *   int log2_N = 3;   // log2(8)
 *   for (int i = 0; i < 8; i++) {
 *       int j = bitrev(i, log2_N);
 *       if (j > i) swap(input[i], input[j]);
 *   }
 */
```

### Python Implementation

```python
def bitrev(x: int, n: int) -> int:
    """
    Reverse the lowest n bits of x.

    Args:
        x: non-negative integer, only bits [n-1:0] are meaningful
        n: number of bits to consider

    Returns:
        integer formed by reversing those n bits
    """
    y = 0
    for _ in range(n):
        y = (y << 1) | (x & 1)   # shift y up, OR in LSB of x
        x >>= 1                   # consume LSB of x
    return y


def bitrev_permutation(N: int):
    """Return the bit-reversed permutation indices for an N-point FFT."""
    import math
    log2_N = int(math.log2(N))
    assert 1 << log2_N == N, "N must be a power of 2"
    return [bitrev(i, log2_N) for i in range(N)]


if __name__ == "__main__":
    # Verify the worked examples
    assert bitrev(6,  4) == 6,   f"got {bitrev(6,4)}"
    assert bitrev(13, 4) == 11,  f"got {bitrev(13,4)}"
    assert bitrev(1,  8) == 128, f"got {bitrev(1,8)}"

    print("N=8 FFT bit-reversal permutation:")
    perm = bitrev_permutation(8)
    for i, j in enumerate(perm):
        bits_i = format(i, '03b')
        bits_j = format(j, '03b')
        print(f"  index {i} ({bits_i}) → {j} ({bits_j})")
```

---

## 6. Dry Run with Multiple Examples

### Example 1: bitrev(6, 4) — palindrome case

```
x = 0 1 1 0  (6)
              ↕ ↕      mirror axis
y = 0 1 1 0  (6) ✓
```

### Example 2: bitrev(13, 4)

```
x = 1 1 0 1  (13)
     │ │ │ └──────────────→ bit[3] of y
     │ │ └──────────────→   bit[2] of y (was bit[1])
     │ └──────────────→     bit[1] of y (was bit[2])
     └──────────────→       bit[0] of y (was bit[3])

y = 1 0 1 1  (11) ✓

Position mapping:
  x bit[0]=1 → y bit[3]=1  (1×8  = 8)
  x bit[1]=0 → y bit[2]=0  (0×4  = 0)
  x bit[2]=1 → y bit[1]=1  (1×2  = 2)
  x bit[3]=1 → y bit[0]=1  (1×1  = 1)
                             total = 11 ✓
```

### Example 3: bitrev(1, 8)

```
x = 0 0 0 0 0 0 0 1  (1)
                  │
                  └─ only bit[0] is set; moves to bit[7]

y = 1 0 0 0 0 0 0 0  (128) ✓
```

### Example 4: Full N=8 FFT permutation table

```
┌───────┬──────────┬─────────────┬──────────┬──────────────┐
│ Index │ Binary   │ Reversed    │ Dec Rev  │ Swap?        │
│   i   │ (3 bits) │ (3 bits)    │   j      │              │
├───────┼──────────┼─────────────┼──────────┼──────────────┤
│   0   │  000     │  000        │   0      │ no (j==i)    │
│   1   │  001     │  100        │   4      │ swap(1,4)    │
│   2   │  010     │  010        │   2      │ no (j==i)    │
│   3   │  011     │  110        │   6      │ swap(3,6)    │
│   4   │  100     │  001        │   1      │ skip (j<i)   │
│   5   │  101     │  101        │   5      │ no (j==i)    │
│   6   │  110     │  011        │   3      │ skip (j<i)   │
│   7   │  111     │  111        │   7      │ no (j==i)    │
└───────┴──────────┴─────────────┴──────────┴──────────────┘

Input array in natural order:  [x0, x1, x2, x3, x4, x5, x6, x7]
After swap(1,4) and swap(3,6): [x0, x4, x2, x6, x1, x5, x3, x7]
                                 ↑    ↑   ↑    ↑   ↑   ↑   ↑   ↑
                                 0    4   2    6   1   5   3   7
This matches the bit-reversed order!
```

### Mini-Example — bitrev(0b101, 3) = 0b101 (palindrome, smallest demo)

```
x = 101  (decimal 5),  n = 3,  y starts 000

┌──────┬─────────┬─────┬─────────┬───────────────────┬──────────┐
│ iter │ x       │ x&1 │ y       │ y = (y<<1)|(x&1)  │ x >>= 1  │
├──────┼─────────┼─────┼─────────┼───────────────────┼──────────┤
│  1   │ 101 (5) │  1  │ 000 (0) │ 001 (1)           │ 010 (2)  │
│  2   │ 010 (2) │  0  │ 001 (1) │ 010 (2)           │ 001 (1)  │
│  3   │ 001 (1) │  1  │ 010 (2) │ 101 (5)           │ 000 (0)  │
└──────┴─────────┴─────┴─────────┴───────────────────┴──────────┘

Result y = 101 = 5  ✓ (5 is a 3-bit palindrome)
```

### Edge Case — bitrev(x, 0) and bitrev(0, n)

```
┌──────────────────────────────────────────────────────────────┐
│ EDGE CASE: n = 0  (empty bit field)                          │
│   while loop runs 0 times → return y = 0  (no work)          │
│                                                              │
│ EDGE CASE: x = 0, any n                                      │
│   every LSB is 0 → y stays 0 throughout → return 0           │
│   (zero is a fixed point of bit reversal at any width)       │
│                                                              │
│ EDGE CASE: x already has bits beyond n set (caller bug)      │
│   bitrev(0xFF, 4): only bits[3:0] are reversed; the upper    │
│   4 bits of x are silently consumed by the shifts but only   │
│   the n iterations run, so result is bitrev(0xF,4)=0xF.      │
│                                                              │
│ EDGE CASE: n = 32 on uint32_t                                │
│   final x>>=1 leaves x=0; y holds full 32-bit reversal.      │
│   For n=32 on the LOOP version, the shift `x >>= 1` is fine; │
│   the parallel-mask version computes the same in 5 ops.      │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. Complexity Analysis

### Iterative Loop Approach

```
┌──────────────────────────────────────────────────────────┐
│  Time:   O(n) — exactly n iterations of the loop         │
│  Space:  O(1) — only two registers: x and y              │
└──────────────────────────────────────────────────────────┘

For FFT with N = 2^n points:
  n = log₂(N)
  Building the permutation table: O(N log N)
    (N indices, each reversed in O(log N) = O(n) steps)
```

---

## 8. Follow-up / Optimization — O(log n) Parallel Bit Reversal

**Question:** Can you reverse bits faster than O(n) per integer using only
bit-manipulation tricks (no loop)?

**Answer:** Yes — use **parallel prefix swapping** with bitmasks. Each step
swaps pairs of 1-bit, 2-bit, 4-bit groups simultaneously.

For n=8 (1 byte):

```
PARALLEL BIT REVERSAL IN 3 PASSES (for 8-bit value)
══════════════════════════════════════════════════════

Pass 1: Swap adjacent single bits
  Mask for even bits: 0xAA = 1010 1010
  Mask for odd  bits: 0x55 = 0101 0101

  result = ((x & 0xAA) >> 1) | ((x & 0x55) << 1)

  Example with x = 1101 0110 (0xD6 = 214):
  x          =  1 1 0 1   0 1 1 0
  x & 0xAA   =  1 0 0 0   0 0 1 0   (keep even bits)
  >> 1       =  0 1 0 0   0 0 0 1   (shift right)
  x & 0x55   =  0 1 0 1   0 1 0 0   (keep odd bits ... wait, let's
                                      use a concrete step-by-step)

  Actually let us re-index clearly for 8 bits (b7 b6 b5 b4 b3 b2 b1 b0):

  x           = b7 b6 b5 b4  b3 b2 b1 b0

  After pass 1 (swap adjacent):
               b6 b7 b4 b5  b2 b3 b0 b1

  After pass 2 (swap adjacent pairs):
               b4 b5 b6 b7  b0 b1 b2 b3

  After pass 3 (swap adjacent nibbles):
               b0 b1 b2 b3  b4 b5 b6 b7   ← fully reversed!

──────────────────────────────────────────────────────────────

Concrete example: x = 0110 1100 = 0x6C = 108

Pass 1 — swap adjacent bits:
  x       = 0 1 1 0   1 1 0 0
  Pairs:   (0,1)(1,0)(1,1)(0,0)
  Swapped:  1 0 0 1   1 1 0 0   → wait, pair (0,1)→(1,0) etc.

  Using masks:
    even_bits = x & 0xAA = 0 1 0 0  1 0 0 0 = 0x48
    odd_bits  = x & 0x55 = 0 0 1 0  0 1 0 0 = 0x24
    result1 = (even_bits >> 1) | (odd_bits << 1)
            = 0 0 1 0  0 1 0 0   (even shifted right)
            | 0 1 0 0  1 0 0 0   (odd  shifted left)
            = 0 1 1 0  1 1 0 0  … hmm, let me show properly:

  even_bits >> 1 = 0 0 1 0  0 1 0 0  (0x24)
  odd_bits  << 1 = 0 1 0 0  1 0 0 0  (0x48)
  result1        = 0 1 1 0  1 1 0 0  = 0x6C
  (This is 0xAA=10101010 and 0x55=01010101)

  Let us use x = 1101 0110 instead (0xD6):
  x         = 1 1 0 1  0 1 1 0
  x & 0xAA  = 1 0 0 0  0 0 1 0  (bits at pos 7,5,3,1... wait)

  0xAA = 1010 1010  (bits at positions 7,5,3,1)
  0x55 = 0101 0101  (bits at positions 6,4,2,0)

  x & 0xAA = 1 0 0 0  0 0 1 0  = 0x82  (keep b7,b5,b3,b1 of x)
  (x&0xAA)>>1 = 0 1 0 0  0 0 0 1 = 0x41  (b7→b6, b5→b4, b3→b2, b1→b0)
  x & 0x55 = 0 1 0 1  0 1 0 0  = 0x54  (keep b6,b4,b2,b0 of x)
  (x&0x55)<<1 = 1 0 1 0  1 0 0 0 = 0xA8  (b6→b7, b4→b5, b2→b3, b0→b1)
  result1 = 0x41 | 0xA8 = 1 1 1 0  1 0 0 1 = 0xE9

  Original x = 1 1 0 1  0 1 1 0
  result1   = 1 1 1 0  1 0 0 1
  (Every neighbouring pair is swapped ✓)

Pass 2 — swap adjacent 2-bit groups:
  Mask 0xCC = 1100 1100  (upper bit of each nibble pair)
  Mask 0x33 = 0011 0011  (lower bit of each nibble pair)

  result2 = ((result1 & 0xCC) >> 2) | ((result1 & 0x33) << 2)

Pass 3 — swap adjacent 4-bit groups (nibbles):
  Mask 0xF0 = 1111 0000
  Mask 0x0F = 0000 1111

  result3 = ((result2 & 0xF0) >> 4) | ((result2 & 0x0F) << 4)

Total: 3 passes = O(log₂ 8) = O(3) operations, no loop!

For 32 bits: 5 passes  (swap 1-bit, 2-bit, 4-bit, 8-bit, 16-bit groups)
For 64 bits: 6 passes
```

### C Code for O(log n) 32-bit Bit Reversal

```c
/*
 * bitrev32 — reverse all 32 bits of x in O(log 32) = O(5) steps
 *
 * Uses parallel swap of bit-group sizes: 1, 2, 4, 8, 16
 */
uint32_t bitrev32(uint32_t x)
{
    /* Step 1: swap adjacent single bits */
    x = ((x & 0xAAAAAAAAu) >>  1) | ((x & 0x55555555u) <<  1);
    /* Step 2: swap adjacent 2-bit groups */
    x = ((x & 0xCCCCCCCCu) >>  2) | ((x & 0x33333333u) <<  2);
    /* Step 3: swap adjacent 4-bit groups (nibbles) */
    x = ((x & 0xF0F0F0F0u) >>  4) | ((x & 0x0F0F0F0Fu) <<  4);
    /* Step 4: swap adjacent bytes */
    x = ((x & 0xFF00FF00u) >>  8) | ((x & 0x00FF00FFu) <<  8);
    /* Step 5: swap adjacent 16-bit halves */
    x = ( x                >> 16) | ( x                << 16);
    return x;
}

/*
 * For an n-bit FFT (n < 32), get the n-bit reversed index:
 *   uint32_t j = bitrev32(i) >> (32 - log2_N);
 */
```

### Complexity Comparison

```
╔════════════════════╦════════════════╦═══════════════╗
║  Method            ║  Time per call ║  Space        ║
╠════════════════════╬════════════════╬═══════════════╣
║  Loop (O(n))       ║  O(n)          ║  O(1)         ║
║  Parallel masks    ║  O(log n)      ║  O(1)         ║
║  Lookup table      ║  O(1)          ║  O(2^n) bytes ║
╚════════════════════╩════════════════╩═══════════════╝

Firmware typically uses a lookup table for small FFT sizes (N ≤ 512)
because the table fits in L1 cache and the DSP has wide data buses.
For larger FFTs, the O(log n) mask approach avoids the 512-byte table.
```

### Detailed Tradeoff Table

```
╔══════════════════╦═══════════╦═══════════╦═══════════╦═══════════════╗
║ Method           ║ Time/call ║ Code size ║ Data size ║ Best for      ║
╠══════════════════╬═══════════╬═══════════╬═══════════╬═══════════════╣
║ Loop O(n)        ║ ~n cycles ║ ~10 bytes ║ 0         ║ ROM-tight,    ║
║                  ║           ║           ║           ║ small n       ║
╠══════════════════╬═══════════╬═══════════╬═══════════╬═══════════════╣
║ Parallel masks   ║ ~5 cycles ║ ~30 bytes ║ 0         ║ throughput,   ║
║ (5 swaps for 32) ║ (const)   ║           ║           ║ no lookup mem ║
╠══════════════════╬═══════════╬═══════════╬═══════════╬═══════════════╣
║ 256-byte table   ║ 4 lookups ║ ~20 bytes ║ 256 B     ║ medium n,     ║
║ (8-bit chunks)   ║ + shifts  ║           ║           ║ cached data   ║
╠══════════════════╬═══════════╬═══════════╬═══════════╬═══════════════╣
║ Full N-table     ║ 1 lookup  ║ ~5 bytes  ║ 4·N B     ║ FFT init only,║
║ (precomputed)    ║ O(1)      ║           ║           ║ N fixed       ║
╠══════════════════╬═══════════╬═══════════╬═══════════╬═══════════════╣
║ HW BREV instr    ║ 1 cycle   ║ 4 bytes   ║ 0         ║ Hexagon DSP   ║
║ (Hexagon)        ║           ║           ║           ║ (production)  ║
╚══════════════════╩═══════════╩═══════════╩═══════════╩═══════════════╝
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ The parallel-mask trick generalises: any operation  │
│ that "permutes within a fixed-size lane" can be     │
│ reduced to O(log W) mask+shift passes — see also    │
│ popcount, bswap, parallel suffix sums.              │
└─────────────────────────────────────────────────────┘
```

---

## 9. Connection to Production Code

The source file `fft.c` in `performance/dspperfapp/src/android/` is a
performance benchmarking application for the Hexagon DSP. The `bitrev()`
function it contains is a direct O(n) loop (matching the code shown in
section 5) and is called once during FFT initialisation to pre-compute a
**permutation table** `bitrev_table[N]`.

The table is then used inside the inner butterfly loop to read input samples
in bit-reversed order without recomputing `bitrev()` each time. This trades
`O(N log N)` one-time setup cost for `O(1)` index lookups during the FFT
passes — a standard DSP firmware optimisation when N is fixed at compile time.

The Hexagon DSP also provides a `BREV` instruction in its ISA that performs
full 32-bit bit-reversal in a single clock cycle, making both the loop and
the mask approach unnecessary in production; the C code serves as the
reference implementation and for architectures without the hardware instruction.
