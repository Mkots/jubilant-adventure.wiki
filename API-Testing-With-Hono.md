# API Testing With Hono

The backend is a [Hono](https://hono.dev/) app using
`@hono/zod-openapi`. Every request/response shape is a Zod schema; the
OpenAPI 3.1 document at `/openapi.json` and the Swagger UI at `/docs` are
*generated* from those schemas and the registered routes — there is no
hand-written `openapi.yaml` anywhere in the repository to drift out of sync.

## What lives here

- `apps/api/src/app.ts` — route definitions via `createRoute` +
  `app.openapi(...)`, plus the generated `/openapi.json` and `/docs`.
- `apps/api/src/index.ts` / `server.ts` — the Node.js entrypoint
  (`@hono/node-server`); business logic never imports it directly, so the
  same Hono app could run on another runtime unchanged.
- `packages/api-client` — a TypeScript client generated from the contract
  (`npm run generate:api-client`); `npm run check:api-client` fails the build
  if the checked-in client would differ from a fresh generation, so nobody
  hand-edits it.
- `tests/api/api.test.ts` — the black-box Vitest suite (`npm run test:api`).
- `scripts/run-schemathesis.mjs` — property-based fuzzing of the generated
  contract (`npm run test:schemathesis`).

## The routes

| Route | Purpose |
| --- | --- |
| `POST /auth/login` | issues a bearer token for `user`/`admin` roles |
| `GET /products`, `GET /products/{id}` | catalog, with pagination/filter and `404` |
| `POST /cart/items` | quantity/stock validation |
| `POST /orders` | checkout, idempotent on `Idempotency-Key` |
| `GET /orders/{id}` | ownership-checked read |
| `PATCH /orders/{id}/status` | guarded state transition |
| `GET /health`, `GET /metrics` | liveness and Prometheus metrics |
| `POST /__test/reset`, `POST /__test/seed`, `GET /__test/error` | test-control endpoints, only live in `test` mode |

The test-control endpoints are the deliberate answer to "how do I get
deterministic data without a shared, mutating fixture?" — every suite that
talks to a running API resets or seeds it first, so tests never depend on
execution order or on what an earlier test left behind.

## Concepts

- **The contract is generated, not written.** If you add a field to a Zod
  schema, `/openapi.json`, Swagger UI, and (after regeneration) the
  TypeScript client all change together. There is exactly one source of
  truth.
- **Two different levels of API testing catch two different bug classes.**
  `tests/api/api.test.ts` encodes exact business scenarios — the deterministic
  API suite is what proves an idempotency-key replay returns `200` instead of
  creating a second order. Schemathesis instead *generates* inputs from the
  schema itself, so it is what notices a response no longer matches its
  documented field type, or an unexpected status/content-type — bugs nobody
  thought to write a scenario for.
- **Authenticated fuzzing is intentionally limited.** Schemathesis can be
  pointed at protected operations with `SCHEMATHESIS_AUTH_TOKEN`, but exact
  authenticated business workflows (login → act → assert) stay in the
  deterministic suite, because login tokens and order state are stateful
  business fixtures, not something a property-based fuzzer should own.

## Run it

```bash
npm run test:api                 # black-box Vitest suite, ephemeral port
npm run test:schemathesis        # needs the API running + a Python venv with schemathesis
```

Schemathesis defaults to `http://127.0.0.1:3412/openapi.json` /
`http://127.0.0.1:3412` (`SCHEMATHESIS_SPEC` / `SCHEMATHESIS_BASE_URL` to
override), a fixed seed `20260912`, one worker, ≤20 examples per operation, a
10-second total budget, and a 1-second per-request deadline — enough to catch
schema/status/content-type regressions on every pull request without turning
CI into an open-ended fuzzing job.

## Break it on purpose

`training/defects/request-schema/` makes the cart schema reject a valid
quantity that is documented as in range. The interesting diagnostic question
is *where* the rejection happens: during Zod request validation, or inside
the stock domain rule in `packages/shop-domain`? The two failure modes look
different in the API test output.

`tests/api/README.md` also documents two teaching-only intentional variants
inline: a response field type change (caught by Schemathesis schema
conformance) and an idempotency-key replay bug that lets a reused key create
a second order (caught by the exact HTTP sequence in `test:api`, not by
Schemathesis). Neither is applied by default — read them, don't run them
against your working tree.

## Go further

- `docs/` has no single API doc file because the contract *is* the
  documentation — visit `/docs` on a running server.
- `tests/api/README.md` for the exact Schemathesis budget and auth flags.

Next: [[Frontend Testing React Redux]] — the client that consumes this same
contract.
