# Sphinx

Use Sphinx to add version notices and cross-references to a Docutils document.

```php
use Alto\Rst\Rst;

$source = ".. versionadded:: 2.0\n\n   You can now export a project.\n";
echo Rst::sphinx()->toHtml($source);
```

The renderer produces this HTML.

```html
<div class="version-note versionadded">
<p>New in version 2.0</p>
<p>You can now export a project.</p>
</div>
```

The profile recognizes `toctree`, `literalinclude`, glossary and index
entries, and Python domain roles. [Project references](../../references/projects.md)
shows how to resolve links between documents. Use Sphinx itself to run
the full documentation build.
