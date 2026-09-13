# Observability

Tests and reports tell you *that* something failed. Observability is what
lets you find out *why*, in a running system, using the same correlation ID
that connects a failing test, a log line, and a distributed trace.

## What lives here

- `apps/api/src/observability/{correlation.ts,logger.ts,metrics.ts,
  redaction.ts,telemetry.ts,bootstrap.ts}` — correlation IDs, structured
  logging, Prometheus metrics, and centralized redaction.
- `observability/{prometheus,grafana,tempo}` — provisioning-as-code: the
  Prometheus scrape config, the Grafana dashboard/datasource definitions, and
  the Tempo config.
- `scripts/observability/{metrics-smoke.mjs,trace-smoke.mjs}` — the smoke
  checks behind `npm run test:observability:*`.
- `docs/observability.md` — the authoritative reference for this page.

## Concepts

- **Every response carries a bounded correlation ID.** In `test` and
  `production` modes, logs are JSON objects with `event`, `timestamp`,
  `level`, `service`, `method`, `route`, `status`, `durationMs`,
  `correlationId`, and any available `traceId`/`spanId`. Development uses the
  same fields through a human-readable formatter — one schema, two
  renderings.
- **Redaction is centralized, not scattered per log call.** Authorization
  headers, cookies, credentials, tokens, payment data, request bodies, and
  high-risk query values are stripped in one place
  (`observability/redaction.ts`), so no individual log statement has to
  remember to do it.
- **The stack is opt-in behind the `observability` Compose profile** — the
  default `npm test`/`npm run ci` path never needs Prometheus, Grafana, or
  Tempo running.
- **The dashboard answers RED questions, not vanity metrics:** request rate,
  5xx ratio, p50/p95/p99 latency, status groups, and route comparisons,
  provisioned as code so it's reproducible rather than clicked together once.
  A sustained 5xx or p95 breach shows up as Prometheus alert state, not a
  single noisy `500`.
- **A trace ties the whole request together.** The trace smoke test returns
  `X-Trace-Id` only when `x-diagnostic-trace` is explicitly requested outside
  production, and the resulting trace spans the API request, checkout,
  database operation, and the payment call from
  [[External Service Mocking And Resilience]] — the same request, seen at
  every hop.

## Run it

```bash
OTEL_MODE=otlp npm run observability:up
npm run test:performance:smoke
npm run test:observability:metrics
npm run test:observability:trace
npm run observability:down          # -v removes the ephemeral local data too
```

- Grafana: `http://localhost:3001`
- Prometheus: `http://localhost:9090`
- Tempo: `http://localhost:3200`

## Failure workflow

Take the correlation ID from an API response or a failed test's artifact, use
it to find the JSON request lifecycle, and — when tracing is enabled — use
the trace ID in Grafana Explore to compare server, database, and payment
timings. Test helpers are written to keep these IDs in failure output instead
of ever logging request payloads.

## Go further

- `docs/observability.md`.

Next: [[Error Tracking]] — the same request/error data, captured for later
triage instead of live dashboards.
