```@raw html
---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: "Julia Constraints"
  text: "Model Smoothly Decide Wisely"
  tagline: Constraint programming in Julia · Development documentation
  image:
    src: /logo.png
    alt: JuliaConstraints
  actions:
    - theme: brand
      text: Learn constraint programming
      link: /cp/00_intro
    - theme: alt
      text: Modeling Toolkit
      link: /constraints/40_ecosystem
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

<p>New to constraint programming? <a href="./cp/00_intro.html">Learn how constraints guide decisions</a>, then <a href="./constraints/30_getting_started.html">check all four schedules in Julia</a>.</p>

<p>These guides follow the <strong>dev</strong> branches. Some examples use features that are not yet on General. <a href="./constraints/40_ecosystem.html#run-the-development-examples">Set up the examples</a> in a separate Julia environment.</p>

<h2>Choose a starting point</h2>
<p>Use each package independently or combine them. The <a href="./constraints/40_ecosystem.html">package guide</a> lists the inputs and results for each task. Browse the <a href="./constraints/40_constraint_models.html">model catalog</a> for ready-made examples.</p>
<ul>
<li><strong>Model a problem.</strong> Define domains with ConstraintDomains, check rules with Constraints or store a model with ConstraintModels. <a href="./constraints/42_cpe.html">ConstraintProgrammingExtensions</a> provides constraint sets and bridges for MathOptInterface.</li>
<li><strong>Exchange models.</strong> <a href="./learning/30_constraints_translator.html">ConstraintsTranslator</a> produces an XCSP3 instance using a formalizer you supply. <a href="./constraints/41_xcsp3.html">XCSP3</a> reads and writes instances and checks assignments.</li>
<li><strong>Explore a small model.</strong> <a href="./solvers/40_constraint_explorer.html">ConstraintExplorer</a> separates feasible and infeasible assignments.</li>
<li><strong>Search for a solution.</strong> Use <a href="./solvers/50_local_search_solvers.html">LocalSearchSolvers</a> directly or <a href="./solvers/10_cbls.html">CBLS</a> from JuMP.</li>
<li><strong>Learn from examples.</strong> Explore interpretable networks with CompositionalNetworks or learn a quadratic binary representation with QUBOConstraints.</li>
<li><strong>Combine search phases.</strong> <a href="./solvers/80_meta_strategist.html">MetaStrategist</a> runs strategies using the operations and state you provide.</li>
</ul>
<h2>Contributors</h2>
    <p>We thank the <a href="https://jump.dev/">JuMP-dev community</a> and the developers and researchers who contribute code, examples and documentation.</p>
    <h3>Past contributors</h3>
    <p>We thank <a href="https://www.iijlab.net/en/">IIJ Research Lab</a> for its contributions to the early development of Julia Constraints.</p>
</div>
```
