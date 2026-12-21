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
