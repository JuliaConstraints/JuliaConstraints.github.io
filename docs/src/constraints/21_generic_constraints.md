# Generic Constraints

```@meta
CurrentModule = Constraints
```

In the [XCSP³-core](https://arxiv.org/abs/2009.00514) standard, generic constraints are categorized into two main types: *intension* and *extension* constraints.

## Intension Constraints

These are constraints that are defined by a logical expression or a function. They are called intensional because they are defined by the property they satisfy. For example, a constraint that specifies that a variable ``x`` must be less than a variable ``y`` could be defined intensionally as ``x < y``.

Use a Julia predicate with `Constraints.xcsp_intension` or model the same predicate through `CBLS.Intention`.

### Defining an intension constraint in JC-API

We use the `dist_different` constraint to illustrate how to define an intension constraint in *Constraints.jl*. The `dist_different` constraint ensures that the distances between marks ``x`` on a ruler are unique.

$$|x[1] - x[2]| \ne |x[3] - x[4]|$$

The package already registers this predicate as `:dist_different`. You can test it directly.

```julia
using Constraints
predicate_dist_different(x) = abs(x[1] - x[2]) ≠ abs(x[3] - x[4])
@assert Constraints.xcsp_intension(list = [1, 2, 3, 3], predicate = predicate_dist_different)
```

Please check the section dedicated to the Golomb Ruler problem to see a use for this constraint.
<!-- TODO: Golomb Ruler -->

### APIs

The following examples use the existing predicate and its modeling interfaces.

::: code-group

```julia [JC-API]
using Constraints
x = [1, 2, 3, 3]

concept(:dist_different, x)
concept(:dist_different)(x)
```

```julia [XCSP]
# Defines the DistDifferent constraint
using Constraints

c = x -> Constraints.xcsp_intension(
    list = x,
    predicate = y -> abs(y[1] - y[2]) ≠ abs(y[3] - y[4])
)

c([1, 2, 3, 3]) # true
c([1, 2, 3, 4]) # false
```

```julia [JuMP]
using CBLS, JuMP

model = Model(CBLS.Optimizer)

# Using built-in DistDifferent
@variable(model, 0 <= X[1:4] <= 10, Int)
@constraint(model, X in DistDifferent())

# Alternatively
@variable(model, 0 <= Y[1:4] <= 10, Int)
@constraint(model, Y in Intention(y -> abs(y[1] - y[2]) ≠ abs(y[3] - y[4])))

optimize!(model)

if has_values(model)
    @info value.(X) value.(Y)
end
```

```julia [MOI]
using CBLS
import MathOptInterface as MOI

optimizer = CBLS.Optimizer()

x = MOI.add_variables(optimizer, 4)
for xi in x
    MOI.add_constraint(optimizer, xi, CBLS.DiscreteSet(1:10))
end
predicate = y -> abs(y[1] - y[2]) ≠ abs(y[3] - y[4])
MOI.add_constraint(optimizer, MOI.VectorOfVariables(x), CBLS.MOIIntention(predicate, 4))

MOI.optimize!(optimizer)
```

:::

## Extension Constraints

These are constraints that are defined by explicitly listing all the tuples of values that satisfy the constraint. They are called extensional because they are defined by the set of values they allow. For example, a binary constraint that specifies that a variable ``X`` must be either ``1`` or ``2`` and a variable ``Y`` must be either ``3`` or ``4`` could be defined extensionally by the set of tuples $${(1,3), (1,4), (2,3), (2,4)}.$$

These two types of constraints provide a flexible way to define complex relationships between variables in constraint programming.

::: code-group

```julia [JC-API]
using Constraints
pairs = [[1, 3], [1, 4], [2, 3], [2, 4]]
@assert concept(:supports, [1, 3]; pair_vars = pairs)
@assert !concept(:supports, [2, 2]; pair_vars = pairs)
```

```julia [XCSP]
using Constraints
pairs = [[1, 3], [1, 4], [2, 3], [2, 4]]
@assert Constraints.xcsp_extension(list = [1, 3], supports = pairs)
```

```julia [JuMP]
using CBLS, JuMP
model = Model(CBLS.Optimizer)
@variable(model, 1 <= X[1:2] <= 4, Int)
@constraint(model, X in Supports(pair_vars = [[1, 3], [1, 4], [2, 3], [2, 4]]))
```

```julia [MOI]
using CBLS
import MathOptInterface as MOI
optimizer = CBLS.Optimizer()
x = MOI.add_variables(optimizer, 2)
for xi in x
    MOI.add_constraint(optimizer, xi, CBLS.DiscreteSet(1:4))
end
pairs = [[1, 3], [1, 4], [2, 3], [2, 4]]
MOI.add_constraint(optimizer, MOI.VectorOfVariables(x), CBLS.MOISupports(pairs, 2))
```

:::
