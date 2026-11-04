# CLAUDE.md

Ticket ordering and admin system for seated events (fairs, workshops). Java 21, Spring Boot 3.5, Spring Data JPA, Spring Security, PostgreSQL 16, plain HTML/CSS/JS without a framework. Admin login via Clerk (JWT). Mail via Spring Mail (Mailpit locally). The README is the full reference: features, data model, design decisions and roadmap.

## Run and test

- Start everything: `docker compose up --build` (app on http://localhost:8081, admin on /admin, Mailpit on http://localhost:8025, Postgres on host port **5433**).
- Only the database (to run the app from IntelliJ): `docker compose up -d db`.
- Reset the database: `docker compose down -v && docker compose up --build`.
- Tests (no database needed), run through the Maven Docker image with a cached repo volume:
  `docker run --rm -v "$PWD":/app -v billetsystem-m2:/root/.m2 -w /app maven:3.9-eclipse-temurin-21 mvn -q test`
- Manual API requests: `http/requests.http`.
- Note: another Postgres on port 5432 on this machine also has an old `billetsystem` database. The project database is the one on **5433**.

## Structure

- `src/main/java/dk/billetsystem/`: `controller`, `service`, `repository`, `model`, `dto`, `security`, `mail`, `ticket`.
- `src/main/resources/static/`: public order page (`index.html`, `css/`, `js/`), admin pages (`admin/`), self-hosted `fonts/`.
- `src/test/java/dk/billetsystem/`: unit tests, same package layout.
- `database/schema.sql`: the full schema, run automatically on an empty database.
- `database/migrations/YYYY-MM-DD-name.sql`: changes for an existing database. Must be safe to run more than once (`IF NOT EXISTS` etc.).

## Rules

- **Schema changes:** update `database/schema.sql` AND add a migration in `database/migrations/`, AND list it in the README. Hibernate only validates (`ddl-auto=validate`), it never creates tables.
- **Money** is stored as integer øre (29500 = 295,00 kr.). Never floating point.
- **Prices are only computed on the server.** The frontend never sends a price.
- **No overbooking:** capacity is checked in `EventService.reserveSeats` with a row lock (`SELECT ... FOR UPDATE`). Any new path that creates or reopens an order must go through it.
- **Security is closed by default:** `SecurityConfig` lists exactly what is public (order page, `GET /api/ticket-types/current`, `POST /api/orders`). Everything under `/api/admin` requires a Clerk token with role `admin`. Do not widen this without saying so.
- **Cache:** `TicketTypeCache` (30 s) must be evicted after commit whenever ticket types, events or orders change.
- **Secrets** live only in `.env` (git-ignored): `DB_PASSWORD`, `CLERK_PUBLISHABLE_KEY`, SMTP settings. Never commit real keys; use made-up keys in tests.
- **Sensitive data:** keep as little as possible (e.g. table-end for health reasons is only a boolean, never the reason).
- **Mails** are sent in the background; a failing mail server must never block an order.
- **Keep the repo generic.** It must read as a ticket system for any seated event: no real customer, event name, hobby or contact details in code, comments, seed/test data, README or commit messages. Use generic examples like "Forårsmessen 2027".

## Conventions

- UI text, README and commit messages in Danish. Code identifiers in English.
- Commit messages: short imperative Danish sentence, e.g. "Tjek kapacitet, når en annulleret bestilling genåbnes".
- Design: simple and calm with a warm palette and self-hosted fonts. No decorative gimmicks (tape, handwriting fonts, rotated elements, sticker shadows). Must work on mobile.
- Update the README ("Hvad der virker nu", roadmap) when a feature is added.
- Do not delete database rows you did not create; back up (`pg_dump`) before any destructive step.
