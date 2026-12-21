# One Sudoku, three interfaces

Use this page to translate the [all-different rule](../cp/15_global.md)
into a working model. Run the shared setup, then follow the same tab
through all three steps. Each version uses the same local search engine.

| Interface | What you write |
|---|---|
| Native | A domain for each variable and a function measuring violations |
| MathOptInterface (MOI) | A vector of variable indices constrained to belong to a set |
| JuMP | An indexed array of variables and a membership expression |

## Shared setup

A zero marks an empty cell. The given digits must stay fixed. A group
contains the four cell indices in one row, column or box.

```julia
using Random
Random.seed!(42)
clues = [1 0 3 4
         3 4 0 2
         2 1 4 0
         0 3 2 1]
cells = reshape(1:16, 4, 4)
groups = [cells[i, :] for i in 1:4]
append!(groups, [cells[:, j] for j in 1:4])
for i in (1, 3), j in (1, 3)
    push!(groups, vec(cells[i:i+1, j:j+1]))
end
choices(i) = iszero(clues[i]) ? collect(1:4) : [clues[i]]
```

For example, the first row contains cells 1, 5, 9 and 13 because Julia
numbers matrix entries down each column. The twelve groups share the same
sixteen variables.

## 1. Create the variables

A given digit has a one-value domain. Every empty cell can take any digit
from 1 through 4.

::: code-group

```julia [Native]
import LocalSearchSolvers as LS
model = LS.model()
for i in 1:16
    LS.variable!(model, LS.domain(choices(i)))
end
```

```julia [MOI]
import CBLS
import MathOptInterface as MOI
model = CBLS.Optimizer()
x = MOI.add_variables(model, 16)
for i in 1:16
    MOI.add_constraint(model, x[i], CBLS.DiscreteSet(choices(i)))
end
```

```julia [JuMP]
using JuMP
import CBLS
model = Model(CBLS.Optimizer)
@variable(model, x[i=1:16] in CBLS.DiscreteSet(choices(i)))
```

:::

## 2. Require distinct values

The native callback returns zero exactly when all four digits differ.
MOI pairs each group with a set of dimension four. JuMP infers that
dimension from the group. In both interfaces the empty exception list
means every digit counts.

::: code-group

```julia [Native]
penalty(values; X) = allunique(values) ? 0.0 : 1.0
for group in groups
    LS.constraint!(model, penalty, group)
end
```

```julia [MOI]
for group in groups
    MOI.add_constraint(model, MOI.VectorOfVariables(x[group]),
        CBLS.MOIAllDifferent(Int[], length(group)))
end
```

```julia [JuMP]
for group in groups
    @constraint(model, x[group] in CBLS.AllDifferent())
end
```

:::

## 3. Search and check the result

Check that the search found a solution before reading the digits.
If the budget runs out, feasibility may still be unknown.

::: code-group

```julia [Native]
options = LS.Options(iteration=1000, time_limit=Inf,
    print_level=:silent, log_mode=:silent, log_to_file=false,
    progress_mode=:none, process_threads_map=Dict(1 => 1))
solver = LS.solver(model; options)
LS.solve!(solver)
LS.has_solution(solver) || error("No solution found")
grid = reshape(collect(LS.best_values(solver)), 4, 4)
```

```julia [MOI]
MOI.set(model, MOI.Silent(), true)
MOI.set(model, MOI.RawOptimizerAttribute("use_progress_meter"), false)
MOI.set(model, MOI.TimeLimitSec(), nothing)
MOI.set(model, MOI.NumberOfThreads(), 1)
MOI.set(model, MOI.RawOptimizerAttribute("iteration"), 1000)
MOI.optimize!(model)
MOI.get(model, MOI.PrimalStatus()) == MOI.FEASIBLE_POINT ||
    error("No solution found")
grid = reshape(MOI.get(model, MOI.VariablePrimal(), x), 4, 4)
```

```julia [JuMP]
set_silent(model)
set_attribute(model, "use_progress_meter", false)
set_attribute(model, JuMP.MOI.NumberOfThreads(), 1)
unset_time_limit_sec(model)
set_attribute(model, "iteration", 1000)
optimize!(model)
primal_status(model) == JuMP.MOI.FEASIBLE_POINT || error("No solution found")
grid = reshape(value.(x), 4, 4)
```

:::

Check the clues, rows, columns and boxes directly on the returned matrix.
This independent check can catch an error in the construction of the groups.

```julia
digits(v) = sort(vec(v)) == 1:4
@assert all(i -> clues[i] == 0 || clues[i] == grid[i], eachindex(clues))
@assert all(digits, eachrow(grid)) && all(digits, eachcol(grid))
@assert all(digits(grid[i:i+1, j:j+1]) for i in (1, 3), j in (1, 3))
```

| Row | First | Second | Third | Fourth |
|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 |
| 2 | 3 | 4 | 1 | 2 |
| 3 | 2 | 1 | 4 | 3 |
| 4 | 4 | 3 | 2 | 1 |

A standard nine-by-nine Sudoku uses the same construction with 81 cells,
nine digits, and 27 groups of nine. The boxes span three rows and three
columns each.
