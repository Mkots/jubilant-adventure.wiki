# Intentional Defects Lab

Every other page in this wiki links back here at least once. This is the
repository's answer to "reading about a testing layer is not the same as
watching it catch something real." Every entry in this catalog is a
**reviewed, reversible patch** — never live broken code on `main` — with a
declared first detecting layer and an exact command expected to fail.

## What lives here

- `training/defects/README.md` — the authoring rules.
- `training/defects/template.md` — the brief structure every defect follows:
  Concept, Prerequisites, First detecting layer, Apply, Expected failing
  command/test, First diagnostic artifact, Cleanup.
- `training/defects/{name}/brief.md` and `defect.json` — one directory per
  defect.
- `training/defects/lab/` — controlled timing/shared-state examples that are
  explicitly *never* added to the default suite (unlike a random flaky test,
  these are deliberate and documented).
- `scripts/defects.ts` — `npm run defects:list` and `npm run defects:verify`.

## The catalog

| Defect | Layer that catches it | Wiki page |
| --- | --- | --- |
| `pure-logic` | unit test on a pure predicate | [[Unit Testing Fundamentals]] |
| `request-schema` | API validation vs. domain rule | [[API Testing With Hono]] |
| `business-behavior` | state transition test | [[Test Design Techniques]] |
| `component-interaction` | component/interaction test | [[Frontend Testing React Redux]] |
| `visual-layout` | screenshot diff | [[Visual Regression Testing]] |
| `e2e-integration` | browser network request | [[End to End Testing]] |
| `performance-n-plus-one` | load test duration trend | [[Performance Testing]] |

## Safety rules (why this is safe to run)

1. **One deterministic behavior change per patch.** No defect bundles two
   unrelated bugs.
2. **One declared first detecting layer and exact failing command.** You know
   in advance what "the lesson worked" looks like.
3. **No real secrets or credentials in any example.**
4. **The brief explains the first useful diagnostic artifact without
   publishing the fix** — you're meant to diagnose, not just read the answer.
5. **Timing/shared-state examples are quarantined in `training/defects/lab/`
   and never merged into the default suite.** A flaky test is never an
   acceptable byproduct of a lesson.
6. **Every apply happens in a disposable Git worktree.** The `apply` field in
   `defect.json` is descriptive metadata; the actual validator creates a
   worktree so a failed or misread lesson can never dirty your real
   checkout.

## Run it

```bash
npm run defects:list      # inspect the catalog
npm run defects:verify    # apply every patch in a disposable worktree,
                           # confirm its expected failure, then remove the worktree
```

To work through one defect by hand: read its `brief.md` *before* looking at
`defect.json`'s patch, predict which command will fail and why, create your
own disposable worktree, apply the patch, run the declared command, read the
declared diagnostic artifact, and discard the worktree — never apply a defect
to your real working checkout.

## Go further

- `training/defects/README.md` for the full authoring rules, if you want to
  add a defect for a layer not covered yet.

This closes the learning path — return to [[Home]] for the full map, or
revisit any stage now that you've seen what it's meant to catch.
