# Adapt a model to a new requirement

A third job needs one person for one hour, starting at hour 2. Can we keep
the [original schedule](10_cp101.md)?

| Job | Occupied hours | Crew |
|---|---|---:|
| A | 0 and 1 | 3 |
| B | 2 | 2 |
| C | 2 | 1 |

The crew is fully occupied for all three hours. Jobs B and C overlap, but they fit exactly.
A blanket rule forbidding overlap would reject this valid schedule.
The **cumulative constraint** limits the sum of the demands of all jobs running at each instant.

What if C starts an hour earlier? A already needs all three people. Adding C raises demand to four.

## When does the same rule apply?

A warehouse can use the same model for loading bays. Replace crew size
with the number of bays a delivery needs. If some trucks require a
refrigerated bay, total capacity alone is insufficient. Model eligibility
or add a separate capacity for that resource.

[Check a reformulation](70_models.md)
