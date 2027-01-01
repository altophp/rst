# Formatting

Use `Formatter` to give every item in a list the same bullet marker.
The result includes the formatted source and the patches that produced it.

```php
use Alto\Rst\Format\FormatOptions;
use Alto\Rst\Format\Formatter;
use Alto\Rst\Profile\Profile;

$input = "* Apples\n* Pears\n";
$result = new Formatter()->format(
    $input,
    new FormatOptions(
        normalizeSectionAdornments: true,
        bulletMarker: '-',
        alignSimpleTables: true,
        lineWidth: 80,
    ),
    Profile::symfony(),
);

echo $result->bytes;
```

The list now uses hyphens.

```text
- Apples
- Pears
```

The formatter can also align simple tables, normalize heading markers
and wrap plain prose. It reparses each proposed change to check that the
document keeps its meaning. Running the formatter again on this result
produces an empty patch list.

Use [Patches](patches.md) to preview the changes before saving.
