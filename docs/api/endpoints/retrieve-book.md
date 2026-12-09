# Retrieve a Book

## Overview

Use this endpoint to retrieve detailed information about a specific book using its volume ID.

## Endpoint

`GET https://www.googleapis.com/books/v1/volumes/{volumeId}`

## Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `volumeId` | String | Yes | The unique identifier of the book to retrieve. |

## Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `key` | String | Yes* | The API key used to authenticate the request. |

*An API key is required for the request example documented in this project.

## Request Example

The following example retrieves information about *Harry Potter and the Philosopher's Stone*.

```http
GET https://www.googleapis.com/books/v1/volumes/O-gmvgAACAAJ?key=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with your Google Books API key.

## Response Example

A successful request returns a JSON object containing information about the requested book.

```json
{
  "kind": "books#volume",
  "id": "O-gmvgAACAAJ",
  "etag": "f+dPExEcaoo",
  "selfLink": "https://www.googleapis.com/books/v1/volumes/O-gmvgAACAAJ",
  "volumeInfo": {
    "title": "Harry Potter and the Philosopher's Stone",
    "subtitle": "Gryffindor",
    "authors": [
      "J. K. Rowling"
    ],
    "publisher": "Bloomsbury",
    "publishedDate": "2017",
    "pageCount": 350,
    "printType": "BOOK",
    "averageRating": 5,
    "ratingsCount": 1,
    "language": "en"
  },
  "saleInfo": {
    "country": "IN",
    "saleability": "NOT_FOR_SALE",
    "isEbook": false
  },
  "accessInfo": {
    "country": "IN",
    "viewability": "NO_PAGES",
    "embeddable": false,
    "publicDomain": false,
    "accessViewStatus": "NONE"
  }
}
```

## Response Fields

The following table describes the key fields returned in the response.

| Field | Type | Description |
|---|---|---|
| `kind` | String | Identifies the resource type. The value is `books#volume`. |
| `id` | String | Unique identifier of the book. |
| `etag` | String | Identifier used to represent the current version of the resource. |
| `selfLink` | String | URL of the resource. |
| `volumeInfo` | Object | Contains bibliographic information about the book. |
| `saleInfo` | Object | Contains information about the book's availability for purchase. |
| `accessInfo` | Object | Contains information about the book's reading and access permissions. |

### volumeInfo Object

| Field | Type | Description |
|---|---|---|
| `title` | String | Title of the book. |
| `subtitle` | String | Subtitle of the book. |
| `authors` | Array of strings | Names of the book's authors. |
| `publisher` | String | Publisher of the book. |
| `publishedDate` | String | Publication date or year. |
| `description` | String | Description of the book. |
| `industryIdentifiers` | Array of objects | Contains industry-standard identifiers such as ISBN-10 and ISBN-13. |
| `pageCount` | Integer | Number of pages in the book. |
| `printType` | String | Type of publication, such as `BOOK`. |
| `averageRating` | Number | Average user rating. |
| `ratingsCount` | Integer | Number of ratings received. |
| `language` | String | Language code of the book, such as `en`. |
| `imageLinks` | Object | Contains URLs for book cover images. |

### saleInfo Object

| Field | Type | Description |
|---|---|---|
| `country` | String | Country associated with the sale information. |
| `saleability` | String | Indicates whether the book is available for sale. |
| `isEbook` | Boolean | Indicates whether the book is available as an ebook. |

### accessInfo Object

| Field | Type | Description |
|---|---|---|
| `country` | String | Country associated with the access information. |
| `viewability` | String | Indicates the level of access to the book's content. |
| `embeddable` | Boolean | Indicates whether the book can be embedded. |
| `publicDomain` | Boolean | Indicates whether the book is in the public domain. |
| `accessViewStatus` | String | Describes the user's access status for the book. |

## Additional Information

- The `volumeId` path parameter identifies the book to retrieve.
- The `volumeInfo` object contains the book's bibliographic details.
- The `saleInfo` object provides information about purchase availability.
- The `accessInfo` object describes the book's reading and access permissions.
- The response may contain additional fields depending on the book and the information available in the Google Books database.
