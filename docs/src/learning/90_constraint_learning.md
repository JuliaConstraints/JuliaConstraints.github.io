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
