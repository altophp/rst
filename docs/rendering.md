# Rendering

Use `toHtml()` to render a string in one call. The selected profile
recognizes the markup and the default [URL policy](rendering/policy.md)
checks link destinations.

```php
use Alto\Rst\Rst;

echo Rst::sphinx()->toHtml("Read the **guide**.\n");
```

The renderer wraps the paragraph in HTML.

```html
<p>Read the <strong>guide</strong>.</p>
```

## Reuse a parsed document

If you already [parsed](parsing.md) a document for linting or editing, give
`HtmlRenderer` the same source bytes, profile and reference graph.

```php
use Alto\Rst\Rst;
use Alto\Rst\Render\HtmlRenderer;
use Alto\Rst\Render\RenderOptions;
use Alto\Rst\Source\Source;

$sourceObject = Source::fromString("Read the **guide**.\n");
$rst = Rst::sphinx();
$result = $rst->parse($sourceObject->bytes);
$options = new RenderOptions(profile: $rst->profile());

echo new HtmlRenderer()->render(
    $result->document(),
    $sourceObject,
    $options,
    $result->references(),
);
```

Both calls produce the same paragraph.

```html
<p>Read the <strong>guide</strong>.</p>
```

Use `RenderOptions` to set `htmlPolicy` and `profile`. The profile enables
handlers for directives such as Sphinx version notices. See
[HTML](rendering/html.md) for a section with a link.
