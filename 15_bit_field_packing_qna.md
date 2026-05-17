# Q15: 64-bit Packet Header Bit-Field Packing / Unpacking

**Difficulty:** Medium
**Topic:** Bitwise operations, protocol headers, embedded systems
**Source:** `platform/fastrpc_dspqueue/inc/dspqueue_shared.h`

---

## 1. Problem Statement

You are working on an inter-processor communication (IPC) channel between a CPU and a DSP. Every message begins with an 8-byte (64-bit) packet header that encodes four fields:

```
Bit layout (MSB to LSB):
 63      56 55    48 47          32 31                             0
 +--------+--------+--------------+--------------------------------+
 | seq_no | num_bufs|    flags     |            length             |
 | 8 bits |  8 bits |   16 bits    |           32 bits             |
 +--------+--------+--------------+--------------------------------+
```

**Fields:**

| Field    | Bits  | Width | Max Value     | Purpose                      |
|----------|-------|-------|---------------|------------------------------|
| length   | 31:0  | 32    | 4 294 967 295 | Payload length in bytes      |
| flags    | 47:32 | 16    | 65 535        | Control flags                |
| num_bufs | 55:48 | 8     | 255           | Number of scatter-gather bufs|
| seq_no   | 63:56 | 8     | 255           | Sequence number (wraps at 255)|

**Tasks:**

- **A)** Implement `pack(len, flags, num_bufs, seq_no) -> uint64_t`
- **B)** Implement `unpack(header) -> (len, flags, num_bufs, seq_no)`
- **C)** Given a packed header, modify ONLY the flags field in place (clear old flags, OR in new).

**Constraints:**

- All inputs are unsigned integers within their field widths.
- The function must work identically on little-endian and big-endian architectures (no pointer tricks).
- The pack operation must be expressible as a single 64-bit integer literal for atomic memory writes.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  64-BIT BIT-FIELD PACKING - END-TO-END                          │
└─────────────────────────────────────────────────────────────────┘

  Producer (CPU)                                Consumer (DSP)
  ─────────────────                             ─────────────────
  ┌───────────────┐
  │ len, flags,   │   four logical fields
  │ num_bufs,     │
  │ seq_no        │
  └───────┬───────┘
          │
          ▼
  ┌──────────────────────────────────┐
  │ pack(): for each field:          │
  │   v = (field & MASK) << SHIFT    │   compile-time constants
  │   acc |= v                       │   collapse to literal
  └──────────┬───────────────────────┘
             │
             ▼
  ┌──────────────────────────────────┐
  │ ATOMIC 8-BYTE STORE              │   one STR / MOV QWORD
  │ *header = acc;                   │   no torn write
  └──────────┬───────────────────────┘
             │
             ▼
  ┌──── shared memory ─────┐
  │ 0x0703ABCD00001234    │ ─────────▶ ┌────────────────┐
  │ 64-bit packed header   │             │ ATOMIC LOAD    │
  └────────────────────────┘             └────────┬───────┘
                                                  │
                                                  ▼
                                         ┌──────────────────────┐
                                         │ unpack(): for field: │
                                         │   v = (h >> SHIFT)   │
                                         │       & MASK         │
                                         └────────┬─────────────┘
                                                  │
                                                  ▼
                                         ┌────────────────┐
                                         │ len, flags, ...│
                                         └────────────────┘

  Update single field (flags) in place:
    h = (h & ~(MASK<<SHIFT)) | ((new & MASK) << SHIFT)
        └─── clear ─────┘     └──── insert ─────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Treat the 64-bit value as numeric, NOT as a byte    │
│ array - this makes the layout endianness-immune.    │
└─────────────────────────────────────────────────────┘

### Why pack fields into one integer?

In systems programming — especially for message queues shared between processors — you frequently need to read or write a descriptor atomically. If the header were a C struct:

```c
struct header {
    uint32_t length;
    uint16_t flags;
    uint8_t  num_bufs;
    uint8_t  seq_no;
};
```

A reader on the DSP could observe a torn write: it might see the new `length` but the old `flags` if the CPU wrote them in two separate store instructions. A single 64-bit integer can be written with one `STR` (ARM) or `MOV QWORD` (x86) instruction, making it naturally atomic on aligned addresses.

### Bit manipulation primitives you need

| Operation | Syntax | Effect |
|---|---|---|
| Shift left | `x << n` | Move bits n positions toward MSB |
| Shift right | `x >> n` | Move bits n positions toward LSB |
| AND mask | `x & mask` | Keep only bits where mask=1, clear the rest |
| OR | `x \| y` | Set bits present in either operand |
| NOT | `~mask` | Flip every bit |
| AND-NOT (clear) | `x & ~mask` | Clear bits where mask=1 |

### Use-cases in production systems

- **Network packet headers** (TCP/IP, Ethernet frames)
- **Register maps** on microcontrollers and DSPs
- **File system metadata** (ext4 inode flags)
- **GPU command buffers** (Vulkan, Metal)
- **Inter-processor queues** (this exact source file)

---

## 3. Visual Walkthrough

### 3.0 64-bit Register Layout - Field Boundaries (ASCII Map)

```
Bit position (MSB at left, LSB at right):

 63       56 55       48 47          32 31                            0
  ┌─────────┬───────────┬──────────────┬───────────────────────────────┐
  │ seq_no  │ num_bufs  │    flags     │           length              │
  │ 8 bits  │  8 bits   │   16 bits    │           32 bits             │
  └────┬────┴─────┬─────┴──────┬───────┴──────────────┬────────────────┘
       │          │            │                      │
       │          │            │                      │
   SHIFT=56   SHIFT=48    SHIFT=32                SHIFT=0
   MASK=0xFF  MASK=0xFF   MASK=0xFFFF             MASK=0xFFFFFFFF

Hex digit map (each hex digit = 4 bits):
  ┌────┬────┬────────┬────────────────┐
  │ se │ nb │  flags │     length     │
  │ XX │ XX │  XXXX  │    XXXXXXXX    │
  └────┴────┴────────┴────────────────┘
   2    2     4           8           ◀── hex digits

Byte view (little-endian memory order, address +0..+7):
  +0  +1  +2  +3  +4  +5  +6  +7
  ┌──┬──┬──┬──┬──┬──┬──┬──┐
  │ length lo──hi │flg│nb│sq│
  └──┴──┴──┴──┴──┴──┴──┴──┘
   ↑              ↑   ↑  ↑
   bits 7:0       47: 55:63:
                  32  48 56
```

### 3.0.1 State-Evolution: Packing Flow with OR Accumulation

```
Input: len=0x1234, flags=0xABCD, num_bufs=3, seq_no=7

┌──────┬─────────────────────────┬─────────────────────────┐
│ Step │ Operation               │ Accumulator (64-bit)    │
├──────┼─────────────────────────┼─────────────────────────┤
│ 0    │ acc = 0                 │ 0x0000_0000_0000_0000   │
├──────┼─────────────────────────┼─────────────────────────┤
│ 1    │ acc |= (len & MASK)<<0  │ 0x0000_0000_0000_1234   │
│      │ length placed bits 31:0 │            ▲▲▲▲         │
├──────┼─────────────────────────┼─────────────────────────┤
│ 2    │ acc |= (flg & MASK)<<32 │ 0x0000_ABCD_0000_1234   │
│      │ flags into bits 47:32   │      ▲▲▲▲               │
├──────┼─────────────────────────┼─────────────────────────┤
│ 3    │ acc |= (nb & MASK)<<48  │ 0x0003_ABCD_0000_1234   │
│      │ num_bufs into 55:48     │   ▲▲                    │
├──────┼─────────────────────────┼─────────────────────────┤
│ 4    │ acc |= (sq & MASK)<<56  │ 0x0703_ABCD_0000_1234   │
│      │ seq_no into 63:56       │ ▲▲                      │
├──────┼─────────────────────────┼─────────────────────────┤
│ DONE │ packed header value     │ 0x0703_ABCD_0000_1234 ✓ │
└──────┴─────────────────────────┴─────────────────────────┘
```

### 3.0.2 State-Evolution: Unpacking Flow

```
Input: packed = 0x0703_ABCD_0000_1234

┌──────┬───────────────────────────────┬─────────────────┐
│ Step │ Operation                     │ Result          │
├──────┼───────────────────────────────┼─────────────────┤
│ 1    │ length   = packed & 0xFFFFFFFF│ 0x0000_1234     │
│      │ (no shift; mask off high)     │                 │
├──────┼───────────────────────────────┼─────────────────┤
│ 2    │ flags    = (packed>>32)&0xFFFF│ 0x0000_ABCD     │
│      │ shift right brings to bit 0   │                 │
├──────┼───────────────────────────────┼─────────────────┤
│ 3    │ num_bufs = (packed>>48)&0xFF  │ 0x03            │
├──────┼───────────────────────────────┼─────────────────┤
│ 4    │ seq_no   = (packed>>56)&0xFF  │ 0x07            │
└──────┴───────────────────────────────┴─────────────────┘

Recovered: (len=0x1234, flags=0xABCD, num_bufs=3, seq_no=7) ✓
```

### 3.0.3 State-Evolution: In-Place Single-Field Update (flags)

```
Input: header=0x0703_ABCD_0000_1234, new_flags=0x0001

┌──────┬─────────────────────────────┬───────────────────────┐
│ Step │ Operation                   │ Value                 │
├──────┼─────────────────────────────┼───────────────────────┤
│ 1    │ clear_mask = 0xFFFF<<32     │ 0x0000_FFFF_0000_0000 │
├──────┼─────────────────────────────┼───────────────────────┤
│ 2    │ ~clear_mask                 │ 0xFFFF_0000_FFFF_FFFF │
├──────┼─────────────────────────────┼───────────────────────┤
│ 3    │ header & ~clear_mask        │ 0x0703_0000_0000_1234 │
│      │ (flags zeroed, rest intact) │       ▲▲▲▲ cleared    │
├──────┼─────────────────────────────┼───────────────────────┤
│ 4    │ (new_flags & 0xFFFF) << 32  │ 0x0000_0001_0000_0000 │
├──────┼─────────────────────────────┼───────────────────────┤
│ 5    │ step3 | step4               │ 0x0703_0001_0000_1234 │
│      │ FINAL                       │       ▲▲▲▲ inserted   │
└──────┴─────────────────────────────┴───────────────────────┘

Other fields: 0x07 / 0x03 / 0x0000_1234 unchanged ✓
```

### 3.0.4 Step-by-Step Trace Table (Pack Operation)

```
┌────────┬─────────────┬─────────┬─────────────┬──────────────────────┐
│ Field  │ Raw input   │ MASK    │ << SHIFT    │ Contribution         │
├────────┼─────────────┼─────────┼─────────────┼──────────────────────┤
│ length │ 0x0000_1234 │ 0xFFFFFFFF│ << 0       │ 0x0000_0000_0000_1234│
│ flags  │ 0x0000_ABCD │ 0xFFFF    │ << 32      │ 0x0000_ABCD_0000_0000│
│ numbufs│ 0x03        │ 0xFF      │ << 48      │ 0x0003_0000_0000_0000│
│ seq_no │ 0x07        │ 0xFF      │ << 56      │ 0x0700_0000_0000_0000│
├────────┴─────────────┴─────────┴─────────────┴──────────────────────┤
│ OR all four contributions:           0x0703_ABCD_0000_1234           │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.1 The 64-bit word as 8 labeled bytes

Memory is byte-addressed. When a `uint64_t` is stored at address A on a little-endian machine, byte A holds bits 7:0, byte A+1 holds bits 15:8, etc.

```
Address offset:   +0       +1       +2       +3       +4       +5       +6       +7
Bit range:        [7:0]  [15:8]  [23:16]  [31:24]  [39:32]  [47:40]  [55:48]  [63:56]
Field:            |<-----------  length (32 bits)  ----------->|flags16b|num_bufs| seq_no|
```

On a big-endian machine the byte order is reversed, but the *bit field* positions inside the 64-bit integer remain the same — this is why we work with the integer value, not with byte pointers.

### 3.2 Step-by-step construction of the example

```
Input: len=0x1234, flags=0xABCD, num_bufs=3, seq_no=7
```

**Step 1 — Place `len` in bits 31:0 (shift left by 0):**

```
len = 0x00001234

Binary (64-bit):
0000 0000  0000 0000  0000 0000  0000 0000
0000 0000  0000 0000  0001 0010  0011 0100
                                 ^^^^ ^^^^  <- 0x34 in byte 0
                       ^^^^ ^^^^            <- 0x12 in byte 1

After masking with 0xFFFFFFFF:
0x 0000 0000 0000 1234

Shift left 0:
0x 0000 0000 0000 1234
```

**Step 2 — Place `flags` in bits 47:32 (shift left by 32):**

```
flags = 0xABCD

After masking with 0xFFFF:
0x 0000 ABCD

Shift left 32:
0x 0000 ABCD 0000 0000

Binary view of the 64-bit accumulator after OR:
Bits 63..48: 0x0000
Bits 47..32: 0xABCD   <-- flags land here
Bits 31..0 : 0x00001234
```

**Step 3 — Place `num_bufs` in bits 55:48 (shift left by 48):**

```
num_bufs = 3 = 0x03

After masking with 0xFF:
0x03

Shift left 48:
0x 0003 0000 0000 0000

Binary view after OR:
Bits 63..56: 0x00
Bits 55..48: 0x03   <-- num_bufs lands here
Bits 47..32: 0xABCD
Bits 31..0 : 0x00001234
```

**Step 4 — Place `seq_no` in bits 63:56 (shift left by 56):**

```
seq_no = 7 = 0x07

After masking with 0xFF:
0x07

Shift left 56:
0x 0700 0000 0000 0000

Binary view after OR (final result):
Bits 63..56: 0x07   <-- seq_no
Bits 55..48: 0x03   <-- num_bufs
Bits 47..32: 0xABCD <-- flags
Bits 31..0 : 0x00001234 <-- length

packed = 0x 0703 ABCD 0000 1234
```

**Grid view with all 8 bytes labeled:**

```
Byte offset: [7]      [6]      [5]      [4]      [3]      [2]      [1]      [0]
Hex value:   07       03       AB       CD       00       00       12       34
Field:       seq_no   num_bufs <-- flags ------>  <-------------- length ----------->
```

### 3.3 Unpack: extracting each field

Starting from `packed = 0x0703ABCD00001234`:

```
Extract length (bits 31:0):
  packed >> 0  = 0x0703ABCD00001234
  & 0xFFFFFFFF = 0x00001234   ✓

Extract flags (bits 47:32):
  packed >> 32 = 0x0000000000703ABCD  -- wrong, let's be precise:
  packed >> 32 = 0x000000000703ABCD   (shift 32 positions right)
             = 0x0703ABCD
  & 0xFFFF    = 0x0000ABCD   ✓

Extract num_bufs (bits 55:48):
  packed >> 48 = 0x0000000000000703
  & 0xFF       = 0x03   ✓

Extract seq_no (bits 63:56):
  packed >> 56 = 0x0000000000000007
  & 0xFF       = 0x07   ✓
```

---

## 4. Approach & Algorithm

### Pack

1. For each field, AND with its width mask to prevent oversized values from corrupting adjacent fields.
2. Cast to `uint64_t` before shifting (critical: shifting a 32-bit value left by 32 is undefined behavior in C).
3. Shift left by the field's starting bit position.
4. OR all four shifted values together.

### Unpack

1. Shift right to bring the desired field to bits 0..N-1.
2. AND with the field's width mask to clear bits above the field.

### Modify a single field (flags)

1. Clear the existing flags bits using a mask: `header & ~(0xFFFFULL << 32)`.
2. Shift and mask the new flags value.
3. OR the new flags into the cleared header.

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <stddef.h>

/* -------------------------------------------------------
 * Field positions and masks
 * ------------------------------------------------------- */
#define LEN_SHIFT      0
#define LEN_MASK       0xFFFFFFFFULL   /* 32 bits */

#define FLAGS_SHIFT    32
#define FLAGS_MASK     0xFFFFULL       /* 16 bits */

#define NUMBUFS_SHIFT  48
#define NUMBUFS_MASK   0xFFULL         /* 8 bits */

#define SEQNO_SHIFT    56
#define SEQNO_MASK     0xFFULL         /* 8 bits */

/* -------------------------------------------------------
 * pack(): assemble a 64-bit packet header
 *
 * Each field is:
 *   1. Cast to uint64_t  -- prevent UB on 32-bit shift
 *   2. ANDed with mask   -- clamp to field width
 *   3. Shifted to position
 * All four contributions are ORed together.
 * ------------------------------------------------------- */
uint64_t pack(uint32_t len, uint16_t flags,
              uint8_t num_bufs, uint8_t seq_no)
{
    return
        /* length occupies bits 31:0 */
        (((uint64_t)len      & LEN_MASK)     << LEN_SHIFT)     |
        /* flags occupies bits 47:32 */
        (((uint64_t)flags    & FLAGS_MASK)   << FLAGS_SHIFT)   |
        /* num_bufs occupies bits 55:48 */
        (((uint64_t)num_bufs & NUMBUFS_MASK) << NUMBUFS_SHIFT) |
        /* seq_no occupies bits 63:56 */
        (((uint64_t)seq_no   & SEQNO_MASK)   << SEQNO_SHIFT);
}

/* -------------------------------------------------------
 * unpack(): decompose a 64-bit header into its fields
 *
 * For each field:
 *   1. Shift RIGHT to bring the field to bit 0
 *   2. AND with mask to isolate exactly those bits
 * ------------------------------------------------------- */
void unpack(uint64_t header,
            uint32_t *len, uint16_t *flags,
            uint8_t  *num_bufs, uint8_t *seq_no)
{
    /* bits 31:0 -> no shift needed, just mask */
    *len      = (uint32_t)((header >> LEN_SHIFT)     & LEN_MASK);

    /* bits 47:32 -> shift 32, mask 16 bits */
    *flags    = (uint16_t)((header >> FLAGS_SHIFT)   & FLAGS_MASK);

    /* bits 55:48 -> shift 48, mask 8 bits */
    *num_bufs = (uint8_t) ((header >> NUMBUFS_SHIFT) & NUMBUFS_MASK);

    /* bits 63:56 -> shift 56, mask 8 bits */
    *seq_no   = (uint8_t) ((header >> SEQNO_SHIFT)   & SEQNO_MASK);
}

/* -------------------------------------------------------
 * update_flags(): replace ONLY the flags field
 *
 * Step 1: build a mask covering bits 47:32
 * Step 2: clear those bits in the original header  (AND ~mask)
 * Step 3: OR in the new flags value shifted to position
 * ------------------------------------------------------- */
uint64_t update_flags(uint64_t header, uint16_t new_flags)
{
    /* mask covers exactly the 16 flag bits in position */
    uint64_t clear_mask = FLAGS_MASK << FLAGS_SHIFT;  /* 0x0000FFFF00000000 */

    /* zero out old flags, insert new */
    return (header & ~clear_mask)
         | (((uint64_t)new_flags & FLAGS_MASK) << FLAGS_SHIFT);
}
```

### Python Solution

```python
# Constants
LEN_SHIFT     = 0
LEN_MASK      = 0xFFFFFFFF   # 32 bits

FLAGS_SHIFT   = 32
FLAGS_MASK    = 0xFFFF        # 16 bits

NUMBUFS_SHIFT = 48
NUMBUFS_MASK  = 0xFF          # 8 bits

SEQNO_SHIFT   = 56
SEQNO_MASK    = 0xFF          # 8 bits


def pack(length: int, flags: int, num_bufs: int, seq_no: int) -> int:
    """
    Assemble a 64-bit packet header.

    Python integers have arbitrary precision so there is no UB risk from
    large shifts, but we still mask each field to prevent a caller mistake
    (e.g., passing length=0x1_0000_0000) from corrupting adjacent fields.
    """
    word  = (length   & LEN_MASK)     << LEN_SHIFT      # bits 31:0
    word |= (flags    & FLAGS_MASK)   << FLAGS_SHIFT    # bits 47:32
    word |= (num_bufs & NUMBUFS_MASK) << NUMBUFS_SHIFT  # bits 55:48
    word |= (seq_no   & SEQNO_MASK)   << SEQNO_SHIFT    # bits 63:56
    return word


def unpack(header: int) -> tuple:
    """
    Decompose a 64-bit header into (length, flags, num_bufs, seq_no).

    Each field: shift right to bit-0, then AND with field-width mask.
    """
    length   = (header >> LEN_SHIFT)     & LEN_MASK      # bits 31:0
    flags    = (header >> FLAGS_SHIFT)   & FLAGS_MASK    # bits 47:32
    num_bufs = (header >> NUMBUFS_SHIFT) & NUMBUFS_MASK  # bits 55:48
    seq_no   = (header >> SEQNO_SHIFT)   & SEQNO_MASK    # bits 63:56
    return length, flags, num_bufs, seq_no


def update_flags(header: int, new_flags: int) -> int:
    """
    Replace only the flags field without disturbing other fields.

    1. Build a positioned mask for the flags bits.
    2. Clear those bits with AND NOT.
    3. OR in the new value.
    """
    clear_mask = FLAGS_MASK << FLAGS_SHIFT          # 0x0000FFFF00000000
    cleared    = header & ~clear_mask               # zero out flags bits
    return cleared | ((new_flags & FLAGS_MASK) << FLAGS_SHIFT)
```

---

## 6. Dry Run

### Mini-Example: Pack a Minimal Header (zeros + a single byte)

```
Input: len=0, flags=0, num_bufs=0, seq_no=42 (0x2A)

  (0          & 0xFFFFFFFF) << 0   = 0x0000_0000_0000_0000
  (0          & 0xFFFF)     << 32  = 0x0000_0000_0000_0000
  (0          & 0xFF)       << 48  = 0x0000_0000_0000_0000
  (0x2A       & 0xFF)       << 56  = 0x2A00_0000_0000_0000

  OR ─────────────────────────────▶ 0x2A00_0000_0000_0000

Verification:
  byte[7] = 0x2A    ◀── seq_no
  byte[6..0] = 0    ◀── all zero

Unpack roundtrip:
  seq_no   = (h >> 56) & 0xFF = 0x2A ✓
  num_bufs = (h >> 48) & 0xFF = 0    ✓
  flags    = (h >> 32) & 0xFFFF = 0  ✓
  length   =  h        & 0xFFFFFFFF = 0 ✓
```

### Edge Case: Field Overflow Boundary (Width Mask Discipline)

```
EDGE A - Caller passes oversize value (mask saves us):
  pack(len=0xDEADBEEF, flags=0xCAFEBABE, num_bufs=0xFF, seq_no=0xFF)
                            ▲▲▲▲▲▲▲▲▲▲ 32-bit value passed to 16-bit slot!

  Without mask:
    (uint64_t)0xCAFEBABE << 32 = 0xCAFEBABE_00000000
    OR with len at bits 31:0  = 0xCAFEBABE_DEADBEEF
    bits 63:48 corrupt num_bufs and seq_no slots! ✗

  With mask (& 0xFFFF):
    (0xCAFEBABE & 0xFFFF) = 0xBABE
    (0xBABE << 32) = 0x0000_BABE_0000_0000   ✓ stays in lane

EDGE B - All bits set (boundary saturation):
  pack(0xFFFFFFFF, 0xFFFF, 0xFF, 0xFF)
  = 0xFFFF_FFFF_FFFF_FFFF (every bit 1)
  unpack returns the same; round-trip ✓

EDGE C - All zeros:
  pack(0,0,0,0) = 0x0000_0000_0000_0000
  Round-trip fine.
  Note: zero is a valid header (some protocols use it as "no message").

EDGE D - 32-bit shift UB in C:
  uint32_t x = 1;
  uint64_t y = x << 32;     // ✗ UNDEFINED BEHAVIOR - shift width >= type width
  uint64_t y2 = (uint64_t)x << 32;   // ✓ OK - cast first

EDGE E - Signed-shift surprise:
  int32_t  s = -1;
  uint64_t y = (uint64_t)s << 32;
  s sign-extends to 0xFFFF_FFFF_FFFF_FFFF before shift,
  result clobbers fields above bit 32. Always use unsigned types.

EDGE F - Update flags with 0xFFFF (set all flag bits):
  header & ~mask  → flags slot = 0
  | (0xFFFF << 32) → flags slot = 0xFFFF
  Result: flags region fully set, others untouched. ✓

EDGE G - Update flags with 0 (clear all flag bits):
  header & ~mask  → flags slot = 0
  | (0 << 32)     → still 0
  Result: flags region cleared, others untouched. ✓
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ ALWAYS cast to uint64_t BEFORE shifting - shifting  │
│ a 32-bit value by ≥32 bits is undefined behavior.   │
└─────────────────────────────────────────────────────┘

### Tradeoff Comparison: Bit-Field Packing vs Structs vs Separate Fields

```
┌─────────────────────┬──────────┬────────────┬─────────┬────────────┐
│ Approach            │ Atomic   │ Endianness │ Memory  │ Best for   │
├─────────────────────┼──────────┼────────────┼─────────┼────────────┤
│ Manual packing      │ ✓ Yes    │ ✓ Same     │ Compact │ IPC, MMIO, │
│ uint64_t + shifts   │ (8B aligned│ on all   │ exactly │ network,   │
│ (this Q&A)          │ store)   │ targets    │ 8 bytes │ this Q&A   │
├─────────────────────┼──────────┼────────────┼─────────┼────────────┤
│ C bit-field struct  │ ✗ No     │ ✗ MSB/LSB  │ Compact │ Single-CPU │
│ struct{uint:32;...} │ (compiler│ ordering   │ but     │ in-process │
│                     │ may R-M-W│ implement- │ padding │ flags only │
│                     │ )        │ defined    │ may add │            │
├─────────────────────┼──────────┼────────────┼─────────┼────────────┤
│ Plain struct        │ ✗ Per-   │ ✓ Per-     │ 8 bytes │ Same-arch  │
│ {u32, u16, u8, u8}  │ field    │ field      │ (with   │ in-proc    │
│                     │ writes   │ portable   │ padding)│ no IPC     │
├─────────────────────┼──────────┼────────────┼─────────┼────────────┤
│ Separate vars       │ ✗ N      │ ✓          │ ≥ 8 B   │ Local      │
│ uint32_t len; ...   │ writes   │            │ scattered│ logic only│
├─────────────────────┼──────────┼────────────┼─────────┼────────────┤
│ Protocol Buffers    │ ✗        │ ✓          │ Variable│ Cross-lang │
│ / FlatBuffers       │ varint   │            │ overhead│ RPC        │
└─────────────────────┴──────────┴────────────┴─────────┴────────────┘

When to pick which:
  Cross-CPU / cross-DSP shared mem  → uint64_t pack (this Q&A)
  Hardware register access          → uint64_t pack (atomic + endian)
  Fast in-process flags             → C bit-field (terse, compiler does it)
  General data exchange (HTTP/RPC)  → ProtoBuf/FlatBuf (extensible)
  Local short-lived state           → separate variables (clarity wins)
```

### Example 1: pack + unpack round-trip

```
Input: len=0x1234, flags=0xABCD, num_bufs=3, seq_no=7

Pack steps:
  (1) len part:
      0x00001234 & 0xFFFFFFFF = 0x00001234
      << 0                   = 0x0000000000001234

  (2) flags part:
      0xABCD & 0xFFFF        = 0x0000ABCD
      << 32                  = 0x0000ABCD00000000

  (3) num_bufs part:
      0x03 & 0xFF            = 0x03
      << 48                  = 0x0003000000000000

  (4) seq_no part:
      0x07 & 0xFF            = 0x07
      << 56                  = 0x0700000000000000

  OR all four:
    0x0000000000001234
  | 0x0000ABCD00000000
  | 0x0003000000000000
  | 0x0700000000000000
  ----------------------
  = 0x0703ABCD00001234

Byte layout (offset 0 = lowest address, little-endian):
  [0]=0x34 [1]=0x12 [2]=0x00 [3]=0x00  <- length
  [4]=0xCD [5]=0xAB                     <- flags
  [6]=0x03                              <- num_bufs
  [7]=0x07                              <- seq_no

Unpack from 0x0703ABCD00001234:
  length   = (0x0703ABCD00001234 >> 0)  & 0xFFFFFFFF = 0x00001234 ✓
  flags    = (0x0703ABCD00001234 >> 32) & 0xFFFF     = 0xABCD     ✓
  num_bufs = (0x0703ABCD00001234 >> 48) & 0xFF       = 0x03       ✓
  seq_no   = (0x0703ABCD00001234 >> 56) & 0xFF       = 0x07       ✓
```

### Example 2: update_flags

```
Starting header: 0x0703ABCD00001234
New flags: 0x0001

Step 1 - build clear_mask:
  FLAGS_MASK << FLAGS_SHIFT = 0xFFFF << 32 = 0x0000FFFF00000000

Step 2 - ~clear_mask:
  ~0x0000FFFF00000000 = 0xFFFF0000FFFFFFFF

Step 3 - header & ~clear_mask:
  0x0703ABCD00001234
& 0xFFFF0000FFFFFFFF
= 0x0703000000001234   <- flags bits zeroed, all else intact

Step 4 - new flags positioned:
  (0x0001 & 0xFFFF) << 32 = 0x0000000100000000

Step 5 - OR in:
  0x0703000000001234
| 0x0000000100000000
= 0x0703000100001234

Verify unpack:
  flags = (0x0703000100001234 >> 32) & 0xFFFF = 0x0001 ✓
  length, num_bufs, seq_no unchanged ✓
```

### Example 3: edge case — all-ones fields

```
Input: len=0xFFFFFFFF, flags=0xFFFF, num_bufs=0xFF, seq_no=0xFF
Expected: 0xFFFFFFFFFFFFFFFF

Pack:
  0xFFFFFFFF << 0  = 0x00000000FFFFFFFF
  0xFFFF     << 32 = 0x0000FFFF00000000
  0xFF       << 48 = 0x00FF000000000000
  0xFF       << 56 = 0xFF00000000000000

  OR: 0xFFFFFFFFFFFFFFFF ✓

Now update just seq_no to 0 (using same pattern as update_flags):
  clear_mask = 0xFF00000000000000
  ~mask      = 0x00FFFFFFFFFFFFFF
  header & ~mask = 0x00FFFFFFFFFFFF  (seq_no zeroed)
  result = 0x00FFFFFFFFFFFFFF ✓
```

---

## 7. Complexity Analysis

| Operation    | Time | Space | Notes                                    |
|--------------|------|-------|------------------------------------------|
| pack()       | O(1) | O(1)  | Fixed number of shifts, ANDs, ORs        |
| unpack()     | O(1) | O(1)  | Fixed number of shifts and ANDs          |
| update_flags | O(1) | O(1)  | Three operations: ~mask, AND, OR         |

All operations compile to at most 3-4 machine instructions per field on any modern ISA. No branches, no memory allocations.

**Cache behavior:** The header is a single 64-bit aligned word. One cache line fetch is sufficient. Compare this to a struct spread across multiple fields where the compiler might add padding and the total size could exceed 8 bytes.

---

## 8. Follow-up / Optimization

### Why not use C bitfields?

```c
/* Tempting, but avoid this for IPC */
struct header_bf {
    uint64_t length   : 32;
    uint64_t flags    : 16;
    uint64_t num_bufs : 8;
    uint64_t seq_no   : 8;
};
```

Problems with C bitfields in IPC:

1. **Bit ordering is implementation-defined.** The C standard does not specify whether bitfields are allocated from MSB or LSB first. GCC and Clang differ on some targets.
2. **No atomic access guarantee.** Writing `hdr.flags = x` may compile to a read-modify-write sequence (load, modify, store). Another processor can observe an intermediate state.
3. **Padding and alignment are unspecified.** The compiler may insert padding between fields.
4. **No portable `memcpy` or cast to integer.** Casting `&hdr` to `uint64_t *` is undefined behavior in C99/C11.

The single-integer approach gives you:
- **Atomic read/write** — one 8-byte naturally-aligned store is atomic on ARM, x86, and QDSP6.
- **Cross-architecture portability** — the integer value is the same regardless of processor endianness (the bit field positions are defined in the integer domain, not the memory domain).
- **Cache-line efficiency** — fits entirely in one cache line slot.
- **Lock-free operation** — with `_Atomic uint64_t` in C11 or `std::atomic<uint64_t>` in C++, the entire header can be updated without a mutex.

### Atomic update of a single field

If the header lives in shared memory and concurrent updates are possible, use compare-and-swap to update flags atomically:

```c
#include <stdatomic.h>

void atomic_update_flags(_Atomic uint64_t *header, uint16_t new_flags)
{
    uint64_t old_val, new_val;
    do {
        old_val = atomic_load(header);
        new_val = update_flags(old_val, new_flags);
    } while (!atomic_compare_exchange_weak(header, &old_val, new_val));
}
```

### Signed vs. unsigned shifts

Always use unsigned types for bit manipulation. Right-shifting a signed integer performs an arithmetic shift (fills with the sign bit) on most compilers, which produces incorrect masks. Explicit `ULL` suffixes or casts to `uint64_t` prevent this.

---

## 9. Connection to Production Code

**File:** `platform/fastrpc_dspqueue/inc/dspqueue_shared.h`

The production pack macro is:

```c
#define PHDR_PACK(len, flags, num_bufs, seq_no) \
    (((uint64_t)(len)      & 0xFFFFFFFFULL) << 0)  | \
    (((uint64_t)(flags)    & 0xFFFFULL)     << 32)  | \
    (((uint64_t)(num_bufs) & 0xFFULL)       << 48)  | \
    (((uint64_t)(seq_no)   & 0xFFULL)       << 56)
```

This is a macro (not a function) so the compiler can constant-fold it when all four arguments are compile-time constants — the header value appears as a literal in the assembly output, with zero runtime cost.

The unpack macros follow the same pattern:

```c
#define PHDR_LENGTH(h)   ((uint32_t)((h) & 0xFFFFFFFFULL))
#define PHDR_FLAGS(h)    ((uint16_t)(((h) >> 32) & 0xFFFFULL))
#define PHDR_NUMBUFS(h)  ((uint8_t)(((h) >> 48) & 0xFFULL))
#define PHDR_SEQNO(h)    ((uint8_t)(((h) >> 56) & 0xFFULL))
```

This header is shared between the Linux kernel driver (CPU side) and the QDSP6 firmware (DSP side). Because both sides agree on a single `uint64_t` integer layout rather than a struct, the code compiles correctly with both GCC (ARM/x86) and the Hexagon clang toolchain without any `#pragma pack` or endianness-swap logic.
