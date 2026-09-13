# Test Reporting Allure

Terminal output is fine for one developer. A shared, browsable, historical
report is what a team actually needs after a pull request or a nightly run.
This lab covers [Allure Report](https://allurereport.org/docs/) without a
paid account or an always-on server.

## What lives here

- `scripts/allure/run-allure.ts` — runs the black-box API and local
  Playwright suites, collects results, sanitizes them, writes a summary, and
  builds the static report.
- `scripts/allure/check-published-report.ts` — verifies a published report.
- `tests/reporting/` — the sanitizer's own tests
  (`npm run test:allure-sanitizer`).
- `artifacts/allure/{results,report}` — generated output.

## Concepts

- **Allure is opt-in, not a hidden dependency of the fast gate.** The API and
  browser adapters only activate when `ALLURE_RESULTS_DIR` is set, so
  `npm test` and `npm run ci` never depend on Allure at all.
- **Sanitization happens before anything is public.** Result JSON and text
  attachments are sanitized; dummy credentials are checked by a dedicated
  test (`npm run test:allure-sanitizer`) using a canary value, the same
  pattern used for the Gitleaks canary in [[Security Testing]]. Passing tests
  don't collect full request/response payloads by default — only failures
  collect screenshots, traces, videos, and API exchanges as diagnostic
  attachments, which keeps both report size and leak surface small.
- **Retention is tiered by trust and cost.** Every pull request gets a short
  Job Summary (totals, failures, duration, links) plus short-lived (14-day)
  artifacts. Only a trusted push to `main` deploys the latest static report
  to GitHub Pages, with deployment concurrency canceling older `main` runs so
  a late workflow can never overwrite a newer report. Fork pull requests get
  read-only permissions and cannot deploy Pages at all.

## Run it

```bash
npm run test:allure               # full run: API + Playwright, sanitized, report built
npm run allure:generate           # regenerate the static report from existing sanitized results
npm run test:allure-sanitizer     # verify the sanitizer catches the canary credential
npm run check:published-report    # verify a published report has an index, no leaked canary, no missing assets
```

Open `artifacts/allure/report/index.html` locally to preview.

## Go further

- `docs/test-reports.md`.

Next: [[Observability]] — reports tell you a test failed; observability
tells you *why*, using the same correlation IDs surfaced in these reports.
