# Choose a Julia Constraints package

Start with the input you already have. Each entry point can be used on its
own. Julia installs the dependencies of the package you choose.

## Model, exchange or solve

| Starting point | First package to open | What you get |
|---|---|---|
| An XML model and a candidate assignment | [XCSP3](41_xcsp3.md) | A parsed instance and a check of the candidate |
| A description, data and a formalization function | [ConstraintsTranslator](../learning/30_constraints_translator.md) | An XCSP3 instance |
| A finite model to enumerate or a list of candidates | [ConstraintExplorer](../solvers/40_constraint_explorer.md) | Feasible and infeasible configurations |
| A JuMP model for local search | [CBLS](../solvers/10_cbls.md) | A MathOptInterface optimizer |
| A constraint that needs reformulation | [ConstraintProgrammingExtensions](42_cpe.md) | A bridge to simpler MathOptInterface constraints |
| A neighborhood search you want to configure directly | [LocalSearchSolvers](../solvers/50_local_search_solvers.md) | Control over search and stopping criteria |
| Several operations you want to schedule and repeat | [MetaStrategist](../solvers/80_meta_strategist.md) | A prepared sequence of phases |

For example, if you receive an XML instance, open it directly with XCSP3.
If you start from a description, use ConstraintsTranslator first. In both
cases you can check a proposed assignment with XCSP3. Choosing a search
algorithm is a separate decision.

## Build and evaluate constraints

[ConstraintDomains](../constraints/62_constraint_domains.md) describes the
possible values of each variable. [Constraints](../constraints/63_constraints_jl.md)
evaluates relationships between them. The [model catalog](../constraints/40_constraint_models.md)
in ConstraintModels provides examples that combine variables and constraints.

[ConstraintCommons](../constraints/60_constraint_commons.md) supplies shared
structures such as automata. [PatternFolds](../constraints/61_pattern_folds.md)
represents repeating data compactly. Both are useful outside a search loop.

## Learn or encode

Use [ConstraintLearning](../learning/90_constraint_learning.md) for learning
from examples. To work directly with interpretable networks, see
[CompositionalNetworks](../learning/10_compositional_networks.md).
For a quadratic model over binary variables, see
[QUBOConstraints](../learning/20_qubo_constraints.md).

## Repeat a computation

Keep the prepared domain layout, verifier or strategy between calls.
Its internal storage is managed by the package. For example, a prepared
domain layout can reuse the same result vector for successive samples.
Copy a sample before the next draw if it must remain available. When
tasks run concurrently, give each task its own destination and random
number generator. See the [domain guide](../constraints/62_constraint_domains.md)
for the destination-taking method.

Use [PerfChecker](https://perfchecker.mirageinteractive.fr/) to measure setup separately
from repeated calls. Check the returned values before comparing timings.

## [Run the development examples](@id run-the-development-examples)

For a single registered package, use Julia’s package manager as usual.
For example, `import Pkg; Pkg.add("ConstraintExplorer")` installs the
released version of ConstraintExplorer.

To run all the examples on this site, use Julia 1.12 or later and the
[documentation project](https://github.com/JuliaConstraints/JuliaConstraints.github.io/blob/main/docs/Project.toml).
It selects the development branches together, so a newer interface does
not get paired with an older solver.

```sh
git clone https://github.com/JuliaConstraints/JuliaConstraints.github.io.git
cd JuliaConstraints.github.io
julia --project=docs -e 'using Pkg; Pkg.instantiate()'
julia --project=docs
```

This leaves your default Julia environment unchanged. To refresh the
development branches later, run `import Pkg; Pkg.update()` in that project.
