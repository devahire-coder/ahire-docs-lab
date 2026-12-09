# Getting Started

## Overview

The Google Books API allows developers to search for books and retrieve information about individual books programmatically.

This guide explains how to configure access to the API and make your first request.

## Prerequisites

Before you begin, make sure you have:

- A Google account.
- A Google Cloud project.
- The Google Books API enabled in your project.
- An API key.
- A web browser or an HTTP client to send API requests.

For instructions on creating and securing an API key, see [Authentication](authentication.md).

## API Base URL

All requests in this project use the following base URL:

```text
https://www.googleapis.com/books/v1
```

The API uses REST and returns responses in JSON format.

## Configure API Access

Follow these steps to configure API access:

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Select your Google Cloud project.
3. Enable the Google Books API.
4. Navigate to **APIs & Services > Credentials**.
5. Create an API key if you do not already have one.
6. Restrict the API key to the Books API.

Keep your API key secure. Do not include an actual key in publicly shared documentation or source code.

## Make Your First API Request

You can start by searching for books using the volumes endpoint.

### Request

The following example searches for books matching the term `harry potter` and requests up to five results.

```http
GET https://www.googleapis.com/books/v1/volumes?q=harry+potter&maxResults=5&key=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your API key.

You can open this URL in a browser or send it using an HTTP client.

### Response

A successful request returns a JSON response containing the search results.

An abbreviated example is shown below:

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

The example shows the structure of a search response. The actual response may contain additional fields and different search results.

## Understand the Response

The response contains the following important fields:

| Field | Description |
|---|---|
| `kind` | Identifies the type of resource returned. |
| `totalItems` | Total number of volumes matching the search query. |
| `items` | Array containing the matching volume resources. |
| `id` | Unique identifier of a volume. |
| `volumeInfo` | Contains bibliographic information about a book. |

Each item in the `items` array represents a book or volume.

The `id` field is particularly useful because you can use it to retrieve detailed information about an individual book.

## Next Steps

After making your first request, explore the following endpoints:

- [Search for Books](endpoints/search-books.md) – Search for books using query terms and optional parameters.
- [Retrieve a Book](endpoints/retrieve-book.md) – Retrieve detailed information about a specific book.

For information about API keys and OAuth 2.0, see [Authentication](authentication.md).

## Additional Resources

- [Google Books API – Getting Started](https://developers.google.com/books/docs/v1/getting_started)
- [Google Books API – Using the API](https://developers.google.com/books/docs/v1/using)
- [Google Books API Reference](https://developers.google.com/books/docs/v1/reference)
