# Authentication

## Overview

The Google Books API uses credentials to identify applications and authorize access to data.

The API supports two credential mechanisms:

- **API key:** Identifies an application when accessing public data.
- **OAuth 2.0:** Authorizes an application to access private user data on behalf of an authenticated user.

This project uses API key authentication to access publicly available book information.

## API Key Authentication

An API key identifies the Google Cloud project making an API request. It also helps Google manage API access, quotas, and usage reports.

For requests that access public book data, an application can provide an API key or an OAuth 2.0 access token.

### Obtaining an API Key

Follow these steps to create an API key:

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Select your Google Cloud project.
3. Enable the Google Books API if it is not already enabled.
4. Navigate to **APIs & Services > Credentials**.
5. Select **Create Credentials > API key**.
6. Copy the generated API key.

### Restricting the API Key

For better security, restrict the API key to the APIs and applications that need it.

1. Open **APIs & Services > Credentials** in Google Cloud Console.
2. Select your API key.
3. Under API restrictions, select **Restrict key**.
4. Select **Books API** from the available APIs.
5. Save the changes.

Choose appropriate application restrictions based on where the application runs.

## Passing the API Key in a Request

Pass the API key using the `key` query parameter.

### Request Example

The following example searches for books matching the term `harry potter`:

```http
GET https://www.googleapis.com/books/v1/volumes?q=harry+potter&maxResults=5&key=YOUR_API_KEY
```

Replace `YOUR_API_KEY` with the API key generated in Google Cloud Console.

The API key identifies the application making the request.

## OAuth 2.0 Authorization

API key authentication is sufficient for accessing public book information.

However, applications that access private user data, such as information in a user's personal library, must use OAuth 2.0.

OAuth 2.0 allows an application to obtain authorization from a user before accessing that user's private data.

For more information, see Google's [OAuth 2.0 documentation](https://developers.google.com/identity/protocols/oauth2).

## API Key Security Recommendations

Follow these recommendations when working with API keys:

- Restrict API keys to the APIs that the application uses.
- Apply appropriate application restrictions.
- Do not commit API keys to public GitHub repositories.
- Do not include actual API keys in documentation examples.
- Use placeholders such as `YOUR_API_KEY` in sample requests.
- Regenerate a key if it is exposed or compromised.

## Related Information

- [Google Books API: Using the API](https://developers.google.com/books/docs/v1/using)
- [Google Cloud Console](https://console.cloud.google.com/)
- [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)
