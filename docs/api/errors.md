# Errors

## Overview

The Google Books API returns standard HTTP status codes to indicate whether an API request succeeded or failed.

When an error occurs, the response typically contains an error object with information about the failure.

Understanding these errors helps developers identify problems and troubleshoot API requests.

## HTTP Status Codes

The following table describes common HTTP status codes that developers may encounter when working with the Google Books API.

| HTTP Status Code | Status | Description |
|---|---|---|
| `400` | Bad Request | The request contains invalid parameters or an incorrectly formatted value. |
| `401` | Unauthorized | The request does not contain valid authentication credentials when authorization is required. |
| `403` | Forbidden | The request is not permitted. This can occur because of API restrictions, permissions, or quota limits. |
| `404` | Not Found | The requested resource could not be found. |
| `429` | Too Many Requests | The request rate or an applicable quota limit has been exceeded. |
| `500` | Internal Server Error | An unexpected error occurred on the server. |
| `503` | Service Unavailable | The service is temporarily unavailable. |

## Error Response Format

When a request fails, the API returns an error response containing an `error` object.

### Example

The following example illustrates the general structure of a Google API error response.

```json
{
  "error": {
    "code": 400,
    "message": "Invalid request parameter.",
    "errors": [
      {
        "message": "Invalid request parameter.",
        "domain": "global",
        "reason": "invalidParameter"
      }
    ]
  }
}
```

The exact error message and additional fields depend on the error condition.

## Common Errors and Troubleshooting

### 400 Bad Request

**Possible cause:**

- A required parameter is missing.
- A query parameter contains an invalid value.
- The request URL is incorrectly formatted.

**Troubleshooting:**

- Verify the request URL.
- Check the spelling and values of query parameters.
- Ensure required parameters are included.

### 401 Unauthorized

**Possible cause:**

- Authentication credentials are missing or invalid.
- An OAuth access token is expired or invalid when OAuth authorization is required.

**Troubleshooting:**

- Verify that the request uses the appropriate credentials.
- Check the API key or OAuth access token.
- Refresh an expired OAuth access token when necessary.

### 403 Forbidden

**Possible cause:**

- The API is not enabled in the Google Cloud project.
- The API key is restricted in a way that prevents the request.
- The project has reached an applicable quota limit.
- The request does not have the required permissions.

**Troubleshooting:**

- Verify that the Google Books API is enabled.
- Check the API key restrictions in Google Cloud Console.
- Review the project's quota usage.
- Verify that the request has the required authorization.

### 404 Not Found

**Possible cause:**

- The requested volume ID does not exist.
- The resource URL is incorrectly formatted.

**Troubleshooting:**

- Verify the volume ID.
- Check the request URL.
- Use a valid volume ID returned by the Search for Books endpoint.

### 429 Too Many Requests

**Possible cause:**

- The application has exceeded an applicable request-rate limit.
- The project has reached its configured quota limit.

**Troubleshooting:**

- Review API quota usage in Google Cloud Console.
- Reduce the frequency of requests.
- Wait before retrying if a time-based rate limit has been exceeded.
- Implement exponential backoff when retrying requests.

A quota configuration problem can also result in quota-related errors even when request usage is low. Check the configured quota values rather than assuming that the application has sent too many requests.

### 500 Internal Server Error

**Possible cause:**

- An unexpected server-side error occurred.

**Troubleshooting:**

- Retry the request after a short delay.
- If the error persists, check the service status and try again later.

### 503 Service Unavailable

**Possible cause:**

- The API service is temporarily unavailable.
- A temporary backend or connectivity problem occurred.

**Troubleshooting:**

- Wait before retrying the request.
- Use an appropriate retry strategy.
- Avoid sending repeated requests immediately.

## Retry Recommendations

Some errors may be temporary, while others require changes to the request or its configuration.

Consider the following guidelines:

| Error | Recommended Action |
|---|---|
| `400` | Correct the request parameters. Do not retry without changes. |
| `401` | Verify or refresh the credentials. |
| `403` | Check permissions, API restrictions, and quota configuration. |
| `404` | Verify the resource identifier and URL. |
| `429` | Wait and retry with exponential backoff when the limit is time-based. |
| `500` | Retry after a short delay. |
| `503` | Retry after a short delay using an appropriate backoff strategy. |

For retryable errors, exponential backoff increases the delay between successive attempts. Adding random jitter helps prevent multiple clients from retrying simultaneously.

Not every quota error can be resolved by retrying. If a project has exhausted a fixed daily quota, the quota configuration or limit must be addressed.

## Additional Resources

- [Google Books API – Using the API](https://developers.google.com/books/docs/v1/using)
- [Google Cloud – Troubleshoot Quota Errors](https://docs.cloud.google.com/docs/quotas/troubleshoot)
- [Google API Standard Error Messages](https://developers.google.com/webmaster-tools/v1/errors)
