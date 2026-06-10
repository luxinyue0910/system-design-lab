# Job Tracker: Requirements and API Notes

This note focuses on the first part of a system design interview: clarifying requirements and turning them into APIs.

## Functional Requirements

Functional requirements describe what the system should do.

For a job tracker, start from user actions:

- Save a job.
- Search or filter jobs.
- Update application status.
- Add notes.
- Record where a job was discovered.
- Avoid creating duplicate job records.

Simple English:

> I assume users need to save jobs, update application status, add notes, and search applications. I also think deduplication is important, so the same job should not be saved twice.

## Non-Functional Requirements

Non-functional requirements describe system quality and constraints.

Useful keywords:

- Scale.
- Latency.
- Availability.
- Reliability.
- Consistency.
- Durability.
- Security and privacy.
- Data correctness.
- Observability.
- Cost.

For this problem, data correctness matters more than massive scale:

- Avoid duplicate jobs.
- Keep status reliable.
- Preserve source trail.
- Make search fast enough for common filters.

Simple English:

> For this system, I care more about data correctness than very high traffic. We need to avoid duplicate jobs and keep application status reliable.

## API Design Method

Use this chain:

```text
requirements -> resources -> actions -> APIs
```

Resources:

- Job.
- Application status.
- Note.
- Discovery event.

Core APIs:

```text
POST /jobs
Creates a manually saved job.

GET /jobs?company=&status=&location=&date=
Searches and filters jobs.

PATCH /jobs/{job_id}
Updates fields for an existing job.

PATCH /applications/{application_id}/status
Updates application status and can record status history.

POST /jobs/{job_id}/notes
Adds a note.

POST /job-discoveries
Records a discovered job and handles deduplication on the server side.
```

## Why `POST /job-discoveries`

`POST /job-discoveries` is not just "create a job." It is a workflow endpoint.

The client may not know whether the job already exists. It only knows:

```text
company
title
location
url
source
```

The server decides:

- If the job is new, create it.
- If the job already exists, update metadata like `last_seen_at`.

Simple English:

> I use POST /job-discoveries because the client is submitting a discovered job event, not directly updating a known job. The server handles deduplication. If the job exists, it updates last_seen_at. If not, it creates a new job.

## API Detail Level

In an interview, API design does not need a full OpenAPI spec.

Usually enough:

- Endpoint.
- Method.
- Purpose.
- Key request fields.
- Key response fields.
- Important status codes only when relevant.

Spend more detail on APIs that carry the main system risk. For this problem, the important APIs are:

- `POST /job-discoveries` because of deduplication.
- `PATCH /applications/{id}/status` because of status correctness.
