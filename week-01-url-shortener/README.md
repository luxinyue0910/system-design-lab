# Week 01: URL Shortener

## Problem

Design a service that converts a long URL into a short URL and redirects users from the short URL to the original URL.

## Functional Requirements

- Users can create a short URL from a long URL.
- Users can open the short URL and get redirected.
- The system can optionally support expiration time.

## Non-Functional Requirements

- Low redirect latency.
- High availability for redirects.
- Read-heavy traffic pattern.
- Short codes should be unique.

## API Sketch

```text
POST /shorten
Request: long_url, optional expiration_time
Response: short_url

GET /{short_code}
Response: 301 or 302 redirect to long_url
```

## Data Model

```text
URLMapping
- short_code: string
- long_url: string
- created_at: timestamp
- expiration_time: timestamp | null
```

## High-Level Design

```mermaid
flowchart LR
  Client["Client"] --> API["API Service"]
  API --> DB["URL Mapping Database"]
  API --> Cache["Cache"]
  Client --> Redirect["Redirect Endpoint"]
  Redirect --> Cache
  Redirect --> DB
```

The basic design starts with an API service and a database. For redirect requests, the service checks the cache first. If the mapping is not in cache, it reads from the database and then stores the mapping in cache.

## Bottleneck

The redirect path is the main bottleneck because it is read-heavy and user-facing.

## Tradeoff

Caching improves latency and reduces database load. The tradeoff is stale data, especially if URLs expire or are deleted. A TTL can keep the design simple.

## Monitoring

- Redirect latency.
- Cache hit rate.
- Database read load.
- Error rate.
- Number of expired or missing short codes.

## Simple English Summary

> I would start with a simple API service and a database. The short code maps to the original long URL. Since redirects are read-heavy, I would add a cache to reduce database reads and improve latency. The main tradeoff is stale data, so I would use a TTL and check expiration.
