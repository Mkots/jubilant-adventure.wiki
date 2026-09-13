# Error Tracking

Where [[Observability]] answers "what is happening right now," error tracking
answers "collect and group every exception, with enough context to fix it,
and none of the context that would leak a secret."

## What lives here

- `apps/api/src/observability/sentry.ts` — backend integration.
- `apps/web/src/observability` — frontend integration.
- `scripts/sentry/{upload-sourcemaps.mjs,verify.mjs}` — the wrappers behind
  `npm run error-tracking:*`.
- `docs/error-tracking.md` — the authoritative reference.

## Concepts

- **Error tracking is entirely optional and DSN-gated.** The backend reads
  `SENTRY_DSN`, the frontend reads `VITE_SENTRY_DSN`; an empty value keeps
  tracking disabled, so the repository never *requires* an external account
  to run.
- **Events are scrubbed before they leave the process**, not filtered on a
  remote server you don't control: request and user objects are removed,
  credentials and payment fields are redacted, breadcrumbs keep messages but
  drop data, and tracing is disabled specifically so Sentry doesn't control
  event volume.
- **This is Sentry-SDK-compatible, not Sentry-exclusive.** The SDK works
  against Sentry's own SaaS or a self-hosted MIT-licensed alternative like
  GlitchTip — the same client, pointed at a different DSN, which matters if
  you care about avoiding Sentry's own self-hosted license terms.
- **Source map upload is a separate, explicit, opt-in step** after a release
  build — never automatic, and the auth token is never written to a
  repository file.

## Run it

```bash
# Opt-in controlled verification (requires a non-production test-control key
# and a real Sentry project URL; skips cleanly without SENTRY_VERIFY_URL)
SENTRY_VERIFY_URL=http://localhost:3000/__test/error \
TEST_CONTROL_KEY=local-test-control \
npm run error-tracking:verify

# Explicit source map upload after a release build
SENTRY_RELEASE=jubilant-adventure@local \
SENTRY_AUTH_TOKEN="$SENTRY_AUTH_TOKEN" \
npm run error-tracking:upload-sourcemaps
```

The uploader requires `SENTRY_ORG`, `SENTRY_PROJECT`, and `SENTRY_AUTH_TOKEN`,
and passes the release explicitly rather than inferring it.

## Go further

- `docs/error-tracking.md`.

Next: [[Code Quality SonarQube]] — a platform-level view of code quality that
complements, rather than replaces, everything so far.
