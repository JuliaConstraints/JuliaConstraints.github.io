# MetaStrategist.jl

A strategy specifies which operations to run and how they depend on each other.
The example uses a mutable score owned by the caller. The phase objects only
store the parameters needed to update it.

## Define the phases

```@example score
using MetaStrategist

struct AddScore
    points::Int
end

function (phase::AddScore)(score)
    score[] += phase.points
    return nothing
end

catalog = PhaseCatalog()
builder = (parameters, context) -> AddScore(parameters.points)
register_phase!(catalog, PhaseDefinition(:base, :add, builder;
    reads = (:score,), writes = (:score,)))
register_phase!(catalog, PhaseDefinition(:bonus, :add, builder;
    dependencies = (:base,), reads = (:score,), writes = (:score,)))
nothing # hide
```

## Resolve once

Choosing the bonus phase as a root includes its base dependency. Resolution
checks the required inputs and chooses an execution order.

```@example score
profile = StrategyProfile(:scoring, "1", (
    :base => PhaseChoice(:add; points = 2),
    :bonus => PhaseChoice(:add; points = 3),
))
plan = resolve_strategy(catalog, profile; roots = (:bonus,), inputs = (:score,))
prepared = prepare_strategy(plan)
score = Ref(0)
execute!(prepared.kernel, score)
@assert score[] == 5
score[]
```

## Run again

Use the same kernel when only the input data changes. Here the application
resets the score before each run. Omit the reset to accumulate changes.

```@example score
for initial in 10:20
    score[] = initial
    execute!(prepared.kernel, score)
    @assert score[] == initial + 5
end
score[]
```

The score example needs no separate workspace. For array workloads, pass a
caller-owned context to `execute!(prepared.kernel, context)` and store reusable
buffers there. Preparation context is separate and cold. Give simultaneous
executions independent contexts and kernels when phases hold mutable state.

## Check a strategy before tuning

Compare the result with a reference execution. Time preparation and repeated
execution separately. The first call can include compilation.

```@example score
reference = prepare_strategy(plan; mode = :reference)
other = Ref(20)
execute!(reference.kernel, other)
@assert other[] == score[]
saved = strategy_snapshot(plan)
@assert restore_strategy(catalog, saved).semantic_key == plan.semantic_key
nothing # hide
```

A snapshot records strategy choices, not application data, workspaces or
in-progress scores; keep those separately.

To measure strategy execution, prepare the strategy once and time
`execute!(prepared.kernel, score)`. Reset the score before each sample so
the same input reaches the kernel. Measure preparation separately when the
strategy changes between calls. See [PerfChecker](https://perfchecker.mirageinteractive.fr/).

## Choose a constraint representation

`select_representation` is an optional cold step before strategy preparation.
It loads no solver and filters by semantic identity and version, required
exactness and backend capabilities before ranking. Candidates and the context
are immutable named tuples; capabilities and requirements are treated as sets.

```@example representation_choice
using MetaStrategist

context = (; semantic_id=:sum, version=v"1.0.0",
    capabilities=(:cpu,), require_exact=true, evaluations=100)
native = (; name=:native, kind=:native, semantic_id=:sum,
    version=v"1.0.0", exactness=:exact, provenance="example",
    incremental=false, requirements=(), preparation_cost=50.0,
    evaluation_cost=2.0, memory=8, auxiliaries=0)
bridge = (; name=:bridge, kind=:bridge, semantic_id=:sum,
    version=v"1.0.0", exactness=:exact, provenance="example",
    incremental=true, requirements=(:cpu,), preparation_cost=5.0,
    evaluation_cost=0.5, memory=16, auxiliaries=2)
selection = select_representation(context, (native, bridge))
@assert selection.name === :bridge
@assert policy(context, (native, bridge)) === :bridge

plan = StrategyPlan(:sum_plan, ProblemDescriptor("sum-example"),
    :local_search, (selection.component,); resources=(:cpu,))
@assert only(plan.components).implementation === :bridge
choose_native = (context, admissible) -> :native
@assert select_representation(context, (native, bridge);
    policy=choose_native).name === :native
(; selected=selection.name, estimated_cost=selection.trace.estimated_cost)
```

The default policy minimizes `preparation_cost + evaluations * evaluation_cost`,
then uses evaluation and preparation costs, memory, auxiliaries, incrementality,
exactness and lexical name as tie-breakers. Native kind has no implicit
preference, and the evaluation count can change the choice. A custom policy
receives only admissible candidates sorted by name and must return one of their
names as a `Symbol`; an empty admissible set or an invalid result is an error.

The returned `component` can be inserted directly into a `StrategyPlan`, as
above. The deterministic `trace` records the normalized context, every candidate
and rejection reason, eligible names, and the selected identity, version,
requirements, costs and provenance. Replaying normalized inputs and a
deterministic policy reproduces the selection and trace without implicit
learning. Selection chooses a representation; it does not execute it.

## API

```@autodocs
Modules=[MetaStrategist]
```
