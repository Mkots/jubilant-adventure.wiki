# Getting Started

## What lives here

- `.nvmrc` — pins Node.js `24.20.0`.
- `package.json` — npm workspaces (`apps/*`, `packages/*`) and every script
  used throughout this wiki.
- `README.md` — the short version of this page.

## Install and run

```bash
nvm install
nvm use
npm ci
```

Start the API (in-memory mode, no Docker required):

```bash
npm start
```

Visit `http://localhost:3000/docs` for the generated Swagger UI, or
`http://localhost:3000/health` for a liveness check. The server also exposes
`/sample`, `/sample/hello`, and a JSON `404` for unknown routes — good for a
first "does my client handle an unknown route" exercise.

Run the frontend in development mode alongside it:

```bash
npm run dev:web
```

## Run the default test suite

```bash
npm test              # every workspace's Vitest suite
npm run test:coverage # same, with coverage thresholds enforced
npm run type-check    # TypeScript across all workspaces
npm run lint          # Biome
npm run ci            # the same fast gate CI runs on every pull request
```

None of these commands need Docker, a database, or any secret. That is
deliberate: the fast, everyday feedback loop should never depend on
infrastructure. Everything that does need Docker (PostgreSQL, WireMock,
Toxiproxy, Prometheus/Grafana/Tempo, SonarQube) is opt-in through a Compose
**profile** — see [[Repository Tour]] for the full list.

## Browser tests need one extra step

```bash
npx playwright install chromium
```

This installs the pinned Chromium build used by the E2E suite
([[End to End Testing]]), the visual suite ([[Visual Regression Testing]]),
and Storybook's interaction/accessibility tests
([[Frontend Testing React Redux]]).

## Where to go next

If you are new to the codebase, read [[Repository Tour]] next — it maps every
top-level folder to the stage of this wiki that explains it. If you already
know the layout and just want to start testing, jump to
[[Unit Testing Fundamentals]].
