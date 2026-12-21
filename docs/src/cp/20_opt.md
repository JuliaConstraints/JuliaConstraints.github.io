# Feasibility and optimality

Return to the [two jobs](10_cp101.md). Allow B to start at hour 3 as
well and extend the deadline to hour 4. Several schedules now work.
Which one finishes earliest?

## Define the objective

The **makespan** is the time when the last job finishes. A starts at a
and finishes at a + 2. B starts at b and finishes at b + 1. Take the
later finish time. A *constraint optimization problem* asks for a
feasible assignment that minimizes or maximizes an objective like this.

| Feasible starts (a, b) | A finishes | B finishes | Makespan |
|---|---:|---:|---:|
| (0, 3) | 2 | 4 | 4 |
| (1, 3) | 3 | 4 | 4 |
| (0, 2) | 2 | 3 | 3 |

## Prove that 3 is optimal

A feasible schedule ending at 3 gives an **upper bound** on the minimum.
The two jobs together need five people, so they cannot overlap. They
require three hours in total and neither can start before 0. This gives
a **lower bound** of 3. The bounds agree.

A search can use the best schedule found so far, the *incumbent*, to
discard branches. Once we have a schedule ending at 4, a branch that
cannot finish before 4 offers no improvement. This is the principle of
**branch and bound**. If we want every schedule tied for best, we must
also keep branches that can match the best time.

## Hard rules and preferences

Crew capacity is a hard constraint. A schedule needing five people is
infeasible however early it finishes. If finishing by hour 3 is a
preference, a later schedule can remain feasible and incur a penalty.
Making that deadline mandatory changes the set of solutions.

[Adapt the model when requirements change](60_applications.md)
