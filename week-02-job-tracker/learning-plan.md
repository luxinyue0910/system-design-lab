# Week 02 Learning Plan: Job Tracker

The second practice problem is a job application tracker. This problem is useful because it feels simple, but it teaches several important system design ideas:

- Structured data modeling.
- SQL vs NoSQL tradeoffs.
- Deduplication.
- Status history.
- Search and indexing.
- Background jobs and notifications.
- Data correctness over raw scale.

## Why This Problem

Unlike URL shortener, the main access pattern is not just key-value lookup. Users may search by company, title, status, location, date, and notes. This makes SQL a strong default.

The main challenge is not massive traffic. The main challenge is reliable data:

- Avoid duplicate job records.
- Keep status changes consistent.
- Track application history.
- Support follow-up reminders.

## Learning Goals

By the end of this problem, be able to explain:

- Why SQL is a good default for structured application data.
- How to model `Job`, `Application`, `Note`, and `StatusHistory`.
- Why deduplication matters.
- How indexes improve search.
- When to add a background queue for reminders or scraping.
- How to monitor data quality and job processing failures.

## Interview Flow

1. Clarify requirements.
2. Define APIs.
3. Design the data model.
4. Explain why SQL is a good fit.
5. Add deduplication and status history.
6. Add search/indexing.
7. Add optional background jobs.
8. Discuss monitoring and edge cases.

## First Question To Practice

> Design a job application tracker. How would you clarify the requirements?

Start with:

> I want to clarify the requirements first. I assume users need to save jobs, update application status, add notes, and search their applications. I also want to know if this is for one user, a small team, or a larger platform.
