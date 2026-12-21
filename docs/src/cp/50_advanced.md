# How search finds a schedule

The [two-job instance](00_intro.md) has four assignments. With 30 jobs
and two choices each, there would be over a billion. Two common approaches
use different information to avoid visiting every assignment.

## Propagation and branching

**Propagation** uses constraints to rule out values given the decisions so far.
Suppose we try starting A at 1. It occupies hours 1 and 2, using the
entire crew. This rules out both possible starts for B. An empty domain
means this branch is impossible.

**Branching** splits the remaining choices into cases. Backtrack and try
A at 0. Now B cannot start at 1, so it must start at 2. The two branches
together establish uniqueness. How early a solver detects a contradiction
depends on how much each rule can infer. If propagation stops with several
values left, further decisions may still be necessary.

## Constraint-based local search

Local search can start with a complete but infeasible assignment. A
*neighborhood* describes the allowed changes. Here a move changes one
start time. Score the current schedule by its largest hourly overload.

```@example move
function excess(a, b)
    load(t) = 3 * (a <= t < a + 2) + 2 * (b <= t < b + 1)
    return maximum(t -> max(0, load(t) - 3), 0:2)
end
@assert excess(0, 1) == 2
@assert excess(0, 2) == 0
```

Moving B one hour later repairs the overload. Zero excess means the
capacity rule holds. The score says nothing about whether a start lies
in its domain or whether a feasible schedule finishes as early as possible.

If every available move leaves a positive score, the search may need
to accept a worse move or restart elsewhere. Getting stuck alone gives
no proof that the instance is infeasible.

On larger schedules, changing one start only affects the old and new
occupied intervals. An incremental evaluator can update those loads and
undo the change if the search rejects it.

[Try local search](../solvers/50_local_search_solvers.md) ·
[Change the scheduling problem](60_applications.md)
