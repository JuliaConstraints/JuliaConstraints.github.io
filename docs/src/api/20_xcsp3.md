# XCSP3.jl reference

For a complete example, see [Exchange a constraint model](../constraints/41_xcsp3.md).
The guide distinguishes standalone parsing and verification from the direct
LocalSearchSolvers route and the optional MOI, JuMP, and CPE integrations.
Loading an integration package enables its extension; the core XCSP3 API does
not require MOI, JuMP, CPE, CBLS, or a solver.

`XCSP3.moi_model`, `XCSP3.jump_model`, and `XCSP3.cpe_model` are optional
extension methods. `LocalSearchSolvers.model(instance)` is the direct native
route. See [MOI bridges](../constraints/42_cpe.md) for CPE sets and
`MOI.copy_to`, and [Constraints.jl](../constraints/63_constraints_jl.md) for
`PenaltyLibrary` selection and the Penalty migration.

```@autodocs
Modules = [XCSP3]
```
