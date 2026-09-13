# Mutation Testing

Line coverage answers "did execution reach this line?" It cannot answer a
stronger, more important question: "would an assertion actually fail if this
line's behavior changed?" [StrykerJS](https://stryker-mutator.io/docs/)
answers that question by mutating your source code (flipping a comparison,
changing a constant, removing a statement) and re-running your tests against
each mutant.

## What lives here

- `stryker.config.mjs` — the mutation scope and thresholds.
- `tests/mutation/vitest.config.mts` — the Vitest config Stryker drives.
- `reference/quality/mutation-baseline.md` — the recorded honest baseline.
- `training/mutation-testing.md` — the hands-on exercise.
- `artifacts/mutation/{mutation.json,mutation.html}` — generated reports.

## Concepts

- **The scope is deliberately small and named, not swept under an
  exclusion.** Stryker only mutates `packages/exercises/src/utils/{isEven,
  range,triangle}.ts` and `packages/shop-domain/src/services.ts` — three
  exercise utilities and the shop's service rules. Adapters, generated
  clients, fixtures, tests, and React rendering are out of scope because
  mutating them wouldn't teach anything new; the point is depth on rules
  worth protecting, not breadth for its own sake.
- **The checked-in baseline is honest, not curated to look good.** From
  `reference/quality/mutation-baseline.md`: 4 files, 263 mutants, 181 killed,
  49 survived, 5 timed out, 28 no-coverage → a **70.72%** mutation score
  against a **70%** break threshold. The very first run, before assertions
  were strengthened, scored **57.41%** — the improvement came from writing
  exact-stock and pagination/filter assertions that actually kill service
  mutants, not from excluding files.
- **Mutation testing is slow on purpose and stays out of the fast gate.**
  `npm run ci` never runs Stryker; it is a deliberate, separate exercise.

## Run it

```bash
npm run test:coverage      # compare its line/branch totals with...
npm run test:mutation      # ...the mutation score below
npm run test:mutation:smoke  # fast incremental check on isEven.ts only
```

Open `artifacts/mutation/mutation.html`, pick one surviving mutant in a pure
function, write the smallest assertion that would have caught it, and re-run
`npm run test:mutation` to watch that mutant's status change from
`Survived` to `Killed`.

## Go further

- `training/mutation-testing.md` for the exact exercise instructions.
- `reference/quality/mutation-baseline.md` for the full recorded numbers.

Next: [[Test Reporting Allure]] — once your suite is trustworthy, the next
question is how results get communicated to the rest of the team.
