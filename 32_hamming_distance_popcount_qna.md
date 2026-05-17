# Q32: Hamming Distance via Popcount — Binary Feature Descriptor Matching

**Difficulty:** Easy
**Topic:** Binary descriptor matching, popcount, BRIEF/ORB
**Source:** OpenCV `modules/features2d/src/orb.cpp` — `HammingLUT`; ORB-SLAM2 `descriptorDistance()`

---

## 1. Problem Statement

ORB (Oriented FAST and Rotated BRIEF) is the dominant real-time feature detector/descriptor used in SLAM (Simultaneous Localization and Mapping), AR, and robotics. Each keypoint is described by a **256-bit binary vector** (32 bytes). Feature matching reduces to computing the **Hamming distance** between two such descriptors: the number of bit positions where they differ.

**Problem:** Given two binary feature descriptors, each 256 bits wide (stored as 4× `uint64_t` or 32× `uint8_t`), compute their Hamming distance.

**Implement three variants:**

| Variant | Method                              | Use Case                       |
|---------|-------------------------------------|--------------------------------|
| (a)     | Naive byte-by-byte lookup table     | Baseline; portable             |
| (b)     | `__builtin_popcountll` on 64-bit chunks | Fast scalar; any modern CPU |
| (c)     | ARM NEON `vcntq_u8`                 | Embedded/mobile SLAM           |

**Constraints:**

| Parameter         | Constraint                                          |
|-------------------|-----------------------------------------------------|
| Descriptor length | Fixed: 256 bits = 32 bytes = 4 × uint64_t           |
| Return value      | Integer in range [0, 256]                           |
| Threshold (ORB)   | Typically distance <= 50–64 considered a match     |
| Performance need  | Must match thousands of descriptors per frame       |
| No stdlib         | Implement popcount without `<strings.h>` popcount  |

---

## 2. Understanding the Problem

### Big-Picture Flow

```
        Descriptor A (256 bits)        Descriptor B (256 bits)
        ┌──────────────────────┐      ┌──────────────────────┐
        │ A0  A1  A2  A3       │      │ B0  B1  B2  B3       │
        │ (4 × 64-bit words)   │      │ (4 × 64-bit words)   │
        └──────────┬───────────┘      └──────────┬───────────┘
                   │                              │
                   └──────────────┬───────────────┘
                                  ▼
                              ┌────────┐
                              │  XOR   │  bit-difference map
                              └────┬───┘
                                   ▼
                       D[i] = A[i] ⊕ B[i]   for i ∈ {0,1,2,3}
                                   │
                                   ▼
                              ┌──────────┐
                              │ POPCOUNT │  hardware/SIMD reduction
                              └────┬─────┘
                                   ▼
                       dist = Σ popcount(D[i])
                                   │
                                   ▼
                       ┌─────────────────────────┐
                       │  Hamming distance ∈[0,256] │
                       └─────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ XOR converts the matching problem into a counting   │
│ problem: differing bits become 1s, and popcount     │
│ collapses 256 bits to a small integer in O(1).      │
└─────────────────────────────────────────────────────┘

### Why binary descriptors?

SIFT/SURF descriptors are 128-float vectors (512 bytes); L2 distance requires 128 multiplications. ORB/BRIEF descriptors are 32-byte bit vectors; Hamming distance requires only XOR + popcount — roughly 100x faster and 16x smaller.

### XOR + popcount = Hamming distance

Two bits agree when they are equal, differ when they are unequal.

```
Bit pair: (0, 0) -> XOR = 0  (match, does not contribute to distance)
Bit pair: (0, 1) -> XOR = 1  (mismatch, contributes 1 to distance)
Bit pair: (1, 0) -> XOR = 1  (mismatch, contributes 1 to distance)
Bit pair: (1, 1) -> XOR = 0  (match, does not contribute to distance)
```

Therefore:

```
Hamming(A, B) = popcount(A XOR B)
```

XOR produces 1 exactly where the bits differ. `popcount` counts those 1s.

### What popcount counts

`popcount(x)` = number of 1-bits in x = "population count" = `__builtin_popcountll(x)`.

```
x = 0b10110100
popcount(x):
  bit 2: 1
  bit 4: 1
  bit 5: 1
  bit 7: 1
  = 4 set bits
```

### Why 4× uint64 chunks?

A 256-bit descriptor = 4 × 64-bit words. Processing 64 bits at once:
- `__builtin_popcountll` maps to a single `POPCNT` instruction on x86 or `VCNT`+`VPADD` on ARM.
- 4 popcounts vs 32 byte-lookups: fewer memory accesses, better pipeline usage.

---

## 3. Visual Walkthrough

### 3.1 Hamming distance concept

```
Descriptor A (32 bytes, showing first 2 bytes):
  Byte 0: 1 0 1 1 0 1 0 0  = 0xB4
  Byte 1: 0 0 1 1 1 0 0 1  = 0x39

Descriptor B (first 2 bytes):
  Byte 0: 1 1 0 1 0 1 0 0  = 0xD4
  Byte 1: 0 0 1 0 1 0 0 1  = 0x29

XOR (bit differences):
  Byte 0: 0 1 1 0 0 0 0 0  = 0x60  -> 2 bits differ
  Byte 1: 0 0 0 1 0 0 0 0  = 0x10  -> 1 bit differs

Hamming distance contribution from these 2 bytes: 3
```

### 3.2 Byte lookup table structure

```
Precomputed table popcount_byte[256]:
  Index (byte value) -> number of set bits

  popcount_byte[0x00] = 0
  popcount_byte[0x01] = 1
  popcount_byte[0x03] = 2
  popcount_byte[0x07] = 3
  popcount_byte[0xFF] = 8
  ...

For XOR result 0x60 = 0b01100000:
  popcount_byte[0x60] = popcount_byte[96] = 2  ✓

Total Hamming = sum of popcount_byte[A[i] ^ B[i]] for i in 0..31
```

### 3.3 64-bit chunk approach

```
A as uint64_t[4]:
  chunk[0] = A bytes 0..7  packed as little-endian uint64
  chunk[1] = A bytes 8..15
  chunk[2] = A bytes 16..23
  chunk[3] = A bytes 24..31

B same layout.

XOR chunk-by-chunk:
  diff[0] = A[0] ^ B[0]   (64 bits of differences)
  diff[1] = A[1] ^ B[1]
  diff[2] = A[2] ^ B[2]
  diff[3] = A[3] ^ B[3]

Popcount each chunk:
  dist = popcntll(diff[0]) + popcntll(diff[1])
       + popcntll(diff[2]) + popcntll(diff[3])

ARM assembly (GCC output for __builtin_popcountll on AArch64):
  CNT v0.8b, v0.8b     ; count 1-bits in each byte
  ADDV b0, v0.8b       ; sum all 8 bytes -> scalar
```

### 3.4 NEON vcntq_u8 approach

```
NEON registers: 128 bits = 16 bytes each

Load A[0..15] into q0 (128-bit NEON register)
Load A[16..31] into q1
Load B[0..15] into q2
Load B[16..31] into q3

XOR:
  q4 = veorq_u8(q0, q2)   ; 16 byte-wise XORs
  q5 = veorq_u8(q1, q3)   ; 16 byte-wise XORs

Count bits per byte:
  q4 = vcntq_u8(q4)        ; popcount each of 16 bytes -> 16 results
  q5 = vcntq_u8(q5)

Sum all 32 byte-popcounts:
  q4 = vaddq_u8(q4, q5)   ; pairwise add 16+16 into 16 bytes (no overflow: max 8*2=16 < 256)
  uint16x8_t sum16 = vpaddlq_u8(q4)    ; pairwise add bytes -> 8 uint16 lanes
  uint32x4_t sum32 = vpaddlq_u16(sum16); pairwise add -> 4 uint32 lanes
  uint64x2_t sum64 = vpaddlq_u32(sum32); pairwise add -> 2 uint64 lanes
  dist = vgetq_lane_u64(sum64, 0) + vgetq_lane_u64(sum64, 1);

┌─────────────────────────────────────────────────────────┐
│  Total: 2 loads × 2 + 2 XOR + 2 VCNT + series of PADDL │
│  ≈ 10 NEON instructions for a full 256-bit Hamming dist  │
└─────────────────────────────────────────────────────────┘
```

### 3.5 State-evolution: two 256-bit descriptors side-by-side

```
                  Bits arranged in 16-bit groups for readability
                  (only first 64 bits shown; full descriptor is 4x this)

   word          bit 63 ............................. bit 0
   ────          ─────────────────────────────────────────────
A: A[0]   1011 0100 0011 1001  1111 0000 1010 1010  1100 0011 ...
B: B[0]   1101 0100 0010 1001  1111 0000 1010 1010  1100 0011 ...
          ──────────────────────────────────────────────────────
   XOR    0110 0000 0001 0000  0000 0000 0000 0000  0000 0000 ...
          ▲▲       ▲                                   ◀ differ
          ││       └─ bit 12 differs
          │└────── bit 6 differs
          └─────── bit 5 differs
                                         popcount(word XOR) = 3

   Repeat for A[1]^B[1], A[2]^B[2], A[3]^B[3]:

         ┌──────────┬──────────┬──────────┬──────────┐
         │ word 0   │ word 1   │ word 2   │ word 3   │
         │ pc = 3   │ pc = 0   │ pc = 2   │ pc = 0   │
         └────┬─────┴────┬─────┴────┬─────┴────┬─────┘
              │          │          │          │
              └─────── Σ ───────────┴──────────┘
                       │
                       ▼
                Hamming distance = 5
```

### 3.6 Step-by-step trace table — 4 × 64-bit reduction

```
Inputs (illustrative):
  A = [0x12345678AABBCCDD, 0x0000000000000000,
       0xFFFFFFFFFFFFFFFF, 0x5555555555555555]
  B = [0x12345678AABBCC00, 0x0000000000000000,
       0xFFFFFFFF00000000, 0x5555AAAA5555AAAA]

┌─────┬─────────────────────┬──────────────────┬────────────┐
│  i  │ A[i] ⊕ B[i]         │ popcountll       │ running Σ  │
├─────┼─────────────────────┼──────────────────┼────────────┤
│  0  │ 0x00000000000000DD  │ 6                │     6      │
│  1  │ 0x0000000000000000  │ 0                │     6      │
│  2  │ 0x00000000FFFFFFFF  │ 32               │    38      │
│  3  │ 0x0000FFFF0000FFFF  │ 32               │    70      │
└─────┴─────────────────────┴──────────────────┴────────────┘

Final Hamming distance = 70 of 256 bits (~27%).
With threshold 50, this would NOT be a match; with threshold 100, it would.
```



### Variant (a): Naive LUT

```
1. Build popcount_byte[256]: popcount_byte[i] = number of 1-bits in i.
2. For each byte index 0..31:
   dist += popcount_byte[A[i] ^ B[i]]
3. Return dist.
```

### Variant (b): 64-bit popcountll

```
1. Reinterpret A and B as uint64_t[4].
2. For i in 0..3:
   dist += __builtin_popcountll(A64[i] ^ B64[i])
3. Return dist.
```

### Variant (c): NEON vcntq_u8

```
1. Load A[0..15] -> q_a_lo,  A[16..31] -> q_a_hi.
2. Load B[0..15] -> q_b_lo,  B[16..31] -> q_b_hi.
3. XOR: q_lo = q_a_lo ^ q_b_lo;  q_hi = q_a_hi ^ q_b_hi.
4. vcntq_u8: count bits per byte in q_lo and q_hi.
5. Sum all 32 byte-counts using vpaddl chain.
6. Return scalar sum.
```

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <string.h>

/* ORB descriptor width in bytes */
#define DESCRIPTOR_BYTES  32
#define DESCRIPTOR_BITS   256

/* ------------------------------------------------------------------
 * Variant (a): Byte-by-byte lookup table
 *
 * popcount_lut[v] is precomputed at startup (or compile-time).
 * For each byte of (A XOR B), look up the popcount.
 *
 * Advantage: completely portable, no compiler intrinsics.
 * Disadvantage: 32 table lookups with potential cache misses;
 *               roughly 4x slower than the popcountll variant.
 * ------------------------------------------------------------------ */
static const uint8_t popcount_lut[256] = {
    /* Generated: popcount_lut[i] = __builtin_popcount(i) for i=0..255 */
    0,1,1,2,1,2,2,3,1,2,2,3,2,3,3,4, /* 0x00-0x0F */
    1,2,2,3,2,3,3,4,2,3,3,4,3,4,4,5, /* 0x10-0x1F */
    1,2,2,3,2,3,3,4,2,3,3,4,3,4,4,5, /* 0x20-0x2F */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0x30-0x3F */
    1,2,2,3,2,3,3,4,2,3,3,4,3,4,4,5, /* 0x40-0x4F */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0x50-0x5F */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0x60-0x6F */
    3,4,4,5,4,5,5,6,4,5,5,6,5,6,6,7, /* 0x70-0x7F */
    1,2,2,3,2,3,3,4,2,3,3,4,3,4,4,5, /* 0x80-0x8F */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0x90-0x9F */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0xA0-0xAF */
    3,4,4,5,4,5,5,6,4,5,5,6,5,6,6,7, /* 0xB0-0xBF */
    2,3,3,4,3,4,4,5,3,4,4,5,4,5,5,6, /* 0xC0-0xCF */
    3,4,4,5,4,5,5,6,4,5,5,6,5,6,6,7, /* 0xD0-0xDF */
    3,4,4,5,4,5,5,6,4,5,5,6,5,6,6,7, /* 0xE0-0xEF */
    4,5,5,6,5,6,6,7,5,6,6,7,6,7,7,8  /* 0xF0-0xFF */
};

int hamming_distance_lut(const uint8_t *a, const uint8_t *b)
{
    int dist = 0;
    for (int i = 0; i < DESCRIPTOR_BYTES; i++) {
        /* XOR: 1 where bits differ, 0 where they match.
         * LUT lookup: converts bit-pattern to popcount in O(1). */
        dist += popcount_lut[a[i] ^ b[i]];
    }
    return dist;
}

/* ------------------------------------------------------------------
 * Variant (b): __builtin_popcountll on 64-bit chunks
 *
 * On x86-64 with SSE4.2, GCC/Clang emit a single POPCNT instruction.
 * On AArch64, emits CNT + ADDV or equivalent.
 * 4 iterations instead of 32 -> ~8x fewer loop iterations.
 * The real speedup comes from the hardware POPCNT being a 1-cycle op.
 *
 * Alignment: we use memcpy into a local array to safely alias the
 * uint8_t* as uint64_t* without violating strict aliasing rules.
 * ------------------------------------------------------------------ */
int hamming_distance_popcnt(const uint8_t *a, const uint8_t *b)
{
    uint64_t a64[4], b64[4];

    /* Safe type-punning via memcpy (compiler optimises away the copy) */
    memcpy(a64, a, DESCRIPTOR_BYTES);
    memcpy(b64, b, DESCRIPTOR_BYTES);

    int dist = 0;
    for (int i = 0; i < 4; i++) {
        /* XOR gives 1 at every bit position where a and b differ.
         * popcountll counts those differing bits.
         * The ULL suffix ensures 64-bit operation even on 32-bit targets. */
        dist += __builtin_popcountll(a64[i] ^ b64[i]);
    }
    return dist;
}

/* ORB-SLAM2 descriptorDistance() — exact production code (simplified) */
static inline int descriptorDistance(const uint8_t *a, const uint8_t *b)
{
    /* Cast via uint32_t* as in original ORB-SLAM2 (pre-C++11 style).
     * Modern code should use the memcpy approach above. */
    const uint32_t *a32 = (const uint32_t *)a;
    const uint32_t *b32 = (const uint32_t *)b;
    int dist = 0;
    /* Process 8× 32-bit words = 256 bits */
    for (int i = 0; i < 8; i++)
        dist += __builtin_popcount(a32[i] ^ b32[i]);
    return dist;
}

/* ------------------------------------------------------------------
 * Variant (c): ARM NEON vcntq_u8
 *
 * vcntq_u8: counts 1-bits in each byte of a 16-byte NEON vector.
 * veorq_u8: 16-way byte XOR.
 * vpaddlq_*: pairwise add + widen (u8->u16->u32->u64).
 *
 * Two 128-bit loads cover all 32 bytes of the descriptor.
 * Total NEON instruction count: ~10 (vs 32 LUT lookups).
 * ------------------------------------------------------------------ */
#ifdef __ARM_NEON
#include <arm_neon.h>

int hamming_distance_neon(const uint8_t *a, const uint8_t *b)
{
    /* Load both descriptors into 128-bit NEON registers */
    uint8x16_t a0 = vld1q_u8(a);       /* bytes 0..15 */
    uint8x16_t a1 = vld1q_u8(a + 16);  /* bytes 16..31 */
    uint8x16_t b0 = vld1q_u8(b);
    uint8x16_t b1 = vld1q_u8(b + 16);

    /* XOR: produces 1 at every differing bit position */
    uint8x16_t xor0 = veorq_u8(a0, b0);
    uint8x16_t xor1 = veorq_u8(a1, b1);

    /* vcntq_u8: count 1-bits in each of the 16 bytes independently.
     * Each lane result is in [0, 8]. */
    uint8x16_t cnt0 = vcntq_u8(xor0);
    uint8x16_t cnt1 = vcntq_u8(xor1);

    /* Combine both halves by adding element-wise (no overflow:
     * max per lane = 8+8 = 16 < 256) */
    uint8x16_t cnt_total = vaddq_u8(cnt0, cnt1);

    /* Widen and sum: u8 -> u16 pairwise add (8 lanes of u16) */
    uint16x8_t sum16 = vpaddlq_u8(cnt_total);
    /* u16 -> u32 pairwise add (4 lanes of u32) */
    uint32x4_t sum32 = vpaddlq_u16(sum16);
    /* u32 -> u64 pairwise add (2 lanes of u64) */
    uint64x2_t sum64 = vpaddlq_u32(sum32);

    /* Add the two 64-bit lanes to get the final scalar distance */
    return (int)(vgetq_lane_u64(sum64, 0) + vgetq_lane_u64(sum64, 1));
}
#endif /* __ARM_NEON */
```

### Python Solution

```python
def hamming_distance_naive(a: bytes, b: bytes) -> int:
    """
    Variant (a): Compute Hamming distance byte-by-byte.

    For each byte position, XOR gives the differing bits.
    bin(x).count('1') computes the popcount (Python built-in).
    This is O(32) with a small constant; pedagogically clear.

    Args:
        a, b: bytes objects of length 32 (256-bit ORB descriptor).
    Returns:
        Hamming distance in [0, 256].
    """
    assert len(a) == len(b) == 32, "Descriptors must be 32 bytes"
    return sum(bin(x ^ y).count('1') for x, y in zip(a, b))


def hamming_distance_int64(a: bytes, b: bytes) -> int:
    """
    Variant (b): Process as 4 × 64-bit integers.

    int.from_bytes() reads 8 bytes as a big integer.
    bin(...).count('1') is Python's popcount.
    In C this would use __builtin_popcountll.

    XOR then popcount: XOR produces 1 at differing positions,
    popcount counts those 1s — that IS the Hamming distance.
    """
    assert len(a) == len(b) == 32
    dist = 0
    for i in range(4):
        # Extract 8-byte chunk as integer
        chunk_a = int.from_bytes(a[i*8:(i+1)*8], 'little')
        chunk_b = int.from_bytes(b[i*8:(i+1)*8], 'little')
        # XOR highlights differences; popcount counts them
        dist += bin(chunk_a ^ chunk_b).count('1')
    return dist


def hamming_distance_bulk(descriptors_a: list[bytes],
                           descriptors_b: list[bytes],
                           threshold: int = 50) -> list[tuple[int,int,int]]:
    """
    Batch Hamming distance for feature matching.

    For each descriptor in 'a', find its best match in 'b' with
    distance <= threshold (ORB-SLAM2 default is 50 for 256-bit).

    Returns list of (index_a, index_b, distance) for accepted matches.

    In real ORB-SLAM2 this is accelerated by:
    1. Using __builtin_popcountll in C++.
    2. Early exit when accumulating distance already > threshold.
    3. FLANN index or brute-force BFMatcher with Hamming norm.
    """
    matches = []
    for i, da in enumerate(descriptors_a):
        best_dist = threshold + 1
        best_j = -1
        for j, db in enumerate(descriptors_b):
            d = hamming_distance_naive(da, db)
            if d < best_dist:
                best_dist = d
                best_j = j
        if best_j >= 0 and best_dist <= threshold:
            matches.append((i, best_j, best_dist))
    return matches


def make_popcount_lut() -> list[int]:
    """
    Build popcount lookup table for bytes 0..255.

    Uses Brian Kernighan's bit-clearing trick to count set bits:
        while n: n &= n-1; count++
    Each iteration clears the lowest set bit. Number of iterations
    equals the number of set bits.
    """
    lut = []
    for v in range(256):
        count = 0
        n = v
        while n:
            n &= n - 1   # clear the lowest set bit
            count += 1
        lut.append(count)
    return lut
```

---

## 6. Dry Run

### Concrete trace with two 256-bit descriptors

```
A = [0xA0B1C2D3, 0xE4F50011, 0x22334455, 0x66778899,
     0xAABBCCDD, 0xEEFF0011, 0x12345678, 0x9ABCDEF0]  (8 x uint32)

B = [0xA0B1C2D0, 0xE4F50011, 0x22334455, 0x66778899,
     0xAABBCCFF, 0xEEFF0011, 0x12345678, 0x9ABCDEF0]  (8 x uint32)

XOR of each 32-bit word:
  word 0: 0xA0B1C2D3 ^ 0xA0B1C2D0 = 0x00000003  popcount = 2
  word 1: 0xE4F50011 ^ 0xE4F50011 = 0x00000000  popcount = 0
  word 2: 0x22334455 ^ 0x22334455 = 0x00000000  popcount = 0
  word 3: 0x66778899 ^ 0x66778899 = 0x00000000  popcount = 0
  word 4: 0xAABBCCDD ^ 0xAABBCCFF = 0x00000022  popcount = 2
           0xDD = 1101 1101
           0xFF = 1111 1111
           XOR  = 0010 0010  -> bits 1 and 5 differ -> count = 2
  word 5: 0xEEFF0011 ^ 0xEEFF0011 = 0x00000000  popcount = 0
  word 6: 0x12345678 ^ 0x12345678 = 0x00000000  popcount = 0
  word 7: 0x9ABCDEF0 ^ 0x9ABCDEF0 = 0x00000000  popcount = 0

Total Hamming distance = 2 + 0 + 0 + 0 + 2 + 0 + 0 + 0 = 4

Interpretation: These two descriptors differ in only 4 bits out of 256.
With threshold = 50, this is a strong match (distance 4 << 50).
```

### ORB matching threshold intuition

```
Descriptor pair comparison:
  dist = 0         : identical descriptors (same point, same viewpoint)
  dist = 1..10     : very strong match (same scene, slight viewpoint change)
  dist = 10..50    : good match (acceptable for relocalization)
  dist = 50..100   : weak match (may be false positive)
  dist > 100       : unlikely match (different keypoints)
  dist = 128       : random chance (independent random bits)
  dist = 256       : inverted descriptor (theoretical maximum)

ORB-SLAM2 uses dist <= 50 for local matching and dist <= 64 for
loop-closure relocalization (more lenient to handle large viewpoint changes).
```

---

## 7. Complexity Analysis

### Mini-Example: 16-bit toy descriptors

```
A = 0xB4A3 = 1011 0100 1010 0011
B = 0xD43F = 1101 0100 0011 1111
       XOR = 0110 0000 1001 1100
            ▲▲      ▲  ▲▲▲
            ││      │  └popcount = 6 differing bits
            │└──────┴ bits 6,5,12,4,3,2 differ
            └ bit 13

Hamming(A,B) = 6 / 16 bits.

popcount via Brian Kernighan:
  v = 0x609C
  iteration 1: v &= v-1  →  0x6098  (cleared bit 2)  count=1
  iteration 2: v &= v-1  →  0x6090  (cleared bit 3)  count=2
  iteration 3: v &= v-1  →  0x6080  (cleared bit 4)  count=3
  iteration 4: v &= v-1  →  0x6000  (cleared bit 7)  count=4
  iteration 5: v &= v-1  →  0x4000  (cleared bit 13) count=5
  iteration 6: v &= v-1  →  0x0000  (cleared bit 14) count=6
  done → popcount = 6  ✓
```

### Edge Cases

```
(1) Identical descriptors: Hamming = 0
    A == B   →  XOR = all zeros  →  popcount(0) = 0
    Sanity check; in matching this means a perfect re-detection.
    Threshold check ALWAYS passes; useful for self-loop tests.

(2) Maximum distance: Hamming = 256
    A = 0xFF...FF   B = 0x00...00   →  XOR = all ones
    popcount(0xFFFFFFFFFFFFFFFF) = 64 per word × 4 words = 256.
    Means descriptors are bitwise complements (extremely rare for
    real BRIEF/ORB output; would only occur with adversarial input
    or a buggy descriptor extractor that inverts the comparator).

(3) "Random chance" baseline: Hamming ≈ 128
    Two independent random 256-bit vectors have expected distance
    n/2 = 128. Any threshold below ~100 effectively rejects random
    pairs. ORB-SLAM2's threshold of 50 corresponds to roughly
    Pr(false match | random) < 10^-7 — well below frame rates.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ A single VCNT/CNT instruction operates on a full    │
│ NEON 16-byte vector; the rest of the pipeline is    │
│ pairwise widening adds. Total cost is O(1) — fixed  │
│ at ~10 instructions per 256-bit pair.               │
└─────────────────────────────────────────────────────┘

### Comparison: byte LUT vs popcountll vs SIMD popcount

```
┌───────────────────┬─────────┬──────────┬──────────┬─────────────────┐
│ Method            │ Cycles  │ Inst.    │ Memory   │ Best for        │
│                   │ /pair   │ count    │ accessed │                 │
├───────────────────┼─────────┼──────────┼──────────┼─────────────────┤
│ Byte LUT          │ ~80     │ 32 LD +  │ 256 B    │ MCU without     │
│                   │         │ 32 ADD   │ LUT in   │ POPCNT (Cortex- │
│                   │         │          │ L1$      │ M0/M3)          │
├───────────────────┼─────────┼──────────┼──────────┼─────────────────┤
│ __builtin_popcnt  │  ~12    │ 4 XOR +  │ 64 B     │ x86-64 SSE4.2,  │
│  ll  (4×64-bit)   │         │ 4 POPCNT │ (regs)   │ ARMv8 (CNT+ADDV)│
├───────────────────┼─────────┼──────────┼──────────┼─────────────────┤
│ SWAR (Hamming     │  ~32    │ ~24 ALU  │ 32 B     │ Portable; no    │
│  weight bit-magic)│         │ ops      │          │ POPCNT hw       │
├───────────────────┼─────────┼──────────┼──────────┼─────────────────┤
│ NEON vcntq_u8     │   ~6    │ ~10 NEON │ 64 B     │ AArch64; mobile │
│ + vpaddl chain    │         │ (4 LD,   │ (regs)   │ SLAM, ORB-SLAM3 │
│                   │         │  2 EOR,  │          │                 │
│                   │         │  2 CNT,  │          │                 │
│                   │         │  3 PADL) │          │                 │
├───────────────────┼─────────┼──────────┼──────────┼─────────────────┤
│ HVX               │   ~2    │ 1 vxor + │ 256 B    │ Hexagon V65+    │
│ Q6_Vub_vpopcount  │         │ 1 vpop + │ batch of │ batch of 4-16   │
│                   │         │ 1 vrmpy  │ 16 pairs │ pairs in one go │
└───────────────────┴─────────┴──────────┴──────────┴─────────────────┘

Production rule: always prefer __builtin_popcountll on chips with
hardware POPCNT; reserve LUT only for resource-constrained MCUs and
fallback paths in libraries that target many architectures.
```



| Variant             | Time     | Space  | Instructions (approx) | Throughput    |
|---------------------|----------|--------|------------------------|---------------|
| Naive bit-by-bit    | O(256)   | O(1)   | ~256 branches          | ~1x           |
| Byte LUT            | O(32)    | O(256) | 32 loads + 32 adds     | ~4x           |
| `popcountll` 64-bit | O(4)     | O(1)   | 4 XOR + 4 POPCNT       | ~16x baseline |
| NEON vcntq_u8       | O(1)     | O(1)   | ~10 NEON instructions  | ~32x baseline |

All variants are O(1) in the algorithmic sense (fixed 256-bit input), but the constant matters hugely in SLAM where you match 500+ keypoints per frame at 30 fps.

**Throughput example on Cortex-A72:**
- NEON variant: ~3 ns per pair = ~333 million pairs/second.
- At 500 query descriptors × 1000 map descriptors = 500,000 comparisons per frame.
- 500,000 × 3 ns = 1.5 ms — well within the 33 ms frame budget.

---

## 8. Follow-up / Optimization

### Early termination

If distance is accumulating past the threshold, abort:

```c
int hamming_distance_early_exit(const uint8_t *a, const uint8_t *b,
                                 int threshold)
{
    const uint32_t *a32 = (const uint32_t *)a;
    const uint32_t *b32 = (const uint32_t *)b;
    int dist = 0;
    for (int i = 0; i < 8; i++) {
        dist += __builtin_popcount(a32[i] ^ b32[i]);
        if (dist > threshold) return dist; /* prune early */
    }
    return dist;
}
```

This cuts average-case work by ~50% when most pairs are non-matches.

### Cascade matching (coarse-to-fine)

Use a 64-bit prefix (first word only) as a quick pre-filter:
- If `popcount(A[0] ^ B[0]) > threshold/4`, skip the full comparison.
- Reduces full 256-bit comparisons by ~80% in practice.

### Batch NEON: process multiple pairs simultaneously

Process 4 pairs at once using all 32 NEON registers:

```c
/* 4 pairs simultaneously: interleave XOR and CNT to hide latency */
uint8x16_t xor0a = veorq_u8(a0_lo, b0_lo);
uint8x16_t xor1a = veorq_u8(a1_lo, b1_lo);
uint8x16_t xor0b = veorq_u8(a0_hi, b0_hi);
uint8x16_t xor1b = veorq_u8(a1_hi, b1_hi);
/* ... CNT and reduce for all 4 ... */
```

This amortizes load latency and achieves near-peak throughput on Cortex-A55.

### Hexagon HVX variant (ADSP)

On Hexagon V65+ with HVX (128-byte vectors):

```c
/* HVX: process 16 descriptor pairs simultaneously */
HVX_Vector va = *(HVX_Vector *)a;   /* 128 bytes = 4 descriptors */
HVX_Vector vb = *(HVX_Vector *)b;
HVX_Vector diff = Q6_V_vxor_VV(va, vb);
HVX_Vector cnt  = Q6_Vub_vpopcount_Vub(diff);  /* popcount per byte */
/* reduce with Q6_Vuh_vsum_VubVub... */
```

Used in on-device AR feature matching on Snapdragon DSP.

---

## 9. Connection to Production Code

**OpenCV source:** `modules/features2d/src/orb.cpp`

The `HammingLUT` struct computes Hamming distance using the byte LUT approach. The `Hamming::operator()` member function uses `__builtin_popcountll` on 64-bit chunks — exactly Variant (b) above.

**ORB-SLAM2 source:** `src/ORBmatcher.cc`, function `DescriptorDistance()`:

```cpp
// ORB-SLAM2 production code (verbatim)
int ORBmatcher::DescriptorDistance(const cv::Mat &a, const cv::Mat &b) {
    const int *pa = a.ptr<int32_t>();
    const int *pb = b.ptr<int32_t>();
    int dist=0;
    for(int i=0; i<8; i++, pa++, pb++) {
        unsigned int v = *pa ^ *pb;
        v = v - ((v >> 1) & 0x55555555);
        v = (v & 0x33333333) + ((v >> 2) & 0x33333333);
        dist += (((v + (v >> 4)) & 0xF0F0F0F) * 0x1010101) >> 24;
    }
    return dist;
}
```

This uses the classic Hamming weight bit-twiddling (no hardware POPCNT) for older compiler compatibility — exactly what Variant (a) replaces on modern compilers.

**ADSP relevance:** In AudioReach's speaker protection algorithms, a similar XOR-popcount pattern appears for comparing compressed audio frame checksums and in the wake-word engine's binary feature vector matching (e.g., comparing MFCC-derived hash vectors against stored model vectors). The `__builtin_popcountll` maps to Hexagon's `popcount` instruction — a native 1-cycle operation on Hexagon v66+.
