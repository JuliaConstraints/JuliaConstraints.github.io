# What a global constraint tells us

In a four-by-four Sudoku, every row, column and two-by-two box must
contain each digit from 1 to 4 once. Each cell belongs to three groups.
A deduction in one group can change the possibilities in the other two.

## A row with one given digit

Suppose the fourth cell contains 4. Clues elsewhere have already limited
the first three cells as follows.

| Cell | First | Second | Third | Fourth |
|---|---|---|---|---|
| Possible digits | 1, 2 | 1, 2 | 1, 2, 3 | 4 |

Where must 3 go? The first two cells need different digits and together
can use only 1 and 2. They therefore use **both**, in some order.
The third cell must be 3. We can deduce this without deciding which of
the first two cells holds 1.

## Same solutions, different deductions

The **all-different** constraint requires every pair of values in its
scope to differ. We could write six separate inequalities for the four
cells. Both formulations accept exactly the same completed rows.

Consider checking the third cell's candidate 1 against one inequality
at a time. The first cell could take 2. The second could also take 2.
Each check finds a partner, called a *support*. The two partners cannot
coexist because the first two cells must differ.

A **global constraint** describes a pattern over a collection of
variables. A filtering algorithm that considers the whole all-different
relation can see this conflict. The strength of the deduction depends on
the algorithm used.

## Try changing the domains

Remove 3 from the third cell. Three cells now have only two digits between
them. No row is possible, even though each cell still has choices.
This is the same shortage that arises when three simultaneous classes
must share two rooms.

[Follow a search step by step](50_advanced.md)
