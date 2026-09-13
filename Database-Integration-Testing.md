# Database Integration Testing

Everything so far either ran in memory or against an in-memory API profile.
This page is the first boundary that talks to a real dependency: PostgreSQL.

## What lives here

- `apps/api/drizzle` — [Drizzle ORM](https://orm.drizzle.team/) schema and
  migrations.
- `apps/api/src/db/{client.ts,repositories.ts,schema.ts}` — the repository
  layer the API calls; `packages/shop-domain` defines the interface, this is
  one real implementation of it.
- `tests/integration/` — [Testcontainers](https://node.testcontainers.org/)-backed
  tests (`api-postgres.test.ts`, `repositories.test.ts`).
- `docs/integration-boundaries.md` — the authoritative reference for this
  page and the next one.

## Concepts

- **Not every test needs a database.** Pure domain logic
  ([[Unit Testing Fundamentals]]) stays in fast unit tests. This layer exists
  specifically to prove SQL, migrations, and the repository implementation
  are correct — a much narrower and slower-running responsibility.
- **Testcontainers gives every run a disposable, real PostgreSQL**, not a
  shared long-lived instance that tests could pollute or race against.
- **The suite fails loudly and specifically when Docker/Podman is
  unavailable** — a prerequisite error with a diagnostic artifact in CI —
  rather than silently skipping, so a missing daemon is never confused with a
  real migration or repository bug.

## Run it

```bash
npm run db:up
DATABASE_URL=postgresql://jubilant:local-only@127.0.0.1:5432/jubilant_adventure \
  npm run db:migrate --workspace @jubilant-adventure/api
DATABASE_URL=postgresql://jubilant:local-only@127.0.0.1:5432/jubilant_adventure \
  npm run db:test:schema --workspace @jubilant-adventure/api

npm run test:integration:db          # full integration suite (Testcontainers)
npm run test:api:postgres            # api-postgres.test.ts only
npm run test:repositories            # repositories.test.ts only

npm run db:reset                     # drops only the named local volume
```

`DATABASE_URL` is required by runtime migration/adapter code and is never
committed to the repository.

## Go further

- `docs/integration-boundaries.md`.

Next: [[External Service Mocking And Resilience]] — the second kind of
boundary the API crosses: a *third-party* service, plus what happens when
that network link fails.
