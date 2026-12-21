# Feasibility and optimality

A satisfaction problem asks for **any feasible assignment**. An
optimization problem also gives a way to rank feasible assignments.

Suppose B may now start at hour 3 as well. This extends the planning
horizon to hour 4. We want to minimize the time at which both jobs finish,
called the *makespan*.

```@example finish
finish(a, b) = max(a + 2, b + 1)
@assert finish(0, 3) == 4
@assert finish(0, 2) == 3
```

The two schedules are feasible. The second finishes an hour earlier.
Can any schedule finish before hour 3? The jobs cannot overlap because
together they require five people. They take three hours in total and
neither can start before 0. This gives a **lower bound** of 3. The second
schedule attains that bound, so it is optimal.

## What does a search result tell you?

- A checked schedule proves feasibility. Its makespan gives an upper
  bound on the minimum.
- A matching lower bound proves optimality. Exhaustively ruling out every
  better schedule is another way to establish it.
- Reaching a time limit without finding a schedule leaves feasibility open.

A hard rule such as crew capacity must hold for every solution. A preference
such as finishing early can rank solutions. A search may temporarily
consider an overloaded schedule to decide which change to try next.

[Enumerate the original instance in Julia](30_getting_started.md) ·
[Compare search methods](50_advanced.md)
