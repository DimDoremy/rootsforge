# pest-wp-setup

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [wp test setup](#wp-test-setup)
3. [Test DB + site_url](#test-db--site_url)
4. [Pest config](#pest-config)
5. [Running](#running)

## Prerequisites

- **Pest 4.x** (same generation lerdrail uses; brings native browser testing).
- **wp-cli** with the test scaffolding available (`wp test`).
- A separate **test database** (never run tests against the dev/live DB).
- For browser tests: Playwright + a musl-Chromium build available in the environment.

## wp test setup

`wp test` scaffolds the WP-integration test bootstrap. In a Bedrock project, run from project root:

```bash
wp test setup
```

This creates the test config (`wp-tests` files) and a `tests/` directory (or the location your Bedrock/test plugin declares). In a Bedrock layout the bootstrap must point at `web/wp/` for WP core and at `web/wp/wp-includes`/`wp-admin` for the test factory — the scaffolder handles this when `WP_HOME`/`WP_PATH` are set.

Reference for the WP-Pest integration approach: Denis Žoljom's ["WordPress integration tests with Pest PHP"](https://madebydenis.com/wordpress-integration-tests-with-pest-php/) — the canonical walkthrough for `wp test setup` + Pest + `site_url`.

## Test DB + site_url

A dedicated test DB, distinct from dev:

```ini
# test env config (e.g. tests/.env or config/environments/testing.php)
WP_TESTS_DIR=…
WP_TESTS_DOMAIN=example.test
WP_TESTS_TITLE="Test"
WP_TESTS_DB_NAME=wordpress_test
WP_TESTS_DB_USER=…
WP_TESTS_DB_PASS=…
WP_TESTS_DB_HOST=mariadb        # ← service name in-container
```

`site_url` in tests must resolve to the test domain (`WP_HOME`). Hosts entry or a per-test override keeps requests off the live domain. The test DB is wiped/reseeded per run — that's expected.

## Pest config

`pest.php` (or `tests/Pest.php`) boots the WP test harness and brings in Pest's expectations:

```php
// tests/Pest.php (illustrative)
uses()
    ->extends(\Tests\TestCase::class)  // boots WP via the wp test bootstrap
    ->in('Feature', 'Unit');

// helpers...
function home_url(string $path = ''): string {
    return rtrim(env('WP_HOME'), '/') . '/' . ltrim($path, '/');
}
```

Keep HTTP tests under `tests/Feature/Http/` and browser tests under `tests/Feature/Browser/`.

## Running

```bash
wp test                 # run the whole suite (Pest)
wp test --filter=Home   # one test file/class
wp test --browser       # run only the browser subset (Pest 4 native browser)
```

Browser tests the first time will fetch/launch Chromium — ensure the environment allows it (musl-Chromium in containers, system Chromium on host). If browser infra is missing, the HTTP suite still runs; mark browser tests skipped-with-reason rather than letting them fail opaquely.
