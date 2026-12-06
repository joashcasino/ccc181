# Week 6 queries: KopyaQ

Every query lives in [`queries.py`](../../queries.py), is written with `text()`, and takes its values as named parameters (`:service_id`, `:ticket_id`). None is built with an f-string.

## 1. Staff dashboard: one JOIN of three tables (FR-04, FR-05, FR-09)

```sql
SELECT t.id,
       u.name             AS person,
       s.name             AS service,
       s.minutes_per_page,
       t.pages,
       t.is_rush,
       t.status,
       t.created_at,
       t.created_at < now() - (
           SELECT AVG(called_at - created_at)
           FROM tickets
           WHERE called_at IS NOT NULL
       ) AS waiting_long
FROM tickets t
JOIN users u    ON u.id = t.user_id
JOIN services s ON s.id = t.service_id
WHERE t.status IN ('waiting', 'called')
  AND (CAST(:service_id AS integer) IS NULL OR t.service_id = :service_id)
ORDER BY t.created_at, t.id
```

- `JOIN users` gives the name Ate Joy calls out, `JOIN services` gives the service name and its minutes per page for the "about N min of work" line (FR-06), so the template never loads a related row.
- `CAST(:service_id AS integer) IS NULL OR ...` makes the service filter optional.
- `ORDER BY t.created_at, t.id`: `id` breaks ties, so the order never changes between page loads.
- `waiting_long` is the scalar subquery from Part 4c (section 5 below).

### The N+1 problem, before and after

I turned on `SQLALCHEMY_ECHO=1` and counted the `SELECT` statements for **one** load of `/staff` with the same 6 tickets on the dashboard (each from a different student).

| Version | Rows on the dashboard | `SELECT` statements for one page load |
| --- | --- | --- |
| Week 4 (`db.select(Ticket)`, then `t.user.name` and `t.service.name` in the template) | 6 | **12** (1 for the tickets, 1 for each student's `users` row, 1 for each service, 1 for the service filter buttons) |
| Week 6 (`waiting_list()` join) | 6 | **2** (1 for the queue, 1 for the service filter buttons) |

With 30 students waiting, Week 4 would have needed about 36 queries for one page, and Week 6 still needs 2.

**Row-count check** (the join must not lose or repeat rows):

```
kopyaq=# SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');
 count
-------
     6
```

The dashboard showed 6 rows, so the counts match.

## 2. Position in line: window function (FR-02)

```sql
WITH line AS (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY service_id ORDER BY created_at, id) AS position,
           COUNT(*)     OVER (PARTITION BY service_id)                         AS in_line
    FROM tickets
    WHERE status = 'waiting'
)
SELECT position, in_line FROM line WHERE id = :ticket_id
```

- `PARTITION BY service_id` restarts the numbering for each service, so a photocopy job is not counted in the binding line.
- `ORDER BY created_at, id` is first come, first served; `id` breaks ties between tickets created in the same transaction.
- `COUNT(*) OVER (PARTITION BY service_id)` adds the total in line to every row without grouping.
- The CTE numbers every waiting ticket **first**. If `WHERE id = :ticket_id` were in the same query, only one row would be left before numbering, and it would always be number 1.

**Hand test** (two browser windows): three students joined Photocopy. The third ticket's My place showed *You are number 3 of 3 in line*. I called and served the first ticket from the dashboard, and within 10 seconds the third ticket changed to *You are number 2 of 2 in line*. A served, no-show or left ticket returns `(None, None)` and is not counted.

## 3. Daily summary: GROUP BY, FILTER and a CTE (FR-14)

```sql
WITH daily AS (
    SELECT (created_at AT TIME ZONE 'Asia/Manila')::date AS day,
           COUNT(*)                                     AS joined,
           COUNT(*) FILTER (WHERE status = 'served')    AS served,
           COUNT(*) FILTER (WHERE status = 'no-show')   AS no_show,
           COUNT(*) FILTER (WHERE status = 'left')      AS left_queue
    FROM tickets
    GROUP BY 1
)
SELECT day, joined, served, no_show, left_queue,
       ROUND(100.0 * served / joined, 1) AS served_pct
FROM daily
ORDER BY day DESC
LIMIT 7
```

- `COUNT(*) FILTER (WHERE ...)` gives four numbers in one pass over the rows.
- `AT TIME ZONE 'Asia/Manila'` groups by the Philippine date: a ticket at 7:30 AM Manila time is 11:30 PM UTC the day before.
- `100.0`, not `100`: integer division would turn 2 / 5 into 0.

## 4. Today by service: LEFT JOIN (FR-06, FR-10)

```sql
WITH today AS (
    SELECT date_trunc('day', now() AT TIME ZONE 'Asia/Manila') AT TIME ZONE 'Asia/Manila' AS starts
)
SELECT s.name,
       COUNT(t.id)                      AS tickets,
       COALESCE(SUM(t.pages), 0)        AS pages,
       AVG(t.called_at - t.created_at)  AS avg_wait
FROM services s
CROSS JOIN today
LEFT JOIN tickets t
       ON t.service_id = s.id
      AND t.created_at >= today.starts
      AND t.created_at <  today.starts + INTERVAL '1 day'
GROUP BY s.name
ORDER BY tickets DESC, s.name
```

- `LEFT JOIN` keeps every service, even one with no tickets today, such as colored printing when the ink is out.
- The date test is in `ON`, not `WHERE`. In `WHERE` it would remove the empty services and turn the left join back into an inner join.
- `COUNT(t.id)` counts only real tickets; `COUNT(*)` would count 1 for an empty service.
- "Today" is written as a range from Manila midnight (the `today` CTE) instead of `(t.created_at AT TIME ZONE 'Asia/Manila')::date = ...`. Both give the same rows, but only the range can use the `ix_tickets_created_at` index (see [performance.md](performance.md)).
- I added `SUM(t.pages)` because pages, not tickets, decide how long Ate Joy is busy.

## 5. Waiting longer than average: scalar subquery (FR-10)

Part of the dashboard query in section 1:

```sql
t.created_at < now() - (
    SELECT AVG(called_at - created_at)
    FROM tickets
    WHERE called_at IS NOT NULL
) AS waiting_long
```

The inner query returns one value, the average wait before being called. The outer query compares each ticket with it, and the dashboard shows a red **Waiting long** badge on waiting rows where it is true. Until someone has been called, the average is NULL, the comparison is NULL, and no row is flagged.

## 6. Ate Joy's report: busiest hours per service (FR-18)

In my Week 4 reflection I wrote that Ate Joy wants "the busiest hours of the day for each service, so she knows when to ask a helper to watch the counter."

```sql
WITH hourly AS (
    SELECT s.name AS service,
           EXTRACT(HOUR FROM t.created_at AT TIME ZONE 'Asia/Manila')::int AS hour,
           COUNT(*) AS tickets,
           SUM(t.pages) AS pages
    FROM tickets t
    JOIN services s ON s.id = t.service_id
    WHERE t.created_at >= now() - make_interval(days => :days)
    GROUP BY s.name, hour
    HAVING COUNT(*) >= :min_tickets
)
SELECT service, hour, tickets, pages
FROM (
    SELECT hourly.*,
           RANK() OVER (PARTITION BY service ORDER BY tickets DESC) AS rnk
    FROM hourly
) ranked
WHERE rnk <= 3
ORDER BY service, rnk, hour
```

Called with `days = 30` and `min_tickets = 1`.

- The CTE groups tickets by service and Manila hour (`GROUP BY`), and `HAVING` drops hours with too few tickets to matter.
- The subquery ranks the hours inside each service with `RANK() OVER (PARTITION BY service ORDER BY tickets DESC)`, and the outer query keeps the top 3.
- It also sums the pages, because 3 binding jobs keep her busier than 3 photocopies.

## 7. Who left before being served, per service, per day (FR-14)

```sql
SELECT (t.created_at AT TIME ZONE 'Asia/Manila')::date AS day,
       s.name                                          AS service,
       COUNT(*) FILTER (WHERE t.status = 'left')       AS left_queue,
       COUNT(*)                                        AS joined
FROM tickets t
JOIN services s ON s.id = t.service_id
WHERE t.created_at >= now() - INTERVAL '7 days'
GROUP BY day, s.name
HAVING COUNT(*) FILTER (WHERE t.status = 'left') > 0
ORDER BY day DESC, left_queue DESC, s.name
```

`HAVING` keeps only the day and service pairs where at least one student left, so the table stays short.

## 8. Checking the numbers by hand

On an empty database I joined **five tickets today**: Kyla, Marco and Liza for Photocopy, Ben and Ana for Print (black and white). Then I called and served Kyla, served Ben, and Ana left. Marco and Liza are still waiting.

| Query | Expected (by hand) | Actual (Reports page) | Match? |
| --- | --- | --- | --- |
| Daily summary, today | joined 5, served 2, no-show 0, left 1, 2 / 5 = 40.0% | joined 5, served 2, no-show 0, left 1, 40.0% | Yes |
| Today by service | Photocopy 3, Print (black and white) 2, Binding / lamination 0, Print (colored) 0 | Photocopy 3, Print (black and white) 2, Binding / lamination 0, Print (colored) 0 | Yes |
| Today by service, average wait | Photocopy: only Kyla was called, a few seconds after joining, so 0 min. Print (black and white): no one called, so a dash | Photocopy 0 min, Print (black and white) – | Yes |
| Busiest hours | Photocopy: 3 tickets in the current hour; Print (black and white): 2 tickets in the current hour | Photocopy 3, Print (black and white) 2, both in the current hour | Yes |
| Who left, per service, per day | Print (black and white): left 1 of 2 joined. No Photocopy row, because no one left | Print (black and white), left 1, joined 2 | Yes |
| Position in line | Liza joined after Marco, so Liza is 2 of 2 in the Photocopy line | *You are number 2 of 2 in line* | Yes |
