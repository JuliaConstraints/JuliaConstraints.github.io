# Model catalog

Each constructor in ConstraintModels builds a problem. Calling it leaves
the search under your control. Start with a small instance, check a known
answer, then change the data. The examples below use the default JuMP
interface unless indicated otherwise.

| Problem | Decision | What makes an answer useful? |
|---|---|---|
| Sudoku | A digit per cell | Every group contains every digit once |
| N queens | A row per column | No two queens attack each other |
| Magic square | A number per cell | Rows, columns and both diagonals have equal sums |
| Golomb ruler | Positions of marks | Distinct pairwise distances on a short ruler |
| Quadratic assignment | A facility per location | Low cost for frequently used routes |
| Minimum cut | A partition separating two vertices | Low capacity across the partition |
| Chemical equilibrium | Amount of each compound | Low free energy subject to conservation |
| [Academic timetabling](41_academic.md) | A placement per class | Few conflicts under the chosen rules |

## Sudoku

The first argument is the **width of a box**. A width of two gives a
four-by-four grid. Compare this constructor with the [three handwritten
formulations](00_intro.md). The same clues apply to each.

```@example grid
using ConstraintModels, JuMP
clues = [1 0 3 4
         3 4 0 2
         2 1 4 0
         0 3 2 1]
model, cells = sudoku(2; start=clues)
@assert size(cells) == (4, 4)
@assert num_variables(model) == 16
binary_model, digits = sudoku(2; start=clues, formulation=:portable)
@assert num_variables(binary_model) == 64
size(digits)
```

The first model has one integer per cell. The portable formulation has
four binary choices per cell, exactly one of which must be selected.
It returns expressions for reading the digits. Attach an optimizer that
supports binary linear models before solving it.

## N queens

One variable per column places exactly one queen in that column.
For column *i* and row *r*, the two diagonals are identified by *r − i*
and *r + i*. Checking all three lists independently verifies a placement.

```@example queens
using ConstraintModels
model, rows = n_queens(4)
candidate = [2, 4, 1, 3]
columns = eachindex(candidate)
@assert length(rows) == length(candidate)
@assert allunique(candidate) && all(r -> r in 1:4, candidate)
@assert allunique(candidate .- columns) && allunique(candidate .+ columns)
candidate
```

## Magic square

The digits 1 through 9 sum to 45. If three rows share that total equally,
each must sum to 15. Equal row sums alone still allow incorrect diagonals.

```@example magic
using ConstraintModels
model, cells = magic_square(3)
square = [8 1 6; 3 5 7; 4 9 2]
@assert size(square) == size(cells)
@assert sort(vec(square)) == 1:9
@assert all(r -> sum(r) == 15, eachrow(square))
@assert all(c -> sum(c) == 15, eachcol(square))
@assert sum(square[i, i] for i in 1:3) == sum(square[i, 4-i] for i in 1:3) == 15
square
```

## Golomb ruler

Four marks determine six distances. On an integer ruler all six must
be positive and distinct, so the length is at least six. A feasible
ruler of length six certifies optimality.

```@example ruler
using ConstraintModels
model, marks = golomb(4, 6; formulation=:portable)
positions = [0, 1, 4, 6]
@assert length(positions) == length(marks)
distances = [positions[j] - positions[i] for j in 2:4 for i in 1:j-1]
@assert sort(distances) == 1:6
distances
```

## Quadratic assignment

Each entry of a permutation gives the facility assigned to that location.
Multiply the flow between each ordered pair of facilities by the distance
between their locations. With symmetric matrices each route contributes
in both directions.

```@example assignment
using ConstraintModels
flow = [0 5 1; 5 0 2; 1 2 0]
distance = [0 1 4; 1 0 3; 4 3 0]
model, facilities = qap(3, flow, distance)
cost(p) = sum(flow[p[i], p[j]] * distance[i, j] for i in 1:3, j in 1:3)
@assert length(facilities) == 3
@assert cost([1, 2, 3]) == 30
@assert cost([1, 3, 2]) == 54
```

## Minimum cut

A directed cut charges arcs that leave the source side. The model uses
one rank per vertex and one extra rank as a separator. In this example,
putting vertex 2 with the source leaves only the arc from 2 to 3 crossing
the cut. Its capacity is two. The other possible partition costs five.

```@example cut
using ConstraintModels
capacity = [0 5 0; 0 0 2; 0 0 0]
model, ranks = mincut(capacity; source=1, sink=3)
@assert length(ranks) == 4
@assert sum(capacity[[1, 2], [3]]) == 2
@assert sum(capacity[[1], [2, 3]]) == 5
```

## Chemical equilibrium

Rows of the composition matrix represent compounds and columns represent
elements. The following two compounds each contain one unit of the same
element. Their amounts must add up to one. The objective distinguishes
mixtures with the same total amount.

```@example equilibrium
using ConstraintModels
composition = reshape([1, 1], 2, 1)
totals = [1.0]
model, amounts = chemical_equilibrium(composition, totals, [-2.0, 1.0])
@assert length(amounts) == 2
@assert transpose(composition) * [0.75, 0.25] == totals
```
