# Simple English Answer

> I would first clarify the requirements. The main features are creating a short URL and redirecting users to the original URL.
>
> I would define two APIs: one API to create a short URL, and one API to redirect by short code.
>
> The core data model is simple. We need to store the short code, the long URL, the creation time, and maybe an expiration time.
>
> For the first version, I would use an API service and a database. The redirect endpoint reads the mapping and returns a redirect response.
>
> Since this system is read-heavy, the main bottleneck is redirect latency. I would add a cache in front of the database.
>
> The tradeoff is stale data, especially if URLs can expire or be deleted. I would use a TTL and check expiration.
>
> I would monitor redirect latency, cache hit rate, database load, and error rate.

## Modular Interview Version

> I want to clarify the requirements first. I assume the core features are creating a short URL and redirecting users to the original long URL. I also want to know if we need custom aliases, expiration, analytics, or user accounts.
>
> For create, I would use POST /shorten. The user sends a long URL, and the system returns a short URL. For redirect, I would use GET /{short_code}. The system looks up the original URL and returns a 302 redirect.
>
> For storage, the main mapping is short_code to long_url. Since this is a simple key-value lookup, a key-value store like DynamoDB is a good fit. A SQL database with an index is also fine for a smaller system.
>
> For short code generation, I would use a 7-character base62 string. If the code already exists, I generate a new one and retry. In practice, the database should enforce uniqueness.
>
> Since redirects are read-heavy, I would add Redis or ElastiCache. On a cache hit, I return the redirect quickly. On a cache miss, I read from the database and write the mapping into cache.
>
> If analytics is required, I would publish click events to a queue and process them asynchronously. I would not block the redirect path on analytics writes.
>
> For edge cases, I would return 404 if the short code does not exist, 410 if the link expired, and 409 if a custom alias already exists.
