# What is constraint programming?

How can a school schedule classes when teachers work part time, rooms
have limited seats and some students attend several courses?

Choosing a room for one class looks easy. That choice may leave another
class without a room. **Constraint programming (CP)** is a way to reason
about decisions that depend on one another. We describe the choices,
the values each choice can take and the conditions they must satisfy
together. A solving method uses this description to find answers.

## What can we ask?

| Question about the timetable | Kind of problem |
|---|---|
| Can every class meet this week? | Feasibility |
| Which timetables are possible? | Enumeration |
| Can we remove a room and still fit every class? | Feasibility under a new restriction |
| Which timetable leaves the fewest gaps for students? | Optimization |

A timetable that meets every rule answers the first question. To answer
the last, we also need a way to compare timetables and a reason why no
better one exists.

## Why describe the rules?

Suppose a chemistry class needs a laboratory and the school has only
one. Once that class is scheduled, every class needing the same laboratory
loses that time slot. We can make this deduction before choosing rooms
for the rest of the school. Drawing consequences from constraints is
called **propagation**.

The same reasoning appears in a Sudoku row, a set of deliveries sharing
a loading bay and a hospital rota. The useful question is always
*which choices are still possible together?*

[Build a model by hand](10_cp101.md)
