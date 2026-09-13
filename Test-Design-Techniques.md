# Test Design Techniques

Writing a unit test is easy once you know *what* to assert. Test design
techniques are how you decide which inputs are worth a test case at all,
before you write a single line of code. This repository turns each classic
technique into an exercise against the real shop API instead of a textbook
diagram.

## What lives here

- `training/test-design/equivalence-classes.md`
- `training/test-design/boundary-values.md`
- `training/test-design/checkout-decision-table.md`
- `training/test-design/order-state-transitions.md`
- `scripts/test-design-exercises.ts`, run as `npm run test:design-exercises` —
  an executable reference validator that checks your recorded answers against
  a `reference.json` for each exercise.

## Concepts, applied to this repository

### Equivalence classes

`training/test-design/equivalence-classes.md` asks you to partition
credentials, roles, product existence/stock, and request shape into classes
that *should* behave alike, against `POST /auth/login`, `GET /products/{id}`,
and `POST /cart/items`. The exercise deliberately separates "malformed input"
from "valid input with invalid credentials" — two classes that a beginner
often collapses into one, but that fail for different reasons (schema
rejection vs. a domain rule).

### Boundary values

`training/test-design/boundary-values.md` targets the smallest, largest,
just-inside, and just-outside values for cart quantity, `page`/`pageSize`,
and the checkout `idempotency-key` length, across `GET /products`,
`POST /cart/items`, and `POST /orders`. The key lesson: a boundary that
*passes schema validation* can still fail on a *business* conflict (e.g. a
quantity within the allowed range that still exceeds seeded stock) — schema
and domain boundaries are not the same boundary.

### Decision tables

`training/test-design/checkout-decision-table.md` covers the combination of
conditions that decide whether checkout succeeds — stock, idempotency,
authentication, and payment outcome all interact, and a decision table is the
right shape for a rule that a list of "if" statements would hide.

### State transitions

`training/test-design/order-state-transitions.md` models the order lifecycle
(`pending` → `paid` → …) as a state machine and asks you to find valid and
*invalid* edges. This is the same model exercised by the
`business-behavior` intentional defect below.

## Run it

```bash
npm run test:design-exercises
```

Each exercise's Markdown file lists preconditions (fixture version, whether
to reset the test API between cases), the expected recording format (stable
case ID, partition/representative input, predicted vs. observed HTTP class),
and hints pointing at the relevant routes.

## Break it on purpose

`training/defects/business-behavior/` ships a patch that lets an order skip
payment and enter `processing` directly — an invalid transition in the same
state machine `order-state-transitions.md` asks you to model. Use the state
transition table you built to predict which edge is now wrong *before*
reading the patch.

## Go further

Next: [[API Testing With Hono]] — the API these techniques target, and how
its contract is generated rather than hand-written.
