# VectorSpace
This page describes all details of VectorSpace class, which is an implementation of a vector space in math.

## Initialization
- `VectorSpace(basis: list[Vector])` &mdash; creates a vector space with given basis;

## Attributes
- `basis: list[Vector]` &mdash; the basis of a vector space;

## Methods
- `scalar_product(v1: Vector, v2: Vector) -> float` &mdash; returns the scalar product of two vectors in a given basis;
- `vector_product(v1: Vector, v2: Vector) -> Vector` &mdash; if basis and both vectors are 3-dimensional, returns vector product of two vectors in the given basis;
- `as_vector(pt: Point) -> Vector` &mdash; expresses a point in terms in vectors in given basis;

## Overloaded
There are no overloads.