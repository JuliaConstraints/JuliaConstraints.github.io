# CompositionalNetworks.jl

```@meta
CurrentModule = CompositionalNetworks
```

An interpretable compositional network (ICN) combines named operations to
score an assignment. The built-in layers can also be used independently.
For example, count repeated occurrences by inspecting earlier entries.

```@example score
using CompositionalNetworks
values = [1, 2, 2, 2]
earlier = Transformation.fn.count_equal_left(values)
@assert earlier == [0, 0, 1, 2]
cost = Aggregation.fn.count_positive(earlier)
@assert cost == 2
cost
```

The cost is the number of excess occurrences. Three occurrences of the
same value require two replacements to make every entry distinct, assuming
enough alternative values are available.

## Utilities

After selecting a valid network, check `incremental_supported(network)`
before compiling it for repeated local changes. Each independent search
should create its own state with `incremental_state(score, values)`.

```@docs; canonical=false
AbstractICN
ICN
check_weights_validity
evaluate
incremental_composition
incremental_state
incremental_candidate_value!
```

## Metrics

```@docs; canonical=false
hamming
minkowski
manhattan
weights_bias
zero_set_loss
```

## Persistent compositions

`composition_record(compiled)` returns a versioned, TOML-compatible snapshot
of a supported compiled standard ICN or wired primitive graph.
`restore_composition(record)` rebuilds it after TOML parsing. Records preserve
the grammar, selected operations, weights, connections, parameter names and
representable constants. They contain no Julia source, closures, tasks,
workspaces, caches or solver state. Create workspaces and incremental state
locally after restoration.

Standard ICN snapshots must come directly from `composition(::ICN)` with
package-generated callables and unmodified built-in layer catalogues. Wired
primitive snapshots accept only validated graphs and whitelisted operations.
Unknown fields, versions, layers, operations, invalid weights and unsupported
constants throw `ArgumentError`; record text is never evaluated as Julia code.
Runtime keyword values are not captured, so supply them again when calling the
restored composition. See [ConstraintLearning.jl](90_constraint_learning.md)
for saving and reloading a complete penalty library offline.

```@docs; canonical=false
composition_record
restore_composition
```
