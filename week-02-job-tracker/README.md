# Week 02: Job Tracker

## Problem

Design a job application tracker that stores jobs, application status, notes, and follow-up dates.

## Functional Requirements

- Add a job record.
- Update application status.
- Search jobs by company, title, location, or status.
- Save notes and follow-up dates.

## Non-Functional Requirements

- Data should be reliable.
- Search should be fast enough for personal or small-team use.
- The system should avoid duplicate records.

## API Sketch

```text
POST /jobs
GET /jobs?company=&status=
PATCH /jobs/{job_id}
POST /jobs/{job_id}/notes
```

## Data Model

```text
Job
- job_id
- company
- title
- location
- url
- status
- created_at
- updated_at

Note
- note_id
- job_id
- body
- created_at
```

## High-Level Design

```mermaid
flowchart LR
  Client["Client"] --> API["API Service"]
  API --> DB["SQL Database"]
  API --> Search["Search Index"]
  API --> Queue["Optional Background Queue"]
```

SQL is a good default because the data is structured and users may need flexible queries. A search index can be added later if keyword search becomes slow.

## Bottleneck

The likely bottleneck is not scale at first. The bigger risk is data correctness: duplicate jobs, inconsistent statuses, and missing history.

## Tradeoff

A simple SQL database is easier to maintain than a more complex distributed design. If the system grows, indexing and background processing can be added.

## Monitoring

- API error rate.
- Search latency.
- Duplicate detection failures.
- Failed background jobs.

## Simple English Summary

> I would use a SQL database because the data is structured and we need flexible queries. The main risk is not huge traffic, but data correctness. I would focus on deduplication, status history, and reliable updates first. If search becomes slow, I would add indexes or a search service later.
