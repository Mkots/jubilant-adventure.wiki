# Security Testing

Security testing here is split across several tools that are deliberately
*complementary*, not redundant — each one is documented with the specific bug
class only it is positioned to catch.

## What lives here

- `docs/zap-dast.md`, `docs/supply-chain-security.md` — the authoritative
  references for this page.
- `scripts/security/*.mjs` — wrappers behind every `npm run test:security:*`
  script.
- `security/scanner-policy.json` — narrow, expiring exceptions.
- `tests/security/fixtures/gitleaks-canary.env` — a deliberately committed
  file containing only public AWS *documentation* values, used to prove
  Gitleaks actually detects something.

## Who catches what

| Tool | Catches | Runs |
| --- | --- | --- |
| `npm audit` | known advisories in resolved npm dependencies | every PR (fast gate) |
| CodeQL | source-level data-flow / vulnerable code patterns | GitHub code scanning |
| Gitleaks | credentials committed anywhere in Git history | `npm run test:security:secrets` |
| Trivy | filesystem/config and built container image vulnerabilities | `npm run test:security:trivy` |
| Syft (SBOM) | full dependency inventory as CycloneDX JSON | `npm run sbom:generate` / `sbom:validate` |
| OWASP ZAP | live DAST against the running API and its real OpenAPI contract | baseline: every PR; active: manual/weekly |

## OWASP ZAP DAST

The scanner image is pinned (`zaproxy/zap-stable:2.15.0`) and points at a
real, disposable Hono API plus the checked-in OpenAPI contract:

- **`baseline`** imports `/openapi.json`, spiders the API, waits for passive
  scans, and produces HTML/JSON reports — a pull-request gate with a short
  time budget.
- **`active`** does the same setup plus a low-strength active scan that sends
  attack payloads — manual or weekly only, never on every PR.

Both profiles reset the disposable fixture before and after scanning, log in
as the fixture admin, and inject a temporary bearer token through a generated
plan in a temporary directory; the token is never written to the report
directory. `BASE_URL` is loopback-restricted the same way k6's is (see
[[Performance Testing]]) — active scanning must never be pointed at a URL you
don't own.

```bash
npm run env:test:up
npm run test:security:zap:baseline
npm run test:security:zap:active
npm run env:test:down
```

Every alert is triaged by rule ID, risk, confidence, endpoint, evidence, and
remediation owner. A false positive or accepted risk needs a narrow
fingerprint/path, reason, owner, and review date recorded as an exception —
broad scanner suppression is not permitted, and expired exceptions fail
review.

## Supply-chain security

```bash
npm run test:security:secrets
docker build --file docker/api-test.Dockerfile --tag jubilant-adventure:test .
npm run test:security:trivy
npm run sbom:generate
npm run sbom:validate
```

Trivy fails the gate on `CRITICAL` findings that have a fix; unfixed findings
are reported but do not fail the gate, governed by
`security/scanner-policy.json` — the same exception discipline as ZAP:
narrow, owned, dated, never a blanket allowlist.

## Go further

- `docs/zap-dast.md`, `docs/supply-chain-security.md`.

Next: [[Mutation Testing]] — turning attention from "does a scanner flag
this" to "does my own test suite actually notice a behavior change".
