# ConstraintDomains.jl

```@meta
CurrentModule = ConstraintDomains
```

A domain specifies the values a variable may take. A discrete domain can
represent a choice of shifts. A continuous domain can represent the time
a job starts. Checking a value against its domain is independent of
checking constraints between variables.

## Repeated sampling

```@example sampling
using ConstraintDomains, Random
layout = prepare_domains(Int, (domain(1:5), domain(8:16)))
rng = Xoshiro(42)
draw = sample_domains!(rng, layout)
@assert accepts_assignment(layout, draw)
```

The next automatic draw overwrites the borrowed vector. Copy it to retain a snapshot. For concurrent draws on one unchanged layout, supply an independent destination and RNG per task.

When comparing samplers, measure the first draw separately. For repeated draws,
prepare the layout once, warm it up and measure `sample_domains!(rng, layout)`.
Include a copy in the measurement only if your application retains each draw.
See the [PerfChecker guide](https://perfchecker.mirageinteractive.fr/guide/overview.html)
for configuring a measurement.

```@docs; canonical=false
PreparedDomains
prepare_domains
sample_domains!
accepts_assignment
replace_domain!
```

## Commons

```@docs; canonical=false
AbstractDomain
EmptyDomain
domain
domain_size
get_domain
to_domains
```

### Extension to Base module

```@docs; canonical=false
Base.in
Base.rand
Base.isempty
Base.string
```

## Continuous

```@docs; canonical=false
ContinuousDomain
Intervals
domain
domain_size
merge_domains
intersect_domains
intersect_domains!
```

### Extension to Base module

```@docs; canonical=false
Base.length
Base.rand
Base.in
Base.string
```

## Discrete

```@docs; canonical=false
DiscreteDomain
SetDomain
RangeDomain
ArbitraryDomain
domain
domain_size
add!
merge_domains
intersect_domains
```

### Extension to Base module


```@docs; canonical=false
Base.delete!
Base.length
Base.rand
Base.in
Base.string
```

## General

```@docs; canonical=false
Base.eltype
Base.convert
```

## Exploration

Complete exploration visits the product of the domains. Sampling can
reduce the work, but a sample containing no solution cannot establish
infeasibility. The [ConstraintExplorer example](../solvers/40_constraint_explorer.md)
shows how to check specific assignments in JuMP.

```@docs; canonical=false
Explorer
ExploreSettings
explore!
explore
```

## Parameters

```@docs; canonical=false
BoolParameterDomain
DimParameterDomain
IdParameterDomain
FakeAutomaton
ConstraintCommons.accept
fake_automaton
LanguageParameterDomain
OpParameterDomain
PairVarsParameterDomain
ValParameterDomain
ValsParameterDomain
Base.rand
generate_parameters
```
