# Compare two representations

A capacity rule can be checked hour by hour or by recording when jobs
start and finish. Both should accept exactly the same schedules.

## Count changes at each event

For the schedule `(0, 2)`, A uses three people and B uses two.

| Time | Change in demand | Load after all changes |
|---|---|---:|
| 0 | A starts (+3) | 3 |
| 2 | A ends (−3), B starts (+2) | 2 |
| 3 | B ends (−2) | 0 |

Combine all changes at the same time **before** checking capacity.
Counting B before releasing A would produce a spurious load of five.
Between events the load is constant, so a long gap costs no extra checks.

## What must a translation preserve?

A [bridge](42_cpe.md) may add variables. For every choice of original
start times, the source schedule must be feasible exactly when **some**
assignment of the added variables satisfies the new constraints.

For example, introduce a binary variable for each allowed start and
require exactly one start per job. At each hour, sum the demands of the
selected starts whose intervals cover that hour. A valid schedule determines
the bits, and the selected bits recover its start times.

For optimization, check the objective as well. If the reformulation is
meant to report the makespan, its reported value must match the finish time
computed from the recovered schedule. Feasibility alone cannot establish
that.

[Compare implementations on all four assignments](80_tuto_xp.md)
