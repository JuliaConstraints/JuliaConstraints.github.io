```@raw html
---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: "Julia Constraints"
  text: "Model Smoothly Decide Wisely"
  tagline: A Toolkit for Constraint Programming
  image:
    src: /logo.png
    alt: JuliaConstraints
  actions:
    - theme: brand
      text: Model, Learn, and Solve!
      link: /cp/40_ecosystem
    - theme: alt
      text: View on Github
      link: https://github.com/JuliaConstraints/JuliaConstraints.github.io

features:
  - icon: <img width="64" height="64" src="JuMP-logo-dark.png" alt="JuMP.jl"/>
    title: JuMP.jl
    details: Model optimization problems via JuMP.jl!
    link: "https://jump.dev/"
  - icon: <img width="64" height="64" src="perfchecker-logo.png" alt="PerfChecker.jl"/>
    title: PerfChecker.jl
    details: Documentation for measuring runtime and allocations
    link: "https://perfchecker.mirageinteractive.fr/"
  - icon: <img width="64" height="64" src="pluto-logo.png" alt="Pluto.jl"/>
    title: Pluto.jl
    details: Simple, reactive programming environment via Julia notebooks
    link: "https://plutojl.org/"
---
```

```@raw html
<p style="margin-bottom:2cm"></p>

<div class="vp-doc" style="width:80%; margin:auto">

<h1>What is Julia Constraints?</h1>

<p><strong>Mirage Interactive</strong> leads the development of Julia Constraints.</p>

<p>The <a href="https://github.com/JuliaConstraints">Julia Constraints</a> organization serves as a hub for resources to create, understand, and solve optimization through the lens of Constraint Programming.  Our goal is to make Constraint Programming accessible and efficient for users at all levels of expertise, by providing a comprehensive suite of tools.</p>

<p>Most tools integrate seamlessly with <a href="https://jump.dev/">JuMP</a>, a popular Julia package for mathematical optimization.</p>

<h2>Ecosystem overview</h2>

<h3>Core Packages</h3>
<p>The foundation of common packages that provide essential features for constraint programming ensures that users possess the fundamental tools required for their projects.</p>
<ul>
        <li><a href="https://github.com/JuliaConstraints/ConstraintCommons.jl"><strong>ConstraintCommons.jl</strong></a> is designed to make constraint programming solutions in Julia interoperable. It provides shared structures, abstract types, functions, and generic methods used by both basic feature packages and learning-oriented packages.</li>
        <li><a href="https://github.com/JuliaConstraints/ConstraintDomains.jl"><strong>ConstraintDomains.jl</strong></a> focuses on the definition and manipulation of variable domains, which are used to solve constraint programming problems. This package provides the infrastructure needed to specify both discrete and continuous domains, allowing a wide range of constraint programming applications.</li>
        <li><a href="https://github.com/JuliaConstraints/Constraints.jl"><strong>Constraints.jl</strong></a> is a key component, specifically designed to facilitate the definition, manipulation, and application of constraints in constraint programming. This package is central to handling both standard and complex constraints, making it an indispensable tool for developers and researchers working in CP.</li>
        <li><a href="https://github.com/JuliaConstraints/Constraintmodels.jl"><strong>ConstraintModels.jl</strong></a> is a package for Julia Constraints' solvers that stores Constraint Programming models.</li>
    </ul>
    <h3>Learning and Translation Tools</h3>
    <p>A collection that bridges the gap between the ease of modeling and computational efficacy. These tools learn from constraints or convert natural language problems into constraint programming solutions, requiring minimal input from the user beyond the model itself.</p>
    <ul>
        <li><a href="https://github.com/JuliaConstraints/Compositionalnetworks.jl"><strong>CompositionalNetworks.jl</strong></a> provides interpretable compositional networks (<em>ICN</em>), a combinatorial variant of neural networks that allows the user to obtain interpretable results, unlike regular artificial neural networks.</li>
        <li><a href="https://github.com/JuliaConstraints/QUBOConstraints.jl"><strong>QUBOConstraints.jl</strong></a> is a package that can (automatically) learn QUBO matrices from optimization constraints.</li>
        <li><a href="./learning/30_constraints_translator.html"><strong>ConstraintsTranslator.jl</strong></a> converts a description and data into an XCSP3 instance using a formalizer supplied by the caller.</li>
        <li><a href="./cp/41_xcsp3.html"><strong>XCSP3.jl</strong></a> reads and writes XML instances and checks assignments.</li>
        <li><a href="https://github.com/JuliaConstraints/ConstraintLearning.jl"><strong>ConstraintLearning.jl</strong></a> is a common interface that integrates the various components outlined above.</li>
    </ul>
    <h3>Solvers</h3>
    <p>We offer a variety of solvers, from native Julia solvers to interfaces with JuMP for external CP solvers, to cater to various problem-solving needs.</p>
    <ul>
        <li><a href="https://github.com/JuliaConstraints/LocalSearchSolvers.jl"><strong>LocalSearchSolvers.jl</strong></a> is a Julia native framework to (semi-)automatically build Constraint-based Local Search solvers. It serves as a basic for the experimental design or core and learning oriented packages in Julia Constraints.</li>
        <li><a href="https://github.com/JuliaConstraints/CBLS.jl"><strong>CBLS.jl</strong></a> a MOI/JuMP interface for the above framework!</li>
        <li><a href="https://github.com/JuliaConstraints/CPLEXCP.jl"><strong>CPLEXCP.jl</strong></a> a Julia interface for CPLEX CP Optimizer.</li>
        <li><a href="https://github.com/JuliaConstraints/JaCoP.jl"><strong>JaCoP.jl</strong></a> a Julia interface for the JaCoP constraint-programming solver.</li>
        <li><a href="./solvers/40_constraint_explorer.html"><strong>ConstraintExplorer.jl</strong></a> a MOI/JuMP interface to explore search spaces modeled as CP.</li>
    </ul>
    <h4>JuMP extras</h4>
    <p>Constraint Programming is slowly making steps into the main JuMP components. However, some extra resources are available as</p>
    <ul>
        <li><a href="https://github.com/JuliaConstraints/ConstraintProgrammingExtensions.jl"><strong>ConstraintProgrammingExtensions.jl</strong></a> provides extensions to MathOptInterface to support constraint programming.</li>
        <li><a href="https://github.com/JuliaConstraints/JuCP.jl"><strong>JuCP.jl</strong></a> similarly provides extensions to JuMP.</li>
    </ul>
    <h4>Meta-solving</h4>
    <p><a href="./solvers/80_meta_strategist.html"><strong>MetaStrategist.jl</strong></a> assembles reusable strategies from phases. Applications supply their own operations and state.</p>
    <h2>Contributors</h2>
    <p>We thank the <a href="https://jump.dev/">JuMP-dev community</a> and the developers and researchers who contribute code, examples and documentation.</p>
    <h3>Past contributors</h3>
    <p>We thank <a href="https://www.iijlab.net/en/">IIJ Research Lab</a> for its contributions to the early development of Julia Constraints.</p>
</div>
```
