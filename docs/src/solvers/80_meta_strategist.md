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

The example needs no separate workspace. For array workloads, store reusable
buffers in the execution context and pass it to each phase. Give simultaneous
executions independent mutable state. If phases hold mutable state as well,
use independent kernels and check how external resources are copied.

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

A snapshot records the strategy choices. Keep any application data or
in-progress score separately.

To measure strategy execution, prepare the strategy once and time
`execute!(prepared.kernel, score)`. Reset the score before each sample so
the same input reaches the kernel. Measure preparation separately when the
strategy changes between calls. See [PerfChecker](https://perfchecker.mirageinteractive.fr/).

## API

```@autodocs
Modules=[MetaStrategist]
```
