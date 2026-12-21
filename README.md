# Julia Constraints

[![SciML Code Style](https://img.shields.io/static/v1?label=code%20style&message=SciML&color=9558b2&labelColor=389826)](https://github.com/SciML/SciMLStyle)
[![Chat: Mattermost](https://img.shields.io/badge/chat-mattermost-blueviolet.svg)](https://nohost.iijlab.net/chat/signup_user_complete/?id=nnuc1g14gtrqtnas6thu193xmr)
[![Website: JuliaConstraints](https://img.shields.io/badge/website-JuliaConstraints-informational.svg)](https://juliaconstraints.github.io/)

*A Toolkit for Constraint Programming in Julia!*

**Mirage Interactive** leads the development of Julia Constraints.

The [Julia Constraints](https://github.com/JuliaConstraints) organization serves as a hub for resources to create, understand, and solve optimization through the lens of Constraint Programming.  Our goal is to make Constraint Programming accessible and efficient for users at all levels of expertise, by providing a comprehensive suite of tools.

Most tools integrate seamlessly with [JuMP](https://jump.dev/), a popular Julia package for mathematical optimization.

## Ecosystem overview

### Core packages

The foundation of common packages that provide essential features for constraint programming ensures that users possess the fundamental tools required for their projects.

- **[ConstraintCommons.jl](https://github.com/JuliaConstraints/ConstraintCommons.jl)** is designed to make constraint programming solutions in Julia interoperable. It provides shared structures, abstract types, functions, and generic methods used by both basic feature packages and learning-oriented packages.
- **[ConstraintDomains.jl](https://github.com/JuliaConstraints/ConstraintDomains.jl)** focuses on the definition and manipulation of variable domains, which are used to solve constraint programming problems. This package provides the infrastructure needed to specify both discrete and continuous domains, allowing a wide range of constraint programming applications.
- **[Constraints.jl](https://github.com/JuliaConstraints/Constraints.jl)** is a key component, specifically designed to facilitate the definition, manipulation, and application of constraints in constraint programming. This package is central to handling both standard and complex constraints, making it an indispensable tool for developers and researchers working in CP.
- **[ConstraintModels.jl](https://github.com/JuliaConstraints/Constraintmodels.jl)** is a package for Julia Constraints' solvers that stores Constraint Programming models.

### Learning and Translation Tools

Use a learned penalty to score assignments, or translate descriptions and data into a model for further processing.

- **[CompositionalNetworks.jl](https://github.com/JuliaConstraints/Compositionalnetworks.jl)** provides interpretable compositional networks (*ICN*), a combinatorial variant of neural networks that allows the user to obtain interpretable results, unlike regular artificial neural networks.
- **[QUBOConstraints.jl](https://github.com/JuliaConstraints/QUBOConstraints.jl)** is a package that can (automatically) learn QUBO matrices from optimization constraints.
- **[ConstraintsTranslator.jl](https://github.com/JuliaConstraints/ConstraintsTranslator.jl)** translates descriptions and data into XCSP3 instances with a caller-supplied formalizer.
- **[XCSP3.jl](https://github.com/JuliaConstraints/XCSP3.jl)** reads and writes instances and checks assignments.
- **[ConstraintLearning.jl](https://github.com/JuliaConstraints/ConstraintLearning.jl)** is a common interface that integrates the various components outlined above.

### Solvers

We offer a variety of solvers, from native Julia solvers to interfaces with JuMP for external CP solvers, to cater to various problem-solving needs.

- **[LocalSearchSolvers.jl](https://github.com/JuliaConstraints/LocalSearchSolvers.jl)** is a Julia native framework to (semi-)automatically build Constraint-based Local Search solvers. It serves as a basic for the experimental design or core and learning oriented packages in Julia Constraints.
- **[CBLS.jl](https://github.com/JuliaConstraints/CBLS.jl)** a MOI/JuMP interface for the above framework!
- **[CPLEXCP.jl](https://github.com/JuliaConstraints/CPLEXCP.jl)** a Julia interface for CPLEX CP Optimizer.
- **[ConstraintExplorer.jl](https://github.com/JuliaConstraints/ConstraintExplorer.jl)** enumerates finite configurations or checks supplied candidates through JuMP.
- **[JaCoP.jl](https://github.com/JuliaConstraints/JaCoP.jl)** a Julia interface for the JaCoP constraint-programming solver.

#### JuMP extras

Constraint Programming is slowly making steps into the main JuMP components. However, some extra resources are available as

- **[ConstraintProgrammingExtensions.jl](https://github.com/JuliaConstraints/ConstraintProgrammingExtensions.jl)** provides extensions to MathOptInterface to support constraint programming.
- **[JuCP.jl](https://github.com/JuliaConstraints/JuCP.jl)** similarly provides extensions to JuMP.

#### Meta-solving

**MetaStrategist.jl** prepares reusable strategies from application-defined phases.


For timing and allocation measurements, see the [PerfChecker documentation](https://perfchecker.mirageinteractive.fr/).

## Contributors

We thank the [JuMP-dev community](https://jump.dev/) and the developers and researchers who contribute code, examples and documentation.

### Past contributors

We thank [IIJ Research Lab](https://www.iijlab.net/en/) for its contributions to the early development of Julia Constraints.
