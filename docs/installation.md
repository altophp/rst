# Installation

ALTO RST runs entirely in PHP. Use PHP 8.4 or later with `ctype` enabled.
The optional `mbstring` extension helps the formatter align titles and tables
that contain non-ASCII characters.

```bash
composer require alto/rst
```

## Verify the installation

Run `composer check-platform-reqs` to check your PHP environment.
Save this example as `verify.php` next to `vendor/`.

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Rst\Rst;

echo Rst::docutils()->toHtml("Ready\n=====\n");
```

Running `php verify.php` prints a section with one heading.

```html
<section id="ready">
<h1>Ready</h1>
</section>
```

When this works, continue with [Getting started](getting-started.md).
