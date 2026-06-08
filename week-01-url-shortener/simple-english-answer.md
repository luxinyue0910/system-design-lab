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
