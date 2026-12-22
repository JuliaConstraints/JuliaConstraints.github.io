# Transformations Layer

```@meta
CurrentModule = CompositionalNetworks
```

A transformation extracts features from the inputs. For example, each position
can receive the number of matching entries to its left or right.

## List of transformations

### Non-parametric

```@example features
using CompositionalNetworks
x = [3, 2, 3, 3]
@assert Transformation.fn.count_equal_left(x) == [0, 0, 1, 2]
@assert Transformation.fn.count_equal_right(x) == [2, 0, 1, 0]
keys(Transformation.fn)
```

### Param: `:val`

The meaning of `val` depends on the operation. For `var_minus_val` it
acts as a threshold. For `count_equal_val` it is an offset from each entry,
and the entry itself is excluded.

```@example features
@assert Transformation.fn.var_minus_val(x; val = 2) == [1, 0, 1, 1]
@assert Transformation.fn.count_equal_val(x; val = 1) == [0, 3, 0, 0]
Transformation.fn.count_equal_val(x; val = 0)
```

### Layer generation

```@docs; canonical=false
Transformation
```
