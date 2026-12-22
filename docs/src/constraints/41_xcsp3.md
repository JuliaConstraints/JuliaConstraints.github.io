# Exchange a constraint model

XCSP3.jl reads and writes constraint models in XML. Start with two integers
and a single constraint requiring distinct values.

```@example pair
using XCSP3
xml = """
<instance format="XCSP3" type="CSP">
  <variables>
    <var id="a">1..3</var>
    <var id="b">1..3</var>
  </variables>
  <constraints><allDifferent>a b</allDifferent></constraints>
</instance>
"""
model = parse_instance(xml)
@assert semantic_id(only(model.constraints)) == :all_different
map(semantic_id, model.constraints)
```

Use `read_instance(path)` when the source is a file. Parse once if you intend
to check several assignments against the same model.

## Choose a route

Parsing, writing, and assignment verification are native XCSP3 operations.
They do not require MOI, JuMP, ConstraintProgrammingExtensions (CPE), CBLS,
or a solver. Optional integrations are enabled by loading the corresponding
package; they do not change the parsed instance.

| Route | API | Result and requirements |
|---|---|---|
| Native local search | `LocalSearchSolvers.model(model)` | Load `LocalSearchSolvers` and `XCSP3`. Build a finite integer model directly, without MOI, JuMP, CPE, or CBLS. Simple `allDifferent` and `sum` constraints use native semantic penalties; other prepared forms use XCSP3 predicates. |
| MOI | `XCSP3.moi_model(model)` | Load `MathOptInterface`. Return a model, source-variable mapping, profiles used, and tuple count without running an optimizer. |
| JuMP | `XCSP3.jump_model(model)` | Load `JuMP` and `MathOptInterface`. Copy the MOI model with `MOI.copy_to`; access source variables through `model[:decision_variables]`. |
| CPE | `XCSP3.cpe_model(model)` | Load `ConstraintProgrammingExtensions` and `MathOptInterface`. Return a `MOI.Utilities.UniversalFallback` with CPE and XCSP3-specific sets and source variable and constraint mappings. |

With CPE loaded, use `profile=:cpe` with `jump_model` to preserve global constraints through
CPE sets when the target accepts them. Otherwise JuMP reuses the MOI route.
The MOI and JuMP routes currently accept finite integer CSP and COP models;
real, graph, set, symbolic, and temporal variables are rejected. A COP lowered
to MOI must have a scalar objective. The CPE route does not lower objectives.

For native local search, set `max_assignments`, `max_variables`, or
`max_domain_values` to bound preparation. Pass `penalties=library` and an
optional `penalty_policy=policy` to select from a `Constraints.PenaltyLibrary`.
See [Constraints.jl](63_constraints_jl.md) for penalty migration and library
persistence, and [MOI bridges](42_cpe.md) for copying CPE models to a target.

## Verify assignments

Pass a dictionary indexed by variable name. Compare a known valid assignment
and a counterexample so that dropping the constraint would fail the check.

```@example pair
good = Dict("a" => 1, "b" => 2)
bad = Dict("a" => 1, "b" => 1)
@assert verify_integer_assignment(model, good)
@assert !verify_integer_assignment(model, bad)
```

## Repeat the check

For small finite integer instances, prepare a verifier once. Set the
enumeration limit to match the size of the problem you are willing to process.
This example has nine possible assignments.

```@example pair
checker = prepare_finite_integer_verifier(model; max_assignments = 9)
@assert checker.feasible(good)
@assert !checker.feasible(bad)
```

## Write and reload

The default writer retains structural information where available. To
exchange an expanded representation, set `preserve_structure = false`.

```@example pair
for preserve in (true, false)
    encoded = write_instance(model; preserve_structure = preserve)
    decoded = parse_instance(encoded)
    @assert verify_integer_assignment(decoded, good)
    @assert !verify_integer_assignment(decoded, bad)
end
println(write_instance(model))
```
