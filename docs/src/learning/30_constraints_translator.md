# ConstraintsTranslator.jl

Translate a description and its data into one `XCSP3.Instance`. The caller
provides a function that formalizes the description. XCSP3.jl is the only
direct dependency.

`prepare_translation` and `translate` target XCSP3 only. The package does not
learn or load penalties, solve models, or emit MOI, JuMP, CPE, or other solver
representations.

## Example

This small formalizer recognizes one family of problems. It reads the bound
from the supplied data and rejects any other description.

```@example pair
using ConstraintsTranslator
import XCSP3

function different_numbers(request)
    request.description == "Choose two distinct integers between 1 and n." ||
        throw(ArgumentError("Unrecognized description"))
    n = request.context["n"]
    n isa Int && n >= 1 || throw(ArgumentError("Expected a positive bound"))
    return """
    <instance format="XCSP3" type="CSP">
      <variables>
        <var id="x">1..$n</var>
        <var id="y">1..$n</var>
      </variables>
      <constraints><allDifferent>x y</allDifferent></constraints>
    </instance>
    """
end

instance = translate("Choose two distinct integers between 1 and n.";
    context = Dict("n" => 9), formalizer = different_numbers)
xml = XCSP3.write_instance(instance)
@assert XCSP3.parse_instance(xml).constraints == instance.constraints
println(xml)
```

## Inspect a request

Use the request to see the information that the formalizer receives.
The caller supplies the vocabulary and the meaning of the data fields.

```@example pair
data = Dict("n" => 3)
request = prepare_translation("Choose two distinct integers between 1 and n."; context = data)
@assert request.target == "XCSP3"
@assert request.context === data
request.description
```

The request retains the original dictionary. Treat it as read-only during
formalization. To keep independent data for each task, construct separate
dictionaries. Copy nested mutable objects too if they may change.

## Reuse a model

When a formalizer has already constructed an instance, it can return that
instance directly. This avoids XML parsing and preserves object identity.

```@example pair
existing = translate(request.description; context = data, formalizer = different_numbers)
@assert translate(existing) === existing
```

Returning the same instance also shares its mutable contents. When you need
independent instances, parse the XML separately for each caller.

## API

```@autodocs
Modules=[ConstraintsTranslator]
```
