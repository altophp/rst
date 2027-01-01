# Custom rules

Implement `DocumentRule` for tree-only checks, `SourceRule` for checks that
need exact bytes, or `ContextRule` for checks that need the reference graph.

This document rule requires an Installation section:

```php
use Alto\Rst\Lint\DocumentRule;
use Alto\Rst\Lint\LintConfig;
use Alto\Rst\Lint\Linter;
use Alto\Rst\Rst;
use Alto\Rst\Node\Document;
use Alto\Rst\Node\Section;
use Alto\Rst\Problem\Problem;
use Alto\Rst\Problem\ProblemCollector;
use Alto\Rst\Problem\ProblemSeverity;

final readonly class InstallationSectionRule implements DocumentRule
{
    public function code(): string
    {
        return 'acme/installation-section';
    }

    public function check(
        Document $document,
        ProblemCollector $problems,
    ): void {
        foreach ($document->descendants() as $node) {
            if ($node instanceof Section
                && 'Installation' === $node->title->text->text
            ) {
                return;
            }
        }

        $problems->add(new Problem(
            ProblemSeverity::Warning,
            $this->code(),
            'Add an Installation section.',
            $document->span(),
        ));
    }
}

$config = LintConfig::recommended()->withRule(new InstallationSectionRule());
$document = Rst::docutils()->parse("Guide\n=====\n\nWelcome.\n")->document();

foreach (new Linter()->lint($document, $config) as $problem) {
    echo $problem->message, "\n";
}
```

The rule suggests a change to the author.

```text
Add an Installation section.
```

An extension can register the same rule through `lintRules()`.
