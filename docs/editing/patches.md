# Patches

Compare the original and revised versions of a paragraph before saving it.
`Diff::between()` produces a unified diff with the file name on both sides.

```php
use Alto\Rst\Operation\Diff;

$diff = Diff::between(
    "Read the guide.\n",
    "Read the installation guide.\n",
    'guide.rst',
    'guide.rst',
);

echo $diff->toUnifiedString();
```

The diff marks the original line with `-` and its replacement with `+`.

```diff
--- guide.rst
+++ guide.rst
@@ -1,1 +1,1 @@
-Read the guide.
+Read the installation guide.
```

## Inspect individual edits

Each `SourcePatch` replaces a byte range in the original document. Use
`patches()` on the editor or the `patches` property of a fix or format
result to inspect each change.

Keep patches with the source that produced them. Overlapping ranges raise
`PatchConflictException` and invalid ranges raise `SourcePatchException`.
See [Files](files.md) to save the edited document.
