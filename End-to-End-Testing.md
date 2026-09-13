# End to End Testing

E2E is the top of the pyramid here: Playwright drives a real browser against
the real React app *and* the real Hono API together — no MSW, no Mirage, no
mocked Redux store.

## What lives here

```text
tests/e2e/
├── fixtures/
│   ├── shop.ts              # reset/seed control + shop fixtures
│   └── test.ts              # shared docs fixture
├── pages/
│   ├── docs.page.ts         # API docs page object
│   └── shop.page.ts         # shop navigation and user actions
├── tests/
│   ├── critical-flows.spec.ts
│   ├── homepage.spec.ts     # OpenAPI smoke checks
│   └── responsive.spec.ts   # docs usability, desktop + mobile
└── playwright.config.ts
```

## Concepts

- **Three journeys protect the shop's most important behavior:**
  1. browse as a guest → sign in → add a product → checkout → replay the same
     checkout request and confirm idempotency;
  2. open a user's order through a protected route and confirm the owner can
     read it after signing in;
  3. open the same order in the admin workspace and transition it from
     `pending` to `paid`.
  The mobile Chromium project runs the full browse-to-checkout journey; order
  management runs on desktop Chromium.
- **Every test seeds the deterministic `baseline` fixture** through the
  test-control API described in [[API Testing With Hono]] — no test depends
  on data another test left behind.
- **The browser only uses accessible UI locators and the public HTTP
  contract.** Redux state is never mutated directly by a test; if a test
  needs a particular state, it gets there the way a real user would, or
  through the test-control API.
- **Web-first assertions, no fixed delays.** `toBeVisible`, `toHaveText`,
  `toHaveURL` — never a selector tied to a generated CSS class, never a
  `sleep`.

## Run it

```bash
npx playwright install chromium   # once
npm run test:e2e
npm run type-check:e2e            # TypeScript check without launching a browser
npx playwright test --config=tests/e2e/playwright.config.ts --project=chromium-desktop
npx playwright test --config=tests/e2e/playwright.config.ts --project=chromium-mobile
npm run test:e2e:report
```

By default Playwright starts the API on port `3412` (test mode) and Vite on
port `4173`, then stops both when the run ends. Point at already-running
servers with `E2E_BASE_URL` and `E2E_API_BASE_URL`.

## Break it on purpose

`training/defects/e2e-integration/` makes the browser client call a route the
local API does not serve. Start from the first failed network request and
compare the browser's base URL against the Playwright proxy configuration —
a good exercise in reading a *network*-level E2E failure instead of a DOM
assertion failure.

## Go further

- `tests/e2e/README.md` for the full fixture/page-object reference.

Next: [[Contract Testing Pact]] — a different way to catch the same
client/API mismatch, *before* a browser is even involved.
