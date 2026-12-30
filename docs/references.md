# References

Find out how many links point to a target and how many still need a
destination. The parser builds a reference graph for each document.

```php
use Alto\Rst\Rst;

$source = "Read Installation_ and Support_.\n\n.. _Installation: https://example.com/install\n";
$graph = Rst::sphinx()->parse($source)->references();

$target = $graph->target('installation');
$incoming = null === $target ? [] : $graph->incoming($target);

echo count($incoming), " incoming link\n";
echo count($graph->unresolved()), " unresolved link\n";
```

```text
1 incoming link
1 unresolved link
```

The document defines a destination for `Installation_`. The second link,
`Support_`, has no target. Inspect `$graph->problems()` for details or
`$graph->unusedDefinitions()` for targets that no link uses.

- [Links](references/links.md) for targets and hyperlinks.
- [Footnotes](references/footnotes.md) for notes and citations.
- [Substitutions](references/substitutions.md) for bounded replacements.
- [Project references](references/projects.md) when Sphinx references cross file boundaries.

## Public contract

`ReferenceGraph` indexes definitions and occurrences for one document.

| Method | Purpose |
| --- | --- |
| `definitions()` | Select definitions, optionally by kind. |
| `references()` | Select occurrences, optionally by type. |
| `unresolved()` | Return every non-resolved occurrence. |
| `incoming()` | Find occurrences resolving to a definition. |
| `target()` | Resolve a normalized target name. |
| `unusedDefinitions()` | Find unused definitions when coverage permits. |
| `problems()` | Return graph diagnostics. |
| `isCoverageComplete()` | Test whether opaque content limits negative findings. |

`ProjectReferenceMap` accepts graphs keyed by project-relative path. It exposes
per-occurrence resolution, incoming and outgoing edges, project problems,
document paths and titles, and path resolution.

Reference definitions and occurrences retain original `ByteSpan` values.
Rendering and conversion can reuse a prebuilt graph.
