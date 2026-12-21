# Interacting with Constraints in Julia

```@meta
CurrentModule = Constraints
```

*Constraints.jl* is a pivotal package within Julia Constraints, designed to facilitate the definition, manipulation, and application of constraints in constraint programming (CP).

It also acts as a catalog of various information and features learned about constraints by the learning part of the ecosystem. Per design, we only store the practical information extracted by those tools and not the heavy machinery.

## Usual Parameters

The usual constraints of Julia Constraints are heavily inspired by the core constraints of the *XCSP3-core* standard. The main difference lies in the name chosen to describe the different parameters those core constraints can have.

In *XCSP3*, the parameters are described based on their roles, which the user can find as keyword argument in the `xcsp_` prefixed collection of constraints (for instance `xcsp_all_different`). In our the Julia Constraints API (`JC-API`), the keyword arguments correspond to the nature of each parameter.

```@docs; canonical=false
USUAL_CONSTRAINT_PARAMETERS
```

## Concepts, penalties, and QUBO matrices

One major use of this collection of usual constraints is to extract the
`concept` or the penalty function (`penalty_f`) of a given constraint.

```@docs; canonical=false
concept
```

A penalty measures violation rather than Boolean satisfaction. The default
constraint penalty returns ``0.`` for a satisfying assignment and ``1.``
otherwise; named profiles can provide finer guidance. An exact penalty is zero
exactly on satisfying assignments within its validated scope. A surrogate can
guide search, but it cannot certify satisfaction, trigger an unjustified SAT
stop, or replace the objective.

`concept_penalty` builds an exact penalty from a Boolean concept. Its weight
is unit by default and must be finite and strictly positive. `make_penalty`
constructs a penalty for a constraint identity, and `bind_penalty` binds its
parameters in a `BoundPenalty`. The constraint field is `Constraint.penalty`.

Efficient versions of `penalty_f` are either hand-coded or generated through
`CompositionalNetworks.jl`.

```@docs; canonical=false
penalty_f
```

Finally, another use is to provide `QUBO` matrices of those usual constraints
through `QUBOConstraints.jl`. The syntax and interface for this feature are
still a work in progress.

### Penalty migration

The 0.x API uses one penalty vocabulary and provides no compatibility aliases.
Only this migration section lists the former names:

| Area | Former name | Current name |
|---|---|---|
| Constraints | `ConceptError` | `ConceptPenalty` |
| Constraints | `Constraint.error` | `Constraint.penalty` |
| Constraints | `error_f` | `penalty_f` |
| Constraints | `concept_error` | `concept_penalty` |
| Constraints | `make_error` | `make_penalty` |
| Constraints | `bind_error` | `bind_penalty` |
| Constraints | `BoundError` | `BoundPenalty` |
| LocalSearchSolvers | `get_error` | `get_penalty` |
| LocalSearchSolvers | `CompiledCompositionError` | `CompiledCompositionPenalty` |
| CBLS | `CBLS.Error` | `CBLS.Penalty` |
| CBLS | `CBLS.MOIError` | `CBLS.MOIPenalty` |

Julia exceptions and diagnostic logging retain their existing meanings.

### Penalty libraries

`penalty_profile` returns a `PenaltyProfile`; `PENALTY_PROFILES` indexes the
reference candidates.
`PenaltyLibrary` is an independent collection populated before model
preparation. Use `register_penalty!` for reference profiles, Julia functions,
or portable compositions, and `select_penalty` to resolve a candidate during
preparation. Selection checks constraint identity, semantic version, variant,
signature, arity, and domain. An explicitly requested incompatible profile is
rejected; a library without a preference or policy leaves the native default
unchanged.

Libraries do not mutate global defaults or other models. Pass the same library
to native and CBLS routes with `penalties=library`, and optionally provide
`penalty_policy=policy`. Reference profiles remain distinct from
`Constraint.penalty`: adding a candidate does not silently change a default.

Use `save_penalties(path, library)` and `load_penalties(path)` for versioned,
portable profiles and compositions. Opaque Julia functions, workspaces, tasks,
closures, and compiled caches are not serialized.

## Usual Constraints

We provide a couple of methods to navigate the usual constraints extracted from *XCSP3-Core*.

```@docs; canonical=false
USUAL_CONSTRAINTS
describe
constraints_parameters
constraints_descriptions
```
