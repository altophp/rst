# Docutils

Use Docutils for portable reStructuredText. A `note` directive groups a message with its label.

```php
use Alto\Rst\Rst;

$source = ".. note::\n\n   Save your work.\n";
echo Rst::docutils()->toHtml($source);
```

The renderer produces this HTML.

```html
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>Save your work.</p>
</div>
```

The profile also handles images, figures, code blocks, tables, contents,
substitutions and common inline roles. For the file policy on `include`,
see [Security](../../security.md).
