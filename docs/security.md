# Security

ALTO RST escapes text and checks URLs when it renders HTML. During Markdown
conversion you can grant two additional permissions separately, one for
local includes and one for raw HTML.

## Safe defaults

Rendering uses the supplied source and reference graph. It escapes text
and attributes, keeps unfamiliar markup inert and performs no file reads.
For cross-document links, the project map uses only the documents you supply.

## File-reading directives

To expand `include` during Markdown conversion, pass
`FileAccessPolicy::rootedAt($root)` through `ConversionOptions`. Choose the
smallest directory containing the documentation and its includes. The
policy grants access to the whole directory tree.

The converter resolves root-relative and source-relative paths and checks
the real path of each file, including symlinks. It accepts readable files
inside the root, rejects URLs and null bytes, detects cycles and limits
nesting. Include options, `literalinclude`, `csv-table :file:` and
`csv-table :url:` remain disabled.

## Raw HTML authority

For a trusted migration, `allowRawHtml: true` preserves inline `.. raw:: html`
bodies with no directive options. It grants no file or network access.
Every preset, including `ConversionOptions::symfony()`, leaves this option
off by default. Sanitize embedded HTML on the target platform before
publishing the Markdown.

## URL policy

The [HTML policy](rendering/policy.md) checks each link and image destination.
For a blocked scheme the renderer keeps the element and its visible text
and sets the URL to an empty string.

## Reference expansion limits

Indirect hyperlink chains use iterative, memoized resolution. Substitution
expansion is memoized and limited to:

- 256 nested levels;
- 1 MiB of expanded replacement text.

Exceeding either limit produces `substitution/expansion-limit` and leaves the
occurrence unresolved.

## Caller responsibilities

Choose which files the application can discover, read and change. Check
the user's permissions before calling `RstFile::save()` or `saveAs()`.
`RstFile` checks for concurrent edits and preserves file permissions during
atomic replacement. Keep backups for recovery.

Handle authentication and network requests in the application. Sanitize
any HTML you add after rendering. Include parser, reference and conversion
reports in your validation output.
