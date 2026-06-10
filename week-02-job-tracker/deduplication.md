# Job Tracker: Deduplication Strategies

Deduplication means detecting when a newly discovered job is actually the same job as an existing record.

The safe approach is layered:

```text
exact match -> rule-based match -> fuzzy match -> semantic match -> manual review
```

## Layer 1: Exact URL or Source ID

Normalize the URL first:

- Remove tracking parameters like `utm_source`.
- Remove unnecessary trailing slashes.
- Prefer canonical apply URL or source-specific job ID when available.

Examples:

```text
normalized_url
ats_job_id
apply_url
```

If these match, it is usually a strong duplicate signal.

## Layer 2: Company, Title, Location

If URLs differ, use normalized fields:

```text
company_normalized
title_normalized
location_normalized
```

Example dedupe key:

```text
amazon|software-development-engineer|seattle
```

This is useful, but not always safe enough for automatic merging.

## Layer 3: Fuzzy String Matching

Use database or search tools for title/name similarity:

- PostgreSQL `pg_trgm`.
- `ILIKE` or full-text search.
- Elasticsearch/OpenSearch fuzzy search.

This is still string-based, not embedding-based.

Example:

```text
Software Development Engineer
Software Engineer
Backend Software Engineer
```

Simple English:

> I would first use deterministic normalization and database-level fuzzy matching, such as trigram similarity in PostgreSQL.

## Layer 4: Embeddings or Vector Search

Embeddings are useful when semantic similarity matters.

Each job can have a vector:

```text
embedding(title + company + location + job description)
```

Storage options:

- Postgres with `pgvector` for small or medium scale.
- Qdrant or Pinecone for vector-first systems.
- OpenSearch for keyword + fuzzy + vector hybrid search.

Do not use embeddings as the first dedupe layer. They can make different but similar jobs look close.

## Layer 5: Manual Review

If confidence is uncertain, do not auto-merge.

Use:

```text
possible_duplicate
manual_review
```

Simple English:

> If confidence is low, I would not auto-merge. I would mark it as a possible duplicate for manual review.

## Match Score vs Dedupe Confidence

Do not confuse these two scores.

`match_score`:

- Compares a job with a candidate profile or resume.
- Used for ranking jobs.

`dedupe_confidence`:

- Compares one job record with another job record.
- Used for duplicate detection.

Simple English:

> Match score is about whether the job fits the candidate. Dedupe confidence is about whether two job records are the same job. They are different scores and should not be mixed.

## Recommended Beginner Answer

> For deduplication, I would start with URL normalization and source-specific job IDs. If the normalized URL already exists, I update last_seen_at instead of creating a duplicate. If URLs are different, I can use company, normalized title, and location as a secondary signal. For uncertain cases, I would use fuzzy matching or semantic similarity, but low-confidence matches should go to manual review.
