# Q18: CPU-DSP Ring Buffer with No-Wrap Packet Constraint

**Difficulty:** Hard
**Topic:** Concurrent ring buffers, inter-processor communication, lock-free design
**Source:** `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` + `platform/fastrpc_dspqueue/src/dspqueue_dsp.c`

---

## 1. Problem Statement

A ring buffer is used as the data channel between a CPU and a Hexagon DSP. Messages (packets) are written by one side and read by the other. Because the DSP has strict alignment requirements and the read logic must be simple and fast, there is one critical constraint: **a packet must never straddle the end of the buffer**. It must be written either entirely before the end, or entirely at the start (wrapped to offset 0).

When a packet does not fit before the end, a special "skip" marker is written at the current position and the packet is written at offset 0 instead. The reader, upon seeing a skip marker, jumps to offset 0 and reads from there.

**Shared data structures:**

```c
struct queue_state {
    uint32_t position;      // current byte offset in the ring buffer
    uint32_t packet_count;  // number of packets available
};

struct queue {
    uint8_t  *buffer;          // pointer to shared ring buffer memory
    uint32_t  length;          // total buffer size in bytes (must be power of 2)
    struct queue_state write;  // writer's state
    struct queue_state read;   // reader's state
};
```

The 64-bit packet header format is:

```
| seq_no | num_bufs |  flags  |      length      |
| 8 bits |  8 bits  | 16 bits |     32 bits      |
  63:56    55:48      47:32         31:0
```

A "skip" header is a header whose `flags` field has the SKIP bit set (e.g., `flags = FLAG_SKIP = 0x0001`).

**Tasks:**

- **A)** `write_packet(queue, data, len, seq_no) -> int`
- **B)** `read_packet(queue, buf, max_len) -> int` (returns actual length read)

**Constraints:**

- All packet sizes are aligned up to 8 bytes: `packet_size = ALIGN_UP(len + 8, 8)`.
- The buffer length is a fixed power of 2.
- Writer and reader run on different processors; no locks are used — synchronization is via `packet_count` and memory barriers.
- A skip header is 8 bytes and contains no payload.
- Sequence numbers wrap around modulo 256.
- Return -1 on error (buffer full, buffer empty).

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
              CPU-DSP RING BUFFER (no-wrap packet constraint)
              ------------------------------------------------

   ┌────────────────────────┐      ┌────────────────────────┐
   │   PRODUCER (CPU)       │      │   CONSUMER (DSP)       │
   │                        │      │                        │
   │  write_packet(data)    │      │  read_packet(buf)      │
   └───────────┬────────────┘      └────────────┬───────────┘
               │                                │
               ▼                                ▼
   ┌────────────────────────────────────────────────────────┐
   │           SHARED MEMORY (one cache line each)          │
   │                                                        │
   │  ┌──────────────────────┐  ┌──────────────────────┐    │
   │  │ writer state (W)     │  │ reader state (R)     │    │
   │  │  position, count     │  │  position, count     │    │
   │  └──────────────────────┘  └──────────────────────┘    │
   │           ▲                          ▲                 │
   │           │ separate cache lines!    │                 │
   │           │ (no false-sharing)       │                 │
   │  ┌────────┴──────────────────────────┴───────────────┐ │
   │  │  ring buffer bytes [0 .. length-1]               │ │
   │  │  packets (header+payload+pad), or SKIP markers   │ │
   │  └──────────────────────────────────────────────────┘ │
   └────────────────────────────────────────────────────────┘
                ▲                                ▲
                │  memory-barrier publish        │  poll count
                │  count++ AFTER data write      │  read AFTER count++
                ▼                                ▼
                       (lock-free via release/acquire)
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Banning packet straddle costs at most one SKIP      │
│ header per wrap, but lets the reader trust that     │
│ every header is contiguous — no split DMA, no       │
│ partial-header reassembly.                          │
└─────────────────────────────────────────────────────┘

### What is a ring buffer?

A ring buffer (circular buffer) is a fixed-size array used as a FIFO queue. A write pointer advances as data is written; a read pointer advances as data is consumed. When either pointer reaches the end of the array, it wraps to 0. Because the array is used as if it were circular (the end connects back to the start), it is called a "ring."

```
Linear memory:  [ a | b | c | d | e | f | g | h ]
                  0   1   2   3   4   5   6   7
Logical circle:
       h - a
      /       \
     g         b
     |         |
     f         c
      \       /
       e - d

Write pointer moves clockwise. Read pointer chases behind it.
```

### Why the no-wrap constraint?

Standard ring buffers allow a logical message to be split: the first 3 bytes at the end and the remaining 5 bytes at the beginning. This works for byte streams but is awkward for variable-length packets because the reader would need to handle a split header:

- Partial header reads require temporary reassembly buffers.
- On a DSP with simple DMA engines, split transfers require two DMA commands.
- Atomic check of the header (for the 64-bit word) is impossible when split.

The no-wrap constraint eliminates all of this at the cost of at most `(N-1)` bytes of waste per wrap-around (the "skip" gap at the end).

### Lock-free synchronization

The writer increments `write.packet_count` only after fully writing the data. The reader observes a non-zero count, reads the data, then increments `read.packet_count`. Because the writer never overwrites unread data (it checks available space), and the reader never reads data the writer has not finished writing, no mutex is required. A memory barrier before the count increment ensures the data bytes are visible before the count update.

### False sharing and cache lines

A cache line is typically 64 bytes. If the writer's `write` state and the reader's `read` state are on the same cache line, every write by either side invalidates the other processor's cache copy. This causes the processors to continuously "fight" over the cache line, serializing what should be parallel operations. Placing them on separate cache lines (separated by at least 64 bytes) avoids this.

---

## 3. Visual Walkthrough

### 3.1 Initial state: empty 32-byte queue

```
Buffer length = 32 bytes
write.position = 0,  write.packet_count = 0
read.position  = 0,  read.packet_count  = 0

Memory:
Offset:  0        8        16       24       32
         +--------+--------+--------+--------+
         |        |        |        |        |
         +--------+--------+--------+--------+
          (empty)
```

### 3.2 Write packet 1: payload=4 bytes ("ABCD"), seq_no=1

```
payload_len   = 4
packet_size   = ALIGN_UP(4 + 8, 8) = ALIGN_UP(12, 8) = 16

Fit check: write.position(0) + 16 = 16 <= queue_length(32) -> FITS

Header = PHDR_PACK(4, flags=0, num_bufs=0, seq_no=1)
       = 0x0100000000000004   (seq_no=1 in bits 63:56, length=4 in bits 31:0)

Write at offset 0:
  [0..7]   = header (8 bytes)
  [8..11]  = "ABCD" (4 bytes)
  [12..15] = 0x00 0x00 0x00 0x00 (4 bytes padding to reach 16-byte size)

write.position = 0 + 16 = 16
write.packet_count = 1

Memory:
Offset:  0        8        16       24       32
         +--------+--------+--------+--------+
         |  HDR1  | ABCD.. |        |        |
         +--------+--------+--------+--------+
          ^                ^
          write was here    write.position now here
```

### 3.3 Write packet 2: payload=0 bytes (control message), seq_no=2

```
payload_len   = 0
packet_size   = ALIGN_UP(0 + 8, 8) = 8

Fit check: 16 + 8 = 24 <= 32 -> FITS

Header = PHDR_PACK(0, 0, 0, seq_no=2) = 0x0200000000000000

Write at offset 16:
  [16..23] = header (8 bytes, no payload)

write.position = 16 + 8 = 24
write.packet_count = 2

Memory:
Offset:  0        8        16       24       32
         +--------+--------+--------+--------+
         |  HDR1  | ABCD.. |  HDR2  |        |
         +--------+--------+--------+--------+
                             ^        ^
                             HDR2     write.position
```

### 3.4 Write packet 3: payload=2 bytes ("XY"), seq_no=3

```
payload_len   = 2
packet_size   = ALIGN_UP(2 + 8, 8) = ALIGN_UP(10, 8) = 16

Fit check: 24 + 16 = 40 > 32 -> DOES NOT FIT

Remaining space: 32 - 24 = 8 bytes
We need 16 bytes, but only 8 are available before the end.

Action:
  (a) Write SKIP header at current position (offset 24):
      flags = FLAG_SKIP = 0x0001
      SKIP_HDR = PHDR_PACK(0, FLAG_SKIP, 0, 0) = 0x0000000100000000
      Write 8 bytes at offset 24.

  (b) Wrap write.position to 0.

  (c) Write the actual packet at offset 0:
      But wait -- offset 0 through 15 is occupied by HDR1 + ABCD!
      We must check if the reader has consumed those bytes.

Available space from start:
  read.position is still 0 (nothing has been read yet).
  Wrapping would OVERWRITE unread data -> buffer full, return -1.

Let's modify the scenario: assume the reader has consumed packet 1,
so read.position = 16:

  Available space = 32 - (write.position(24) - read.position(16)) = 32 - 8 = 24

  (a) Write SKIP at offset 24.
  (b) write.position = 0.
  (c) Fit check at position 0: 0 + 16 <= read.position(16) -> FITS (we won't
      catch up to the reader).

Write at offset 0:
  [0..7]  = HDR3 = PHDR_PACK(2, 0, 0, 3) = 0x0300000000000002
  [8..9]  = "XY"
  [10..15] = padding

write.position = 0 + 16 = 16
write.packet_count = 3 (total written; reader consumed 1, so 2 are available)

Memory:
Offset:  0        8        16       24       32
         +--------+--------+--------+--------+
         | HDR3   | XY.... |  HDR2  |  SKIP  |
         +--------+--------+--------+--------+
          ^                 ^        ^
          HDR3 at start     HDR2     SKIP marker
          (wrapped)

Read pointer is at 16 (ready to read HDR2 next).
After reading HDR2, read.position = 24.
Then reader sees SKIP at 24 -> jumps to 0.
Reads HDR3 at 0.
```

### 3.6 State-evolution: 5 packet writes with one SKIP-induced wrap

```
   Buffer length = 32 bytes.   [W] = write.position, [R] = read.position.
   Each packet aligned to 8.   Header (H#) = 8 bytes; payload + pad to size.

   t=0  empty:
        ┌────────────────────────────────────────────────────────┐
        │ . . . . . . . . . . . . . . . . . . . . . . . . . . .  │
        └────────────────────────────────────────────────────────┘
        offsets: 0       8       16      24      32
        [W]=0  [R]=0   counts W=0 R=0

   t=1  write P1 (payload 4B), size=16:
        ┌──────────────────┬───────────────┬──────────────────────┐
        │ H1 ABCD pad      │               │                      │
        └──────────────────┴───────────────┴──────────────────────┘
                          ▲
                          [W]=16  [R]=0   W=1 R=0   (1 packet pending)

   t=2  write P2 (payload 0B), size=8:
        ┌──────────────────┬───────┬───────────────────────────────┐
        │ H1 ABCD pad      │  H2   │                               │
        └──────────────────┴───────┴───────────────────────────────┘
                                  ▲
                                  [W]=24  [R]=0   W=2 R=0

   t=3  read P1: [R] advances by 16:
        ┌──────────────────┬───────┬───────────────────────────────┐
        │ H1 (consumed)    │  H2   │                               │
        └──────────────────┴───────┴───────────────────────────────┘
                          ▲       ▲
                          [R]=16  [W]=24    W=2 R=1

   t=4  write P3 (payload 5B), size=16:
        tail_space = 32-24 = 8 < 16  ✗ does not fit before end.
        Available at start: read.pos=16  ≥ 16  ✓ wrap permitted.
        Write SKIP@24, then payload at offset 0:
        ┌──────────────────┬───────┬─────────────┬─────────────────┐
        │ H3 HELLO pad     │  H2   │             │      SKIP       │
        └──────────────────┴───────┴─────────────┴─────────────────┘
        ▲                          ▲                              ▲
        new write started here     [R]=16  [W]=16 (after wrap)   end

           Logical order of pending packets: P2 (at 16), then SKIP→P3 (at 0).
           W=3, R=1.

   t=5  read P2: header at 16, length=0, [R] += 8 → 24:
                                  ▲
                                  [R]=24  [W]=16
        Reader's next read will hit SKIP at 24.

   t=6  read SKIP→P3: jump [R] to 0, decode H3, copy "HELLO":
        [R] += 16 → 16    [W]=16   ⇒ W=3 R=3 EMPTY again.

   ──────────────────────────────────────────────────────────────────
   Cache-line separation between read and write state (false-sharing):

      Cache line A (64 B, owned-modified by CPU):
        ┌───────────────────────────────────────────────┐
        │ write.position │ write.count │ pad ........ . │   ← CPU writes
        └───────────────────────────────────────────────┘
                    ▲                              (DSP reads occasionally)

      Cache line B (64 B, owned-modified by DSP):
        ┌───────────────────────────────────────────────┐
        │ read.position  │ read.count  │ pad ........ . │   ← DSP writes
        └───────────────────────────────────────────────┘
                    ▲                              (CPU reads occasionally)

      Without 64-B alignment between the two structs, CPU and DSP would
      ping-pong the same cache line on every update — slowdown of 5–10x.
```

### 3.5 Complete 4-packet scenario (fresh queue)

```
Queue: 32 bytes, all operations assuming reader keeps up.

---- WRITE PKT1: payload=4, seq=1, packet_size=16 ----
Space: 32-0=32 >= 16 -> fits at pos 0
[HDR1(8) | DATA(4) | PAD(4) |               |        ]
 pos 0                        pos 16

---- WRITE PKT2: payload=0, seq=2, packet_size=8 ----
Space: 32-16=16 >= 8 -> fits at pos 16
[HDR1(8) | DATA(4) | PAD(4) | HDR2(8) |        ]
                               pos 16    pos 24

---- READ PKT1 ----
Read 8-byte header at pos 16=16 -> wait, read starts at 0.
Read header at read.pos=0 -> HDR1, length=4.
Copy 4 bytes of payload.
Advance read.pos by ALIGN_UP(4+8,8) = 16.
read.pos = 16

---- WRITE PKT3: payload=2, seq=3, packet_size=16 ----
Space from write.pos(24) to end(32): 32-24=8 < 16 -> DOES NOT FIT
  Write SKIP at pos 24 (8 bytes).
  write.pos wraps to 0.
  Space from 0 to read.pos(16): 16 >= 16 -> fits at pos 0.
  Write HDR3+DATA at pos 0.
  write.pos = 0 + 16 = 16.

[HDR3(8) | XY+PAD  | HDR2(8) | SKIP(8) ]
 pos 0     pos 8     pos 16    pos 24
                     ^
                     read.pos = 16 (about to read HDR2)

---- READ PKT2 ----
Read header at read.pos=16 -> HDR2, length=0, flags=0 (not skip).
No payload to copy.
Advance read.pos by ALIGN_UP(0+8,8) = 8.
read.pos = 24.

---- READ: sees SKIP ----
Read header at read.pos=24 -> flags has FLAG_SKIP set.
Jump: read.pos = 0.
Read header at pos 0 -> HDR3, length=2.
Copy 2 bytes "XY".
Advance read.pos by ALIGN_UP(2+8,8) = 16.
read.pos = 16.

---- WRITE PKT4: payload=6, seq=4, packet_size=16 ----
write.pos=16, read.pos=16 -> zero bytes available -> FULL, return -1.

(Wait for reader to consume; then write.pos=16, read.pos=32=0 after wrap)
Actually: once read.pos advances past write.pos, space opens up.
```

---

## 4. Approach & Algorithm

### write_packet

```
1. Compute packet_size = ALIGN_UP(len + 8, 8).
2. Compute available_from_write_pos = queue_length - write.position.
3. if packet_size <= available_from_write_pos:
       Write header + data at write.position.
       write.position += packet_size.
   else if packet_size <= (read.position - 0) [i.e., fits at start]:
       Write SKIP header (8 bytes) at write.position.
       write.position = 0.
       Write header + data at 0.
       write.position = packet_size.
   else:
       return -1 (buffer full).
4. memory_barrier().
5. write.packet_count++.
```

### read_packet

```
1. if write.packet_count == read.packet_count: return -1 (empty).
2. Read 8-byte header at read.position.
3. if header has FLAG_SKIP set:
       read.position = 0.
       Read 8-byte header at read.position = 0.
4. Extract len from header.
5. if len > max_len: return -1 (output buffer too small).
6. Copy len bytes from read.position + 8 into buf.
7. read.position += ALIGN_UP(len + 8, 8).
8. memory_barrier().
9. read.packet_count++.
10. return len.
```

---

## 5. Annotated Solution

### C Solution

```c
#include <stdint.h>
#include <string.h>
#include <stddef.h>

#define FLAG_SKIP     0x0001U
#define ALIGN_UP(x,N) (((x) + (N) - 1) & ~((N) - 1))

/* Pack/unpack a 64-bit packet header */
#define PHDR_PACK(len, flags, num_bufs, seq_no)               \
    ( (((uint64_t)(len)      & 0xFFFFFFFFULL) <<  0)          \
    | (((uint64_t)(flags)    & 0xFFFFULL)     << 32)          \
    | (((uint64_t)(num_bufs) & 0xFFULL)       << 48)          \
    | (((uint64_t)(seq_no)   & 0xFFULL)       << 56) )

#define PHDR_LENGTH(h)  ((uint32_t)((h)        & 0xFFFFFFFFULL))
#define PHDR_FLAGS(h)   ((uint16_t)(((h) >> 32) & 0xFFFFULL))
#define PHDR_SEQNO(h)   ((uint8_t) (((h) >> 56) & 0xFFULL))

/* Memory barrier: ensure writes are visible before packet_count update */
#define MEMORY_BARRIER() __asm__ volatile("dmb ish" ::: "memory")

struct queue_state {
    uint32_t position;
    uint32_t packet_count;
};

struct queue {
    uint8_t           *buffer;
    uint32_t           length;
    struct queue_state write;  /* writer advances these */
    struct queue_state read;   /* reader advances these */
};

/* -------------------------------------------------------
 * write_packet()
 *
 * Tries to place a packet in the ring buffer.
 * If it doesn't fit before the end, writes a SKIP marker
 * and places the packet at offset 0 instead.
 * Returns 0 on success, -1 on buffer full.
 * ------------------------------------------------------- */
int write_packet(struct queue *q, const uint8_t *data,
                 uint32_t len, uint8_t seq_no)
{
    /* total bytes we need: 8 for header + len for payload, aligned up */
    uint32_t pkt_size = ALIGN_UP(len + 8, 8);

    /* bytes remaining between write position and end of buffer */
    uint32_t tail_space = q->length - q->write.position;

    uint32_t write_at;

    if (pkt_size <= tail_space) {
        /* common case: packet fits before end of buffer */
        write_at = q->write.position;
        q->write.position += pkt_size;

    } else {
        /* packet does NOT fit before the end */

        /* check if it fits at the beginning (between 0 and read.position) */
        if (pkt_size > q->read.position) {
            /* no room at the beginning either: buffer is full */
            return -1;
        }

        /* write a SKIP marker to signal "nothing useful here, go to start" */
        uint64_t skip_hdr = PHDR_PACK(0, FLAG_SKIP, 0, 0);
        memcpy(q->buffer + q->write.position, &skip_hdr, 8);

        /* reader will see SKIP and jump to 0 */
        write_at = 0;
        q->write.position = pkt_size;  /* packet will occupy [0, pkt_size) */
    }

    /* write the real packet header at write_at */
    uint64_t hdr = PHDR_PACK(len, 0, 0, seq_no);
    memcpy(q->buffer + write_at, &hdr, 8);

    /* write the payload immediately after the header */
    if (len > 0) {
        memcpy(q->buffer + write_at + 8, data, len);
    }

    /* memory barrier: all data writes must be visible before the count
       update, which is what the reader polls */
    MEMORY_BARRIER();

    /* increment packet count: this is the "publish" signal to the reader */
    q->write.packet_count++;

    return 0;
}

/* -------------------------------------------------------
 * read_packet()
 *
 * Reads the next available packet into buf (up to max_len bytes).
 * If a SKIP marker is encountered at read.position, jumps to 0.
 * Returns the payload length, or -1 if no packet is available.
 * ------------------------------------------------------- */
int read_packet(struct queue *q, uint8_t *buf, uint32_t max_len)
{
    /* check if there is anything to read */
    if (q->read.packet_count == q->write.packet_count) {
        return -1;  /* buffer empty */
    }

    /* read the header at the current read position */
    uint64_t hdr;
    memcpy(&hdr, q->buffer + q->read.position, 8);

    /* check for SKIP marker: writer left nothing useful here */
    if (PHDR_FLAGS(hdr) & FLAG_SKIP) {
        /* jump to the beginning of the buffer and re-read the header */
        q->read.position = 0;
        memcpy(&hdr, q->buffer, 8);
    }

    /* extract the payload length from the header */
    uint32_t len = PHDR_LENGTH(hdr);

    if (len > max_len) {
        /* caller's buffer is too small; this is a programming error */
        return -1;
    }

    /* copy the payload (immediately follows the 8-byte header) */
    if (len > 0) {
        memcpy(buf, q->buffer + q->read.position + 8, len);
    }

    /* advance read position over header + payload + padding */
    q->read.position += ALIGN_UP(len + 8, 8);

    /* memory barrier: data read must complete before we update the count */
    MEMORY_BARRIER();

    /* increment count to signal "this slot is now free" */
    q->read.packet_count++;

    return (int)len;
}
```

### Python Solution

```python
import ctypes
import struct
from dataclasses import dataclass, field

FLAG_SKIP = 0x0001


def align_up(x: int, n: int) -> int:
    """Round x up to the nearest multiple of n (n must be power of 2)."""
    return (x + n - 1) & ~(n - 1)


def phdr_pack(length: int, flags: int, num_bufs: int, seq_no: int) -> int:
    """Pack four fields into one 64-bit integer (see Q15)."""
    return (
        ((length   & 0xFFFFFFFF) <<  0) |
        ((flags    & 0xFFFF)     << 32) |
        ((num_bufs & 0xFF)       << 48) |
        ((seq_no   & 0xFF)       << 56)
    )


def phdr_unpack(hdr: int):
    """Return (length, flags, num_bufs, seq_no) from a packed header."""
    length   = (hdr >>  0) & 0xFFFFFFFF
    flags    = (hdr >> 32) & 0xFFFF
    num_bufs = (hdr >> 48) & 0xFF
    seq_no   = (hdr >> 56) & 0xFF
    return length, flags, num_bufs, seq_no


@dataclass
class QueueState:
    position:     int = 0
    packet_count: int = 0


class RingQueue:
    """
    CPU-DSP ring buffer with no-wrap packet constraint.

    Invariants:
      - write.position is always the next byte offset the writer will use.
      - read.position is always the next byte offset the reader will use.
      - write.packet_count - read.packet_count = number of unread packets.
    """
    def __init__(self, length: int):
        assert length > 0 and (length & (length - 1)) == 0, \
            "Queue length must be a power of 2"
        self.buffer = bytearray(length)
        self.length = length
        self.write  = QueueState()
        self.read   = QueueState()

    # ------------------------------------------------------------------
    # write_packet(data, seq_no) -> bool
    #
    # Returns True on success, False if the buffer is full.
    # ------------------------------------------------------------------
    def write_packet(self, data: bytes, seq_no: int) -> bool:
        length   = len(data)
        pkt_size = align_up(length + 8, 8)   # header (8) + payload + padding

        tail_space = self.length - self.write.position

        if pkt_size <= tail_space:
            # common case: fits before the end of the buffer
            write_at = self.write.position
            self.write.position += pkt_size

        else:
            # does not fit before end; check if it fits at the beginning
            if pkt_size > self.read.position:
                return False   # buffer full

            # write a SKIP marker at the current (tail) position
            skip_hdr = phdr_pack(0, FLAG_SKIP, 0, 0)
            skip_bytes = struct.pack('<Q', skip_hdr)
            self.buffer[self.write.position : self.write.position + 8] = skip_bytes

            # wrap around to the beginning
            write_at = 0
            self.write.position = pkt_size

        # write the real header
        hdr = phdr_pack(length, 0, 0, seq_no)
        hdr_bytes = struct.pack('<Q', hdr)
        self.buffer[write_at : write_at + 8] = hdr_bytes

        # write the payload
        if length > 0:
            self.buffer[write_at + 8 : write_at + 8 + length] = data

        # "memory barrier" in Python: the bytearray is already coherent,
        # but in real C this is where dmb/dsb goes before the count update.

        # publish: increment write count so reader can see the new packet
        self.write.packet_count += 1
        return True

    # ------------------------------------------------------------------
    # read_packet(max_len) -> bytes | None
    #
    # Returns the payload as bytes, or None if the buffer is empty.
    # ------------------------------------------------------------------
    def read_packet(self, max_len: int = 65536) -> bytes | None:
        # check if anything is available
        if self.read.packet_count == self.write.packet_count:
            return None   # empty

        # read 8-byte header at current read position
        raw = bytes(self.buffer[self.read.position : self.read.position + 8])
        hdr, = struct.unpack('<Q', raw)
        length, flags, _, seq_no = phdr_unpack(hdr)

        # handle SKIP marker: jump to the beginning and re-read
        if flags & FLAG_SKIP:
            self.read.position = 0
            raw = bytes(self.buffer[0:8])
            hdr, = struct.unpack('<Q', raw)
            length, flags, _, seq_no = phdr_unpack(hdr)

        if length > max_len:
            return None   # caller's buffer too small

        # extract payload
        payload_start = self.read.position + 8
        payload = bytes(self.buffer[payload_start : payload_start + length])

        # advance read position over header + payload + padding
        self.read.position += align_up(length + 8, 8)

        # publish: increment read count to free up the space
        self.read.packet_count += 1
        return payload
```

---

## 6. Dry Run

### Example 1: sequential writes and reads, no wrap

```
Queue: 32 bytes
Initial: write.pos=0, read.pos=0, write.count=0, read.count=0

--- write_packet(data="ABCD"(4 bytes), seq=1) ---
  pkt_size = align_up(4+8, 8) = 16
  tail_space = 32 - 0 = 32 >= 16 -> fits
  write_at = 0, write.pos = 16
  buffer[0..7]   = PHDR_PACK(4, 0, 0, 1) = 0x0100000000000004
  buffer[8..11]  = b"ABCD"
  buffer[12..15] = 0x00 (padding)
  write.count = 1

  [HDR1............][ABCD....][................]
   0                8         16               32

--- write_packet(data=""(0 bytes), seq=2) ---
  pkt_size = align_up(0+8, 8) = 8
  tail_space = 32 - 16 = 16 >= 8 -> fits
  write_at = 16, write.pos = 24
  buffer[16..23] = PHDR_PACK(0, 0, 0, 2) = 0x0200000000000000
  write.count = 2

  [HDR1............][ABCD....][HDR2............][........]
   0                8         16               24        32

--- read_packet() ---
  read.count(0) != write.count(2) -> has data
  hdr = buffer[0..7] = 0x0100000000000004
  flags = 0 -> not a skip
  length = 4
  payload = buffer[8..11] = b"ABCD"
  read.pos = 0 + align_up(4+8, 8) = 16
  read.count = 1
  returns b"ABCD"

--- read_packet() ---
  read.count(1) != write.count(2) -> has data
  hdr = buffer[16..23] = 0x0200000000000000
  length = 0
  payload = b""
  read.pos = 16 + 8 = 24
  read.count = 2
  returns b""

--- read_packet() ---
  read.count(2) == write.count(2) -> empty
  returns None
```

### Example 2: wrap-around with SKIP marker

```
Queue: 32 bytes
State after Example 1: write.pos=24, read.pos=24, counts=2

--- write_packet(data="HELLO"(5 bytes), seq=3) ---
  pkt_size = align_up(5+8, 8) = align_up(13, 8) = 16
  tail_space = 32 - 24 = 8 < 16 -> does NOT fit

  check start: pkt_size(16) > read.pos(24)? No, 16 <= 24 -> fits at start

  Write SKIP at pos 24:
    buffer[24..31] = PHDR_PACK(0, FLAG_SKIP=1, 0, 0) = 0x0000000100000000

  write_at = 0, write.pos = 16
  Write HDR3 at pos 0: PHDR_PACK(5, 0, 0, 3) = 0x0300000000000005
  Write "HELLO" at pos 8:
    buffer[8..12] = b"HELLO"
  write.count = 3

  Memory layout:
  [HDR3............][HELLO...][HDR2............][SKIP............]
   0                8         16               24               32
   ^new write here                              ^SKIP marker

--- read_packet() ---
  read.count(2) != write.count(3) -> has data
  hdr = buffer[24..31] = 0x0000000100000000
  flags = FLAG_SKIP -> jump to 0!

  read.pos = 0
  Re-read: hdr = buffer[0..7] = 0x0300000000000005
  length = 5
  payload = buffer[8..12] = b"HELLO"
  read.pos = 0 + 16 = 16
  read.count = 3
  returns b"HELLO"

  Final state: write.pos=16, read.pos=16, counts=3
```

### 3.7 Producer/Consumer timeline at the wrap event

```
   wall time  ────────────────────────────────────────────────────────▶

   PRODUCER  : write hdr → write data → MB → count++ │   write hdr ...
              ┌──────P1──────┐  ┌──P2──┐  ┌──── wrap+SKIP+P3 ────┐
              │              │  │      │  │                      │
              ▼              ▼  ▼      ▼  ▼                      ▼
   buffer:   [data...........][.....][SKIP@24][data@0..15........]

                                                  ▲ memory barrier (dmb st)
                                                  │ before count++
                                                  ▼
   counts:    W=1            W=2     W=3 (after publishing P3)

   CONSUMER:                  count? count?  count?
              wait...   read P1   wait...   read P2  read SKIP  read P3
                       │        │           │       │ jumps to 0│
                       │        │           │       └─ R=24     │
                       │        │           │                   │
                       ▼        ▼           ▼                   ▼
   counts:            R=0      R=1         R=2                 R=3

           ─[ sees write.count > read.count ]─▶  reads payload, R++
           ─[ on SKIP flag                  ]─▶  R := 0, re-decode header

   Memory barrier placement:
       producer:  [data writes] ──dmb st──▶ [count++ store]
       consumer:  [count load]  ──dmb ld──▶ [data reads]

   Any other ordering risks the consumer seeing count++ before
   the data writes land, or stale data after a wrap.
```

### Step-by-step trace table: writer state across the 5-packet scenario

```
  ┌────┬──────────┬──────┬──────┬──────┬──────┬─────────────────────┐
  │ op │ action   │ pkt  │ size │ W.pos│ R.pos│ note                │
  ├────┼──────────┼──────┼──────┼──────┼──────┼─────────────────────┤
  │ 1  │ write    │ P1   │  16  │   0→16│  0  │ tail_space=32 OK    │
  │ 2  │ write    │ P2   │   8  │  16→24│  0  │ tail_space=16 OK    │
  │ 3  │ read     │ P1   │  16  │  24  │ 0→16 │ R advances          │
  │ 4a │ SKIP@W   │  -   │   8  │  24  │ 16   │ tail_space=8<16     │
  │ 4b │ wrap     │  -   │   -  │ 24→0 │ 16   │ start at 0          │
  │ 4c │ write    │ P3   │  16  │  0→16│ 16   │ start_space=16 OK   │
  │ 5  │ read     │ P2   │   8  │  16  │16→24 │ no SKIP yet         │
  │ 6a │ see SKIP │  -   │   -  │  16  │ 24   │ FLAG_SKIP set       │
  │ 6b │ R := 0   │  -   │   -  │  16  │24→0  │ jump                │
  │ 6c │ read     │ P3   │  16  │  16  │ 0→16 │ done                │
  └────┴──────────┴──────┴──────┴──────┴──────┴─────────────────────┘
                                  ▶ EMPTY (W.count=R.count=3)
```

### Mini-Example: tiny packet sequence with no wrap

```
  Queue: 16 bytes (pow-of-2). All ops aligned to 8.

  Initial:   [..............]    W=0 R=0
                                 W.cnt=0 R.cnt=0

  write("X", seq=1)  size=8:
             [H1 X.. ........]   W=8 R=0   (after MB, W.cnt=1)
                  ▲

  write("Y", seq=2)  size=8:
             [H1 X.. H2 Y..  ]   W=16 R=0  (after MB, W.cnt=2)
                       ▲

  read() → "X"            R=8                  (R.cnt=1)
  read() → "Y"            R=16                 (R.cnt=2)
                                  EMPTY but W=R=16 (no wrap needed yet)

  write("Z", seq=3) size=8:
        tail_space=0, start_space=R=16 ≥ 8  ✓
        SKIP@16? No: tail_space==0 still triggers wrap path; the
        producer writes SKIP at offset 16 (which is == buffer end,
        so it actually wraps W to 0 without storing SKIP if its
        contract says "tail_space == 0 → just wrap"). Production
        code uses the cleaner "always emit SKIP unless exactly
        at the boundary" rule.
             [H3 Z.. ........]   W=8 R=16→0 (consumer hits SKIP→0)
```

### Edge Case: packet larger than free wrap space

```
  Queue length = 32, payload = 30 bytes (size = align_up(30+8,8) = 40).

  STATE A: even an empty queue can't hold this packet.
      pkt_size(40) > queue_length(32)  →  permanent ENOMEM.
      Validate at write_packet entry; production code rejects with
      DSPQUEUE_PACKET_TOO_BIG before touching the ring.

  STATE B: pkt_size <= queue_length, but doesn't fit before end AND
           start space < pkt_size.
      W.pos=24, R.pos=8, pkt_size=24.
      tail_space = 32-24 = 8         ✗ (need 24)
      start_space = R.pos = 8        ✗ (need 24)
      Action: return -1 (queue full); caller must wait for R to advance.

  STATE C: classic "doesn't fit at end, fits at start":
      W.pos=24, R.pos=24, pkt_size=16.
      tail_space=8, start_space=24    ✓
      Emit SKIP@24, wrap W→0, place packet [0..16).

  ┌──────────────────────────────────────────────────┐
  │ Diagnostic decision tree:                        │
  │                                                  │
  │   pkt_size <= tail_space?                        │
  │     yes ──▶ write at W                           │
  │     no  ──▶ pkt_size <= R.pos?                   │
  │              yes ──▶ SKIP@W, wrap, write at 0    │
  │              no  ──▶ FULL (-1)                   │
  └──────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Lock-free SPSC queues are publish/subscribe in      │
│ disguise: the data is the message, the count is the │
│ "ready" flag, and the memory barrier is the seal.   │
└─────────────────────────────────────────────────────┘

### Comparison/Tradeoff Table — variable-length-packet ring designs

```
  ┌────────────────────┬────────┬────────┬────────────┬────────────────┐
  │ Strategy           │ waste  │ reader │ producer   │ used by        │
  │                    │ /wrap  │ logic  │ logic      │                │
  ├────────────────────┼────────┼────────┼────────────┼────────────────┤
  │ No-wrap + SKIP     │ ≤N-1 B │ simple │ medium     │ fastrpc_dspq.  │
  │ Allow straddle     │  0     │ COMPLX │ simple     │ kernel kfifo   │
  │  (split packets)   │        │ (state)│            │ (byte streams) │
  │ Page-aligned       │ pkt%P  │ simple │ pad each   │ DPDK rings,    │
  │  segments          │ bytes  │        │ packet     │ shared XDP     │
  │ Two physical bufs  │   0    │ simple │ swap on    │ classic ping-  │
  │  (ping-pong)       │        │        │ full       │  pong          │
  │ Variable-len +     │   0    │ medium │ split data │ Linux netlink  │
  │  iovec/scatter     │        │        │ + len pre. │                │
  └────────────────────┴────────┴────────┴────────────┴────────────────┘

  No-wrap + SKIP wins when:
    - Reader runs on a DSP/microcontroller with simple DMA (no scatter).
    - Header validation must be atomic (single 64-bit read).
    - Average packet ≪ buffer size (low SKIP overhead amortized).
```

### Example 3: buffer full detection

```
Queue: 32 bytes
State: write.pos=24, read.pos=8  (reader is behind by 16 bytes)

--- write_packet(data="X"*12 (12 bytes), seq=5) ---
  pkt_size = align_up(12+8, 8) = align_up(20, 8) = 24
  tail_space = 32 - 24 = 8 < 24 -> does not fit before end

  check start: pkt_size(24) > read.pos(8)? Yes, 24 > 8 -> NO ROOM AT START
  return False (full)

  (Reader must consume at least 16 more bytes before writer can proceed)
```

---

## 7. Complexity Analysis

| Operation        | Time | Space | Notes                                      |
|------------------|------|-------|--------------------------------------------|
| write_packet     | O(n) | O(1)  | n = payload length (memcpy dominates)      |
| read_packet      | O(n) | O(1)  | n = payload length (memcpy dominates)      |
| skip marker path | O(1) | O(1)  | Extra 8-byte write + position reset        |

**Space efficiency:** In the worst case, a packet that barely does not fit (e.g., needs 16 bytes but only 15 remain) wastes 15 bytes as a skip gap plus 8 bytes for the skip header = 23 bytes wasted. As a fraction of a 32-byte buffer that is over 70% waste for tiny packets. For larger buffers (typical production value: 64 KB or more), the skip overhead is negligible.

**Throughput:** The ring buffer is designed for the DSP queue use case where:
- Packets are 8–4096 bytes.
- The queue is 64 KB or larger.
- Wrap-arounds occur at most every `queue_length / average_packet_size` packets.

At 4 KB average packet size in a 64 KB queue, wraps occur every 16 packets — the skip overhead is 0.5 header per 16 packets = 3%, easily acceptable.

---

## 8. Follow-up / Optimization

### Why separate read and write states on different cache lines?

```
WITHOUT padding (false sharing):

CPU (writer) cache line:
  [write.position | write.count | read.position | read.count]
     ^^^                             ^^^
     writer modifies these           reader modifies these
     Same cache line = cache protocol fights!

Every time the writer updates write.position, the cache line is marked
"Modified" in the writer's L1 cache. The reader's cache copy is invalidated.
The reader must fetch the line from the writer's cache (or from memory)
just to update read.packet_count. And vice versa.

On a 2-processor system this causes the cache line to "bounce" between
the two processors' L1 caches at the speed of the cache coherence protocol
(~100 ns on ARM big.LITTLE, ~200-400 cycles). This can easily dominate
for small, frequent packets.

WITH 64-byte cache line padding (no false sharing):

CPU writes to:   [write.position | write.count | ... 56 bytes padding ...]
DSP reads from:  [read.position  | read.count  | ... 56 bytes padding ...]

These occupy different cache lines. The CPU can update write.position
without affecting the DSP's cache entry, and vice versa.
Throughput improvement: up to 10x for small frequent messages.
```

```c
/* Production layout (conceptual): */
struct dspqueue_writer_state {
    uint32_t write_position;
    uint32_t write_count;
    uint8_t  _pad[64 - 8];        /* pad to one cache line */
} __attribute__((aligned(64)));

struct dspqueue_reader_state {
    uint32_t read_position;
    uint32_t read_count;
    uint8_t  _pad[64 - 8];        /* separate cache line */
} __attribute__((aligned(64)));
```

### Memory barriers and memory ordering

The write path must use a store-store barrier:

```
write data bytes   (must be globally visible BEFORE count update)
--[dmb st]--       ARM store-store barrier
write count++      (reader sees this and then reads the data)
```

Without the barrier, the CPU's store buffer might reorder the count update before the data writes, causing the reader to see an incremented count but stale (or zero) data bytes.

On Hexagon (QDSP6), the equivalent is `barrier()` or using the L2 line-locking protocol for the shared memory region.

### Batch reads and writes

For high-throughput paths, the production code processes multiple packets per interrupt/poll cycle using a loop that checks `write.packet_count - read.packet_count > 0` rather than checking per-packet. This amortizes the memory barrier overhead across multiple packets.

### Power-of-2 buffer size

When the queue length is a power of 2, position wrap-around (which normally requires modulo division) reduces to a bitwise AND:

```c
/* General case */
new_pos = (pos + size) % queue_length;   /* requires division */

/* Power-of-2 optimization */
new_pos = (pos + size) & (queue_length - 1);  /* single AND instruction */
```

However, the no-wrap constraint means positions never actually wrap via modulo — they are reset explicitly to 0 when a skip marker is written. The power-of-2 size still benefits the capacity calculation and alignment checks.

---

## 9. Connection to Production Code

**Files:**
- `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` — `PHDR_PACK`, `ALIGN_UP_TO_8`, queue state struct definitions
- `platform/fastrpc_dspqueue/src/dspqueue_dsp.c` — DSP-side read path implementing the skip-marker logic

The production DSP-side read loop (simplified):

```c
/* from dspqueue_dsp.c */
while (dspqueue_dsp_packets_available(queue)) {
    uint64_t hdr;
    dspqueue_read_u64(queue, queue->read_offset, &hdr);

    if (PHDR_FLAGS(hdr) & DSPQUEUE_PACKET_FLAG_WRAPSKIP) {
        /* Skip marker: jump to beginning */
        queue->read_offset = 0;
        dspqueue_read_u64(queue, 0, &hdr);
    }

    uint32_t len = PHDR_LENGTH(hdr);
    /* ... process packet of length len ... */
    queue->read_offset += ALIGN_UP_TO_8(len + sizeof(uint64_t));
}
```

The writer (CPU-side, Linux kernel driver) implements the symmetric logic: it checks remaining space, writes a `DSPQUEUE_PACKET_FLAG_WRAPSKIP` header if needed, then writes the actual packet at offset 0.

The queue header structure in `dspqueue_shared.h` places the CPU-side and DSP-side state in different 64-byte-aligned slots of the shared memory page, exactly as described in the false-sharing section above. This design allows the DSP and CPU to operate at full speed without cache-line bouncing, which is critical for the real-time audio and sensor processing workloads this queue supports.
