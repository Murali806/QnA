# Q17: Power-of-2 Alignment — ALIGN_UP, IS_ALIGNED, IS_POWER_OF_2

**Difficulty:** Easy-Medium
**Topic:** Bit manipulation, memory alignment, systems programming
**Source:** `platform/fastrpc_dspqueue/inc/dspqueue_shared.h`

---

## 1. Problem Statement

Memory alignment is a fundamental systems concept. Hardware devices, SIMD instructions, and cache lines often require that data start at addresses that are multiples of a power of two.

The production code defines:

```c
#define ALIGN_UP_TO_8(x)  (((x) + 7) & ~7)
#define IS_ALIGNED_8(x)   (((x) & 7) == 0)
```

**Tasks:**

Implement the following generalized macros/functions, where N must be a power of 2:

```c
ALIGN_UP(x, N)       // smallest multiple of N >= x
ALIGN_DOWN(x, N)     // largest  multiple of N <= x
IS_ALIGNED(x, N)     // true if x is already a multiple of N
IS_POWER_OF_2(n)     // true if n is a positive power of 2
NEXT_POWER_OF_2(x)   // smallest power of 2 that is >= x
```

**Constraints:**

- N must be a power of 2 (your implementations may assume this).
- All values are non-negative integers.
- Avoid division and modulo — use only bitwise operations.
- `IS_POWER_OF_2(0)` should return false.
- `NEXT_POWER_OF_2(1)` should return 1.
- `NEXT_POWER_OF_2` input fits in a 32-bit unsigned integer.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
                ALIGNMENT PIPELINE (one decision per call)
                ------------------------------------------

  ┌──────────────┐       ┌─────────────────────┐
  │ Input value  │──────▶│  Is N a power of 2? │  ── no ──▶ ✗ (assert)
  │   x , N      │       └──────────┬──────────┘
  └──────────────┘                  │ yes
                                    ▼
              ┌─────────────────────────────────────────┐
              │  mask = N - 1   (low log2(N) bits set)  │
              └─────────────────────┬───────────────────┘
                                    │
        ┌────────────────┬──────────┴───────┬──────────────────┐
        ▼                ▼                  ▼                  ▼
   ┌─────────┐   ┌────────────────┐ ┌──────────────────┐ ┌──────────────┐
   │IS_ALIGN │   │ ALIGN_DOWN     │ │ ALIGN_UP         │ │ NEXT_POW2    │
   │ x&mask  │   │ x & ~mask      │ │ (x + mask)       │ │ smear-then-  │
   │  == 0?  │   │ (clear lows)   │ │  & ~mask         │ │  +1 trick    │
   └─────────┘   └────────────────┘ └──────────────────┘ └──────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ For any power-of-2 N, alignment is just bit-masking │
│ on the low log2(N) bits — no division or modulo.    │
└─────────────────────────────────────────────────────┘

### What is alignment?

An address `x` is aligned to N bytes (N a power of 2) if and only if `x % N == 0`, meaning x is a multiple of N. Since N is a power of 2, this is equivalent to saying the lowest `log2(N)` bits of x are all zero.

```
N=1:   every address is aligned (log2(1)=0 bits must be zero)
N=2:   address must end in ...0  (1 bit zero)
N=4:   address must end in ...00 (2 bits zero)
N=8:   address must end in ...000 (3 bits zero)
N=16:  address must end in ...0000 (4 bits zero)
N=4096: page alignment, 12 bits zero
```

### Why powers of 2 only?

The bitwise tricks in this file ONLY work because N is a power of 2. For general modulo you need actual division. The power-of-2 constraint is intentional — all alignment requirements in hardware are powers of 2.

### Real-world alignment requirements

| Context                    | Alignment | N value |
|----------------------------|-----------|---------|
| `char`                     | 1 byte    | 1       |
| `uint32_t` on ARM          | 4 bytes   | 4       |
| `double` on x86            | 8 bytes   | 8       |
| DSP queue packets (QURT)   | 8 bytes   | 8       |
| SIMD (SSE2)                | 16 bytes  | 16      |
| SIMD (AVX)                 | 32 bytes  | 32      |
| Cache line (most CPUs)     | 64 bytes  | 64      |
| DMA buffer (many devices)  | 4096 bytes| 4096    |
| Huge page                  | 2 MB      | 2097152 |

---

## 3. Visual Walkthrough

### 3.1 Why `& ~(N-1)` clears the low bits (ALIGN_DOWN)

For N=8:

```
N   = 8         = 0000 1000
N-1 = 7         = 0000 0111   (all low bits set)
~(N-1) = ~7     = 1111 1000   (low 3 bits clear, all others set)

x = 13          = 0000 1101
x & ~7          = 0000 1000   = 8  <- rounded DOWN to nearest multiple of 8

x = 16          = 0001 0000
x & ~7          = 0001 0000   = 16 <- already aligned, unchanged

x = 17          = 0001 0001
x & ~7          = 0001 0000   = 16 <- rounded DOWN

The mask ~(N-1) acts as a "clear low bits" mask:
  AND with ~7 zero-forces bits [2:0], leaving bits [31:3] intact.
  The result is always a multiple of 8.
```

### 3.1.1 State-evolution: address bits being masked

```
     Bit position:  31..............................8 7 6 5 4 3 2 1 0
                    ┌──────────────────────────────────────────────────┐
   x = 0x12345_6CD: │ 0001 0010 0011 0100 0101 0110 1100 1101         │
                    └──────────────────────────────────────────────────┘
   N = 16,  N-1=15: ┌──────────────────────────────────────────────────┐
   mask = N-1     : │ 0000 0000 0000 0000 0000 0000 0000 1111         │
   ~mask          : │ 1111 1111 1111 1111 1111 1111 1111 0000         │
                    └──────────────────────────────────────────────────┘

   ALIGN_DOWN(x, 16) = x & ~mask:
                    ┌──────────────────────────────────────────────────┐
                    │ 0001 0010 0011 0100 0101 0110 1100 1101  (x)    │
                    │ 1111 1111 1111 1111 1111 1111 1111 0000  (~mask)│
                    │ ───────────────────────────────────────         │
                    │ 0001 0010 0011 0100 0101 0110 1100 0000  ✓      │
                    └──────────────────────────────────────────────────┘
                                                              ▲
                                                              └─ low 4 bits
                                                                 forced to 0

   ALIGN_UP(x, 16) = (x + 15) & ~mask:
                    x + 15 may carry into bit 4, snapping forward by 16.
                    Low 4 bits then masked → next multiple of 16.
```

### 3.1.2 ALIGN_UP rounding diagram (number line, N=8)

```
        Multiples of 8:
        ─●──────●──────●──────●──────●──────●──────●─────────▶
         0      8      16     24     32     40     48

        Inputs and where they snap:

           x=1  ┐
           x=5  ├───────▶ ALIGN_UP → 8        (forward jump)
           x=7  ┘
                ▲
                │
            x=8        ───────▶ stays at 8    (already aligned)
                       ▲
                       │
           x=9   ┐
           x=13  ├───────▶ ALIGN_UP → 16
           x=15  ┘
                       ▲
                       │
            x=16       ───────▶ stays at 16

   Visualizing the (x + N-1) trick:
        x=13  │      ┌──── add 7 ───┐
        13 ──┼─────────────────────▶ 20
              │                      │
              │                      └─ mask off low 3 bits → 16
              │
        x=16  │      ┌── add 7 ─┐
        16 ──┼──────────────────▶ 23
              │                  │
              │                  └─ mask off low 3 bits → 16  (no shift)
```

### 3.2 ALIGN_UP: add (N-1) before masking

```
The trick: adding (N-1) before masking ensures we overshoot if x is not
already aligned, then the mask snaps us back down to the NEXT multiple.

x = 13, N = 8:
  x + (N-1) = 13 + 7 = 20  = 0001 0100
  & ~7               = 16  = 0001 0000   <- rounded UP to 16 ✓

x = 16 (already aligned), N = 8:
  x + (N-1) = 16 + 7 = 23  = 0001 0111
  & ~7               = 16  = 0001 0000   <- stays at 16 ✓ (no overshoot)

x = 1, N = 8:
  x + (N-1) = 1 + 7  = 8   = 0000 1000
  & ~7               = 8                <- rounds up to 8 ✓

x = 0, N = 8:
  x + (N-1) = 0 + 7  = 7   = 0000 0111
  & ~7               = 0                <- 0 stays 0 ✓

Number line visualization for N=8:
 Multiples of 8:  0    8    16    24    32
                  |    |     |     |     |
 x=1  -> +7=8  -> snap back to 8
 x=8  -> +7=15 -> snap back to 8 (already aligned: stay)
 x=9  -> +7=16 -> snap back to 16
 x=15 -> +7=22 -> snap back to 16
 x=16 -> +7=23 -> snap back to 16 (already aligned: stay)
```

### 3.3 IS_POWER_OF_2: the `n & (n-1) == 0` trick

A power of 2 in binary has exactly one bit set.

```
n=1:  0001    n-1=0000    1 & 0 = 0000 = 0    -> IS power of 2 ✓
n=2:  0010    n-1=0001    2 & 1 = 0000 = 0    -> IS power of 2 ✓
n=4:  0100    n-1=0011    4 & 3 = 0000 = 0    -> IS power of 2 ✓
n=8:  1000    n-1=0111    8 & 7 = 0000 = 0    -> IS power of 2 ✓

n=6:  0110    n-1=0101    6 & 5 = 0100 != 0   -> NOT power of 2 ✓
n=9:  1001    n-1=1000    9 & 8 = 1000 != 0   -> NOT power of 2 ✓
n=10: 1010    n-1=1001   10 & 9 = 1000 != 0   -> NOT power of 2 ✓
n=12: 1100    n-1=1011   12 & 11= 1000 != 0   -> NOT power of 2 ✓

n=0:  0000    n-1=1111 (wraps for unsigned)   0 & ~0 = 0  -> but 0 IS NOT
      a power of 2! So we add the special check: n != 0.
```

Why does subtracting 1 from a power-of-2 flip all lower bits?

```
A power-of-2 in binary: 1 followed by all zeros
  n   = 0001 0000 0000  (= 256)
  n-1 = 0000 1111 1111  (all bits below the set bit flip)
  n & (n-1) = 0         (no bits in common)

Any non-power-of-2 has at least 2 set bits. Subtracting 1 only flips
bits below the LOWEST set bit. The HIGHER set bits remain in both n and n-1,
so the AND is non-zero.
```

### 3.4 NEXT_POWER_OF_2: fill-and-increment method

```
Goal: find the smallest power of 2 >= x.

Key observation: if we can turn exactly the top set bit and all lower bits
to 1 (fill downward), then adding 1 gives us the next power of 2.

x = 10 = 0b 0000 1010

Step 1: x-1 = 9 = 0b 0000 1001  (handle already-power-of-2 edge case)
Step 2: fill all bits below the highest set bit using OR-right-shifts:
  v = 9 = 0000 1001
  v |= v >> 1  -> 0000 1001 | 0000 0100 = 0000 1101
  v |= v >> 2  -> 0000 1101 | 0000 0011 = 0000 1111
  v |= v >> 4  -> 0000 1111 | 0000 0000 = 0000 1111
  v |= v >> 8  -> 0000 1111              (no change)
  v |= v >> 16 -> 0000 1111              (no change)
Step 3: v + 1 = 0001 0000 = 16 ✓

Why does OR-right-shift fill all bits below the highest?
  v >> 1 copies the top bit one position right, OR merges it.
  v >> 2 copies a 2-bit pattern 2 positions right.
  After k doublings of the shift, the top set bit has been smeared
  across 2^k positions. After shifts of 1,2,4,8,16 (covering 1+2+4+8+16=31
  positions), all 32 bits below the highest have been filled.

Another example: x = 16 (already a power of 2):
  x-1 = 15 = 0000 1111
  fill: 0000 1111 (already all ones below the highest original bit)
  +1  = 0001 0000 = 16 ✓

x = 1:
  x-1 = 0 = 0000 0000
  fill: 0000 0000
  +1  = 0000 0001 = 1 ✓

x = 2:
  x-1 = 1 = 0000 0001
  fill: v=1, v|=v>>1=1, ... all >> produce 0, v stays 1
  +1  = 2 ✓
```

---

## 4. Approach & Algorithm

### ALIGN_DOWN(x, N)
Clear the low `log2(N)` bits: `x & ~(N-1)`.

### ALIGN_UP(x, N)
Add enough to guarantee crossing the next boundary, then snap down: `(x + N - 1) & ~(N-1)`.

### IS_ALIGNED(x, N)
The low bits must all be zero: `(x & (N-1)) == 0`.

### IS_POWER_OF_2(n)
Non-zero and only one bit set: `n != 0 && (n & (n-1)) == 0`.

### NEXT_POWER_OF_2(x)
Decrement, fill all bits below the highest set bit by OR-right-shifting (1, 2, 4, 8, 16 positions), then increment.

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <assert.h>

/* -------------------------------------------------------
 * IS_POWER_OF_2(n)
 * Returns 1 if n is a positive power of 2, else 0.
 *
 * The trick: a power of 2 has exactly one bit set.
 * n-1 flips that bit and all bits below it.
 * n & (n-1) is zero iff n has only one set bit.
 * Special case: n=0 would pass n&(n-1)==0, so we check n!=0.
 * ------------------------------------------------------- */
static inline int is_power_of_2(uint32_t n)
{
    return (n != 0) && ((n & (n - 1)) == 0);
}

/* -------------------------------------------------------
 * ALIGN_DOWN(x, N)
 * Round x DOWN to the nearest multiple of N.
 * N must be a power of 2.
 *
 * ~(N-1) is a mask with the lower log2(N) bits cleared.
 * ANDing x with this mask zeroes the low bits -> floor division.
 * ------------------------------------------------------- */
static inline uint32_t align_down(uint32_t x, uint32_t N)
{
    /* N must be a power of 2 for this to work */
    assert(is_power_of_2(N));
    return x & ~(N - 1);
}

/* -------------------------------------------------------
 * ALIGN_UP(x, N)
 * Round x UP to the nearest multiple of N.
 * N must be a power of 2.
 *
 * Adding (N-1) ensures that a non-aligned value crosses
 * the next boundary. The mask then snaps it down.
 * If x is already aligned, adding (N-1) stays below the
 * next boundary, so the result is unchanged.
 * ------------------------------------------------------- */
static inline uint32_t align_up(uint32_t x, uint32_t N)
{
    assert(is_power_of_2(N));
    return (x + N - 1) & ~(N - 1);
}

/* -------------------------------------------------------
 * IS_ALIGNED(x, N)
 * Returns 1 if x is a multiple of N (N is power of 2).
 *
 * The low log2(N) bits of a multiple of N are all zero.
 * N-1 is a mask with exactly those low bits set.
 * ------------------------------------------------------- */
static inline int is_aligned(uint32_t x, uint32_t N)
{
    assert(is_power_of_2(N));
    return (x & (N - 1)) == 0;
}

/* -------------------------------------------------------
 * NEXT_POWER_OF_2(x)
 * Returns smallest power of 2 >= x.
 * Handles x=0 (returns 1) and x=1 (returns 1).
 *
 * Algorithm:
 *   1. Decrement to handle exact-power-of-2 inputs.
 *   2. Smear the highest set bit downward using OR-shifts.
 *      After 5 doublings (1+2+4+8+16 = 31 positions covered),
 *      all 32 bits below the highest are set to 1.
 *   3. Increment: the all-ones value + 1 = next power of 2.
 * ------------------------------------------------------- */
static inline uint32_t next_power_of_2(uint32_t x)
{
    if (x == 0) return 1;

    x--;              /* handle x already being a power of 2 */
    x |= x >> 1;     /* smear the top bit 1 position down */
    x |= x >> 2;     /* smear the top 2 bits 2 positions down */
    x |= x >> 4;     /* now 4 positions covered */
    x |= x >> 8;     /* now 8 positions covered */
    x |= x >> 16;    /* now 16 positions covered: all 32 bits filled */
    return x + 1;    /* next power of 2 */
}
```

### Python Solution

```python
def is_power_of_2(n: int) -> bool:
    """
    Return True if n is a positive power of 2.

    A power of 2 has exactly one bit set.
    n-1 flips all bits at and below the set bit.
    n & (n-1) is zero iff there is exactly one set bit.
    We also require n > 0 since 0 would otherwise pass.
    """
    return n > 0 and (n & (n - 1)) == 0


def align_down(x: int, N: int) -> int:
    """
    Round x DOWN to the nearest multiple of N (N must be a power of 2).

    ~(N-1) in Python uses arbitrary-precision two's complement,
    so we mask with 0xFFFFFFFF for 32-bit behavior.
    For generality, use (x // N) * N, but the bitwise form is idiomatic:
      x & ~(N-1)  -- clears the low log2(N) bits.
    """
    assert is_power_of_2(N), "N must be a power of 2"
    return x & ~(N - 1)


def align_up(x: int, N: int) -> int:
    """
    Round x UP to the nearest multiple of N (N must be a power of 2).

    Adding (N-1) guarantees we cross the next boundary if not aligned.
    Then mask down to the boundary: (x + N - 1) & ~(N - 1).
    """
    assert is_power_of_2(N), "N must be a power of 2"
    return (x + N - 1) & ~(N - 1)


def is_aligned(x: int, N: int) -> bool:
    """
    Return True if x is already aligned to N bytes (N is a power of 2).

    A multiple of N has its lowest log2(N) bits all zero.
    N-1 selects exactly those bits; if any are set, x is not aligned.
    """
    assert is_power_of_2(N), "N must be a power of 2"
    return (x & (N - 1)) == 0


def next_power_of_2(x: int) -> int:
    """
    Return the smallest power of 2 >= x.

    Step 1: x-1 handles the case where x is already a power of 2.
    Steps 2-6: OR-right-shift smears the highest set bit across all
               lower bit positions (covering 1+2+4+8+16 = 31 positions
               for a 32-bit value).
    Step 7: adding 1 to a value of the form 0b0...01...1 gives 0b0...10...0
            which is the next power of 2.

    For 32-bit values: shifts of 1,2,4,8,16 suffice.
    For 64-bit values: add a shift of 32.
    """
    if x <= 1:
        return 1
    x -= 1            # handle already-power-of-2
    x |= x >> 1
    x |= x >> 2
    x |= x >> 4
    x |= x >> 8
    x |= x >> 16      # covers all 32-bit values; add >> 32 for 64-bit
    return x + 1
```

---

## 6. Dry Run

### Example 1: ALIGN_UP / ALIGN_DOWN with N=8

```
x=13, N=8:
  Binary:  13 = 0000 1101
  N-1 = 7    = 0000 0111
  ~(N-1)     = 1111 1000   (mask that keeps bits 3+ intact)

  ALIGN_DOWN: 13 & ~7 = 0000 1000 = 8
  ALIGN_UP:  (13 + 7) & ~7 = 20 & ~7 = 0001 0100 & 1111 1000 = 0001 0000 = 16

x=16, N=8 (already aligned):
  ALIGN_DOWN: 16 & ~7 = 0001 0000 & 1111 1000 = 0001 0000 = 16  (no change)
  ALIGN_UP:  (16 + 7) & ~7 = 23 & ~7 = 0001 0111 & 1111 1000 = 0001 0000 = 16 (no change)

x=1, N=16:
  N-1 = 15 = 0000 1111
  ~(N-1)   = 1111 0000
  ALIGN_DOWN: 1 & ~15 = 0 (rounds down to 0)
  ALIGN_UP:  (1 + 15) & ~15 = 16 & ~15 = 0001 0000 & 1111 0000 = 0001 0000 = 16
```

### Example 2: IS_POWER_OF_2

```
n=1:   0001 & 0000 = 0,  n!=0 -> TRUE
n=2:   0010 & 0001 = 0,  n!=0 -> TRUE
n=3:   0011 & 0010 = 0010 != 0  -> FALSE
n=4:   0100 & 0011 = 0,  n!=0 -> TRUE
n=5:   0101 & 0100 = 0100 != 0  -> FALSE
n=6:   0110 & 0101 = 0100 != 0  -> FALSE
n=7:   0111 & 0110 = 0110 != 0  -> FALSE
n=8:   1000 & 0111 = 0,  n!=0 -> TRUE
n=0:   0000 & 1111 = 0, BUT n==0 -> FALSE (special case)
n=255: 1111 1111 & 1111 1110 = 1111 1110 != 0 -> FALSE
n=256: 1 0000 0000 & 0 1111 1111 = 0 -> TRUE
```

### Example 3: NEXT_POWER_OF_2 detailed trace

```
x=10:
  x-- -> 9 = 0000 1001
  |= >> 1: 0000 1001 | 0000 0100 = 0000 1101
  |= >> 2: 0000 1101 | 0000 0011 = 0000 1111
  |= >> 4: 0000 1111 | 0000 0000 = 0000 1111
  |= >> 8: no change
  |= >>16: no change
  +1     : 0001 0000 = 16 ✓

x=17:
  x-- -> 16 = 0001 0000
  |= >> 1: 0001 0000 | 0000 1000 = 0001 1000
  |= >> 2: 0001 1000 | 0000 0110 = 0001 1110
  |= >> 4: 0001 1110 | 0000 0001 = 0001 1111
  |= >> 8: 0001 1111 | 0000 0000 = 0001 1111
  |= >>16: no change
  +1     : 0010 0000 = 32 ✓

x=32 (already power of 2):
  x-- -> 31 = 0001 1111
  |= >> 1: 0001 1111 | 0000 1111 = 0001 1111
  |= >> 2: 0001 1111 | 0000 0111 = 0001 1111
  (all further shifts: no new bits)
  +1     : 0010 0000 = 32 ✓  (stays at 32, not bumped to 64)
```

### Step-by-step trace table: NEXT_POWER_OF_2(x=33)

```
  ┌──────┬───────────────┬──────────────────┬──────────────┐
  │ step │ operation     │ value (binary)   │ value (hex)  │
  ├──────┼───────────────┼──────────────────┼──────────────┤
  │  0   │ x             │ 0010 0001        │ 0x21         │
  │  1   │ x--           │ 0010 0000        │ 0x20         │
  │  2   │ |= x>>1       │ 0011 0000        │ 0x30         │
  │  3   │ |= x>>2       │ 0011 1100        │ 0x3C         │
  │  4   │ |= x>>4       │ 0011 1111        │ 0x3F         │
  │  5   │ |= x>>8       │ 0011 1111        │ 0x3F         │
  │  6   │ |= x>>16      │ 0011 1111        │ 0x3F         │
  │  7   │ x + 1         │ 0100 0000        │ 0x40 = 64    │ ✓
  └──────┴───────────────┴──────────────────┴──────────────┘
                                              ▶ smallest pow2 ≥ 33

  Notice how the "smear" propagates the highest set bit downward
  geometrically: after k steps, 2^k bits have been filled.
```

### Mini-Example: aligning a DMA buffer pointer

```
  Goal: round buffer base 0x40103057 up to a 64-byte (cache-line)
        boundary, then verify alignment.

  N = 64, mask = 63 = 0x3F, ~mask = 0xFFFFFFC0

  ALIGN_UP(0x40103057, 64):
      x + 63   = 0x40103096
      & ~mask  = 0x40103080      ← multiple of 64

  IS_ALIGNED(0x40103080, 64):
      x & 0x3F = 0x00            → ✓ aligned

  Number-line check (every 64 bytes):
      ... 0x40103040  0x40103080  0x401030C0 ...
              ▲          ▲             ▲
              │       0x40103057 →   (snapped here)
              already-passed
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ ALIGN_UP works because adding (N-1) is just enough  │
│ to push *any* misaligned value past the next        │
│ boundary, where the mask snaps it cleanly back.     │
└─────────────────────────────────────────────────────┘

### Edge Case: x = UINT32_MAX (overflow)

```
  x = 0xFFFFFFFF, N = 8

  ALIGN_UP(x, 8) = (x + 7) & ~7
                 = (0xFFFFFFFF + 7) & 0xFFFFFFF8
                 = 0x00000006 & 0xFFFFFFF8     ← x+7 wrapped!
                 = 0x00000000                  ← WRONG (silent overflow)

  Number-line view:
      ... 0xFFFFFFF0  0xFFFFFFF8  ────────▶  (wraps to 0)
                       ▲
                       │
                  0xFFFFFFFF  → cannot round UP, no aligned value exists

  Defensive form (overflow-safe):
      uint32_t align_up_safe(uint32_t x, uint32_t N) {
          if (x > UINT32_MAX - (N - 1)) return 0;   /* signal overflow */
          return (x + N - 1) & ~(N - 1);
      }

  Or equivalently using "add the deficit":
      uint32_t align_up_nooverflow(uint32_t x, uint32_t N) {
          return x + ((-x) & (N - 1));     /* may still overflow at extremes */
      }

  NEXT_POWER_OF_2(0x80000001):
      after smear: 0xFFFFFFFF
      + 1        : 0x00000000   ← also overflows; document or assert.
```

### Mini-Example: ALIGN_DOWN traces for N=4 across a small range

```
  ┌─────┬─────┬──────────────┬─────────────┐
  │  x  │ hex │ x & ~3 (bin) │ ALIGN_DOWN  │
  ├─────┼─────┼──────────────┼─────────────┤
  │  0  │  0  │ 0000         │      0      │
  │  1  │  1  │ 0000         │      0      │
  │  2  │  2  │ 0000         │      0      │
  │  3  │  3  │ 0000         │      0      │
  │  4  │  4  │ 0100         │      4      │  ▶ boundary
  │  5  │  5  │ 0100         │      4      │
  │  7  │  7  │ 0100         │      4      │
  │  8  │  8  │ 1000         │      8      │  ▶ boundary
  └─────┴─────┴──────────────┴─────────────┘
```

---

## 7. Complexity Analysis

| Function          | Time | Space | Notes                                         |
|-------------------|------|-------|-----------------------------------------------|
| is_power_of_2     | O(1) | O(1)  | 2 operations: compare and AND                 |
| align_down        | O(1) | O(1)  | 1 subtract, 1 NOT, 1 AND                      |
| align_up          | O(1) | O(1)  | 1 add, 1 subtract, 1 NOT, 1 AND              |
| is_aligned        | O(1) | O(1)  | 1 subtract, 1 AND, 1 compare                  |
| next_power_of_2   | O(1) | O(1)  | 5 OR-shifts + 1 add (fixed for 32-bit input)  |

All functions are constant time and use no memory. They compile to 3-6 machine instructions each with no branches (except the n!=0 check in is_power_of_2).

**Alternative for next_power_of_2 using `__builtin_clz`:**

```c
/* Count leading zeros: clz(x) gives position of highest set bit */
static inline uint32_t next_power_of_2_fast(uint32_t x)
{
    if (x <= 1) return 1;
    return 1u << (32 - __builtin_clz(x - 1));
}
```

This compiles to a single `BSR` (x86) or `CLZ` (ARM) instruction — even faster than the OR-shift version.

### Comparison/Tradeoff Table — alignment styles

```
  ┌───────────────────────┬──────────┬──────────┬─────────────┬────────────┐
  │ Approach              │  cycles  │ N flex.  │ overflow    │ readability│
  ├───────────────────────┼──────────┼──────────┼─────────────┼────────────┤
  │ (x + N-1) & ~(N-1)    │   ~2     │ pow2 only│ wraps at top│ idiomatic  │
  │ ((x+N-1)/N)*N         │  ~25     │ ANY N    │ wraps at top│ obvious    │
  │ x + (-x & (N-1))      │   ~3     │ pow2 only│ wraps at top│ tricky     │
  │ roundup() macro (ker) │   ~2     │ ANY N    │ wraps at top│ readable   │
  │ 1u<<(32-clz(x-1))     │   ~3     │ POW2 out │ x>2^31 ovfl │ obscure    │
  └───────────────────────┴──────────┴──────────┴─────────────┴────────────┘

  Linux kernel macros for reference:
    #define ALIGN(x, a)        __ALIGN_KERNEL((x), (a))
    #define IS_ALIGNED(x, a)   (((x) & ((typeof(x))(a) - 1)) == 0)
    #define roundup(x, y)      ((((x) + ((y) - 1)) / (y)) * (y))   ← ANY y

  Use the bitwise form when N is a compile-time power-of-2; use
  roundup() when N varies at runtime and may not be pow-of-2.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ ALIGN_UP and ALIGN_DOWN compile to 2-3 instructions │
│ each; division-based roundup() takes 20-30x longer. │
└─────────────────────────────────────────────────────┘

---

## 8. Follow-up / Optimization

### What if N is not a power of 2?

If you need alignment to a non-power-of-2 N (unlikely in hardware contexts):

```c
/* General case: works for any N, but requires division */
uint32_t align_up_general(uint32_t x, uint32_t N) {
    return ((x + N - 1) / N) * N;
}
```

Division is typically 10-30x slower than the bitwise version.

### Overflow risk in ALIGN_UP

```c
/* Potential overflow: if x is near UINT32_MAX and N > 1 */
align_up(0xFFFFFFF8, 8)
  = (0xFFFFFFF8 + 7) & ~7
  = 0x00000007 & ~7   <- wrapped around! Result = 0, WRONG!

Safe version using subtraction:
uint32_t align_up_safe(uint32_t x, uint32_t N) {
    /* equivalent: next multiple of N that is > (x - 1) */
    if (x == 0) return 0;
    return (x - 1 + N) & ~(N - 1);  /* still overflows at extremes */
    /* truly safe: */
    return x + ((-x) & (N - 1));    /* adds the remainder needed */
}
```

The production QURT code avoids this by design: packet sizes are bounded well within `uint32_t`.

### Cache-line alignment for false-sharing prevention

A recurring pattern in the DSP queue (see Q18) is aligning two data structures to separate cache lines:

```c
#define CACHELINE_SIZE  64  /* 64 bytes on ARM Cortex-A/Hexagon */

struct queue_state {
    uint32_t position;
    uint32_t count;
    uint8_t  _pad[ALIGN_UP(8, CACHELINE_SIZE) - 8];  /* pad to 64 bytes */
} __attribute__((aligned(64)));
```

This ensures that the reader's `struct queue_state` and the writer's `struct queue_state` occupy different cache lines. Without alignment, they might share a cache line, causing "false sharing" — every read invalidates the writer's cache entry and vice versa, serializing what should be independent accesses.

---

## 9. Connection to Production Code

**File:** `platform/fastrpc_dspqueue/inc/dspqueue_shared.h`

The production macros used directly in the DSP queue implementation:

```c
#define ALIGN_UP_TO_8(x)  (((x) + 7) & ~7)
#define IS_ALIGNED_8(x)   (((x) & 7) == 0)
```

These appear in the write path to ensure every packet occupies a multiple-of-8 bytes in the ring buffer:

```c
uint32_t packet_size = ALIGN_UP_TO_8(payload_len + sizeof(uint64_t));
```

The 8-byte alignment requirement comes from QURT (Qualcomm Real-time OS), which mandates 8-byte-aligned memory access for its inter-processor shared memory region. Misaligned accesses on Hexagon generate a hardware exception.

The `IS_ALIGNED_8` macro is used in assertions during development builds to verify that calculated offsets are always valid before use:

```c
assert(IS_ALIGNED_8(queue->write_position));
```

The `IS_POWER_OF_2` pattern also appears implicitly in the ring buffer size validation: the queue length must be a power of 2 for the wrap-around modulo to reduce to a bitwise AND (see Q18 for details).
