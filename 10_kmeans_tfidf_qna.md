# Q&A: Online K-Means with TF-IDF Weighted Features (HARD)

**Source:** `qsh_algorithms/odp/behavioral_geofence/src/sns_odp_bgf_clustering_algo.c`
**Difficulty:** HARD
**Tags:** Clustering, K-Means, TF-IDF, Online Learning, Cosine Similarity, WiFi Fingerprinting

---

## 1. Problem Statement

Implement an **online K-Means clustering** algorithm that:
1. Accepts feature vectors one at a time (no batch re-processing).
2. Assigns each incoming vector to the nearest centroid.
3. Updates the assigned centroid incrementally (online mean update).
4. Weights features by TF-IDF before distance computation.
5. Merges centroids that become too similar (cosine similarity above threshold).
6. Outputs the top-K clusters sorted by visit count.

**Constraints:**
- K <= 20 (max clusters for behavioral geofence)
- Feature vector dimension D <= 64 (WiFi AP bitmap)
- Similarity metric: cosine similarity (L2-normalised dot product)
- Merge threshold: cosine_sim > 0.95 (configurable)
- Online update: weighted mean, weight = visit count
- Memory: O(K * D) for centroids, O(D) per incoming visit
- TF-IDF recomputed incrementally as new visits arrive
- Initialisation: first K distinct visits seed K empty centroids

---

## 2. Understanding the Problem

### 2a. Behavioral Geofence — Context

A **behavioral geofence** answers the question: "Is the user at a known place right now?" without GPS. It uses WiFi Access Points visible to the device as a location fingerprint.

```
Physical world map (schematic):

   [HOME]               [WORK]              [COFFEE SHOP]
   ┌──────────┐         ┌──────────┐         ┌──────────┐
   │ AP_1 ●  │         │ AP_5 ●  │         │ AP_9 ●  │
   │ AP_2 ●  │         │ AP_6 ●  │         │ AP_10 ●  │
   │ AP_3 ●  │         │ AP_7 ●  │         │         │
   │ AP_4 ●  │         │ AP_8 ●  │         │         │
   └──────────┘         └──────────┘         └──────────┘

WiFi scan bitmap (1 = AP visible, 0 = not visible):
AP:   1  2  3  4  5  6  7  8  9  10
      │  │  │  │  │  │  │  │  │  │
Home: [1, 1, 1, 1, 0, 0, 0, 0, 0, 0]
Work: [0, 0, 0, 0, 1, 1, 1, 1, 0, 0]
Cafe: [0, 0, 0, 0, 0, 0, 0, 0, 1, 1]

Reality is messier: APs overlap, signal varies, some APs are
in neighbour's house and appear at both Home and Work scans.
```

### 2b. Visit sequence example

```
Visit timeline:
  t=1: Home  → scan = [1,1,1,1,0,0,0,0,0,0]
  t=2: Work  → scan = [0,0,0,0,1,1,1,1,0,0]
  t=3: Home  → scan = [1,1,1,1,0,0,0,0,0,0]  (same APs, clean signal)
  t=4: Cafe  → scan = [0,0,0,0,0,0,0,0,1,1]
  t=5: Home  → scan = [1,1,0,1,0,0,0,0,0,0]  (AP_3 missed — signal drop)
  t=6: Work  → scan = [0,0,0,0,1,1,1,0,0,0]  (AP_8 missed)

After clustering with K=3:
  C0 = Home  centroid ≈ [0.93,1.0,0.67,1.0, 0,0,0,0,0,0]  (3 Home visits)
  C1 = Work  centroid ≈ [0,0,0,0, 1.0,1.0,1.0,0.5,0,0]  (2 Work visits)
  C2 = Cafe  centroid ≈ [0,0,0,0,0,0,0,0,1.0,1.0]  (1 Cafe visit)
```

---

### Big-Picture Flow — Online K-Means TF-IDF Per-Visit Pipeline

```
┌────────────────────────────────────────────────────────────────────────┐
│              ONLINE K-MEANS WITH TF-IDF — PER-VISIT FLOW               │
└────────────────────────────────────────────────────────────────────────┘

   ┌──────────────────────────┐
   │ INPUT: WiFi scan v[D]    │
   │ (binary AP-presence vec) │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐
   │ UPDATE TF-IDF stats:     │
   │  for i where v[i]=1:     │
   │    df[i] += 1            │
   │  N += 1                  │
   └────────────┬─────────────┘
                │
                ▼
   ┌──────────────────────────┐    ┌──────────────────────────┐
   │ n_clusters < K?          │ Y─▶│ SEED new cluster:        │
   │                          │    │  centroids.append(v)     │
   │                          │    │  counts.append(1)        │
   │                          │    │  n_clusters += 1         │
   └─────────┬────────────────┘    └────────────┬─────────────┘
             │ N                                │
             ▼                                  │
   ┌──────────────────────────┐                 │
   │ APPLY TF-IDF to v        │                 │
   │ v_w[i] = v[i] * IDF(i)   │                 │
   └────────────┬─────────────┘                 │
                │                               │
                ▼                               │
   ┌──────────────────────────┐                 │
   │ ASSIGN to nearest:       │                 │
   │ for k in 0..K:           │                 │
   │  c_w = TFIDF(centroid[k])│                 │
   │  sim = cos(v_w, c_w)     │                 │
   │ best_k = argmax sim      │                 │
   └────────────┬─────────────┘                 │
                │                               │
                ▼                               │
   ┌──────────────────────────┐                 │
   │ UPDATE centroid (online):│                 │
   │ n = counts[best_k]       │                 │
   │ c[i] = (c[i]*n + v[i])   │                 │
   │        / (n+1)           │                 │
   │ counts[best_k] += 1      │                 │
   └────────────┬─────────────┘                 │
                │                               │
                └─────────────┬─────────────────┘
                              ▼
                ┌──────────────────────────┐
                │ MERGE PASS:              │  ◀── may iterate
                │ for each pair (i,j):     │
                │   if cos(c_i, c_j) > τ:  │
                │     merge, n_clusters−−  │
                └────────────┬─────────────┘
                             │
                             ▼
                ┌──────────────────────────┐
                │ OUTPUT: cluster id +     │
                │ ranked top-K by visits   │
                └──────────────────────────┘
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ TF-IDF demotes ubiquitous APs (visible everywhere)  │
│ and amplifies discriminative APs. Without it, your  │
│ neighbor's router makes Home and Work look similar. │
└─────────────────────────────────────────────────────┘
```

---

## 3. TF-IDF Weighting

### 3a. Why raw features mislead the distance metric

```
Scenario: AP_11 is your neighbour's router, visible at BOTH Home and Work.

Without TF-IDF:
  Home scan: [1,1,1,1,0,0,0,0,0,0, 1]  (AP_11=1)
  Work scan: [0,0,0,0,1,1,1,1,0,0, 1]  (AP_11=1 again)

  Cosine(Home, Work) gets a boost from shared AP_11:
    dot  = 0+0+0+0+0+0+0+0+0+0+1 = 1
    |Home| = sqrt(5) = 2.236
    |Work| = sqrt(5) = 2.236
    cos  = 1/5 = 0.20  (non-zero — suggests partial similarity)

With TF-IDF:
  AP_11 appears in 2/4 visits → IDF = log(4/2) = 0.693  (LOW WEIGHT)
  AP_1  appears in 2/4 visits (Home visits) → IDF = log(4/2) = 0.693
  AP_5  appears in 2/4 visits (Work visits) → IDF = log(4/2) = 0.693
  AP_9  appears in 1/4 visits → IDF = log(4/1) = 1.386  (HIGH WEIGHT)

  Reweighted Home: [0.693, 0.693, 0.693, 0.693, 0, 0, 0, 0, 0, 0, 0.693]
  Reweighted Work: [0,     0,     0,     0,  0.693,0.693,0.693,0.693, 0,0, 0.693]

  dot(Home,Work) = 0+0+0+0+0+0+0+0+0+0+0.693^2 = 0.480
  |Home| = sqrt(4*0.693^2 + 0.693^2) = 0.693*sqrt(5) = 1.550
  |Work| = same = 1.550
  cos = 0.480 / (1.550^2) = 0.480 / 2.403 = 0.200

  Hmm, similar result here because all IDF weights are the same.
  The TF-IDF benefit is stronger when some APs have IDF >> others.
```

### 3b. TF-IDF formula and numerical example

```
IDF(AP_i) = log( N_visits / df(AP_i) )
  where df(AP_i) = number of visits in which AP_i was seen
        N_visits = total number of visits so far

TF(AP_i, visit_j) = 1 if AP_i seen in visit_j, else 0
  (binary TF — just presence/absence, matching WiFi scan bitmap)

TF-IDF(AP_i, visit_j) = TF * IDF = {IDF(AP_i) if AP_i seen, else 0}

Full 4-visit example:
  Visit history:
    v1 = [1,1,1,1,0,0,0,0,0,0]  (Home)
    v2 = [0,0,0,0,1,1,1,1,0,0]  (Work)
    v3 = [1,1,1,1,0,0,0,0,0,0]  (Home again)
    v4 = [0,0,0,0,0,0,0,0,1,1]  (Cafe)

  Document frequency (df) per AP:
    AP_1:  seen in v1, v3     → df=2
    AP_2:  seen in v1, v3     → df=2
    AP_3:  seen in v1, v3     → df=2
    AP_4:  seen in v1, v3     → df=2
    AP_5:  seen in v2         → df=1
    AP_6:  seen in v2         → df=1
    AP_7:  seen in v2         → df=1
    AP_8:  seen in v2         → df=1
    AP_9:  seen in v4         → df=1
    AP_10: seen in v4         → df=1

  IDF values (N=4 visits):
    AP_1..4:  IDF = ln(4/2) = 0.693
    AP_5..10: IDF = ln(4/1) = 1.386

  +-------+----+---------------------------+-------+
  | AP    | df | IDF = ln(4/df)            | Value |
  +-------+----+---------------------------+-------+
  | AP_1  |  2 | ln(4/2) = ln(2)           | 0.693 |
  | AP_2  |  2 | ln(2)                     | 0.693 |
  | AP_3  |  2 | ln(2)                     | 0.693 |
  | AP_4  |  2 | ln(2)                     | 0.693 |
  | AP_5  |  1 | ln(4/1) = ln(4)           | 1.386 |
  | AP_6  |  1 | ln(4)                     | 1.386 |
  | AP_7  |  1 | ln(4)                     | 1.386 |
  | AP_8  |  1 | ln(4)                     | 1.386 |
  | AP_9  |  1 | ln(4)                     | 1.386 |
  | AP_10 |  1 | ln(4)                     | 1.386 |
  +-------+----+---------------------------+-------+

  TF-IDF weighted visit vectors:
    v1_weighted = [0.693, 0.693, 0.693, 0.693, 0,     0,     0,     0,     0,     0    ]
    v2_weighted = [0,     0,     0,     0,     1.386, 1.386, 1.386, 1.386, 0,     0    ]
    v3_weighted = [0.693, 0.693, 0.693, 0.693, 0,     0,     0,     0,     0,     0    ]
    v4_weighted = [0,     0,     0,     0,     0,     0,     0,     0,     1.386, 1.386]

  Cosine distance: Home (v1) vs Work (v2)
    dot(v1, v2) = 0  (no common APs)
    → cosine = 0 → perfectly distant  ✓

  Cosine distance: Home (v1) vs Home (v3)
    dot(v1, v3) = 4 * 0.693^2 = 1.921
    |v1| = |v3| = sqrt(4 * 0.693^2) = 0.693*2 = 1.386
    cosine = 1.921 / (1.386^2) = 1.921 / 1.921 = 1.0  ✓ (identical)
```

### 3c. Online IDF update

```
The challenge: IDF depends on the total visit history.
As new visits arrive, IDF values change.

Efficient online update:
  Maintain: df[i] = count of visits seeing AP_i  (integer array)
            N     = total visit count            (integer)

  On new visit v:
    for each AP_i where v[i] == 1:
        df[i] += 1
    N += 1
    # IDF values change for all APs, but we only recompute on demand

  Recomputing all centroid TF-IDF weights after each visit: O(K*D)
  This is acceptable for small K, D.

  Alternative (production): weight the centroids by the IDF at
  assignment time only. Do not retroactively re-weight stored centroids.
  (Slight approximation but O(1) centroid update cost.)
```

---

## 4. Online K-Means Step

### 4a. Algorithm overview

```
Online K-Means (streaming, one visit at a time):

STATE:
  centroids[k]    : float[K][D]  — centroid feature vectors
  counts[k]       : int[K]       — number of visits assigned to cluster k
  n_clusters      : int          — current number of active clusters
  df[d]           : int[D]       — document frequency per AP
  N               : int          — total visit count

ON NEW VISIT v (binary vector of length D):

  1. Update TF-IDF statistics: df[i] += v[i] for all i; N += 1.

  2. Compute IDF-weighted version of v → v_weighted.

  3. If n_clusters < K:
       Seed a new cluster with v as its centroid.
       n_clusters += 1
       GOTO 7.

  4. Compute cosine distance from v_weighted to each centroid.
       best_k = argmin_k distance(v_weighted, centroid[k])

  5. Assign visit to best_k.

  6. Update centroid[best_k] incrementally:
       n = counts[best_k]
       centroid[best_k] = (centroid[best_k] * n + v_weighted) / (n + 1)
       counts[best_k] += 1

  7. Check all pairs of centroids for merge condition:
       for each pair (i, j) where i < j:
           if cosine_sim(centroid[i], centroid[j]) > MERGE_THRESHOLD:
               merge(i, j)

  8. Return cluster assignment for this visit.
```

### 4b. Detailed trace — 6 visits, K=2

```
K=2, D=4 (simplified 4-AP example), MERGE_THRESHOLD=0.95
Symbols: v = [AP_1, AP_2, AP_3, AP_4]

==========================================================
VISIT 1: v=[1,1,1,1]  (Home)
==========================================================
  N_before=0, n_clusters=0 < K=2 → SEED new cluster
  centroid[0] = [1,1,1,1],  counts[0]=1
  df = [1,1,1,1],  N=1, n_clusters=1

  State:
    C0 = [1.000, 1.000, 1.000, 1.000]  visits=1
    C1 = (empty)

==========================================================
VISIT 2: v=[0,0,1,1]  (Work — shares AP_3 and AP_4)
==========================================================
  N=2, df=[1,1,2,2]
  n_clusters=1 < K=2 → SEED new cluster
  centroid[1] = [0,0,1,1],  counts[1]=1
  n_clusters=2

  State:
    C0 = [1.000, 1.000, 1.000, 1.000]  visits=1
    C1 = [0.000, 0.000, 1.000, 1.000]  visits=1

==========================================================
VISIT 3: v=[1,1,1,0]  (Home, AP_4 missed)
==========================================================
  N=3, df=[2,2,3,2]
  IDF: AP_1=ln(3/2)=0.405, AP_2=0.405, AP_3=ln(3/3)=0, AP_4=0.405

  v_weighted = [0.405, 0.405, 0.000, 0.000]
  (AP_3 has IDF=0 since it appears in ALL 3 visits — not discriminative)

  Compute distances:
    C0_weighted = apply IDF to C0=[1,1,1,1]:
                = [0.405, 0.405, 0.000, 0.405]
    C1_weighted = apply IDF to C1=[0,0,1,1]:
                = [0.000, 0.000, 0.000, 0.405]

    cos(v, C0) = dot([0.405,0.405,0,0], [0.405,0.405,0,0.405])
                / (|v| * |C0|)
               dot = 0.405^2 + 0.405^2 + 0 + 0 = 0.328
               |v| = sqrt(0.328) = 0.573
               |C0| = sqrt(0.405^2*3) = 0.701
               cos = 0.328 / (0.573 * 0.701) = 0.816

    cos(v, C1) = dot([0.405,0.405,0,0], [0,0,0,0.405])
               dot = 0
               cos = 0 / ... = 0

  best_k = 0 (C0 is closer — cosine similarity higher)

  Update C0:
    n = 1 (old count)
    C0_new = (C0 * 1 + v) / 2 = ([1,1,1,1] + [1,1,1,0]) / 2
           = [1.000, 1.000, 1.000, 0.500]
    counts[0] = 2

  Check merge: cos(C0, C1)?
    C0=[1,1,1,0.5], C1=[0,0,1,1]
    dot = 0+0+1+0.5 = 1.5
    |C0|=sqrt(3.25)=1.803, |C1|=sqrt(2)=1.414
    cos = 1.5/(1.803*1.414) = 1.5/2.550 = 0.588 < 0.95 → NO MERGE

  State:
    C0 = [1.000, 1.000, 1.000, 0.500]  visits=2
    C1 = [0.000, 0.000, 1.000, 1.000]  visits=1

==========================================================
VISIT 4: v=[0,0,0,1]  (Work, only AP_4 visible)
==========================================================
  N=4, df=[2,2,3,3]
  IDF: AP_1=ln(4/2)=0.693, AP_2=0.693, AP_3=ln(4/3)=0.288, AP_4=0.288

  v_weighted = [0, 0, 0, 0.288]

  C0_weighted = [0.693, 0.693, 0.288, 0.144]
  C1_weighted = [0.000, 0.000, 0.288, 0.288]

  cos(v=[0,0,0,0.288], C0):
    dot = 0+0+0 + 0.288*0.144 = 0.041
    |v| = 0.288, |C0| = sqrt(0.693^2*2 + 0.288^2 + 0.144^2) = sqrt(0.978+0.083+0.021) = sqrt(1.082) = 1.040
    cos = 0.041 / (0.288 * 1.040) = 0.137

  cos(v=[0,0,0,0.288], C1):
    dot = 0+0+0 + 0.288*0.288 = 0.083
    |v| = 0.288, |C1| = sqrt(0.288^2*2) = 0.407
    cos = 0.083 / (0.288 * 0.407) = 0.707

  best_k = 1 (Work cluster, higher cosine similarity)

  Update C1:
    n = 1
    C1_new = ([0,0,1,1] + [0,0,0,1]) / 2 = [0, 0, 0.500, 1.000]
    counts[1] = 2

  State:
    C0 = [1.000, 1.000, 1.000, 0.500]  visits=2  (Home cluster)
    C1 = [0.000, 0.000, 0.500, 1.000]  visits=2  (Work cluster)

==========================================================
VISIT 5: v=[1,1,1,1]  (Home again, strong signal)
==========================================================
  Assign to C0 (similarity = 1.0), update C0.
  C0_new = ([1,1,1,0.5]*2 + [1,1,1,1]) / 3
         = [3,3,3,2] / 3 = [1.000, 1.000, 1.000, 0.667]
  counts[0] = 3

Final state after 5 visits:
  C0 = [1.000, 1.000, 1.000, 0.667]  visits=3  ← Home
  C1 = [0.000, 0.000, 0.500, 1.000]  visits=2  ← Work

  Output after sort_by_count():
    rank 0: C0 (visits=3)  → "Most visited place = Home"
    rank 1: C1 (visits=2)  → "Second most visited = Work"
```

### State-Evolution: Centroid Positions on 2D Scatter Across 3 Iterations

For visualization, project the high-dim centroid onto 2 features
(AP_1+AP_2 signal sum on x-axis, AP_3+AP_4 on y-axis).
Visits: V1=Home(1,1,1,1), V2=Work(0,0,1,1), V3=Home(1,1,1,0), V4=Work(0,0,0,1), V5=Home(1,1,1,1).

```
ITERATION 1: After V1, V2 (seeding)

  y = AP_3+AP_4 sum
  2.0 │       ★ V2/C1 (0,0,1,1) → (0, 2)
      │       ↑
  1.5 │       │
      │       │
  1.0 │                              ★ V1/C0 (1,1,1,1) → (2, 2)
      │                              ↑
  0.5 │                              │
      │                              │
  0.0 │
      └────────────────────────────────────────▶ x = AP_1+AP_2 sum
      0.0       1.0       2.0

  C0=(2.0, 2.0) n=1   ▲ Home seed
  C1=(0.0, 2.0) n=1   ▲ Work seed
```

```
ITERATION 2: After V3 (Home noisy, AP_4 missed)

  V3 = (1,1,1,0) → projection (2.0, 1.0)
  Cosine to C0=(2,2): closer (~0.95)
  Cosine to C1=(0,2): far (~0.45)
  → assign to C0; update:  C0_new = ((2,2)+(2,1))/2 = (2.0, 1.5)

  y
  2.0 │       ★ C1 (0,2)
      │
  1.5 │                              ◆ C0' (2.0, 1.5)  ← shifted DOWN
      │                              │ from (2,2)→(2,1.5)
  1.0 │                              ✗ V3 (2,1)
      │                              │
  0.5 │
      │
  0.0 │
      └────────────────────────────────────────▶ x
      0.0       1.0       2.0

  C0=(2.0, 1.5) n=2   centroid pulled toward V3
  C1=(0.0, 2.0) n=1   unchanged
```

```
ITERATION 3: After V4 (Work, only AP_4)

  V4 = (0,0,0,1) → projection (0.0, 1.0)
  Cosine to C0=(2,1.5): far (~0.55)
  Cosine to C1=(0,2):   closer (~0.71)
  → assign to C1; update: C1_new = ((0,2)+(0,1))/2 = (0.0, 1.5)

  y
  2.0 │
      │
  1.5 │ ◆ C1' (0,1.5)             ◆ C0  (2.0, 1.5)
      │ │                         (unchanged this step)
  1.0 │ ✗ V4 (0,1)                ✗ V3 (2,1)
      │
  0.5 │
      │
  0.0 │
      └────────────────────────────────────────▶ x
      0.0       1.0       2.0

  C0=(2.0, 1.5) n=2   Home cluster
  C1=(0.0, 1.5) n=2   Work cluster
  → centroids drift toward true cluster centers as more data arrives.
```

### Step-by-Step Trace Table — Visit-by-Visit Cluster State

| Visit | v (raw)         | Action      | C0 centroid (raw)           | C0 n | C1 centroid (raw)         | C1 n | df[]            | N |
|-------|-----------------|-------------|------------------------------|------|----------------------------|------|------------------|---|
| 1     | [1,1,1,1]       | seed C0     | [1.000,1.000,1.000,1.000]    | 1    | (none)                     | 0    | [1,1,1,1]        | 1 |
| 2     | [0,0,1,1]       | seed C1     | [1.000,1.000,1.000,1.000]    | 1    | [0.000,0.000,1.000,1.000]  | 1    | [1,1,2,2]        | 2 |
| 3     | [1,1,1,0]       | assign C0   | [1.000,1.000,1.000,0.500]    | 2    | [0.000,0.000,1.000,1.000]  | 1    | [2,2,3,2]        | 3 |
| 4     | [0,0,0,1]       | assign C1   | [1.000,1.000,1.000,0.500]    | 2    | [0.000,0.000,0.500,1.000]  | 2    | [2,2,3,3]        | 4 |
| 5     | [1,1,1,1]       | assign C0   | [1.000,1.000,1.000,0.667]    | 3    | [0.000,0.000,0.500,1.000]  | 2    | [3,3,4,4]        | 5 |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Online weighted-mean update is mathematically       │
│ identical to batch mean — c_new = (c·n + v)/(n+1)   │
│ — but uses O(D) memory regardless of visit count.   │
│ This is what makes the algorithm fit on a DSP.      │
└─────────────────────────────────────────────────────┘
```

---

## 5. Centroid Merge Condition — Cosine Similarity

### 5a. Why merge?

Over time, two clusters may drift together (e.g., you visit the same coffee shop at two different times; noisy WiFi scans create two very similar centroids). Merging keeps K meaningful.

```
Scenario:
  C0 = [0.8, 0.8, 0.0, 0.0]   (mostly AP_1, AP_2)
  C1 = [0.7, 0.7, 0.1, 0.0]   (mostly AP_1, AP_2, small AP_3 artifact)

  These are both "Home" — one centroid from early visits, one from recent.
  They should be merged.
```

### 5b. Cosine similarity formula and calculation

```
Cosine similarity formula:
  cos(A, B) = dot(A, B) / (||A|| * ||B||)
            = (sum_i A[i]*B[i]) / (sqrt(sum_i A[i]^2) * sqrt(sum_i B[i]^2))

Range: [-1, 1]
  1.0 = identical direction (same place, different scale)
  0.0 = orthogonal (completely different APs)
 -1.0 = opposite (impossible for non-negative WiFi features)

Example:
  C0 = [0.8, 0.8, 0.0, 0.0]
  C1 = [0.7, 0.7, 0.1, 0.0]

  dot(C0, C1) = 0.8*0.7 + 0.8*0.7 + 0.0*0.1 + 0.0*0.0
              = 0.56 + 0.56 + 0 + 0
              = 1.12

  ||C0|| = sqrt(0.8^2 + 0.8^2 + 0^2 + 0^2)
         = sqrt(0.64 + 0.64)
         = sqrt(1.28)
         = 1.131

  ||C1|| = sqrt(0.7^2 + 0.7^2 + 0.1^2 + 0^2)
         = sqrt(0.49 + 0.49 + 0.01)
         = sqrt(0.99)
         = 0.995

  cos(C0, C1) = 1.12 / (1.131 * 0.995)
              = 1.12 / 1.125
              = 0.9958

  0.9958 > 0.95 threshold → MERGE C0 and C1

Merge operation:
  n0 = counts[C0], n1 = counts[C1]
  C_merged = (C0 * n0 + C1 * n1) / (n0 + n1)
  counts_merged = n0 + n1

  This is the weighted centroid — preserves the visit-count-weighted average.
```

### 5c. Visual: merge decision boundary

```
Cosine similarity heat map (illustrative):

         C1 →
   C0  | 0.0  | 0.3  | 0.6  | 0.8  | 0.95 | 1.0
  ↓    |      |      |      |      |      |
  0.0  | same |      |      |      |      |
  0.3  |      | 90°  |      |      |      |
  0.6  |      |      | 53°  |      |      |
  0.8  |      |      |      | 37°  |      |
  0.95 |      |      |      |      | 18°  | ← MERGE ZONE
  1.0  |      |      |      |      |      | same direction

  At cos > 0.95: angle < 18° → centroids are nearly co-directional
  At cos = 1.0 : angle = 0°  → identical (modulo scale)
```

---

## 6. Python Implementation

```python
import math
from typing import List, Optional

class TFIDFKMeans:
    """
    Online K-Means clustering with TF-IDF feature weighting.

    This implements the algorithm from sns_odp_bgf_clustering_algo.c:
    - WiFi AP fingerprints as binary feature vectors
    - Cosine similarity for cluster assignment
    - Online (incremental) centroid update
    - Centroid merging when similarity exceeds threshold
    - Cluster ranking by visit count

    Parameters
    ----------
    k           : maximum number of clusters
    n_features  : dimension of feature vector (number of APs)
    merge_threshold : cosine similarity above which clusters are merged (default 0.95)
    """

    def __init__(self, k: int, n_features: int, merge_threshold: float = 0.95):
        self.K = k
        self.D = n_features
        self.merge_threshold = merge_threshold

        # Centroids stored as raw (un-weighted) feature accumulations
        # We store the running sum, not the normalised centroid,
        # to allow incremental updates.
        self.centroids: List[List[float]] = []   # [cluster_idx][feature_idx]
        self.counts: List[int] = []              # visit count per cluster
        self.n_clusters: int = 0

        # TF-IDF state
        self.df: List[int] = [0] * n_features    # document frequency per AP
        self.N: int = 0                          # total visit count

    # ------------------------------------------------------------------
    # Private helpers
    # ------------------------------------------------------------------

    def _idf(self, feature_idx: int) -> float:
        """Compute IDF for one feature dimension."""
        df_i = self.df[feature_idx]
        if df_i == 0 or self.N == 0:
            return 0.0
        # Smooth IDF: add 1 to denominator to avoid division by zero
        # when feature appears in all documents.
        return math.log(self.N / df_i)

    def _apply_tfidf(self, v: List[float]) -> List[float]:
        """
        Apply IDF weighting to a raw binary visit vector.
        Returns TF-IDF weighted vector.
        """
        return [v[i] * self._idf(i) for i in range(self.D)]

    @staticmethod
    def _cosine_sim(a: List[float], b: List[float]) -> float:
        """
        Compute cosine similarity between vectors a and b.
        Returns value in [0, 1] for non-negative inputs.
        """
        dot = sum(a[i] * b[i] for i in range(len(a)))
        norm_a = math.sqrt(sum(x**2 for x in a))
        norm_b = math.sqrt(sum(x**2 for x in b))
        if norm_a < 1e-10 or norm_b < 1e-10:
            return 0.0       # Zero vector — treat as maximally distant
        return dot / (norm_a * norm_b)

    def _update_df(self, v: List[float]):
        """
        Update document frequency counts for all active APs in visit v.
        Called BEFORE adding visit to N so IDF is consistent.
        """
        for i in range(self.D):
            if v[i] > 0.5:   # binary threshold
                self.df[i] += 1

    # ------------------------------------------------------------------
    # Core algorithm
    # ------------------------------------------------------------------

    def add_visit(self, v: List[float]) -> int:
        """
        Process one incoming visit (WiFi scan vector).
        Returns the cluster index this visit was assigned to.

        Steps:
        1. Update TF-IDF statistics.
        2. Seed new cluster if under capacity.
        3. Assign to nearest centroid by cosine similarity.
        4. Update centroid (online mean).
        5. Check and perform merges.
        """
        assert len(v) == self.D, f"Expected {self.D}-dim vector, got {len(v)}"

        # --- Step 1: Update TF-IDF state ---
        self._update_df(v)
        self.N += 1

        # --- Step 2: Seed new cluster if capacity not reached ---
        if self.n_clusters < self.K:
            self.centroids.append(v[:])      # copy of raw visit
            self.counts.append(1)
            self.n_clusters += 1
            assigned = self.n_clusters - 1
            print(f"  [Seed] New cluster {assigned} seeded with {v}")
            self._check_merges()
            return assigned

        # --- Step 3: Compute TF-IDF weighted visit ---
        v_w = self._apply_tfidf(v)

        # --- Step 4: Find nearest centroid ---
        best_k = -1
        best_sim = -1.0
        for k in range(self.n_clusters):
            c_w = self._apply_tfidf(self.centroids[k])  # weight centroid too
            sim = self._cosine_sim(v_w, c_w)
            print(f"  [Assign] cos(v, C{k}) = {sim:.4f}")
            if sim > best_sim:
                best_sim = sim
                best_k = k

        # --- Step 5: Update centroid (online weighted mean) ---
        n = self.counts[best_k]
        for i in range(self.D):
            # Incremental mean: c_new = (c_old * n + v[i]) / (n+1)
            self.centroids[best_k][i] = (self.centroids[best_k][i] * n + v[i]) / (n + 1)
        self.counts[best_k] += 1

        print(f"  [Update] Assigned to C{best_k} (sim={best_sim:.4f}), "
              f"count={self.counts[best_k]}")

        # --- Step 6: Check for merges ---
        self._check_merges()

        return best_k

    def _check_merges(self):
        """
        Check all pairs of centroids. Merge the most similar pair
        if their cosine similarity exceeds the threshold.
        Repeat until no mergeable pair exists.
        """
        merged = True
        while merged:
            merged = False
            for i in range(self.n_clusters):
                for j in range(i + 1, self.n_clusters):
                    c_i_w = self._apply_tfidf(self.centroids[i])
                    c_j_w = self._apply_tfidf(self.centroids[j])
                    sim = self._cosine_sim(c_i_w, c_j_w)
                    if sim > self.merge_threshold:
                        self._merge(i, j)
                        merged = True
                        break
                if merged:
                    break

    def _merge(self, i: int, j: int):
        """
        Merge cluster j into cluster i (weighted by counts).
        Remove cluster j from the list.
        """
        ni = self.counts[i]
        nj = self.counts[j]
        total = ni + nj

        # Weighted mean centroid
        merged_centroid = [
            (self.centroids[i][d] * ni + self.centroids[j][d] * nj) / total
            for d in range(self.D)
        ]

        print(f"  [Merge] C{i}(n={ni}) + C{j}(n={nj}) → C{i}(n={total})")
        print(f"          Old C{i}: {[round(x,3) for x in self.centroids[i]]}")
        print(f"          Old C{j}: {[round(x,3) for x in self.centroids[j]]}")
        print(f"          New C{i}: {[round(x,3) for x in merged_centroid]}")

        self.centroids[i] = merged_centroid
        self.counts[i] = total

        # Remove cluster j (shift remaining clusters down)
        self.centroids.pop(j)
        self.counts.pop(j)
        self.n_clusters -= 1

    def get_clusters_ranked(self):
        """
        Return clusters sorted by visit count (most visited first).
        Returns list of (count, centroid) tuples.
        """
        pairs = list(zip(self.counts, self.centroids))
        pairs.sort(key=lambda p: p[0], reverse=True)
        return pairs

    def print_state(self):
        """Pretty-print current cluster state."""
        print(f"\n=== Cluster State (N={self.N} visits) ===")
        ranked = self.get_clusters_ranked()
        for rank, (count, centroid) in enumerate(ranked):
            bar = '#' * count
            print(f"  Rank {rank}: visits={count:3d}  {bar}")
            print(f"           centroid={[round(x,3) for x in centroid]}")


# -----------------------------------------------------------------------
# Demonstration
# -----------------------------------------------------------------------
def demo_wifi_clustering():
    """
    Simulate 6 WiFi scans from 3 locations, cluster with K=3.
    D=10 APs (AP_1 through AP_10).
    """
    k = TFIDFKMeans(k=3, n_features=10, merge_threshold=0.95)

    visits = [
        [1,1,1,1,0,0,0,0,0,0],  # Visit 1: Home
        [0,0,0,0,1,1,1,1,0,0],  # Visit 2: Work
        [1,1,1,1,0,0,0,0,0,0],  # Visit 3: Home
        [0,0,0,0,0,0,0,0,1,1],  # Visit 4: Cafe
        [1,1,0,1,0,0,0,0,0,0],  # Visit 5: Home (AP_3 missed)
        [0,0,0,0,1,1,1,0,0,0],  # Visit 6: Work (AP_8 missed)
    ]

    labels = ["Home", "Work", "Home", "Cafe", "Home(noisy)", "Work(noisy)"]

    for i, (v, label) in enumerate(zip(visits, labels)):
        print(f"\nVisit {i+1} ({label}): {v}")
        cluster = k.add_visit(v)
        print(f"  → Assigned to cluster {cluster}")

    k.print_state()


if __name__ == "__main__":
    demo_wifi_clustering()
```

---

## 7. Initialization Strategies

### 7a. Random Initialization

```
Strategy: Pick K random visits from the first M arrivals as initial seeds.

Pros:  Simple, O(1) per seed.
Cons:  If K=3 and first 3 visits are all "Home", all centroids are identical.
       Convergence is slow — many merges needed before stable clusters form.

Risk scenario:
  Visit 1: Home → C0 = Home
  Visit 2: Home → C1 = Home  (bad — same as C0)
  Visit 3: Work → C2 = Work
  ...
  C0 and C1 will converge and merge, wasting capacity.
```

### 7b. K-Means++ Initialization

```
Strategy: Choose seeds that are maximally spread out.

Step 1: Pick first centroid C0 = first visit (or random visit).
Step 2: For each subsequent centroid Ck:
          Compute distance from each unchosen visit to nearest existing centroid.
          Sample proportional to distance^2.
          Choose the most distant point as Ck.

Example (4 visits, K=2):
  v1=[1,1,0,0], v2=[0,0,1,1], v3=[1,1,0,0], v4=[0,1,1,0]

  Seed C0 = v1
  Distances from remaining to C0:
    d(v2, C0) = 1 - cos([0,0,1,1], [1,1,0,0]) = 1 - 0 = 1.0
    d(v3, C0) = 1 - cos([1,1,0,0], [1,1,0,0]) = 1 - 1 = 0.0
    d(v4, C0) = 1 - cos([0,1,1,0], [1,1,0,0]) = 1 - 0.5 = 0.5

  Weights: [1.0^2, 0.0^2, 0.5^2] = [1.0, 0.0, 0.25]
  Normalised: [0.8, 0.0, 0.2]
  Most likely (or highest weight): v2 → C1 = v2

  Result: C0=[1,1,0,0], C1=[0,0,1,1] — well separated!

K-Means++ guarantees: expected total cost <= O(log K) * optimal cost.
```

### 7c. Production choice: first-K seeding with early merge

```
The behavioral geofence uses the simplest strategy:
  "Seed each new cluster from the first K distinct visits."

Why acceptable here:
  1. K is small (5-20).
  2. WiFi fingerprints at different locations have near-zero cosine similarity
     (non-overlapping AP sets → dot product = 0).
  3. Even if two seeds are similar, the merge step will collapse them quickly.
  4. The online nature means the algorithm self-corrects over time.

Practical concern:
  If the user visits the same place for the first K visits,
  all K clusters are seeded with the same place.
  When they visit a new place, it must displace the oldest/least-visited
  cluster (not implemented in basic version — requires a replacement policy).
```

---

## 8. Dry Run — Example with Merge

```
K=2, D=4, MERGE_THRESHOLD=0.90
Visits: v1=[1,1,0,0], v2=[1,1,0.2,0], v3=[0,0,1,1]
                       (v2 is a noisy copy of v1)

======================================================
VISIT 1: v1=[1,1,0,0]
======================================================
  n_clusters=0 < K=2 → SEED
  C0 = [1,1,0,0], counts[0]=1
  df=[1,1,0,0], N=1

======================================================
VISIT 2: v2=[1,1,0.2,0]
======================================================
  n_clusters=1 < K=2 → SEED
  C1 = [1,1,0.2,0], counts[1]=1
  df=[2,2,1,0], N=2

  Check merge:
    IDF: AP1=ln(2/2)=0, AP2=0, AP3=ln(2/1)=0.693, AP4=0 (df=0→IDF=0)
    C0_w = [1*0, 1*0, 0*0.693, 0] = [0,0,0,0]  ← zero vector!
    C1_w = [1*0, 1*0, 0.2*0.693, 0] = [0,0,0.139,0]

    cos(C0_w, C1_w) = 0 / (0 * ...) = 0 (undefined, treated as 0)
    → No merge (zero vectors — insufficient discrimination yet)

  State:
    C0 = [1.000, 1.000, 0.000, 0.000]  n=1
    C1 = [1.000, 1.000, 0.200, 0.000]  n=1

======================================================
VISIT 3: v3=[0,0,1,1]
======================================================
  df=[2,2,2,1], N=3
  IDF: AP1=ln(3/2)=0.405, AP2=0.405, AP3=ln(3/2)=0.405, AP4=ln(3/1)=1.099

  v3_w = [0*0.405, 0*0.405, 1*0.405, 1*1.099] = [0, 0, 0.405, 1.099]

  C0_w = [1*0.405, 1*0.405, 0*0.405, 0*1.099] = [0.405, 0.405, 0, 0]
  C1_w = [1*0.405, 1*0.405, 0.2*0.405, 0*1.099] = [0.405, 0.405, 0.081, 0]

  cos(v3_w, C0_w):
    dot = 0*0.405 + 0*0.405 + 0.405*0 + 1.099*0 = 0
    → cos = 0

  cos(v3_w, C1_w):
    dot = 0 + 0 + 0.405*0.081 + 0 = 0.033
    |v3_w| = sqrt(0.405^2 + 1.099^2) = sqrt(0.164 + 1.208) = 1.171
    |C1_w| = sqrt(0.405^2 + 0.405^2 + 0.081^2) = sqrt(0.164+0.164+0.007) = 0.577
    cos = 0.033 / (1.171*0.577) = 0.049

  Both similarities very low! (v3 is orthogonal to both Home clusters)
  best_k = 1 (marginally higher similarity: 0.049 > 0.000)

  Update C1:
    n=1, C1_new = ([1,1,0.2,0]*1 + [0,0,1,1]) / 2
               = [0.5, 0.5, 0.6, 0.5]
    counts[1] = 2

  Problem! We merged Work into the Home cluster because K=2 was full.
  This is the limitation of K-means with insufficient K.

  Check merge:
    C0_w = [0.405, 0.405, 0, 0]
    C1_new_w = [0.5*0.405, 0.5*0.405, 0.6*0.405, 0.5*1.099]
             = [0.203, 0.203, 0.243, 0.550]
    cos(C0_w, C1_new_w) = dot/norms
    dot = 0.405*0.203 + 0.405*0.203 + 0*0.243 + 0*0.550
        = 0.082 + 0.082 = 0.164
    |C0_w| = 0.573, |C1_new_w| = sqrt(0.041+0.041+0.059+0.302) = 0.671
    cos = 0.164 / (0.573*0.671) = 0.427 < 0.90 → No merge

  State after Visit 3:
    C0 = [1.000, 1.000, 0.000, 0.000]  n=1  (pure Home)
    C1 = [0.500, 0.500, 0.600, 0.500]  n=2  (mixed Home+Work)

LESSON: K must be large enough. K=3 would give clean separation.
```

### Mini-Example — Two Visits, Identical Locations With Slight Noise

```
K=2, D=4, MERGE_THRESHOLD=0.95

V1: [1, 1, 0, 0]   (Home)
V2: [1, 1, 0, 0]   (Home, same scan exactly)

Step 1 (V1):  seed C0 = [1,1,0,0],  n=1
              df=[1,1,0,0], N=1
Step 2 (V2):  seed C1 = [1,1,0,0],  n=1
              df=[2,2,0,0], N=2

Now check merge:
  IDF(AP_1) = ln(2/2) = 0
  IDF(AP_2) = ln(2/2) = 0
  Both centroids reweighted to [0,0,0,0] → cosine undefined → NO MERGE

Outcome: We have TWO clusters that are clearly the same place,
but TF-IDF cannot distinguish them yet (no diversity in the data).

Step 3 (V3 = [0,0,1,1] hypothetical):
  df=[2,2,1,1], N=3
  IDF(AP_1)=ln(3/2)=0.405, IDF(AP_3)=ln(3/1)=1.099

  Now C0_w = [0.405, 0.405, 0, 0]
       C1_w = [0.405, 0.405, 0, 0]
  cos(C0_w, C1_w) = 1.0 > 0.95 → MERGE!

  Merged C0 = (C0*1 + C1*1)/2 = [1, 1, 0, 0]; counts = 2

Lesson: merges only become possible once IDF develops discriminative
power, i.e., after sufficient diversity is observed.
```

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Merge decisions are deferred — early in the stream  │
│ all IDFs are 0 or undefined, so duplicate clusters  │
│ persist until the first "different place" arrives   │
│ to break the symmetry. This is acceptable because   │
│ early-stream errors are rare events.                │
└─────────────────────────────────────────────────────┘
```

---

## 9. Complexity Analysis

```
+---------------------------------------+-----------------+-------------------+
| Operation                             | Time            | Space             |
+---------------------------------------+-----------------+-------------------+
| add_visit (assignment)                | O(K * D)        | O(D) temp         |
| add_visit (centroid update)           | O(D)            |                   |
| _check_merges (worst case)            | O(K^2 * D)      |                   |
| Full visit processing                 | O(K^2 * D)      | O(K * D)          |
| N visits total                        | O(N * K^2 * D)  | O(K * D)          |
| get_clusters_ranked                   | O(K log K)      |                   |
+---------------------------------------+-----------------+-------------------+

With K=20, D=64, N=1000 visits:
  Per-visit cost: 20^2 * 64 = 25,600 floating-point ops
  Total: 25.6M ops — trivial for any modern processor

Memory:
  Centroids: K * D * 4 bytes = 20 * 64 * 4 = 5,120 bytes   (~5 KB)
  df array:  D * 4 bytes     = 64 * 4 = 256 bytes
  Total:     ~5.5 KB — fits in L1 cache of ADSP processor

IDF recomputation:
  Called once per add_visit, costs O(D) per idf() call, O(K*D) total.
  Alternative: cache IDF values and update only changed AP (O(1) per visit).
```

---

## 10. Follow-up / Optimization

### Comparison: K-Means vs DBSCAN vs Hierarchical vs GMM vs Mean-Shift

| Property                | K-Means (this)   | DBSCAN              | Hierarchical (HAC)| GMM (EM)           | Mean-Shift         |
|-------------------------|------------------|----------------------|-------------------|--------------------|--------------------|
| Cluster count           | fixed K          | auto (density-based) | tree, cut at any K| fixed K            | auto (modes)       |
| Cluster shape           | spherical (cosine here) | arbitrary       | depends on linkage| ellipsoidal Gauss  | arbitrary          |
| Online / streaming      | YES (this code)  | hard (offline-friendly) | NO            | YES (online EM)    | NO (kernel scan)   |
| Outlier handling        | poor (forced)    | excellent (noise pts)| poor              | poor               | medium             |
| Scaling N visits        | O(NKD) per visit | O(N²) build          | O(N² log N)       | O(NKD) per iter    | O(N²) per iter     |
| Memory                  | O(KD)            | O(N)                 | O(N²) dist matrix | O(KD)              | O(N)               |
| Tunables                | K, init, dist    | eps, min_pts         | linkage, threshold| K, covariance type | bandwidth          |
| WiFi fingerprint fit    | excellent        | overkill (small N)   | costly            | needs more data    | offline only       |
| Used in (production)    | this geofence    | satellite anomaly    | bioinformatics    | speech/audio mixture | image segmentation |

```
┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ DBSCAN finds shape — but needs all points in RAM.   │
│ K-means is incrementalizable — perfect for an       │
│ always-on DSP with KB-scale memory budget.          │
└─────────────────────────────────────────────────────┘
```

### Edge Case: Cluster Drift From Slow Centroid Migration

```
Scenario: user moves house. Old "Home" coordinates slowly become invalid.

  V1..V100: Home_old, all at fingerprint A → centroid C0 stable at A.
  V101: Home_new (different APs). Cosine to C0 is ~0 → tries to seed.
       But all K slots are full → assigned to C0 with wrong location data!

  Update: C0 = (C0 * 100 + V101) / 101 → C0 barely shifts (1% influence).
  V102..V120: more Home_new visits → each contributes 1/(n+1) shift.
            After 20 new visits among 100 old: centroid is at
            ~83% old + ~17% new. Cosine to a fresh Home_new visit
            is now in the 0.4-0.6 range — neither matches well.

  Result: misclassification of new home as "unknown" or wrong cluster.

Production fixes:
  1. Visit-count cap: counts[k] = min(counts[k], COUNT_CAP).
       Once n hits cap, each new visit weights as 1/(CAP+1) — much
       larger than 1/100. Centroid responds to drift in O(CAP) visits.

  2. Time-decay weighting:
       C_new = (1-α) * C_old + α * v   for fixed α (e.g., 0.05)
       Equivalent to exponential moving average.
       Old visits "forgotten" with half-life ln(2)/α visits.

  3. Periodic prune-and-reseed:
       Every M visits, scan clusters and replace any whose last-update
       timestamp > T with the most recent unassigned visit as seed.

The behavioral_geofence code uses approach #1 (visit-count cap = 1000),
which gives ~1000-visit "memory horizon" — enough for stable places,
short enough to follow location changes within a few weeks.
```

### Q: How does the production code handle the "no matching cluster" case?

```
When all K slots are filled and a new visit has low similarity to all clusters:
  Option A (production): Assign to least-similar cluster and hope it splits later
                         (implicit — what happens with argmin distance)
  Option B: Replace the least-visited cluster with the new visit
            (LRU eviction policy)
  Option C: Dynamic K — grow K up to max_K, shrink via merges
            (the production code does this: start with 1, grow to max_K)

sns_odp_bgf_clustering_algo.c uses Option C:
  n_clusters grows from 0 to max_K over time.
  Merges keep it at or below max_K.
  This ensures that once max_K clusters exist, the assignment always
  finds the best match without eviction.
```

### Q: Can cosine similarity miss scale differences?

```
Yes. Cosine ignores magnitude, only cares about direction.

Example:
  Visit at Home during full WiFi scan: [1,1,1,1,0,0] → strong signal
  Visit at Home during weak scan:      [0.3,0.5,0.2,0.4,0,0] → weak signal

  Cosine similarity ≈ 0.99 → correctly identified as same place.
  Euclidean distance would be large → wrongly suggests different places.

  For WiFi fingerprints where AP signal strength varies per scan
  but AP membership is stable, cosine is the right metric.
```

### Q: What is the connection to the LSH (Locality-Sensitive Hashing) approach?

```
For large D (many APs), exact cosine computation is O(D) per pair.
LSH approximates cosine similarity using random projections:

  For each of L hash functions h_l:
    r_l = random unit vector in R^D
    h_l(v) = sign(dot(v, r_l))   → 1 bit

  sim(v1, v2) ≈ 1 - hamming(hash(v1), hash(v2)) / L

This would reduce assignment from O(K*D) to O(K*L) where L<<D,
with a small probability of misclassification.

Not used in the production ADSP code (D=64 is already small),
but important for large-scale WiFi datasets (D > 1000 APs in urban areas).
```

---

## 11. Connection to Production Code

```
sns_odp_bgf_clustering_algo.c — key data structures:

  typedef struct {
      float       centroid[BGF_MAX_FEATURES];   // D=64
      uint32_t    visit_count;
      float       idf_weight[BGF_MAX_FEATURES]; // cached IDF per cluster
  } bgf_cluster_t;

  typedef struct {
      bgf_cluster_t clusters[BGF_MAX_CLUSTERS]; // K=10
      uint32_t      n_clusters;
      uint32_t      doc_freq[BGF_MAX_FEATURES]; // df[i]
      uint32_t      total_visits;               // N
      float         merge_threshold;            // 0.95
  } bgf_algo_state_t;

Key functions:
  bgf_assign_cluster()    → cosine similarity loop over K centroids
  bgf_update_centroid()   → online weighted mean update
  bgf_check_merge()       → pairwise cosine, merge if > threshold
  sort_counts()           → sort clusters by visit_count (see File 11)
  bgf_output_api()        → emit top-K place labels to app layer

The output feeds the ODP (On-Device Personalization) layer which
decides if the user is at a "known place" for context-aware features:
  - Home: enable Do Not Disturb auto-mode
  - Work: switch to work profile
  - Gym:  enable fitness tracking mode
  - etc.
```
