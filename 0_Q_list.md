# DSP Firmware Algorithmic Questions — Master Index

All questions are derived from real production code in this ADSP firmware repository.
Each question has a dedicated `<N>_<topic>_qna.md` file with full diagrams, worked examples, and annotated C + Python solutions.

---

## Quick Navigation by Category

| Category | Questions |
|----------|-----------|
| [BITWISE](#bitwise) | Q2, Q5, Q7, Q15, Q16, Q17 |
| [Queues](#queues) | Q1, Q3, Q18 |
| [Circular / Ring Buffer](#circular--ring-buffer) | Q14, Q19 |
| [Trees](#trees) | Q8, Q20 |
| [OS / Kernel](#os--kernel) | Q7, Q12, Q21, Q22 |
| [Hash](#hash) | Q6, Q13, Q23 |
| [Other Data Structures](#other-data-structures) | Q11, Q24, Q25 |
| [Matrix / Vector / 2D Ops](#matrix--vector--2d-ops) | Q4, Q9, Q10, Q26, Q27 |
| [Dynamic Programming](#dynamic-programming) | Q28, Q29 |
| [Backtracking](#backtracking) | Q30 |

---

## BITWISE

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q2 | Medium | Bit Reversal of N-bit Integer | `performance/dspperfapp/src/android/fft.c` | Extract LSB, build reversed result; O(n) loop vs O(log n) mask trick |
| Q5 | Medium | Bit-Packed Boolean Vector Encode/Decode | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | bit `i` → word `i/32`, position `i%32`; 8× memory saving for WiFi presence vectors |
| Q7 | Medium | Priority Bitmask Scheduler — Find Worst Thread | `core/kernel/qurt/kernel/src/scheduler_256_c_bitmask.c` | 256-level priority bitmask, CTZ/CLZ for O(1) highest-priority lookup |
| Q15 | Medium | 64-bit Packet Header Bit-Field Packing/Unpacking | `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` | Pack 4 fields (len=32b, flags=16b, num_bufs=8b, seq_no=8b) into one uint64; shift + mask |
| Q16 | Hard | CRC-32 Polynomial Computation | `platform/zlib/src/crc32.c` | Polynomial GF(2) division; shift-register model; 256-entry lookup table; 4-at-a-time optimization |
| Q17 | Easy | Power-of-2 Alignment: ALIGN_UP, IS_ALIGNED, IS_POWER_OF_2 | `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` | `(x+N-1)&~(N-1)`, `n&(n-1)==0`, fill-bits trick for NEXT_POWER_OF_2 |

---

## Queues

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q1 | Medium | Bounded Priority Queue (Top-K with Replacement) | `qsh_algorithms/odp/pkg/src/sns_odp_s2a_priority_queue.c` | Fixed-capacity sorted array; replace minimum when new > min; O(k) insert; O(log k) with min-heap |
| Q3 | Medium | Linked-List Message Queue with Free Pool | `performance/sysmon/utils/sysmon_queue.c` | Two singly-linked lists (free + active); alloc pops free head, appends to active tail; pop removes active head |
| Q18 | Hard | CPU-DSP Ring Buffer with No-Wrap Packet Constraint | `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` | Packets must NOT straddle end of buffer; write SKIP header + wrap to 0; separate read/write state cache lines |

---

## Circular / Ring Buffer

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q14 | Medium | Circular Buffer with Symmetric Hamming Window | `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c` | `(head+i)%N` logical→physical; half-window storage `coeff[i<N/2 ? i : N-1-i]`; pre-FFT windowing |
| Q19 | Medium | Lock-Free SPSC Ring Buffer with Head/Tail | Audio DMA pattern in `avs/` | Power-of-2 mask `& (N-1)` for fast wrap; monotonically increasing indices; acquire/release memory order |

---

## Trees

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q8 | Hard | Huffman Tree Build with Min-Heap | `platform/zlib/src/trees.c` — `build_tree()`, `pqdownheap()` | Bottom-up: extract 2 minima, combine, re-insert; pqdownheap sift-down with "hole" optimization; DEFLATE 15-bit cap |
| Q20 | Hard | Build Canonical Huffman Decode Table from Bit-Lengths | `platform/zlib/src/inftrees.c` — `inflate_table()` | Top-down: count[] → first_code[] → sorted symbols → flat decode table indexed by first N bits of bitstream |

---

## OS / Kernel

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q7 | Medium | Priority Bitmask Scheduler | `core/kernel/qurt/kernel/src/scheduler_256_c_bitmask.c` | *(also listed under BITWISE)* CTZ finds highest-priority ready thread in O(1) |
| Q12 | Medium | Memory Pool with LIFO Free List + ABA Problem | `core/kernel/qurt/kernel/src/pool.c` | Singly-linked LIFO stack; O(1) alloc/free; lock-free CAS pop; ABA problem + tagged pointer fix |
| Q21 | Hard | Mutex from Scratch Using Compare-and-Swap | QURT `qurt_rmutex_t` pattern in `core/kernel/qurt/` | Spinlock (CAS loop); sleep mutex (yield + retry); recursive mutex (owner TID + depth count); priority inversion |
| Q22 | Hard | Hierarchical Timer Wheel | QURT timer infrastructure in `core/kernel/qurt/` | N buckets, bucket = (tick+delay)%N; cascade on wrap; O(1) insert + O(1) expiry; 5-level hierarchy for large ranges |

---

## Hash

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q6 | Hard | LZ77 Sliding-Window Hash String Matching (DEFLATE) | `platform/zlib/src/deflate.c` | `head[h]` = most recent position; `prev[p%W]` = chain; `UPDATE_HASH` rolling XOR; longest_match walks chain up to max_chain steps |
| Q13 | Hard | Rabin-Karp Rolling Hash Substring Search | `platform/zlib/src/deflate.c` | Polynomial rolling hash; slide = (hash - s[i]*BASE^(p-1))*BASE + s[i+p]; O(\|T\|) expected |
| Q23 | Medium | DJB2 Hash Table with Separate Chaining | `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` | `hash = hash*33 + c`; bucket = hash % num_buckets; collision chains; 10-level hierarchical DTB node lookup |

---

## Other Data Structures

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q11 | Easy–Med | Sort Array While Tracking Original Indices | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | Companion `idx[]` array; bubble sort (O(n²), n≤20 in production) vs merge/heap; used to rank clusters by visit count |
| Q24 | Medium | Intrusive Circular Doubly-Linked List | `core/pcie/mhi/inc/list.h` | Node embedded in user struct; `container_of` pointer arithmetic; circular sentinel head; O(1) insert/remove anywhere |
| Q25 | Hard | LRU Cache with O(1) Get/Put | `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` — phandle cache | Hash map (O(1) lookup) + doubly-linked list (recency order); move_to_front on get; evict tail on put when full |

---

## Matrix / Vector / 2D Ops

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q4 | Easy–Med | Centroid Convergence Check (Max-Diff of k×dims matrices) | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | `max |new[i][j] - old[i][j]|` across all elements; used as K-means stopping criterion |
| Q9 | Medium | Streaming 3rd-Order IIR Butterworth Filter | `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c` | Direct Form II Transposed; delay-line state `x_buf[3]`, `y_buf[3]`; 4 Butterworth coefficient sets at different cutoff frequencies |
| Q10 | Hard | Online K-Means Clustering with TF-IDF Features | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | TF-IDF = `visit[i] * log(total/count_i)`; assign to nearest centroid; online mean update; cosine similarity merge condition |
| Q26 | Medium | 3×3 Matrix Multiply + Matrix-Vector Multiply for IMU | `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` | Triple-loop O(n³); used for rotation matrix composition in sensor fusion; identity matrix; transpose = inverse for rotations |
| Q27 | Medium | Dot Product, Cross Product, Normalize, Orthogonal Projection Matrix | `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` | `P = I - u*u^T` removes gravity component from accelerometer; `v_perp = P*v`; right-hand rule for cross product |

---

## Dynamic Programming

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q28 | Hard | Viterbi Algorithm for HMM Sequence Decoding | `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` | DP trellis: `viterbi[s][t] = emission * max_{s'} (viterbi[s'][t-1] * transition)`; log-domain to prevent underflow; backpointer traceback |
| Q29 | Hard | Forward-Backward Algorithm for HMM State Posteriors | `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` — `ar_stochastic_sampler_top()` | Forward pass α[s][t] = emission × sum of α[s'][t-1]×A[s'][s]; stochastic backward sampling; contrast with Viterbi (marginal vs MAP) |

---

## Backtracking

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q30 | Hard | Enumerate All HMM State Sequences Above a Probability Threshold | Motivated by `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` | DFS on state lattice; prune when `partial_log_prob + max_remaining < threshold`; O(S^T) worst case, O(1) best case with tight threshold |

---

## Files Summary

```
0_Q_list.md                              ← this file (master index)
questions.md                             ← original question list (brief)

BITWISE:
  2_bit_reversal_qna.md
  5_bit_packed_vector_encode_decode_qna.md
  7_bitmask_scheduler_qna.md
  15_bit_field_packing_qna.md
  16_crc32_computation_qna.md
  17_alignment_power_of_2_qna.md

QUEUES:
  1_bounded_priority_queue_qna.md
  3_linked_list_queue_free_pool_qna.md
  18_cpu_dsp_ring_buffer_qna.md

CIRCULAR / RING BUFFER:
  14_circular_buffer_hamming_window_qna.md
  19_lock_free_ring_buffer_qna.md

TREES:
  8_huffman_tree_build_qna.md
  20_canonical_huffman_decode_table_qna.md

OS / KERNEL:
  12_memory_pool_lifo_qna.md
  21_mutex_from_scratch_qna.md
  22_timer_wheel_qna.md

HASH:
  6_lz77_sliding_window_hash_qna.md
  13_rabin_karp_rolling_hash_qna.md
  23_djb2_hash_table_chaining_qna.md

OTHER DATA STRUCTURES:
  11_sort_with_index_tracking_qna.md
  24_intrusive_doubly_linked_list_qna.md
  25_lru_cache_qna.md

MATRIX / VECTOR / 2D:
  4_centroid_max_diff_qna.md
  9_iir_butterworth_filter_qna.md
  10_kmeans_tfidf_qna.md
  26_matrix3_multiply_qna.md
  27_vector3_ops_projection_qna.md

DYNAMIC PROGRAMMING:
  28_viterbi_hmm_decoding_qna.md
  29_forward_backward_hmm_qna.md

BACKTRACKING:
  30_backtracking_state_enumeration_qna.md
```

---

## Difficulty Distribution

| Difficulty | Count | Questions |
|------------|-------|-----------|
| Easy | 1 | Q17 |
| Easy–Medium | 3 | Q4, Q11, Q19 |
| Medium | 10 | Q1, Q2, Q3, Q5, Q7, Q9, Q14, Q15, Q23, Q24, Q26, Q27 |
| Hard | 16 | Q6, Q8, Q10, Q12, Q13, Q16, Q18, Q20, Q21, Q22, Q25, Q28, Q29, Q30 |

---

## Learning Path (Recommended Order)

**Start here (foundations):**
Q17 → Q2 → Q15 → Q5 → Q11 → Q17 → Q24

**Data structures track:**
Q3 → Q1 → Q12 → Q19 → Q14 → Q18 → Q24 → Q25

**Algorithms track:**
Q4 → Q26 → Q27 → Q9 → Q10 → Q28 → Q29 → Q30

**Systems track:**
Q7 → Q12 → Q21 → Q22 → Q19 → Q18

**Compression track:**
Q2 → Q8 → Q20 → Q13 → Q6 → Q16

**ML/Signal track:**
Q9 → Q14 → Q10 → Q27 → Q26 → Q28 → Q29 → Q30
