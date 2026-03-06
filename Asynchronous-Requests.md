The Yandex Search API supports asynchronous (non-blocking) operations for web search. This is particularly useful for potentially long-running queries that might otherwise cause a timeout in a synchronous request-response cycle.

The workflow involves two main steps:

1.  **Initiate the search**: Call an `...Async()` method, which immediately returns an `Operation` object containing an ID for the background task.
2.  **Check the status**: Use the `operations()` resource to poll the status of the task using its ID. Once the task is complete, the result will be available in the response.

## Initiating an Asynchronous Search

To start a web search in the background, use the `searchAsync()` method on the `web()` resource. It takes the same arguments as the synchronous `search()` method.

```php
// The query and options are the same as a synchronous search
$query = "in-depth analysis of PHP performance";
$options = ["region" => 213];

// Initiate the search and get the operation object
$operation = $searchClient->web()->searchAsync($query, $options);

// You should store this ID to check the result later
$operationId = $operation->id;

echo "Search initiated with Operation ID: {$operationId}\n";
```

## Checking the Operation Status

To check the status and retrieve the result of an asynchronous operation, use the `get()` method on the `operations()` resource, passing the stored operation ID.

```php
$operationId = "your_stored_operation_id";

// Poll the operations endpoint
$resultOperation = $searchClient->operations()->get($operationId);

if ($resultOperation->done) {
    echo "Search is complete!\n";

    // The actual search results are in the `response` property
    $searchResults = $resultOperation->response; // This is a SearchResultDTO

    echo "Found {$searchResults->foundHuman} results.\n";
    foreach ($searchResults->documents as $doc) {
        echo "- {$doc->title}\n";
    }
} else {
    echo "Search is still in progress. Please check again later.\n";
}
```

### The Operation Result Object

The `operations()->get()` method returns an `OperationDTO` with the following key properties:

-   `id` (`string`): The unique identifier for the operation.
-   `description` (`string`): A description of the operation.
-   `createdAt` (`string`): The timestamp when the operation was created.
-   `createdBy` (`string`): The user who initiated the operation.
-   `modifiedAt` (`string`): The timestamp of the last modification.
-   `done` (`bool`): A boolean indicating whether the operation has finished. **This is the most important property to check.**
-   `response` (`mixed`): If `done` is `true`, this property will contain the final result of the operation (e.g., a `SearchResultDTO` for a web search). If `done` is `false`, this will be `null`.
-   `error` (`array|null`): If the operation failed, this property will contain details about the error.

### Implementation Example: A Simple Polling Loop

In a real-world application, you might implement a polling mechanism in a background job or a command.

```php
$operation = $searchClient->web()->searchAsync("complex query");
$operationId = $operation->id;

$maxAttempts = 5;
$attempt = 0;

while ($attempt < $maxAttempts) {
    $result = $searchClient->operations()->get($operationId);

    if ($result->done) {
        if ($result->error) {
            echo "Operation failed: " . $result->error["message"];
            break;
        }
        
        $searchResults = $result->response;
        echo "Success! Found {$searchResults->found} results.";
        break;
    }

    echo "Attempt {$attempt}: Not done yet, waiting 5 seconds...\n";
    sleep(5); // Be mindful of rate limits in a real app
    $attempt++;
}
```