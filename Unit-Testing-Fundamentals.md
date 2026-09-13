# Unit Testing Fundamentals

This is the base of the pyramid: fast, deterministic tests of pure functions,
run with [Vitest](https://vitest.dev/).

## What lives here

- `packages/exercises/src/utils/*.ts` — small standalone algorithms
  (`fizzBuzz`, `isEven`, `min`, `range`, `sum`, `searchLinear`, `triangle`,
  `Vector`, …) with matching tests in `packages/exercises/__tests__`. These
  exist purely to practice writing assertions against known behavior.
- `packages/shop-domain/src` — the real domain rules the shop runs on:
  pricing, stock, order state transitions, and repository interfaces
  (`services.ts`, `repositories.ts`, `errors.ts`, both sync `in-memory.ts` and
  `async-*` variants). This is where unit testing stops being a toy exercise
  and starts protecting real business rules that the API in
  [[API Testing With Hono]] calls directly.
- `vitest.config.mts` (repository root) — global coverage thresholds:
  **80% statements/branches/functions/lines**, V8 provider, `lcov`/`html`
  reporters.

## Concepts

- **Unit tests exercise pure functions in isolation** — no HTTP, no
  filesystem, no Docker. That is why `npm test` runs in seconds and never
  needs a running server.
- **Coverage is a floor, not a target.** The 80% threshold in
  `vitest.config.mts` fails the build if coverage drops, but a covered line
  is not the same as a *checked* line — see [[Mutation Testing]] for the test
  that actually measures assertion strength.
- **Domain logic lives in `packages/shop-domain`, not in the HTTP layer.**
  Order state transitions and stock rules are tested here directly, without
  going through Hono. The [[Test Design Techniques]] and
  [[API Testing With Hono]] pages test the *same* rules again, but through
  request/response boundaries — a useful contrast in what each level catches.

## Run it

```bash
npm test                       # all workspaces
npm run test:coverage          # with the 80% gate enforced
npx vitest run packages/exercises
npx vitest run packages/shop-domain
```

## Break it on purpose

`training/defects/pure-logic/` ships a reversible one-line patch that flips
the parity predicate in `isEven`, so the smallest counterexample an ordinary
integer produces the opposite answer. Apply it only inside a disposable
worktree (see [[Intentional Defects Lab]]) and watch the exact unit assertion
that catches it — a good first exercise in reading a unit test failure instead
of just running the suite.

## Go further

Next: [[Test Design Techniques]] — before writing more unit tests, learn a
systematic way to choose *which* inputs deserve a test case.
