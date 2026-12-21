# ConstraintExplorer.jl

Use ConstraintExplorer when you want to inspect both sides of a constraint.
For example, two jobs can each run in either of two slots. If they share
a machine, they must run in different slots.

## Enumerate the assignments

```@example slots
using JuMP
import ConstraintExplorer as CE
model = Model(CE.Optimizer)
@variable(model, 1 <= slot[1:2] <= 2, Int)
@constraint(model, slot in CE.AllDifferent())
optimize!(model)
accepted, rejected = CE.configurations(model)
@assert Set(accepted) == Set([(1, 2), (2, 1)])
@assert Set(rejected) == Set([(1, 1), (2, 2)])
sort(accepted)
```

The position in each tuple corresponds to the variable creation order.
Complete exploration stores both collections, so its memory use grows with
the product of the domain sizes.

## Check only the supplied candidates

```@example slots
CE.check!(model, [(1, 1), (2, 1)])
@assert CE.solutions(model) == [(2, 1)]
@assert CE.non_solutions(model) == [(1, 1)]
CE.configurations(model)
```

Use [CBLS](10_cbls.md) if you want to search for a solution without
enumerating all configurations.

## API

```@autodocs
Modules=[ConstraintExplorer]
```
