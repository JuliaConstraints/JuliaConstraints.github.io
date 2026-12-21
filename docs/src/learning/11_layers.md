# A layer structure for any ICN

```@meta
CurrentModule = CompositionalNetworks
```

A layer holds a catalogue of operations. Its `fn` field contains callable
functions. A mutually exclusive layer requires exactly one selected
operation. The default transformation layer can select several.

```@example layers
using CompositionalNetworks
@assert !Transformation.mutex
@assert Arithmetic.mutex
[(layer.name, length(layer.fn), layer.mutex)
 for layer in (Transformation, Arithmetic, Aggregation, Comparison)]
```

The standard scoring pipeline goes from [transformations](12_transformation.md)
through [arithmetic](13_arithmetic.md) and [aggregation](14_aggregation.md)
to [comparison](15_comparison.md). Layer selection determines which keyword
parameters the resulting score needs.

```@docs; canonical=false
AbstractLayer
LayerCore
```
