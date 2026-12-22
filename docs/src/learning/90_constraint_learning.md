# ConstraintLearning.jl

`ConstraintLearning.jl` fits penalty functions to examples and searches
for compositions that match a supplied predicate. Choose an
[interpretable network](10_compositional_networks.md) when you need to
inspect the selected operations, or a [quadratic model](22_qubo_learning.md)
when your application consumes binary features and a penalty matrix.

## Learning functions

```@docs; canonical=false
ConstraintLearning.icn
ConstraintLearning.qubo
ConstraintLearning.learn_composition
ConstraintLearning.learn_icn_composition
ConstraintLearning.learn_qubo_composition
ConstraintLearning.learn_bridge_composition
```

## Validate and persist a learned penalty

`register_learned_penalty!` checks a fitted composition on independent held-out
vectors containing both feasible and infeasible examples before adding it to a
`PenaltyLibrary`. The entry remains `:surrogate`: finite validation does not
prove exactness, so search must still use the original predicate to certify
satisfaction. Each `PenaltyLibrary()` is independent; no global default is
mutated.

The following complete example uses disjoint training and held-out domains. It
saves and reloads the library, then starts a fresh Julia process without
loading `ConstraintLearning` or a solver.

```@example penalty_library
using Constraints, ConstraintLearning

slots = ((:all_index_pairs,), (:first_indices,), (:second_indices,),
    (:gather,), (:gather,), (:compare,), (:reduce_boolean_score,))
training = vec([collect(row) for row in Iterators.product(fill(1:3, 3)...)])
heldout = vec([collect(row) for row in Iterators.product(fill(4:6, 3)...)])

learned = learn_icn_composition((;), training, allunique;
    operation_slots=slots, max_structural_candidates=5000, stop_at_first=true)
library = PenaltyLibrary()
register_learned_penalty!(library, :all_different, :pairs, learned, heldout;
    preferred=true)
entry = select_penalty(library, :all_different; arity=3)
@assert entry.candidate.exactness === :surrogate
@assert select_penalty(library, :all_different; arity=2) === nothing
@assert select_penalty(library, :all_different; arity=3, require_exact=true) === nothing
@assert all(x -> iszero(entry.evaluator(x)) == allunique(x), heldout)

mktempdir() do directory
    file = joinpath(directory, "learned.toml")
    save_penalties(file, library)
    restored = load_penalties(file)
    restored_entry = select_penalty(restored, :all_different; arity=3)
    @assert all(x -> iszero(restored_entry.evaluator(x)) == allunique(x), heldout)

    script = raw"""
    using Constraints
    @assert !any(m -> nameof(m) === :ConstraintLearning, values(Base.loaded_modules))
    library = load_penalties(ARGS[1])
    entry = select_penalty(library, :all_different; arity=3)
    @assert entry.candidate.exactness === :surrogate
    for row in Iterators.product(fill(1:6, 3)...)
        @assert iszero(entry.evaluator(collect(row))) == allunique(row)
    end
    """
    project = dirname(Base.active_project())
    run(`$(Base.julia_cmd()) --startup-file=no --project=$project -e $script $file`)
    nothing
end
```

The TOML file is data-only: loading never evaluates Julia code and does not
restore workspaces or incremental state.

`save_penalties` accepts registered reference profiles and supported portable
compositions; opaque Julia functions are rejected. `load_penalties` validates
the versioned data and restores only registered profiles and built-in
operations. Selection can use an explicit name, a preference or a policy, and
checks arity, signature, variant, domain and version. `require_exact=true`
excludes surrogate entries.

## Penalty library API

```@docs; canonical=false
Constraints.PenaltyLibrary
Constraints.register_penalty!
Constraints.select_penalty
Constraints.save_penalties
Constraints.load_penalties
ConstraintLearning.register_learned_penalty!
```
