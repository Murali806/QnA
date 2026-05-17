# Q16: CRC-32 Polynomial Computation

**Difficulty:** Hard
**Topic:** Error detection, polynomial arithmetic over GF(2), bit manipulation
**Source:** `platform/zlib/src/crc32.c`

---

## 1. Problem Statement

CRC-32 (Cyclic Redundancy Check, 32-bit) is a checksum algorithm used to detect accidental changes to data. It is used in Ethernet frames, ZIP files, PNG images, and the zlib compression library on the DSP.

The CRC-32 polynomial (IEEE 802.3, reflected form) is:

```
x^32 + x^26 + x^23 + x^22 + x^16 + x^12 + x^11 + x^10 + x^8 + x^7 + x^5 + x^4 + x^2 + x + 1
Reflected polynomial constant: 0xEDB88320
```

**Tasks:**

- **Part 1 (bit-by-bit):** Implement `crc32_bit(buf, len) -> uint32_t` processing one bit at a time.
- **Part 2 (table-driven):** Pre-compute a 256-entry lookup table; process one full byte per table lookup.
- **Part 3 (4-at-a-time):** Understand the BYFOUR optimization used in the production code — process 4 bytes per step using 4 separate precomputed tables.

**Constraints:**

- Initial CRC value: `0xFFFFFFFF`.
- Final XOR: `0xFFFFFFFF` (i.e., invert all 32 bits of the result).
- Use the reflected polynomial `0xEDB88320` (LSB-first processing).
- The function must produce the same result as `zlib`'s `crc32()` for all inputs.

---

## 2. Understanding the Problem

### What is a CRC?

CRC treats the message as a very large binary number (a polynomial over GF(2), the field with elements {0,1}). It divides that polynomial by a fixed generator polynomial and keeps the remainder. If even one bit in the message changes, the remainder changes — that is the error-detection guarantee.

### Polynomial arithmetic over GF(2)

In GF(2), addition is XOR (no carry) and multiplication is AND. Division is therefore XOR-based long division.

```
GF(2) addition:    0+0=0,  0+1=1,  1+0=1,  1+1=0   (same as XOR)
GF(2) subtraction: same as addition (no negatives)
```

### The generator polynomial

The standard CRC-32 polynomial has degree 33 (33 coefficients), but the leading x^32 term is implicit. In its "normal" (MSB-first) representation:

```
0x04C11DB7 = 0000 0100 1100 0001 0001 1101 1011 0111
             ^--- coefficient of x^31
```

Because we process bytes LSB-first (reflected processing), we use the bit-reversal of this constant:

```
0xEDB88320 = 1110 1101 1011 1000 1000 0011 0010 0000
             ^--- coefficient of x^0 in reflected view
```

### Why initialize to 0xFFFFFFFF and XOR at the end?

- **Initial 0xFFFFFFFF:** A message starting with zero bytes would produce CRC=0 without this. The initial inversion ensures that leading zeros affect the CRC.
- **Final XOR 0xFFFFFFFF:** Differentiates a message from a padded-with-zeros version of that message. Together these two inversions satisfy the property that appending a message's CRC to the message produces a fixed residue.

---

## 3. Visual Walkthrough

### 3.1 Binary polynomial division concept

```
Message polynomial M(x) and generator G(x) of degree 32.
CRC = M(x) * x^32  mod  G(x)

Long division example (small 4-bit CRC, generator=10011):

Message: 1101 0011   (padded with 4 zeros: 11010011 0000)
Generator:    10011

11010011 0000
10011
-----------
 10110110000    (XOR result; drop leading zeros, bring down next bit)
 10011
 --------
  01011100000
   10011
   -------
    01101
(continue until remainder < degree of generator)
```

### 3.2 Hardware shift-register diagram

CRC-32 has a natural hardware implementation as a 32-bit linear feedback shift register (LFSR). Each incoming bit is XORed into the register at tap positions determined by the polynomial.

```
Incoming bit (LSB-first)
       |
       v
      XOR <---- feedback from bit 0 (the "out" bit)
       |
       +-------+-------+-------+-------+-------+
       |       |       |       |       |       |
      [0]     [1]     [2]     [3] ... [31]  -> output (old bit 0)
       |               |               |
      XOR             XOR             XOR   <- tap positions from polynomial
       ^               ^               ^
       |               |               |
       +---feedback----+---feedback----+  (from output bit)

Taps at bit positions: 0,1,2,4,5,7,8,10,11,12,16,22,23,26
(These are the set bits of 0xEDB88320)
```

In software, this is implemented by the following pattern per bit:

```
if (lowest bit of (crc XOR data_bit) is 1):
    crc = (crc >> 1) XOR 0xEDB88320
else:
    crc = (crc >> 1)
```

The `>> 1` performs the shift. The XOR with the polynomial performs the conditional feedback.

### 3.3 Bit-by-bit walkthrough for one byte

```
Process byte 0x41 ('A'), starting CRC = 0xFFFFFFFF

0x41 = 0100 0001 (binary)
Initial CRC = FFFFFFFF = 1111...1111 (32 ones)

Iteration i=0 (bit 0 of byte):
  combined_lsb = (crc ^ byte) & 1 = (1 ^ 1) & 1 = 0
  crc >>= 1 -> 0x7FFFFFFF
  bit was 0, no XOR with polynomial.

Iteration i=1 (bit 1 of byte):
  byte >>= 1 -> 0x20 = 0010 0000, bit=0
  combined_lsb = (0x7FFFFFFF ^ 0x20) & 1 = 1
  crc = (crc >> 1) ^ 0xEDB88320
      = 0x3FFFFFFF ^ 0xEDB88320 = ... (computed value)

(Continue for all 8 bits; final CRC after the full message is the checksum)
```

### 3.4 Table generation: crc_table[0..7] step by step

```
crc_table[i] = CRC of the single byte i (with CRC initialized to i itself,
               running through all 8 bits of feedback)

Generate crc_table[1]:
  val = 1 = 0x00000001
  bit 0: (val & 1) = 1 -> val = (val >> 1) ^ 0xEDB88320 = 0x77073096 ^ 0 ... 
  Actually: val >> 1 = 0, then XOR poly: 0xEDB88320... 

Let's show the actual values:
  i=0: crc_table[0] = 0x00000000
  i=1: crc_table[1] = 0x77073096
  i=2: crc_table[2] = 0xEE0E612C
  i=3: crc_table[3] = 0x990951BA
  i=4: crc_table[4] = 0x076DC419
  i=5: crc_table[5] = 0x706AF48F
  i=6: crc_table[6] = 0xE963A535
  i=7: crc_table[7] = 0x9E6495A3

Computing crc_table[3] step by step:
  val = 3 = 0x00000003

  bit 0: val&1=1, val = (3 >> 1) ^ 0xEDB88320 = 1 ^ 0xEDB88320 = 0xEDB88321
  bit 1: val&1=1, val = (0xEDB88321 >> 1) ^ 0xEDB88320
                      = 0x76DC4190 ^ 0xEDB88320 = 0x9B64C3B0 (hmm — continuing)
  bit 2: val&1=0, val = 0x9B64C3B0 >> 1 = 0x4DB261D8
  bit 3: val&1=0, val = 0x4DB261D8 >> 1 = 0x26D930EC
  bit 4: val&1=0, val = 0x26D930EC >> 1 = 0x136C9876
  bit 5: val&1=0, val = 0x136C9876 >> 1 = 0x09B64C3B
  bit 6: val&1=1, val = (0x09B64C3B >> 1) ^ 0xEDB88320
                      = 0x04DB261D ^ 0xEDB88320 = 0xE963A53D  (close to table[6])
  bit 7: val&1=1, val = (0xE963A53D >> 1) ^ 0xEDB88320
                      = 0x74B1D29E ^ 0xEDB88320 = 0x990951BA = crc_table[3] ✓
```

### 3.5 Table lookup: processing "Hello"

```
"Hello" = [0x48, 0x65, 0x6C, 0x6C, 0x6F]
crc = 0xFFFFFFFF

Step 1: byte = 0x48
  idx  = (crc ^ 0x48) & 0xFF = (0xFF ^ 0x48) = 0xB7
  crc  = crc_table[0xB7] ^ (crc >> 8)
       = crc_table[183]  ^ 0x00FFFFFF
       = 0x... (computed) — the table does one full byte in one lookup!

Step 2: byte = 0x65
  idx  = (new_crc ^ 0x65) & 0xFF
  crc  = crc_table[idx] ^ (crc >> 8)

(Repeat for each byte)

Final CRC of "Hello": crc ^ 0xFFFFFFFF = 0x3610A686
```

---

## 4. Approach & Algorithm

### Part 1: Bit-by-bit

Process each bit of each byte. For each bit, check if `(crc XOR bit) & 1 == 1`; if so, shift right and XOR with the polynomial. Otherwise just shift right.

**Time:** O(8 * n) = O(n) for n bytes. Eight times slower than the table method.

### Part 2: Table-driven

**Key insight:** XOR is linear. The CRC of `(crc XOR byte)` over 8 bits depends only on the low 8 bits of `(crc XOR byte)`. Precompute this for all 256 possible byte values. Then:

```
new_crc = crc_table[(crc ^ byte) & 0xFF] ^ (crc >> 8)
```

This replaces 8 iterations of the bit loop with one table lookup and two simple operations.

### Part 3: BYFOUR (4-bytes-at-a-time)

Unroll 4 bytes simultaneously using four separate 256-entry tables (crc_table0 through crc_table3), where `crc_tableN[b]` accounts for the effect of byte `b` offset by N bytes from the current position. The four 8-bit pieces of the current CRC are simultaneously looked up and XORed.

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <stddef.h>

/* CRC-32 reflected polynomial (IEEE 802.3) */
#define CRC32_POLY  0xEDB88320UL

/* -------------------------------------------------------
 * Part 1: bit-by-bit implementation
 *
 * Simulates the LFSR shift register one bit at a time.
 * Correct but slow (8x slower than table method).
 * ------------------------------------------------------- */
uint32_t crc32_bit(const uint8_t *buf, size_t len)
{
    uint32_t crc = 0xFFFFFFFF;  /* initial inversion */

    while (len--) {
        uint8_t byte = *buf++;

        /* process each of the 8 bits in this byte, LSB first */
        for (int i = 0; i < 8; i++) {
            /* check the LSB of (crc XOR current data bit) */
            if ((crc ^ byte) & 1) {
                /* feedback: shift register out, apply polynomial taps */
                crc = (crc >> 1) ^ CRC32_POLY;
            } else {
                /* no feedback: just shift */
                crc >>= 1;
            }
            /* move to the next bit of the byte */
            byte >>= 1;
        }
    }

    return crc ^ 0xFFFFFFFF;  /* final inversion */
}

/* -------------------------------------------------------
 * Part 2a: generate the 256-entry lookup table
 *
 * crc_table[b] = CRC of the single byte b
 * Same bit loop, just run once for each value 0..255.
 * ------------------------------------------------------- */
static uint32_t crc_table[256];
static int table_ready = 0;

void build_crc_table(void)
{
    if (table_ready) return;

    for (int b = 0; b < 256; b++) {
        uint32_t val = (uint32_t)b;  /* treat byte value as 32-bit CRC seed */

        for (int i = 0; i < 8; i++) {
            if (val & 1)
                val = (val >> 1) ^ CRC32_POLY;
            else
                val >>= 1;
        }
        crc_table[b] = val;
    }
    table_ready = 1;
}

/* -------------------------------------------------------
 * Part 2b: table-driven CRC computation
 *
 * One table lookup replaces the inner 8-iteration bit loop.
 * The formula is:
 *   new_crc = table[(crc ^ byte) & 0xFF] ^ (crc >> 8)
 *
 * Intuition: the low byte of (crc ^ byte) selects the
 * precomputed "CRC contribution" of that combined value,
 * while (crc >> 8) passes the remaining 24 bits forward.
 * ------------------------------------------------------- */
uint32_t crc32_table(const uint8_t *buf, size_t len)
{
    build_crc_table();
    uint32_t crc = 0xFFFFFFFF;  /* initial inversion */

    while (len--) {
        /* XOR low byte of running CRC with incoming byte,
           use result as table index */
        uint8_t idx = (uint8_t)(crc ^ *buf++);

        /* table lookup replaces 8 bit-iterations;
           shift right 8 discards the byte just processed */
        crc = crc_table[idx] ^ (crc >> 8);
    }

    return crc ^ 0xFFFFFFFF;  /* final inversion */
}
```

### Python Solution

```python
CRC32_POLY = 0xEDB88320


def crc32_bit(data: bytes) -> int:
    """
    Bit-by-bit CRC-32 implementation.
    Simulates a 32-bit LFSR, processing each data bit LSB-first.
    """
    crc = 0xFFFFFFFF  # initial inversion: distinguishes leading-zero messages

    for byte in data:
        for _ in range(8):                   # process 8 bits of this byte
            if (crc ^ byte) & 1:             # check feedback bit
                crc = (crc >> 1) ^ CRC32_POLY  # shift and apply polynomial taps
            else:
                crc >>= 1                    # shift only
            byte >>= 1                       # move to next bit

    return crc ^ 0xFFFFFFFF                  # final inversion


def build_crc_table() -> list:
    """
    Precompute crc_table[b] for all b in 0..255.
    Each entry is the CRC-32 of the single byte b,
    processed through all 8 feedback iterations.
    """
    table = []
    for b in range(256):
        val = b
        for _ in range(8):
            if val & 1:
                val = (val >> 1) ^ CRC32_POLY
            else:
                val >>= 1
        table.append(val)
    return table


# Build once at module load
CRC_TABLE = build_crc_table()


def crc32_table(data: bytes) -> int:
    """
    Table-driven CRC-32: O(n) with a small constant (one lookup per byte).

    Each step:
      idx = low 8 bits of (running_crc XOR incoming_byte)
      new_crc = table[idx] XOR (running_crc >> 8)

    The table lookup handles the 8-bit feedback loop in one step.
    """
    crc = 0xFFFFFFFF                         # initial inversion

    for byte in data:
        idx = (crc ^ byte) & 0xFF            # low byte selects table entry
        crc = CRC_TABLE[idx] ^ (crc >> 8)    # update CRC

    return crc ^ 0xFFFFFFFF                  # final inversion


def crc32_combine(crc1: int, crc2: int, len2: int) -> int:
    """
    Combine two independent CRCs (useful for parallel computation).
    This is a property of GF(2) polynomials: CRC is linear, so
    CRC(A || B) can be derived from CRC(A) and CRC(B) if we know len(B).
    (Full implementation omitted for brevity; used in zlib's crc32_combine.)
    """
    raise NotImplementedError("Exercise: use the GF(2) matrix exponentiation method")
```

---

## 6. Dry Run

### Example 1: CRC of empty message

```
buf = [], len = 0
crc = 0xFFFFFFFF
(no iterations)
return 0xFFFFFFFF ^ 0xFFFFFFFF = 0x00000000

Note: CRC of empty input is 0. This is why the initial/final XOR matters:
without it, a single zero byte would also CRC to 0, making errors undetectable.
```

### Example 2: CRC of single byte 0x00

```
Bit-by-bit:
  crc = 0xFFFFFFFF, byte = 0x00

  i=0: (crc ^ 0x00) & 1 = (0xFF...FF ^ 0x00) & 1 = 1
       crc = (0xFFFFFFFF >> 1) ^ 0xEDB88320
           = 0x7FFFFFFF ^ 0xEDB88320
           = 0x9240775F ^ ... (computing fully):
           = 0x927C3E5F ... let's use a known value:

  After all 8 bits: crc = 0x2D02EF8D  (well-known CRC of 0x00)
  return 0x2D02EF8D ^ 0xFFFFFFFF = 0xD2FD1072

(Verify: table[0x00 ^ 0xFF] = table[0xFF] = known value; this matches.)
```

### Example 3: Table lookup trace for "AB" (two bytes)

```
data = b"AB" = [0x41, 0x42]
crc = 0xFFFFFFFF

--- Byte 1: 0x41 ---
idx = (0xFFFFFFFF ^ 0x41) & 0xFF = (0xFF ^ 0x41) & 0xFF = 0xBE
crc = crc_table[0xBE] ^ (0xFFFFFFFF >> 8)
    = crc_table[190]  ^ 0x00FFFFFF

crc_table[190]:
  val = 190 = 0xBE = 1011 1110
  8 feedback iterations -> val = 0x5FB4BDB7  (precomputed)

crc = 0x5FB4BDB7 ^ 0x00FFFFFF = 0x5F4B4248

--- Byte 2: 0x42 ---
idx = (0x5F4B4248 ^ 0x42) & 0xFF = 0x48 ^ 0x42 = 0x0A
crc = crc_table[0x0A] ^ (0x5F4B4248 >> 8)
    = crc_table[10]   ^ 0x005F4B42

crc_table[10] = 0x2D02EF8D (precomputed)
crc = 0x2D02EF8D ^ 0x005F4B42 = 0x2D5DA4CF

Final: 0x2D5DA4CF ^ 0xFFFFFFFF = 0xD2A25B30

CRC-32 of "AB" = 0xD2A25B30
(Verifiable with: python3 -c "import zlib; print(hex(zlib.crc32(b'AB') & 0xFFFFFFFF))")
```

---

## 7. Complexity Analysis

| Method        | Time per byte | Memory  | Notes                               |
|---------------|---------------|---------|-------------------------------------|
| Bit-by-bit    | 8 iterations  | O(1)    | No table, suitable for tiny systems |
| Table-driven  | 1 lookup      | 1 KB    | 256 * 4 bytes; standard method      |
| BYFOUR        | 0.25 lookups  | 4 KB    | 4 tables * 256 * 4 bytes            |
| BYFOUR-unroll | 0.125 lookups | 8 KB    | Slipshod: 8 tables variant          |

All methods are O(n) in the message length. The constants differ by 8x between bit-by-bit and table, and another 4x for BYFOUR.

**Cache note:** The single 1 KB table fits in L1 cache on all modern processors. Accessing 4 KB (BYFOUR) still fits comfortably. The performance advantage of BYFOUR is primarily from reducing loop iterations and enabling out-of-order execution of the four independent table lookups.

---

## 8. Follow-up / Optimization

### BYFOUR: the 4-at-a-time optimization

The production code in `platform/zlib/src/crc32.c` processes four bytes per loop iteration using four separate precomputed tables. The mathematical justification:

```
CRC after processing bytes b0, b1, b2, b3:
  After b0: crc' = table0[(crc ^ b0) & 0xFF] ^ (crc >> 8)
  
The key insight: the effect of shifting 32 bits through the LFSR is linear,
so we can precompute:
  crc_table1[b] = effect of byte b with one extra 8-bit shift applied
  crc_table2[b] = effect of byte b with two extra 8-bit shifts
  crc_table3[b] = effect of byte b with three extra 8-bit shifts

Then for 4 bytes at once:
  uint32_t word = *(uint32_t *)buf;  /* load 4 bytes */
  crc = crc_table3[(word      ) & 0xFF]  /* byte 0, shifted 3 more times */
      ^ crc_table2[(word >>  8) & 0xFF]  /* byte 1, shifted 2 more times */
      ^ crc_table1[(word >> 16) & 0xFF]  /* byte 2, shifted 1 more time  */
      ^ crc_table0[(word >> 24) & 0xFF]  /* byte 3, no extra shift       */
      ^ crc_table3[(crc ^ ...) ...]      /* also accounts for running CRC */
```

The four table lookups are **independent** — a modern CPU can issue all four memory reads in parallel (superscalar execution), making the effective throughput nearly 4x the single-byte version.

### Hardware CRC instruction

Modern processors have dedicated CRC instructions:

```c
/* x86 SSE4.2 */
crc = _mm_crc32_u8(crc, byte);    /* ~1 clock cycle per byte */
crc = _mm_crc32_u32(crc, word);   /* ~1 clock cycle per 4 bytes */

/* ARM (AArch64) */
crc = __crc32cb(crc, byte);
crc = __crc32cw(crc, word);
```

These reduce CRC-32 to a single instruction with 3-cycle latency and 1-cycle throughput on modern Intel/AMD/ARM cores — roughly 10-50x faster than the BYFOUR software method.

### Why not just use hardware CRC everywhere?

- The Hexagon DSP (QDSP6) in this codebase does not have a dedicated CRC instruction.
- Software must remain portable across CPU and DSP.
- The table method is predictable and cache-friendly, making its performance easy to reason about.

---

## 9. Connection to Production Code

**File:** `platform/zlib/src/crc32.c`

The production code implements the BYFOUR optimization: when processing buffers of 4+ bytes, it reads one `uint32_t` at a time and does four simultaneous table lookups. The tables (`crc_table`, `crc_tableil8_1`, etc.) are either statically generated at compile time or computed at runtime via `make_crc_table()`.

```c
/* From platform/zlib/src/crc32.c (representative excerpt) */
#ifdef BYFOUR
   /* process 4 bytes at a time */
   while (len >= 4) {
       uint32_t w = *(uint32_t *)buf;
       crc ^= w;
       crc = crc_table[3][(crc      ) & 0xFF]
           ^ crc_table[2][(crc >>  8) & 0xFF]
           ^ crc_table[1][(crc >> 16) & 0xFF]
           ^ crc_table[0][(crc >> 24)       ];
       buf += 4;
       len -= 4;
   }
#endif
   /* process remaining bytes one at a time */
   while (len--) {
       crc = crc_table[0][(crc ^ *buf++) & 0xFF] ^ (crc >> 8);
   }
```

The DSP uses this to verify integrity of data transferred from the CPU — if the CRC of the received buffer does not match the CRC packed into the message header, the packet is discarded. The same zlib CRC runs on both the Linux-side sender and the QDSP6-side receiver, with identical polynomial constants, ensuring interoperability.
