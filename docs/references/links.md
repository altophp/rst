# Links

To find a broken link, print each label with its resolution status.

```php
use Alto\Rst\Reference\ReferenceType;
use Alto\Rst\Rst;

$source = "Read Installation_ and Support_.\n\n.. _Installation: https://example.com/install\n";
$graph = Rst::sphinx()->parse($source)->references();

foreach ($graph->references(ReferenceType::Hyperlink) as $reference) {
    echo $reference->label, ' ', $reference->status->value, "\n";
}
```

```text
Installation resolved
Support unresolved
```

A resolved link has a destination in `$reference->target`. A missing target
leaves the link unresolved. Duplicate targets can make a link ambiguous,
and a chain of targets that loops back on itself is circular.

Name lookup collapses whitespace and folds ASCII case while preserving display
names. Explicit empty targets can attach to the semantic block that follows;
`anchorNode()` exposes that carrier for renderers.

`unresolved()` returns every occurrence not currently resolved. Project roles
may remain deferred until a `ProjectReferenceMap` is available. See
[Project references](projects.md).
