The Wordstat resource provides programmatic access to the analytics of [Yandex Wordstat](https://wordstat.yandex.ru/). It allows you to analyze keyword popularity, view search trends over time, and see how interest varies by region.

All Wordstat methods are accessed via the `wordstat()` resource:

```php
$wordstat = $searchClient->wordstat();
```

## Get Top Related Phrases

Discover what other phrases people are searching for in conjunction with your target keyword. The `getTop()` method returns a `WordstatTopDTO` containing a list of related phrases and their search counts.

```php
$top = $searchClient->wordstat()->getTop("Laravel framework", [
    "numPhrases" => 20, // Number of phrases to return
    "regions" => [213], // Moscow
    "devices" => "DEVICE_ALL",
]);

echo "Top phrases related to '{$top->phrase}':\n";
foreach ($top->topPhrases as $phrase) {
    echo "- {$phrase['phrase']}: {$phrase['count']} searches\n";
}
```

## Get Dynamics Over Time

Track the popularity of a keyword over a period. The `getDynamics()` method returns a `WordstatDynamicsDTO` with a history of search counts.

```php
$dynamics = $searchClient->wordstat()->getDynamics("PHP programming", [
    "regions" => [1], // Russia
    "devices" => "DEVICE_DESKTOP",
]);

echo "Search dynamics for '{$dynamics->phrase}':\n";
foreach ($dynamics->dynamics as $period) {
    echo "- {$period['date']}: {$period['count']} searches\n";
}
```

## Get Regional Distribution

Find out where a keyword is most popular. The `getRegionsDistribution()` method returns a `WordstatRegionsDistributionDTO` that breaks down search volume by geographic area.

```php
$distribution = $searchClient->wordstat()->getRegionsDistribution("Laravel");

echo "Regional interest for '{$distribution->phrase}':\n";
foreach ($distribution->regionsDistribution as $region) {
    echo "- {$region['name']}: {$region['count']} searches\n";
}
```

## Get Region Tree

To effectively use the `regions` filter, you need the correct region IDs. The `getRegionTree()` method provides the entire hierarchy of Yandex's geographic regions, returning a `WordstatRegionTreeDTO`.

```php
$tree = $searchClient->wordstat()->getRegionTree();

function printRegions($regions, $level = 0) {
    foreach ($regions as $region) {
        echo str_repeat("  ", $level) . "- {$region['name']} (ID: {$region['id']})\n";
        if (!empty($region['children'])) {
            printRegions($region['children'], $level + 1);
        }
    }
}

printRegions($tree->regions);
```

### Device Filter

For `getTop()` and `getDynamics()`, you can filter by the device type used for the search. The available options are:

-   `DEVICE_ALL` (Default)
-   `DEVICE_DESKTOP`
-   `DEVICE_PHONE`
-   `DEVICE_TABLET`
