# Project references

Before moving a page, find which documents link to it. Parse each source
and give its reference graph to a shared `ProjectReferenceMap`.

```php
use Alto\Rst\Reference\ProjectReferenceMap;
use Alto\Rst\Rst;

$sources = [
    'guide/start.rst' => "Start\n=====\n\nSee :doc:`../settings`.\n",
    'settings.rst' => "Settings\n========\n",
];

$rst = Rst::sphinx();
$graphs = [];
foreach ($sources as $path => $source) {
    $graphs[$path] = $rst->parse($source)->references();
}

$project = new ProjectReferenceMap($graphs);
foreach ($project->incoming('settings.rst') as $link) {
    echo $link->sourcePath, " -> ", $link->targetPath, "\n";
}
```

```text
guide/start -> settings
```

The map resolves Sphinx `:doc:` and `:ref:` roles using only the documents
you supply. It accepts paths with or without the `.rst` suffix, relative
and root-relative document names, and directory `index` aliases.

Use `outgoing('guide/start.rst')` to follow links in the other direction
and `problems()` to inspect unresolved references. Set
`implicitSectionLabels: true` only if the project uses Sphinx
`autosectionlabel` conventions.

To rewrite these links in Markdown, [convert the project](../conversion/projects.md).
