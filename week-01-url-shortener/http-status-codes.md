# HTTP Status Codes for URL Shortener

HTTP status codes tell the client what happened to a request.

## Status Code Groups

```text
1xx = informational
2xx = success
3xx = redirection
4xx = client error
5xx = server error
```

## Codes Used in This Design

### 201 Created

Use when a short URL is created successfully.

```text
POST /shorten
-> 201 Created
```

### 302 Found

Use for redirecting a short URL to the original long URL.

```text
GET /a8X92k
-> 302 Found
Location: https://example.com/original-url
```

For a URL shortener, `302` is often safer than `301` because the service may need to keep control for analytics, expiration, or future updates.

### 400 Bad Request

Use when the request is malformed or the long URL is invalid.

```text
POST /shorten
Request: { "long_url": "not-a-url" }
-> 400 Bad Request
```

### 404 Not Found

Use when the short code does not exist.

```text
GET /wrongCode
-> 404 Not Found
```

### 409 Conflict

Use when a custom alias already exists.

```text
POST /shorten
Request: { "custom_alias": "resume" }
-> 409 Conflict
```

### 410 Gone

Use when the short link existed before but has expired or been removed.

```text
GET /expiredCode
-> 410 Gone
```

### 429 Too Many Requests

Use when a client sends too many requests and is rate limited.

```text
POST /shorten
-> 429 Too Many Requests
```

### 5xx Server Errors

Use when the server or a dependency fails.

Examples:

- `500 Internal Server Error`: unknown server-side error.
- `503 Service Unavailable`: system overloaded or dependency unavailable.
- `504 Gateway Timeout`: downstream service timed out.

## Simple English Summary

> Creating a short URL can return 201 Created. Redirecting should return 302 with the original URL in the Location header. If the short code does not exist, return 404. If it expired, return 410. If a custom alias already exists, return 409.
