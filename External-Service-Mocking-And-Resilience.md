# External Service Mocking And Resilience

Real systems call other systems they don't own. This page covers two related
lessons: how to test against a *fake* external dependency you fully control
(WireMock), and how to test what happens when the network link to it actually
breaks (Toxiproxy).

## What lives here

- `tests/wiremock/payment` — [WireMock](https://wiremock.org/) mappings and
  fixtures simulating the payment provider.
- `tests/payment/` — payment gateway contract tests
  (`npm run test:payment-contract`).
- `apps/api/src/payments/{checkout.ts,gateway.ts}` — the API's payment
  client, including timeout handling.
- `tests/resilience/` — the Toxiproxy scenario
  (`npm run test:resilience:payment-timeout`).
- `docs/integration-boundaries.md` (WireMock) and
  `docs/resilience-testing.md` (Toxiproxy).

## WireMock: a fake payment provider you control

The fake contract is `POST /payments/authorize` — JSON
`{ orderId, amount, currency }` plus `Idempotency-Key` and
`X-Correlation-Id` headers. Success returns
`{ providerTransactionId, status: "authorized" }`; failures use
`{ error: { code, message } }`. Scenario selection is a single header,
`X-Payment-Scenario`: `success`, `decline`, `malformed`, `timeout`,
`server-error`, or `replay`.

```bash
npm run wiremock:up
npm run test:wiremock
npm run wiremock:down
```

## Toxiproxy: what happens when the network itself fails

```text
resilience-api -> toxiproxy -> wiremock
       |
       +-> postgres
```

```bash
npm run env:resilience:up
npm run test:resilience:payment-timeout
npm run env:resilience:down
```

The test injects a **450 ms** downstream latency toxic while the payment
client timeout is **200 ms**, and verifies a stable `504 payment_timeout`
response. It then removes the toxic and retries the *same* idempotency key:
the existing order is reused, stock is reserved exactly once for the
successful attempt, and the successful replay never calls the gateway again.
Toxic and proxy cleanup run in teardown even after an assertion failure, and
the proxy only faults the payment upstream — never the database or other
service traffic.

## Concepts

- **A stub is not the same test as a network fault.** A unit test that stubs
  a timeout exercises application error-mapping code directly. This scenario
  instead crosses the real HTTP connection, the proxy, WireMock, timeout
  cancellation, the database transaction, and the retry path — a materially
  different (and slower, more valuable) test.
- **Idempotency is the point, not a side detail.** The interesting assertion
  isn't "it times out" — it's "a retry after the timeout clears doesn't
  double-charge or double-reserve stock."
- **Failure output is deliberately narrow.** The test emits only correlation
  IDs, proxy state, and sanitized error text on failure — see
  [[Observability]] for why correlation IDs are the thread that ties a
  failure back to logs and traces.

## Go further

- `docs/integration-boundaries.md`, `docs/resilience-testing.md`.

Next: [[Performance Testing]] — load, thresholds, and the same idempotent
checkout path under concurrency.
