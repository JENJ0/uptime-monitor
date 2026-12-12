# Uptime Monitor

[![CI](https://github.com/JENJ0/uptime-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JENJ0/uptime-monitor/actions/workflows/ci.yml)

An HTTP uptime monitor for developers and small teams. You register a URL with the status code you expect; the backend checks it on a schedule, even with no browser open, and keeps the history of every check: when it ran, how long it took, the status code and, if it failed, why.

> Learning project, work in progress. I build it with Claude Code as mentor and reviewer; some new files, such as the CI workflow and this README, were drafted by the assistant and reviewed by me.

## What it does today

- **Monitors**: create and list monitors with a name, an `http`/`https` URL, a check interval (at least 30 s), a timeout (100 to 10,000 ms) and the expected status code. Invalid input gets a `400` in [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457) format, with one message per field.
- **Scheduled checks**: every 5 seconds a scheduler picks the monitors that are due and runs their checks on a bounded pool (5 threads, queue of 100). The same monitor is never checked twice at the same time.
- **Manual checks**: run a check now through the API.
- **Results**: each check stores its start time, duration and HTTP status. A failed check stores one error type: `UNEXPECTED_STATUS`, `TIMEOUT`, `CONNECTION_REFUSED`, `UNKNOWN_HOST` or `NETWORK_ERROR`.
- **History**: paginated history per monitor, newest first.

Not built yet: incidents (opened after consecutive failures, closed after consecutive successes), webhook notifications and a read-only web page. See [Roadmap](#roadmap).

## Tech stack

Java 25, Spring Boot 4.2 (Web MVC, Data JPA, Validation), PostgreSQL 17, Flyway, Maven Wrapper. Tests: JUnit, MockMvc, Mockito and Testcontainers. CI: GitHub Actions, with Dependabot for dependency updates.

```text
backend/       Spring Boot application: packages monitor/ and check/
compose.yaml   PostgreSQL for local development
.github/       CI workflow and Dependabot configuration
```

## Run it locally

You need JDK 25 and Docker with Docker Compose.

```bash
git clone https://github.com/JENJ0/uptime-monitor.git
cd uptime-monitor
cp .env.example .env          # then choose a password for DB_PASSWORD in .env
docker compose up -d          # PostgreSQL 17, reachable only on 127.0.0.1:5432
cd backend
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

Start the application from `backend/`: it reads the database password from `../.env`. Flyway creates the schema on first start. The API listens on `http://localhost:8080`.

## API examples

Create a monitor (here the application checks its own `/api/hello` endpoint):

```bash
curl -X POST http://localhost:8080/api/monitors \
  -H "Content-Type: application/json" \
  -d '{"name":"Local API","url":"http://localhost:8080/api/hello","intervalSeconds":30,"timeoutMs":2000,"expectedStatus":200}'
```

```json
{"id":1,"name":"Local API","url":"http://localhost:8080/api/hello","intervalSeconds":30,"timeoutMs":2000,"expectedStatus":200,"createdAt":"2026-12-12T18:50:11.674970700Z"}
```

Run a check now, then read the history (`page` starts at 0; `size` defaults to 20, at most 100):

```bash
curl -X POST http://localhost:8080/api/monitors/1/checks
curl "http://localhost:8080/api/monitors/1/checks?page=0&size=5"
```

```json
{"items":[{"id":1,"monitorId":1,"checkedAt":"2026-12-12T18:50:12.006554Z","durationMs":15,"httpStatus":200,"successful":true,"errorType":null}],"page":0,"size":5,"totalChecks":1,"totalPages":1}
```

Invalid input:

```bash
curl -X POST http://localhost:8080/api/monitors \
  -H "Content-Type: application/json" \
  -d '{"name":"","url":"ftp://example.com","intervalSeconds":5,"timeoutMs":2000,"expectedStatus":200}'
```

```json
{"detail":"Some fields are not valid","status":400,"title":"Bad Request","errors":{"name":"must not be blank","url":"must match \"https?://.+\"","intervalSeconds":"must be greater than or equal to 30"}}
```

| Method and path | Purpose |
|---|---|
| `POST /api/monitors` | Create a monitor (`201`) |
| `GET /api/monitors` | List all monitors |
| `POST /api/monitors/{id}/checks` | Run and store a check now (`201`; `404` if the monitor does not exist) |
| `GET /api/monitors/{id}/checks?page=&size=` | Paginated check history (`404` if the monitor does not exist) |
| `GET /api/hello` | Fixed message, handy as a check target |

Validation messages are localized: on a server with a non-English locale they may not be in English.

## Tests

```bash
cd backend
./mvnw verify
```

Docker must be running: the integration tests start their own throwaway PostgreSQL container with Testcontainers, so they never touch your development database. The same command runs in CI on every push to `main` and on every pull request.

## Known limitations

- **Only check URLs you control.** Target URLs are not restricted yet, so the service could be pointed at internal addresses (SSRF). Redirects are followed.
- **Percent-encoded URLs are encoded twice**: `/a%20b` is requested as `/a%2520b`. Fix in progress.
- **The timeout is not a limit on the whole check**: it bounds each wait for data, so a server that sends its response a byte at a time can keep a check running well past `timeoutMs`. Fix in progress.
- A URL that passes validation but cannot be parsed (for example one containing `{...}`) makes a manual check return `500` instead of storing a failed check.
- Malformed JSON, wrong field types and unexpected server errors use Spring Boot's default error body, not Problem Details.
- No authentication or users. One application instance only: the guard against overlapping checks lives in memory.

## Roadmap

1. Reliable checks: no double encoding, invalid URLs recorded as failed checks, a real total time limit per check.
2. Incidents: open after 3 consecutive failures, close after 2 consecutive successes.
3. Webhook notifications with retries and a visible delivery status.
4. Protection against SSRF for target URLs.
5. A read-only web page with status, response times and incidents.
