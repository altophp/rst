# Fixes

Use `FixEngine` to tidy the source in memory. Preview the patches before saving.

```php
use Alto\Rst\Fix\FixEngine;
use Alto\Rst\Fix\FixOptions;
use Alto\Rst\Profile\Profile;

$input = "Read the guide.   \n";
$result = new FixEngine()->fix(
    $input,
    new FixOptions(
        removeTrailingWhitespace: true,
        maxBlankLines: 2,
        blankLineAfterAnchor: true,
        blankLineBeforeDirectiveBody: true,
        normalizeDefaultRoleAsLiteral: false,
    ),
    Profile::symfony(),
);

$fixed = $result->bytes;
$patches = $result->patches;

echo json_encode($fixed);
```

JSON makes the final line break visible.

```text
"Read the guide.\n"
```

These options trim trailing spaces, keep up to two consecutive blank
lines and add separators around anchors and directive bodies where needed.
Set `normalizeDefaultRoleAsLiteral` to `true` if single backticks always
mean inline code in your project.

Use `$result->parseResult` to inspect the corrected document.
[Files](../editing/files.md) explains how to save it.
