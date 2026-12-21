# Learning about Constraints

Start with [CompositionalNetworks.jl](10_compositional_networks.md) to compose and inspect a scoring rule, [QUBOConstraints.jl](20_qubo_constraints.md) to encode a quadratic objective, or [ConstraintLearning.jl](90_constraint_learning.md) to fit a penalty from examples.

## Offline reuse

See [ConstraintLearning.jl](90_constraint_learning.md) for held-out validation,
independent penalty libraries, versioned TOML persistence, and reloading in a
fresh Julia session without the trainer. CompositionalNetworks records store
portable data rather than closures or workspaces.

## Parameters


One major challenge of learning the features of constraints is exploring the domains of parameters. To tackle this issue, we provide some way to generate parameters from variables' domains.

```@docs; canonical=false
ConstraintDomains.BoolParameterDomain
ConstraintDomains.DimParameterDomain
ConstraintDomains.IdParameterDomain
ConstraintDomains.FakeAutomaton
ConstraintCommons.accept
ConstraintDomains.fake_automaton
ConstraintDomains.LanguageParameterDomain
ConstraintDomains.OpParameterDomain
ConstraintDomains.PairVarsParameterDomain
ConstraintDomains.ValParameterDomain
ConstraintDomains.ValsParameterDomain
ConstraintDomains.generate_parameters
```

## Sample a parameter

An operation may need a target value. Sample its parameter domain and then
draw a value from it. Supply the same generator to both steps for reproducibility.

```@example parameter
using ConstraintDomains, Random
rng = Xoshiro(42)
domains = [domain(1:3), domain(4:6)]
target = ConstraintDomains.generate_parameters(rng, domains, :val)
value = rand(rng, target)
@assert value in 1:6
value
```
