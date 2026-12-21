# Bridge tutorial

A constraint bridge translates a function and a set into constraints the
underlying MathOptInterface model accepts. You can inspect the resulting
model without installing a solver.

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
the scalar rows, including the normalized right-hand sides.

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
