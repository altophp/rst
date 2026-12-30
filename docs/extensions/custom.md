# Custom extension

Count the nodes in a guide with a custom statistics provider.

```php
use Alto\Rst\Extension\AbstractExtension;
use Alto\Rst\Extension\ExtensionStatistics;
use Alto\Rst\Extension\StatisticsProvider;
use Alto\Rst\Node\Document;
use Alto\Rst\Profile\Profile;
use Alto\Rst\Source\Source;
use Alto\Rst\Rst;

final readonly class AcmeExtension extends AbstractExtension
{
    public function name(): string
    {
        return 'acme';
    }

    public function statisticsProviders(): array
    {
        return [new NodeCount()];
    }
}

final readonly class NodeCount implements StatisticsProvider
{
    public function name(): string
    {
        return 'nodes';
    }

    public function collect(
        Document $document,
        Source $source,
        Profile $profile,
    ): array {
        return ['count' => iterator_count($document->descendants())];
    }
}

$source = Source::fromString("Guide\n=====\n\nWelcome.\n");
$parsed = Rst::sphinx()->parse($source->bytes);
$profile = Profile::sphinx()->withExtension(new AcmeExtension());
$groups = new ExtensionStatistics()->collect(
    $parsed->document(),
    $source,
    $profile,
);

echo $groups['nodes']['count'];
```

The provider counts descendants of the document root.

```text
5
```

Provider names become stable keys inside the extension statistics group. A
provider returns only scalar values or `null` and receives immutable document,
source, and profile inputs.

See [Extension points](extension-points.md) for other ways to extend a profile.
