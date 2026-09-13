# Contract Testing Pact

E2E tests ([[End to End Testing]]) prove the client and API agree *today*, in
one running combination. Consumer-driven contract testing with
[Pact](https://docs.pact.io/) proves they agree on the *shape* of every
interaction, and — crucially — lets the two sides evolve independently
without a Pact Broker, account, or shared environment.

## What lives here

- `tests/pact/` — consumer and provider tests, with separate Vitest configs
  (`vitest.consumer.config.mts`, `vitest.provider.config.mts`).
- `tests/pact/provider.test.ts` — provider states, defined and only ever
  existing inside the test process.
- `pacts/ReactShopClient-HonoShopApi.json` — the generated contract file.

## Concepts

- **No broker required.** `npm run test:pact:consumer` writes the pact file
  directly to `pacts/`; `npm run test:pact:provider` reads that exact file.
  CI passes the generated pact as an artifact between the two jobs — the
  simplest possible version of consumer-driven contracts, useful before
  introducing the operational cost of a shared Pact Broker and
  `can-i-deploy`.
- **Matchers, not literal values, for what should vary.** Consumer
  interactions use type/variant matchers for required fields while leaving
  generated IDs and timestamps flexible — the contract asserts *shape*, not
  today's exact response.
- **A contract change has two possible failure meanings.** When you change a
  contract, update the consumer interaction and the provider state together,
  run both commands, and ask: is this failure an *expectation change* (the
  consumer wants something new) or a *provider regression* (the API silently
  stopped honoring an existing agreement)? Contract tests don't tell you
  which — you have to read the diff.

## Run it

```bash
npm run test:pact:consumer
npm run test:pact:provider
```

## Go further

- `docs/pact-contracts.md`.

Next: [[Database Integration Testing]] — the boundary between the API and
its real persistence layer.
