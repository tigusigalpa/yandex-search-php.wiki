Ресурс Wordstat предоставляет программный доступ к аналитике [Яндекс.Вордстат](https://wordstat.yandex.ru/). Он позволяет анализировать популярность ключевых слов, просматривать динамику поисковых запросов во времени и видеть, как интерес меняется в зависимости от региона.

Все методы Wordstat доступны через ресурс `wordstat()`:

```php
$wordstat = $searchClient->wordstat();
```

## Получить топ связанных фраз

Узнайте, какие еще фразы люди ищут вместе с вашим целевым ключевым словом. Метод `getTop()` возвращает объект `WordstatTopDTO`, содержащий список связанных фраз и количество их поисковых запросов.

```php
$top = $searchClient->wordstat()->getTop("фреймворк Laravel", [
    "numPhrases" => 20, // Количество возвращаемых фраз
    "regions" => [213], // Москва
    "devices" => "DEVICE_ALL",
]);

echo "Топ фраз, связанных с '{$top->phrase}':\n";
foreach ($top->topPhrases as $phrase) {
    echo "- {$phrase['phrase']}: {$phrase['count']} запросов\n";
}
```

## Получить динамику во времени

Отслеживайте популярность ключевого слова за определенный период. Метод `getDynamics()` возвращает `WordstatDynamicsDTO` с историей количества поисковых запросов.

```php
$dynamics = $searchClient->wordstat()->getDynamics("программирование на PHP", [
    "regions" => [1], // Россия
    "devices" => "DEVICE_DESKTOP",
]);

echo "Динамика поиска для '{$dynamics->phrase}':\n";
foreach ($dynamics->dynamics as $period) {
    echo "- {$period['date']}: {$period['count']} запросов\n";
}
```

## Получить региональное распределение

Узнайте, где ключевое слово наиболее популярно. Метод `getRegionsDistribution()` возвращает `WordstatRegionsDistributionDTO`, который показывает распределение объема поиска по географическим областям.

```php
$distribution = $searchClient->wordstat()->getRegionsDistribution("Laravel");

echo "Региональный интерес для '{$distribution->phrase}':\n";
foreach ($distribution->regionsDistribution as $region) {
    echo "- {$region['name']}: {$region['count']} запросов\n";
}
```

## Получить дерево регионов

Для эффективного использования фильтра `regions` вам понадобятся правильные идентификаторы регионов. Метод `getRegionTree()` предоставляет полную иерархию географических регионов Яндекса, возвращая `WordstatRegionTreeDTO`.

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

### Фильтр по устройствам

Для `getTop()` и `getDynamics()` вы можете фильтровать по типу устройства, использованного для поиска. Доступные опции:

-   `DEVICE_ALL` (по умолчанию)
-   `DEVICE_DESKTOP`
-   `DEVICE_PHONE`
-   `DEVICE_TABLET`
