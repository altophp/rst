# Symfony

Use Symfony for Symfony and Symfony UX guides. Its `class` role represents a PHP class.

```php
use Alto\Rst\Rst;

$source = "Use :class:`App\\\\Controller\\\\PostController`.\n";
echo Rst::symfony()->toHtml($source);
```

The renderer produces this HTML.

```html
<p>Use <code>App\Controller\PostController</code>.</p>
```

This profile extends Sphinx with the Symfony [extension](../../extensions.md).
It also supports `configuration-block`, `best-practice` and `screencast`.
In the Sphinx profile, `class` refers to a Python class.
