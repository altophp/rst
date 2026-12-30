# To RST

Use `MarkdownReader` for the Markdown subset produced by ALTO RST.
Here a Markdown heading becomes an underlined RST title.

```php
use Alto\Rst\Convert\ConversionOptions;
use Alto\Rst\Convert\Markdown\MarkdownReader;
use Alto\Rst\Convert\MarkdownToRst;

$input = "# Guide\n\nWelcome.\n";
$document = new MarkdownReader()->read($input);
$result = new MarkdownToRst()->convert(
    $document,
    ConversionOptions::symfony(),
);

echo $result->output;
```

The Symfony profile uses these title markers.

```text
Guide
=====

Welcome.
```

`ConversionOptions` controls section adornments, list markers, indentation,
code-block directive names, fence and link styles, and other shared choices.
Use `ConversionOptions::symfony()` for Symfony documentation conventions.

Check the [conversion report](reports.md) for constructs that need
manual review before replacing source files.
