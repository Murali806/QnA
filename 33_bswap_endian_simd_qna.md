# Q33: Byte Swap and Endianness — bswap, cpu_to_be32, NEON Bulk Swap

**Difficulty:** Medium
**Topic:** Endianness, byte swap, network byte order
**Source:** Linux `include/linux/swab.h`; ARM `REV`/`REV16` instructions; ADSP IPC headers

---

## 1. Problem Statement

Endianness describes the order in which bytes of a multi-byte integer are stored in memory. Systems that share memory (network stacks, DSP/CPU IPC, file formats) must agree on byte order, or explicitly swap bytes when crossing the boundary.

**Tasks:**

(a) Implement `bswap16`, `bswap32`, `bswap64` **without using any stdlib** — using only shift and mask operations.

(b) Implement `cpu_to_be32` / `be32_to_cpu` portably, detecting endianness at compile time.

(c) Show how to use ARM NEON to bulk-swap an array of 1024 `uint32_t` samples.

(d) Explain when DSP/CPU endianness mismatch matters in shared-memory IPC.

**Constraints:**

| Parameter        | Constraint                                                     |
|------------------|----------------------------------------------------------------|
| No stdlib        | No `htonl`, `ntohl`, `bswap_32`, `<endian.h>` in (a)          |
| Portability      | Use `__BYTE_ORDER__` / `__BIG_ENDIAN__` compile-time macros    |
| NEON target      | ARM AArch32/AArch64 with NEON (`-mfpu=neon` or default)        |
| Array size       | 1024 × uint32_t = 4096 bytes (fits in L1 cache)                |
| Correctness      | `bswap32(bswap32(x)) == x` for all x (idempotency in pairs)    |

---

## 2. Understanding the Problem

### Big-Picture Flow

```
                Input value or buffer
                       │
            ┌──────────┴──────────┐
            │                     │
       single value          array of values
            │                     │
            ▼                     ▼
    ┌──────────────┐     ┌────────────────────┐
    │ shift+mask / │     │ NEON vrev32q_u8    │
    │ __builtin_   │     │ (process 4 elems   │
    │  bswap32     │     │  per 128-bit reg)  │
    └──────┬───────┘     └─────────┬──────────┘
           │                       │
           └───────────┬───────────┘
                       ▼
                ┌──────────────┐
                │ ARM REV inst.│  1 cycle on Cortex-A
                │ x86 BSWAP    │  1 cycle on x86
                │ Hexagon SWIZ │  1 cycle on QDSP6
                └──────┬───────┘
                       ▼
              Endianness-converted
                output (big-endian
                or little-endian)
                       │
                       ▼
       ┌──────────────────────────────┐
       │ cpu_to_be32 / be32_to_cpu    │
       │ portably hides endianness at │
       │ IPC / network / file boundary│
       └──────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Endianness is a memory-storage convention; once a   │
│ value is in a CPU register it has no endianness.    │
│ All swaps happen at memory boundaries (load/store). │
└─────────────────────────────────────────────────────┘

### 2.1 Little-endian vs big-endian

```
Value: 0x12345678  (32-bit)

Little-endian (x86, ARM in default mode, Hexagon DSP):
  Address:  base+0  base+1  base+2  base+3
  Byte:      0x78    0x56    0x34    0x12
  Least significant byte stored FIRST (at lowest address).

Big-endian (network byte order, some MIPS, older SPARC):
  Address:  base+0  base+1  base+2  base+3
  Byte:      0x12    0x34    0x56    0x78
  Most significant byte stored FIRST (at lowest address).
```

A byte swap reverses the byte order:

```
bswap32(0x12345678) = 0x78563412
bswap32(0x12345678):
  byte 3 (0x12) -> byte 0
  byte 2 (0x34) -> byte 1
  byte 1 (0x56) -> byte 2
  byte 0 (0x78) -> byte 3
```

### 2.2 When is bswap needed?

| Scenario                         | Requires bswap?                             |
|----------------------------------|---------------------------------------------|
| TCP/IP headers (network order)   | Yes: `htonl`/`ntohl` on little-endian hosts |
| ELF file parsing on wrong arch   | Yes: ELF header is big-endian by spec        |
| WAV/AIFF audio (big-endian)      | Conditional on host endianness               |
| Shared memory DSP IPC            | Only if DSP and CPU have different endianness|
| Internal arithmetic              | Never (endianness is invisible to arithmetic)|

### 2.3 The shift-mask decomposition for bswap32

```
x = 0xAABBCCDD

Goal: result = 0xDDCCBBAA

Extract and reposition each byte:
  byte 0 (0xDD): x & 0x000000FF         = 0x000000DD  -> shift left  24 -> 0xDD000000
  byte 1 (0xCC): x & 0x0000FF00 >> 8    = 0x000000CC  -> shift left  8  -> 0x00CC0000
  byte 2 (0xBB): x & 0x00FF0000 >> 16   = 0x000000BB  -> shift right 8  -> 0x0000BB00
  byte 3 (0xAA): x & 0xFF000000 >> 24   = 0x000000AA  -> stays       0  -> 0x000000AA

OR all together:
  0xDD000000 | 0x00CC0000 | 0x0000BB00 | 0x000000AA = 0xDDCCBBAA ✓
```

### 2.4 ARM REV instruction

The compiler recognises the shift-mask pattern and emits a single `REV` instruction:

```asm
; ARM AArch32
REV  r0, r0      ; byte-reverse a 32-bit register: 1 cycle, 1 instruction

; ARM AArch64
REV  w0, w0      ; 32-bit byte-reverse
REV  x0, x0      ; 64-bit byte-reverse

; REV16: swap bytes within each 16-bit halfword
REV16 r0, r0     ; 0xAABBCCDD -> 0xBBAADDCC
```

`__builtin_bswap32(x)` is the portable GCC/Clang way to request `REV`; the compiler emits it regardless of whether the programmer wrote the shift-mask form or called the builtin.

---

## 3. Visual Walkthrough

### 3.1 bswap16

```
x = 0xABCD  (16 bits)

Byte 0 (low)  = 0xCD  -> move to high byte: 0xCD << 8 = 0xCD00
Byte 1 (high) = 0xAB  -> move to low byte:  0xAB >> 8 = 0x00AB

Result = 0xCD00 | 0x00AB = 0xCDAB ✓
```

### 3.2 bswap32 step-by-step

```
x = 0x12345678

Step 1: isolate and shift byte 0 (0x78) to byte 3 position:
        (x & 0x000000FF) << 24
        = 0x00000078 << 24 = 0x78000000

Step 2: isolate and shift byte 1 (0x56) to byte 2 position:
        (x & 0x0000FF00) << 8
        = 0x00005600 << 8  = 0x00560000

Step 3: isolate and shift byte 2 (0x34) to byte 1 position:
        (x & 0x00FF0000) >> 8
        = 0x00340000 >> 8  = 0x00003400

Step 4: isolate and shift byte 3 (0x12) to byte 0 position:
        (x & 0xFF000000) >> 24
        = 0x12000000 >> 24 = 0x00000012

OR all parts:
  0x78000000
| 0x00560000
| 0x00003400
| 0x00000012
= 0x78563412  ✓
```

### 3.3 bswap64

```
x = 0x0102030405060708

bswap64 swaps 8 bytes:
  byte 7 (0x01) -> byte 0:   0x01 << 56 = 0x0100000000000000
  byte 6 (0x02) -> byte 1:   0x02 << 40 = 0x0002000000000000
  byte 5 (0x03) -> byte 2:   0x03 << 24 = 0x0000030000000000  (wait: >> not <<)

Let's redo with explicit positions:

Original byte layout (memory, LE host):
  addr+0: 0x08  addr+1: 0x07  addr+2: 0x06  addr+3: 0x05
  addr+4: 0x04  addr+5: 0x03  addr+6: 0x02  addr+7: 0x01

After bswap64, byte layout:
  addr+0: 0x01  addr+1: 0x02  addr+2: 0x03  addr+3: 0x04
  addr+4: 0x05  addr+5: 0x06  addr+6: 0x07  addr+7: 0x08

Result as integer: 0x0807060504030201

ARM assembly for bswap64 (AArch64):
  REV x0, x0    ; single instruction, 1 cycle ✓
```

### 3.4 NEON bulk swap of uint32 array

```
Array of 4 uint32_t values in a 128-bit NEON register (16 bytes):
  [ 0x12345678 | 0xAABBCCDD | 0xDEADBEEF | 0x01020304 ]
  ┌────────────┬────────────┬────────────┬────────────┐
  │ 78 56 34 12│ DD CC BB AA│ EF BE AD DE│ 04 03 02 01│  (LE byte layout)
  └────────────┴────────────┴────────────┴────────────┘

vrev64q_u32: reverse bytes within each 64-bit lane:
  Pairs up elements:  [e0,e1] and [e2,e3] each form a 64-bit pair.
  After vrev64q_u32:
  [ 0xAABBCCDD | 0x12345678 | 0x01020304 | 0xDEADBEEF ]

That reverses elements within 64-bit pairs, NOT byte-swap within uint32.

Correct approach for byte-swapping uint32 elements: vrev32q_u8

vrev32q_u8: reverse bytes within each 32-bit group:
  Input bytes per 32-bit group:  [78 56 34 12]  [DD CC BB AA]  ...
  After vrev32q_u8:              [12 34 56 78]  [AA BB CC DD]  ...
  Read as uint32:                [0x12345678 -> 0x78563412 ... wait]

Let's be precise:
  Input uint32[0] = 0x12345678, stored LE as bytes: 78 56 34 12
  vrev32q_u8 reverses those 4 bytes:              -> 12 34 56 78
  Read back as uint32 LE: 0x78563412 ✓ (byte-swapped!)

So vrev32q_u8 on a NEON register containing uint32_t values
performs bswap32 on each element simultaneously.

Processing 1024 uint32_t values = 256 × 128-bit NEON registers.
```

### 3.5 cpu_to_be32 portability

```
#if __BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__
  cpu_to_be32(x) = bswap32(x)   /* LE host: must swap to get BE */
  be32_to_cpu(x) = bswap32(x)   /* BE data: must swap to get LE */
#elif __BYTE_ORDER__ == __ORDER_BIG_ENDIAN__
  cpu_to_be32(x) = (x)           /* BE host: already in BE order */
  be32_to_cpu(x) = (x)
#endif
```

### 3.6 Register state evolution: A,B,C,D → D,C,B,A

```
Before bswap32 (32-bit register r0):
  ┌────┬────┬────┬────┐
  │ A  │ B  │ C  │ D  │     A = byte 3 (MSB)
  └────┴────┴────┴────┘     D = byte 0 (LSB)
   31..24 23..16 15..8 7..0

After REV r0,r0  (or shift-mask sequence):
  ┌────┬────┬────┬────┐
  │ D  │ C  │ B  │ A  │     bytes reversed in place
  └────┴────┴────┴────┘
   31..24 23..16 15..8 7..0

bswap16 on a halfword:
  Before:  [ A | B ]    A=high, B=low
  After:   [ B | A ]    REV16

bswap64 on doubleword:
  Before:  [ A | B | C | D | E | F | G | H ]
  After:   [ H | G | F | E | D | C | B | A ]
```

### 3.7 SIMD lane diagram: vrev32q_u8 inside a 128-bit register

```
Q0 register (16 bytes), interpreted as 4× uint32 lanes:

 lane 3            lane 2            lane 1            lane 0
 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
 │A3 B3 C3 D3 │  │A2 B2 C2 D2 │  │A1 B1 C1 D1 │  │A0 B0 C0 D0 │
 └──┬──┬──┬──┬─┘  └──┬──┬──┬──┬─┘  └──┬──┬──┬──┬─┘  └──┬──┬──┬──┬─┘
    │  │  │  │       │  │  │  │       │  │  │  │       │  │  │  │
    ▼  ▼  ▼  ▼       ▼  ▼  ▼  ▼       ▼  ▼  ▼  ▼       ▼  ▼  ▼  ▼
   reverse within each 32-bit group (vrev32q_u8)
    │  │  │  │       │  │  │  │       │  │  │  │       │  │  │  │
 ┌──▼──▼──▼──▼─┐  ┌──▼──▼──▼──▼─┐  ┌──▼──▼──▼──▼─┐  ┌──▼──▼──▼──▼─┐
 │D3 C3 B3 A3 │  │D2 C2 B2 A2 │  │D1 C1 B1 A1 │  │D0 C0 B0 A0 │
 └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘

  Result: each of the 4 uint32 lanes has been byte-swapped independently.
  One VREV32.8 instruction does this for ALL 4 lanes in 1 cycle.
```

### 3.8 Step-by-step trace table — bswap32(0xDEADBEEF)

```
┌───────┬─────────────────────┬─────────────────────┬─────────────────────┐
│ Step  │ Operation           │ Intermediate (hex)  │ Comment             │
├───────┼─────────────────────┼─────────────────────┼─────────────────────┤
│   1   │ x & 0xFF000000      │ 0xDE000000          │ isolate byte 3      │
│   2   │ ... >> 24           │ 0x000000DE          │ → byte 0 slot       │
├───────┼─────────────────────┼─────────────────────┼─────────────────────┤
│   3   │ x & 0x00FF0000      │ 0x00AD0000          │ isolate byte 2      │
│   4   │ ... >> 8            │ 0x0000AD00          │ → byte 1 slot       │
├───────┼─────────────────────┼─────────────────────┼─────────────────────┤
│   5   │ x & 0x0000FF00      │ 0x0000BE00          │ isolate byte 1      │
│   6   │ ... << 8            │ 0x00BE0000          │ → byte 2 slot       │
├───────┼─────────────────────┼─────────────────────┼─────────────────────┤
│   7   │ x & 0x000000FF      │ 0x000000EF          │ isolate byte 0      │
│   8   │ ... << 24           │ 0xEF000000          │ → byte 3 slot       │
├───────┼─────────────────────┼─────────────────────┼─────────────────────┤
│   9   │ OR all 4 together   │ 0xEFBEADDE          │ final result        │
└───────┴─────────────────────┴─────────────────────┴─────────────────────┘

Equivalent ARM assembly: REV w0, w0   (1 instruction, 1 cycle).
```

### 3.9 Sequence/timeline diagram — byte stream → swap → output stream

```
TIME ─────────────────────────────────────────────────────────────►

Input stream (BE network bytes arriving from socket):
   bytes:  12   34   56   78    AB   CD   EF   01     ...
   ┌────┬────┬────┬────┐ ┌────┬────┬────┬────┐
   │ 12 │ 34 │ 56 │ 78 │ │ AB │ CD │ EF │ 01 │ ──► (next 4 bytes)
   └────┴────┴────┴────┘ └────┴────┴────┴────┘
   addr+0 +1   +2   +3    +4   +5   +6   +7

Load as uint32 LE on host (raw, not yet swapped):
   reg_in[0] = 0x78563412   reg_in[1] = 0x01EFCDAB
                        ◀── REV/bswap32 ──►
Output (host endian, ready to interpret):
   reg_out[0] = 0x12345678  reg_out[1] = 0xABCDEF01

Output stream stored back in LE memory:
   ┌────┬────┬────┬────┐ ┌────┬────┬────┬────┐
   │ 78 │ 56 │ 34 │ 12 │ │ 01 │ EF │ CD │ AB │  (LE-stored, value=0x12345678)
   └────┴────┴────┴────┘ └────┴────┴────┴────┘

Pipeline view:
  cycle:     0     1     2     3     4
  LOAD       ──►
  REV              ──►
  STORE                  ──►
  next LOAD              ──► (overlapped, throughput = 1/cycle)
```



### bswap32 without stdlib:

```
Extract bytes using AND + shift:
  b0 = (x >>  0) & 0xFF   (lowest byte)
  b1 = (x >>  8) & 0xFF
  b2 = (x >> 16) & 0xFF
  b3 = (x >> 24) & 0xFF   (highest byte)

Reassemble in reversed order:
  result = (b0 << 24) | (b1 << 16) | (b2 << 8) | b3

Optimized single expression:
  result = ((x & 0xFF000000) >> 24)
         | ((x & 0x00FF0000) >>  8)
         | ((x & 0x0000FF00) <<  8)
         | ((x & 0x000000FF) << 24)
```

### NEON bulk swap:

```
For each 128-bit chunk (4 uint32_t values):
  1. vld1q_u8: load 16 bytes
  2. vrev32q_u8: reverse bytes within each 4-byte group
  3. vst1q_u8: store 16 bytes
```

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>

/* ------------------------------------------------------------------
 * bswap16: swap 2 bytes
 *
 * 0xAABB -> 0xBBAA
 *
 * Cast to uint16_t prevents sign-extension issues.
 * The two operations are symmetric: each byte moves to the other's slot.
 * ------------------------------------------------------------------ */
static inline uint16_t bswap16(uint16_t x)
{
    /* Move low byte to high position, high byte to low position. */
    return (uint16_t)(((x & 0x00FFu) << 8) |
                      ((x & 0xFF00u) >> 8));
}

/* ------------------------------------------------------------------
 * bswap32: swap 4 bytes
 *
 * 0x12345678 -> 0x78563412
 *
 * Four masks isolate each byte; four shifts reposition them.
 * The OR combines all four repositioned bytes into the result.
 *
 * Note: On ARM, GCC recognizes this pattern and emits:
 *   REV  r0, r0     ; one instruction, one cycle
 * On x86 with GCC -O2:
 *   BSWAP eax       ; one instruction, one cycle
 * So this source form is as fast as __builtin_bswap32 after optimization.
 * ------------------------------------------------------------------ */
static inline uint32_t bswap32(uint32_t x)
{
    return ((x & 0xFF000000u) >> 24) |  /* byte 3 -> byte 0 */
           ((x & 0x00FF0000u) >>  8) |  /* byte 2 -> byte 1 */
           ((x & 0x0000FF00u) <<  8) |  /* byte 1 -> byte 2 */
           ((x & 0x000000FFu) << 24);   /* byte 0 -> byte 3 */
}

/* ------------------------------------------------------------------
 * bswap64: swap 8 bytes
 *
 * 0x0102030405060708 -> 0x0807060504030201
 *
 * Same principle as bswap32, extended to 8 bytes.
 * The ULL suffixes ensure 64-bit arithmetic; without them, the
 * shifts >> 32 and << 32 would be undefined behaviour on 32-bit int.
 *
 * Alternative: bswap64(x) = ((uint64_t)bswap32(x) << 32) | bswap32(x >> 32)
 * ------------------------------------------------------------------ */
static inline uint64_t bswap64(uint64_t x)
{
    return ((x & 0xFF00000000000000ULL) >> 56) |
           ((x & 0x00FF000000000000ULL) >> 40) |
           ((x & 0x0000FF0000000000ULL) >> 24) |
           ((x & 0x000000FF00000000ULL) >>  8) |
           ((x & 0x00000000FF000000ULL) <<  8) |
           ((x & 0x0000000000FF0000ULL) << 24) |
           ((x & 0x000000000000FF00ULL) << 40) |
           ((x & 0x00000000000000FFULL) << 56);
}

/* ------------------------------------------------------------------
 * cpu_to_be32 / be32_to_cpu
 *
 * Portably convert between native CPU byte order and big-endian.
 * Uses compile-time __BYTE_ORDER__ macro (GCC/Clang, since GCC 4.6).
 *
 * On a little-endian host: swap is required.
 * On a big-endian host:    value is already in BE; no-op.
 *
 * be32_to_cpu is the inverse operation and uses the same swap because
 * bswap is its own inverse: bswap(bswap(x)) == x.
 * ------------------------------------------------------------------ */
#if defined(__BYTE_ORDER__) && (__BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__)
  #define cpu_to_be32(x)  bswap32((uint32_t)(x))
  #define be32_to_cpu(x)  bswap32((uint32_t)(x))
  #define cpu_to_be16(x)  bswap16((uint16_t)(x))
  #define be16_to_cpu(x)  bswap16((uint16_t)(x))
  #define cpu_to_be64(x)  bswap64((uint64_t)(x))
  #define be64_to_cpu(x)  bswap64((uint64_t)(x))
#elif defined(__BYTE_ORDER__) && (__BYTE_ORDER__ == __ORDER_BIG_ENDIAN__)
  /* Big-endian host: network/BE order is native order, no swap needed */
  #define cpu_to_be32(x)  ((uint32_t)(x))
  #define be32_to_cpu(x)  ((uint32_t)(x))
  #define cpu_to_be16(x)  ((uint16_t)(x))
  #define be16_to_cpu(x)  ((uint16_t)(x))
  #define cpu_to_be64(x)  ((uint64_t)(x))
  #define be64_to_cpu(x)  ((uint64_t)(x))
#else
  #error "Unknown byte order: define __BYTE_ORDER__"
#endif

/* ------------------------------------------------------------------
 * bswap32_array_neon: bulk byte-swap 1024 uint32_t values using NEON
 *
 * vrev32q_u8: treats the 16-byte register as four 4-byte groups and
 * reverses the byte order within each group.  This is exactly bswap32
 * applied to each uint32_t element simultaneously.
 *
 * Loop processes 4 uint32_t per iteration (16 bytes per NEON register).
 * 1024 / 4 = 256 iterations.
 *
 * For maximum throughput, unroll 4x: process 16 uint32_t (64 bytes)
 * per iteration using 4 NEON registers.
 * ------------------------------------------------------------------ */
#ifdef __ARM_NEON
#include <arm_neon.h>

void bswap32_array_neon(uint32_t *arr, int count)
{
    /* Process 16 elements (64 bytes) per unrolled iteration */
    int i = 0;
    for (; i <= count - 16; i += 16) {
        /* Load four 128-bit registers (4 × 4 × uint32 = 64 bytes) */
        uint8x16_t v0 = vld1q_u8((uint8_t *)(arr + i +  0));
        uint8x16_t v1 = vld1q_u8((uint8_t *)(arr + i +  4));
        uint8x16_t v2 = vld1q_u8((uint8_t *)(arr + i +  8));
        uint8x16_t v3 = vld1q_u8((uint8_t *)(arr + i + 12));

        /* vrev32q_u8: reverse 4 bytes within each 4-byte group.
         * This swaps the byte order of each uint32_t element.
         * Example: bytes [0x78, 0x56, 0x34, 0x12] -> [0x12, 0x34, 0x56, 0x78]
         *          when read as uint32_t: 0x12345678 (big-endian) */
        v0 = vrev32q_u8(v0);
        v1 = vrev32q_u8(v1);
        v2 = vrev32q_u8(v2);
        v3 = vrev32q_u8(v3);

        /* Store results back */
        vst1q_u8((uint8_t *)(arr + i +  0), v0);
        vst1q_u8((uint8_t *)(arr + i +  4), v1);
        vst1q_u8((uint8_t *)(arr + i +  8), v2);
        vst1q_u8((uint8_t *)(arr + i + 12), v3);
    }

    /* Scalar cleanup for remaining elements (count not multiple of 16) */
    for (; i < count; i++)
        arr[i] = bswap32(arr[i]);
}
#endif /* __ARM_NEON */

/* ------------------------------------------------------------------
 * Non-NEON fallback using __builtin_bswap32 (compiles to REV on ARM)
 * ------------------------------------------------------------------ */
void bswap32_array_scalar(uint32_t *arr, int count)
{
    for (int i = 0; i < count; i++)
        arr[i] = __builtin_bswap32(arr[i]);
    /* GCC/Clang emit REV for each element; auto-vectorization may
     * promote this to NEON vrev32q_u8 automatically at -O2. */
}
```

### Python Solution

```python
def bswap16(x: int) -> int:
    """
    Byte-swap a 16-bit unsigned integer.

    0xAABB -> 0xBBAA

    Extract each byte by masking, then shift to the opposite position.
    The final & 0xFFFF ensures we stay within 16-bit range (Python uses
    arbitrary-precision integers, so truncation is explicit).
    """
    return ((x & 0x00FF) << 8 | (x & 0xFF00) >> 8) & 0xFFFF


def bswap32(x: int) -> int:
    """
    Byte-swap a 32-bit unsigned integer.

    0x12345678 -> 0x78563412

    Four mask-and-shift operations extract and reposition each byte.
    The masks ensure we don't mix bytes; the shifts move each byte to
    its mirror position. OR assembles the result.

    Verify round-trip: bswap32(bswap32(x)) == x for all 32-bit x.
    """
    return (
        ((x & 0xFF000000) >> 24) |
        ((x & 0x00FF0000) >>  8) |
        ((x & 0x0000FF00) <<  8) |
        ((x & 0x000000FF) << 24)
    ) & 0xFFFFFFFF


def bswap64(x: int) -> int:
    """
    Byte-swap a 64-bit unsigned integer.

    0x0102030405060708 -> 0x0807060504030201

    Extends the 32-bit pattern to 8 bytes: 8 mask-shift-OR operations.
    The ULL equivalent in C uses 64-bit masks; in Python the integers
    are arbitrary-precision, so no overflow concern — but we mask the
    result to 64 bits.
    """
    return (
        ((x & 0xFF00000000000000) >> 56) |
        ((x & 0x00FF000000000000) >> 40) |
        ((x & 0x0000FF0000000000) >> 24) |
        ((x & 0x000000FF00000000) >>  8) |
        ((x & 0x00000000FF000000) <<  8) |
        ((x & 0x0000000000FF0000) << 24) |
        ((x & 0x000000000000FF00) << 40) |
        ((x & 0x00000000000000FF) << 56)
    ) & 0xFFFFFFFFFFFFFFFF


import sys

def cpu_to_be32(x: int) -> int:
    """
    Convert a 32-bit integer from native CPU byte order to big-endian.

    On little-endian systems (x86, ARM in LE mode, Hexagon):
      - The integer's bytes are stored LSB-first in memory.
      - Big-endian requires MSB-first, so we swap.

    On big-endian systems:
      - Native order IS big-endian; no swap needed.

    sys.byteorder is 'little' on x86/ARM-LE and 'big' on SPARC/MIPS-BE.
    """
    if sys.byteorder == 'little':
        return bswap32(x & 0xFFFFFFFF)
    else:
        return x & 0xFFFFFFFF


def be32_to_cpu(x: int) -> int:
    """
    Convert a big-endian 32-bit integer to native CPU byte order.

    Inverse of cpu_to_be32.  Since bswap is its own inverse
    (bswap(bswap(x)) == x), this function is identical to cpu_to_be32.
    """
    return cpu_to_be32(x)


def bswap32_array(arr: list[int]) -> list[int]:
    """
    Byte-swap every element in a list of uint32_t values.

    In C with NEON this uses vrev32q_u8 on 16-byte chunks.
    In Python we use a list comprehension; the struct module provides
    a vectorized alternative:

        import struct
        packed = struct.pack(f'>{len(arr)}I', *arr)  # big-endian pack
        result = list(struct.unpack(f'<{len(arr)}I', packed))  # LE unpack

    The struct trick works because packing as big-endian and unpacking
    as little-endian is equivalent to bswapping each element.
    """
    return [bswap32(x) for x in arr]


def bswap32_array_struct(arr: list[int]) -> list[int]:
    """
    Vectorized bswap32 using struct module (much faster for large arrays).

    struct.pack('>...I') stores each uint32 in big-endian order.
    struct.unpack('<...I') reads each 4-byte group as little-endian.
    The net effect: each uint32 is byte-swapped.
    """
    import struct
    n = len(arr)
    packed = struct.pack(f'>{n}I', *arr)    # pack as big-endian
    return list(struct.unpack(f'<{n}I', packed))  # unpack as little-endian
```

---

## 6. Dry Run

### bswap32 trace

```
Input: x = 0xDEADBEEF

Binary:  1101 1110  1010 1101  1011 1110  1110 1111
         ^byte 3^   ^byte 2^   ^byte 1^   ^byte 0^
         (0xDE)     (0xAD)     (0xBE)     (0xEF)

Step 1: (x & 0xFF000000) >> 24
        = (0xDE000000) >> 24 = 0x000000DE   <- byte 3 to byte 0 slot

Step 2: (x & 0x00FF0000) >> 8
        = (0x00AD0000) >> 8  = 0x0000AD00   <- byte 2 to byte 1 slot

Step 3: (x & 0x0000FF00) << 8
        = (0x0000BE00) << 8  = 0x00BE0000   <- byte 1 to byte 2 slot

Step 4: (x & 0x000000FF) << 24
        = (0x000000EF) << 24 = 0xEF000000   <- byte 0 to byte 3 slot

OR all:
  0x000000DE
| 0x0000AD00
| 0x00BE0000
| 0xEF000000
= 0xEFBEADDE  ✓

Round-trip: bswap32(0xEFBEADDE) = 0xDEADBEEF ✓ (bswap is its own inverse)
```

### cpu_to_be32 trace on a little-endian host

```
Little-endian host (Hexagon DSP, x86, ARM Cortex-A/M in LE mode):
  CPU integer: 0x12345678
  Memory layout: [0x78] [0x56] [0x34] [0x12]  (LSB at lowest address)

Network (big-endian) expected layout:
  Memory layout: [0x12] [0x34] [0x56] [0x78]  (MSB at lowest address)

cpu_to_be32(0x12345678):
  = bswap32(0x12345678) = 0x78563412

When 0x78563412 is stored by the CPU in little-endian order:
  Memory: [0x12] [0x34] [0x56] [0x78]  ✓ (correct big-endian layout!)
```

### NEON vrev32q_u8 trace

```
Input array (4 uint32_t = 16 bytes), shown as bytes in memory:
  [78 56 34 12 | EF BE AD DE | 00 00 00 01 | FF 00 FF 00]
                                              ^^^^^^^^^^^
  These are the LE byte representations of:
  0x12345678    0xDEADBEEF    0x01000000    0x00FF00FF

After vrev32q_u8 (reverse bytes within each 4-byte group):
  [12 34 56 78 | DE AD BE EF | 01 00 00 00 | 00 FF 00 FF]

Read back as uint32_t (little-endian interpretation):
  0x78563412    0xEFBEADDE    0x00000001    0xFF00FF00

These are the byte-swapped values:
  bswap32(0x12345678) = 0x78563412 ✓
  bswap32(0xDEADBEEF) = 0xEFBEADDE ✓
  bswap32(0x01000000) = 0x00000001 ✓
  bswap32(0x00FF00FF) = 0xFF00FF00 ✓
```

---

## 7. Complexity Analysis

### Mini-Example: bswap16(0x1234)

```
x = 0x1234 = 0001 0010 0011 0100
              ^^^^^^^^^ ^^^^^^^^^
              high byte  low byte
              0x12       0x34

Step 1: (x & 0x00FF) << 8
        = 0x0034 << 8 = 0x3400

Step 2: (x & 0xFF00) >> 8
        = 0x1200 >> 8 = 0x0012

Step 3: OR together: 0x3400 | 0x0012 = 0x3412  ✓

Verification:
  0x3412 in BE-stored memory: bytes [0x34, 0x12]
  Interpreted as LE on host:  value = 0x1234   ← original ✓
```

### Edge Cases

```
(1) 1-byte "swap" — degenerate no-op
    bswap8(x) = x   (a single byte has no internal byte order)
    Linux defines no bswap8 for this reason.
    Lesson: when designing a generic IPC marshaller, special-case the
    sizeof(field)==1 path so it skips the swap dispatch entirely.

(2) Endian-mismatch IPC bug (real-world failure mode)

      AP-side struct in C (host LE):                        memory layout
      ┌────────────────────────────────┐                    ─────────────
      struct cmd {  uint32_t opcode;    │  cmd.opcode=1 →   01 00 00 00
                    uint32_t payload;   │                   (4 LE bytes)
                 };

      DSP-side firmware compiled BE (legacy build)
      reads same shared memory directly:
                    cmd.opcode interpreted as 0x01000000   ← BUG
                    DSP routes to opcode 16777216 → not registered
                    → assertion / silent drop

      Fix: every shared field MUST go through cpu_to_le32() at the
           boundary, NOT raw assignment. Annotate struct members with
           a __le32 / __be32 tag (Linux sparse) to catch at compile time.

(3) bswap composes with itself (involution):
    bswap32(bswap32(x)) == x for all x.
    Useful invariant: a round-trip through a packet header should
    leave bytes unchanged.
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Every modern compiler recognises the shift-mask     │
│ idiom and emits a single REV/BSWAP instruction.     │
│ Hand-written __builtin_bswap32 is purely about      │
│ portability and clarity, NOT performance.           │
└─────────────────────────────────────────────────────┘

### Comparison: Scalar vs Builtin vs SIMD vs Hardware

```
┌────────────────────┬─────────┬──────────┬──────────┬───────────────────┐
│ Approach           │ Cycles  │ Bytes    │ Inst.    │ When to use       │
│                    │ /elem.  │ /elem.   │ count    │                   │
├────────────────────┼─────────┼──────────┼──────────┼───────────────────┤
│ shift+mask scalar  │  ~3     │   4      │ 7 ALU    │ Educational; old  │
│ (4 AND, 4 SHIFT,   │ (after  │          │ ops      │ compilers without │
│  3 OR)             │ -O2: 1) │          │          │ pattern matching  │
├────────────────────┼─────────┼──────────┼──────────┼───────────────────┤
│ __builtin_bswap32  │   1     │   4      │ 1 (REV/  │ DEFAULT for       │
│                    │         │          │  BSWAP)  │ scalar code       │
├────────────────────┼─────────┼──────────┼──────────┼───────────────────┤
│ NEON vrev32q_u8    │  0.25   │   4      │ 1 instr/ │ Bulk arrays >     │
│ (4 elems / instr)  │         │          │ 4 elems  │ 32 elements       │
├────────────────────┼─────────┼──────────┼──────────┼───────────────────┤
│ NEON unrolled ×4   │  0.0625 │   4      │ 1 instr/ │ Hot loops; cache- │
│ (16 elems / iter)  │         │          │ 16 elems │ resident arrays   │
├────────────────────┼─────────┼──────────┼──────────┼───────────────────┤
│ Hardware REV (ARM) │   1     │   4 or 8 │ 1 cycle  │ Implicit via      │
│ x86 BSWAP / MOVBE  │         │          │          │ bswap builtin     │
│ Hexagon swiz       │         │          │          │                   │
└────────────────────┴─────────┴──────────┴──────────┴───────────────────┘

Memory-bandwidth ceiling: at 12.8 GB/s LPDDR4, scalar bswap32 already
saturates the bus at ~3.2 G ops/sec; NEON wins only when source/destination
buffers fit in L1/L2 cache (memory-bound vs compute-bound).
```



| Operation                 | Time       | Space  | ARM Instructions     | Notes                              |
|---------------------------|------------|--------|----------------------|------------------------------------|
| `bswap16` scalar          | O(1)       | O(1)   | `REV16` (1)          | 1 ARM instruction after opt.       |
| `bswap32` scalar          | O(1)       | O(1)   | `REV` (1)            | 1 ARM instruction after opt.       |
| `bswap64` scalar          | O(1)       | O(1)   | `REV` 64-bit (1)     | AArch64: 1 instruction             |
| `cpu_to_be32` LE host     | O(1)       | O(1)   | `REV` (1)            | Compiles to same as bswap32        |
| `cpu_to_be32` BE host     | O(1)       | O(1)   | No-op (0)            | Optimized away entirely            |
| NEON bulk (N elements)    | O(N/4)     | O(1)   | N/4 × `VREV32.8`     | 4 elements per instruction         |
| NEON bulk unrolled ×4     | O(N/16)    | O(1)   | N/16 iterations      | 16 elements per loop body          |
| Scalar fallback (N elems) | O(N)       | O(1)   | N × `REV`            | Auto-vectorized by compiler at O2  |

**Throughput on Cortex-A72 (NEON):**
- `VREV32.8` throughput: 1 per cycle, processes 4 × uint32.
- Bulk swap 1024 uint32 = 256 NEON ops = 256 cycles + loop overhead.
- At 2 GHz: ~130 ns for 4096 bytes. Memory bandwidth is usually the bottleneck.

---

## 8. Follow-up / Optimization

### Compile-time vs runtime endianness detection

```c
/* Prefer compile-time: zero overhead */
#if __BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__
    /* ... */
#endif

/* Runtime detection (portable but adds a branch every call): */
static int is_little_endian(void)
{
    uint32_t x = 1;
    return *(uint8_t *)&x == 1;  /* true if LSB is at lowest address */
}

/* Best practice: use the compile-time approach; reserve runtime for
 * truly portable library code that cannot rely on __BYTE_ORDER__. */
```

### REV16 — swap bytes within halfwords

```c
/* REV16 swaps the two bytes within each 16-bit halfword of a 32-bit register.
 * 0xAABBCCDD -> 0xBBAADDCC
 * Useful for endian-converting packed 16-bit samples. */
static inline uint32_t bswap_per_halfword(uint32_t x)
{
    return ((x & 0xFF00FF00u) >> 8) | ((x & 0x00FF00FFu) << 8);
    /* GCC emits: REV16 r0, r0 */
}
```

### Mixed-endian (PDP-endian) — historical curiosity

```
PDP-11 stored 32-bit values as two 16-bit words with the HIGH word first,
but bytes within each word in LITTLE-endian order.

0x12345678 stored as:
  addr+0: 0x34  addr+1: 0x12  (high word 0x1234, stored LE)
  addr+2: 0x78  addr+3: 0x56  (low  word 0x5678, stored LE)

Linux kernel has PDPENDIAN support in <asm/byteorder.h> for completeness.
You will never encounter it on modern hardware.
```

### When endianness mismatch matters in DSP/CPU IPC

```
Typical ADSP scenario:
  Application Processor (AP): ARM Cortex-A, little-endian
  Audio DSP (ADSP): Hexagon, little-endian by default

Both are little-endian -> NO byte swap needed for shared memory IPC.

However, endianness matters in these specific sub-cases:

1. AudioReach IPC header format is defined with explicit field widths.
   If a future DSP variant runs in big-endian mode (e.g., some network
   processors derived from Hexagon), every field in:
     struct apm_cmd_header_t { uint32_t opcode; uint32_t payload_size; }
   must be swapped before placement in the shared buffer.

2. Network audio streaming (e.g., AES67/AVB) uses network byte order
   (big-endian) for RTP headers. The audio driver must call cpu_to_be32
   when building RTP packets to send to the network interface, even if
   the DSP processed the samples in little-endian.

3. WAV files use little-endian; AIFF uses big-endian. A transcoder
   running on the DSP must detect and swap when converting between formats.

4. Firmware images for some peripherals (codec chips, WLAN) are stored
   big-endian. The ADSP driver that downloads the firmware must bswap
   each 32-bit word during the DMA transfer setup.

IPC design rule: always annotate struct fields with their intended byte
order in comments, and use cpu_to_be32 / le32_to_cpu at the boundary.
```

---

## 9. Connection to Production Code

**Linux kernel:** `include/linux/swab.h` — defines `__swab16`, `__swab32`, `__swab64` using `__builtin_bswap{16,32,64}` when available, falling back to hand-coded shift-mask expressions. The macros `cpu_to_be32` / `be32_to_cpu` in `include/uapi/linux/byteorder/little_endian.h` wrap these.

**ARM architecture:** The `REV` instruction (ARMv6+) performs a 32-bit byte swap in 1 clock cycle. `REV16` swaps bytes within each halfword. Both are exposed via `__builtin_bswap32` / `__builtin_bswap16` in GCC and Clang.

**ADSP production relevance** — in the AudioReach graph framework:

```c
/* adsp_proc/avs/main/api/ar_utils/inc/ar_osal_types.h (conceptual) */
/* IPC command header: fields defined as little-endian (matches AP+DSP) */
struct gpr_packet_t {
    uint32_t header;          /* version, header_size, packet_size */
    uint32_t dst_port;
    uint32_t src_port;
    uint32_t token;
    uint32_t opcode;
};

/* When logging to a big-endian host tool (e.g., QXDM on Windows):
 * the logger must call cpu_to_be32() on each field for the wire format.
 * The DSP's qdsp6_log_packet() function does exactly this. */
```

**File reference:** `adsp_proc/platform/inc/adsp_ipc_types.h` — all multi-byte fields in shared SMEM structures are annotated `/* LE */`; the AP-side shim driver in `kernel/msm/drivers/audio/` calls `le32_to_cpu()` when reading them. This ensures correctness if the kernel is ever compiled for a big-endian ARM configuration (as is occasionally done for security research builds).
