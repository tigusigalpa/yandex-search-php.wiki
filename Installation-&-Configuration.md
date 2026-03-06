This guide will walk you through installing and configuring the Yandex Search PHP SDK.

## Requirements

Before you begin, please ensure you have the following:

- **PHP 8.0+**
- A **[Yandex Cloud](https://cloud.yandex.ru/) account** with the Search API enabled for your project.
- An **OAuth token** for authentication.

### Getting Your Credentials

1.  **Folder ID**: Open the [Yandex Cloud Console](https://console.cloud.yandex.ru/). Create a new folder or select an existing one. The Folder ID is visible in the URL and on the folder's main page.
2.  **OAuth Token**: Go to [oauth.yandex.ru](https://oauth.yandex.ru/) to register a new application. Choose the "Web services" platform and grant it the necessary permissions for the Yandex Search API. After registration, you will receive an OAuth token.

## Installation

The SDK is installed via Composer. It has a dependency on `tigusigalpa/yandex-cloud-client-php` for handling authentication, so you should require both packages.

```bash
composer require tigusigalpa/yandex-search-php
composer require tigusigalpa/yandex-cloud-client-php
```

## Configuration

Configuration differs slightly depending on whether you are using the SDK in a Laravel application or a plain PHP project.

### For Laravel

The SDK includes a service provider that makes integration seamless.

**1. Publish the Configuration File**

Run the following Artisan command to publish the `yandex-search.php` configuration file to your application's `config` directory:

```bash
php artisan vendor:publish --tag=yandex-search-config
```

**2. Set Environment Variables**

Add your Yandex Cloud credentials to your `.env` file. These values will be automatically used by the service provider.

```env
YANDEX_OAUTH_TOKEN="your_oauth_token_here"
YANDEX_FOLDER_ID="your_folder_id_here"
```

That's it! The `YandexSearchClient` is now registered in the service container and can be accessed via the `YandexSearch` facade or through dependency injection.

### For Plain PHP

In a non-Laravel project, you instantiate the clients manually by passing your credentials to their constructors.

```php
<?php

require_once 'vendor/autoload.php';

use Tigusigalpa\YandexCloudClient\YandexCloudClient;
use Tigusigalpa\YandexSearch\YandexSearchClient;

// 1. Instantiate the base cloud client with your OAuth token
$cloudClient = new YandexCloudClient('YOUR_OAUTH_TOKEN');

// 2. Instantiate the search client with the cloud client and your Folder ID
$searchClient = new YandexSearchClient($cloudClient, 'YOUR_FOLDER_ID');

// You are now ready to make API calls
$results = $searchClient->web()->search('Hello, World!');
```

## How Authentication Works

This SDK simplifies authentication by delegating the entire process to the `yandex-cloud-client-php` package. You only need to provide your long-lived OAuth token and Folder ID.

The underlying client automatically handles:

- **Token Exchange**: It exchanges your OAuth token for a short-lived IAM (Identity and Access Management) token.
- **Automatic Refresh**: It keeps track of the IAM token's expiration and transparently requests a new one before it expires.
- **Authorization Header**: It injects the correct `Authorization: Bearer <IAM_TOKEN>` header into every API request.

This means you don't have to manage the complexity of IAM tokens, ensuring your application's access to the API is always seamless and uninterrupted.
