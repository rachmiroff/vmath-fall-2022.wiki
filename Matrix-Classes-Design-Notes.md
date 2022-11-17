UML Class Diagrams of Matrix Classes
====================================

* The indices in `mIJ` parameters for the `MatX(m00: float, m01: float, ...)` constructor should be mapped to appropriate column `i` and row `j` values of the `m` array.

* For `Mat4` the elements `m30`, `m31`, and `m32` should correspond to `x`, `y`, `z` translation values.

## `Mat2` Class

```
-----------------------------------------
|                  Mat2                 |
| ------------------------------------- |
| - m: float[]                          |
| ------------------------------------- |
| + Mat2()                              |
| + Mat2(m00: float, m01: float, ...)   |
| + Mat2(m: float[])                    |
| + Mat2(scaleX: float, scaleY: float)  |
| + get(i: int, j: int): float          |
| + transp(): Mat2                      |
| + mul(other: Mat2): Mat2              |
| + mul(other: Vec2): Vec2              |
| + toString(): String                  |
| + toArray(): float[]                  |
-----------------------------------------
```

## `Mat3` Class

```
-----------------------------------------
|                  Mat3                 |
| ------------------------------------- |
| - m: float[]                          |
| ------------------------------------- |
| + Mat3()                              |
| + Mat3(m00: float, m01: float, ...)   |
| + Mat3(m: float[])                    |
| + Mat3(scaleX: float, scaleY: ...)    |
| + get(i: int, j: int): float          |
| + transp(): Mat3                      |
| + mul(other: Mat3): Mat3              |
| + mul(other: Vec3): Vec3              |
| + toString(): String                  |
| + toArray(): float[]                  |
-----------------------------------------
```

## `Mat4` Class

```
-----------------------------------------
|                  Mat4                 |
| ------------------------------------- |
| - m: float[]                          |
| ------------------------------------- |
| + Mat4()                              |
| + Mat4(m00: float, m01: float, ...)   |
| + Mat4(m: float[])                    |
| + Mat4(scaleX: float, scaleY: ...)    |
| + get(i: int, j: int): float          |
| + transp(): Mat4                      |
| + mul(other: Mat4): Mat4              |
| + mul(other: Vec4): Vec4              |
| + toString(): String                  |
| + toArray(): float[]                  |
-----------------------------------------
```