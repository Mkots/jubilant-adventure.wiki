# Visual Regression Testing

Component tests assert on the DOM; visual tests assert on *pixels*. This
suite catches the class of bug that passes every role/text assertion but
still looks broken.

## What lives here

- `tests/visual/` — Playwright's `toHaveScreenshot` against deterministic
  Storybook stories.
- `tests/visual/snapshots` — committed baseline PNGs.
- `.github/workflows/visual-baselines.yml` — the manual, canonical workflow
  that regenerates baselines.

## Concepts

- **Coverage:** the product catalog at desktop and narrow widths, checkout
  validation focus, a filled narrow cart, and the admin order state.
- **Determinism is the whole point.** Rendering is pinned to Chromium, a
  light color scheme, `en-US`, UTC, reduced motion, and fixed viewport sizes;
  animations/transitions are disabled during capture; no screenshot uses a
  mask, because every displayed value comes from a fixed Storybook fixture.
  If a future story needs a mask, the rule is to document the masked locator
  and *why* its value cannot be made deterministic next to that test — a mask
  is a named exception, not a default habit.
- **Baselines are a deliberate source change, not a local convenience.**
  `npm run test:visual:update` is useful for local experiments, but a
  committed baseline must come from the canonical `ubuntu-latest` runner via
  the manual workflow — different OS font rendering would otherwise make
  local-machine baselines noisy. CI never passes `--update-snapshots`.

  ```bash
  gh workflow run visual-baselines.yml --ref <branch>
  gh run list --workflow visual-baselines.yml --limit 1
  gh run download <run-id> --name visual-baselines
  ```

  Review the generated PNG diff in git and include the approved baseline in
  the same pull request as the UI change.

## Run it

```bash
npm run test:visual
npm run test:visual:update   # local experimentation only
```

On failure, CI uploads Playwright's actual/expected/diff images together with
the HTML report for 14 days — that triptych is the artifact to open first.

## Break it on purpose

This is the one layer where the repository's *documentation itself* names the
exact experiment: change `.product-card { min-width: 0; }` to `min-width:
40rem` in a disposable worktree. `catalog-long-content-narrow` fails with a
layout-only screenshot diff while its role and text assertions still pass —
proof that DOM-level assertions and visual assertions catch different bugs.
The same idea is formalized as `training/defects/visual-layout/`: the catalog
controls lose their multi-column layout, and the exercise is deciding whether
the visual diff points at a structural regression or an assertion that should
have been visual all along.

## Go further

Next: [[End to End Testing]] — the layer that drives the real app against
the real API instead of an isolated Storybook story.
