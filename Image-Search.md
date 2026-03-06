The Image Search resource allows you to find images based on a text query or to find similar images based on an existing one (reverse image search).

All image search methods are accessed via the `images()` resource:

```php
$imageSearch = $searchClient->images();
```

## Search by Text

To find images matching a description, use the `search()` method. It returns an `ImageSearchResponseDTO` containing a collection of `ImageDTO` objects.

```php
$results = $searchClient->images()->search("sunset over mountains");

echo "Found a total of {$results->total} images.\n";

foreach ($results->images as $image) {
    echo "URL: {$image->url}\n";
    echo "Source: {$image->pageTitle} ({$image->pageUrl})\n";
    echo "Dimensions: {$image->width}x{$image->height}\n";
    echo "---\n";
}
```

### Filtering Results

You can refine your text search by providing an `imageSpec` array. This allows you to filter by size, orientation, format, and dominant color.

```php
$results = $searchClient->images()->search("cute cats", [
    "imageSpec" => [
        "size" => "IMAGE_SIZE_LARGE",
        "orientation" => "IMAGE_ORIENTATION_SQUARE",
        "format" => "IMAGE_FORMAT_JPEG",
        "color" => "IMAGE_COLOR_ORANGE",
    ]
]);
```

#### Filter Reference

| Filter | Available Values |
| :--- | :--- |
| `size` | `IMAGE_SIZE_ENORMOUS`, `IMAGE_SIZE_LARGE`, `IMAGE_SIZE_MEDIUM`, `IMAGE_SIZE_SMALL`, `IMAGE_SIZE_TINY`, `IMAGE_SIZE_WALLPAPER` |
| `orientation` | `IMAGE_ORIENTATION_VERTICAL`, `IMAGE_ORIENTATION_HORIZONTAL`, `IMAGE_ORIENTATION_SQUARE` |
| `format` | `IMAGE_FORMAT_JPEG`, `IMAGE_FORMAT_GIF`, `IMAGE_FORMAT_PNG` |
| `color` | `IMAGE_COLOR_COLOR`, `IMAGE_COLOR_GRAYSCALE`, `IMAGE_COLOR_RED`, `IMAGE_COLOR_ORANGE`, `IMAGE_COLOR_YELLOW`, `IMAGE_COLOR_GREEN`, `IMAGE_COLOR_CYAN`, `IMAGE_COLOR_BLUE`, `IMAGE_COLOR_VIOLET`, `IMAGE_COLOR_WHITE`, `IMAGE_COLOR_BLACK` |

## Reverse Image Search

If you have an image and want to find similar ones, use the `searchByImage()` method. You can provide the source image in one of three ways:

1.  **By URL**: Provide a direct public URL to the image.
2.  **By Raw Data**: Provide the base64-encoded content of the image file.
3.  **By CBIR ID**: Use the `cbirId` from a previous image search result to find more images like it.

```php
// 1. By URL
$resultsByUrl = $searchClient->images()->searchByImage([
    "url" => "https://example.com/path/to/image.jpg"
]);

// 2. By raw file content
$imageData = base64_encode(file_get_contents("path/to/local/image.jpg"));
$resultsByData = $searchClient->images()->searchByImage([
    "data" => $imageData
]);

// 3. By CBIR ID from another image
$firstImage = $resultsByUrl->images[0];
if ($firstImage->cbirId) {
    $resultsByCbir = $searchClient->images()->searchByImage([
        "id" => $firstImage->cbirId
    ]);
}
```

This method also returns an `ImageSearchResponseDTO`, allowing you to browse through visually similar images.
