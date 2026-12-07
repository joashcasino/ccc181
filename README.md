# KopyaQ

KopyaQ is a queue system for a printing and photocopy shop near MSU-IIT. Students join the line from their phone, see their place and estimated wait, and come back when called, while staff manage the line from a dashboard. The staff pages (/staff and /staff/services) are open to anyone until staff login is added in Week 11 (see #8).

## Requirements

See [docs/requirements.md](docs/requirements.md).

## API

KopyaQ has a JSON REST API under `/api/v1`, documented in [docs/api.md](docs/api.md). The Postman collection that tests it is [docs/week6/kopyaq.postman_collection.json](docs/week6/kopyaq.postman_collection.json).

## How to run

You need Python and Docker Desktop.

```bash
py -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env          # macOS/Linux: cp .env.example .env, then set a password
docker compose up -d            # start PostgreSQL
flask --app app db upgrade      # create the tables
flask --app app seed            # add the shop's services
flask --app app run --debug
```

Then open http://127.0.0.1:5000

On Windows with Smart App Control, use `python -m flask` and `python -m pip` instead of `flask` and `pip`.

## Project structure

```
├── app.py              # web routes and the seed command
├── api.py              # REST API blueprint, /api/v1
├── queries.py          # SQL queries: joins, window function, reports, Call next
├── models.py           # SQLAlchemy models: users, services, tickets, paper sizes
├── migrations/         # database migrations (Alembic)
├── compose.yaml        # PostgreSQL 17 in Docker
├── .env.example        # settings to copy into .env (never commit .env)
├── requirements.txt
├── templates/          # Jinja2 pages
├── static/             # CSS and JavaScript
└── docs/               # requirements, API docs, weekly reports, schema and ERD
```

## Services

Staff can add, rename and switch off services, and mark paper sizes in or out of stock, at /staff/services. Reports are at /staff/reports. The seed command adds:

- Print (black and white)
- Print (colored)
- Photocopy
- Binding / lamination
- Paper sizes: Short, Long and A4, all in stock

Tickets, users and services are stored in PostgreSQL, so they survive a server restart.