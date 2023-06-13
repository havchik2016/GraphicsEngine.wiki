# Vector
This page decribes a Vector class and its possibilities. Vectors are lissts of numbers, that can also be seen as partial cases of matrices. Only non-inherited operations or operations, which changed upon inheritance, will be described here.

## Initialization
- `Vector(n: int)` &mdash; creates a horizontal vector with `n` zeroes;
- `Vector(elements: list[int | float])` &mdash; creates a horizontal vector with given elements;
- `Vector(elements: list[list[int | float]])` &mdash; creates a vertical vector with given elements;

## Attributes
All of them are inherited from Matrix class and remain the same.

## Methods
- `scalar_product(other: Vector) -> float` &mdash; computes the scalar product in an orthonormal basis, if possible;
- `vector_product(other: Vector) -> Vector` &mdash; when given two 3-dimensional vectors, computes their vector product in an orthonormal basis;
- `length() -> float` &mdash; returns $\sqrt{\sum\limits_{i=1}^{n} a_{i}^2}$, where $a_{i}$ is an `i`th element of the vector;
- `normalize() -> Vector` &mdash; returns a vector with identical direction, but its length is equal to 1.
- `dim() -> int` &mdash; returns number of elements in the vector;
- `is_vertical() -> bool` &mdash; an additional method, which returns True if and only if the vector is vertical;
- `is_horizontal() -> bool` &mdash; an additional method, which returns True if and only if the vector is horizontal;

## Overloaded
- `Vector % Vector -> float` &mdash; returns scalar product of two vectors, if possible;
- `Vector ^ Vector -> Vector`, `Vector ** Vector -> Vector` &mdash; returns vector product of two vectors, if possible;
- `Vector[i]` &mdash returns `i`th element of the vector;
- `Vector[i] = a` &mdash sets `i`th element of the vector to a given value;