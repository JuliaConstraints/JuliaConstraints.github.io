# Aggregation Layer

```@meta
CurrentModule = CompositionalNetworks
```

Aggregation reduces one vector to a scalar. Summing violations measures
their total magnitude. Counting positive entries measures how many
positions have a positive violation.

## List of aggregations

```@example aggregation
using CompositionalNetworks
violations = [0, 0, 1, 2]
@assert Aggregation.fn.sum(violations) == 3
@assert Aggregation.fn.count_positive(violations) == 2
@assert Aggregation.fn.count_zero(violations) == 2
keys(Aggregation.fn)
```

## Layer generation

```@docs; canonical=false
Aggregation
```
