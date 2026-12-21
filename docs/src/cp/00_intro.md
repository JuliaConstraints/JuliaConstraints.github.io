# What is constraint programming?

Two jobs share a crew of three. Job A needs everyone for two hours.
Job B needs two people for one hour. **Can the jobs finish by hour 3?**

| Job | Allowed start times | Duration | People needed |
|---|---|---|---|
| A | 0 or 1 | 2 hours | 3 |
| B | 1 or 2 | 1 hour | 2 |

Constraint programming (CP) describes the choices you can make and the
rules they must satisfy. A solver can then search for choices that work.

Try starting A at 0 and B at 1. During the second hour, five people would
be needed. Move B to 2 and the same three people can do both jobs.

| Start times (A, B) | Hour 0–1 | Hour 1–2 | Hour 2–3 | Result |
|---|---:|---:|---:|---|
| (0, 1) | 3 | **5** | 0 | Over capacity |
| (0, 2) | 3 | 3 | 2 | Feasible |

The second schedule answers the question. To show that it is the **only**
answer, we must also rule out the two schedules where A starts at 1.

[Build the model](10_cp101.md) or [try all four schedules in Julia](30_getting_started.md).
