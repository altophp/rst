# Getting started

Render a heading and a link as HTML. After [installation](installation.md),
save this script as `render.php` next to `vendor/`.

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Rst\Rst;

$source = <<<'RST'
Guide
=====

Read the `project site <https://example.com>`_.
RST;

echo Rst::sphinx()->toHtml($source);
```

Running `php render.php` prints the following HTML.

```html
<section id="guide">
<h1>Guide</h1>
<p>Read the <a href="https://example.com">project site</a>.</p>
</section>
```

The underline makes `Guide` a heading. The trailing underscore turns the
text and URL between backticks into a link. `sphinx()` also recognizes
[Sphinx roles and directives](parsing/profiles/sphinx.md).

For more HTML options, see [Rendering](rendering.md). To find broken
references, fix whitespace and convert a file to Markdown, follow the
[document workflow](workflow.md).
