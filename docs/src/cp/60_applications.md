# Adapt a model to a new requirement

A third job needs one person for one hour, starting at hour 2. Can we keep
the [original schedule](00_intro.md)?

| Job | Occupied hours | Crew |
|---|---|---:|
| A | 0 and 1 | 3 |
| B | 2 | 2 |
| C | 2 | 1 |

The load becomes `[3, 3, 3]`. Jobs B and C overlap, but they fit exactly.
A blanket rule forbidding overlap would reject this valid schedule.
The cumulative rule still works. Add one start and one column to the data.

```@example jobs
import Constraints
capacity_ok = Constraints.concept(:cumulative)
jobs = [2 1 1; 3 2 1]
@assert capacity_ok([0, 2, 2]; pair_vars=jobs, op=(<=), val=3)
@assert !capacity_ok([0, 2, 1]; pair_vars=jobs, op=(<=), val=3)
```

The second check isolates what happens if C starts an hour earlier.
At that hour A already needs all three people.

## When does the same rule apply?

A warehouse can use the same model for loading bays. Replace crew size
with the number of bays a delivery needs. If some trucks require a
refrigerated bay, total capacity alone is insufficient. Model eligibility
or add a separate capacity for that resource.

[Check a reformulation](70_models.md)
