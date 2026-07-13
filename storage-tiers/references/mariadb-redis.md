# mariadb-redis

## Table of Contents
1. [When this tier applies](#when-this-tier-applies)
2. [MariaDB wiring](#mariadb-wiring)
3. [Redis/Valkey object cache + page cache](#redisvalkey-object-cache--page-cache)
4. [Healthcheck & smoke test](#healthcheck--smoke-test)

## When this tier applies

Per [decision-matrix.md](decision-matrix.md): RAM > 8GB **or** medium-high concurrency. Two services (MariaDB + Redis/Valkey) alongside the WP/Bedrock app. Valkey is the Redis-fork continuation — either works for WP object cache.

## MariaDB wiring

Bedrock `.env` (app runs in-container, so host = service name):
```ini
DB_NAME=wordpress
DB_USER=wp
DB_PASSWORD=…
DB_HOST=mariadb          # ← service name, NOT 127.0.0.1
DB_PREFIX=wp_
```
Recommend `utf8mb4` collation (set via Bedrock `config/application.php` / the DB server's default). Reserve a separate test DB for Pest (see [testing-gates/references/pest-wp-setup.md](../../testing-gates/references/pest-wp-setup.md)).

## Redis/Valkey object cache + page cache

1. **Install a Redis object-cache dropin.** The Roots-friendly path is `composer require roots/wp-object-cache-redis` (or the community `rhubarbgroup/redis-cache`), then enable the dropin:
   ```bash
   wp redis enable
   wp redis status
   ```
2. **Connect to the cache service** (in-container service name):
   ```ini
   # .env (or the dropin's config)
   WP_REDIS_HOST=valkey        # or redis — the compose service name
   WP_REDIS_PORT=6379
   ```
3. **Page cache** — use a caching plugin compatible with Redis (e.g. Redis Cache Enabler, or WP Super Cache with the Redis backend) **only if** page-cache hit rate justifies it; object cache alone is often enough for logged-in/dynamic content. Don't stack multiple page caches.

Config order: object cache (dropin) → page cache (plugin) → CDN (edge). Each layer only if the previous is saturated.

## Healthcheck & smoke test

```bash
# DB reachable from the app container
wp db check

# object cache working
wp redis status             # status: connected
wp cache set smoketest ok
wp cache get smoketest      # → ok

# (optional) page cache hit
curl -I $WP_HOME            # look for the cache header on a second hit
```

If `wp redis status` fails: confirm `WP_REDIS_HOST` is the service name and the cache service is healthy (`redis-cli -h valkey ping` from inside the app container). Do **not** point `WP_REDIS_HOST` at `127.0.0.1` in a containerized app — see [decision-matrix.md](decision-matrix.md) networking rule.
