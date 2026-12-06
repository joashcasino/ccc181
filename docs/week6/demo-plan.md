# KopyaQ demo plan

7 minutes for the initial presentation (web app and API). For December 16, I add 2 to 3 minutes for the Flutter app and fix what I hear on December 2.

| Time | Part | What I will show |
| --- | --- | --- |
| 1 min | **Problem** | The print shop near the MSU-IIT gate at 7:45 AM: students crowd the counter, cut in, and lose their place when they step out. Kyla (student) and Ate Joy (owner-operator). MVP: join with a page count, see my place, get called in order, survive a restart. |
| 2 min | **User flow** | On a phone-width window: Kyla checks paper stock, joins Photocopy with 25 pages, and My place says *You are number 2 of 2 in line*. On the dashboard, Ate Joy presses **Call next** for Photocopy, presses it again to show *still at the counter*, then **Serve**. Kyla's phone changes by itself within 10 seconds. |
| 1 min | **Data** | The ERD (users, services, tickets, and the new paper_sizes), one ticket row in psql, the migration history (`flask --app app db history`), and the **Reports** page: today by service, Ate Joy's busiest hours, last 7 days, and who left. |
| 2 min | **API** | Run the Postman collection in the Collection Runner (27 requests, 60 tests, all passing). Then send one request that must fail: `PATCH /api/v1/tickets/{id}` with `{"status": "waiting"}` on a served ticket, which returns **409** *Cannot go from served to waiting.* |
| 1 min | **Code** | `call_next()` in `queries.py`: the service row lock, the busy check, and `FOR UPDATE SKIP LOCKED`, explained with the 10-thread test from `concurrency.md`. |

## Failure plan

- **Before my turn:** start Docker Desktop, then `docker compose up -d`, `flask --app app db upgrade`, `flask --app app seed`, `flask --app app run --debug`. Open the five tabs I need: join form (phone width), My place, dashboard, Reports, Postman.
- **Seed a demo line** a few minutes before: join 3 or 4 tickets across two services, so the dashboard and the Reports page are not empty.
- **If the network or the app fails:** screenshots of every step are in `docs/week6/screenshots/`, and the Collection Runner result is in `docs/week6/test-output.txt`.
- **If Postman will not sign in:** run the same collection with Thunder Client in VS Code, or show `test-output.txt`.

## Answers to practise aloud

- **Data: Why these tables and keys? What happens on delete?**
  A student, a service and a visit are three different things: name and email are about the person (`users`), minutes per page about the service (`services`), pages and rush about one visit (`tickets`). `paper_sizes` is a fourth thing because stock changes independently of any ticket. Both foreign keys are `ON DELETE RESTRICT`: a service with tickets cannot be deleted, only switched off, so the old tickets stay in the reports. Deleting a ticket is only for mistakes; a student who changes her mind *leaves*, so she still counts in FR-14.

- **Queries: Walk me through this join. Where is your index used?**
  The dashboard joins `tickets` to `users` for the name and to `services` for the service name and minutes per page, in one query instead of one per row (12 queries became 2). The Reports page date ranges use `ix_tickets_created_at`: *Today by service* went from a Parallel Seq Scan at 30.8 ms to a Bitmap Index Scan at 0.34 ms on 200,000 tickets. The waiting line uses the partial index `ix_tickets_waiting`.

- **Concurrency: What if two users do this at the same moment?**
  Two staff on Call next: the service row lock makes them take turns, the second sees someone at the counter, and `SKIP LOCKED` means no one ever gets a locked ticket. Two taps on Join: the partial UNIQUE index `uq_tickets_one_active` rejects the second ticket, and the API answers 409.

- **API design: Why this status code? Why PATCH and not PUT?**
  201 with a `Location` header when a ticket is created; 422 when the JSON is fine but a value is wrong; 409 when the request is valid but clashes with the ticket's current state; 400 when the body is not JSON at all. PATCH because the client changes one field, the status; PUT would mean sending the whole ticket and replacing it.

- **Validation: What stops bad data if someone skips your form?**
  Three layers: `validate_ticket()` in the API (and the same checks in the web route), the allowed status changes in `NEXT`, and the database's own CHECK, NOT NULL, UNIQUE and foreign key constraints. Postman can skip my HTML form, but it cannot skip the server.

- **Process: Show the issue, branch and pull request for this feature.**
  Issue #<issue> *Week 6: queries, reports and REST API*, branch `feature/week6-api`, one commit per checkpoint, pull request #<pr> merged into `main`, tag `week6`.

## Rehearsal

| Date | Time taken | What I changed |
| --- | --- | --- |
| | | |
