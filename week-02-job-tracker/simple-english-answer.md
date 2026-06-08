# Simple English Answer

> I would design this as a simple CRUD system first. The user can add jobs, update status, add notes, and search by company or status.
>
> I would use a SQL database because the data is structured. We have jobs, notes, status, and timestamps.
>
> The main challenge is data correctness. We need to avoid duplicate job records and keep status changes reliable.
>
> For search, I would start with database indexes. If the data grows and keyword search becomes slow, I would add a search index later.
>
> I would monitor API errors, search latency, and duplicate detection failures.
