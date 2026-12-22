# Arithmetic Layer

```@meta
CurrentModule = CompositionalNetworks
```

The arithmetic layer combines transformation outputs at each position.
Its result is still a vector.

## List of arithmetic operations

```@example arithmetic
using CompositionalNetworks
columns = [[1, 2, 3], [3, 2, 1]]
@assert Arithmetic.fn.sum(columns) == [4, 4, 4]
@assert Arithmetic.fn.product(columns) == [3, 4, 3]
@assert Arithmetic.fn.difference(columns) == [-2, 0, 2]
columns
```

For a difference, supply exactly two vectors with identical axes. The order
determines which column is subtracted from the other.

## Layer generation

```@docs; canonical=false
Arithmetic
```
