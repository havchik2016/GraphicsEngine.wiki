# bilinear_form
A function that is used internally for some computations.

## Functionality
- `bilinear_form(m: Matrix, a: Vector, b: Vector) -> float` &mdash; given an `n` by `n` matrix and 2 `n`-dimensional vectors `a` and `b`, returns $\sum\limits_{i=1}^{n} \sum\limits_{j=1}^{n} a_{i}m_{ij}b_{j}$