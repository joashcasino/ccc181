# KopyaQ API

A JSON REST API for the KopyaQ queue. The web pages, the Flutter app (next activity) and Postman all follow the same rules, because the rules live once, on the server, in [`api.py`](../api.py).

- **Base URL (development):** `http://127.0.0.1:5000/api/v1`
- **Format:** every request body and every response is JSON (`Content-Type: application/json`), except `204 No Content`.
- **Times** are ISO 8601 strings in UTC with a time zone, such as `2026-12-06T16:37:03.640653+00:00`. Show them in Philippine time (UTC+8).
- **Keys** are `snake_case`.
- **Login:** none yet. Staff login comes in Week 11 (FR-17).
- **Tests:** [`docs/week6/kopyaq.postman_collection.json`](week6/kopyaq.postman_collection.json). Import it into Postman and run it with the Collection Runner on a freshly seeded database.

## Endpoints

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| [`GET /api/v1/services`](#get-apiv1services) | List active services | 200 | | FR-01, FR-08 |
| [`GET /api/v1/tickets`](#get-apiv1tickets) | List tickets, filtered and paged | 200 | 400 | FR-04, FR-05 |
| [`POST /api/v1/tickets`](#post-apiv1tickets) | Join the queue | 201 | 400, 409, 422 | FR-01, FR-03 |
| [`GET /api/v1/tickets/{id}`](#get-apiv1ticketsid) | One ticket with its position in line | 200 | 404 | FR-02 |
| [`PATCH /api/v1/tickets/{id}`](#patch-apiv1ticketsid) | Change a ticket's status | 200 | 404, 409, 422 | FR-04, FR-07 |
| [`DELETE /api/v1/tickets/{id}`](#delete-apiv1ticketsid) | Delete a ticket made by mistake | 204 | 404 | FR-11 |
| [`POST /api/v1/services/{id}/call-next`](#post-apiv1servicesidcall-next) | Call the oldest waiting ticket for a service | 200 | 404, 409 | FR-04 |
| [`GET /api/v1/paper-sizes`](#get-apiv1paper-sizes) | List paper sizes and their stock | 200 | | FR-16 |
| [`PATCH /api/v1/paper-sizes/{id}`](#patch-apiv1paper-sizesid) | Mark a paper size in stock or out of stock | 200 | 404, 422 | FR-16 |

## Errors

Every error has the same shape, whatever went wrong:

```json
{ "title": "Invalid ticket.", "status": 422, "errors": { "pages": "Required whole number from 1 to 1000." } }
```

- `title`: a short message a person can read.
- `status`: the same number as the HTTP status code.
- `errors`: only for 422, one message per field, keyed by the field name, so an app can show each message next to its input.

| Status | Meaning in KopyaQ |
| --- | --- |
| 400 Bad Request | The request cannot be read: the body is not a JSON object, or a query parameter has an unknown value |
| 404 Not Found | No ticket, service or paper size with that id, or no such path under `/api/v1` |
| 405 Method Not Allowed | The path exists, but not with that method (for example `PUT /api/v1/tickets/2`) |
| 409 Conflict | The request is valid, but it clashes with the current state: a status change that is not allowed, someone already at the counter, no one waiting, or a second active ticket for the same email and service |
| 422 Unprocessable Entity | Valid JSON, but the values are wrong |
| 500 Internal Server Error | A bug on the server. The client gets `{"title": "Something went wrong.", "status": 500}`; the details go only to the server log |

## Objects

### Service

| Field | Type | Notes |
| --- | --- | --- |
| `id` | integer | |
| `name` | string | Such as `Photocopy` |
| `minutes_per_page` | number | Used to estimate the work waiting (FR-06) |

### Ticket

| Field | Type | Notes |
| --- | --- | --- |
| `id` | integer | The ticket number the student sees |
| `name` | string | The name Ate Joy calls out. The student's email is never returned |
| `status` | string | `waiting`, `called`, `served`, `no-show` or `left` |
| `service_id` | integer | |
| `service` | string | The service's name |
| `pages` | integer | 1 to 1000 |
| `is_rush` | boolean | A rush job (FR-03, FR-09) |
| `position` | integer or null | Place in this service's line, starting at 1. `null` when the ticket is not waiting |
| `in_line` | integer or null | How many are waiting for this service. `null` when the ticket is not waiting |
| `created_at` | string | When the student joined |
| `called_at` | string or null | When the ticket was called, or `null` |

### Paper size

| Field | Type | Notes |
| --- | --- | --- |
| `id` | integer | |
| `name` | string | `Short`, `Long` or `A4` |
| `in_stock` | boolean | |

---

### GET /api/v1/services

List the services students can join now (switched-off services are left out), A to Z.

**Parameters:** none.

**200 OK**

```json
[
  { "id": 4, "minutes_per_page": 3.0, "name": "Binding / lamination" },
  { "id": 3, "minutes_per_page": 0.1, "name": "Photocopy" },
  { "id": 1, "minutes_per_page": 0.2, "name": "Print (black and white)" },
  { "id": 2, "minutes_per_page": 0.5, "name": "Print (colored)" }
]
```

This endpoint has no error of its own. A wrong method, such as `DELETE /api/v1/services`, returns **405** in the usual error format.

---

### GET /api/v1/tickets

List tickets with one status, oldest first (`created_at`, then `id`), one page at a time.

**Query parameters**

| Name | Default | Notes |
| --- | --- | --- |
| `status` | `waiting` | One of `waiting`, `called`, `served`, `no-show`, `left` |
| `service_id` | all services | Only tickets for this service |
| `limit` | 20 | From 1 to 100. Larger values are cut to 100 |
| `offset` | 0 | How many tickets to skip, for the next page |

**Request:** `GET /api/v1/tickets?status=waiting&service_id=3&limit=2`

**200 OK**

```json
{
  "items": [
    { "called_at": null, "created_at": "2026-12-06T16:37:03.578563+00:00", "id": 1, "in_line": 3,
      "is_rush": false, "name": "Marco", "pages": 12, "position": 1, "service": "Photocopy",
      "service_id": 3, "status": "waiting" },
    { "called_at": null, "created_at": "2026-12-06T16:37:03.596064+00:00", "id": 2, "in_line": 3,
      "is_rush": true, "name": "Liza", "pages": 40, "position": 2, "service": "Photocopy",
      "service_id": 3, "status": "waiting" }
  ],
  "limit": 2,
  "offset": 0,
  "total": 3
}
```

`total` is the number of matching tickets on all pages, so an app can show "page 1 of 2".

**Request:** `GET /api/v1/tickets?status=nope`

**400 Bad Request**

```json
{ "status": 400, "title": "Unknown status 'nope'." }
```

---

### POST /api/v1/tickets

Join the queue. A returning student (same email) keeps her account and gets a new ticket.

**Body**

| Field | Required | Rules |
| --- | --- | --- |
| `name` | yes | Text, 1 to 80 characters after trimming spaces |
| `email` | yes | Text with an `@`, up to 120 characters. Stored in lowercase |
| `service_id` | yes | The id of an active service |
| `pages` | yes | Whole number from 1 to 1000 |
| `is_rush` | no | `true` or `false`, default `false` |

```json
{ "name": "Kyla", "email": "kyla@g.msuiit.edu.ph", "service_id": 3, "pages": 25, "is_rush": false }
```

**201 Created** · `Location: /api/v1/tickets/3`

```json
{
  "called_at": null, "created_at": "2026-12-06T16:37:03.640653+00:00", "id": 3, "in_line": 3,
  "is_rush": false, "name": "Kyla", "pages": 25, "position": 3, "service": "Photocopy",
  "service_id": 3, "status": "waiting"
}
```

**422 Unprocessable Entity** (body `{"name": "", "email": "kyla-at-msuiit", "service_id": 99, "pages": 0}`)

```json
{
  "errors": {
    "email": "Enter a valid email address.",
    "name": "Required, up to 80 characters.",
    "pages": "Required whole number from 1 to 1000.",
    "service_id": "No such service."
  },
  "status": 422,
  "title": "Invalid ticket."
}
```

**409 Conflict** (the same email already has a waiting or called ticket for this service)

```json
{ "status": 409, "title": "This email already has an active ticket for this service." }
```

**400 Bad Request** (body `name=Kyla`, which is not JSON)

```json
{ "status": 400, "title": "Body must be a JSON object." }
```

---

### GET /api/v1/tickets/{id}

One ticket, with its place in line. My place in the Flutter app polls this.

**Path parameter:** `id`, the ticket number.

**Request:** `GET /api/v1/tickets/3`

**200 OK**

```json
{
  "called_at": null, "created_at": "2026-12-06T16:37:03.640653+00:00", "id": 3, "in_line": 3,
  "is_rush": false, "name": "Kyla", "pages": 25, "position": 3, "service": "Photocopy",
  "service_id": 3, "status": "waiting"
}
```

**Request:** `GET /api/v1/tickets/99999`

**404 Not Found**

```json
{ "status": 404, "title": "Not Found" }
```

---

### PATCH /api/v1/tickets/{id}

Change a ticket's status. Only these changes are allowed:

| From | To |
| --- | --- |
| `waiting` | `called`, `served`, `no-show`, `left` |
| `called` | `served`, `no-show`, `waiting` (put back in line) |

`served`, `no-show` and `left` are final. Changing to `called` follows the same rule as Call next: only one student per service at the counter.

**Path parameter:** `id`, the ticket number.

**Body**

```json
{ "status": "served" }
```

**Request:** `PATCH /api/v1/tickets/1` with `{"status": "served"}`

**200 OK**

```json
{
  "called_at": "2026-12-06T16:37:03.704723+00:00", "created_at": "2026-12-06T16:37:03.578563+00:00",
  "id": 1, "in_line": null, "is_rush": false, "name": "Marco", "pages": 12, "position": null,
  "service": "Photocopy", "service_id": 3, "status": "served"
}
```

**409 Conflict** (`{"status": "waiting"}` for a ticket that is already served)

```json
{ "status": 409, "title": "Cannot go from served to waiting." }
```

**409 Conflict** (`{"status": "called"}` while another student for the same service is at the counter)

```json
{ "status": 409, "title": "Someone for this service is still at the counter." }
```

**422 Unprocessable Entity** (`{"status": "printing"}`)

```json
{
  "errors": { "status": "Must be one of ['called', 'left', 'no-show', 'served', 'waiting']." },
  "status": 422,
  "title": "Invalid change."
}
```

A missing ticket returns **404** in the usual error format.

---

### DELETE /api/v1/tickets/{id}

Delete a ticket made by mistake (FR-11). This cannot be undone. A student who changes her mind should leave instead (`PATCH` with `{"status": "left"}`), so the ticket still counts in the reports.

**Request:** `DELETE /api/v1/tickets/3`

**204 No Content** (empty body)

**Request:** `DELETE /api/v1/tickets/3` again

**404 Not Found**

```json
{ "status": 404, "title": "Not Found" }
```

---

### POST /api/v1/services/{id}/call-next

Call the oldest waiting ticket for one service. Call next is an action, not a field, so it has its own `POST` path. It uses the same locking query as the dashboard button, so two staff pressing it at the same moment never get the same student, and a second student is never called while one is still at the counter (see [concurrency.md](week6/concurrency.md)).

**Path parameter:** `id`, the service id. **Body:** none.

**Request:** `POST /api/v1/services/3/call-next`

**200 OK** (the called ticket)

```json
{
  "called_at": "2026-12-06T16:37:03.704723+00:00", "created_at": "2026-12-06T16:37:03.578563+00:00",
  "id": 1, "in_line": null, "is_rush": false, "name": "Marco", "pages": 12, "position": null,
  "service": "Photocopy", "service_id": 3, "status": "called"
}
```

**409 Conflict** (pressed again before Marco is served)

```json
{ "status": 409, "title": "Someone for this service is still at the counter." }
```

**409 Conflict** (no one is waiting for the service)

```json
{ "status": 409, "title": "No one is waiting for this service." }
```

**Request:** `POST /api/v1/services/999/call-next`

**404 Not Found**

```json
{ "status": 404, "title": "Not Found" }
```

---

### GET /api/v1/paper-sizes

List the paper sizes and whether each is in stock (FR-16), so a student can check before joining.

**Parameters:** none.

**200 OK**

```json
[
  { "id": 1, "in_stock": true, "name": "Short" },
  { "id": 2, "in_stock": true, "name": "Long" },
  { "id": 3, "in_stock": true, "name": "A4" }
]
```

A wrong method, such as `POST /api/v1/paper-sizes`, returns **405** in the usual error format.

---

### PATCH /api/v1/paper-sizes/{id}

Mark a paper size in stock or out of stock (FR-16).

**Path parameter:** `id`, the paper size id.

**Body**

```json
{ "in_stock": false }
```

**Request:** `PATCH /api/v1/paper-sizes/2` with `{"in_stock": false}`

**200 OK**

```json
{ "id": 2, "in_stock": false, "name": "Long" }
```

**422 Unprocessable Entity** (`{"in_stock": "no"}`: a string, not `true` or `false`)

```json
{ "errors": { "in_stock": "Required, true or false." }, "status": 422, "title": "Invalid change." }
```

**Request:** `PATCH /api/v1/paper-sizes/9` with `{"in_stock": true}`

**404 Not Found**

```json
{ "status": 404, "title": "Not Found" }
```
