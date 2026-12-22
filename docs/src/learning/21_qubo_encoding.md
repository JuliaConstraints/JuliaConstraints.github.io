# Encoding for QUBO programs

```@meta
CurrentModule = QUBOConstraints
```

```@docs; canonical=false
is_valid
binarize
debinarize
```

## Round-trip a zero-based domain

A variable in `0:2` requires three one-hot bits or two domain-wall bits.
Pass the domain size explicitly when it differs from the number of variables.

```@example encoding
using QUBOConstraints
row = [0, 2]
for mode in (:one_hot, :domain_wall)
    bits = binarize(row, 3; binarization = mode)
    @assert debinarize(bits, 3; binarization = mode) == row
    println(mode, " ", bits)
end
@assert is_valid([0, 1, 0], :one_hot)
@assert !is_valid([1, 1, 0], :one_hot)
```

Check one block at a time with `is_valid`. With more than one variable,
a valid one-hot assignment has one active bit per block.
