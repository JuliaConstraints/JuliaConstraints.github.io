# Enumerate a schedule in Julia

We will check the four possible schedules from the [original instance](../cp/10_cp101.md).
Use Julia with JuMP and ConstraintExplorer in the active environment.
This example uses ConstraintExplorer 1.0 or later. Both packages are available from General.

## Declare the decisions

```@example crew
using JuMP
import ConstraintExplorer as CE
model = Model(CE.Optimizer)
@variable(model, 0 <= a <= 1, Int)
@variable(model, 1 <= b <= 2, Int)
nothing # hide
```

JuMP records the two start times. The integer bounds give each variable
two possible values. The model still allows all four combinations.

## Add the capacity rule

```@example crew
jobs = [2 1; 3 2]  # duration, then crew size
@constraint(model, [a, b] in CE.Cumulative(pair_vars=jobs, val=3))
optimize!(model)
accepted, rejected = CE.configurations(model)
@assert accepted == [(0, 2)]
@assert Set(rejected) == Set([(0, 1), (1, 1), (1, 2)])
sort(rejected)
```

The tuples follow variable creation order. The three rejected schedules
all overlap for at least one hour. Only `(0, 2)` remains.

## Check the answer independently

Compute the load directly from the occupied hours, without calling the
constraint implementation. Check the rejected schedules too.

```@example crew
load(a, b, t) = 3 * (a <= t < a + 2) + 2 * (b <= t < b + 1)
feasible(a, b) = a in 0:1 && b in 1:2 && all(t -> load(a, b, t) <= 3, 0:2)
@assert all(x -> feasible(x...), accepted)
@assert all(x -> !feasible(x...), rejected)
[load(0, 2, t) for t in 0:2]
```

Complete enumeration stores the accepted and rejected assignments. For
large spaces, [check selected candidates](../solvers/40_constraint_explorer.md)
or [search for a solution](../solvers/10_cbls.md).

[Choose a package for your own problem](40_ecosystem.md)
