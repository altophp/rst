# ALTO RST

ALTO RST renders reStructuredText as HTML in PHP. You can also check and
edit the source or convert it to Markdown.

```php
use Alto\Rst\Rst;

$source = <<<'RST'
Release notes
=============

Read the `upgrade guide <https://example.com/upgrade>`_ first.

.. note::

   Version 2 drops PHP 8.3.
RST;

echo Rst::sphinx()->toHtml($source);
```

The renderer turns the note into an HTML callout.

```html
<section id="release-notes">
<h1>Release notes</h1>
<p>Read the <a href="https://example.com/upgrade">upgrade guide</a> first.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>Version 2 drops PHP 8.3.</p>
</div>
</section>
```

The parser records where each node starts and ends in the source. A fix can
change a few bytes while preserving the surrounding markup.

HTML output escapes text and filters unsafe URLs. Read [Security](security.md)
before enabling directives that read files.

## Documentation

- [Installation](installation.md): requirements, install, verify.
- [Getting started](getting-started.md) renders a document as HTML.
- [Document workflow](workflow.md) checks a release note, fixes its source
  and converts it to Markdown.

### Read documents

- [Parsing](parsing.md): the document tree, its problems, and its dialect.
- [References](references.md): targets, links, footnotes, and substitutions.
- [Rendering](rendering.md): HTML output and its URL policy.

### Quality

- [Linting](linting.md): report problems, configure rules, apply fixes.
- [Editing](editing.md): typed edits, formatting, diffs, and saved files.

### Migrate documents

- [Conversion](conversion.md): RST to Markdown and back, for one file or a
  whole project.

### Extend safely

- [Extensions](extensions.md): add directives, roles, rules, and passes.
- [Security](security.md): safe defaults and the authority you grant.
