The Web Search resource is the most common feature, providing classic text search functionality. It allows you to query the Yandex search index and receive a structured list of results.

All web search methods are accessed via the `web()` resource on the main client:

```php
$webSearch = $searchClient->web();
```

## Performing a Basic Search

The simplest way to perform a search is to provide a query string to the `search()` method. The method returns a `SearchResultDTO` object containing the results.

```php
$results = $searchClient->web()->search("PHP programming tutorials");

echo "Found a total of {$results->foundHuman} documents.\n";

foreach ($results->documents as $doc) {
    echo "[{$doc->title}]({$doc->url})\n";
    echo "Domain: {$doc->domain}\n";
    if ($doc->passage) {
        echo "Snippet: {$doc->passage}\n";
    }
    echo "---\n";
}
```

## Advanced Search Options

The `search()` method accepts an optional second argument: an associative array of parameters to customize the search query. This allows for fine-grained control over sorting, filtering, grouping, and more.

```php
$results = $searchClient->web()->search("Laravel framework", [
    // Search in the Russian index
    "searchType" => "SEARCH_TYPE_RU",

    // Enable moderate content filtering
    "familyMode" => "FAMILY_MODE_MODERATE",

    // Get the second page of results (0-indexed)
    "page" => 1,

    // Sort results by time in descending order
    "sortSpec" => [
        "sortMode" => "SORT_MODE_BY_TIME",
        "sortOrder" => "SORT_ORDER_DESC",
    ],

    // Group results by domain
    "groupSpec" => [
        "groupMode" => "GROUP_MODE_DEEP",
        "groupsOnPage" => 10,
        "docsInGroup" => 3,
    ],

    // Limit the number of text snippets per document
    "maxPassages" => 2,

    // Target the search to a specific region (e.g., 213 for Moscow)
    "region" => 213,
]);
```

### Available Parameters

The following table details the available options for web search.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `searchType` | `string` | The search index to use. Common values include `SEARCH_TYPE_RU` (Russian), `SEARCH_TYPE_COM` (International), and others for specific countries. |
| `familyMode` | `string` | The strictness of the family-friendly content filter. Can be `FAMILY_MODE_NONE`, `FAMILY_MODE_MODERATE`, or `FAMILY_MODE_STRICT`. |
| `page` | `int` | The zero-based page number of the results to retrieve. |
| `fixTypoMode` | `string` | Controls automatic query typo correction. Can be `FIX_TYPO_MODE_ON` (default) or `FIX_TYPO_MODE_OFF`. |
| `sortSpec` | `array` | An array specifying the sorting mode and order. `sortMode` can be `SORT_MODE_BY_RELEVANCE` or `SORT_MODE_BY_TIME`. `sortOrder` can be `SORT_ORDER_ASC` or `SORT_ORDER_DESC`. |
| `groupSpec` | `array` | An array specifying how to group results. `groupMode` can be `GROUP_MODE_FLAT` or `GROUP_MODE_DEEP`. |
| `maxPassages` | `int` | The maximum number of highlighted text snippets (passages) to return for each document. |
| `region` | `int` | The ID of a Yandex region to geo-target the search results. |

## Asynchronous Web Search

For long-running queries, you can use the `searchAsync()` method to initiate a search without blocking your application. This method immediately returns an `OperationDTO` which contains an ID for the background task.

See the **[Asynchronous Requests](https://github.com/tigusigalpa/yandex-search-php/wiki/Asynchronous-Requests)** page for a detailed guide on how to poll for and retrieve the final results.

```php
// Initiate the search
$operation = $searchClient->web()->searchAsync("in-depth PHP tutorials");

// Store the operation ID to check later
$operationId = $operation->id;
```
