# Q27 — 3D Vector Ops: Dot Product, Cross Product, Normalize, Orthogonal Projection Matrix

**Difficulty:** Medium
**Source:** `ssc_algorithms/activity_recognition/algo/inc/sns_ar_algo_math_util.h` — `vector3_dot()`, `vector3_ortho_proj_mat()`, `vector3_norm()`
**Topic:** 3D vector math, sensor fusion, IMU gravity removal, projection geometry

---

## 1. Problem Statement

Implement the following 3D vector operations:

```
dot(a, b)            → float      scalar dot product
cross(a, b)          → float[3]   vector perpendicular to both a and b
norm(v)              → float      Euclidean magnitude
normalize(v)         → float[3]   unit vector in direction of v
ortho_proj_mat(u, P) → float[3][3]  projects out the component along u
```

### Constraints

- All vectors are length-3 arrays of `float`.
- `u` in `ortho_proj_mat` must be a unit vector (caller's responsibility).
- `normalize` should handle the zero-vector gracefully (return zero vector or signal error).
- Results of matrix operations follow the conventions of Q26 (row-major 3x3 float arrays).

---

## 2. Understanding the Problem from Scratch

### Big-Picture Flow

```
┌──────────────────────────────────────────────────────────────┐
│              3D VECTOR OPS PIPELINE (gravity removal)        │
└──────────────────────────────────────────────────────────────┘

  raw accel a               low-pass filtered g_raw
  ┌─────┐                   ┌─────┐
  │ ax  │ ─── lowpass ───▶  │ gx  │ ─── normalize ───▶ g_unit
  │ ay  │                   │ gy  │                    (|g_unit|=1)
  │ az  │                   │ gz  │
  └─────┘                   └─────┘                       │
     │                                                    ▼
     │                                            ┌────────────┐
     │                                            │ I - g g^T  │
     │                                            │ projection │
     │                                            │ matrix P   │
     │                                            └────────────┘
     │                                                    │
     │                       ┌──────────────┐             │
     └─────────── multiply ─▶│ a_linear =   │◀────────────┘
                             │   P * a      │
                             │ (gravity     │
                             │  removed)    │
                             └──────────────┘
                                    │
                                    ▼
                        activity classifier  (step / gesture)

Geometric decomposition of vector v:
       v = v_parallel  +  v_perpendicular
           (along u)      (in plane perp to u)

       v ●─────────▶
         │\\
         │ \\         <- v_perpendicular = P*v
         │  \\
       v_par
       (along u)
         │
         u (unit normal to plane)
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Dot product measures alignment (scalar);            │
│ cross product measures the area + normal (vector);  │
│ outer product u*u^T builds a rank-1 matrix that     │
│ projects ONTO the line spanned by u.                │
└─────────────────────────────────────────────────────┘

### Geometric Diagram: Dot Product as Projection Length

```
                  b
                  ▲
                 ╱│
                ╱ │
               ╱  │
              ╱   │       cos(theta) = (a . b) / (|a||b|)
             ╱θ   │
            ╱─────┴───── ▶ a   |a|=1 case:
           0                    a . b = |b| * cos(theta)
                                = signed length of b's
                                  shadow on the a-axis
```

### Geometric Diagram: Cross Product (Right-Hand Rule)

```
        a x b (thumb)
            ▲
            │
            │       Right hand:
            │         index finger -> a
            │         middle finger -> b
            │         thumb        -> a x b
            │
            │  ┌─── b
            │ ╱
            │╱
            ●─────▶ a
           (origin)

Magnitude: |a x b| = |a| * |b| * sin(theta)
                   = area of parallelogram spanned by a, b

Anti-commutative:   b x a = -(a x b)   (thumb flips direction)

If a is parallel to b: theta=0, sin(0)=0, so a x b = 0 vector.
```

### Geometric Diagram: Normalize (Unit Vector)

```
                 v = (3, 0, 4)        |v| = 5
                  ▲
                 ╱│
                ╱ │
              v╱  │
              ╱   │  ─── divide by |v| ──▶
             ╱    │
            ╱_____│
           0
                            normalize(v) = (0.6, 0, 0.8)
                            ▲
                           ╱│
                          ╱ │  unit length
                         ╱  │
                        ╱   │
                       ╱____│
                      0     ●  (on unit sphere)
```

### Geometric Diagram: Projection Matrix P = I - u*u^T

```
                u (unit)
                ▲
                │
                │             ●  v
                │            ╱│
                │           ╱ │
                │          ╱  │ <-- (v . u) * u : v_parallel
                │         ╱   │      removed by P
                │        ╱    │
                │       ╱     │
              ──┼──────●──────┴───── plane perp to u
                │     ╱            ◀── P*v lies here
                │    ╱
                │   ╱   <-- v_perp = P*v
                │  ╱
                │ ╱
                │╱
                ●

P = I - u u^T   means:
  Take v, subtract its u-component, keep the rest.
  Result lies in the plane orthogonal to u.

Idempotent: P*P = P  (projecting twice = projecting once)
Symmetric:  P^T = P  (orthogonal projection)
```

### Dot Product

The dot product of two vectors is a **scalar** measuring how aligned they are:

```
a · b = a[0]*b[0] + a[1]*b[1] + a[2]*b[2]

Geometric meaning:  a · b = |a| * |b| * cos(θ)
  θ = 0°  (parallel):    a · b = |a||b|   (maximum, positive)
  θ = 90° (orthogonal):  a · b = 0
  θ = 180° (anti-par.):  a · b = -|a||b|  (maximum negative)
```

### Cross Product

The cross product of two 3D vectors produces a **vector perpendicular to both**, with magnitude `|a||b|sin(θ)`:

```
a × b = [ a[1]*b[2] - a[2]*b[1],
          a[2]*b[0] - a[0]*b[2],
          a[0]*b[1] - a[1]*b[0] ]

Right-hand rule: curl fingers from a toward b; thumb points in direction of a × b.
Anti-commutative: a × b = -(b × a)
```

### Norm (Magnitude)

```
|v| = sqrt(v[0]^2 + v[1]^2 + v[2]^2)
```

### Normalize

```
normalize(v) = v / |v|    (unit vector in v's direction)

normalize([3, 0, 4]) = [3/5, 0, 4/5] since |[3,0,4]| = sqrt(9+16) = 5
```

### Orthogonal Projection Matrix

Given a unit vector u, the matrix `P = I - u*u^T` **projects any vector v onto the plane perpendicular to u**, removing the component of v along u.

### Production Context: Gravity Removal

The Qualcomm ADSP Activity Recognition algorithm receives raw accelerometer data. In steady state the accelerometer measures gravity: `g ≈ [0, 0, 9.81]` m/s² (pointing down in device coordinates). To detect horizontal motion, the gravity component must be subtracted, leaving only the acceleration caused by user activity.

`ortho_proj_mat(gravity_unit, P)` builds a 3x3 matrix. Multiplying any sensor sample by P zeroes out the gravity direction, leaving only the perpendicular (horizontal) component.

---

## 3. Visual Walkthrough

### A) Dot Product: Angle Between Two Vectors

```
a = [1, 0, 0]  (x-axis)
b = [0, 1, 0]  (y-axis)
a · b = 1*0 + 0*1 + 0*0 = 0   → perpendicular (90°) ✓

a = [1, 0, 0]
b = [1, 0, 0]
a · b = 1   → same direction (0°) ✓

a = [3, 4, 0]
b = [1, 0, 0]
a · b = 3   → projection of a onto b = 3 (the x-component of a)
```

### B) Cross Product with Right-Hand Rule

```
       z
       ↑
       │
       │  a × b (points up = +z)
       │  ↑
       │  │
       │  │
       └──┼────────→ x
      /   │   a = [1,0,0] (x-axis)
     y    b = [0,1,0] (y-axis)

a × b = [0*0-0*1, 0*0-1*0, 1*1-0*0] = [0, 0, 1]  ← z-axis ✓

b × a = [1*0-0*0, 0*0-0*1, 0*1-1*0] = [0, 0, -1]  ← anti-commutative ✓

Formula mnemonic (cyclic pattern):
  result[0] = a[1]*b[2] - a[2]*b[1]   (y*z - z*y)
  result[1] = a[2]*b[0] - a[0]*b[2]   (z*x - x*z)
  result[2] = a[0]*b[1] - a[1]*b[0]   (x*y - y*x)
```

### C) Normalize

```
v = [3, 0, 4]
|v| = sqrt(3^2 + 0^2 + 4^2) = sqrt(9 + 0 + 16) = sqrt(25) = 5
normalize(v) = [3/5, 0, 4/5] = [0.6, 0, 0.8]

Verify: |[0.6, 0, 0.8]| = sqrt(0.36 + 0 + 0.64) = sqrt(1.0) = 1.0  ✓
```

### D) Orthogonal Projection Matrix Derivation

```
Any vector v can be decomposed into two orthogonal parts:
  v = v_parallel + v_perpendicular

v_parallel   = (v · u) * u       (component along u)
v_perpendicular = v - (v · u) * u   (component perpendicular to u)

Writing (v · u) * u in matrix form:
  v_parallel = (u * u^T) * v     [outer product u*u^T times v]
  v_perp     = v - (u * u^T) * v = (I - u * u^T) * v

So:  P = I - u * u^T

Outer product u * u^T for u = [ux, uy, uz]:
  u * u^T = | ux^2    ux*uy   ux*uz |
             | uy*ux   uy^2    uy*uz |
             | uz*ux   uz*uy   uz^2  |

P = I - u*u^T:
  P[0][0] = 1 - ux^2
  P[0][1] =   - ux*uy
  P[0][2] =   - ux*uz
  P[1][0] =   - uy*ux
  P[1][1] = 1 - uy^2
  P[1][2] =   - uy*uz
  P[2][0] =   - uz*ux
  P[2][1] =   - uz*uy
  P[2][2] = 1 - uz^2
```

### E) Gravity Removal Example

```
Gravity unit vector (z-axis down in device frame):
  u = [0, 0, 1]

u * u^T = | 0  0  0 |
           | 0  0  0 |
           | 0  0  1 |

P = I - u*u^T = | 1  0  0 |   ← keeps x and y components
                 | 0  1  0 |
                 | 0  0  0 |   ← zeroes out z component

Accelerometer reading: a = [0.1, 0.2, 9.81]  (gravity dominates z)

P * a = | 1  0  0 | | 0.1  |   | 0.1 |
        | 0  1  0 | | 0.2  | = | 0.2 |
        | 0  0  0 | | 9.81 |   | 0.0 |

After projection: [0.1, 0.2, 0.0]  ← only horizontal motion remains
Gravity component 9.81 m/s² is completely removed.
```

### F) Projection onto an Inclined Gravity Direction

```
Device is tilted: gravity unit vector u = [0, sin(30°), cos(30°)]
                                         = [0, 0.5, 0.866]

u * u^T = | 0       0        0      |
           | 0       0.25     0.433  |
           | 0       0.433    0.75   |

P = | 1    0       0      |
    | 0    0.75   -0.433  |
    | 0   -0.433   0.25   |

For a = [0.1, 0.2, 9.81]:
  P*a[0] = 1*0.1 + 0 + 0 = 0.1
  P*a[1] = 0 + 0.75*0.2 + (-0.433)*9.81 ≈ 0.15 - 4.25 ≈ -4.10
  P*a[2] = 0 + (-0.433)*0.2 + 0.25*9.81 ≈ -0.087 + 2.45 ≈ 2.37

Verify the z-component of gravity is removed:
  [0, 0.5, 0.866] · [0.1, -4.10, 2.37]
  = 0 + 0.5*(-4.10) + 0.866*2.37
  = -2.05 + 2.05 ≈ 0  ✓
```

---

## 4. Approach and Algorithm

### dot

```
return a[0]*b[0] + a[1]*b[1] + a[2]*b[2]
```

### dot

```
return a[0]*b[0] + a[1]*b[1] + a[2]*b[2]
```

### Step-by-Step Trace Table: Building P = I - u*u^T

```
u = (0, 0, 1)  (gravity along z)

i  j   delta_ij   u[i]*u[j]   P[i][j] = delta - u[i]*u[j]
─  ─   ────────   ─────────   ──────────────────────────
0  0      1          0*0=0           1 - 0 = 1
0  1      0          0*0=0           0 - 0 = 0
0  2      0          0*1=0           0 - 0 = 0
1  0      0          0*0=0           0 - 0 = 0
1  1      1          0*0=0           1 - 0 = 1
1  2      0          0*1=0           0 - 0 = 0
2  0      0          1*0=0           0 - 0 = 0
2  1      0          1*0=0           0 - 0 = 0
2  2      1          1*1=1           1 - 1 = 0   ◀ z component nulled

Result P = | 1  0  0 |
           | 0  1  0 |
           | 0  0  0 |
```

### Mini-Example: Tilted Gravity Vector

```
Device tilted 45 deg about x-axis: u = (0, 1/sqrt(2), 1/sqrt(2))
                                     = (0, 0.707, 0.707)

|u|^2 = 0 + 0.5 + 0.5 = 1.0  ✓ (unit)

u u^T = | 0    0     0    |
        | 0    0.5   0.5  |
        | 0    0.5   0.5  |

P = I - u u^T = | 1    0     0    |
                | 0    0.5  -0.5  |
                | 0   -0.5   0.5  |

Apply to a = (1, 1, 1):
  P*a[0] = 1*1 + 0*1 + 0*1 = 1
  P*a[1] = 0*1 + 0.5*1 + (-0.5)*1 = 0
  P*a[2] = 0*1 + (-0.5)*1 + 0.5*1 = 0
  Result: (1, 0, 0)  -- the y=z diagonal component is removed.

Verify orthogonal to u:
  u . (1,0,0) = 0 + 0.707*0 + 0.707*0 = 0  ✓
```

### Edge Case 1: Zero Vector Normalization

```
v = (0, 0, 0)
|v| = sqrt(0+0+0) = 0
normalize(v) = v / 0  --> DIVISION BY ZERO!

In float math: 0/0 = NaN, x/0 = +/-Inf  --> propagates poison
through the whole pipeline.

Robust handling (production code):
  if (mag < EPSILON):
      return (0, 0, 0)        // sentinel: zero stays zero
      OR signal error code

Numerical safety: never use a raw |v| < 1e-7 vector as a gravity
direction; the AR algorithm holds the previous valid g_unit until
a fresh non-zero estimate is available.
```

### Edge Case 2: Parallel Vectors Cross Product

```
a = (1, 2, 3)
b = (2, 4, 6)        (b = 2*a, perfectly parallel)

a x b = (a[1]*b[2] - a[2]*b[1],
         a[2]*b[0] - a[0]*b[2],
         a[0]*b[1] - a[1]*b[0])
      = (2*6 - 3*4, 3*2 - 1*6, 1*4 - 2*2)
      = (12-12, 6-6, 4-4)
      = (0, 0, 0)            ◀ ZERO VECTOR

Geometric meaning: parallelogram has zero area when sides are parallel.
This is how Gram-Schmidt detects degeneracy: if (row1 - proj on row0) ~ 0,
rows are linearly dependent and the matrix is singular.

Anti-parallel case:
  a = (1, 0, 0), b = (-2, 0, 0)
  a x b = (0, 0, 0)  also zero
  sin(180 deg) = 0
```

┌─────────────────────────────────────────────────────┐
│ KEY INSIGHT                                         │
│ Cross product of parallel vectors is the zero       │
│ vector — same algebraic result whether the angle is │
│ 0 or 180 degrees, because sin(0) = sin(180) = 0.    │
│ Use dot product (sign-aware) to disambiguate.       │
└─────────────────────────────────────────────────────┘

### Comparison Table: Three Forms of Each Operation

```
┌────────────────┬───────────────────┬───────────────────┬───────────────────┐
│ OPERATION      │ GEOMETRIC         │ ALGEBRAIC         │ MATRIX FORM       │
├────────────────┼───────────────────┼───────────────────┼───────────────────┤
│ dot(a,b)       │ |a||b|cos(theta)  │ sum a[i]*b[i]     │ a^T * b (1x1)     │
│                │ scalar projection │ 3 muls + 2 adds   │ row . column      │
├────────────────┼───────────────────┼───────────────────┼───────────────────┤
│ cross(a,b)     │ vec perp to both, │ formula with      │ [a]_x * b where   │
│                │ |a||b|sin(theta)  │ y*z - z*y, etc    │ [a]_x is skew-sym │
│                │ right-hand rule   │ 6 muls + 3 subs   │ matrix from a     │
├────────────────┼───────────────────┼───────────────────┼───────────────────┤
│ projection of  │ shadow length     │ ((a.b)/(b.b))*b   │ (b b^T / b^T b)*a │
│ a onto b       │ along b           │ scalar * vector   │ rank-1 projector  │
├────────────────┼───────────────────┼───────────────────┼───────────────────┤
│ ortho proj     │ removes component │ a - (a.u)*u       │ (I - u u^T) * a   │
│ (perp to u)    │ along u           │ for unit u        │ P is rank-2,      │
│                │                   │                   │ symmetric, idem.  │
└────────────────┴───────────────────┴───────────────────┴───────────────────┘
```

### cross

```
r[0] = a[1]*b[2] - a[2]*b[1]
r[1] = a[2]*b[0] - a[0]*b[2]
r[2] = a[0]*b[1] - a[1]*b[0]
```

### norm

```
return sqrt(v[0]^2 + v[1]^2 + v[2]^2)
```

### normalize

```
mag = norm(v)
if mag < epsilon: return zero vector (or error)
return [v[i] / mag for i in 0..2]
```

### ortho_proj_mat

```
for i in 0..2:
    for j in 0..2:
        P[i][j] = (1 if i==j else 0) - u[i]*u[j]
```

---

## 5. Annotated Solutions

### C

```c
#include <stdio.h>
#include <math.h>    /* sqrtf */

#define EPSILON 1e-7f

/* ---- Dot product: scalar a · b ---- */

float vector3_dot(const float a[3], const float b[3]) {
    return a[0]*b[0] + a[1]*b[1] + a[2]*b[2];
}

/* ---- Cross product: r = a × b (r perpendicular to both a and b) ---- */

void vector3_cross(const float a[3], const float b[3], float r[3]) {
    r[0] = a[1]*b[2] - a[2]*b[1];   /* cyclic: (yz - zy) */
    r[1] = a[2]*b[0] - a[0]*b[2];   /* cyclic: (zx - xz) */
    r[2] = a[0]*b[1] - a[1]*b[0];   /* cyclic: (xy - yx) */
}

/* ---- Norm: Euclidean magnitude |v| ---- */

float vector3_norm(const float v[3]) {
    return sqrtf(v[0]*v[0] + v[1]*v[1] + v[2]*v[2]);
}

/* ---- Normalize: unit vector in direction of v ---- */

int vector3_normalize(const float v[3], float r[3]) {
    float mag = vector3_norm(v);
    if (mag < EPSILON) {
        r[0] = r[1] = r[2] = 0.0f;   /* degenerate: return zero vector */
        return -1;                     /* signal failure */
    }
    float inv = 1.0f / mag;           /* multiply by reciprocal (faster than 3 divides) */
    r[0] = v[0] * inv;
    r[1] = v[1] * inv;
    r[2] = v[2] * inv;
    return 0;
}

/* ---- Orthogonal projection matrix: P = I - u*u^T ---- */
/* u MUST be a unit vector. P projects any vector onto the plane perp to u. */

void vector3_ortho_proj_mat(const float u[3], float P[3][3]) {
    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            /* Identity diagonal term minus outer product entry */
            P[i][j] = (i == j ? 1.0f : 0.0f) - u[i]*u[j];
        }
    }
}

/* ---- Matrix-vector multiply (from Q26, used here for projection) ---- */

void mat3_mul_vec3(const float M[3][3], const float v[3], float r[3]) {
    for (int i = 0; i < 3; i++) {
        r[i] = 0.0f;
        for (int k = 0; k < 3; k++) r[i] += M[i][k] * v[k];
    }
}

/* ---- Demo ---- */

int main(void) {
    float a[3] = {1.0f, 0.0f, 0.0f};
    float b[3] = {0.0f, 1.0f, 0.0f};
    float r[3];

    /* Dot product */
    printf("dot([1,0,0],[0,1,0]) = %.1f\n", vector3_dot(a, b));  /* 0 */
    printf("dot([1,0,0],[1,0,0]) = %.1f\n", vector3_dot(a, a));  /* 1 */

    /* Cross product */
    vector3_cross(a, b, r);
    printf("cross([1,0,0],[0,1,0]) = [%.1f,%.1f,%.1f]\n", r[0],r[1],r[2]); /* [0,0,1] */

    /* Norm */
    float v[3] = {3.0f, 0.0f, 4.0f};
    printf("norm([3,0,4]) = %.1f\n", vector3_norm(v));  /* 5.0 */

    /* Normalize */
    float u[3];
    vector3_normalize(v, u);
    printf("normalize([3,0,4]) = [%.2f,%.2f,%.2f]\n", u[0],u[1],u[2]); /* [0.60,0.00,0.80] */

    /* Gravity removal: u = [0,0,1] (z-axis) */
    float gravity_unit[3] = {0.0f, 0.0f, 1.0f};
    float P[3][3];
    vector3_ortho_proj_mat(gravity_unit, P);

    float accel[3] = {0.1f, 0.2f, 9.81f};
    float projected[3];
    mat3_mul_vec3(P, accel, projected);
    printf("After gravity removal: [%.2f, %.2f, %.2f]\n",
           projected[0], projected[1], projected[2]);  /* [0.10, 0.20, 0.00] */

    return 0;
}
```

### Python

```python
import math

EPSILON = 1e-7

def vector3_dot(a: list, b: list) -> float:
    """Scalar dot product: sum of element-wise products."""
    return a[0]*b[0] + a[1]*b[1] + a[2]*b[2]

def vector3_cross(a: list, b: list) -> list:
    """Cross product: vector perpendicular to both a and b.
    Result direction: right-hand rule (curl a toward b, thumb = result).
    """
    return [
        a[1]*b[2] - a[2]*b[1],   # cyclic: yz - zy
        a[2]*b[0] - a[0]*b[2],   # cyclic: zx - xz
        a[0]*b[1] - a[1]*b[0],   # cyclic: xy - yx
    ]

def vector3_norm(v: list) -> float:
    """Euclidean magnitude: sqrt(x^2 + y^2 + z^2)."""
    return math.sqrt(v[0]**2 + v[1]**2 + v[2]**2)

def vector3_normalize(v: list) -> list:
    """Return unit vector in direction of v.
    Returns [0,0,0] if v is the zero vector.
    """
    mag = vector3_norm(v)
    if mag < EPSILON:
        return [0.0, 0.0, 0.0]   # degenerate case
    inv = 1.0 / mag               # one division, three multiplications
    return [v[0]*inv, v[1]*inv, v[2]*inv]

def vector3_ortho_proj_mat(u: list) -> list:
    """Build P = I - u*u^T.
    u must be a unit vector.
    P projects any vector v onto the plane perpendicular to u:
        P*v = v - (v·u)*u
    """
    P = [[0.0]*3 for _ in range(3)]
    for i in range(3):
        for j in range(3):
            delta_ij = 1.0 if i == j else 0.0  # identity term
            P[i][j]  = delta_ij - u[i]*u[j]    # subtract outer product
    return P

def mat3_mul_vec3(M: list, v: list) -> list:
    """Matrix-vector product r = M*v."""
    return [sum(M[i][k] * v[k] for k in range(3)) for i in range(3)]

# ---- Demo ----
if __name__ == "__main__":
    # Dot product
    print(vector3_dot([1,0,0], [0,1,0]))   # 0.0 (perpendicular)
    print(vector3_dot([1,0,0], [1,0,0]))   # 1.0 (parallel)

    # Cross product
    print(vector3_cross([1,0,0], [0,1,0])) # [0, 0, 1]  (z-axis)
    print(vector3_cross([0,1,0], [1,0,0])) # [0, 0, -1] (anti-commutative)

    # Norm and normalize
    print(vector3_norm([3,0,4]))              # 5.0
    print(vector3_normalize([3,0,4]))         # [0.6, 0.0, 0.8]

    # Gravity removal: u = [0,0,1] (gravity along z-axis)
    u = vector3_normalize([0, 0, 1])
    P = vector3_ortho_proj_mat(u)
    print("Projection matrix P:")
    for row in P:
        print(" ", [round(x,2) for x in row])
    # [[1,0,0],[0,1,0],[0,0,0]]

    accel = [0.1, 0.2, 9.81]
    projected = mat3_mul_vec3(P, accel)
    print(f"After gravity removal: {[round(x,2) for x in projected]}")
    # [0.1, 0.2, 0.0]

    # Inclined gravity
    g_raw = [0.0, 4.905, 8.496]   # gravity at 30 deg tilt
    u_tilt = vector3_normalize(g_raw)
    P_tilt  = vector3_ortho_proj_mat(u_tilt)
    accel2  = [0.1, 0.2, 9.81]
    proj2   = mat3_mul_vec3(P_tilt, accel2)
    print(f"Inclined projection: {[round(x,3) for x in proj2]}")
    # gravity component removed even at tilt
```

---

## 6. Dry Run with Diagrams

### Example 1: Cross Product Geometry

```
a = [1, 0, 0]  (x-axis)
b = [0, 1, 0]  (y-axis)

r[0] = a[1]*b[2] - a[2]*b[1] = 0*0 - 0*1 = 0
r[1] = a[2]*b[0] - a[0]*b[2] = 0*0 - 1*0 = 0
r[2] = a[0]*b[1] - a[1]*b[0] = 1*1 - 0*0 = 1

r = [0, 0, 1]  ← z-axis  ✓

Geometric check:
  |a| = 1, |b| = 1, θ = 90°
  |a × b| = |a||b|sin(90°) = 1*1*1 = 1  ✓
  r is unit vector along z  ✓
```

### Example 2: Normalize then Verify Dot with Itself = 1

```
v = [2, 3, 6]
|v| = sqrt(4 + 9 + 36) = sqrt(49) = 7
u = [2/7, 3/7, 6/7]  ≈  [0.286, 0.429, 0.857]

Verify: u · u = (2/7)^2 + (3/7)^2 + (6/7)^2
             = 4/49 + 9/49 + 36/49
             = 49/49 = 1.0  ✓
```

### Example 3: Projection Matrix Properties

```
u = [0, 0, 1]  (unit z-vector)

P = [[1, 0, 0],
     [0, 1, 0],
     [0, 0, 0]]

Property 1 — P is a projector: P^2 = P
P*P = [[1,0,0],[0,1,0],[0,0,0]] * [[1,0,0],[0,1,0],[0,0,0]]
    = [[1,0,0],[0,1,0],[0,0,0]]  = P  ✓

Property 2 — P * u = 0 (gravity direction is nulled):
P * [0, 0, 1] = [0, 0, 0]  ✓

Property 3 — P * x = x for any x perpendicular to u:
P * [1, 0, 0] = [1, 0, 0]  ✓
P * [0, 1, 0] = [0, 1, 0]  ✓
```

---

## 7. Complexity Analysis

| Operation          | Time  | Arithmetic ops          |
|--------------------|-------|-------------------------|
| dot                | O(1)  | 3 muls + 2 adds         |
| cross              | O(1)  | 6 muls + 3 subs         |
| norm               | O(1)  | 3 muls + 2 adds + 1 sqrt|
| normalize          | O(1)  | norm + 1 div + 3 muls   |
| ortho_proj_mat     | O(1)  | 9 muls + 9 subs         |
| mat3_mul_vec3 + P  | O(1)  | 9 muls + 6 adds         |

All are O(1) for fixed-size 3D vectors.

**Cost of sqrt:** On embedded DSPs, `sqrtf` can take 10-30 cycles. For cases where only the **squared** norm is needed (e.g., comparing magnitudes), avoid the sqrt entirely:

```c
/* Instead of: if (norm(v) > threshold) */
/* Use:        if (dot(v,v) > threshold*threshold)  — no sqrt */
```

---

## 8. Follow-up / Optimization

### Fast Inverse Square Root

Normalizing many vectors per frame is a bottleneck in real-time 3D graphics and sensor fusion. The "Quake III" trick:

```c
/* Approximates 1/sqrt(x) using bit-manipulation + one Newton-Raphson step */
float fast_inv_sqrt(float x) {
    long i;
    float x2 = x * 0.5f;
    float y   = x;
    i  = *(long *)&y;
    i  = 0x5f3759df - (i >> 1);   /* magic bit manipulation */
    y  = *(float *)&i;
    y  = y * (1.5f - (x2 * y * y));  /* one Newton-Raphson iteration */
    return y;
}
float inv_mag = fast_inv_sqrt(dot(v, v));
/* normalize: r[i] = v[i] * inv_mag */
```

On modern hardware with hardware reciprocal-sqrt instructions (`RSQRTE` on ARM, `vrsqrte` Neon), a similar approximation is done in one instruction.

### Quaternion vs. Rotation Matrix Revisited

| Property                  | Rotation Matrix        | Quaternion              |
|---------------------------|------------------------|-------------------------|
| Apply to vector           | 9 muls + 6 adds        | ~28 ops (quat sandwich) |
| Compose two rotations     | 27 muls + 18 adds      | 16 muls + 12 adds       |
| Extract rotation axis/angle | Complex               | Direct: q = [cos(θ/2), sin(θ/2)*axis] |
| Interpolate (SLERP)       | Hard, needs Gram-Schmidt | Straightforward SLERP  |
| Memory                    | 9 floats               | 4 floats                |
| Drift renormalization     | Gram-Schmidt (9 ops)   | 1 normalize (4 ops)     |

**Preferred rotation matrix** when: applying the same rotation to many vectors (matrix-vector is cheaper than quat-sandwich for batches), or interfacing with code that expects a rotation matrix (e.g., OpenGL `glUniformMatrix3fv`).

**Preferred quaternion** when: composing chains of rotations, interpolating between orientations (animation, smooth sensor fusion), or storing compact orientation state.

### Gram-Schmidt Orthogonalization (Rotation Matrix Renormalization)

After many matrix multiplies, floating-point drift causes R to drift from orthogonality (`R*R^T ≠ I` exactly). To correct:

```
Step 1: normalize row 0 of R → u0
Step 2: u1 = normalize(row1 - (row1 · u0)*u0)   (remove u0 component from row1)
Step 3: u2 = cross(u0, u1)                       (third row = cross product)
Reassemble R = [u0; u1; u2]
```

This is used in the ADSP AR algorithm after every N gyroscope integration steps.

---

## 9. Connection to Production Code

From `sns_ar_algo_math_util.h`:

```c
/* Production dot product (verbatim) */
float vector3_dot(const float a[3], const float b[3]) {
    return a[0]*b[0] + a[1]*b[1] + a[2]*b[2];
}

/* Production orthogonal projection matrix (verbatim pattern) */
void vector3_ortho_proj_mat(const float u[3], float p[3][3]) {
    p[0][0] = -(u[0]*u[0]) + 1.0f;
    p[0][1] = -(u[0]*u[1]);
    p[0][2] = -(u[0]*u[2]);
    p[1][0] = -(u[1]*u[0]);
    p[1][1] = -(u[1]*u[1]) + 1.0f;
    p[1][2] = -(u[1]*u[2]);
    p[2][0] = -(u[2]*u[0]);
    p[2][1] = -(u[2]*u[1]);
    p[2][2] = -(u[2]*u[2]) + 1.0f;
}
```

**Design rationale:**

The production code **unrolls** the double loop into 9 explicit assignments. On the Hexagon DSP, the compiler can then:
- Schedule all 9 multiply-subtract-add operations independently (no loop overhead).
- Use 3-wide SIMD to compute each row of P in parallel.
- Avoid the branch for `i == j` (the `+1.0f` is added only on diagonal elements, handled explicitly).

The pattern `-(u[i]*u[j]) + delta(i==j)` maps exactly to the formula `P = I - u*u^T`, written as `p[i][j] = -u[i]*u[j] + (i==j ? 1 : 0)`.

**Sensor fusion pipeline** using these functions:

```
1. Get accelerometer sample a_raw (3-vector, device frame)
2. Estimate gravity unit vector: g_unit = normalize(low_pass_filter(a_raw))
3. Build projection matrix:      P = ortho_proj_mat(g_unit)
4. Remove gravity:               a_linear = P * a_raw
5. Feed a_linear to activity classifier (step detection, gesture recognition)
```

This is performed at 100 Hz (one sample every 10 ms). The total operation count per sample is:
- normalize: ~10 ops
- ortho_proj_mat: ~18 ops
- mat3_mul_vec3: ~15 ops
- Total: ~43 floating-point ops per 10 ms = 4300 FLOPS peak requirement

The Hexagon DSP sustains hundreds of MFLOPS, so this pipeline uses less than 0.01% of available compute, leaving ample headroom for the full activity recognition algorithm.
