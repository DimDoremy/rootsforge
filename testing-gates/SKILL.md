---
name: testing-gates
description: Use when writing or running the per-step Pest tests for the WordPress site. Owns HTTP tests (every route) and browser tests (key pages), the WP-Pest setup, and the per-step gate matrix that defines done.
---

# testing-gates

## Overview

Owns **testing**: the Pest + WordPress setup, the HTTP test suite (one test per route — full coverage), the browser test suite (key pages only: home, forms, checkout, navigation), and the per-step gate matrix that defines when a build step is "done".

It does **not** own which routes/components exist (→ ROUTE.md/COMPONENTS.md), the theme code (→ sage-theme), or storage (→ storage-tiers).

## Scope (per requirement)

- **HTTP tests: full coverage** — every row in `ROUTE.md` gets a Pest HTTP test (status code, key content, auth gating).
- **Browser tests: key pages only** — Pest 4 native browser (Playwright/musl-Chromium, same as lerdrail) for home, forms, checkout, navigation, responsive breakpoints. Not every page.

## How this skill relates to other layers

- *What routes to test* → `ROUTE.md` (from [rootsforge-workflow](../rootsforge-workflow/SKILL.md))
- *What components to test* → `COMPONENTS.md`
- *Theme templates under test* → [sage-theme](../sage-theme/SKILL.md)
- *Test DB + site_url* → [references/pest-wp-setup.md](references/pest-wp-setup.md)

## Quick reference

| Want to… | Read |
|---|---|
| Set up Pest with WordPress (wp test setup, test DB, site_url) | [references/pest-wp-setup.md](references/pest-wp-setup.md) |
| Write an HTTP test for a route | [references/http-tests.md](references/http-tests.md) |
| Write a browser test for a key page | [references/browser-tests.md](references/browser-tests.md) |
| Know which test gate a build step needs | [references/per-step-gates.md](references/per-step-gates.md) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Skipping browser tests on key pages | Home/forms/checkout/navigation MUST have browser tests (key-pages rule) |
| HTTP-testing only the homepage | Every ROUTE.md row needs an HTTP test (full coverage) |
| Using the live DB for tests | Use a separate test DB + `site_url` (see pest-wp-setup) |
| Not running tests after editing ROUTE.md/COMPONENTS.md | Reconcile tests when the specs change (per-step-gates) |
| Browser tests that assert on brittle HTML | Assert behavior/state, not exact markup; resilient selectors |
