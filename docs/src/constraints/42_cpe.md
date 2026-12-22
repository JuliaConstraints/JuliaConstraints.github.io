# Bridge tutorial

A constraint bridge translates a function and a set into constraints the
underlying MathOptInterface model accepts. You can inspect the resulting
model without installing a solver.

## XCSP3 and solver routes

CPE provides native MOI sets for global constraints and bridges for targets
that need a reformulation. For an XCSP3 instance, load
`ConstraintProgrammingExtensions` and `MathOptInterface`, then assign
`built = XCSP3.cpe_model(instance)`. The returned named tuple contains `model`,
`variables`, and `constraints`; decision variables remain in MOI functions,
not in the sets. This route preserves supported global constraints when the
target accepts them and does not lower objectives.

XCSP3-specific sets and bridges live in the optional XCSP3 extension.
Loading it leaves your optimizer unchanged. If a target needs a reformulation,
register only the families it can use. For example, to enable table bridges
on an MOI bridge optimizer, call
`XCSP3.register_cpe_bridges!(target; families=(:table, :short_table))`.
Use `XCSP3.cpe_bridge_families()` to list all eight families.

Check that the backend supports the resulting constraints. For example,
a cardinality reformulation may need `Count`. With CPE 0.8.0, some further
reformulations to mixed-integer constraints are unavailable.

Copy the model once with `MOI.copy_to(target, built.model)`. The copy remaps
variables, objectives, and auxiliary variables; retain the returned mapping
when source names are needed. For JuMP, use
`XCSP3.jump_model(instance; profile=:cpe)` to perform the same copy and expose
`model[:decision_variables]`. The default JuMP route uses MOI lowering instead.
See [XCSP3 routes](41_xcsp3.md) for the native and optional alternatives.

For a custom local-search penalty in JuMP, load `JuMP` and `CBLS`, then use
`CBLS.Penalty(f)`. Its MOI carrier is `CBLS.MOIPenalty(f, dimension)`. The
callback returns a nonnegative number, with zero denoting satisfaction. Pass
the same `Constraints.PenaltyLibrary` to native and CBLS models with
`penalties=library`; `penalty_policy=policy` is optional. See
[Constraints.jl](63_constraints_jl.md) for selection and migration.

## Reformulate a vector equality

Here three affine expressions must all have the same value. The bridge
introduces two scalar equalities. Pass the original expressions, including
their constant terms, to the bridge wrapper.

```@example bridge
import ConstraintProgrammingExtensions as CP
import MathOptInterface as MOI

backend = MOI.Utilities.Model{Float64}()
model = CP.Bridges.AllEqual2EqualTo{Float64}(backend)
variables = MOI.add_variables(model, 3)
source = MOI.VectorAffineFunction{Float64}(MOI.VectorOfVariables(variables))
source.constants .= [-1.0, 0.0, 1.0]
index = MOI.add_constraint(model, source, CP.AllEqual(3))
@assert MOI.is_valid(model, index)
rows = MOI.get(backend, MOI.ListOfConstraintIndices{
    MOI.ScalarAffineFunction{Float64}, MOI.EqualTo{Float64}}())
@assert length(rows) == 2
length(rows)
```

## Verify a witness

The assignment `[2, 1, 0]` maps to three ones. Assigning one to every
variable instead gives three different values. Check both cases against
the scalar rows, including their affine constants and right-hand sides.

```@example bridge
function accepts(point)
    return all(rows) do row
        affine = MOI.get(backend, MOI.ConstraintFunction(), row)
        bound = MOI.get(backend, MOI.ConstraintSet(), row)
        value = MOI.Utilities.eval_variables(v -> point[v.value], affine)
        value == bound.value
    end
end
@assert accepts([2.0, 1.0, 0.0])
@assert !accepts([1.0, 1.0, 1.0])
```

For nonincreasing expressions use `CP.Bridges.Decreasing2LP{Float64}`
and `CP.Decreasing(3)`. The resulting inequalities compare adjacent
expressions. Ties are allowed.
