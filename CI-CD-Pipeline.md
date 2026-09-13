# CI CD Pipeline

Every lab in this wiki runs somewhere in GitHub Actions. The pipeline design
is the last, connecting lesson: it splits work by **speed and risk**, not by
tool.

## What lives here

`.github/workflows/`:

| Workflow | Trigger | What it runs |
| --- | --- | --- |
| `test-on-pr.yml` | every push/PR to `main` | fast gate: type-check, lint, unit/component coverage, Storybook interaction+a11y, visual regression, OpenAPI export, `npm audit`, black-box API tests + Schemathesis |
| `playwright.yml` | push to `main`/`latest`, PR, manual | full [[End to End Testing]] browser suite |
| `sonarqube.yml` | push/PR to `main`, manual | [[Code Quality SonarQube]] Cloud analysis |
| `supply-chain-security.yml` | push/PR to `main`, manual | [[Security Testing]]: Gitleaks, Trivy, SBOM |
| `zap-baseline.yml` | PR to `main`, manual | ZAP baseline DAST scan |
| `zap-active.yml` | manual + weekly (`45 2 * * 1`) | ZAP active DAST scan |
| `performance.yml` | manual + weekly (`30 2 * * 1`) | [[Performance Testing]] k6 smoke/average |
| `resilience.yml` | manual + weekly (`15 3 * * 1`) | [[External Service Mocking And Resilience]] Toxiproxy scenario |
| `visual-baselines.yml` | manual only | regenerates canonical [[Visual Regression Testing]] baselines |
| `test-reports.yml` | push/PR to `main`, manual | [[Test Reporting Allure]] build + Pages deploy on `main` |
| `automerge.yml` | Dependabot PRs | auto-merges dependency PRs once checks pass |
| `Testomat.yml` | manual | optional Testomat.io demo run |

## Concepts

- **Fast, cheap, and blocking checks live on every pull request.**
  `test-on-pr.yml`'s `test` job alone runs type-check, lint, unit/component
  coverage, Storybook checks, visual regression, and an OpenAPI export —
  everything a contributor needs before merge, without Docker. A parallel
  `security` job runs `npm audit`, and `api-schemathesis` starts the real API
  in test mode to run the black-box suite and Schemathesis
  ([[API Testing With Hono]]) — still fast enough for every PR.
- **Slow, infrastructure-heavy, or destructive checks are scheduled or
  manual.** Performance, resilience, ZAP active scanning, and visual
  baseline regeneration all run on a weekly cron or `workflow_dispatch` —
  never automatically on every commit. This is the same split
  `reference/AQA_SDET_ROADMAP.md` describes as *"pull request: format/lint →
  typecheck → unit → component/story → API contract → E2E smoke; nightly or
  manual: full browser matrix → mutation → ZAP active → load → observability
  scenario."*
- **`concurrency.cancel-in-progress` avoids wasted runs.** `test-on-pr.yml`
  cancels a superseded run for the same ref, so pushing a new commit to an
  open PR doesn't leave stale runs competing for runners.
- **Artifacts are retained just long enough to be useful.** Visual regression
  diffs, the OpenAPI contract, security scan output, and Allure results are
  all uploaded with an explicit 7–14 day `retention-days` — long enough to
  triage a recent failure, short enough not to accumulate storage cost
  forever.
- **Forks never get a broken build over a missing secret.** SonarQube and any
  workflow needing a protected token is written to skip gracefully rather
  than fail when the secret isn't available to a fork PR.

## Run it locally

The single most useful command is the one that mirrors the PR fast gate:

```bash
npm run ci
```

Any workflow can also be run manually against a specific branch with the
GitHub CLI, e.g.:

```bash
gh workflow run visual-baselines.yml --ref <branch>
gh workflow run performance.yml
```

## Go further

Next: [[Intentional Defects Lab]] — the catalog this whole pipeline exists to
catch a real regression in.
