# Parsing

Read the title of a guide and count its links. A single call to `parse()`
gives you the document tree. ALTO builds the [reference graph](references.md)
the first time you call `references()`.

```php
use Alto\Rst\Rst;

$source = "Guide\n=====\n\nRead Installation_.\n\n.. _Installation: https://example.com/install\n";
$result = Rst::sphinx()->parse($source);
$section = $result->document()->children()[0];

echo $section->title->text->text, "\n";
echo count($result->references()->references()), " link\n";
```

The section title and the link count come from the same source.

```text
Guide
1 link
```

`$result->problems()` reports issues in the document structure.
`$result->references()->problems()` reports issues such as a link to a
missing target. Each report lets you inspect the message, severity and
source position before deciding what to publish.

Continue with the guide that matches the information you need:

- [Profiles](parsing/profiles.md) compares docutils, Sphinx, and Symfony syntax.
- [Documents](parsing/documents.md) traverses the parsed object model.
- [Positions](parsing/positions.md) relates nodes and problems to source bytes.

## Parser methods

`Rst` combines a profile with the parser and renderer entry points.

| Method | Return | Purpose |
| --- | --- | --- |
| `profile()` | `Profile` | Return the active profile. |
| `profileName()` | `string` | Return its public name. |
| `parse(string $source)` | `ParseResult` | Parse a source string. |
| `toHtml(string $source, ?RenderOptions $options = null)` | `string` | Parse and render directly. |

`ParseResult` provides `document()`, `problems()`, `matchesSource()`, and lazy
`references()`.

`Source::fromString()` retains exact bytes, line endings, and a possible BOM.
Nodes expose `span()` values over those bytes. Container nodes expose
`children()` and depth-first `descendants()` traversal.

`Profile::docutils()`, `Profile::sphinx()`, and `Profile::symfony()` create
profile values. `withExtension()` returns a new profile with trusted behavior.
