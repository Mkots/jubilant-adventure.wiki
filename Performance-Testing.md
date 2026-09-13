# Performance Testing

Load testing here uses real infrastructure on purpose: the pinned
`grafana/k6:0.55.2` image against the real Hono API and a real PostgreSQL
database, in a disposable loopback environment.

## What lives here

- `tests/performance/k6` — k6 scripts and thresholds.
- `scripts/performance/run-k6.mjs` — the wrapper behind
  `npm run test:performance:{smoke,average}`.
- `docs/performance-testing.md` — the authoritative reference, including the
  exact baseline table.

## Baseline

| Item | Reference value |
| --- | --- |
| API | Node 24.20.0, `docker/api-test.Dockerfile` |
| Database | PostgreSQL 16.4 Alpine |
| Load runner | `grafana/k6:0.55.2` |
| Smoke gate | HTTP errors `< 2%`, business p95 `< 800 ms` |
| Average gate | HTTP errors `< 5%`, business p95 `< 1000 ms` |
| State | `v1` baseline fixture, reset before and after each run |

These thresholds are an initial local reference, not a capacity claim — when
comparing a later run, record machine class, Docker version, profile, run ID,
and the JSON summary. A threshold failure is a real regression signal to
triage, never silently accepted.

## Concepts

- **Smoke vs. average load answer different questions.** Smoke covers
  catalog, login, cart, checkout, and an idempotent replay — "does the script
  and the happy path work at all?" Average load separates catalog browsing
  from a *bounded* checkout flow specifically so the finite seeded stock
  doesn't turn a load test into an accidental stock-exhaustion test.
- **Isolation under concurrency is deliberate.** The run namespace feeds into
  idempotency and correlation keys with VU/iteration suffixes, so two
  disposable runs at once cannot replay each other's business requests. Setup
  and teardown are serialized by the API's control queue, and no reset is
  issued during active load.
- **The target is guarded, not just documented.** `BASE_URL` must resolve to
  `127.0.0.1`/`localhost`/`::1`; an approved disposable host needs
  `K6_ALLOWED_HOSTS`, and the escape hatch `K6_ALLOW_UNSAFE_TARGET=1` is
  intentionally loud in the command line — a load generator should never be
  one careless environment variable away from hitting a production URL.
- **This is a scheduled/manual job, not a PR gate** — it needs Docker and a
  disposable database, and takes materially longer than the fast pull-request
  suite (see [[CI CD Pipeline]]).

## Run it

```bash
npm run env:test:up
npm run test:performance:smoke
npm run test:performance:average
npm run env:test:down
```

Each profile writes one JSON and one JUnit summary under
`artifacts/performance/`, distinguishing setup failure, functional check
failure, threshold failure, and pass.

## Break it on purpose

`training/defects/performance-n-plus-one/` replaces the single product-list
read with one lookup per returned item. Apply it only in an isolated
worktree, start the performance environment, and run
`npm run test:performance:smoke` — the average catalog profile's JSON
summary and request-duration trend are the first diagnostic artifacts, a
direct before/after comparison of the same load test.

## Go further

- `docs/performance-testing.md`.

Next: [[Security Testing]] — DAST, secrets, and supply-chain scanning against
the same disposable application.
