Writing automated tests for your application is crucial. This SDK is designed to be easily testable, allowing you to mock API calls and test your application logic in isolation without making actual requests to the Yandex Search API.

This is achieved by leveraging the underlying `yandex-cloud-client-php` package, which allows for the injection of a custom Guzzle HTTP client.

## Mocking the Search Client

In your tests, instead of letting the `YandexSearchClient` create its own real HTTP client, you can create a mock Guzzle client and inject it. This gives you full control over the responses your application receives from the SDK.

Here is the general approach:

1.  **Create a Mock Guzzle Client**: Use a library like `guzzlehttp/guzzle-services` or PHPUnit's mocking capabilities to create a mock `GuzzleHttp\Client`.
2.  **Prepare a Mock Response**: Create a `GuzzleHttp\Psr7\Response` object with the desired status code and a JSON body that mimics a real API response.
3.  **Configure the Mock Client**: Set up the mock client to return your mock response when a request is made.
4.  **Inject the Mock Client**: Instantiate the `YandexCloudClient` and then the `YandexSearchClient` with your mocked Guzzle client.
5.  **Bind to Service Container (Laravel)**: In a Laravel test environment, you can use the service container to bind your mocked `YandexSearchClient` instance, ensuring your application uses the mock instead of the real one.

## Example: Testing a Laravel Controller

Let's say you have a `SearchController` that uses the `YandexSearchClient` to get results.

**The Controller:**
```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\YandexSearch\YandexSearchClient;

class SearchController extends Controller
{
    public function __invoke(Request $request, YandexSearchClient $yandexSearch)
    {
        $results = $yandexSearch->web()->search($request->input("query"));

        return view("search.results", ["count" => $results->found]);
    }
}
```

**The Test:**

Here is how you could write a feature test for this controller using PHPUnit and Laravel's testing tools.

```php
namespace Tests\Feature;

use GuzzleHttp\Client as GuzzleClient;
use GuzzleHttp\Handler\MockHandler;
use GuzzleHttp\HandlerStack;
use GuzzleHttp\Psr7\Response;
use Tests\TestCase;
use Tigusigalpa\YandexCloudClient\YandexCloudClient;
use Tigusigalpa\YandexSearch\YandexSearchClient;

class SearchControllerTest extends TestCase
{
    /** @test */
    public function it_displays_the_search_result_count()
    {
        // 1. Prepare the mock JSON response from the Yandex API
        $mockApiResponse = json_encode([
            "result" => [
                "found" => 12345,
                "foundHuman" => "12 thousand results",
                "documents" => [],
            ]
        ]);

        // 2. Create a mock Guzzle handler
        $mockHandler = new MockHandler([
            new Response(200, ["Content-Type" => "application/json"], $mockApiResponse),
        ]);
        $handlerStack = HandlerStack::create($mockHandler);
        $mockGuzzleClient = new GuzzleClient(["handler" => $handlerStack]);

        // 3. Create the search client with the mocked Guzzle client
        // We pass a dummy token and folder ID as they won't be used
        $cloudClient = new YandexCloudClient("dummy-token", $mockGuzzleClient);
        $mockSearchClient = new YandexSearchClient($cloudClient, "dummy-folder-id");

        // 4. Bind our mock instance into the Laravel service container
        $this->app->instance(YandexSearchClient::class, $mockSearchClient);

        // 5. Make the request to our controller
        $response = $this->get("/search?query=laravel");

        // 6. Assert that the view received the correct data
        $response->assertOk();
        $response->assertViewIs("search.results");
        $response->assertViewHas("count", 12345);
    }
}
```

## Running the Package's Test Suite

You can run the SDK's own internal tests, static analysis, and code style checks using the following Composer scripts from the package root:

```bash
# Run the full PHPUnit test suite
composer test

# Run static analysis with PHPStan (level 8)
composer phpstan

# Check for PSR-12 code style violations
composer cs-check

# Automatically fix code style violations
composer cs-fix
```
