# Repository Tour

The repository is an npm workspace monorepo. This page is a map: what each
folder is, and which wiki page explains it in depth.

## The product

| Path | What it is | Explained in |
| --- | --- | --- |
| `apps/api/src` | Hono + `@hono/zod-openapi` HTTP API: auth, products, cart, orders, health, metrics, test-control endpoints | [[API Testing With Hono]] |
| `apps/api/drizzle` | Drizzle ORM schema and PostgreSQL migrations | [[Database Integration Testing]] |
| `apps/web/src` | React + Redux Toolkit + RTK Query shop UI, organized by feature (`auth`, `cart`, `catalog`, `orders`) | [[Frontend Testing React Redux]] |
| `packages/api-client` | Generated TypeScript client/types from the OpenAPI contract — never hand-edited | [[API Testing With Hono]] |
| `packages/exercises` | Small standalone algorithmic exercises used to teach unit testing and mutation testing | [[Unit Testing Fundamentals]], [[Mutation Testing]] |
| `packages/shop-domain` | Pure domain rules (pricing, stock, order transitions) shared by the API and tests | [[Unit Testing Fundamentals]] |
| `packages/test-data` | Builders and named fixtures for deterministic test data | used throughout |

## The tests

| Path | What it is | Explained in |
| --- | --- | --- |
| `tests/api` | Black-box Vitest suite against a running API | [[API Testing With Hono]] |
| `tests/e2e` | Playwright: fixtures, page objects, critical user journeys | [[End to End Testing]] |
| `tests/visual` | Playwright screenshot assertions against Storybook | [[Visual Regression Testing]] |
| `tests/pact` | Consumer/provider contract tests | [[Contract Testing Pact]] |
| `tests/integration` | Testcontainers-backed PostgreSQL/repository tests | [[Database Integration Testing]] |
| `tests/wiremock` | Contract tests against a fake payment provider | [[External Service Mocking And Resilience]] |
| `tests/payment` | Payment gateway contract tests | [[External Service Mocking And Resilience]] |
| `tests/resilience` | Toxiproxy-driven timeout/retry scenario | [[External Service Mocking And Resilience]] |
| `tests/performance/k6` | k6 load scripts and thresholds | [[Performance Testing]] |
| `tests/security` | Security fixtures (e.g. the Gitleaks canary) | [[Security Testing]] |
| `tests/mutation` | Stryker mutation scope | [[Mutation Testing]] |
| `tests/reporting` | Allure attachment sanitizer tests | [[Test Reporting Allure]] |

## Training material

| Path | What it is | Explained in |
| --- | --- | --- |
| `training/test-design` | Equivalence class, boundary value, decision table, and state transition exercises against real routes | [[Test Design Techniques]] |
| `training/defects` | Catalog of reviewed, reversible intentional defects, one per testing layer | [[Intentional Defects Lab]] |
| `training/mutation-testing.md` | Mutation testing exercise instructions | [[Mutation Testing]] |
| `training/sonarqube/remediation.md` | A finding-to-remediation exercise | [[Code Quality SonarQube]] |
| `reference/AQA_SDET_ROADMAP.md` | The original design rationale for this repository (in Russian) — useful background on *why* each tool was chosen | — |
| `reference/plans/*.md` | The historical build plan, stage by stage (`a01`…`f06`) | — |

## Operations and quality tooling

| Path | What it is | Explained in |
| --- | --- | --- |
| `docs/*.md` | The authoritative technical reference for each lab (observability, security, performance, contracts, SonarQube, reporting, error tracking) | linked from each matching wiki page |
| `docker-compose.yml` | Every optional service, gated behind a Compose **profile** (see below) | throughout |
| `observability/` | Prometheus, Grafana, and Tempo provisioning-as-code | [[Observability]] |
| `security/scanner-policy.json` | Narrow, expiring exceptions for security scanners | [[Security Testing]] |
| `scripts/` | Wrappers that make every lab a one-line `npm run …` command | throughout |
| `.github/workflows/` | CI: fast PR gate plus scheduled/manual heavy jobs | [[CI CD Pipeline]] |

## Docker Compose profiles

Nothing in `docker-compose.yml` runs by default. Each service declares one or
more `profiles`, and you opt in explicitly:

| Profile | Services | Used by |
| --- | --- | --- |
| `db` | PostgreSQL | [[Database Integration Testing]] |
| `testing` | WireMock | [[External Service Mocking And Resilience]] |
| `performance` | PostgreSQL, API (test mode), WireMock | [[Performance Testing]] |
| `resilience` | PostgreSQL, API, WireMock, Toxiproxy | [[External Service Mocking And Resilience]] |
| `observability` | PostgreSQL, API, WireMock, Prometheus, Tempo, Grafana | [[Observability]] |
| `sonarqube` | SonarQube Community Build | [[Code Quality SonarQube]] |

This is why `npm test` and `npm run ci` never need Docker: they only exercise
code that runs against the in-memory profile or pure functions.

## Next

Continue to [[Unit Testing Fundamentals]] to start at the bottom of the
testing pyramid.
