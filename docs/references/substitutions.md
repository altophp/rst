# Substitutions

Substitution definitions support replacement text, Unicode values, and images.
Expansion follows nested substitutions and reports cycles or missing names.

The resolver preserves links on `|name|_` and `|name|__` and leaves
escaped pipes, inline literals and literal directive bodies intact.
It caches repeated expansions. The [expansion limits](../security.md#reference-expansion-limits)
bound the depth and size of each replacement.

Check `isCoverageComplete()` before reporting an unused definition.
An opaque directive body can contain references that the resolver cannot see.
