# DSP Firmware Algorithmic Questions — Master Index

All questions are derived from real production code in this ADSP firmware repository.
Each question has a dedicated `<N>_<topic>_qna.md` file with full diagrams, worked examples, and annotated C + Python solutions.

---

## Quick Navigation by Category

| Category | Questions |
|----------|-----------|
| [BITWISE](#bitwise) | Q2, Q5, Q7, Q15, Q16, Q17, Q31, Q32, Q33 |
| [Queues](#queues) | Q1, Q3, Q18, Q34, Q35 |
| [Circular / Ring Buffer](#circular--ring-buffer) | Q14, Q19, Q36 |
| [Trees](#trees) | Q8, Q20, Q37, Q38 |
| [OS / Kernel](#os--kernel) | Q7, Q12, Q21, Q22, Q39, Q40, Q41, Q42 |
| [Hash](#hash) | Q6, Q13, Q23, Q43, Q44 |
| [Other Data Structures](#other-data-structures) | Q11, Q24, Q25, Q45, Q46, Q47 |
| [Matrix / Vector / 2D Ops](#matrix--vector--2d-ops) | Q4, Q9, Q10, Q26, Q27, Q48, Q49, Q50, Q51 |
| [Signal Processing / Compression](#signal-processing--compression) | Q52, Q53 |
| [Dynamic Programming](#dynamic-programming) | Q28, Q29, Q54, Q55 |
| [Backtracking / Graph](#backtracking--graph) | Q30, Q56, Q57 |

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
| Q31 | Medium | Linux Bitmap: Find N Consecutive Zero Bits | Linux `lib/bitmap.c` — `bitmap_find_next_zero_area()` | Scan word-at-a-time; mask partial words at boundaries; O(n/64) scan; used in buddy allocator hugepage alignment |
| Q32 | Easy | Binary Descriptor Hamming Distance via Popcount | OpenCV `modules/features2d/src/orb.cpp` — `HammingLUT` | XOR the two 256-bit BRIEF vectors, count set bits with `__builtin_popcountll`; 4× faster than byte loop; used in ORB/BRIEF matching |
| Q33 | Medium | Network Byte-Order Swap: bswap32/bswap64 + SIMD | Linux `include/linux/swab.h`; ARM `REV`/`REV16` instructions | Detect endianness at compile time; `__builtin_bswap32`; SIMD `vrev64q_u8` for bulk swap; used in network packet parsing and ADSP IPC headers |

---

## Queues

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q1 | Medium | Bounded Priority Queue (Top-K with Replacement) | `qsh_algorithms/odp/pkg/src/sns_odp_s2a_priority_queue.c` | Fixed-capacity sorted array; replace minimum when new > min; O(k) insert; O(log k) with min-heap |
| Q3 | Medium | Linked-List Message Queue with Free Pool | `performance/sysmon/utils/sysmon_queue.c` | Two singly-linked lists (free + active); alloc pops free head, appends to active tail; pop removes active head |
| Q18 | Hard | CPU-DSP Ring Buffer with No-Wrap Packet Constraint | `platform/fastrpc_dspqueue/inc/dspqueue_shared.h` | Packets must NOT straddle end of buffer; write SKIP header + wrap to 0; separate read/write state cache lines |
| Q34 | Hard | Linux `kfifo` SPSC Lockless Queue | Linux `include/linux/kfifo.h` — `kfifo_put`/`kfifo_get` | Power-of-2 mask `& (size-1)` for wrap; `smp_wmb`/`smp_rmb` barriers between index update and data write; no lock needed for single producer/consumer |
| Q35 | Hard | Michael-Scott Lock-Free MPMC Queue | Meta Folly `folly/MPMCQueue.h`; Maged Michael 1996 paper | Two CAS: swing `tail->next`, then advance `tail`; dequeue swings `head`; ABA prevented by counted pointer or hazard pointer; used in Meta's high-throughput task queues |

---

## Circular / Ring Buffer

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q14 | Medium | Circular Buffer with Symmetric Hamming Window | `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c` | `(head+i)%N` logical→physical; half-window storage `coeff[i<N/2 ? i : N-1-i]`; pre-FFT windowing |
| Q19 | Medium | Lock-Free SPSC Ring Buffer with Head/Tail | Audio DMA pattern in `avs/` | Power-of-2 mask `& (N-1)` for fast wrap; monotonically increasing indices; acquire/release memory order |
| Q36 | Hard | ALSA Audio DMA Ping-Pong (Double-Buffer) | Linux `sound/core/pcm_lib.c` — `snd_pcm_period_elapsed()` | ISR flips `runtime->hw_ptr` by one period; coherent DMA mapping (`dma_alloc_coherent`); period vs buffer size; CPU cache-bypass required; no lock in ISR |

---

## Trees

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q8 | Hard | Huffman Tree Build with Min-Heap | `platform/zlib/src/trees.c` — `build_tree()`, `pqdownheap()` | Bottom-up: extract 2 minima, combine, re-insert; pqdownheap sift-down with "hole" optimization; DEFLATE 15-bit cap |
| Q20 | Hard | Build Canonical Huffman Decode Table from Bit-Lengths | `platform/zlib/src/inftrees.c` — `inflate_table()` | Top-down: count[] → first_code[] → sorted symbols → flat decode table indexed by first N bits of bitstream |
| Q37 | Hard | Linux Red-Black Tree Rebalance after Insertion | Linux `lib/rbtree.c` — `rb_insert_color()` | 4 cases: uncle red (recolor+rise), uncle black LL/LR/RL/RR (rotate+recolor); O(log n) insert; used in CFS scheduler vmas and timers |
| Q38 | Medium | Trie for Tokenized Command Dispatch | Google Pigweed `pw_tokenizer/` — `TokenDatabase`; also Linux `net/ipv4/fib_trie.c` | Insert/search/prefix-match with `children[26]` or compact Patricia; O(L) lookup vs O(L log n) BST; used in Pigweed for zero-overhead token → string lookup on embedded targets |

---

## OS / Kernel

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q7 | Medium | Priority Bitmask Scheduler | `core/kernel/qurt/kernel/src/scheduler_256_c_bitmask.c` | *(also listed under BITWISE)* CTZ finds highest-priority ready thread in O(1) |
| Q12 | Medium | Memory Pool with LIFO Free List + ABA Problem | `core/kernel/qurt/kernel/src/pool.c` | Singly-linked LIFO stack; O(1) alloc/free; lock-free CAS pop; ABA problem + tagged pointer fix |
| Q21 | Hard | Mutex from Scratch Using Compare-and-Swap | QURT `qurt_rmutex_t` pattern in `core/kernel/qurt/` | Spinlock (CAS loop); sleep mutex (yield + retry); recursive mutex (owner TID + depth count); priority inversion |
| Q22 | Hard | Hierarchical Timer Wheel | QURT timer infrastructure in `core/kernel/qurt/` | N buckets, bucket = (tick+delay)%N; cascade on wrap; O(1) insert + O(1) expiry; 5-level hierarchy for large ranges |
| Q39 | Hard | CFS Scheduler vruntime + pick_next_task | Linux `kernel/sched/fair.c` — `update_curr()`, `pick_next_task_fair()` | `vruntime += delta * NICE_0_LOAD / weight`; `rb_leftmost` fast path for O(1) pick; new task penalized with `min_vruntime`; bandwidth throttle via cfs_bandwidth |
| Q40 | Hard | RCU (Read-Copy-Update) Grace Period | Linux `kernel/rcu/tree.c` — `synchronize_rcu()`, `rcu_read_lock()` | Reader: `rcu_read_lock` = `preempt_disable`; writer: alloc new copy, publish with `rcu_assign_pointer`, call `synchronize_rcu` to wait for all pre-existing readers; quiescent states via scheduler context switch |
| Q41 | Hard | Linux Buddy Allocator — Split and Coalesce | Linux `mm/page_alloc.c` — `__find_buddy_pfn()`, `expand()` | XOR trick: `buddy_pfn = pfn ^ (1 << order)`; `expand()` splits a larger block by pushing lower halves to free lists; coalesce loop walks up orders; O(log max_order) alloc/free |
| Q42 | Medium | Seqlock: Reader-Writer with No Reader Starvation | Linux `include/linux/seqlock.h` — `read_seqbegin`/`read_seqretry` | Writer increments counter to odd before write, to even after; reader loops if start is odd or `end != start`; zero contention for readers; used in `jiffies`, `gettimeofday`, `x86 TSC` update |

---

## Hash

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q6 | Hard | LZ77 Sliding-Window Hash String Matching (DEFLATE) | `platform/zlib/src/deflate.c` | `head[h]` = most recent position; `prev[p%W]` = chain; `UPDATE_HASH` rolling XOR; longest_match walks chain up to max_chain steps |
| Q13 | Hard | Rabin-Karp Rolling Hash Substring Search | `platform/zlib/src/deflate.c` | Polynomial rolling hash; slide = (hash - s[i]*BASE^(p-1))*BASE + s[i+p]; O(\|T\|) expected |
| Q23 | Medium | DJB2 Hash Table with Separate Chaining | `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` | `hash = hash*33 + c`; bucket = hash % num_buckets; collision chains; 10-level hierarchical DTB node lookup |
| Q43 | Medium | FNV-1a Hash for Tokenized Logging | Google Pigweed `pw_tokenizer/hash.h` — `PW_TOKENIZER_65599_FIXED_LENGTH_STRING_TOKEN` | `hash = (hash ^ byte) * 0x01000193`; avalanche in 1 multiply vs DJB2's 2 ops; 32-bit and 64-bit variants; used in Pigweed compile-time token → hash for zero-overhead printf on embedded |
| Q44 | Hard | xxHash / MurmurHash3 — Avalanche Finalization | Meta Folly `folly/hash/Hash.h`; Google Abseil `absl/hash/`; RocksDB `util/hash.cc` | MurmurHash3: 4-byte block mixing with `rotl32` + multiply; finalization `fmix32` scrambles remaining bits; xxHash: 4-accumulator SIMD-friendly; collision resistant; non-cryptographic |

---

## Other Data Structures

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q11 | Easy–Med | Sort Array While Tracking Original Indices | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | Companion `idx[]` array; bubble sort (O(n²), n≤20 in production) vs merge/heap; used to rank clusters by visit count |
| Q24 | Medium | Intrusive Circular Doubly-Linked List | `core/pcie/mhi/inc/list.h` | Node embedded in user struct; `container_of` pointer arithmetic; circular sentinel head; O(1) insert/remove anywhere |
| Q25 | Hard | LRU Cache with O(1) Get/Put | `core/boot/DTBExtnLib/src/DTBExtnLib_node.c` — phandle cache | Hash map (O(1) lookup) + doubly-linked list (recency order); move_to_front on get; evict tail on put when full |
| Q45 | Hard | Linux XArray (Radix Tree) for Sparse Page Cache | Linux `lib/xarray.c` — `xa_store()`, `xa_load()`, `xa_find()` | 64-entry internal nodes; `xa_head` pointer distinguishes leaf/node/value; marks (dirty, writeback) at each level; replaces `radix_tree`; O(log₆₄ N) per op |
| Q46 | Hard | Skip List: Probabilistic Sorted Structure | Google LevelDB `db/skiplist.h` — `SkipList<Key,Comparator>` | Each node has 1..MAX_HEIGHT forward pointers; insert: find update[] array top-down, flip fair coin per level; O(log n) search/insert amortized; lock-free read via sequential consistency |
| Q47 | Medium | Intrusive Doubly-Linked List with Merge Sort | Linux `lib/list_sort.c` — `list_sort()` | In-place bottom-up merge; O(n log n) comparisons, O(1) extra memory; used for sorting VMA list, dentry children; merge preserves stability via `cmp` tiebreak |

---

## Matrix / Vector / 2D Ops

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q4 | Easy–Med | Centroid Convergence Check (Max-Diff of k×dims matrices) | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | `max |new[i][j] - old[i][j]|` across all elements; used as K-means stopping criterion |
| Q9 | Medium | Streaming 3rd-Order IIR Butterworth Filter | `ssc_algorithms/pedometer/algo/src/sns_pedometer_sensor_algo_island.c` | Direct Form II Transposed; delay-line state `x_buf[3]`, `y_buf[3]`; 4 Butterworth coefficient sets at different cutoff frequencies |
| Q10 | Hard | Online K-Means Clustering with TF-IDF Features | `qsh_algorithms/odp/behavioral_geofence/...clustering_algo.c` | TF-IDF = `visit[i] * log(total/count_i)`; assign to nearest centroid; online mean update; cosine similarity merge condition |
| Q26 | Medium | 3×3 Matrix Multiply + Matrix-Vector Multiply for IMU | `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` | Triple-loop O(n³); used for rotation matrix composition in sensor fusion; identity matrix; transpose = inverse for rotations |
| Q27 | Medium | Dot Product, Cross Product, Normalize, Orthogonal Projection Matrix | `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` | `P = I - u*u^T` removes gravity component from accelerometer; `v_perp = P*v`; right-hand rule for cross product |
| Q48 | Medium | Integral Image (Summed Area Table) for O(1) Rect Sum | OpenCV `modules/imgproc/src/integral.cpp` — `integral()` | `SAT[r][c] = img[r][c] + SAT[r-1][c] + SAT[r][c-1] - SAT[r-1][c-1]`; query: `A+D-B-C`; O(mn) build, O(1) query; used in Haar/HOG feature computation and tiled NMS |
| Q49 | Hard | im2col + GEMM Convolution | TFLite `tensorflow/lite/kernels/internal/optimized/im2col_utils.h`; Google XNNPACK | Reshape each (kH×kW×C_in) input patch to a column; stack = (OH×OW, kH×kW×C_in) matrix; single SGEMM replaces N nested loops; handle stride/padding as pointer arithmetic; 80–90% of inference FLOPs |
| Q50 | Medium | FAST Corner Detector — 16-Pixel Bresenham Circle | OpenCV `modules/features2d/src/fast.cpp` — `FAST_t()` | Test 4 cardinal pixels first (quick reject); then all 16 in circle; N=9 consecutive brighter/darker by threshold t; score = sum of absolute differences; used in ORB/SLAM front-end |
| Q51 | Hard | INT8 Symmetric Quantization + Requantize after GEMM | TFLite `tensorflow/lite/kernels/internal/quantization_util.h` | `scale = max_val / 127`; `q = round(x / scale)`; after int32 accumulate: `out = clamp(round(acc * multiplier >> shift), -128, 127)`; multiplier encoded as Q31 fixed-point; avoids float in inference hot path |

---

## Dynamic Programming

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q28 | Hard | Viterbi Algorithm for HMM Sequence Decoding | `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` | DP trellis: `viterbi[s][t] = emission * max_{s'} (viterbi[s'][t-1] * transition)`; log-domain to prevent underflow; backpointer traceback |
| Q29 | Hard | Forward-Backward Algorithm for HMM State Posteriors | `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` — `ar_stochastic_sampler_top()` | Forward pass α[s][t] = emission × sum of α[s'][t-1]×A[s'][s]; stochastic backward sampling; contrast with Viterbi (marginal vs MAP) |
| Q54 | Medium | Levenshtein Edit Distance with Traceback | Google Pigweed `pw_string/`; Linux `lib/string_helpers.c` edit hints | 2D DP `dp[i][j] = min(dp[i-1][j]+1, dp[i][j-1]+1, dp[i-1][j-1]+(a[i]!=b[j]))`; rolling-row O(min(m,n)) space; traceback for diff output; used in fuzzy CLI completion |
| Q55 | Hard | Beam Search Decoding for Seq2Seq / ASR | Meta wav2vec2 / Google TFLite ASR `tensorflow/lite/kernels/ctc_beam_search_decoder.cc` | Maintain top-K partial hypotheses sorted by log-prob; expand each with vocab × score; prune to K after each step; log-sum-exp for numeric stability; O(K·V·T) |

---

## Signal Processing / Compression

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q52 | Hard | FFT Radix-2 Cooley-Tukey (In-Place) | `performance/dspperfapp/src/android/fft.c`; ARM CMSIS-DSP `arm_cfft_radix2_q15.c` | Butterfly: `A' = A + W·B`, `B' = A − W·B`; bit-reversal permutation first; twiddle factor table; Q15 fixed-point overflow guard; SIMD vectorization with `vld1q_s16` |
| Q53 | Hard | LZ4 Block Compression — Hash-Based Fast Matching | Meta `lz4/lib/lz4.c` — `LZ4_compress_generic()` | 4-byte hash of current position → 16-bit offset table; compare 4 bytes at stored position; emit literal length + match offset as packed token; no tree build; O(n) with minimal branching; used in Android kernel, Facebook Zstandard |

---

## Backtracking / Graph

| Q# | Difficulty | Topic | Source File | Key Concept |
|----|-----------|-------|-------------|-------------|
| Q30 | Hard | Enumerate All HMM State Sequences Above a Probability Threshold | Motivated by `ssc_algorithms/activity_recognition/algo/src/sns_ar_algo_stage2_inference.c` | DFS on state lattice; prune when `partial_log_prob + max_remaining < threshold`; O(S^T) worst case, O(1) best case with tight threshold |
| Q56 | Medium | Topological Sort + Critical Path (DAG Scheduling) | Google Bazel `src/main/cpp/blaze_util.cc`; Linux `kernel/module/main.c` module load order | Kahn's algorithm: in-degree = 0 queue; O(V+E); critical path = longest path via DP on topological order; used in build systems, kernel module dependency resolution |
| Q57 | Hard | Graph Coloring for Register Allocation (Chaitin-Briggs) | LLVM `lib/CodeGen/RegAllocGreedy.cpp`; GCC `gcc/ira-color.cc` | Build interference graph (edge = two live ranges overlap); greedy color with k registers; spill node with lowest spill cost if k-colorable fails; coalesce copy-related nodes (George/Briggs); O(V²) coloring |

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
  31_bitmap_find_zero_area_qna.md        ← Linux bitmap, buddy hugepage alignment
  32_hamming_distance_popcount_qna.md    ← OpenCV ORB/BRIEF binary descriptor
  33_bswap_endian_simd_qna.md            ← Linux swab.h, ARM REV, NEON bulk swap

QUEUES:
  1_bounded_priority_queue_qna.md
  3_linked_list_queue_free_pool_qna.md
  18_cpu_dsp_ring_buffer_qna.md
  34_kfifo_spsc_lockless_qna.md          ← Linux kfifo, smp_wmb/rmb barriers
  35_michael_scott_mpmc_queue_qna.md     ← Meta Folly MPMCQueue, CAS, ABA

CIRCULAR / RING BUFFER:
  14_circular_buffer_hamming_window_qna.md
  19_lock_free_ring_buffer_qna.md
  36_dma_pingpong_audio_qna.md           ← Linux ALSA, dma_alloc_coherent, ISR period flip

TREES:
  8_huffman_tree_build_qna.md
  20_canonical_huffman_decode_table_qna.md
  37_rbtree_insert_rebalance_qna.md      ← Linux lib/rbtree.c, CFS, VMAs
  38_trie_tokenized_dispatch_qna.md      ← Google Pigweed pw_tokenizer, Linux FIB trie

OS / KERNEL:
  12_memory_pool_lifo_qna.md
  21_mutex_from_scratch_qna.md
  22_timer_wheel_qna.md
  39_cfs_vruntime_pick_next_qna.md       ← Linux CFS, kernel/sched/fair.c
  40_rcu_grace_period_qna.md             ← Linux RCU, synchronize_rcu, quiescent state
  41_buddy_allocator_qna.md              ← Linux mm/page_alloc.c, XOR buddy, coalesce
  42_seqlock_qna.md                      ← Linux seqlock, jiffies, TSC update

HASH:
  6_lz77_sliding_window_hash_qna.md
  13_rabin_karp_rolling_hash_qna.md
  23_djb2_hash_table_chaining_qna.md
  43_fnv1a_tokenized_logging_qna.md      ← Google Pigweed pw_tokenizer/hash.h
  44_xxhash_murmurhash3_qna.md           ← Meta Folly Hash.h, Google Abseil, RocksDB

OTHER DATA STRUCTURES:
  11_sort_with_index_tracking_qna.md
  24_intrusive_doubly_linked_list_qna.md
  25_lru_cache_qna.md
  45_xarray_radix_tree_qna.md            ← Linux lib/xarray.c, page cache
  46_skiplist_leveldb_qna.md             ← Google LevelDB db/skiplist.h
  47_list_merge_sort_qna.md              ← Linux lib/list_sort.c, VMA/dentry sort

MATRIX / VECTOR / 2D:
  4_centroid_max_diff_qna.md
  9_iir_butterworth_filter_qna.md
  10_kmeans_tfidf_qna.md
  26_matrix3_multiply_qna.md
  27_vector3_ops_projection_qna.md
  48_integral_image_sat_qna.md           ← OpenCV imgproc/integral, Haar/HOG
  49_im2col_gemm_convolution_qna.md      ← TFLite im2col_utils.h, XNNPACK
  50_fast_corner_detector_qna.md         ← OpenCV features2d/fast.cpp
  51_int8_quantization_inference_qna.md  ← TFLite quantization_util.h, Q31 multiplier

SIGNAL PROCESSING / COMPRESSION:
  52_fft_radix2_inplace_qna.md           ← ARM CMSIS-DSP, Q15 fixed-point, SIMD
  53_lz4_block_compress_qna.md           ← Meta lz4/lib/lz4.c, hash table, token format

DYNAMIC PROGRAMMING:
  28_viterbi_hmm_decoding_qna.md
  29_forward_backward_hmm_qna.md
  54_levenshtein_edit_distance_qna.md    ← Google Pigweed pw_string, Linux string_helpers
  55_beam_search_decoding_qna.md         ← Meta wav2vec2, TFLite CTC beam search

BACKTRACKING / GRAPH:
  30_backtracking_state_enumeration_qna.md
  56_topological_sort_critical_path_qna.md  ← Google Bazel, Linux module load order
  57_graph_coloring_register_alloc_qna.md   ← LLVM RegAllocGreedy, GCC ira-color
```

---

## Difficulty Distribution

| Difficulty | Count | Questions |
|------------|-------|-----------|
| Easy | 1 | Q17 |
| Easy–Medium | 3 | Q4, Q11, Q32 |
| Medium | 16 | Q1, Q2, Q3, Q5, Q7, Q9, Q14, Q15, Q23, Q24, Q26, Q27, Q33, Q38, Q42, Q43, Q47, Q48, Q50, Q54, Q56 |
| Hard | 37 | Q6, Q8, Q10, Q12, Q13, Q16, Q18, Q19, Q20, Q21, Q22, Q25, Q28, Q29, Q30, Q31, Q34, Q35, Q36, Q37, Q39, Q40, Q41, Q44, Q45, Q46, Q49, Q51, Q52, Q53, Q55, Q57 |

---

## Learning Path (Recommended Order)

**Start here (foundations):**
Q17 → Q2 → Q15 → Q5 → Q11 → Q32 → Q33

**Data structures track:**
Q3 → Q1 → Q12 → Q19 → Q14 → Q18 → Q24 → Q25 → Q46 → Q45 → Q47

**OS & Concurrency track:**
Q7 → Q12 → Q21 → Q22 → Q19 → Q18 → Q34 → Q35 → Q36 → Q39 → Q40 → Q41 → Q42

**Algorithms track:**
Q4 → Q26 → Q27 → Q9 → Q10 → Q28 → Q29 → Q54 → Q55 → Q30

**Compression track:**
Q2 → Q8 → Q20 → Q13 → Q6 → Q16 → Q53 → Q52

**Computer Vision / ML Inference track:**
Q9 → Q14 → Q48 → Q50 → Q49 → Q51 → Q10 → Q27 → Q26 → Q28 → Q29

**Systems / Compiler track:**
Q7 → Q41 → Q37 → Q39 → Q38 → Q43 → Q44 → Q56 → Q57

**Hash & String track:**
Q23 → Q13 → Q6 → Q43 → Q44 → Q54
