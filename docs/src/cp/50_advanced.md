# Propagation and search

A **propagator** examines a constraint and the current domains. It may
remove a value when it can show that the value cannot participate in a
solution under the current decisions. A smaller domain can trigger new
deductions in other constraints.

## When propagation stops

Three neighboring regions A, B and C form a triangle. Each neighboring
pair must have different colors. Only red and blue are available.

Each region can initially take either color. For every red choice, each
neighbor considered separately could be blue, and conversely. Checking
each edge this way removes nothing. We have reached a *fixed point* for
these checks. Is there a coloring?

| Decision | Consequence for B | Consequence for C | Remaining edge |
|---|---|---|---|
| A is red | Blue | Blue | B and C conflict |
| A is blue | Red | Red | B and C conflict |

**Branching** splits the problem into cases. **Backtracking** restores
the choices available before a failed decision so another case can be
tried. Both branches fail here. Since they cover every color for A, the
triangle has no two-color solution.

With three colors, assigning red to A leaves two choices for each
neighbor. Assigning blue to B then forces C to take the third color.
Choosing a variable with few remaining values often exposes conflicts
early. This *heuristic* changes the order of exploration.

## Repairing a complete assignment

**Local search** starts with a complete assignment and explores nearby
ones. A *move* might recolor a single region. A *neighborhood* is the
set of assignments reachable by one such move.

Start with red, blue, blue. One edge conflicts. With a third color
available, changing C to green repairs it. With only two colors,
recoloring C merely moves the conflict to another edge.

Counting conflicts helps choose a move. Zero conflicts certifies a valid
coloring. Failing to improve is inconclusive. The two-branch argument
above explains why the two-color case is impossible.

[Distinguish a feasible answer from an optimum](20_opt.md)
