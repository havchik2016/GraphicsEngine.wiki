# Matrix
This page contains information about class "Matrix". Matrices are basic algebraic objects, used in math, specifically in linear algebra.

## Possible variants for initialization:
- `Matrix(n: int, m: int)` &mdash; creates a zero matrix with `n` rows and `m` columns;
- `Matrix(n: int)` &mdash; creates an `n` by `n` zero matrix;
- `Matrix(elements: list[list[int | float]]` &mdash; creates a matrix by its elements.
- If used with wrong arguments, throws a `MatrixInitException` with a message, that describes, what went wrong.

## Attributes:
- `n: int`, `m: int` &mdash; amount of rows and columns respectively;
- `elements: list[list[int | float]]` &mdash; matrix data;

## Methods:
- `addition(other: Matrix) -> Matrix` &mdash; returns the result of adding one matrix to another, if possible;
- `multiplication(other: Matrix | int | float) -> Matrix` &mdash; returns the result of multiplying the matrix with another element, if possible;
- `get_minor(rows: list[int], cols: list[int]) -> Matrix` &mdash; returns a minor, that results from excluding row indices in `rows` and column indices in `cols`, if possible;
- `determinant() -> float` &mdash; returns the determinant of a matrix, if it's a square matrix, returns 0 otherwise;
- `inverse() -> Matrix` &mdash; returns the inverse matrix to given matrix, if it exists;
- `transpose() -> Matrix` &mdash; returns the tranposition of a given matrix;
- `norm() -> float` &mdash; returns $\sqrt{\sum\limits_{i=1}^{n} \sum\limits_{j=1}^{m} a_{ij}^2}$, where $a_{ij}$ is an element on the intersection of the `i`th row and `j`th column of the matrix;
- `Matrix.identity(n: int) -> Matrix` &mdash; a static method, that returns an `n` by `n` matrix, where all elements on the main diagonal are equal to 1, and all others are equal to 0;
- `size() -> tuple(int, int)` &mdash; an additional method, that returns `(self.n, self.m)`;
- `Matrix.gram(v1, v2, ..., vk: Vector) -> Matrix` &mdash; a static method, that takes `k` vectors of size `k` and returns a `k` by `k` Gram matrix, costructed from these vectors;
- `Matrix.get_rotation_matrix(inds: (int, int), angle: float, n: int) -> Matrix` &mdash; takes two indices `(i, j)`, an angle `angle` in radians, and the size of a space `n`, returns a rotation matrix `M`, which, when applied to a vector `v` with `n` dimensions by multiplication `M*v`, rotates the vector `v` by `angle` degrees in the plane, which is defined by axes $Ox_{i}$ and $Ox_{j}$, where $Ox_{1}, Ox_{2}, ..., Ox_{n}$ is an `n`-dimensional orthonormal basis;
- `Matrix.get_teit_bryan_matrix(angles: (float, float, float)) -> Matrix` &mdash; returns a 3-dimensional matrix, which, when applied to a 3-dimensional vector, rotates it consecutively by `angles[0]` in plane **YZ**, `angles[1]` in plane **XZ**, `angles[2]` in plane **XY**, where **OX, OY, OZ** is a 3-dimensional orthonormal basis;
- In case of failure, a `MatrixOperationException` with a descriptive message will be thrown.

## Overloaded:
- `Matrix == Matrix -> bool` &mdash; returns True if two matrices are equal, else False;
- `Matrix != Matrix -> bool` &mdash; returns True if two matrices are NOT equal, else False;
- `Matrix + Matrix -> Matrix` &mdash; returns the result of addition of two matrices;
- `Matrix += Matrix` &mdash; adding second matrix to the first;
- `Matrix - Matrix -> Matrix` &mdash; returns the result of subtracting the second matrix from the first;
- `Matrix -= Matrix` &mdash; subtracting second matrix from the first;
- `Matrix * Matrix | int | float -> Matrix` &mdash; returns first matrix, multiplied by another matrix or a number;
- `Matrix *= Matrix | int | float` &mdash; multiplies first matrix by the second one, or by a number;
- `Matrix / Matrix | int | float` &mdash; multiplies first matrix by the inverse of the second one, or divides every element by a number;
- `~Matrix -> Matrix` &mdash; returns the inverse of a matrix, if it exists;
- `a = Matrix[i, j] | a = Matrix[i][j]` &mdash; returns element from `i`th row and `j`th column, if it exists;
- `Matrix[i, j] = 2 | Matrix[i][j] = 2` &mdash; sets element from `i`th row and `j`th column to a given value;
