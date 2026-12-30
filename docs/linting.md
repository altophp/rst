# Linting

Check the source of a guide before publishing it. The linter can flag
extra spaces even when the rendered paragraph looks right.

```php
use Alto\Rst\Lint\Linter;
use Alto\Rst\Lint\LintConfig;
use Alto\Rst\Rst;
use Alto\Rst\Source\Source;

$source = Source::fromString("Read the guide.   \n");
$parsed = Rst::symfony()->parse($source->bytes);

$report = new Linter()->lint(
    $parsed->document(),
    LintConfig::recommended(),
    $source,
    $parsed->references(),
    Rst::symfony()->profile(),
);

foreach ($report as $problem) {
    echo $problem->code, "\n";
}
```

The linter identifies the spaces at the end of the line.

```text
lint/trailing-whitespace
```

Each `Problem` contains a severity, stable code, message, and optional source
span. Parser problems and lint findings remain separate reports.

Document rules read the tree. Pass the original bytes for source rules and
the reference graph for context rules.

Continue with:

- [Configuration](linting/configuration.md) to derive a policy.
- [Fixes](linting/fixes.md) for conservative corrections.
- [Rules](linting/rules.md) to browse the built-in set.
- [Custom rules](linting/custom.md) to add an application rule.

## Configure checks and fixes

`Linter::lint(Document, LintConfig, ?Source, ?ReferenceGraph, ?Profile)` returns
a `ProblemReport`. `LintConfig::recommended()` creates the built-in policy;
`withRule()` and `withoutRule()` derive a new value.

`FixEngine::fix(string $bytes, ?FixOptions, ?Profile)` returns a `FixResult`
with changed bytes, patches, and reparsed state. `FixOptions` controls trailing
whitespace, blank-line bounds, anchor and directive separators, and optional
default-role normalization.
