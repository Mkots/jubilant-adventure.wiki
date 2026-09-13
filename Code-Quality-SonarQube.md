# Code Quality SonarQube

Biome, TypeScript, CodeQL, and Codecov each already check something. Sonar's
job is different: it is a platform that keeps *history* of issues, ratings,
duplication, and hotspots, and asks one product-level question a linter
doesn't — "can this specific change be accepted?"

## What lives here

- `sonar-project.properties` — project configuration.
- `scripts/sonar/{validate-config.mjs,local-scan.mjs}` — wrappers behind
  `npm run sonar:*`.
- `training/sonarqube/remediation.md` — a finding-to-remediation exercise.
- `docs/sonarqube.md` — the authoritative reference.

## Concepts

- **Sonar does not measure coverage itself.** Vitest generates
  `coverage/lcov.info` ([[Unit Testing Fundamentals]]); Sonar *imports* it via
  `sonar.javascript.lcov.reportPaths`. The 80% Vitest threshold and Sonar's
  new-code coverage figure can legitimately differ, because exclusions and
  the definition of "new code" are not identical.
- **Two run modes, two different costs.** SonarQube Cloud is the shared
  result: the repository workflow runs only when a token is available and
  never fails a fork pull request over an unavailable protected secret. The
  local **Community Build** profile (`sonar` Compose profile) is a fully
  optional, admin-experience sandbox that needs at least 2 GB memory and is
  never started by `npm run ci`.
- **A recorded compatibility pilot, not blind trust.** The repository's
  TypeScript version pilot was checked against TypeScript `7.0.2` on
  2026-09-13: configuration validation, LCOV path resolution, and the local
  scanner entrypoint are compatible, but Cloud analysis is deliberately kept
  non-required until parser issue quality on the public project is confirmed
  by the organization owner. That is the right default whenever a scanner's
  officially tested language version trails the repository's actual version.
- **A good quality gate is close to Sonar's own default "Sonar way":** no new
  reliability/security/maintainability issues, 100% of new Security Hotspots
  reviewed, new-code coverage ≥80%, new-code duplication ≤3%.

## Run it

```bash
npm run test:coverage           # generates the LCOV Sonar will import
npm run sonar:validate-config   # validates configuration without any credentials
npm run sonar:local:up          # optional local Community Build (Docker)
npm run sonar:local:scan
```

`SONAR_TOKEN` belongs in the shell only — never in `.env`, properties files,
or committed reports.

## Break it on purpose

`training/sonarqube/remediation.md` walks through taking one real finding
from bug/code-smell/vulnerability/security-hotspot classification to an
actual remediation — the same triage discipline used for ZAP and Trivy
findings in [[Security Testing]].

## Go further

- `docs/sonarqube.md`.

Next: [[CI CD Pipeline]] — how all of the preceding stages actually run, and
which ones run on *every* pull request versus on a schedule.
