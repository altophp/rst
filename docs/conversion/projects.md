# Convert a project

Convert linked RST files together so a reference to another document becomes
a Markdown link to the right file.

```php
use Alto\Rst\Convert\ProjectConverter;
use Alto\Rst\Profile\Profile;

$result = new ProjectConverter()->convertSources([
    'guide/start.rst' => "Start\n=====\n\nSee :doc:`../settings`.\n",
    'settings.rst' => "Settings\n========\n",
], Profile::sphinx());

echo $result->outputs()['guide/start.md'];
```

```markdown
# Start

See [Settings](../settings.md).
```

The converter reads both documents before it rewrites links. It takes the
link text from the title of `settings.rst` and keeps the path relative to
`guide/start.md`. The [project reference map](../references/projects.md)
resolves `:doc:` and `:ref:` across files.

For sources on disk, use `convertDirectory($directory, Profile::sphinx())`.
It finds regular `.rst` files recursively and skips symbolic links.
An empty or unreadable project root raises `Alto\Rst\Exception\InvalidArgumentException`.
Both methods return the generated files in memory. Check the
[conversion reports](reports.md) before writing them to disk.
