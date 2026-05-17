# Q31: Linux Bitmap — Find N Consecutive Zero Bits

**Difficulty:** Medium
**Topic:** Linux bitmap, bitwise scan, buddy allocator
**Source:** Linux `lib/bitmap.c` — `bitmap_find_next_zero_area()`

---

## 1. Problem Statement

Large bitmaps are used throughout the Linux kernel to track free/used resources: physical page frames in the buddy allocator, interrupt vectors in the IO-APIC, IOMMU contiguous-region maps, DMA coherent pools, and more.

A common operation is: *find the lowest bit-position `p >= offset` at which `size` consecutive zero bits exist, with `p` aligned to `(align_mask + 1)`.*

**Function signature:**

```c
unsigned long bitmap_find_next_zero_area(
    unsigned long *bitmap,   /* pointer to the first word of the bitmap */
    unsigned long nbits,     /* total number of valid bits in the bitmap */
    unsigned long offset,    /* search start position (inclusive)         */
    unsigned int  size,      /* number of consecutive zero bits needed    */
    unsigned long align_mask /* alignment = (align_mask + 1), power-of-2  */
);
```

Returns the first valid position, or `nbits` if no free area is found.

**Constraints:**

| Parameter    | Range / Constraint                                           |
|--------------|--------------------------------------------------------------|
| `nbits`      | 1 .. ULONG_MAX; bitmap has `BITS_TO_LONGS(nbits)` words     |
| `offset`     | 0 .. nbits-1                                                 |
| `size`       | 1 .. nbits                                                   |
| `align_mask` | 0 (no alignment), or (power-of-2 - 1): 1, 3, 7, 15, …      |
| Word width   | 64 bits (`unsigned long` on LP64 systems)                    |
| Performance  | Must scan word-at-a-time: O(nbits/64), not O(nbits)         |

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                  bitmap_find_next_zero_area()
                              │
                              ▼
           ┌─────────────────────────────────────┐
           │  start = offset                     │
           └─────────────────────────────────────┘
                              │
        ┌─────────────────────┴─────────────────────┐
        │                                           │
        ▼                                           │
┌────────────────────┐                              │
│ find_next_zero_bit │  scans word-at-a-time        │
│   (word skip via   │  using ~word + ctzl()        │
│    ctzl(~word))    │                              │
└─────────┬──────────┘                              │
          │ zero_pos                                │
          ▼                                         │
┌──────────────────────┐                            │
│ ALIGN_UP to boundary │  p = (z+mask) & ~mask      │
│  p + size > nbits ?  │──────► return nbits ──────►┘ FAIL
└─────────┬────────────┘
          │
          ▼
┌──────────────────────┐
│   find_next_bit      │  obstacle inside [p,p+size)?
│   in [p, p+size)     │
└─────────┬────────────┘
          │
   ┌──────┴──────────────────────────┐
   │                                 │
 obstacle                       no obstacle
   │                                 │
   ▼                                 ▼
┌─────────────────────┐    ┌──────────────────┐
│ start = obstacle+1  │    │  return p        │
│ ── retry ──────────►│    │  (SUCCESS)       │
└─────────────────────┘    └──────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Two helpers (find_next_zero_bit + find_next_bit)    │
│ each scan word-at-a-time; the outer loop strictly   │
│ advances 'start' so termination is guaranteed.      │
└─────────────────────────────────────────────────────┘

### The bitmap data structure

The kernel bitmap is just an array of `unsigned long` words packed in little-endian bit order: bit `k` lives in word `k / BITS_PER_LONG` at bit-position `k % BITS_PER_LONG`.

```
Bit index:  63 .. 0 | 127 .. 64 | 191 .. 128 | ...
            word[0]    word[1]      word[2]
```

A bit value of **0** means "free"; **1** means "used".

### Why word-at-a-time?

A naive byte loop over a 1 GB bitmap (128 M bits) would inspect 128 M bytes. A word-at-a-time scan inspects only 2 M 64-bit words. If a word is all-ones (all used), we can skip 64 bits in one comparison.

### The alignment constraint

`align_mask` encodes a power-of-2 alignment. If `align_mask = 7`, the returned position must be a multiple of 8. The trick:

```
next aligned position >= start:
    p = (start + align_mask) & ~align_mask
```

This is exactly `ALIGN_UP(start, align_mask + 1)`.

### The consecutive-zero check

Once we have a candidate start position `p`, we must verify that bits `[p, p + size - 1]` are all zero. The function `find_next_bit(bitmap, end, p)` finds the next set bit from position `p`; if that position is `>= p + size`, the area is entirely free.

If a set bit is found inside the candidate range, we cannot start at `p`; we must advance `p` past that set bit (with realignment) and retry.

---

## 3. Visual Walkthrough

### 3.1 Bitmap layout and word boundaries

```
nbits = 192, BITS_PER_LONG = 64

  word[0]           word[1]           word[2]
 ┌────────────────┬────────────────┬────────────────┐
 │ bits [0 .. 63] │bits[64 ..127] │bits[128..191] │
 └────────────────┴────────────────┴────────────────┘
        ^                ^                ^
     word index 0     word index 1     word index 2
```

### 3.2 Partial-word masking for the last word

The last word may contain fewer than 64 valid bits. The invalid high bits must be treated as **set** (used), otherwise a search might return an out-of-range position.

```
nbits = 70, last valid bit = 69

word[0]: bits 0..63   (full word, all valid)
word[1]: bits 64..69  (only 6 valid bits, bits 70..63 are padding)

Raw word[1] stored value:  ? ? ? ? ? ? ? ? ? ? ...  b69 b68 b67 b66 b65 b64
bit positions:            63 62 61 60 59 58 57 56 ...   5   4   3   2   1   0

Mask for valid bits in the last word:
    last_word_mask = (1UL << (nbits % 64)) - 1
                   = (1UL << 6) - 1
                   = 0x000000000000003F    (bits 0..5 valid)

To make padding bits appear as "used":
    word[1] |= ~last_word_mask             (set bits 6..63)

Now find_next_zero_bit will not return positions 70..127.
```

### 3.3 Step-by-step scan example

```
bitmap = 192 bits, offset=0, size=4, align_mask=3 (align to 4)

Initial state (showing bit values, 0=free, 1=used):
  pos:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 ...
  val:  1  1  1  0  1  1  0  0  0  0  1  1  0  0  0  0 ...

Step 1: Start search from offset=0.
        Align 0 to multiple of 4: p = (0 + 3) & ~3 = 0.

Step 2: Find next zero bit from position 0.
        Positions 0,1,2 are used; position 3 is free.
        zero_start = 3.

Step 3: Align zero_start up to next multiple of 4:
        p = (3 + 3) & ~3 = 6 & ~3 = 4.

Step 4: Check if bits [4, 4+4-1] = [4..7] are all zero.
        find_next_bit from pos 4 up to pos 8.
        Position 4 is used! set_bit_pos = 4.

Step 5: Advance past the set bit: new search start = 4 + 1 = 5.
        Align: p = (5 + 3) & ~3 = 8.

Step 6: Find next zero bit from pos 8.
        Positions 8..9 are free, so zero_start = 8.
        Align: p = (8 + 3) & ~3 = 8 (already aligned).

Step 7: Check bits [8..11]: all zero? find_next_bit in [8,12).
        Position 10 is used! set_bit_pos = 10.

Step 8: Advance past 10: new start = 11. Align: p = (11+3)&~3 = 12.

Step 9: Find next zero from pos 12: zero_start = 12.
        Align: p = 12 (already aligned).

Step 10: Check bits [12..15]: all zero?
         find_next_bit in [12, 16) -> returns 16 (past end of range).
         SUCCESS! Return p = 12.

┌─────────────────────────────────────────────────────────────┐
│  Result: 4 consecutive zero bits starting at position 12    │
│  aligned to 4.                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 Word-by-word scan with cursor and free-run coloring

```
nbits = 192,  size = 5,  align_mask = 0,  cursor = ▼

word[0] = 1111 0000 0000 1111  0000 0000 1111 1111
          1111 0000 0000 0000  0000 0000 0000 0001
                ────────────                ──── ◀ bit-runs of 0
                  free-run:8                  free-run:5
   ▼cursor at bit 0
   scan ───►  ctzl(~word) finds first 0 bit at pos 4

word[1] = 0000 0000 0000 0000  0000 0000 0000 0000  ◀ ALL ZERO (free)
          0000 0000 0000 0000  0000 0000 0000 0000
          ──────────────────────────────────────── 64-bit free run!

word[2] = 1111 1111 1111 1111  1111 1111 1111 1111
          1111 1111 1111 1111  1111 1111 1111 0000
                                              ──── 4-bit free run at end

         Color legend:
           ──── = free (0-bit run)
           1...1 = used run (skip word entirely if all-ones)
```

### 3.5 Partial-word mask at boundaries

```
First-word mask (skip bits below 'start'):
  start = 5,  bit_idx = 5 % 64 = 5
  mask = (1 << 5) - 1 = 0x1F = 0000 0000 ... 0001 1111
                                             ▲low bits to OR-in
  tmp  = ~(word | mask)
         └── forces bits 0..4 to appear "used", invert rest

Last-word mask (cap at nbits):
  nbits = 70,  last word index = 1,  valid bits = 6
  last_word_mask = (1 << 6) - 1 = 0x3F
  word[1] |= ~last_word_mask   ◀ pads bits 6..63 with 1 (used)

  word[1]:  ▓▓▓▓ ▓▓▓▓ ▓▓▓▓ ▓▓▓▓  ▓▓▓▓ ▓▓▓▓ ▓▓?? ????
            └─── padding bits forced to 1 ──┘  └valid┘
```

### 3.6 Step-by-step trace table (nbits=128, offset=0, size=4, align_mask=3)

```
bitmap bits 0..15:  1 1 0 0  1 1 0 0  0 0 1 1  0 0 0 0
                    └──used┘ └─2free┘ └free┘└used┘└─4free┘
                              (gap=2)        (need 4)

┌─────┬────────┬───────────┬──────────┬─────┬───────────┬──────────────┐
│Iter │ start  │ zero_pos  │ p (alg.) │ end │ obstacle  │  next start  │
├─────┼────────┼───────────┼──────────┼─────┼───────────┼──────────────┤
│  1  │   0    │     2     │    4     │  8  │    4      │      5       │
│  2  │   5    │     6     │    8     │ 12  │   10      │     11       │
│  3  │  11    │    12     │   12     │ 16  │  none(=16)│  RETURN 12   │
└─────┴────────┴───────────┴──────────┴─────┴───────────┴──────────────┘

Result: position 12 (4 free aligned-to-4 bits at [12..15])  ✓
```

### 3.7 Word-at-a-time skip visualized

```
Scanning a large bitmap where words 0..9 are fully used (all 1s):

  word[0]  = 0xFFFFFFFFFFFFFFFF  -> all 64 bits used, skip
  word[1]  = 0xFFFFFFFFFFFFFFFF  -> all 64 bits used, skip
  ...
  word[9]  = 0xFFFFFFFFFFFFFFFF  -> all 64 bits used, skip
  word[10] = 0x000000000000FF00  -> has some zeros!

find_next_zero_bit uses __builtin_ctzl(~word) to jump directly
to word[10] without inspecting the 640 individual bits in words 0-9.
That's 640 bit-inspections replaced by 10 word comparisons.
```

---

## 4. Approach & Algorithm

```
function bitmap_find_next_zero_area(bitmap, nbits, offset, size, align_mask):
    start = offset
    loop:
        # 1. Find the next zero bit at or after 'start'
        zero_pos = find_next_zero_bit(bitmap, nbits, start)
        if zero_pos >= nbits:
            return nbits   # no free bit found at all

        # 2. Align zero_pos up to the required alignment
        p = (zero_pos + align_mask) & ~align_mask
        if p + size > nbits:
            return nbits   # aligned start would exceed bitmap

        # 3. Verify that [p, p+size) are all zero
        set_pos = find_next_bit(bitmap, p + size, p)
        if set_pos >= p + size:
            return p       # entire range is free: SUCCESS

        # 4. A set bit was found inside the candidate range.
        #    Restart search just past that set bit.
        start = set_pos + 1
```

**Key helpers:**

- `find_next_zero_bit(bitmap, size, offset)`: scans word-at-a-time using `~word` to invert; finds first zero.
- `find_next_bit(bitmap, size, offset)`: scans word-at-a-time for first set bit.
- Both use `__builtin_ctzl` (count trailing zeros) to find the bit within a word in O(1).

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <limits.h>

#define BITS_PER_LONG   64
#define BITS_TO_LONGS(n) (((n) + BITS_PER_LONG - 1) / BITS_PER_LONG)

/* -------------------------------------------------------------------
 * find_next_zero_bit_simple()
 *
 * Scan the bitmap word-at-a-time starting from 'start', looking for
 * the first bit that is ZERO (i.e. free).
 *
 * We invert each word (~word) so zeros become ones, then use ctzl()
 * (count trailing zeros) to locate the lowest set bit in the inverted
 * word — which corresponds to the lowest zero in the original word.
 *
 * Partial first word: mask off the bits BEFORE 'start' by OR-ing them
 * to 1 in the inverted sense (force them to appear "used" so they are
 * skipped).
 * ------------------------------------------------------------------- */
static unsigned long find_next_zero_bit(const unsigned long *bitmap,
                                         unsigned long nbits,
                                         unsigned long start)
{
    unsigned long word_idx = start / BITS_PER_LONG;
    unsigned long bit_idx  = start % BITS_PER_LONG;
    unsigned long nwords   = BITS_TO_LONGS(nbits);
    unsigned long tmp;

    if (start >= nbits)
        return nbits;

    /* Handle the first (partial) word.
     * We only want zeros at bit_idx and above; force lower bits to 1
     * by OR-ing in a mask of bits [0 .. bit_idx-1] before inverting. */
    tmp = ~(bitmap[word_idx] | ((1UL << bit_idx) - 1));
    /*     ^^^^^^^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^
     *     invert the word     force low bits to appear "used"
     *     so zeros -> ones
     */

    /* If partial-word inversion has any set bits, the first zero is here */
    if (tmp)
        goto found;

    /* Scan subsequent full words */
    for (word_idx++; word_idx < nwords; word_idx++) {
        tmp = ~bitmap[word_idx];
        if (tmp) {
            /* Found a word with at least one zero bit.
             * BUT: if this is the last word, high bits beyond nbits
             * are undefined. We must not return a position >= nbits.
             * Handled by the final range check below. */
            goto found;
        }
    }
    return nbits;   /* no zero bit found in the entire range */

found:
    /* __builtin_ctzl: count trailing zeros -> position of lowest 1 in tmp.
     * tmp had zeros-inverted-to-ones, so this is the position of the
     * first zero in the original word. */
    return min(word_idx * BITS_PER_LONG + __builtin_ctzl(tmp), nbits);
}

/* -------------------------------------------------------------------
 * find_next_bit()
 *
 * Same structure as find_next_zero_bit, but looks for a SET bit.
 * Does NOT invert; instead masks off bits before 'start'.
 * ------------------------------------------------------------------- */
static unsigned long find_next_bit(const unsigned long *bitmap,
                                    unsigned long nbits,
                                    unsigned long start)
{
    unsigned long word_idx = start / BITS_PER_LONG;
    unsigned long bit_idx  = start % BITS_PER_LONG;
    unsigned long nwords   = BITS_TO_LONGS(nbits);
    unsigned long tmp;

    if (start >= nbits)
        return nbits;

    /* Mask off bits below 'start' in the first word.
     * We want set bits at bit_idx and above; zero the lower bits. */
    tmp = bitmap[word_idx] & (~0UL << bit_idx);

    if (tmp)
        goto found;

    for (word_idx++; word_idx < nwords; word_idx++) {
        tmp = bitmap[word_idx];
        if (tmp)
            goto found;
    }
    return nbits;

found:
    return min(word_idx * BITS_PER_LONG + __builtin_ctzl(tmp), nbits);
}

/* -------------------------------------------------------------------
 * bitmap_find_next_zero_area()
 *
 * Main function: find the lowest aligned position >= offset where
 * 'size' consecutive bits are all zero.
 *
 * Loop invariant: 'start' always advances monotonically, guaranteeing
 * termination. In the worst case (no free area), every set bit inside
 * candidate ranges advances 'start', and we reach nbits.
 * ------------------------------------------------------------------- */
unsigned long bitmap_find_next_zero_area(unsigned long *bitmap,
                                          unsigned long  nbits,
                                          unsigned long  offset,
                                          unsigned int   size,
                                          unsigned long  align_mask)
{
    unsigned long index, end, i;

    for (;;) {
        /* Step 1: find the next zero bit starting from 'offset'.
         * This is our tentative free-area start (before alignment). */
        index = find_next_zero_bit(bitmap, nbits, offset);

        /* Step 2: Round 'index' UP to the required alignment.
         * align_mask = (alignment - 1), so:
         *   aligned = (index + align_mask) & ~align_mask
         * This is identical to ALIGN_UP(index, align_mask+1). */
        index = (index + align_mask) & ~align_mask;

        /* Step 3: Check that the aligned start still fits in the bitmap */
        end = index + size;
        if (end > nbits)
            return nbits;   /* no room: give up */

        /* Step 4: Check that ALL bits in [index, end) are zero.
         * find_next_bit returns the first SET bit in [index, end).
         * If it returns >= end, the entire range is free. */
        i = find_next_bit(bitmap, end, index);
        if (i == end)
            return index;   /* success: 'size' zeros found at 'index' */

        /* Step 5: Bit i is set inside our candidate range.
         * We cannot place the allocation at 'index'.
         * Advance 'offset' just past the obstacle so the next
         * iteration starts searching from there.
         * This is the key loop-progress guarantee: 'offset' strictly
         * increases each iteration (i >= index >= offset, so i+1 > offset). */
        offset = i + 1;
    }
}
```

### Python Solution

```python
def find_next_zero_bit(bitmap: list[int], nbits: int, start: int) -> int:
    """
    Find the lowest zero bit in bitmap[0..nbits) at position >= start.

    bitmap: list of 64-bit integers (words), little-endian bit order.
    Returns nbits if no zero bit exists.

    Word-at-a-time strategy:
      - Invert the word so zeros become ones.
      - Mask off bits before 'start' in the first partial word.
      - Use (word & -word) to isolate the lowest set bit, then ctz.
    """
    BITS = 64
    if start >= nbits:
        return nbits

    word_idx = start // BITS
    bit_idx  = start % BITS
    nwords   = (nbits + BITS - 1) // BITS

    # First partial word: force bits [0..bit_idx-1] to appear "used"
    mask = (1 << bit_idx) - 1          # mask of bits below start
    tmp = (~bitmap[word_idx]) & ~mask  # invert + clear low bits
    tmp &= (1 << BITS) - 1            # keep only 64 bits (Python is bignum)

    if tmp:
        pos = word_idx * BITS + (tmp & -tmp).bit_length() - 1
        return min(pos, nbits)

    for word_idx in range(word_idx + 1, nwords):
        tmp = (~bitmap[word_idx]) & ((1 << BITS) - 1)
        if tmp:
            pos = word_idx * BITS + (tmp & -tmp).bit_length() - 1
            return min(pos, nbits)

    return nbits


def find_next_bit(bitmap: list[int], nbits: int, start: int) -> int:
    """
    Find the lowest SET bit in bitmap[0..nbits) at position >= start.

    Mirrors find_next_zero_bit but without inversion.
    """
    BITS = 64
    if start >= nbits:
        return nbits

    word_idx = start // BITS
    bit_idx  = start % BITS
    nwords   = (nbits + BITS - 1) // BITS

    # Clear bits below 'start' in the first word
    tmp = bitmap[word_idx] & (~((1 << bit_idx) - 1))
    tmp &= (1 << BITS) - 1

    if tmp:
        pos = word_idx * BITS + (tmp & -tmp).bit_length() - 1
        return min(pos, nbits)

    for word_idx in range(word_idx + 1, nwords):
        tmp = bitmap[word_idx] & ((1 << BITS) - 1)
        if tmp:
            pos = word_idx * BITS + (tmp & -tmp).bit_length() - 1
            return min(pos, nbits)

    return nbits


def bitmap_find_next_zero_area(bitmap: list[int],
                                nbits: int,
                                offset: int,
                                size: int,
                                align_mask: int) -> int:
    """
    Find the lowest aligned position >= offset where 'size' consecutive
    bits in bitmap are all zero.

    Args:
        bitmap:     list of 64-bit words; bit k is in bitmap[k//64] at
                    position (k % 64).
        nbits:      total number of valid bits.
        offset:     start searching from this bit position.
        size:       number of consecutive free bits needed.
        align_mask: alignment = align_mask + 1 (must be power-of-2 - 1).
                    Pass 0 for no alignment constraint.

    Returns:
        First valid position, or nbits if not found.

    The loop always terminates because 'offset' strictly increases
    each iteration: the obstacle bit i satisfies i >= index >= offset,
    so i + 1 > offset.
    """
    while True:
        # Step 1: next zero bit at or after offset
        index = find_next_zero_bit(bitmap, nbits, offset)

        # Step 2: align up to required boundary
        index = (index + align_mask) & ~align_mask

        # Step 3: bounds check
        end = index + size
        if end > nbits:
            return nbits

        # Step 4: verify entire range [index, end) is zero
        i = find_next_bit(bitmap, end, index)
        if i == end:
            return index   # found: all 'size' bits are free

        # Step 5: obstacle at position i; advance past it
        offset = i + 1
```

---

## 6. Dry Run

### Concrete example: nbits=128, offset=0, size=3, align_mask=3 (align to 4)

```
Bitmap (128 bits, shown as 0=free 1=used):
Position: 00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15
Value:      1  1  0  0  1  0  0  0  0  0  0  0  0  0  0  0

Word[0] = 0x...0000000000000037  (bits 0,1,4 set; rest clear)
Word[1] = 0x0000000000000000    (all free)

--- Iteration 1 ---
offset = 0
Step 1: find_next_zero_bit from 0
        word[0] inverted & ~mask(0) = ~0x37 & ~0 = 0xFFFFFFFFFFFFFFC8
        lowest set bit of 0xFFFFFFFFFFFFFFC8: bit 3 (ctz = 3)
        zero_pos = 0*64 + 3 = 3
Step 2: align up: index = (3 + 3) & ~3 = 6 & ~3 = 4
Step 3: end = 4 + 3 = 7  (fits within 128)
Step 4: find_next_bit in [4, 7)
        word[0] = 0x37, mask off bits [0..3]: 0x37 & ~0xF = 0x30
        lowest set bit of 0x30: bit 4 (ctz = 4)
        set_pos = 4
Step 5: obstacle at 4; offset = 5

--- Iteration 2 ---
offset = 5
Step 1: find_next_zero_bit from 5
        word[0] inverted, mask off bits [0..4]: ~0x37 & ~0x1F = ~0x37 & 0xFFFFFFFFFFFFFFE0
        = 0xFFFFFFFFFFFFFFC8 & 0xFFFFFFFFFFFFFFE0 = 0xFFFFFFFFFFFFFFC0
        lowest bit: bit 6 (ctz = 6), but bit 5 is also zero in original...
        Wait: 0x37 = 0b110111, so bit 5 = 0 (free). Let's redo:
        word[0] = 0x37 = 0b00110111  (bits 0,1,2,4,5 set? No: 0x37 = 55 = 32+16+4+2+1)
                       = 0b00110111
        bit 0: 1, bit 1: 1, bit 2: 1, bit 3: 0, bit 4: 1, bit 5: 1, bit 6: 0

        So from offset=5: next zero in word[0] starting at bit 5.
        mask = (1<<5)-1 = 0x1F
        tmp = (~0x37) & ~0x1F = 0xFFFFFFFFFFFFFFC8 & 0xFFFFFFFFFFFFFFE0
            = 0xFFFFFFFFFFFFFFC0
        lowest bit of 0xFFFFFFFFFFFFFFC0: bit 6 (ctz=6)
        zero_pos = 6

Step 2: align: index = (6 + 3) & ~3 = 9 & ~3 = 8
Step 3: end = 8 + 3 = 11
Step 4: find_next_bit in [8, 11)
        word[0] = 0x37, bits [8..10] are all 0 (0x37 only has bits 0-5 set).
        tmp = 0x37 & (~0xFF) = 0 for bits 8-63 in word[0] -> no set bit.
        find_next_bit returns 11 (past end of range, equals end).
Step 4: i = 11 == end = 11  -> SUCCESS!

Result: position 8  (3 consecutive free bits at positions 8, 9, 10, aligned to 4)

Verification:
  Position 8: bit 8 of 0x37 -> (0x37 >> 8) & 1 = 0  (free) ✓
  Position 9: free ✓
  Position 10: free ✓
  8 % 4 == 0  ✓ (aligned to 4)
```

---

## 7. Complexity Analysis

### Mini-Example: Smallest non-trivial search

```
nbits = 16,  bitmap = 0xF0F0  (1111 0000 1111 0000)
offset = 0,  size = 3,  align_mask = 0  (no alignment)

word[0] = 0x...000000000000F0F0

Iter 1: start = 0
  find_next_zero_bit(0): tmp = ~0xF0F0 = 0x...0F0F
                         ctzl  = bit 0  → zero_pos = 0
  align: p = 0
  end = 3,  fits in nbits=16
  find_next_bit in [0,3): word & ~0 = 0xF0F0
                          but mask off below 0: tmp = 0xF0F0
                          ctzl(0xF0F0) = 4
                          set_pos = 4 ≥ 3 → ENTIRE [0,3) IS ZERO  ✓

Result: position 0  (bits 0,1,2 are all zero)

Verification: 0xF0F0 = 1111 0000 1111 0000  bits 0,1,2,3 all = 0 ✓
```

### Edge Case: Zero-area at very end of bitmap, partial word

```
nbits = 70  (last word has only 6 valid bits: 64..69)
size  = 5,  offset = 0,  align_mask = 0

bitmap layout:
  word[0] = 0xFFFFFFFFFFFFFFFF      (all 64 bits used)
  word[1] = ?? padded to 0x...FFFFFFFFFFFFFFC0 ??

  Valid bits 64..69 = 0b000000  (free zone we want)
  Padding bits 70..127 forced to 1 by   word[1] |= ~last_word_mask
  where last_word_mask = (1 << 6) - 1 = 0x3F.

  Stored word[1]:  1111 1111 ... 1111 1100 0000
                   └── padding (used) ──┘└valid┘

Iter 1: start = 0
  find_next_zero_bit: word[0] all-ones → skip
                      word[1] = 0xFFFF...FFC0
                      tmp = ~word[1] = 0x...0000003F
                      ctzl  = 0  → pos = 64
  align: p = 64
  end = 64+5 = 69 ≤ 70  ✓
  find_next_bit in [64,69):
       word[1] & (mask off below 64) = 0xFFFF...FFC0 & 0xFFFF...FFFFFFFF
                                     = 0xFFFF...FFC0
       But we also clip to bits below end=69:
         set_pos = ctzl(...) = 6 from word-base = 64+6 = 70
         70 ≥ 69 → ENTIRE [64,69) IS ZERO  ✓

Result: position 64  (5 zero bits at [64..68])

If size were 7, end = 71 > nbits = 70 → return nbits (no room).
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Padding bits beyond nbits MUST be kept set to 1; the│
│ partial-word mask is the cornerstone that lets the  │
│ word-at-a-time scan be safe without an explicit     │
│ per-bit bounds check.                               │
└─────────────────────────────────────────────────────┘

### Comparison: Word vs Bit vs SIMD scan strategies

```
┌────────────────────┬──────────┬──────────┬─────────────────────────┐
│ Approach           │ Time     │ Memory BW│ When to choose          │
├────────────────────┼──────────┼──────────┼─────────────────────────┤
│ Bit-at-a-time      │ O(N)     │ N/8 B    │ Tiny bitmaps (<256 bits)│
│  (scalar loop)     │  64x     │   1x     │ Easy to verify by hand  │
│                    │  slower  │          │                         │
├────────────────────┼──────────┼──────────┼─────────────────────────┤
│ Word-at-a-time     │ O(N/64)  │ N/8 B    │ Default; what kfifo,    │
│  + ctzl(~word)     │   1x     │   1x     │ buddy alloc, IOMMU use  │
│                    │ baseline │          │                         │
├────────────────────┼──────────┼──────────┼─────────────────────────┤
│ AVX2 / SSE2        │ O(N/256) │ N/8 B    │ Huge bitmaps (>1MB)     │
│  cmpeq + movemask  │  ~4x     │   1x     │ Long all-ones runs      │
│                    │  faster  │          │ Server x86-64 only      │
├────────────────────┼──────────┼──────────┼─────────────────────────┤
│ HVX vany (Hexagon) │ O(N/1024)│ N/8 B    │ ADSP w/ HVX 1024-bit    │
│  per 128-byte chunk│  ~16x    │   1x     │ vector (V65+)           │
└────────────────────┴──────────┴──────────┴─────────────────────────┘

Throughput scaling is dominated by memory bandwidth once the bitmap
exceeds L2 cache; SIMD wins primarily on dense (mostly-used) bitmaps
where many words can be skipped per memory access.
```



| Operation                   | Time          | Space  | Notes                                          |
|-----------------------------|---------------|--------|------------------------------------------------|
| `find_next_zero_bit`        | O(nbits / 64) | O(1)   | Skips full words; uses `ctzl` per word         |
| `find_next_bit`             | O(nbits / 64) | O(1)   | Same structure                                 |
| `bitmap_find_next_zero_area`| O(nbits / 64) | O(1)   | Each iteration advances by >= 1 bit; total     |
|                             |               |        | loop body executes at most O(nbits) times, but |
|                             |               |        | each find_* call does word-at-a-time scanning  |
| Naive bit-by-bit scan       | O(nbits)      | O(1)   | 64x slower on typical bitmaps                  |

**Amortized analysis:** The total work across all loop iterations is proportional to the number of words scanned. Each set bit encountered in a candidate range causes an advance of at least 1 position, but the find_* helpers already skip all-ones words. In practice the number of iterations is bounded by the number of "obstacles" encountered, which is at most `nbits`.

---

## 8. Follow-up / Optimization

### Edge case: size > nbits

```c
/* The aligned end might overflow unsigned long.
 * Linux uses: end = index + size; if (end > nbits || end < index) return nbits;
 * The second check catches unsigned wraparound. */
if (end > nbits || end < index)
    return nbits;
```

### Edge case: align_mask = 0 (no alignment required)

Alignment step becomes `(index + 0) & ~0 = index`. No overhead.

### SIMD optimization: AVX2 bulk zero-area scan

For very large bitmaps (hugepage bitmap for a 1 TB system = 256 M bits = 4 MB), AVX2 can process 256 bits per cycle:

```c
/* Pseudo-code: use _mm256_cmpeq_epi64 to find all-zero 256-bit chunks */
__m256i ones = _mm256_set1_epi64x(-1LL);
for (i = 0; i < nwords; i += 4) {
    __m256i v = _mm256_loadu_si256((__m256i*)&bitmap[i]);
    int mask = _mm256_movemask_epi8(_mm256_cmpeq_epi64(v, _mm256_setzero_si256()));
    if (mask != 0) { /* found a word with zeros, drill down */ }
}
```

### Hardware-specific: Hexagon HVX

On Hexagon DSP with HVX, `vany` instruction tests whether any element of a 128-byte vector is zero in a single cycle — useful for scanning free-page bitmaps in AudioReach memory pool allocators.

### Real-world caller: buddy allocator

```c
/* In mm/page_alloc.c — simplified */
pfn = bitmap_find_next_zero_area(
    zone->pageblock_flags,          /* bitmap of pageblocks        */
    zone->spanned_pages / pageblock_nr_pages,
    0,                              /* start from beginning        */
    1 << order,                     /* 2^order consecutive pages   */
    (1 << order) - 1                /* aligned to 2^order boundary */
);
```

This is exactly how `alloc_contig_range()` finds a contiguous hugepage-aligned region.

---

## 9. Connection to Production Code

**Linux source file:** `lib/bitmap.c`, function `bitmap_find_next_zero_area_off()` (the `_off` variant adds a sub-word offset parameter).

**Caller chain for IOMMU contiguous mapping:**

```
iommu_dma_alloc_iova()
  -> iommu_dma_alloc_rbtree() / iommu_dma_alloc_buddy()
     -> bitmap_find_next_zero_area()   [lib/bitmap.c]
        -> find_next_zero_bit()        [include/linux/bitops.h -> lib/find_bit.c]
```

**ADSP relevance** — `adsp_proc` memory pool allocators (e.g., in `platform/smmu/`) use equivalent logic to find contiguous physical pages for SMMU page-table entries. The same pattern also appears in QURT's heap allocator when carving out large aligned DMA-coherent buffers for AudioReach graph objects.

**Key invariant used in production:** the bitmap always has `(BITS_TO_LONGS(nbits) * BITS_PER_LONG - nbits)` padding bits at the end, and those padding bits are kept at **1** (used). This means `find_next_zero_bit` naturally stops at `nbits` without an explicit per-bit bounds check inside the inner loop.
