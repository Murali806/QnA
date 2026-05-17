# Q36: DMA Ping-Pong Double-Buffering for Audio PCM Capture

**Difficulty:** Hard
**Topic:** DMA double-buffering, audio PCM, cache coherency
**Source:** Linux `sound/core/pcm_lib.c` — `snd_pcm_period_elapsed()`; ADSP `avs/` audio DMA driver

---

## 1. Problem Statement

You are implementing a DMA-based audio capture driver for a 48 kHz, 16-bit stereo PCM interface. The system must capture audio with a 10 ms period (no glitches) while a processing thread consumes the data.

**Audio parameters:**

```
Sample rate  : 48 000 Hz
Bit depth    : 16-bit per sample
Channels     : 2 (stereo)
Period       : 10 ms
```

**Design a ping-pong (double-buffer) DMA system:**

- Allocate two DMA buffers: `ping` and `pong`, each holding exactly one period of samples.
- ISR: when DMA finishes filling one buffer, reprogram DMA to the other buffer and wake the processing thread.
- Processing thread: consume the filled buffer while DMA fills the other.

**Tasks:**

1. Calculate `SAMPLES_PER_PERIOD`, `BYTES_PER_PERIOD`, and alignment requirements.
2. Explain why `dma_alloc_coherent` is used instead of `kmalloc`.
3. Implement `audio_dma_isr()` (ISR) and `audio_process_thread()` (consumer thread) in C.
4. Implement both in Python for conceptual clarity.
5. Analyze what happens if the processing thread is 15 ms late (glitch analysis).
6. Explain the memory barrier needed between DMA-done detection and buffer read.
7. Relate `hw_ptr` and `appl_ptr` in Linux ALSA `snd_pcm_runtime` to this design.

**Constraints:**

- Only one buffer is under DMA ownership at any time.
- The ISR must be minimal (no heavy processing; no blocking calls).
- Use atomic operations or spinlocks for shared state; no mutex in ISR.
- Cache bypass is mandatory — explain how it is achieved.

---

## 2. Understanding the Problem

### 2.0 Big-Picture Flow

```
   ┌──────────────────────────────────────────────────────────────┐
   │                  PING-PONG AUDIO CAPTURE                     │
   └──────────────────────────────────────────────────────────────┘

   ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌──────┐
   │  Audio     │──▶ │  DMA       │──▶ │  Coherent  │──▶ │ DSP  │
   │  codec     │    │  engine    │    │  RAM (ping │    │ proc │
   │  (I2S/PDM) │    │  (period   │    │  + pong)   │    │ (480 │
   │  48 kHz    │    │  IRQ @10ms)│    │            │    │ frm) │
   └────────────┘    └────────────┘    └────────────┘    └──────┘
                          │                    ▲              ▲
                          │ IRQ                │ load         │ wake
                          ▼                    │              │
                     ┌─────────┐         ┌─────────┐    ┌──────────┐
                     │  ISR    │────────▶│ active_ │    │ semaphore│
                     │ (clear, │  flip   │ buf idx │    │ filled_  │
                     │ rmb,    │         │ atomic  │    │ sem      │
                     │ swap,   │         └─────────┘    └──────────┘
                     │ reprog) │                              │
                     └─────────┘                              │
                          │                                   ▼
                          │ up()                       ┌─────────────┐
                          └───────────────────────────▶│ Consumer    │
                                                       │ thread      │
                                                       │ (SCHED_FIFO)│
                                                       └─────────────┘

   Stage           | Owner           | Time budget
   ────────────────┼─────────────────┼──────────────────────────
   DMA fill        | Hardware        | 10 ms (one period)
   ISR             | CPU (IRQ ctx)   | < 10 us
   Wake consumer   | Scheduler       | < 200 us (RT prio)
   Process 480 fr  | Consumer thread | < 9.7 ms before next ISR
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ DMA never stops. The ISR's job is purely to         │
   │ retarget DMA at the OTHER buffer before the next    │
   │ sample lands; everything else (waking the           │
   │ consumer, advancing pointers) is bookkeeping.       │
   └─────────────────────────────────────────────────────┘

### 2.0.1 State-evolution diagram (DMA pointer alternation)

```
Tick 0 (t = 0 ms): START
   ┌───────────────┐    ┌───────────────┐
   │  PING [empty] │◀━━━│  DMA pointer  │   pong: empty, idle
   │  1920 bytes   │    └───────────────┘
   └───────────────┘
   ┌───────────────┐
   │  PONG [empty] │
   └───────────────┘     consumer: blocked on sem

Tick 1 (t = 10 ms): ISR fires; PING is full
   ┌───────────────┐
   │  PING [FULL]  │     consumer: ─▶ reads PING
   └───────────────┘
   ┌───────────────┐    ┌───────────────┐
   │  PONG [empty] │◀━━━│  DMA pointer  │   reprogrammed to PONG
   └───────────────┘    └───────────────┘

Tick 2 (t = 20 ms): ISR fires; PONG is full
   ┌───────────────┐    ┌───────────────┐
   │  PING [empty] │◀━━━│  DMA pointer  │   reprogrammed to PING
   └───────────────┘    └───────────────┘
   ┌───────────────┐
   │  PONG [FULL]  │     consumer: ─▶ reads PONG
   └───────────────┘

Tick 3: consumer LATE (> 10 ms processing)
   ┌───────────────┐    ┌───────────────┐
   │  PING [BEING  │◀━━━│  DMA pointer  │   ✗ but consumer still
   │  OVERWRITTEN] │    └───────────────┘     reading PING from tick 1
   └───────────────┘                          → DATA CORRUPTION (xrun)
   ┌───────────────┐
   │  PONG [stale, │
   │  unread]      │
   └───────────────┘
```

### 2.1 Audio buffer arithmetic

```
Samples per period = sample_rate * period_ms / 1000
                   = 48000 * 10 / 1000
                   = 480 samples

Each sample = 2 bytes (16-bit) * 2 channels = 4 bytes (one frame)

Bytes per period = 480 frames * 4 bytes/frame = 1920 bytes

Cache line size (ARM Cortex-A / Hexagon) = 64 bytes

Round up to cache-line boundary:
  ALIGN_UP(1920, 64) = 1920  (1920 / 64 = 30 exactly, already aligned)
```

So each DMA buffer is exactly **1920 bytes**, which is naturally cache-line aligned. In practice, drivers use `ALIGN_UP(bytes, PAGE_SIZE)` = 4096 bytes to guarantee page alignment too.

### 2.2 What is ping-pong buffering?

The idea is to always keep DMA busy — while the hardware writes into one buffer (say `ping`), the CPU reads from the other (`pong`). At the end of each DMA transfer (one period), roles swap:

```
Time:   0ms      10ms     20ms     30ms
DMA:    [ping]   [pong]   [ping]   [pong]  ...
CPU:    idle     [ping]   [pong]   [ping]  ...
```

This removes the dead-time that a single-buffer scheme would need for CPU readback. As long as CPU processing finishes within one period (10 ms), there are no glitches.

### 2.3 Cache coherency problem

Modern CPUs cache memory. When DMA writes to RAM directly (bypassing the CPU), the CPU's cache may hold stale data from a previous period. Reading from that stale cache line gives the wrong audio samples — a glitch.

Two solutions exist:

| Approach | API | Mechanism |
|---|---|---|
| Coherent DMA | `dma_alloc_coherent` | Allocates from uncached memory; all accesses go straight to RAM. No explicit sync needed. |
| Streaming DMA | `kmalloc` + `dma_map_single` | Normal cached memory; driver must call `dma_sync_single_for_cpu` after DMA and `dma_sync_single_for_device` before DMA to flush/invalidate caches. |

For audio — where the CPU reads every period — `dma_alloc_coherent` is preferred because:
- No per-period cache flush overhead in the hot path.
- Simpler code; no risk of forgetting a sync call.
- The coherent region is typically marked with MTRR/page-table bits that force write-combining or uncached access — DMA writes are immediately visible to the CPU.

Cost: uncached access is slower for CPU-initiated writes (but audio buffers are written only by DMA).

---

## 3. Visual Walkthrough

### 3.1 Ping-pong timeline

```
Period boundary every 10 ms
                ISR fires here        ISR fires here
                      |                     |
  t=0ms               t=10ms               t=20ms
   |                   |                    |
   |<--- DMA fills ping -->|<-- DMA fills pong -->|
                       |<-- CPU reads ping --|
                                            |<-- CPU reads pong -->|

ISR at t=10ms:
  1. DMA just finished filling 'ping'.
  2. Reprogram DMA descriptor to point at 'pong'.  <- must happen immediately
  3. Flip active_buf index: active ^= 1.
  4. Signal semaphore to wake consumer thread.

Consumer thread (woken at t=10ms):
  5. Read filled buffer ('ping').
  6. Must finish before t=20ms (next ISR), else glitch!
```

### 3.2 Buffer layout in memory

```
Physical RAM (DMA-accessible, coherent mapping)

   +-------------------------------+  <- ALIGN(addr, 64)  [cache-line aligned]
   |  ping buffer  [1920 bytes]    |  <- DMA writes here when active_buf == 0
   +-------------------------------+  <- addr + 1920
   |  (padding to page boundary)  |
   +-------------------------------+  <- addr + 4096
   |  pong buffer  [1920 bytes]    |  <- DMA writes here when active_buf == 1
   +-------------------------------+
   |  (padding)                    |
   +-------------------------------+  <- addr + 8192

Each buffer starts on a 64-byte cache line boundary.
The two buffers are on different cache lines, preventing false sharing.
```

### 3.3 Memory barrier placement

```
DMA controller                     CPU
--------------                     ---

[DMA writes samples to ping]
[DMA asserts interrupt]
                                   [ISR: read DMA status register]
                                   <-- smp_rmb() / dsb() here --
                                   [ISR: read active_buf, flip it]
                                   [ISR: sem_post()]

                                   [Thread: sem_wait()]
                                   <-- smp_rmb() here --
                                   [Thread: read samples from ping]

Without the barrier, the CPU may speculatively read ping BEFORE
the DMA write is visible (if ping is in write-combine or cached memory).
With dma_alloc_coherent (uncached), the HW enforces ordering, but a
compiler barrier (__compiler_barrier) is still needed to prevent
the compiler from reordering reads above the sem_wait().
```

### 3.4 Glitch scenario: consumer 15 ms late

```
t=0ms:   DMA starts filling ping.
t=10ms:  ISR fires. DMA now filling pong. Consumer woken.
t=20ms:  ISR fires again. DMA cycles back to ping (OVERWRITING IT).
         Consumer still has not finished reading ping!
         -> GLITCH: consumer reads partially overwritten ping buffer.

t=25ms:  Consumer finally reads ping — but ping now holds samples
         from t=20ms..t=25ms, NOT from t=0ms..t=10ms.
         -> 10ms of audio is lost (dropped period).
```

ALSA's `xrun` counter increments. User-space sees `-EPIPE`.

---

## 4. Approach & Algorithm

### ISR (called from hardware interrupt context)

```
1. Read DMA completion status (clear interrupt).
2. Issue memory barrier (dsb/smp_rmb) to ensure DMA writes are visible.
3. Snapshot which buffer just completed: filled_idx = active_buf.
4. Compute the next buffer index: next_idx = filled_idx ^ 1.
5. Reprogram DMA to next_idx buffer address.
6. Re-enable DMA.
7. Store next_idx into active_buf (atomic write).
8. Post semaphore to wake consumer — pass filled_idx.
```

### Consumer thread (normal process context)

```
1. Wait on semaphore (blocks until ISR posts).
2. Receive filled_idx from ISR.
3. Compiler barrier: prevent reordering reads of buffer above sem_wait.
4. Process samples in buf[filled_idx] (480 frames * 4 bytes).
5. Mark buffer as consumed (optional, for debugging).
6. Loop back to step 1.
```

### Buffer allocation

```
1. dma_alloc_coherent(dev, BUF_SIZE, &dma_handle, GFP_KERNEL)
   Returns a virtual address (CPU-accessible, uncached) and a dma_handle
   (device-physical address for programming the DMA controller).
2. Allocate twice: once for ping, once for pong.
   Or allocate 2 * BUF_SIZE and split.
```

---

## 5. Annotated Solution

### C Solution

```c
#include <linux/dma-mapping.h>
#include <linux/interrupt.h>
#include <linux/semaphore.h>
#include <linux/kthread.h>
#include <linux/atomic.h>
#include <linux/io.h>

#define SAMPLE_RATE        48000
#define CHANNELS           2
#define BYTES_PER_SAMPLE   2   /* 16-bit */
#define PERIOD_MS          10

/* Number of frames (samples per channel) in one period */
#define FRAMES_PER_PERIOD  (SAMPLE_RATE * PERIOD_MS / 1000)   /* 480 */

/* Bytes per period: frames * channels * bytes_per_sample */
#define BYTES_PER_PERIOD   (FRAMES_PER_PERIOD * CHANNELS * BYTES_PER_SAMPLE) /* 1920 */

/* Align up to next page for DMA allocation */
#define DMA_BUF_SIZE       PAGE_ALIGN(BYTES_PER_PERIOD)        /* 4096 */

#define NUM_BUFS           2   /* ping = 0, pong = 1 */

/* -----------------------------------------------------------------
 * Shared state between ISR and consumer thread.
 * Keep this structure cache-line aligned to avoid false sharing
 * with adjacent kernel data structures.
 * ----------------------------------------------------------------- */
struct pingpong_audio {
    /* CPU-virtual addresses of the two DMA buffers (uncached) */
    void               *buf_virt[NUM_BUFS];

    /* DMA bus addresses (what the DMA controller uses) */
    dma_addr_t          buf_dma[NUM_BUFS];

    /* Index of the buffer currently under DMA (0=ping, 1=pong).
     * ISR writes this; consumer reads it.
     * atomic_t provides the memory ordering we need on x86/ARM. */
    atomic_t            active_buf;

    /* Semaphore: ISR posts, consumer waits.
     * Carries the index of the just-filled buffer. */
    struct semaphore    filled_sem;

    /* Index of the buffer that was last filled (read by consumer) */
    atomic_t            filled_idx;

    /* Pointer to device for dma_alloc_coherent */
    struct device      *dev;

    /* Number of xruns (overflows) detected */
    unsigned int        xrun_count;
} __attribute__((aligned(64)));   /* cache-line aligned */

/* -----------------------------------------------------------------
 * audio_dma_alloc - allocate ping and pong DMA buffers.
 *
 * dma_alloc_coherent():
 *   - Allocates physically contiguous, DMA-capable memory.
 *   - Maps it with the cache attribute "device" (uncached or
 *     write-combine) so CPU reads bypass the data cache.
 *   - Returns a kernel virtual address for CPU access and fills
 *     dma_handle with the bus (DMA) address for the device.
 *   - On ARM, this typically uses pgprot_dmacoherent() to mark
 *     the pages as strongly-ordered in the page table.
 *
 * Why NOT kmalloc?
 *   kmalloc returns cached memory. DMA writes to cached memory are
 *   invisible to the CPU until the cache line is explicitly
 *   invalidated via dma_sync_single_for_cpu(). Forgetting that
 *   call — even once — gives stale (silent or corrupted) audio.
 *   dma_alloc_coherent makes the synchronization automatic at the
 *   hardware level.
 * ----------------------------------------------------------------- */
int audio_dma_alloc(struct pingpong_audio *pp)
{
    int i;
    for (i = 0; i < NUM_BUFS; i++) {
        pp->buf_virt[i] = dma_alloc_coherent(pp->dev,
                                              DMA_BUF_SIZE,
                                              &pp->buf_dma[i],
                                              GFP_KERNEL);
        if (!pp->buf_virt[i]) {
            /* Free already-allocated buffers on failure */
            while (--i >= 0)
                dma_free_coherent(pp->dev, DMA_BUF_SIZE,
                                  pp->buf_virt[i], pp->buf_dma[i]);
            return -ENOMEM;
        }
    }
    return 0;
}

/* -----------------------------------------------------------------
 * audio_dma_start - program DMA controller for first transfer.
 *
 * DMA starts on buf[0] (ping). ISR will switch to buf[1] (pong)
 * at the first period boundary.
 * ----------------------------------------------------------------- */
void audio_dma_start(struct pingpong_audio *pp)
{
    atomic_set(&pp->active_buf, 0);
    sema_init(&pp->filled_sem, 0);

    /* Program DMA: source = audio FIFO register, dest = ping buffer,
     * length = DMA_BUF_SIZE, interrupt-on-complete enabled.
     * (Device-specific register writes omitted for clarity.) */
    dma_program_transfer(pp->buf_dma[0], DMA_BUF_SIZE);
    dma_enable();
}

/* -----------------------------------------------------------------
 * audio_dma_isr - interrupt service routine, called by DMA controller
 *                 when one period of samples has been captured.
 *
 * Rules for ISRs:
 *   - Cannot sleep or block (no mutex_lock, no kmalloc).
 *   - Must be as short as possible.
 *   - Can use spinlocks and atomic operations.
 *   - Can post (up) a semaphore to wake a waiting thread.
 * ----------------------------------------------------------------- */
irqreturn_t audio_dma_isr(int irq, void *dev_id)
{
    struct pingpong_audio *pp = dev_id;
    int filled_idx, next_idx;

    /* Step 1: acknowledge the DMA interrupt (clears the IRQ line).
     * Must be done first to avoid a spurious re-entry. */
    dma_clear_interrupt();

    /* Step 2: memory barrier.
     * Ensures that all DMA writes to buf[filled_idx] are visible
     * to the CPU BEFORE we read active_buf or the buffer contents.
     * On ARM: dsb(sy) or rmb(). On x86: mfence (or implicit via IO). */
    rmb();   /* read memory barrier: orders DMA writes before CPU reads */

    /* Step 3: which buffer just got filled? */
    filled_idx = atomic_read(&pp->active_buf);

    /* Step 4: the other buffer is next. */
    next_idx = filled_idx ^ 1;

    /* Step 5: reprogram DMA to the next buffer IMMEDIATELY.
     * This must happen before the next audio frame arrives at the FIFO.
     * At 48kHz stereo 16-bit, one sample every ~20.8 us; 480 frames
     * means we have 10ms to reprogram — plenty, but do it first. */
    dma_program_transfer(pp->buf_dma[next_idx], DMA_BUF_SIZE);
    dma_enable();

    /* Step 6: update active_buf to reflect the new DMA target.
     * atomic_set includes an implicit compiler barrier. */
    atomic_set(&pp->active_buf, next_idx);

    /* Step 7: tell the consumer thread which buffer is ready.
     * up() is IRQ-safe; it does not sleep. */
    atomic_set(&pp->filled_idx, filled_idx);
    up(&pp->filled_sem);   /* wake consumer */

    return IRQ_HANDLED;
}

/* -----------------------------------------------------------------
 * audio_process_thread - consumer thread body.
 *
 * Runs at normal kernel thread priority (SCHED_OTHER or SCHED_FIFO).
 * For glitch-free audio at 10ms periods, this should be SCHED_FIFO
 * with a priority high enough to preempt normal tasks.
 * ----------------------------------------------------------------- */
int audio_process_thread(void *data)
{
    struct pingpong_audio *pp = data;
    int                    idx;
    int16_t               *samples;
    int                    frame;

    while (!kthread_should_stop()) {

        /* Block until ISR posts a filled buffer */
        if (down_interruptible(&pp->filled_sem))
            break;   /* interrupted by signal, likely shutting down */

        /* Compiler barrier: prevents the compiler from hoisting
         * buffer reads above the semaphore wait. The hardware
         * coherence (uncached DMA memory) handles the CPU ordering,
         * but the compiler must not reorder either. */
        barrier();

        /* Which buffer did the ISR fill? */
        idx = atomic_read(&pp->filled_idx);

        /* Sanity: detect xrun (consumer running behind) */
        if (atomic_read(&pp->filled_sem.count) > 0) {
            /* Semaphore already has another post pending: ISR fired
             * again before we processed the previous buffer.
             * This is an overrun (xrun). */
            pp->xrun_count++;
            pr_warn("audio: xrun detected (count=%u)\n", pp->xrun_count);
        }

        /* Process 480 stereo frames from buf[idx] */
        samples = (int16_t *)pp->buf_virt[idx];
        for (frame = 0; frame < FRAMES_PER_PERIOD; frame++) {
            int16_t left  = samples[frame * 2];
            int16_t right = samples[frame * 2 + 1];

            /* Apply DSP processing: e.g., gain, filtering, encoding */
            process_audio_frame(left, right);
        }
    }

    return 0;
}

/* -----------------------------------------------------------------
 * ALSA hw_ptr / appl_ptr relationship:
 *
 * In Linux ALSA snd_pcm_runtime:
 *
 *   hw_ptr   = DMA pointer: how many frames the DMA has transferred.
 *              Updated in the ISR via snd_pcm_period_elapsed().
 *              Monotonically increasing, modulo buffer_size.
 *
 *   appl_ptr = Application pointer: how many frames user-space has
 *              consumed via read()/mmap().
 *              Updated by snd_pcm_lib_read() in process context.
 *
 * In our ping-pong design:
 *   hw_ptr advances by FRAMES_PER_PERIOD (480) each ISR.
 *   appl_ptr advances by 480 each time the consumer processes a buffer.
 *
 * If (hw_ptr - appl_ptr) >= buffer_size (2 * period = 960 frames),
 * an xrun has occurred: DMA has lapped the consumer.
 * ALSA signals this as -EPIPE to user-space.
 * ----------------------------------------------------------------- */
```

### Python Solution

```python
import threading
import time
import struct
from collections import deque

SAMPLE_RATE      = 48000
CHANNELS         = 2
BYTES_PER_SAMPLE = 2         # 16-bit PCM
PERIOD_MS        = 10
FRAMES_PER_PERIOD = SAMPLE_RATE * PERIOD_MS // 1000   # 480
BYTES_PER_PERIOD  = FRAMES_PER_PERIOD * CHANNELS * BYTES_PER_SAMPLE  # 1920


class PingPongDMA:
    """
    Simulates a ping-pong DMA audio capture system.

    Two buffers (ping and pong) alternate as DMA target.
    The 'ISR' is simulated by a timer thread that fires every PERIOD_MS.
    The consumer processes the filled buffer in a separate thread.

    In real hardware:
      - buf[0] and buf[1] are allocated with dma_alloc_coherent().
      - The ISR is a hardware interrupt handler.
      - Memory barriers (rmb/wmb) replace the threading primitives here.
    """

    def __init__(self):
        # Two buffers: in real code these are uncached DMA memory.
        # Here we use bytearrays to simulate.
        self.buf = [bytearray(BYTES_PER_PERIOD) for _ in range(2)]

        # Index of the buffer currently being filled by DMA.
        self.active_buf = 0   # protected by the event mechanism

        # Semaphore: ISR increments, consumer decrements.
        self._sem = threading.Semaphore(0)

        # Queue carrying the index of the filled buffer.
        self._filled_queue = deque()
        self._queue_lock   = threading.Lock()

        self.xrun_count = 0
        self._running   = False

        # ALSA-style pointers (in frames)
        self.hw_ptr   = 0   # updated by ISR
        self.appl_ptr = 0   # updated by consumer
        self.buf_size = 2 * FRAMES_PER_PERIOD  # total ring buffer frames

    def _simulate_dma_fill(self, buf_idx: int):
        """
        Simulate DMA filling buf[buf_idx] with captured PCM data.
        In real hardware this happens autonomously in the background.
        Here we write a simple sawtooth wave for demonstration.
        """
        buf = self.buf[buf_idx]
        for frame in range(FRAMES_PER_PERIOD):
            sample = (frame * 128) & 0x7FFF  # sawtooth, 15-bit positive
            offset = frame * CHANNELS * BYTES_PER_SAMPLE
            struct.pack_into('<hh', buf, offset, sample, sample)

    def _isr_thread(self):
        """
        Simulates the DMA interrupt service routine.

        Fires every PERIOD_MS milliseconds.
        In real hardware this is triggered by the DMA controller asserting an IRQ.

        Memory barrier note: after real DMA completes, rmb() ensures
        the DMA writes are visible before we read active_buf.
        Here, Python's threading.Semaphore release() acts as the barrier.
        """
        period_s = PERIOD_MS / 1000.0
        while self._running:
            # Simulate DMA transfer taking exactly one period.
            time.sleep(period_s)

            if not self._running:
                break

            filled_idx = self.active_buf
            next_idx   = filled_idx ^ 1

            # Simulate DMA completing: fill the buffer with PCM data.
            self._simulate_dma_fill(filled_idx)

            # Reprogram DMA to the next buffer (must be immediate in real HW).
            self.active_buf = next_idx

            # Advance hw_ptr (as ALSA snd_pcm_period_elapsed() does).
            self.hw_ptr = (self.hw_ptr + FRAMES_PER_PERIOD) % (self.buf_size * 1024)

            # Detect xrun: consumer is more than one full buffer behind.
            if (self.hw_ptr - self.appl_ptr) > self.buf_size:
                self.xrun_count += 1
                print(f"[ISR] XRUN detected! hw_ptr={self.hw_ptr} "
                      f"appl_ptr={self.appl_ptr} xruns={self.xrun_count}")

            # Wake consumer by posting the filled buffer index.
            with self._queue_lock:
                self._filled_queue.append(filled_idx)
            self._sem.release()  # equivalent to up(&filled_sem) in C

    def consumer_thread(self, late_ms: float = 0):
        """
        Processes filled audio buffers.

        Parameters
        ----------
        late_ms : float
            Simulated processing latency in milliseconds.
            If late_ms > PERIOD_MS, an xrun will occur.

        In real code this runs as a SCHED_FIFO kernel thread or a
        high-priority user-space thread.
        """
        while self._running:
            # Block until ISR signals a filled buffer.
            # Equivalent to down_interruptible(&filled_sem) in C.
            got = self._sem.acquire(timeout=0.1)
            if not got:
                continue

            # Compiler/memory barrier: in C, barrier() here prevents
            # the compiler from reordering buffer reads above sem_wait.
            # Python's GIL and acquire() provide equivalent ordering.

            with self._queue_lock:
                if not self._filled_queue:
                    continue
                idx = self._filled_queue.popleft()

            # Simulate DSP processing taking `late_ms` milliseconds.
            if late_ms > 0:
                time.sleep(late_ms / 1000.0)

            # Read audio samples from the filled buffer.
            samples_read = 0
            buf = self.buf[idx]
            for frame in range(FRAMES_PER_PERIOD):
                offset = frame * CHANNELS * BYTES_PER_SAMPLE
                left, right = struct.unpack_from('<hh', buf, offset)
                samples_read += 1

            # Advance appl_ptr (equivalent to ALSA appl_ptr update).
            self.appl_ptr = (self.appl_ptr + FRAMES_PER_PERIOD) % (self.buf_size * 1024)

            print(f"[Consumer] buf[{idx}] processed: "
                  f"{samples_read} frames, hw_ptr={self.hw_ptr}, "
                  f"appl_ptr={self.appl_ptr}")

    def start(self, late_ms: float = 0, run_for_s: float = 0.5):
        """Start the DMA simulation and consumer thread."""
        self._running = True

        isr  = threading.Thread(target=self._isr_thread, daemon=True)
        cons = threading.Thread(target=self.consumer_thread,
                                args=(late_ms,), daemon=True)
        isr.start()
        cons.start()
        time.sleep(run_for_s)
        self._running = False
        isr.join(timeout=1.0)
        cons.join(timeout=1.0)
        print(f"\nTotal xruns: {self.xrun_count}")


if __name__ == "__main__":
    print("=== Normal operation (0ms latency) ===")
    pp = PingPongDMA()
    pp.start(late_ms=0, run_for_s=0.05)

    print("\n=== Glitch scenario (15ms latency > 10ms period) ===")
    pp2 = PingPongDMA()
    pp2.start(late_ms=15, run_for_s=0.05)
```

---

## 6. Dry Run

### Scenario: 3 periods, no glitch

```
t=0ms   : audio_dma_start() called.
           active_buf = 0 (DMA writing into ping).
           DMA programmed with buf_dma[0].

t=10ms  : DMA completes. ISR fires.
  ISR step 1: dma_clear_interrupt()
  ISR step 2: rmb()  -- all DMA writes to buf[0] now visible to CPU
  ISR step 3: filled_idx = atomic_read(&active_buf) = 0  (ping is full)
  ISR step 4: next_idx = 0 ^ 1 = 1  (pong is next)
  ISR step 5: dma_program_transfer(buf_dma[1], DMA_BUF_SIZE)
              dma_enable()            -- DMA now writing pong
  ISR step 6: atomic_set(&active_buf, 1)
  ISR step 7: atomic_set(&filled_idx, 0)
              up(&filled_sem)         -- wake consumer
  hw_ptr += 480  -> hw_ptr = 480

  Consumer wakes:
  down(&filled_sem) returns, idx = 0
  barrier()
  Reads 480 frames from buf[0] (ping).
  appl_ptr += 480 -> appl_ptr = 480
  -- Finishes in ~2ms (well within 10ms budget)

t=20ms  : DMA completes. ISR fires.
  filled_idx = 1  (pong is full)
  next_idx   = 0  (back to ping)
  DMA reprogrammed to buf_dma[0]
  active_buf = 0
  filled_sem posted with idx=1
  hw_ptr = 960

  Consumer wakes, reads buf[1] (pong).
  appl_ptr = 960.

State after 3 periods:
  hw_ptr = 1440, appl_ptr = 1440, xruns = 0.  Healthy!
```

### Scenario: glitch — consumer 15ms late

```
t=0ms   : DMA filling ping (buf[0]).
t=10ms  : ISR: DMA switches to pong (buf[1]). Consumer woken for ping.
t=20ms  : ISR: DMA cycles back to ping (buf[0]) -- OVERWRITES IT!
           Consumer still processing ping (was 15ms late).
           Semaphore count = 2 (two posts, one pending).
           xrun_count = 1.

t=25ms  : Consumer FINALLY reads buf[0] -- but it now contains
           t=20ms..t=25ms samples (partial), not t=0ms..t=10ms.
           10ms of audio data is lost.

t=30ms  : Consumer reads buf[1] -- this is the t=10ms..t=20ms data.
           Only 480 frames of a potentially 960-frame hole.

Result: audible glitch (dropout or corruption). ALSA reports EPIPE.
```

### Step-by-step trace table (5-period normal + late path)

| Tick | t (ms) | DMA target | ISR action          | Consumer state    | hw_ptr | appl_ptr | xrun |
|------|--------|------------|---------------------|-------------------|--------|----------|------|
| 0    | 0      | ping       | (start)             | sleeping on sem   | 0      | 0        | 0    |
| 1    | 10     | pong       | swap; sem_up(idx=0) | wakes; reads ping | 480    | 0        | 0    |
| 2    | 20     | ping       | swap; sem_up(idx=1) | finished ping;    | 960    | 480      | 0    |
|      |        |            |                     | reads pong        |        |          |      |
| 3    | 30     | pong       | swap; sem_up(idx=0) | reads ping        | 1440   | 960      | 0    |
| 4    | 40     | ping       | swap; sem_up(idx=1) | LATE (still ping) | 1920   | 1440     | 0    |
| 5    | 50     | pong       | swap; sem_up(idx=0) | xrun! ping over-  | 2400   | 1440     | 1    |
|      |        |            |                     | written under it  |        |          |      |

### Sequence/timeline diagram (hardware → ISR → consumer)

```
   Time ─▶
            0ms       10ms      20ms      30ms      40ms      50ms
            │         │         │         │         │         │
   DMA HW   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━▶
            └ ping ──┘└ pong ──┘└ ping ──┘└ pong ──┘└ ping ──┘
                     ▲         ▲         ▲         ▲         ▲
                     │         │         │         │         │
   IRQ line          ┃         ┃         ┃         ┃         ┃
                     │         │         │         │         │
   ISR (5 us)        █         █         █         █         █
                     │         │         │         │         │
   sem_up            ▼         ▼         ▼         ▼         ▼
   Consumer          ╔═════╗   ╔═════╗   ╔═════╗   ╔═════════════╗
   (SCHED_FIFO)      ║ping ║   ║pong ║   ║ping ║   ║ pong, LATE  ║
                     ╚═════╝   ╚═════╝   ╚═════╝   ╚═════════════╝
                                                        ▲
                                              consumer overran;
                                              ping at t=40ms now
                                              corrupted by t=50ms
                                              DMA write → xrun

   Glitch scenario (consumer overruns the period budget):

   Time ─▶
            t=10ms             t=20ms             t=25ms
   ping     [FILLED at t=10]──▶ [DMA OVERWRITES]── [overwritten]
   consumer ──────reads ping (slow)──────────────▶ reads garbage!
                                ▲
                          xrun_count++
```

### Mini-Example: 8 kHz mono telephony, 20 ms periods

```
SAMPLE_RATE       = 8000
CHANNELS          = 1
BYTES_PER_SAMPLE  = 2          (16-bit PCM)
PERIOD_MS         = 20

FRAMES_PER_PERIOD = 8000 * 20 / 1000   = 160 frames
BYTES_PER_PERIOD  = 160 * 1 * 2        = 320 bytes
ALIGN_UP(320, 64) = 320 (5 cache lines)

Two coherent buffers, total 640 B  (vs 3840 B for the 48 kHz/stereo case)

   ┌──────────────────────────────────────────────────────────┐
   │  PING [320 B] │  pad to 4 KB │  PONG [320 B] │  pad      │
   └──────────────────────────────────────────────────────────┘

ISR latency budget: 20 ms / period — 4x more relaxed than the
48 kHz case. Common in voice paths where the codec runs at 8 kHz.
```

### Edge case: ISR fires before consumer finishes (overrun)

```
Pre-condition: consumer's DSP block takes 12 ms (> 10 ms period).

t=0     ISR1: ping filled, sem.count = 1, consumer wakes, reads ping
t=10    ISR2: pong filled, sem.count = 1, queued for consumer
t=12    consumer finally finishes ping; processes pong (queued)
t=20    ISR3: ping filled AGAIN — but pong still being read!
              sem.count = 1 (now overrun: ping data lost was actually
              new ping, while consumer holds stale pong slot)
        OVERRUN — DMA has lapped consumer.

Detection (in ISR or consumer):
   if (sem.count > 0 BEFORE up())
       /* a previous post is still pending → consumer never read it */
       xrun_count++

Recovery options:
   1. Drop the oldest unread buffer (advance appl_ptr to hw_ptr).
   2. Stop and restart capture (ALSA: snd_pcm_recover).
   3. Switch to a deeper N-buffer ring (3 or 4 buffers).

ALSA semantics:
   When (hw_ptr - appl_ptr) >= buffer_size, runtime->status->state
   transitions to SNDRV_PCM_STATE_XRUN. Next read() returns -EPIPE.
   User-space must call snd_pcm_prepare() to re-arm the stream.
```

   ┌─────────────────────────────────────────────────────┐
   │ KEY INSIGHT                                         │
   │ The grace period for "is ping safe to read now?"    │
   │ is exactly one DMA period. Any consumer that misses │
   │ this deadline will read torn or overwritten data —  │
   │ there is no software safety net besides queuing     │
   │ more buffers (N-buffering) or running the consumer  │
   │ at higher real-time priority.                       │
   └─────────────────────────────────────────────────────┘

---

## 7. Complexity Analysis

| Operation | Time | Space | Notes |
|---|---|---|---|
| Buffer allocation (`dma_alloc_coherent`) | O(1) | O(P) | P = bytes per period; one-time setup |
| ISR execution | O(1) | O(1) | Fixed: clear IRQ, barrier, swap index, reprogram DMA, sem_post |
| Consumer per period | O(F) | O(1) | F = frames per period (480); linear scan of samples |
| Glitch detection | O(1) | O(1) | Compare hw_ptr and appl_ptr |
| Total memory | -- | O(2P) | Two DMA buffers; 2 * 1920 = 3840 bytes |

**Latency budget per period (10 ms = 10 000 us):**

| Stage | Budget |
|---|---|
| ISR execution | < 10 us |
| DMA reprogram | < 5 us |
| Consumer wakeup (scheduler) | < 200 us (SCHED_FIFO) |
| DSP processing (480 frames) | < 9 785 us |
| **Total** | **< 10 000 us** |

---

## 8. Follow-up / Optimization

### What if one period is not enough processing time?

Use N-buffering (N > 2). With 3 buffers (triple buffering), the consumer has 2 periods (20 ms) to process, doubling the deadline:

```
t=0ms:  DMA filling buf[0]
t=10ms: DMA filling buf[1]; consumer processes buf[0]
t=20ms: DMA filling buf[2]; consumer still processing buf[0]?
        -> buf[0] is safe: DMA is on buf[2], not buf[0]
t=30ms: DMA filling buf[0]; consumer processes buf[1]
```

Cost: higher latency (3 * 10ms = 30ms end-to-end vs 20ms for ping-pong).

### Streaming DMA with explicit cache sync

If `dma_alloc_coherent` is unavailable (e.g., embedded target with no IOMMU):

```c
/* Before DMA: invalidate CPU cache for this buffer */
dma_sync_single_for_device(dev, buf_dma[next_idx], DMA_BUF_SIZE,
                            DMA_FROM_DEVICE);

/* After DMA completes (in ISR): make DMA writes visible to CPU */
dma_sync_single_for_cpu(dev, buf_dma[filled_idx], DMA_BUF_SIZE,
                         DMA_FROM_DEVICE);
```

The explicit sync is O(BUF_SIZE / CACHE_LINE_SIZE) cache invalidations — about 30 cache line operations for a 1920-byte buffer with 64-byte lines.

### Comparison/tradeoff table

```
┌─────────────────────┬─────────────┬──────────────┬────────────────┐
│ Property            │ Ping-pong   │ N-buffer     │ Single buffer  │
│                     │ (2 bufs)    │ ring (N≥3)   │                │
├─────────────────────┼─────────────┼──────────────┼────────────────┤
│ Memory              │ 2 * P       │ N * P        │ 1 * P          │
│ End-to-end latency  │ 1 period    │ N-1 periods  │ 1 period       │
│ Consumer deadline   │ 1 period    │ N-1 periods  │ 0 (must finish │
│                     │             │              │ before next IRQ│
│                     │             │              │ — no overlap)  │
│ DMA reprogram cost  │ Each ISR    │ Each ISR     │ Each ISR       │
│ Glitch sensitivity  │ Medium      │ Low (N=3-4)  │ High           │
│ Best for            │ Audio I/O   │ Bursty CPU   │ Block transfer │
│                     │ at fixed    │ (codecs, BT  │ (one-shot)     │
│                     │ period      │ A2DP)        │                │
└─────────────────────┴─────────────┴──────────────┴────────────────┘

┌──────────────────────┬──────────────────────┬────────────────────┐
│ Property             │ Coherent DMA         │ Streaming DMA      │
│                      │ (dma_alloc_coherent) │ (kmalloc + map)    │
├──────────────────────┼──────────────────────┼────────────────────┤
│ Memory attribute     │ Uncached (or WC)     │ Cached (writeback) │
│ CPU access speed     │ Slow (no cache hits) │ Fast (cached)      │
│ Per-period overhead  │ 0 (HW coherent)      │ Cache flush/inval. │
│ API simplicity       │ High (no sync calls) │ Low (sync each I/O)│
│ Allocation source    │ Coherent pool / IOVA │ Slab / GFP_KERNEL  │
│ Best for             │ Audio (CPU rarely    │ Block I/O (CPU     │
│                      │ writes; HW coherence │ does heavy compute │
│                      │ is the win)          │ on payload)        │
└──────────────────────┴──────────────────────┴────────────────────┘
```

### Lock-free ISR with memory barriers (no semaphore)

In bare-metal ADSP code, a semaphore may not be available. Use a flag:

```c
static volatile int buf_ready;   /* written by ISR, read by thread */

/* ISR: */
buf_ready = filled_idx;           /* plain write */
wmb();                            /* ensure flag write is after DMA */

/* Thread: */
while (buf_ready < 0) cpu_relax(); /* spin-wait */
rmb();                             /* ensure flag read is before buf read */
idx = buf_ready;
buf_ready = -1;
```

---

## 9. Connection to Production Code

**Linux `sound/core/pcm_lib.c` — `snd_pcm_period_elapsed()`:**

This function is the real-world equivalent of our `audio_dma_isr()`. It is called from the hardware ISR, advances `runtime->hw_ptr` by `runtime->period_size` frames, and wakes any blocked `snd_pcm_read()` / `poll()` callers. The ALSA ring buffer is the generalization of our two-buffer design: `runtime->buffer_size` = N * `runtime->period_size`.

**ADSP `avs/` audio DMA driver:**

The AVS (Audio Value Streaming) driver on Qualcomm ADSP follows the same pattern: DMA descriptors are chained so that completing one descriptor automatically triggers the next (ping -> pong -> ping ...), and the ISR only needs to post a semaphore and update the `hw_ptr`-equivalent pointer. Cache coherency is handled by mapping DMA regions as `IOMMU_CACHE` (coherent) during `iommu_map()`.

**Key production code pointer:**

```c
/* linux/sound/core/pcm_lib.c, simplified */
void snd_pcm_period_elapsed(struct snd_pcm_substream *substream)
{
    struct snd_pcm_runtime *runtime = substream->runtime;
    /* Advance hw_ptr by one period */
    runtime->hw_ptr_interrupt += runtime->period_size;
    runtime->hw_ptr_interrupt %= runtime->buffer_size;
    /* Wake blocked read/write/poll */
    wake_up(&runtime->sleep);
    wake_up(&runtime->tsleep);
}
```

`hw_ptr` is the DMA pointer (updated by hardware/ISR). `appl_ptr` is the application pointer (updated by `snd_pcm_lib_read`). The difference `hw_ptr - appl_ptr` is the number of captured-but-unread frames. When this exceeds `buffer_size`, an xrun (`SNDRV_PCM_STATE_XRUN`) is declared.
