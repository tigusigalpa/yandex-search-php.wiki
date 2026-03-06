This guide shows the fastest way to get up and running with the Yandex Search PHP SDK.

## Plain PHP

In a standard PHP project, you can get search results in just three essential lines of code after installation and including the Composer autoloader.

```php
<?php

require_once 'vendor/autoload.php';

use Tigusigalpa\YandexCloudClient\YandexCloudClient;
use Tigusigalpa\YandexSearch\YandexSearchClient;

// 1. Authenticate with your OAuth Token
$cloudClient = new YandexCloudClient('YOUR_OAUTH_TOKEN');

// 2. Create the Search Client with your Folder ID
$searchClient = new YandexSearchClient($cloudClient, 'YOUR_FOLDER_ID');

// 3. Perform a search!
$results = $searchClient->web()->search('Laravel PHP framework');

// And process the results
echo "Found: {$results->found} results\n";
foreach ($results->documents as $doc) {
    echo "- {$doc->title} — {$doc->url}\n";
}
```

## Laravel

In a Laravel application, it's even simpler thanks to the service provider and facade. Once you've [configured your `.env` file](https://github.com/tigusigalpa/yandex-search-php/wiki/Installation-&-Configuration), you can use the `YandexSearch` facade anywhere in your application.

### Using the Facade

Here is a basic example of performing a web search from a controller method.

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\YandexSearch\Laravel\Facades\YandexSearch;

class SearchController extends Controller
{
    public function search(Request $request)
    {
        $query = $request->input('q', 'Laravel');

        // Use the facade to access the web search resource
        $results = YandexSearch::web()->search($query);

        return view('search-results', compact('results'));
    }
}
```

### Using Dependency Injection

For better testability and adherence to SOLID principles, you can inject the `YandexSearchClient` directly into your controller's constructor or method.

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\YandexSearch\YandexSearchClient;

class SearchController extends Controller
{
    private $yandexSearch;

    // Inject the client via the constructor
    public function __construct(YandexSearchClient $yandexSearch)
    {
        $this->yandexSearch = $yandexSearch;
    }

    public function search(Request $request)
    {
        $query = $request->input('q', 'Laravel');

        // Use the injected client instance
        $results = $this->yandexSearch->web()->search($query);

        return view('search-results', compact('results'));
    }
}
```
