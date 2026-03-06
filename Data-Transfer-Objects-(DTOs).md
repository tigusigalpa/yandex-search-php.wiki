One of the core features of this SDK is its use of type-safe, read-only Data Transfer Objects (DTOs). Every successful API response is mapped to a dedicated DTO class, providing a predictable and easy-to-use structure for the data you receive.

This approach offers several advantages over working with associative arrays:

-   **Predictability**: You always know the exact structure of the response.
-   **IDE Auto-completion**: Your IDE can provide hints for available properties, reducing typos and guesswork.
-   **Read-Only**: Properties are public but read-only, preventing accidental modification of the response data within your application.
-   **Clarity**: The code is more self-documenting. `_` is clearer than `_`.

## Common DTOs

Below is an overview of the most common DTOs you will encounter when using the SDK.

### Web Search: `SearchResultDTO`

Returned by `web()->search()`.

-   `found` (`int`): The total number of documents found.
-   `foundHuman` (`string`): A human-readable string of the number of documents found (e.g., "2 million results").
-   `documents` (`array`): An array of `SearchDocumentDTO` objects.

#### `SearchDocumentDTO`

-   `url` (`string`): The URL of the document.
-   `domain` (`string`): The domain of the document.
-   `title` (`string`): The title of the document.
-   `passage` (`string|null`): A highlighted snippet from the document matching the query.
-   `mimeType` (`string`): The MIME type of the document.
-   `modified` (`string`): The last modification date of the document.

### Generative Search: `GenSearchResponseDTO`

Returned by `gen()->search()`.

-   `answer` (`string`): The AI-synthesized answer.
-   `sources` (`array`): An array of `GenSearchSourceDTO` objects, representing the web pages used to generate the answer.
-   `searchQueries` (`array`): The search queries used by the model.
-   `isAnswerRejected` (`bool`): Indicates if the generated answer was rejected by safety filters.
-   `isBulletAnswer` (`bool`): Indicates if the answer is formatted as a list.

#### `GenSearchSourceDTO`

-   `url` (`string`): The URL of the source.
-   `title` (`string`): The title of the source page.
-   `used` (`bool`): Whether this specific source was actively used in formulating the final answer.

### Image Search: `ImageSearchResponseDTO`

Returned by `images()->search()` and `images()->searchByImage()`.

-   `total` (`int`): The total number of images found.
-   `images` (`array`): An array of `ImageDTO` objects.

#### `ImageDTO`

-   `url` (`string`): The direct URL to the image file.
-   `pageUrl` (`string`): The URL of the page where the image was found.
-   `pageTitle` (`string`): The title of the page.
-   `width` (`int`): The width of the image in pixels.
-   `height` (`int`): The height of the image in pixels.
-   `format` (`string`): The image format (e.g., "jpeg", "png").
-   `cbirId` (`string|null`): An ID that can be used for a reverse image search to find similar images.

### Asynchronous Operations: `OperationDTO`

Returned by `web()->searchAsync()` and `operations()->get()`.

-   `id` (`string`): The unique ID of the operation.
-   `done` (`bool`): `true` if the operation is complete, `false` otherwise.
-   `response` (`mixed|null`): The result of the operation (e.g., a `SearchResultDTO`) if `done` is `true`.
-   `error` (`array|null`): Error details if the operation failed.

## Working with DTOs

All DTOs are instantiated via a static `fromArray()` method, which the client uses internally. You will typically only interact with the public, read-only properties of the objects returned from the client methods.

```php
$results = $searchClient->web()->search("PHP DTOs");

// Accessing properties is straightforward
$firstDoc = $results->documents[0];

echo "Title: " . $firstDoc->title;

// This will cause an error because properties are read-only
// $firstDoc->title = "New Title"; // Error: Cannot modify readonly property
```
