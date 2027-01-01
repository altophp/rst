# Footnotes

The graph resolves explicit, auto-numbered, labeled auto-numbered, and symbol
footnotes together with citations.

```php
use Alto\Rst\Reference\DefinitionKind;
use Alto\Rst\Reference\ReferenceType;
use Alto\Rst\Rst;

$source = "See [1]_.\n\n.. [1] Release notes.\n";
$graph = Rst::docutils()->parse($source)->references();

$footnotes = $graph->definitions(DefinitionKind::Footnote);
$citations = $graph->definitions(DefinitionKind::Citation);
$references = $graph->references(ReferenceType::Footnote);

echo count($footnotes), " footnote, ", count($references), " reference";
```

The marker and its definition form a pair.

```text
1 footnote, 1 reference
```

Display labels belong to definitions, so an unreferenced automatic footnote
still receives a stable label. Incoming indexes connect every resolved
occurrence to its definition.

Rendering and conversion reuse the graph rather than resolving labels again.
Missing, duplicate, or ambiguous definitions stay visible through reference
problems and conversion reports.
