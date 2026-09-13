# jubilant-adventure: a living QA/SDET training lab

`jubilant-adventure` is not a demo with one button — it is a small, real
product (a React shop backed by a Hono API and PostgreSQL) wired end to end
with almost every testing discipline a QA engineer or SDET will meet on the
job: unit, component, contract, API, E2E, visual, performance, security,
mutation, resilience, and observability. Nothing here is decorative. Every
tool is connected to the same product, the same CI pipeline, and — where it
makes sense — the same catalog of **intentional, reversible defects** so you
can watch a real regression get caught by a real layer of testing.

This wiki is the guided tour. The code and the `docs/` folder in the
repository are the reference; this wiki is the **learning path** through
them, ordered from simple to complex.

## How to use this wiki

Each page follows the same shape:

- **What lives here** — the exact files/folders/commands, so you can jump
  straight into the code.
- **Concepts** — the testing idea the stage teaches, explained against this
  codebase rather than in the abstract.
- **Run it** — copy-pasteable commands that work locally.
- **Break it on purpose** — where the repository ships a reviewed, reversible
  defect (see [[Intentional Defects Lab]]) that this layer is designed to
  catch.
- **Go further** — links to the in-repo `docs/*.md` reference and the next
  wiki page.

You do not have to read every page before touching code. Read one page, run
its commands against the real repository, then move on.

## Prerequisites

- Node.js `24.20.0` (see `.nvmrc`) and npm 11+.
- Docker or Podman for any lab that needs PostgreSQL, WireMock, Toxiproxy,
  Prometheus/Grafana/Tempo, or SonarQube — the default `npm test`/`npm run ci`
  path never requires them.
- `npm ci` once, then `npx playwright install chromium` if you plan to touch
  E2E, visual, or Storybook interaction tests.

## The learning path

### Stage 0 — Orientation

1. [[Getting Started]] — clone, install, run the app and the default test
   suite.
2. [[Repository Tour]] — what every top-level folder is for, before you get
   lost in it.

### Stage 1 — Testing fundamentals

3. [[Unit Testing Fundamentals]] — Vitest, pure functions, coverage
   thresholds.
4. [[Test Design Techniques]] — equivalence classes, boundary values,
   decision tables, state transitions, applied to the shop's real routes.

### Stage 2 — The product itself

5. [[API Testing With Hono]] — the Hono + Zod OpenAPI backend, black-box
   Vitest suites, and Schemathesis property-based fuzzing of the generated
   contract.
6. [[Frontend Testing React Redux]] — Redux Toolkit, RTK Query, Storybook,
   `renderWithProviders`, and the MSW-vs-Mirage mocking lab.
7. [[Visual Regression Testing]] — deterministic Playwright screenshots
   against Storybook.
8. [[End to End Testing]] — Playwright driving the real app and the real API
   together through the shop's critical journeys.

### Stage 3 — Boundaries and contracts

9. [[Contract Testing Pact]] — consumer-driven contracts between the React
   client and the Hono API, no broker required.
10. [[Database Integration Testing]] — PostgreSQL, Drizzle migrations, and
    Testcontainers.
11. [[External Service Mocking And Resilience]] — WireMock as a fake payment
    provider, and Toxiproxy for controlled network failure.

### Stage 4 — Non-functional testing

12. [[Performance Testing]] — k6 smoke/average load against the real API and
    database.
13. [[Security Testing]] — OWASP ZAP DAST, Gitleaks, Trivy, SBOMs, and how
    they divide the work with CodeQL and `npm audit`.

### Stage 5 — Testing the tests

14. [[Mutation Testing]] — why 80% line coverage does not mean your
    assertions actually check anything, and how StrykerJS proves it.
15. [[Test Reporting Allure]] — sanitized Allure reports, PR summaries, and
    GitHub Pages history.

### Stage 6 — Running it in production-shaped conditions

16. [[Observability]] — correlation IDs, structured logs, OpenTelemetry
    traces, Prometheus, and Grafana.
17. [[Error Tracking]] — optional Sentry/GlitchTip-compatible error capture
    with scrubbing and source maps.
18. [[Code Quality SonarQube]] — quality gates, coverage import, and how
    Sonar's job differs from Biome, TypeScript, and CodeQL.

### Stage 7 — Tying it together

19. [[CI CD Pipeline]] — how GitHub Actions splits fast PR gates from
    scheduled heavy jobs, and what artifact each job leaves behind.
20. [[Intentional Defects Lab]] — the catalog of reviewed, reversible
    patches, one per testing layer, and how to use them safely.

## License and scope

The repository is distributed under the MIT License. This wiki documents the
repository as it exists on the `main` branch; when in doubt, the code and
`docs/*.md` are the source of truth and this wiki should be corrected to match
them, not the other way around.
