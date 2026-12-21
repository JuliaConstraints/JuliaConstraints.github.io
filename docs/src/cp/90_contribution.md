# Report a model or implementation issue

Start with the smallest example that shows the discrepancy. Include
the package and Julia versions, the input domains and the expected result.

## Example report

> With durations `[2, 1]`, demands `[3, 2]` and capacity `3`, the start
> times `[0, 2]` should be accepted. A ends exactly when B begins.
> The hourly loads are `[3, 3, 2]`. Moving B to hour 1 should be rejected
> because the peak rises to five.

Include the actual output and a short Julia example. A valid case and a
nearby invalid one make a useful regression test. If a translation
introduces variables, show how you recovered the original decisions.
For a performance regression, include the [measurement conditions](80_tuto_xp.md).

Report implementation issues in the relevant
[package repository](https://github.com/JuliaConstraints).
For a correction to this guide, use the
[documentation repository](https://github.com/JuliaConstraints/JuliaConstraints.github.io).
