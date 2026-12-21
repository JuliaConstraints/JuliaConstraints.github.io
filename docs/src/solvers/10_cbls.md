# CBLS.jl

CBLS exposes constraint-based local search through MathOptInterface (MOI).
Use finite variable domains and check the result status before reading a
solution. A local search may return a feasible incumbent without a proof of
global optimality.

## Minimize a finite-domain variable

Install `CBLS` and `MathOptInterface` in your application environment.
This example sets a fixed budget and disables the time limit so that
compilation cannot consume the search budget.

```@example tutorial
import CBLS
import MathOptInterface as MOI

opt = CBLS.Optimizer()
MOI.set(opt, MOI.Silent(), true)
MOI.set(opt, MOI.NumberOfThreads(), 1)
MOI.set(opt, MOI.RawOptimizerAttribute("use_progress_meter"), false)
MOI.set(opt, MOI.RawOptimizerAttribute("iteration"), 64)
MOI.set(opt, MOI.TimeLimitSec(), nothing)
x = MOI.add_variable(opt)
MOI.add_constraint(opt, x, CBLS.DiscreteSet([1, 2, 3]))
MOI.set(opt, MOI.ObjectiveSense(), MOI.MIN_SENSE)
MOI.set(opt, MOI.ObjectiveFunction{MOI.VariableIndex}(), x)
MOI.optimize!(opt)
@assert MOI.get(opt, MOI.ResultCount()) == 1
value = MOI.get(opt, MOI.VariablePrimal(), x)
@assert value in 1:3
@assert MOI.get(opt, MOI.ObjectiveValue()) == value
(; value, status=MOI.get(opt, MOI.TerminationStatus()))
```

## Edit and solve again

Tightening the domain invalidates the previous result. The next search
must return the only remaining value.

```@example tutorial
MOI.add_constraint(opt, x, MOI.GreaterThan(3))
@assert MOI.get(opt, MOI.ResultCount()) == 0
@assert MOI.get(opt, MOI.TerminationStatus()) == MOI.OPTIMIZE_NOT_CALLED
MOI.optimize!(opt)
@assert MOI.get(opt, MOI.VariablePrimal(), x) == 3
MOI.get(opt, MOI.ObjectiveValue())
```

An inconsistent intersection can be detected before search.

```@example tutorial
MOI.add_constraint(opt, x, MOI.LessThan(2))
MOI.optimize!(opt)
@assert MOI.get(opt, MOI.ResultCount()) == 0
@assert MOI.get(opt, MOI.TerminationStatus()) == MOI.INFEASIBLE
```

## Custom penalties

`CBLS.Penalty(f)` is the JuMP vector-set API. The callback receives the
scoped values and returns a finite, nonnegative real. Zero denotes satisfaction
for an exact callback; a surrogate only guides the search. This complete
example uses an exact all-different penalty and a fixed search budget.

```@example cbls_penalty
import CBLS
import JuMP
import Random

Random.seed!(42)
model = JuMP.Model(CBLS.Optimizer)
JuMP.set_silent(model)
JuMP.set_optimizer_attribute(model, "iteration", 256)
JuMP.set_optimizer_attribute(model, "threads", 1)
JuMP.set_optimizer_attribute(model, "use_progress_meter", false)
JuMP.set_optimizer_attribute(model, "log_to_file", false)
JuMP.set_optimizer_attribute(model, "progress_mode", :none)
JuMP.set_time_limit_sec(model, nothing)
JuMP.@variable(model, 1 <= x[1:3] <= 3, Int)
duplicates = values -> Float64(length(values) - length(unique(values)))
JuMP.@constraint(model, x in CBLS.Penalty(duplicates))
JuMP.optimize!(model)
@assert JuMP.result_count(model) == 1
values = JuMP.value.(x)
@assert length(unique(values)) == 3
(; values, status=JuMP.termination_status(model))
```

For direct MOI, construct `CBLS.MOIPenalty(callback, dimension)` and add it to
`MOI.VectorOfVariables(indices)`; the dimension must match the vector.
`CBLS.Penalty` is converted to that carrier by `JuMP.moi_set`; both explicit
callbacks bypass library selection. A callback that needs scratch may accept
the keyword `X`; never retain `values` or `X` after the callback returns.

## Share a penalty library

`Constraints.PenaltyLibrary` is populated before model preparation. Pass the
same instance to native `LocalSearchSolvers.model` and `CBLS.Optimizer`.
Supported semantic MOI and CPE constraints use the same native selector; an
explicit `CBLS.Penalty` or `CBLS.MOIPenalty` callback is not replaced.

```@example cbls_library
import CBLS
import Constraints
import LocalSearchSolvers as LS
import MathOptInterface as MOI
import Random

Random.seed!(42)
library = Constraints.PenaltyLibrary()
profile = Constraints.penalty_profile(:all_different, :repair)
Constraints.register_penalty!(library, profile; arity=3, preferred=true)

native = LS.model(; penalties=library)
native_vars = [LS.variable!(native, LS.domain(1:3)) for _ in 1:3]
LS.constraint!(native, :all_different, native_vars)

opt = CBLS.Optimizer(; penalties=library)
MOI.set(opt, MOI.Silent(), true)
MOI.set(opt, MOI.NumberOfThreads(), 1)
MOI.set(opt, MOI.RawOptimizerAttribute("iteration"), 256)
MOI.set(opt, MOI.RawOptimizerAttribute("use_progress_meter"), false)
MOI.set(opt, MOI.RawOptimizerAttribute("log_to_file"), false)
MOI.set(opt, MOI.RawOptimizerAttribute("progress_mode"), :none)
MOI.set(opt, MOI.TimeLimitSec(), nothing)
x = MOI.add_variables(opt, 3)
for variable in x
    MOI.add_constraint(opt, variable, CBLS.DiscreteSet(1:3))
end
MOI.add_constraint(opt, MOI.VectorOfVariables(x), MOI.AllDifferent(3))
MOI.optimize!(opt)
@assert MOI.get(opt, MOI.ResultCount()) == 1
values = [MOI.get(opt, MOI.VariablePrimal(), variable) for variable in x]
@assert length(unique(values)) == 3
(; values, status=MOI.get(opt, MOI.TerminationStatus()))
```

An optional `penalty_policy(context, candidates)` can be passed to both
constructors. `Constraints.save_penalties(path, library)` and
`Constraints.load_penalties(path)` support registered profiles and portable
compositions only. Opaque Julia functions remain in memory; files never contain
workspaces, closures, compiled caches or solver state.

## Measure model reuse

Keep the optimizer when tightening a bound. Each call to `MOI.optimize!`
still prepares an independent search state. To measure that cost with
[PerfChecker](https://perfchecker.mirageinteractive.fr/), prepare the
finite-domain model once and run repeated searches **before** adding the
contradictory bound. Otherwise the measurement only covers early rejection.
Verify the result count and feasibility outside the timed call.

Each `MOI.optimize!` prepares independent trajectory-owned workspaces; reusing
the optimizer does not resume the previous trajectory or share callback scratch.
`MOI.empty!` clears model contents but retains the library and policy. Use
separate optimizers for concurrent searches.

## API

```@autodocs
Modules=[CBLS]
```
