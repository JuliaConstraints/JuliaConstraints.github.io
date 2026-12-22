# Learning QUBO matrices

## Interface

Use `ConstraintLearning.qubo` to fit a penalty matrix. QUBOConstraints
provides the encoding functions and the lower-level optimizer interface.

```@docs; canonical=false
QUBOConstraints.AbstractOptimizer
QUBOConstraints.train
ConstraintLearning.qubo
```

## Examples with various optimizers

### Gradient Descent

Penalize a pair of binary variables when both are set. With
`penalty_space = :source`, the callback receives the original assignment.
The optimizer uses the analytic derivative of the squared error with
respect to the matrix. The callback itself need not be differentiable.

```@example fitting
using ConstraintLearning, QUBOConstraints
rows = [[0, 0], [0, 1], [1, 0], [1, 1]]
penalty(x) = x[1] * x[2]
optimizer = QUBOGradientOptimizer(binarization = :none, η = 0.1, precision = 10)
Q = qubo(rows, penalty; optimizer, penalty_space = :source)
@assert size(Q) == (2, 2)
[(target = penalty(x), prediction = x' * Q * x) for x in rows]
```

The scores above are predictions. Inspect them before using the fitted
matrix, especially if their scale matters.

### One-hot least squares

The same four assignments provide a complete training set for a two-variable
one-hot fit. Here the exact fit reproduces every training target. This
guarantee applies to valid encodings of the observed rows.

```@example fitting
fit = qubo(rows, penalty; optimizer = QUBOOneHotLeastSquaresOptimizer(),
    penalty_space = :source)
@assert size(fit) == (4, 4)
for x in rows
    bits = binarize(x, 2)
    @assert bits' * fit * bits == penalty(x)
end
fit
```

```@docs; canonical=false
ConstraintLearning.QUBOGradientOptimizer
ConstraintLearning.QUBOOneHotLeastSquaresOptimizer
```

### Constraint-based Local Search

For network learning with a local-search optimizer, see
[ConstraintLearning.jl](90_constraint_learning.md). The QUBO examples above
only fit and evaluate a matrix.
