# URL Shortener Tradeoffs

## 301 vs 302 Redirect

`301` means permanent redirect. Browsers may cache it, which reduces traffic to the service.

`302` means temporary redirect. It gives the service more control and can support analytics more easily.

For an interview, `302` is a safer default if analytics or expiration matters.

## Random Code vs Hash

Random code:

- Easier to control length.
- Needs collision checks.
- Works well with retries.

Hash of long URL:

- Deterministic.
- Can create issues if the same URL needs multiple short links.
- Still needs collision handling.

## Cache

Cache helps because redirects are read-heavy.

Tradeoff:

- Faster reads.
- Lower database load.
- Possible stale data.

## SQL vs NoSQL

SQL is fine for a small or medium service.

NoSQL can be useful if access is simple and scale is very high:

```text
short_code -> long_url
```
