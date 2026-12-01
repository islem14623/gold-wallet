# Gold Wallet

![CI](https://github.com/islem14623/gold-wallet/actions/workflows/ci.yml/badge.svg)

Backend for a digital gold savings app in Algeria. Customers buy, store and sell
small amounts of physical gold. Every purchase is recorded in an append-only ledger.

This is a learning project. It runs on a practice server (a local VM), not in
production. The goal is to build the full delivery path: code, tests, security scan,
image registry, deploy.

## Features

- Register and login (JWT, bcrypt password hashes)
- Gold price in DZD, cached in Redis (fixed fake price for now)
- Buy and sell with idempotency keys, so a repeated request never creates a second purchase
- Wallet balance calculated from the ledger
- A database trigger blocks any UPDATE or DELETE on ledger rows

## Stack

FastAPI, PostgreSQL 16, Redis 7, Nginx, Alembic, Docker Compose, GitHub Actions,
Trivy, GitHub Container Registry (GHCR).

## Architecture

```
Client -> Nginx -> FastAPI -> PostgreSQL
                          -> Redis (price cache)
```

- Nginx is the only public entry point. The backend, the database and Redis are not exposed.
- A one-time `migrate` job creates and updates the database tables (Alembic).
- Every service has a healthcheck. Compose waits for healthy services before starting the next one.

## Design decisions

| Decision | Why |
|---|---|
| Append-only ledger | The balance is the sum of ledger rows. History can always be checked. |
| Trigger on `ledger_entries` | The database itself refuses UPDATE and DELETE, even if the app has a bug. |
| Unique `idempotency_key` | A repeated or parallel request creates only one row. Tested with 10 parallel buys. |
| `NUMERIC`, not float | No rounding errors with money and grams. |
| A correction is a new row | Mistakes are fixed with an `adjustment` entry, never by editing history. |

## Run locally

1. Create your `.env` from the template and set strong random values:

   ```sh
   cp .env.example .env
   ```

   Variables: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `REDIS_PASSWORD`, `JWT_SECRET`.
   Generate each secret with `openssl rand -hex 32`. Never commit `.env`.

2. Create the tables, then start the stack:

   ```sh
   docker compose run --rm migrate
   docker compose up -d --wait db redis backend nginx
   ```

3. Check it:

   ```sh
   curl -i http://127.0.0.1:8080/health
   ```

   Interactive API docs: http://127.0.0.1:8080/docs

   On the host, Nginx listens on port 8080 and PostgreSQL on port 5433.

## Database migrations

The backend uses SQLAlchemy 2.0 models and Alembic migrations. To run them outside
Docker, set `DATABASE_URL` and run:

```sh
cd backend
pip install -r requirements.txt
alembic upgrade head
```

Inside Compose, the `migrate` service does this with the internal URL
(`postgresql+psycopg://<user>:<password>@db:5432/<database>`). Running it twice is
safe: if the database is up to date, nothing happens.

## API

| Endpoint | Auth | Description |
|---|---|---|
| `GET /health` | no | Checks the database and Redis. Returns 503 if one is down. |
| `POST /auth/register` | no | Creates a customer account. |
| `POST /auth/login` | no | Returns a JWT. |
| `GET /price` | no | Fixed fake DZD quote, cached in Redis for 60 seconds. |
| `POST /buy` | JWT | Adds gold. Needs positive `grams` and an `idempotency_key`. |
| `POST /sell` | JWT | Removes gold. Rejected if the balance is too low. |
| `GET /wallet` | JWT | Balance in grams, calculated from the ledger. |

## Tests

Unit tests (SQLite and a fake Redis):

```sh
cd backend
pip install -r requirements-dev.txt
pytest
```

API checks against a running stack (register, buy, repeated buy, over-sell, bad input, auth):

```sh
./test-api.sh                                   # local stack
BASE=http://<server-address> ./test-api.sh      # any other host
```

The script exits with code 1 if any check fails, so CI can use it.

## CI/CD

On every push to `main`, and on every pull request, GitHub Actions runs:

1. **test**: pytest.
2. **build**: builds the Docker image and scans it with Trivy. The job fails on any HIGH or CRITICAL finding that has a fix.
3. **integration**: starts the real stack (Postgres, Redis, Nginx) with random secrets and runs `test-api.sh`.
4. **publish** (only on `main`): pushes the image to a private GHCR repository. The image tag is the commit id.

A vulnerable dependency stops the pipeline at the scan, before anything is published.

## Deploy

The server only runs images that CI already tested and scanned. It never builds code.
It uses `docker-compose.prod.yml`, which pulls the image by commit id:

```sh
./deploy.sh <commit-sha>
```

The script copies the Compose file over SSH, pulls the image, runs the migration, and
starts the services. To roll back, deploy an older commit id. Only the backend is
replaced; the database and Redis keep running.

The server has its own `.env` with its own random secrets. It is never copied from a laptop.

## Security notes

- Secrets live in `.env` (ignored by Git). `.env.example` has fake values only.
- The backend container runs as a non-root user.
- Only Nginx is published. In production the database and Redis have no published ports.
- The image is private. The server pulls it with a read-only token.
- Test tools (pytest) are kept out of the production image (`requirements-dev.txt`).

## Status

Working: API, database, CI, vulnerability scan, image registry, deploy to a practice server.

Not done yet:

- Real gold price from an external API (the price is fixed for now)
- Payment provider, admin dashboard and mobile app
- HTTPS and a domain name
- Ansible and Terraform
- Monitoring and alerts (Prometheus, Grafana, Loki)
- Automated backups with a tested restore
- Kubernetes

The requirements are in the SRS (software requirements specification) of the project.
