# Week 6 concurrency: KopyaQ

## 1. The race in Call next

In Week 4, Call next read the oldest waiting ticket, then updated it. If two staff members press Call next at the same moment, both requests can read the same row before either one writes, so both call the same student and the next student is skipped.

## 2. The two-terminal test

### On my own machine (Docker, PostgreSQL 17)

I ran the test by hand in two VS Code terminals, both in `docker compose exec db psql -U kopyaq`. Photocopy is service 3, and tickets 1, 2 and 3 were waiting for it.

**`FOR UPDATE`:** the right terminal locked ticket 1. The left terminal ran the same query and is still waiting at `BEGIN`, with no result, until the right one commits.

![FOR UPDATE: the second terminal waits](screenshots/lock-for-update.png)

**`FOR UPDATE SKIP LOCKED`:** the right terminal locked ticket 1. The left terminal did not wait: it skipped ticket 1 and got ticket 2 at once.

![FOR UPDATE SKIP LOCKED: the second terminal gets the next ticket](screenshots/lock-skip-locked.png)

### Timed run


I opened `psql` twice (`docker compose exec db psql -U kopyaq`). The Photocopy service has id 3, and tickets 2, 3 and 8 were waiting for it. Each terminal ran the same transaction. I started Terminal 2 about one second after Terminal 1, and kept Terminal 1's transaction open for a few seconds before `COMMIT` (`SELECT pg_sleep(4);` stands in for me waiting before typing `COMMIT;`). `\timing` shows how long each statement took. I ran each session with `psql -e`, which echoes every statement above its result.

### With `FOR UPDATE`

Terminal 1:

```
BEGIN;
BEGIN
Time: 0.191 ms
SELECT id FROM tickets WHERE service_id = 3 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
  2
(1 row)

Time: 1.599 ms
SELECT pg_sleep(4);
 pg_sleep
----------

(1 row)

Time: 4004.943 ms (00:04.005)
COMMIT;
COMMIT
Time: 1.153 ms
```

Terminal 2:

```
BEGIN;
BEGIN
Time: 0.142 ms
SELECT id FROM tickets WHERE service_id = 3 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
  2
(1 row)

Time: 3012.404 ms (00:03.012)
SELECT pg_sleep(0);
 pg_sleep
----------

(1 row)

Time: 0.262 ms
COMMIT;
COMMIT
Time: 0.403 ms
```

**What happened:** Terminal 1 locked ticket 2. Terminal 2's `SELECT` did not return at once: it **waited about 3 seconds** (`Time: 3012.404 ms`), until Terminal 1 committed, and then it returned the **same** ticket 2. Nothing had changed the ticket in between, so a lock alone only makes the second staff member wait; she would still get the same student.

### With `FOR UPDATE SKIP LOCKED`

Terminal 1:

```
BEGIN;
BEGIN
Time: 0.140 ms
SELECT id FROM tickets WHERE service_id = 3 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
  2
(1 row)

Time: 1.635 ms
SELECT pg_sleep(4);
 pg_sleep
----------

(1 row)

Time: 4003.923 ms (00:04.004)
COMMIT;
COMMIT
Time: 0.744 ms
```

Terminal 2:

```
BEGIN;
BEGIN
Time: 0.130 ms
SELECT id FROM tickets WHERE service_id = 3 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
  3
(1 row)

Time: 1.585 ms
SELECT pg_sleep(0);
 pg_sleep
----------

(1 row)

Time: 0.168 ms
COMMIT;
COMMIT
Time: 0.684 ms
```

**What happened:** Terminal 2 did **not** wait (`Time: 1.585 ms`). It skipped ticket 2, which Terminal 1 had locked, and returned the **next** ticket, 3. Two staff members get two different students, which is what Call next needs.

## 3. Call next in Flask

[`queries.py`](../../queries.py), `call_next(service_id)`:

1. `lock_service(service_id)` locks the service's row with `FOR NO KEY UPDATE` (`with_for_update(key_share=True)`). See section 4 for why.
2. `counter_busy(service_id)` checks the Week 3 rule: if a student for this service is already called, the answer is "busy" and nothing changes.
3. The oldest waiting ticket is selected with `.order_by(Ticket.created_at, Ticket.id).limit(1).with_for_update(skip_locked=True)`, which sends `FOR UPDATE SKIP LOCKED`.
4. The ticket becomes `called`, `called_at` is set, and `commit()` saves it and releases both locks. On "busy" or "empty", `rollback()` ends the transaction and releases the lock.

The web route `POST /staff/call-next`, the API route `POST /api/v1/services/{id}/call-next`, the staff "call" action, and `PATCH /api/v1/tickets/{id}` with `"status": "called"` all go through the same locks (`call_next` or `call_ticket`), so no client can skip the rule.

The transaction is short: it never waits for a person or a slow outside service while the locks are held.

## 4. The race in my own setting: two students at one counter

KopyaQ has a rule from the Week 3 usability test: **Ate Joy serves one student per service at a time.** Call next refuses to call a second Photocopy student while one is still at the counter, because the shop has one photocopier and one counter.

`SKIP LOCKED` alone does not protect that rule. I tested it in Python with 10 threads, all pressing Call next for Photocopy at the same moment, with three students waiting.

**Only `SKIP LOCKED` (the handout's version, plus my busy check):**

```
SKIP LOCKED only: ['2', '3', '8', 'None', 'None', 'None', 'None', 'None', 'None', 'None']
[(1, 'served'), (2, 'called'), (3, 'called'), (8, 'called')]
```

All three requests read "no one at the counter" before any of them committed, and `SKIP LOCKED` happily gave each one a different ticket. **Three students were called to one photocopier at once.** No student was called twice, but my own rule was broken.

**With the service row locked first (what KopyaQ does now):**

```
10 staff press Call next for Photocopy at once: ['2', 'busy', 'busy', 'busy', 'busy', 'busy', 'busy', 'busy', 'busy', 'busy']
[(1, 'served'), (2, 'called'), (3, 'waiting'), (8, 'waiting')]
```

The service row lock makes Call next for **one service** run one request at a time. The first request calls ticket 2 and commits; the other nine then see that ticket 2 is at the counter and answer "busy". Call next for **different** services does not wait, because each locks only its own service row.

**Why `FOR NO KEY UPDATE` and not `FOR UPDATE` on the service?** Every new ticket checks its foreign key to `services`, which takes a `KEY SHARE` lock on the service row. `FOR UPDATE` conflicts with `KEY SHARE`, so students joining Photocopy would have to wait for Call next. `FOR NO KEY UPDATE` does not conflict with `KEY SHARE`, so joining is never blocked, but two Call next requests for the same service still block each other.

**A second race: the same student joining twice.** If Kyla double-taps "Get a ticket", two requests try to insert a waiting ticket for the same email and service at the same moment. A row lock cannot help, because the row does not exist yet. The **partial UNIQUE index** `uq_tickets_one_active` on `(user_id, service_id) WHERE status IN ('waiting', 'called')` (Week 4) makes the second insert fail, and the app answers with a friendly message on the web page and **409** in the API. The double-tap guard in `static/js/main.js` makes it rare, but the database is what makes it impossible.

| Race | What could go wrong | What prevents it |
| --- | --- | --- |
| Two staff press Call next | Same student called twice, next one skipped | `FOR UPDATE SKIP LOCKED` on the ticket |
| Two staff press Call next for the same service | Two students sent to one photocopier | Service row lock (`FOR NO KEY UPDATE`) plus the busy check |
| A student double-taps Join | Two tickets for one student | Partial UNIQUE index `uq_tickets_one_active` |
