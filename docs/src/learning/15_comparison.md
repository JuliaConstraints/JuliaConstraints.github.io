# Comparison Layer

```@meta
CurrentModule = CompositionalNetworks
```

The final layer converts the aggregated value to a scalar score. Use an
identity comparison for a quantity that already represents a penalty.

## List of comparisons

### Non-parametric

```@example comparison
using CompositionalNetworks
@assert Comparison.fn.id(3) == 3
keys(Comparison.fn)
```

### Param: `:val`

For a target of five, an observed count of three satisfies an upper bound
but falls two short of equality.

```@example comparison
@assert Comparison.fn.condition_residual(3; op = (<=), val = 5) == 0
@assert Comparison.fn.condition_residual(3; op = (==), val = 5) == 2
Comparison.fn.abs_val(3; val = 5)
```

### Layer generation

```@docs; canonical=false
Comparison
```
