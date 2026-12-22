# Home Repair Service Hub

Spring Boot 3 / Java 17 REST API that connects homeowners' repair requests to provider quotes and tracks the
accepted job through completion.

**Stack:** Spring Web, Spring Data JPA (PostgreSQL; H2 in tests), Spring Security + JWT, Bean Validation,
springdoc OpenAPI, Docker, GitHub Actions.

## Quick start

```bash
# Option A - everything in Docker (API + PostgreSQL + demo data)
docker compose up --build
# API:     http://localhost:8080
# Swagger: http://localhost:8080/swagger-ui.html      OpenAPI JSON: /v3/api-docs

# Option B - local JVM (needs a PostgreSQL, e.g. `docker compose up db`)
SEED_DEMO_DATA=true mvn spring-boot:run
```

Demo users (created when `SEED_DEMO_DATA=true`, password for all: `Password123!`):

| Role     | Email                        |
|----------|------------------------------|
| CUSTOMER | alice.customer@example.com   |
| CUSTOMER | dave.customer@example.com    |
| PROVIDER | bob.plumber@example.com      |
| PROVIDER | carol.fixit@example.com      |

## Tests

```bash
mvn -B verify          # integration tests run on in-memory H2, no Docker needed
```

`WorkflowIntegrationTest` covers: the full demo flow (post job -> two quotes -> accept one -> start -> complete ->
customer follows status), the **concurrent double-accept** case (exactly one booking, competing quote closed),
address privacy, roles/ownership, one-active-quote rule, withdraw/cancel, validation error shape and photo upload.

## Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | local Postgres | database |
| `JWT_SECRET` | dev value | HMAC key, **>= 32 chars; change in production** |
| `UPLOAD_DIR` | `./uploads` | photo storage |
| `SEED_DEMO_DATA` | `false` | create demo users/requests |

## API overview

All endpoints except `/api/auth/**` need `Authorization: Bearer <token>`.

| Method & path | Who | What |
|---|---|---|
| `POST /api/auth/register`, `/login` | public | returns JWT |
| `POST /api/requests` | customer | post a request |
| `POST /api/requests/{id}/photo` | owner | multipart `file` (JPEG/PNG/WEBP, 5 MB) |
| `GET /api/requests?category=&area=&status=&page=&size=` | provider: OPEN requests; customer: own | discovery / filters |
| `GET /api/requests/{id}` | owner, quoting/booked provider, any provider if open | `exactAddress` only for owner + booked provider |
| `GET /api/requests/{id}/photo` | same as above | image |
| `POST /api/requests/{id}/cancel` | owner | Open -> Cancelled, closes pending quotes |
| `POST /api/requests/{id}/quotes` | provider | submit quote (one active per request) |
| `GET /api/requests/{id}/quotes` | owner | compare quotes (by price) |
| `GET /api/quotes/mine` | provider | my quotes |
| `POST /api/quotes/{id}/withdraw` | quote's provider | withdraw a pending quote |
| `POST /api/quotes/{id}/accept` | request owner | **atomic**: accept + book + close competitors |
| `GET /api/bookings`, `/api/bookings/{id}` | the two parties | booking + status |
| `POST /api/bookings/{id}/start`, `/complete` | booked provider | Scheduled -> In Progress -> Completed |
| `GET /api/notifications`, `POST /api/notifications/{id}/read` | any user | in-app notifications |

Errors always look like
`{"timestamp","status","error","message","path","fieldErrors?"}` with 400 / 401 / 403 / 404 / 409 / 413 / 500.

## How "one booking per request" is enforced (three layers)

1. **Row lock** - `accept` does `SELECT ... FOR UPDATE` on the request. A concurrent accept waits, then sees
   `BOOKED` and gets `409`.
2. **Database constraints** - `UNIQUE(request_id)` and `UNIQUE(quote_id)` on `bookings`; a violation maps to `409`.
3. **Optimistic `@Version`** on request and booking.

Submit / withdraw / cancel take the same request lock, so a quote can never slip in or out while the request is
being booked, and no quotes are accepted after it closes.

## Status rules

Request: `OPEN -> BOOKED | CANCELLED` · Booking: `SCHEDULED -> IN_PROGRESS -> COMPLETED` ·
Quote: `PENDING -> ACCEPTED | CLOSED | WITHDRAWN`. Illegal transitions return `409`.

## Demo script (Postman)

Import `docs/HomeRepairHub.postman_collection.json`, start the app with demo data, and run the collection:
folder **1. Happy path** is the plumbing-job flow; folder **2. Failure cases** proves the conflict, address and
permission rules. (`python3 docs/make_postman.py` regenerates the collection.) The concurrent double-accept
is proven by `concurrentAcceptanceOfTwoQuotes_createsExactlyOneBooking`.
