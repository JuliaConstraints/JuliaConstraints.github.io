# Interacting with Constraints in Julia

```@meta
CurrentModule = Constraints
```

*Constraints.jl* is designed to facilitate the definition, manipulation, and application of constraints in constraint programming (CP).

!!! note
    It also acts as a catalog of various information and features learned about constraints by the learning part of the ecosystem. Per design, we only store the practical information extracted by those tools (such as CompositionalNetworks or QUBOConstraints) and not the heavy machinery (ConstraintLearning).

## Usual Constraints and Parameters

The usual constraints of Julia Constraints are heavily inspired by the core constraints of the *XCSP3-core* standard. The main difference lies in the name chosen to describe the different parameters those core constraints can have.

In *XCSP3*, the parameters are described based on their roles, which the user can find as keyword argument in the `xcsp_` prefixed collection of constraints (for instance `xcsp_all_different`). In our the Julia Constraints API (`JC-API`), the keyword arguments correspond to the nature of each parameter.

```@docs; canonical=false
USUAL_CONSTRAINT_PARAMETERS
```

We provide a couple of methods to navigate the usual constraints extracted from *XCSP3-Core*.

```@docs; canonical=false
USUAL_CONSTRAINTS
describe
constraints_parameters
constraints_descriptions
```

## Predicates and penalties

A predicate answers whether an assignment satisfies a constraint. For
example, `all_different` rejects both `[1, 1, 2]` and `[1, 1, 1]`.

```@docs; canonical=false
concept
```

A penalty can distinguish these assignments. The `:pair_conflicts` profile
counts equal pairs, so their scores are 1 and 3. The Boolean profile assigns
both a score of 1. Both profiles return zero for `[1, 2, 3]`. A learned
approximation can guide search while the predicate checks feasibility.

```@docs; canonical=false
penalty_f
```

For binary quadratic models, QUBOConstraints provides encodings and
decoding operations. Check feasibility on the original variables after
decoding the result.
