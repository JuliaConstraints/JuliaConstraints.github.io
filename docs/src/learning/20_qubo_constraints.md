# Introduction to QUBOConstraints.jl

A quadratic unconstrained binary optimization (QUBO) model assigns each binary vector `x` the energy `x' * Q * x`. Construct a penalty directly or [fit one from examples](22_qubo_learning.md).

```@meta
CurrentModule = QUBOConstraints
```

## Basic features

```@docs; canonical=false
QUBO_base
QUBO_linear_sum
```

## Score a linear sum

For two variables taking values zero or one, the desired sum is one.
The matrix omits the constant squared target, so compare energies after
adding that constant. This example evaluates only valid one-hot assignments.

```@example linear
using QUBOConstraints
Q = QUBO_linear_sum(2, 1)
energy(row) = let bits = binarize(row, 2)
    bits' * Q * bits + 1
end
rows = [[0, 0], [0, 1], [1, 0], [1, 1]]
@assert energy.(rows) == [1, 0, 0, 1]
energy.(rows)
```
