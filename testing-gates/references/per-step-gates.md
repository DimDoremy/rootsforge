# per-step-gates

## Table of Contents
1. [Gate matrix by build step](#gate-matrix-by-build-step)
2. [Quality gates (pre-commit)](#quality-gates-pre-commit)
3. [Reconciling tests when specs change](#reconciling-tests-when-specs-change)

## Gate matrix by build step

Each lifecycle stage (see [rootsforge-workflow/references/lifecycle.md](../../rootsforge-workflow/references/lifecycle.md)) has a "done" gate. Don't advance a stage until its gate passes.

| Build step | Gate | Command / check |
|---|---|---|
| 2. Scaffold | site boots | `curl -I $WP_HOME` → 200; `wp acorn` prints help |
| 3. Storage | DB reachable | `wp db check`; (if cache tier) `wp redis status` connected |
| 4. Design | tokens landed | `design-system/MASTER.md` exists; `tailwind.config.js` references its tokens; `npm run build` passes |
| 5. Spec | two files valid | `ROUTE.md` + `COMPONENTS.md` exist at project root; every route has a row |
| 6. Build | templates exist | each ROUTE.md row → its Blade file exists; each COMPONENTS.md row → its Blade file exists; `npm run build` passes |
| 7. Test (HTTP) | full route coverage | every ROUTE.md row has a passing HTTP test (`wp test --filter=Http`) |
| 7. Test (Browser) | key pages pass | home/forms/checkout/nav browser tests pass (`wp test --filter=Browser`) |
| 8. Quality | pre-commit clean | see below |
| 9. Deploy | smoke after deploy | `curl` key routes on the live origin → 200 |

## Quality gates (pre-commit)

Run before every commit on theme/project work:

1. `wp test` — full suite green (HTTP + browser-subset).
2. `npm run build` — production build succeeds (from theme dir).
3. No debug leftovers: `grep -rn "dd(\|var_dump(\|console.log" app/ resources/` → empty.
4. `.env` not staged (gitignored).
5. `design-system/MASTER.md` present and referenced by `tailwind.config.js`.
6. ROUTE.md / COMPONENTS.md rows reconciled with `resources/views/` and tests.
7. Reversibility: any DB/schema change has a rollback path.

One-shot (project root):
```bash
wp test \
  && (cd web/app/themes/* && npm run build) \
  && ! grep -rn "dd(\|var_dump(\|console.log" web/app/themes/*/app web/app/themes/*/resources \
  && git diff --cached --name-only | grep -qv '\.env$' \
  && echo "GATES GREEN"
```

## Reconciling tests when specs change

The vibe loop: the user edits ROUTE.md / COMPONENTS.md. On each cycle:
1. **Diff** the spec against current Blade + tests.
2. For each **added** route/component → create the Blade file + its HTTP (or browser, if key) test → status `⏳` → `✅` once passing.
3. For each **removed** route/component → delete the Blade file + its test; clean up references in layouts/templates.
4. For each **renamed** → move the Blade file + rename the test; update `@include`/`<x-…>` usages.
5. Run the gate matrix for the affected steps; don't advance until green.

This keeps the two spec files as the single source of truth — code and tests follow them, not the reverse.
