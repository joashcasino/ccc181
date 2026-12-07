# Week 6 plan: queries and API for KopyaQ

Issue: [#12](https://github.com/joashcasino/ccc181/issues/12) · Branch: `feature/week6-api` · Requirements: [docs/requirements.md](../requirements.md) · API docs: [docs/api.md](../api.md)

## 1a. The questions KopyaQ asks

| Question | Who asks | Requirement | Kind of query |
| --- | --- | --- | --- |
| Who is waiting or at the counter, with their name, service, pages and rush? | Staff (persona: Ate Joy) | FR-04, FR-05, FR-09 | JOIN of three tables (`tickets`, `users`, `services`) |
| What number am I, out of how many, for my service? | Student waiting (persona: Kyla) | FR-02 | Window function (`ROW_NUMBER`, `COUNT(*) OVER`) in a CTE |
| How many joined, were served, were no-shows, or left each day? | Staff | FR-14 | Aggregate with `FILTER`, in a CTE |
| Which services had tickets today, with pages and average wait, including ones with none? | Staff | FR-06, FR-10 | `LEFT JOIN` with `GROUP BY` |
| Who has waited longer than the average wait? | Staff | FR-10 | Scalar subquery |
| **What are the busiest hours for each service?** (Ate Joy's report, from my Week 4 reflection: she wants to know when to ask a helper to watch the counter) | Staff | FR-18 | `GROUP BY` and `HAVING` in a CTE, then `RANK()` in a subquery |
| How many customers left before being served, per service, per day? | Staff | FR-14 | `GROUP BY` with `FILTER` and `HAVING` |
| Who is next for this service, without two staff calling the same student? | Staff | FR-04, NFR-02 | `SELECT ... FOR UPDATE SKIP LOCKED` in a transaction |

## 1b. API endpoints

Every path starts with `/api/v1`, uses a plural noun, and puts the action in the HTTP method.

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| `GET /api/v1/services` | List active services | 200 | | FR-01, FR-08 |
| `GET /api/v1/tickets?status=waiting&service_id=&limit=&offset=` | List tickets, filtered and paged | 200 | 400 | FR-04, FR-05 |
| `POST /api/v1/tickets` | Join the queue with pages and rush | 201 | 400, 409, 422 | FR-01, FR-03 |
| `GET /api/v1/tickets/{id}` | One ticket with its position in line | 200 | 404 | FR-02 |
| `PATCH /api/v1/tickets/{id}` | Change status (call, serve, no-show, leave, back to waiting) | 200 | 404, 409, 422 | FR-04, FR-07 |
| `DELETE /api/v1/tickets/{id}` | Remove a ticket made by mistake | 204 | 404 | FR-11 |
| `POST /api/v1/services/{id}/call-next` | Call the oldest waiting ticket for a service | 200 | 404, 409 | FR-04 |
| `GET /api/v1/paper-sizes` | **KopyaQ's own resource:** list Short, Long and A4 with their stock | 200 | | FR-16 |
| `PATCH /api/v1/paper-sizes/{id}` | **KopyaQ's own resource:** mark a paper size in stock or out of stock | 200 | 404, 422 | FR-16 |

Paper sizes come from the survey feedback in Week 4 ("Can the app show whether each paper size is still in stock?"). In Week 4 my schema said FR-16 would add a `paper_sizes` table "in a later week"; this is that week.
