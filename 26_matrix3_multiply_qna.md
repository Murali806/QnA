# Q26 — 3x3 Matrix Multiply, Matrix-Vector Multiply, and Identity Matrix

**Difficulty:** Medium
**Source:** `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` — `matrix3_multiply()`, `matrix3_mul_vector3()`, `matrix_identity()`
**Topic:** Linear algebra, rotation matrices, IMU sensor fusion, 3x3 matrix operations

---

## 1. Problem Statement

Implement the following 3x3 matrix operations:

```
matrix3_multiply(A, B, AB)     → AB = A × B           (matrix-matrix product)
matrix3_mul_vector3(M, v, r)   → r  = M × v           (matrix-vector product)
matrix_identity(M)             → M  = I (identity)
matrix3_transpose(A, T)        → T  = A^T
matrix3_determinant(A)         → scalar det(A)
```

### Constraints

- All matrices are 3x3 with `float` entries: `float M[3][3]`.
- All vectors are length-3 with `float` entries: `float v[3]`.
- The output matrix may NOT alias the input matrices (no in-place multiply).
- Operations must be correct for rotation matrices (orthogonal matrices where A^T = A^-1).

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────┐
│                  3x3 LINEAR ALGEBRA PIPELINE                 │
└──────────────────────────────────────────────────────────────┘

   sensor sample v        rotation matrix R       result
   (device frame)         (orientation)           (world frame)
   ┌─────────┐            ┌──────────┐            ┌─────────┐
   │ vx      │            │ r00 r01  │            │ wx      │
   │ vy      │ ─────▶     │ r10 r11  │ ─────▶     │ wy      │
   │ vz      │            │ r20 r21  │            │ wz      │
   └─────────┘            └──────────┘            └─────────┘
        │                       │                       │
        ▼                       ▼                       ▼
   matrix3_mul_vector3 ──── apply R ──────────▶ classifier

   ┌─────────┐  matrix3_   ┌─────────┐  matrix3_   ┌─────────┐
   │   R1    │ ─multiply─▶ │R2 x R1  │ ─multiply─▶ │R3 x R2..│
   └─────────┘             └─────────┘             └─────────┘
       composition of rotations  ────▶  cumulative orientation

   ┌────────────────────────────────────────────────────────┐
   │ INVARIANTS (rotation matrix):                          │
   │   R x R^T = I        det(R) = +1     |row_i| = 1       │
   │   row_i . row_j = 0 (i!=j)           orthonormal basis │
   └────────────────────────────────────────────────────────┘
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Matrix-matrix multiply is just nine independent     │
│ row-dot-column scalar reductions; no result cell    │
│ depends on any other, so the whole thing is         │
│ embarrassingly parallel.                            │
└─────────────────────────────────────────────────────┘

### Row-by-Column Dot Product Geometry

```
Computing AB[i][j] = (row i of A) . (column j of B)

      column j of B
      ┌─┐
      │ │ ◀── slide cursor j across columns 0..2
      │ │
      │ │
      └─┘
       │
       │  dot
       ▼
row i  ▶ ── ── ── ── ▶  AB[i][j]
of A   │              │
       │   ▲          │
       │   │ slide    │
       │   │ cursor i │
       │   │ down     │
       │  rows 0..2

EVOLUTION ACROSS THE 9 OUTPUT CELLS (column-major sweep):

      t=1     t=2     t=3     t=4     t=5     t=6     t=7     t=8     t=9
   ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
   │AB[00]│AB[01]│AB[02]│AB[10]│AB[11]│AB[12]│AB[20]│AB[21]│AB[22]│
   └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
   row0    row0    row0    row1    row1    row1    row2    row2    row2
   .col0   .col1   .col2   .col0   .col1   .col2   .col0   .col1   .col2

After all 9 cells:
   ┌──────────────┐    each cell required 3 muls + 2 adds
   │ AB[0][0..2]  │    9 cells x 3 muls = 27 muls total
   │ AB[1][0..2]  │    9 cells x 2 adds = 18 adds total
   │ AB[2][0..2]  │
   └──────────────┘
```

### What is a Matrix?

A matrix is a rectangular array of numbers. A 3x3 matrix has 3 rows and 3 columns:

```
M = | M[0][0]  M[0][1]  M[0][2] |   ← row 0
    | M[1][0]  M[1][1]  M[1][2] |   ← row 1
    | M[2][0]  M[2][1]  M[2][2] |   ← row 2
       col 0     col 1    col 2
```

### Matrix-Vector Multiply

Each result entry is the **dot product of one matrix row with the vector**:

```
M × v:
  r[0] = M[0][0]*v[0] + M[0][1]*v[1] + M[0][2]*v[2]  ← row 0 · v
  r[1] = M[1][0]*v[0] + M[1][1]*v[1] + M[1][2]*v[2]  ← row 1 · v
  r[2] = M[2][0]*v[0] + M[2][1]*v[1] + M[2][2]*v[2]  ← row 2 · v

Using index notation: r[i] = Σ_k  M[i][k] * v[k]
```

### Matrix-Matrix Multiply

Each result entry `AB[i][j]` is the **dot product of row i of A with column j of B**:

```
AB[i][j] = Σ_k  A[i][k] * B[k][j]    for k = 0, 1, 2

"Row i of A dotted with column j of B"
```

### Identity Matrix

The identity matrix I acts like the number 1: `I × M = M × I = M`.

```
I = | 1  0  0 |
    | 0  1  0 |
    | 0  0  1 |
```

### Rotation Matrices (Production Context)

A 3x3 rotation matrix R represents a rigid-body rotation. Key properties:

```
R × R^T = I          (R transpose = R inverse)
det(R)  = +1         (pure rotation, no reflection)
Each row and column is a unit vector
Rows are orthogonal to each other
```

The Qualcomm ADSP Activity Recognition (AR) algorithm tracks device orientation as R. When the device is physically rotated, two successive rotations combine as `R_combined = R2 × R1` (matrix multiply).

---

## 3. Visual Walkthrough

### A) Matrix-Vector Multiply

```
M = | 1  2  3 |        | x |        r[0] = 1*x + 2*y + 3*z
    | 4  5  6 |   ×    | y |   =    r[1] = 4*x + 5*y + 6*z
    | 7  8  9 |        | z |        r[2] = 7*x + 8*y + 9*z

Concrete: x=1, y=2, z=3
  r[0] = 1*1 + 2*2 + 3*3 = 1 + 4 + 9 = 14
  r[1] = 4*1 + 5*2 + 6*3 = 4 + 10 + 18 = 32
  r[2] = 7*1 + 8*2 + 9*3 = 7 + 16 + 27 = 50
```

### B) Matrix-Matrix Multiply Step-by-Step

```
A = | a  b  c |     B = | p  q  r |
    | d  e  f |         | s  t  u |
    | g  h  i |         | v  w  x |

AB[i][j] = row_i(A) · col_j(B):

  AB[0][0] = a*p + b*s + c*v    (row0·col0)
  AB[0][1] = a*q + b*t + c*w    (row0·col1)
  AB[0][2] = a*r + b*u + c*x    (row0·col2)
  AB[1][0] = d*p + e*s + f*v    (row1·col0)
  AB[1][1] = d*q + e*t + f*w    (row1·col1)
  AB[1][2] = d*r + e*u + f*x    (row1·col2)  ← highlighted below
  AB[2][0] = g*p + h*s + i*v
  AB[2][1] = g*q + h*t + i*w
  AB[2][2] = g*r + h*u + i*x

Focus on AB[1][2] = row 1 of A dotted with col 2 of B:
  row 1 of A:  [d, e, f]
  col 2 of B:  [r, u, x]
  AB[1][2]  = d*r + e*u + f*x
```

### C) Identity × B = B

```
A = I = | 1 0 0 |     B = | 1 2 3 |
        | 0 1 0 |         | 4 5 6 |
        | 0 0 1 |         | 7 8 9 |

AB[0][0] = 1*1 + 0*4 + 0*7 = 1   (= B[0][0])
AB[0][1] = 1*2 + 0*5 + 0*8 = 2   (= B[0][1])
AB[1][1] = 0*2 + 1*5 + 0*8 = 5   (= B[1][1])
...
AB = B  ✓
```

### D) Rotation 90° Around Z-Axis

```
A rotation of +90° around the Z-axis maps:
  x-axis → y-axis
  y-axis → -x-axis
  z-axis → z-axis (unchanged)

Rotation matrix Rz(90°):
  Rz = | cos90  -sin90  0 |   =   | 0  -1  0 |
       | sin90   cos90  0 |       | 1   0  0 |
       | 0       0      1 |       | 0   0  1 |

Apply to x-axis unit vector [1, 0, 0]:
  r[0] = 0*1 + (-1)*0 + 0*0 = 0
  r[1] = 1*1 +   0*0 + 0*0 = 1
  r[2] = 0*1 +   0*0 + 1*0 = 0
  Result: [0, 1, 0]  ← y-axis  ✓

3D visualization:

       z
       ↑
       │
       │    y
       │   ↗  ← [1,0,0] rotated 90° around z becomes [0,1,0]
       │  /
       │ /
       └────────→ x
       [1,0,0] ──(Rz 90°)──► [0,1,0]

Apply Rz(90°) twice:
  Rz × Rz = Rz(180°):  [1,0,0] → [-1,0,0]  (x-axis flipped)
```

### E) Transpose

```
A = | 1  2  3 |         A^T = | 1  4  7 |
    | 4  5  6 |               | 2  5  8 |
    | 7  8  9 |               | 3  6  9 |

Rule: T[i][j] = A[j][i]   (rows become columns)
```

### F) Determinant by Cofactor Expansion (Row 0)

```
det(A) = A[0][0]*M00 - A[0][1]*M01 + A[0][2]*M02

where Mij is the 2x2 minor determinant obtained by deleting row i and col j:

M00 = det | A[1][1]  A[1][2] | = A[1][1]*A[2][2] - A[1][2]*A[2][1]
           | A[2][1]  A[2][2] |

M01 = det | A[1][0]  A[1][2] | = A[1][0]*A[2][2] - A[1][2]*A[2][0]
           | A[2][0]  A[2][2] |

M02 = det | A[1][0]  A[1][1] | = A[1][0]*A[2][1] - A[1][1]*A[2][0]
           | A[2][0]  A[2][1] |

For Rz(90°):
A = | 0  -1  0 |
    | 1   0  0 |
    | 0   0  1 |

M00 = 0*1 - 0*0 = 0
M01 = 1*1 - 0*0 = 1
M02 = 1*0 - 0*0 = 0
det = 0*(0) - (-1)*(1) + 0*(0) = 0 + 1 + 0 = 1  ✓ (rotation matrix)
```

---

## 4. Approach and Algorithm

### Step-by-Step Trace Table (3x3 multiply)

```
A = [[1,2,3],[4,5,6],[7,8,9]]    B = [[1,0,0],[0,1,0],[0,0,1]]
(B is the identity, so AB should equal A)

i  j  k    A[i][k]  B[k][j]   product   AB[i][j]_running
─  ─  ─    ───────  ───────   ───────   ────────────────
0  0  0      1        1         1            1
0  0  1      2        0         0            1
0  0  2      3        0         0            1   ◀ AB[0][0]=1
0  1  0      1        0         0            0
0  1  1      2        1         2            2
0  1  2      3        0         0            2   ◀ AB[0][1]=2
0  2  0      1        0         0            0
0  2  1      2        0         0            0
0  2  2      3        1         3            3   ◀ AB[0][2]=3
1  0  0      4        1         4            4
1  0  1      5        0         0            4
1  0  2      6        0         0            4   ◀ AB[1][0]=4
... (continues row by row)
2  2  2      9        1         9            9   ◀ AB[2][2]=9

Result: AB = A (since B = I).  27 muls, 18 adds total.
```

### Sequence: Cell Update Order in the 3x3 Grid

```
Triple-loop visits cells in row-major order:

    column:   0       1       2
  row 0:  ┌───┐ ──▶ ┌───┐ ──▶ ┌───┐
          │ 1 │     │ 2 │     │ 3 │
          └───┘     └───┘     └───┘
            │ wrap to next row
            ▼
  row 1:  ┌───┐ ──▶ ┌───┐ ──▶ ┌───┐
          │ 4 │     │ 5 │     │ 6 │
          └───┘     └───┘     └───┘
            │
            ▼
  row 2:  ┌───┐ ──▶ ┌───┐ ──▶ ┌───┐
          │ 7 │     │ 8 │     │ 9 │
          └───┘     └───┘     └───┘

Inside each cell: inner-k loop iterates 3 times (dot product reduction).
```

### Mini-Example: 2x2 viewed as Sub-problem of 3x3

```
A = | 1  2  0 |    B = | 5  6  0 |
    | 3  4  0 |        | 7  8  0 |
    | 0  0  1 |        | 0  0  1 |

Top-left 2x2 multiply embedded in 3x3:
  AB[0][0] = 1*5 + 2*7 + 0*0 = 19
  AB[0][1] = 1*6 + 2*8 + 0*0 = 22
  AB[1][0] = 3*5 + 4*7 + 0*0 = 43
  AB[1][1] = 3*6 + 4*8 + 0*0 = 50
  AB[2][2] = 0+0+1*1 = 1, all other 3rd-row/col cells are 0

AB = | 19  22  0 |
     | 43  50  0 |
     |  0   0  1 |
```

### Edge Case 1: Identity Matrix (Verification)

```
I * I = I  (must hold)

I = | 1 0 0 |
    | 0 1 0 |
    | 0 0 1 |

I*I[i][j] = sum_k I[i][k]*I[k][j]
          = I[i][i]*I[i][j]  (only k=i contributes since I[i][k]=0 for k!=i)
          = I[i][j]                                                ✓

Also: I * v = v for ANY v
  r[0] = 1*v[0] + 0*v[1] + 0*v[2] = v[0]
  r[1] = 0*v[0] + 1*v[1] + 0*v[2] = v[1]
  r[2] = 0*v[0] + 0*v[1] + 1*v[2] = v[2]                          ✓
```

### Edge Case 2: Rotation by 90 Degrees (Composition)

```
Rz(90) applied 4 times must give identity (full revolution):

  Rz(90)^1 = | 0 -1  0 |   Rz(90)^2 = | -1  0  0 |
             | 1  0  0 |               |  0 -1  0 |
             | 0  0  1 |               |  0  0  1 |

  Rz(90)^3 = | 0  1  0 |   Rz(90)^4 = |  1  0  0 |
             |-1  0  0 |               |  0  1  0 | = I  ✓
             | 0  0  1 |               |  0  0  1 |

Step-by-step compose Rz^2 from Rz * Rz:
  Rz^2[0][0] = 0*0 + (-1)*1 + 0*0 = -1
  Rz^2[0][1] = 0*(-1) + (-1)*0 + 0*0 = 0
  Rz^2[1][0] = 1*0 + 0*1 + 0*0 = 0
  Rz^2[1][1] = 1*(-1) + 0*0 + 0*0 = -1
```

### Edge Case 3: Transpose Properties

```
(A^T)^T = A          (transpose is involution)
(A*B)^T = B^T * A^T  (transpose of product reverses order)
(A^T)[i][j] = A[j][i]

Concrete check on A = [[1,2,3],[4,5,6],[7,8,9]]:
  A^T = [[1,4,7],[2,5,8],[3,6,9]]
  (A^T)^T = [[1,2,3],[4,5,6],[7,8,9]] = A  ✓

Symmetric matrix: A = A^T
  Example: | 1 2 3 |
           | 2 5 6 |
           | 3 6 9 |   (rows = columns)
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ For rotation matrices, transpose IS the inverse —   │
│ no Gaussian elimination needed. R^T undoes R in 9   │
│ swaps instead of an O(n^3) inversion.               │
└─────────────────────────────────────────────────────┘

### Comparison: 3x3 Multiply Implementation Strategies

```
┌─────────────────┬──────────┬──────────────┬──────────────┐
│ APPROACH        │ MULS     │ BEST FOR     │ TRADEOFF     │
├─────────────────┼──────────┼──────────────┼──────────────┤
│ Triple loop     │ 27       │ n=3, fixed   │ Simple,      │
│ (naive)         │          │ size, embed  │ cache-warm   │
├─────────────────┼──────────┼──────────────┼──────────────┤
│ Strassen        │ 7 mat    │ n>=64        │ Recursion    │
│ recursion       │ recursive│ large dense  │ overhead;    │
│                 │ (per     │              │ numerical    │
│                 │ level)   │              │ stability    │
│                 │          │              │ slightly off │
├─────────────────┼──────────┼──────────────┼──────────────┤
│ SIMD            │ 27 muls  │ Hexagon DSP, │ Needs        │
│ (vdmpy/HVX,     │ but in 3 │ ARM Neon,    │ aligned data;│
│  Neon, AVX)     │ vec ops  │ x86 AVX      │ portability  │
├─────────────────┼──────────┼──────────────┼──────────────┤
│ cuBLAS / GPU    │ k*n^3    │ n>>1024,     │ Launch       │
│                 │ blocked  │ batches of   │ latency      │
│                 │ on tiles │ matrices     │ kills 3x3    │
└─────────────────┴──────────┴──────────────┴──────────────┘

Rule of thumb at n=3: triple loop wins. At n=64: SIMD wins.
At n=512: Strassen recursion + tile SIMD wins. At n>2048: GPU wins.
```

### Triple Nested Loop (Naive O(n^3))

```
for i in 0..2:
    for j in 0..2:
        AB[i][j] = 0
        for k in 0..2:
            AB[i][j] += A[i][k] * B[k][j]
```

For n=3 this is exactly 27 multiplications and 18 additions — fixed cost. No complexity concerns at 3x3.

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <math.h>    /* sqrtf */
#include <string.h>  /* memset */

/* ---- Identity matrix ---- */

void matrix_identity(float M[3][3]) {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            M[i][j] = (i == j) ? 1.0f : 0.0f;  /* 1 on diagonal, 0 elsewhere */
}

/* ---- Matrix-vector multiply: r = M * v ---- */

void matrix3_mul_vector3(const float M[3][3], const float v[3], float r[3]) {
    for (int i = 0; i < 3; i++) {
        r[i] = 0.0f;
        for (int k = 0; k < 3; k++) {
            r[i] += M[i][k] * v[k];   /* dot product: row i of M with v */
        }
    }
}

/* ---- Matrix-matrix multiply: AB = A * B  (AB must not alias A or B) ---- */

void matrix3_multiply(const float A[3][3], const float B[3][3], float AB[3][3]) {
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            AB[i][j] = 0.0f;
            for (int k = 0; k < 3; k++) {
                AB[i][j] += A[i][k] * B[k][j];  /* row i of A · col j of B */
            }
        }
    }
}

/* ---- Transpose: T[i][j] = A[j][i] ---- */

void matrix3_transpose(const float A[3][3], float T[3][3]) {
    for (int i = 0; i < 3; i++)
        for (int j = 0; j < 3; j++)
            T[i][j] = A[j][i];  /* swap row and column indices */
}

/* ---- Determinant by cofactor expansion along row 0 ---- */

float matrix3_determinant(const float A[3][3]) {
    /* 2x2 minor for each cofactor along row 0 */
    float m00 = A[1][1]*A[2][2] - A[1][2]*A[2][1];
    float m01 = A[1][0]*A[2][2] - A[1][2]*A[2][0];
    float m02 = A[1][0]*A[2][1] - A[1][1]*A[2][0];
    /* Cofactor signs: + - + */
    return A[0][0]*m00 - A[0][1]*m01 + A[0][2]*m02;
}

/* ---- Helper: print 3x3 matrix ---- */

static void print_mat(const char *label, const float M[3][3]) {
    printf("%s:\n", label);
    for (int i = 0; i < 3; i++)
        printf("  [%6.2f  %6.2f  %6.2f]\n", M[i][0], M[i][1], M[i][2]);
}

/* ---- Demo ---- */

int main(void) {
    /* Identity test */
    float I[3][3];
    matrix_identity(I);
    print_mat("Identity", I);

    /* Rz(90 degrees) */
    float Rz[3][3] = {
        { 0.0f, -1.0f, 0.0f},
        { 1.0f,  0.0f, 0.0f},
        { 0.0f,  0.0f, 1.0f}
    };

    /* Rotate x-axis unit vector */
    float x_axis[3] = {1.0f, 0.0f, 0.0f};
    float result[3];
    matrix3_mul_vector3(Rz, x_axis, result);
    printf("Rz(90) * [1,0,0] = [%.1f, %.1f, %.1f]\n",
           result[0], result[1], result[2]);  /* [0, 1, 0] */

    /* Rz * Rz = Rz(180) */
    float Rz2[3][3];
    matrix3_multiply(Rz, Rz, Rz2);
    print_mat("Rz(90) * Rz(90) = Rz(180)", Rz2);

    /* Determinant of Rz = 1 */
    printf("det(Rz) = %.1f\n", matrix3_determinant(Rz));  /* 1.0 */

    /* Transpose: Rz^T = Rz^-1 */
    float RzT[3][3];
    matrix3_transpose(Rz, RzT);
    float RzRzT[3][3];
    matrix3_multiply(Rz, RzT, RzRzT);
    print_mat("Rz * Rz^T (should be I)", RzRzT);

    return 0;
}
```

### Python

```python
import math

def matrix_identity() -> list:
    """Return a 3x3 identity matrix as a list-of-lists."""
    return [[1.0 if i == j else 0.0 for j in range(3)] for i in range(3)]

def matrix3_multiply(A: list, B: list) -> list:
    """AB[i][j] = sum_k A[i][k] * B[k][j]  — naive O(27) for 3x3."""
    AB = [[0.0]*3 for _ in range(3)]
    for i in range(3):
        for j in range(3):
            for k in range(3):
                AB[i][j] += A[i][k] * B[k][j]  # row i of A · col j of B
    return AB

def matrix3_mul_vector3(M: list, v: list) -> list:
    """r[i] = sum_k M[i][k] * v[k]  — matrix-vector product."""
    return [sum(M[i][k] * v[k] for k in range(3)) for i in range(3)]

def matrix3_transpose(A: list) -> list:
    """T[i][j] = A[j][i]."""
    return [[A[j][i] for j in range(3)] for i in range(3)]

def matrix3_determinant(A: list) -> float:
    """Cofactor expansion along row 0."""
    # 2x2 minor determinants
    m00 = A[1][1]*A[2][2] - A[1][2]*A[2][1]
    m01 = A[1][0]*A[2][2] - A[1][2]*A[2][0]
    m02 = A[1][0]*A[2][1] - A[1][1]*A[2][0]
    return A[0][0]*m00 - A[0][1]*m01 + A[0][2]*m02   # signs: + - +

def print_mat(label: str, M: list) -> None:
    print(f"{label}:")
    for row in M:
        print("  [" + "  ".join(f"{x:6.2f}" for x in row) + "]")

# ---- Demo ----
if __name__ == "__main__":
    I = matrix_identity()
    print_mat("Identity", I)

    # Rz(90 degrees): cos90=0, sin90=1
    Rz = [
        [ 0.0, -1.0, 0.0],
        [ 1.0,  0.0, 0.0],
        [ 0.0,  0.0, 1.0],
    ]

    # Rotate x-axis
    x_axis = [1.0, 0.0, 0.0]
    r = matrix3_mul_vector3(Rz, x_axis)
    print(f"Rz(90) * [1,0,0] = {[round(x,1) for x in r]}")  # [0.0, 1.0, 0.0]

    # Rz * Rz = Rz(180)
    Rz2 = matrix3_multiply(Rz, Rz)
    print_mat("Rz(90)^2 = Rz(180)", Rz2)

    # det(Rz) should be 1
    print(f"det(Rz) = {matrix3_determinant(Rz):.1f}")   # 1.0

    # Rz * Rz^T should be I (orthogonality)
    RzT   = matrix3_transpose(Rz)
    RzRzT = matrix3_multiply(Rz, RzT)
    print_mat("Rz * Rz^T (should be I)", RzRzT)

    # Concrete matrix-vector with M=[[1,2,3],[4,5,6],[7,8,9]], v=[1,2,3]
    M = [[1,2,3],[4,5,6],[7,8,9]]
    v = [1, 2, 3]
    print(f"M*v = {matrix3_mul_vector3(M, v)}")  # [14, 32, 50]
```

---

## 6. Dry Run with Diagrams

### Example 1: Identity × B = B

```
A = I, B = [[1,2,3],[4,5,6],[7,8,9]]

AB[0][0] = 1*1 + 0*4 + 0*7 = 1
AB[0][1] = 1*2 + 0*5 + 0*8 = 2
AB[0][2] = 1*3 + 0*6 + 0*9 = 3
AB[1][0] = 0*1 + 1*4 + 0*7 = 4
AB[1][1] = 0*2 + 1*5 + 0*8 = 5
AB[1][2] = 0*3 + 1*6 + 0*9 = 6
AB[2][0] = 0*1 + 0*4 + 1*7 = 7
AB[2][1] = 0*2 + 0*5 + 1*8 = 8
AB[2][2] = 0*3 + 0*6 + 1*9 = 9

AB = [[1,2,3],[4,5,6],[7,8,9]] = B  ✓
```

### Example 2: Rz(90°) × Rz(90°) = Rz(180°)

```
Rz = [[0,-1,0],[1,0,0],[0,0,1]]

Rz^2[0][0] = 0*0 + (-1)*1 + 0*0 = -1
Rz^2[0][1] = 0*(-1) + (-1)*0 + 0*0 = 0
Rz^2[1][0] = 1*0 + 0*1 + 0*0 = 0
Rz^2[1][1] = 1*(-1) + 0*0 + 0*0 = -1
Rz^2[2][2] = 0*0 + 0*0 + 1*1 = 1

Rz^2 = [[-1, 0, 0],    ← Rz(180°): x→-x, y→-y, z unchanged  ✓
         [ 0,-1, 0],
         [ 0, 0, 1]]
```

### Example 3: Verify R × R^T = I

```
Rz   = [[0,-1,0],[1,0,0],[0,0,1]]
Rz^T = [[0,1,0],[-1,0,0],[0,0,1]]

RzRzT[0][0] = 0*0 + (-1)*(-1) + 0*0 = 1
RzRzT[0][1] = 0*1 + (-1)*0   + 0*0 = 0
RzRzT[1][1] = 1*1 + 0*0      + 0*0 = 1
RzRzT[2][2] = 0*0 + 0*0      + 1*1 = 1

RzRzT = I  ✓  (confirms Rz is a valid rotation matrix)
```

---

## 7. Complexity Analysis

| Operation            | Time    | Multiplications | Additions |
|----------------------|---------|-----------------|-----------|
| matrix_identity      | O(9)    | 0               | 0         |
| matrix3_mul_vector3  | O(9)    | 9               | 6         |
| matrix3_multiply     | O(27)   | 27              | 18        |
| matrix3_transpose    | O(9)    | 0               | 0         |
| matrix3_determinant  | O(12)   | 12              | 5         |

All operations are O(1) in the complexity-theory sense (fixed 3x3 size). For n×n matrices:

| Algorithm  | Time           | Notes                                      |
|------------|----------------|--------------------------------------------|
| Naive      | O(n^3)         | Standard, simple, good cache behavior      |
| Strassen   | O(n^2.807)     | Fewer multiplications, more additions      |
| Coppersmith-Winograd | O(n^2.373) | Theoretical only, impractical constant |

**At what n does Strassen become faster in practice?**

Strassen requires 7 recursive multiplications but ~18 extra additions per level, plus significant implementation overhead. In practice:

```
Typical crossover: n ≈ 64 to 256 (depending on hardware)
At n=3:   Naive is faster (Strassen overhead dominates)
At n=64:  Strassen may save ~20% wall time
At n=512: Strassen clearly wins (~35% improvement)
```

For sensor fusion (3x3), naive is always optimal.

---

## 8. Follow-up / Optimization

### SIMD Optimization (Production ADSP)

The Hexagon DSP has SIMD vector units. A 3x3 matrix multiply can be expressed as 3 vector dot products using `vdmpy` (vector dual multiply-add). This reduces loop overhead and can compute all 9 results in ~10 cycles instead of ~81 for scalar code.

### Fused Multiply-Add (FMA)

On ARM/Hexagon with FMA instructions:

```c
AB[i][j] = fmaf(A[i][0], B[0][j], 
           fmaf(A[i][1], B[1][j], 
                A[i][2] * B[k][j]));
```

FMA computes `a*b + c` in one instruction with a single rounding, improving both speed and numerical precision.

### Fixed-Point Representation

For embedded systems without an FPU (floating-point unit), rotation matrices can be stored as Q15 (16-bit fixed-point, range [-1, 1]). Each multiply-add uses integer SIMD. The ADSP Activity Recognition algorithm can optionally run in fixed-point for power efficiency.

### Quaternion vs. Rotation Matrix

| Property         | Rotation Matrix (3x3) | Quaternion (4 values) |
|------------------|----------------------|----------------------|
| Storage          | 9 floats             | 4 floats             |
| Composition      | 27 muls (mat×mat)    | 16 muls (quat×quat)  |
| Apply to vector  | 9 muls               | ~30 muls (slower)    |
| Gimbal lock      | No                   | No                   |
| Renormalization  | Gram-Schmidt (heavy) | 1 normalize (light)  |
| Interpolation    | Hard                 | SLERP (easy)         |

**Rule of thumb:** Use quaternions for storing and composing orientations; convert to rotation matrix only when you need to apply the rotation to many vectors (matrix-vector is cheaper than quat-vec for large batches).

---

## 9. Connection to Production Code

In `sns_ar_algo_math_util.h`, the verbatim production code:

```c
void matrix3_multiply(float a[3][3], float b[3][3], float ab[3][3]) {
    for(int i = 0; i < 3; i++)
        for(int j = 0; j < 3; j++) {
            ab[i][j] = 0;
            for(int k = 0; k < 3; k++)
                ab[i][j] += a[i][k] * b[k][j];
        }
}
```

**Design rationale:**

- The Activity Recognition algorithm maintains a **world-to-device rotation matrix** R that is updated each time the IMU reports a new orientation estimate (typically at 100 Hz).
- Each sensor sample (accelerometer, gyroscope) is a 3-vector in device coordinates; it is rotated to world coordinates via `matrix3_mul_vector3(R, sample, world_sample)` before the activity classifier processes it.
- Two successive rotation updates combine as `R_new = R_delta × R_old`, computed with `matrix3_multiply`.
- The identity matrix is used as the initial state: no rotation (device-frame = world-frame at startup).
- The determinant check `|det(R) - 1| < epsilon` is used as a sanity test to detect numerical drift (after many multiplications, floating-point errors accumulate and R drifts away from being a pure rotation matrix). When drift is detected, the matrix is **renormalized** using Gram-Schmidt orthogonalization to restore the rotation-matrix invariants.
