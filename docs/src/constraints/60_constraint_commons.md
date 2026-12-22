# ConstraintCommons.jl

ConstraintCommons provides shared operations for working with constraint
parameters, sequences and samples. Use it directly to check whether a sequence
follows a rule or to measure how many symbols need to change.

```@meta
CurrentModule = ConstraintCommons
```

## Parameters

Use the XCSP3 parameter names to identify which inputs a constraint accepts.

```@docs; canonical=false
USUAL_CONSTRAINT_PARAMETERS
extract_parameters
```

## Languages

A finite automaton reads a sequence one symbol at a time. Here the symbol
`1` means a machine is idle. The schedule must leave it idle at the end.
State 1 represents a busy machine and state 2 an idle one.

```@example machine
using ConstraintCommons
edges = Dict((1, 0) => 1, (1, 1) => 2, (2, 0) => 1, (2, 1) => 2)
machine = Automaton(edges, 1, [2])
@assert accept(machine, [1, 0, 1])
@assert !accept(machine, [1, 0, 0])
@assert language_distance(machine, [1, 0, 0]) == 1
```

Changing the final symbol repairs the second schedule. Use `accept` for a
yes-or-no check and `language_distance` to score repairs. A multivalued
decision diagram (MDD) can also represent allowed sequences, with one
layer per decision.

The first distance call prepares storage. For a steady-state measurement,
build the machine and input once, warm up the call and measure subsequent
evaluations. The [PerfChecker guide](https://perfchecker.mirageinteractive.fr/)
explains how to track time and allocations.


```@docs; canonical=false
AbstractMultivaluedDecisionDiagram
MDD
AbstractAutomaton
Automaton
accept
at_end
```

## Extensions

We extend some operations for `Nothing` and `Symbol`.

```@docs; canonical=false
symcon
consin
consisempty
```

## Sampling

Use oversampling to increase the representation of selected examples in a training set.

```@docs; canonical=false
oversample
```

## Extrema

The spread of a collection is its maximum minus its minimum.

```@docs; canonical=false
δ_extrema
```

## Dictionaries

Use `incsert!` to count occurrences by key.

```@docs; canonical=false
incsert!
```
