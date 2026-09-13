# Frontend Testing React Redux

The client is React + Redux Toolkit + RTK Query, organized by feature rather
than by layer. This page covers unit, component, and interaction testing;
[[Visual Regression Testing]] and [[End to End Testing]] cover the two levels
above it.

## What lives here

- `apps/web/src/features/{auth,cart,catalog,orders}` — each feature pairs an
  RTK Query API slice (`catalogApi.ts`, `cartApi.ts`, `ordersApi.ts`,
  `authApi.ts`) with pure helpers (`formatters.ts`, `queryState.ts`) that have
  their own plain unit tests (`*.test.ts`), no React involved.
- `apps/web/src/store` — `store.ts` (the real `configureStore`), `hooks.ts`,
  and `sessionSlice.ts`/`sessionStorage.ts`.
- `apps/web/src/testing/renderWithProviders.tsx` — the single shared render
  utility every component test uses.
- `apps/web/src/testing/mocks` — the default [MSW](https://mswjs.io/)
  handlers, scenarios, and story fixtures.
- `apps/web/src/testing/mock-lab` — a dedicated MSW-vs-Mirage.js comparison
  lab, isolated from the app and from normal test runs.
- `apps/web/.storybook` — Storybook configuration; 6 stories cover component
  states (`Default`, `Loading`, `Empty`, `Error`, long content, keyboard
  focus).

## Concepts

### Test connected components with a real store, not mocked hooks

Redux's own testing guidance treats Redux as an implementation detail: don't
mock `useSelector`/`useDispatch`, render the component inside a real
`<Provider store={store}>`. `renderWithProviders` does exactly this — it
builds a fresh `configureStore` per test (never a shared singleton), accepts
`preloadedState`, wires the same reducers and middleware as production, and
returns the store plus a configured `userEvent`. `apps/web/src/pages/*.test.tsx`
(`cartCheckout`, `products`, `authOrders`) render whole pages this way and
assert on visible UI, not on dispatched actions.

| What | How it is tested here |
| --- | --- |
| Connected component | `renderWithProviders` + real store, assert on UI |
| Async thunk / RTK Query | real store, network intercepted by MSW |
| Pure reducer/selector/formatter | direct unit test, no React |
| Storybook story | a fresh store per story from `preview.tsx` decorators |

### MSW is the default network boundary

Application code and Storybook both use MSW (`apps/web/src/testing/mocks`).
Mocking happens at the **network boundary**, not at the Redux boundary —
state is produced by real reducers reacting to real (intercepted) responses.

### The MSW-vs-Mirage lab is a deliberate, separate comparison

`apps/web/src/testing/mock-lab/README.md` runs the *same* three-step cart
sequence (`GET /api/cart` → `POST /api/cart/items` → `GET /api/cart`) through
both an MSW handler and a stateful Mirage.js server. MSW returns a fixed
response regardless of the earlier `POST` — it proves response control, not
persistence. Mirage owns an in-memory model graph, so the second `GET`
reflects the mutation. Neither tool replaces the other here: MSW is the
application default, Mirage is a teaching-only illustration of a *stateful*
fake backend, imported by nothing outside the lab.

## Run it

```bash
npm test --workspace apps/web              # unit + component tests
npm run test:mock-lab --workspace apps/web # MSW vs Mirage.js lab
npm run storybook                          # interactive Storybook
npm run test:storybook --workspace apps/web # story interaction + accessibility checks
```

## Break it on purpose

`training/defects/component-interaction/` disconnects the visible sign-in
button from the form's submit path. Start from the user-visible control,
follow the event through to the RTK Query mutation, and inspect which
component test (and which Storybook story) is the first to disagree with
what you see on screen.

## Go further

`apps/web/src/testing/mock-lab/README.md` for the full MSW/Mirage comparison
table and exercises.

Next: [[Visual Regression Testing]] — the layer above component tests that
looks at *rendered pixels*, not just DOM assertions.
