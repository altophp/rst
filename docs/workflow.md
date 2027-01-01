# Check and convert a release note

Turn a release note into Markdown. Along the way, preview the HTML, check
the link to the changelog and tidy the spacing. Append each snippet to the
same PHP file.

## Parse the document

Save this as `tour.php` next to `vendor/`, then run `php tour.php`. Use the
[document tree](parsing.md) to read the title and the reference graph to
count links to the changelog.

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Rst\Rst;

$input = <<<'RST'
Upgrade guide
=============

Run ``composer update`` first.



Read the `changelog`_.

.. _changelog: https://example.com/changelog

RST;

// Add three trailing spaces even if the editor trims them on save.
$input = str_replace('first.', "first.   ", $input);
$rst = Rst::sphinx();
$result = $rst->parse($input);

echo $result->document()->children()[0]->title->text->text, "\n";
$graph = $result->references();
echo count($graph->incoming($graph->target('changelog'))), " link to the changelog\n";
```

```text
Upgrade guide
1 link to the changelog
```

## Render HTML

`toHtml()` parses and renders in one call. [Rendering](rendering.md) shows how
to render a document you already parsed.

```php
// Continued from the previous snippet.

echo $rst->toHtml($input);
```

The HTML contains a heading and two paragraphs.

```html
<section id="upgrade-guide">
<h1>Upgrade guide</h1>
<p>Run <code>composer update</code> first.</p>
<p>Read the <a href="https://example.com/changelog">changelog</a>.</p>
</section>
```

## Lint the source

The [linter](linting.md) reads the source as well as the tree. It can spot
the trailing spaces and the three consecutive blank lines that disappear
when you render the document.

```php
// Continued from the previous snippet.

use Alto\Rst\Lint\LintConfig;
use Alto\Rst\Lint\Linter;
use Alto\Rst\Source\Source;

$report = new Linter()->lint(
    $result->document(),
    LintConfig::recommended(),
    Source::fromString($input),
    $result->references(),
    $rst->profile(),
);

foreach ($report as $problem) {
    echo $problem->code, ': ', $problem->message, "\n";
}
```

```text
lint/trailing-whitespace: Trailing whitespace on line 4.
lint/max-blank-lines: 3 consecutive blank lines exceed the maximum of 2.
```

## Fix the source

The [fix engine](linting/fixes.md) returns the corrected bytes and a list of
patches. It leaves the input string unchanged.

```php
// Continued from the previous snippet.

use Alto\Rst\Fix\FixEngine;

$fixed = new FixEngine()->fix($input, profile: $rst->profile());

echo count($fixed->patches), " patches\n";
```

```text
2 patches
```

## Convert to Markdown

Pass the corrected source and its new document tree to the
[Markdown converter](conversion.md). The converter keeps the link label
and writes its destination at the end of the file.

```php
// Continued from the previous snippet.

use Alto\Rst\Convert\RstToMarkdown;

$markdown = new RstToMarkdown()->convert(
    $fixed->parseResult->document(),
    Source::fromString($fixed->bytes),
    $rst->profile(),
    references: $fixed->parseResult->references(),
);

echo $markdown->output;
```

The converted file keeps the title, command and link.

```markdown
# Upgrade guide

Run `composer update` first.

Read the [changelog][changelog].

[changelog]: https://example.com/changelog
```
