Generative Search combines the power of the Yandex search index with the intelligence of YandexGPT. Instead of just getting a list of links, you can ask a question and receive a direct, synthesized answer backed by information from real web sources.

All generative search methods are accessed via the `gen()` resource:

```php
$genSearch = $searchClient->gen();
```

## Asking a Question

To perform a generative search, you send a series of messages to the `search()` method. The simplest case is a single user question. The response is a `GenSearchResponseDTO` containing the AI-generated answer and a list of the sources it used.

```php
$response = $searchClient->gen()->search([
    ["role" => "ROLE_USER", "content" => "What is the Laravel framework and why is it popular?"]
]);

// The AI-generated answer
echo "Answer: " . $response->answer . "\n";

// List of sources used to generate the answer
echo "\nSources:\n";
foreach ($response->sources as $source) {
    $used = $source->used ? "[USED]" : "";
    echo "- {$source->title} ({$source->url}) {$used}\n";
}
```

### Message Structure

The `messages` array requires each message to have a `role` and `content`.

-   **`role`**: Can be `ROLE_USER` for user questions or `ROLE_ASSISTANT` for previous AI responses (used in multi-turn conversations).
-   **`content`**: The text of the message.

## Multi-Turn Conversations

You can create a conversational experience by passing the entire history of the chat in subsequent requests. This allows the AI to understand follow-up questions in context.

```php
// First turn
$messages = [
    ["role" => "ROLE_USER", "content" => "What is Laravel?"],
];
$response1 = $searchClient->gen()->search($messages);
echo "User: What is Laravel?\n";
echo "AI: " . $response1->answer . "\n";

// Append the AI's answer and ask a follow-up question
$messages[] = ["role" => "ROLE_ASSISTANT", "content" => $response1->answer];
$messages[] = ["role" => "ROLE_USER", "content" => "How do I install it?"];

$response2 = $searchClient->gen()->search($messages);
echo "\nUser: How do I install it?\n";
echo "AI: " . $response2->answer . "\n";
```

## Restricting the Search Scope

By default, the generative search uses the entire Yandex index. You can restrict the search to a specific website, a single host, or even a particular URL by passing a second argument with the scope. These options are mutually exclusive.

```php
// Search only within the laravel.com domain
$response = $searchClient->gen()->search(
    [["role" => "ROLE_USER", "content" => "How does Laravel's service container work?"]],
    ["site" => "laravel.com"]
);

// Search only on the php.net host
$response = $searchClient->gen()->search(
    [["role" => "ROLE_USER", "content" => "What's new in PHP 8.3?"]],
    ["host" => "php.net"]
);

// Base the answer only on the content of a specific URL
$response = $searchClient->gen()->search(
    [["role" => "ROLE_USER", "content" => "Summarize the installation steps."]],
    ["url" => "https://laravel.com/docs/10.x/installation"]
);
```

## Other Parameters

You can also control other aspects of the search, such as typo correction and filtering.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `fixMisspell` | `bool` | Whether to automatically correct typos in the user's query. Defaults to `true`. |
| `enableNrfmDocs`| `bool` | Enable filtering of non-relevant and non-functional documents. |
| `searchFilters` | `array` | An array of search filters to apply. |
| `searchType` | `string` | The search index to use (e.g., `SEARCH_TYPE_RU`). |
| `getPartialResults`| `bool` | Whether to return partial results as they become available. |
