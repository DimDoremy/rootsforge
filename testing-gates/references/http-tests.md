# http-tests

## Table of Contents
1. [Coverage rule](#coverage-rule)
2. [Anatomy of a route HTTP test](#anatomy-of-a-route-http-test)
3. [Per-route test template](#per-route-test-template)
4. [Auth-gated routes](#auth-gated-routes)

## Coverage rule

**Every row in `ROUTE.md` gets exactly one Pest HTTP test.** This is the full-coverage half of the testing requirement. When the user edits ROUTE.md (adds/removes a route), reconcile the HTTP test files to match.

## Anatomy of a route HTTP test

An HTTP test asserts the route renders with the right status and the key content for that page — not the entire DOM (that's brittle; browser tests cover interaction).

```php
// tests/Feature/Http/HomeTest.php
it('shows the home page with hero and latest posts', function () {
    $this->get(home_url('/'))
        ->assertOk()
        ->assertSee(__('Welcome'))                 // hero title from COMPONENTS.md
        ->assertSee($this->latestPost()->post_title); // data source per ROUTE.md
});
```

Assert what ROUTE.md declares for the row: the page exists (200), its key content/data is present, and (if noted) the template is the declared one.

## Per-route test template

Map each ROUTE.md row to a test method by name. One file per logical group is fine; the rule is *one test per route*:

| ROUTE.md row | Test |
|---|---|
| `/` Home → front-page.blade.php | `it('shows the home page …')` |
| `/about` About → page-about.blade.php | `it('shows the about page …')` |
| `/blog` Post list → archive-post.blade.php | `it('lists paginated posts …')` |
| `/blog/{slug}` Single → single.blade.php | `it('shows a single post …')` |
| `/contact` Contact → page-contact.blade.php | `it('shows the contact form …')` (browser test asserts submit) |

When you add a row to ROUTE.md, add the matching test (status `⏳` until the test exists, then flip to `✅` in the spec).

## Auth-gated routes

For routes that require login/capability:
```php
it('blocks the member area for guests', function () {
    $this->get(home_url('/members'))->assertRedirect();   // or assertForbidden()
});

it('shows the member area to logged-in users', function () {
    $this->actingAs($this->makeUser())
        ->get(home_url('/members'))
        ->assertOk();
});
```

Assert both the *gated* (blocked) and *allowed* sides — the ROUTE.md `Notes` column should flag which routes are auth-gated so the test knows to cover both.
