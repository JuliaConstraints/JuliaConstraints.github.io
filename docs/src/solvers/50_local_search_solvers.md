# LocalSearchSolvers.jl

LocalSearchSolvers explores candidate assignments by making local changes.
A penalty returns a finite, nonnegative score. For an exact penalty, zero means
satisfaction; a surrogate only guides search. An objective ranks feasible
assignments.

## Penalty callbacks and libraries

A direct function or compiled composition passed to `constraint!` bypasses
catalogue lookup. For semantic constraints, `Constraints.PenaltyLibrary` is an
independent catalogue. Entries are matched by semantic identity and version,
variant, parameter signature, arity and domain. Selection happens once when the
constraint is posted, before candidate evaluation.

```@example ls_library
using Constraints
import LocalSearchSolvers as LS

function duplicates(values; X=nothing)
    Float64(length(values) - length(unique(values)))
end

library = PenaltyLibrary()
register_penalty!(library, :all_different, :duplicates, duplicates;
    arity=3, exactness=:exact, preferred=true)
policy = (context, candidates) -> argmin(c ->
    (c.evaluation_cost, c.preparation_cost, string(c.name)), candidates).name

m = LS.model(; penalties=library, penalty_policy=policy)
vars = [LS.variable!(m, LS.domain(1:4)) for _ in 1:3]
constraint_id = LS.constraint!(m, :all_different, vars)
selected = LS.penalty_selection(m, constraint_id)
@assert selected.candidate.name === :duplicates
@assert iszero(LS.compute_costs(m, [1, 2, 3], nothing))
@assert LS.compute_costs(m, [1, 1, 3], nothing) > 0
(; constraint=constraint_id, penalty=selected.candidate.name)
```

Use `LS.constraint!(m, :all_different, vars; profile=:duplicates)` to force a
compatible entry. An explicit profile takes precedence over the policy; the
policy takes precedence over `preferred=true`. Without a match, the standard
native penalty remains in use. An explicitly forced incompatible profile throws
`ArgumentError`.

Functions and compositions registered directly default to `exactness=:surrogate`.
Non-exact selections are guarded by the original Boolean concept, so a surrogate
cannot certify satisfaction or change the objective. Use `:exact` only when the
zero set is known for the declared signature and domain; it is exact for the
parameter-free all-different callback above. Registered profiles and portable
compositions can be saved with `save_penalties` and restored with
`load_penalties`; opaque functions are memory-only, and workspaces are never
serialized.

## From XCSP3 to a native model

Load XCSP3 to use its optional adapter. The example uses a three-variable
permutation and records the choice made when the constraint is posted.

```@example ls_library
import XCSP3, MetaStrategist

instance = XCSP3.parse_instance("""
    <instance format="XCSP3" type="CSP">
      <variables><array id="x" size="[3]">1..3</array></variables>
      <constraints><allDifferent>x[]</allDifferent></constraints>
    </instance>
    """)
native = LS.model(instance; penalties=library,
    penalty_policy=MetaStrategist.select_representation, penalty_evaluations=100)
choice = LS.penalty_selection(native, 1)
@assert choice.decision.trace.context.evaluations == 100
@assert LS.compute_costs(native, [2, 3, 1], nothing) == 0
choice.candidate.name
```

The same library works through CBLS. The native path requires only
LocalSearchSolvers and XCSP3 for a model with default penalties.
Bounded real variables are supported for affine satisfaction problems,
including open intervals. The adapter rejects real objectives, unbounded
domains and nonlinear real expressions.

## Run a search

Use the [development environment](@ref run-the-development-examples)
to run this example with the same packages as the guide.

This example assigns four integer values between one and four. Their sum
must be at least four, and we want the smallest feasible sum. Every initial
assignment is feasible, so the example can check the reported objective
without relying on a particular random trajectory.

```@example search
import LocalSearchSolvers as LS
using Random
Random.seed!(42)
m = LS.model()
for _ in 1:4
    LS.variable!(m, LS.domain(1:4))
end
LS.constraint!(m, (x; X) -> max(0.0, 4.0 - sum(x)), 1:4)
LS.objective!(m, sum)
options = LS.Options(iteration=64, time_limit=Inf, print_level=:silent,
    log_mode=:silent, log_to_file=false, progress_mode=:none,
    process_threads_map=Dict(1 => 1))
s = LS.solver(m; options)
LS.solve!(s)
@assert LS.has_solution(s)
assignment = collect(LS.best_values(s))
@assert all(x -> x in 1:4, assignment)
@assert sum(assignment) == LS.best_value(s)
(; assignment, score=LS.best_value(s), steps=LS.iterations(s))
```

The constraint callback receives its scoped values in variable order.
Accept the keyword `X` when using scratch; plain one-argument functions are
adapted automatically. Treat values as read-only and keep neither argument after the
callback returns.

## Repeat a search

Call `solve!` again on the same solver. The solver automatically reuses its
private buffers where the layout allows. Each call starts a new search.

```@example search
LS.solve!(s)
@assert LS.has_solution(s)
@assert LS.iterations(s) == 64
(; first=assignment, second=collect(LS.best_values(s)))
```

Check `has_solution` before using a candidate as feasible. A finite search
budget gives no guarantee of optimality. For long-lived results, copy the
values you need. Use a deep copy if values themselves contain mutable data.

## Reuse workspaces safely

A callback may declare `X` for borrowed, trajectory-owned scratch. Treat
`values` as read-only. Initialize scratch cells before reading them, and retain
neither `values` nor `X` after the callback returns. Plain one-argument
functions are adapted automatically.

For compiled compositions, the required workspace is determined before search:

| Kind | Reused storage |
| --- | --- |
| `:none` | No scratch buffer is needed. |
| `:matrix` | A matrix with rows for the constraint scope and the declared columns. |
| `:events` | Event storage with capacity based on twice the constraint arity. |

Event buffers can be shared by constraints of the same arity within one
trajectory, but not across trajectories. Do not pass `X` as a composition
parameter: it is reserved for the search trajectory. Workspaces are not part of
a saved penalty library.

Repeated `solve!` calls reuse compatible private buffers on the same solver,
but each call starts a new search with fresh assignment and cost caches. Use
independent solvers for concurrent searches. Continuing one trajectory across
budgets requires the optional prepared-unit API (`prepare_unit`, `run_episode!`
and `reset_unit!`) with MetaStrategist loaded; ordinary `solve!` does not resume
that trajectory.

## Measure a repeated search

Keep the solver alive and warm up `LS.solve!(s)` before timing it. Keep
the iteration budget and thread count fixed. Check `LS.iterations(s)` after
each run to catch searches that ended early. Measure model construction in
a separate [PerfChecker](https://perfchecker.mirageinteractive.fr/) scenario.
A snapshot of the incumbent can allocate even when the candidate evaluation
reuses its buffers.

## API

```@autodocs
Modules=[LocalSearchSolvers]
```
