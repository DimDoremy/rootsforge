# browser-tests

## Table of Contents
1. [Scope: key pages only](#scope-key-pages-only)
2. [Pest 4 native browser](#pest-4-native-browser)
3. [What to assert](#what-to-assert)
4. [Responsive checks](#responsive-checks)

## Scope: key pages only

Browser tests are **heavier** than HTTP tests (real browser, real JS). Per the requirement, run them for **key pages only**, not every route:

| Always browser-test | Why |
|---|---|
| **Home** | first impression; hero, nav, layout shift |
| **Forms** (contact, signup, checkout) | submit flow, validation, success feedback |
| **Checkout / cart** (if e-commerce) | money path; multi-step correctness |
| **Primary navigation** | menu opens/links, mobile toggle, active states |

Other pages rely on HTTP tests (full coverage) — browser is reserved where interaction/JS/layout really matters. This matches lerdrail's "browser via Pest 4 native browser testing" choice.

## Pest 4 native browser

Pest 4 ships native browser testing (Playwright-based; musl-Chromium in containers). Author specs as:

```php
// tests/Feature/Browser/ContactBrowserTest.php
it('submits the contact form and shows success', function () {
    browser()
        ->visit(home_url('/contact'))
        ->type('name', 'Ada')
        ->type('email', 'ada@example.test')
        ->type('message', 'Hello')
        ->press(__('Send'))
        ->waitForText(__('Thanks!'))
        ->assertSee(__('Thanks!'));
});
```

First run fetches/launches Chromium; ensure the environment has it (musl-Chromium build in containers, system Chromium on host). If unavailable, mark skipped-with-reason — don't let HTTP tests get blocked by missing browser infra.

## What to assert

Assert **behavior and visible state**, not exact HTML (brittle):
- ✅ `assertSee(__('Thanks!'))`, `waitForText`, `assertVisible('.nav__menu')`, form submit → success
- ❌ exact full-page HTML diff, pixel-perfect assertions

For forms, assert the **full loop**: empty submit → validation error; valid submit → success; required-field gating; error clarity (see ui-ux-pro-max `error-clarity`, `error-recovery`).

## Responsive checks

For key pages, assert at the breakpoints from the design system (e.g. 375 / 768 / 1024 / 1440):
```php
it('hides the desktop nav on mobile and shows the toggle', function () {
    browser()->viewport(375, 667)
        ->visit(home_url('/'))
        ->assertMissing('.nav__menu--desktop')
        ->assertPresent('.nav__toggle');
});
```

Cover: nav collapses to a toggle, no horizontal scroll, touch targets ≥44px, hero/CTA visible. Keep these to key pages — full-page responsive sweeps on every route is out of scope.
