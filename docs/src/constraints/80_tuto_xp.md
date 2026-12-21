# Test a constraint before timing it

Take a small case where every answer can be checked. For the crew
problem we can compare a direct hourly calculation with the cumulative
constraint for every assignment.

```@example compare
import Constraints
capacity_ok = Constraints.concept(:cumulative)
jobs = [2 1; 3 2]
function reference(a, b)
    for t in 0:2
        load = 3 * (a <= t < a + 2) + 2 * (b <= t < b + 1)
        load <= 3 || return false
    end
    return true
end
answers = [(a, b, reference(a, b)) for (a, b) in Iterators.product(0:1, 1:2)]
for (a, b, expected) in answers
    @assert capacity_ok([a, b]; pair_vars=jobs, op=(<=), val=3) == expected
end
vec(answers)
```

This checks one instance exhaustively. It does not cover every duration,
capacity or number of jobs. Next try the [three-job case](../cp/60_applications.md)
to catch implementations that forbid all overlap.

## Choose a measurement

| Question | Hold fixed | Record |
|---|---|---|
| How expensive is one check? | Inputs and prepared data | Warm runtime and allocated bytes per check |
| How useful is a move? | Instance, starting assignment and move budget | Feasibility and objective by iteration |
| What can a user obtain in a minute? | Hardware, instance and elapsed time | Best checked solution, time to first solution and failures |

When measuring the predicate, prepare the start vector outside the timed
call. Report setup separately. For random searches, repeat with matched
seeds and include runs that found no solution. A timeout does not prove
infeasibility.

See the [PerfChecker guide](https://perfchecker.mirageinteractive.fr/guide/overview.html)
for measurement tools and [Contributing](90_contribution.md) for reporting
a discrepancy.
