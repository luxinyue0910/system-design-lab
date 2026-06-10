# URL Shortener Interview Flow

This note summarizes a modular interview flow for designing a URL shortener. The goal is not to memorize one long answer. The goal is to move through small sections and adapt when the interviewer asks follow-up questions.

## 1. Clarify Requirements

Start with the core features:

- Create a short URL from a long URL.
- Redirect users from the short URL to the original long URL.

Ask about optional features:

- Custom aliases.
- Expiration time.
- Click analytics.
- User accounts.

Ask about scale:

- How many new URLs are created per day?
- How many redirect requests per second?
- Is redirect latency very important?

Simple English:

> I want to clarify the requirements first. I assume the core features are creating a short URL and redirecting users to the original long URL. I also want to know if we need custom aliases, expiration, analytics, or user accounts.

## 2. API Design

```text
POST /shorten
Request: long_url, optional custom_alias, optional expiration_time
Response: short_url

GET /{short_code}
Response: 302 redirect to original long_url
```

Simple English:

> For create, I would use POST /shorten. The user sends a long URL, and the system returns a short URL. For redirect, I would use GET /{short_code}. The system looks up the original URL and returns a 302 redirect.

## 3. Data Model

```text
URLMapping
- short_code
- long_url
- created_at
- expiration_time
```

The `short_code` should be unique because it is the lookup key.

For analytics, store click events separately:

```text
ClickEvent
- short_code
- timestamp
- user_agent
- ip_hash
- country
```

Do not put every click's location and device into the main URL mapping record.

## 4. Short Code Generation

Two common options:

- Random base62 string plus collision handling.
- Unique numeric ID converted to base62.

For a beginner-friendly design, random base62 is enough:

```text
generate short_code
try insert into database
if duplicate key error:
  generate a new code and retry
```

Simple English:

> I would generate a 7-character base62 short code. The short code must be unique. If the insert fails because the code already exists, I generate a new code and retry.

## 5. Storage Choice

This system is mostly a key-value lookup:

```text
short_code -> long_url
```

A SQL database with a primary key or index works for a small or medium system. A key-value store like DynamoDB is also a strong fit at large scale because the access pattern is simple.

Simple English:

> SQL is fine as a starting point, but NoSQL is very reasonable here because the main query is just short_code to long_url.

## 6. Redirect Scaling

Redirect traffic is usually much higher than create traffic.

```text
Client
-> Load Balancer
-> Stateless API Service
-> Cache
-> Database / Key-Value Store
```

Cache behavior:

- Cache hit: return redirect quickly.
- Cache miss: read from database, write to cache, return redirect.

Simple English:

> Since redirects are read-heavy, I would add Redis or ElastiCache. On redirect, I check the cache first. If it is a cache hit, I return the 302 redirect quickly. If it is a cache miss, I read from the database and write the mapping into cache.

## 7. Analytics

Click tracking should not slow down redirects.

```text
GET /{short_code}
-> lookup long_url
-> publish click event to queue
-> return 302 redirect

Queue
-> analytics workers
-> analytics database
```

Simple English:

> I would not write analytics synchronously in the redirect path. I would publish a click event to a queue and return the 302 redirect quickly. Background workers can process events later.

## 8. Edge Cases

- Invalid long URL: `400 Bad Request`.
- Short code not found: `404 Not Found`.
- Expired link: `410 Gone`.
- Custom alias already exists: `409 Conflict`.
- Too many requests: `429 Too Many Requests`.
- Cache failure: fall back to database.
- Analytics queue backlog: redirect should still work.

## 9. Monitoring

Monitor:

- Redirect QPS.
- Create QPS.
- p95 / p99 redirect latency.
- Error rate.
- Cache hit rate.
- Database latency.
- Queue backlog for analytics.

Simple English:

> Redirect latency is the most important user-facing metric. I would also monitor QPS, error rate, cache hit rate, database latency, and analytics queue backlog.
