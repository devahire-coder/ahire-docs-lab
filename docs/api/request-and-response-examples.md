# Request and Response Examples

## Overview

This page provides practical examples of requests and responses using the Google Books API.

The examples demonstrate how to search for books, refine search queries, control the number of results, and retrieve results across multiple pages.

All examples use the following base URL:

`https://www.googleapis.com/books/v1`

## Example 1: Search for Books by Keyword

Use the `q` parameter to search for books containing specific terms.

### Request

Search for books matching the term `harry potter`.

```http
GET https://www.googleapis.com/books/v1/volumes?q=harry+potter&key=YOUR_API_KEY
```

### Response

An abbreviated response is shown below.

```json
{
  "kind": "books#volumes",
  "totalItems": 617,
  "items": [
    {
      "kind": "books#volume",
      "id": "O-gmvgAACAAJ",
      "volumeInfo": {
        "title": "Harry Potter and the Philosopher's Stone",
        "authors": [
          "J. K. Rowling"
        ],
        "publisher": "Bloomsbury",
        "publishedDate": "2017"
      }
    }
  ]
}
```

The `totalItems` field indicates the total number of matching volumes. The `items` array contains the volumes returned in the current response.

## Example 2: Search by Book Title

Use the `intitle:` search operator to search for terms in book titles.

### Request

```http
GET https://www.googleapis.com/books/v1/volumes?q=intitle:harry+potter&key=YOUR_API_KEY
```

### Explanation

The `intitle:` operator restricts the search to book titles containing the specified terms.

## Example 3: Search by Author

Use the `inauthor:` search operator to search for books by a particular author.

### Request

```http
GET https://www.googleapis.com/books/v1/volumes?q=inauthor:rowling&key=YOUR_API_KEY
```

### Explanation

The `inauthor:` operator searches for books associated with the specified author.

## Example 4: Limit the Number of Results

Use the `maxResults` parameter to specify the maximum number of volumes returned in a response.

### Request

The following example requests five matching volumes.

```http
GET https://www.googleapis.com/books/v1/volumes?q=harry+potter&maxResults=5&key=YOUR_API_KEY
```

### Explanation

- `maxResults=5` limits the response to a maximum of five volumes.
- The API supports a maximum value of 40 for this parameter.
- If fewer matching volumes are available, the response contains fewer results.

## Example 5: Retrieve the Next Page of Results

Use the `startIndex` and `maxResults` parameters to retrieve results across multiple requests.

### Request

The following example retrieves the next five results after the first five.

```http
GET https://www.googleapis.com/books/v1/volumes?q=harry+potter&startIndex=5&maxResults=5&key=YOUR_API_KEY
```

### Explanation

- `startIndex=5` specifies the index of the first result to return.
- `maxResults=5` requests up to five results.
- The first result has an index of `0`.

For example:

| Request | startIndex | maxResults |
|---|---:|---:|
| First page | 0 | 5 |
| Second page | 5 | 5 |
| Third page | 10 | 5 |

The `totalItems` field indicates the total number of matching volumes, which may be greater than the number returned in an individual response.

## Example 6: Retrieve a Specific Book

Use the volume ID to retrieve detailed information about an individual book.

### Request

```http
GET https://www.googleapis.com/books/v1/volumes/O-gmvgAACAAJ?key=YOUR_API_KEY
```

### Explanation

The volume ID identifies the book to retrieve.

For more information, see [Retrieve a Book](endpoints/retrieve-book.md).

## Common Request Parameters

| Parameter | Description | Example |
|---|---|---|
| `q` | Search query. | `q=harry+potter` |
| `maxResults` | Maximum number of results to return. | `maxResults=5` |
| `startIndex` | Index of the first result to return. | `startIndex=5` |
| `key` | API key used to identify the application. | `key=YOUR_API_KEY` |

## Additional Information

- Search results are returned in JSON format.
- The `items` array contains the volume resources returned by the search.
- The `totalItems` field indicates the total number of matching volumes.
- Use `startIndex` and `maxResults` to retrieve results across multiple requests.
- The API may return fewer results than requested if fewer matching volumes are available.
- Search results can vary depending on the query and the information available in the Google Books database.

## Related Documentation

- [Getting Started](getting-started.md)
- [Authentication](authentication.md)
- [Search for Books](endpoints/search-books.md)
- [Retrieve a Book](endpoints/retrieve-book.md)
- [Errors](errors.md)

## Additional Resources

- [Google Books API – Using the API](https://developers.google.com/books/docs/v1/using)
- [Google Books API – Volumes: List](https://developers.google.com/books/docs/v1/reference/volumes/list)
