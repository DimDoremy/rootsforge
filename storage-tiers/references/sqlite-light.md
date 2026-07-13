# sqlite-light

## Table of Contents
1. [When this tier applies](#when-this-tier-applies)
2. [WordPress on SQLite (caveats)](#wordpress-on-sqlite-caveats)
3. [Recommended lightweight path](#recommended-lightweight-path)
4. [When to upgrade](#when-to-upgrade)

## When this tier applies

Per [decision-matrix.md](decision-matrix.md): RAM < 2GB **or** a single tiny, low-traffic site (personal blog, brochure site). Goal: minimize moving parts and RAM footprint.

## WordPress on SQLite (caveats)

WordPress core targets MySQL/MariaDB. SQLite support exists (via the `wp-sqlite-db` dropin / SQLite database integration plugin), and WP 6.x+ ships an optional SQLite integration. **But:**
- Some plugins assume MySQL-isms and break on SQLite.
- Concurrency on writes is limited (file-lock based) — fine for low-traffic read-heavy sites, bad the moment comments/WooCommerce spike.
- Backups = copy the `.sqlite` file (simple), but watch for unflushed WAL.

Use SQLite **only** when you accept these trade-offs for a genuinely tiny site. Otherwise MySQL single on a small instance is the safer "light" choice.

## Recommended lightweight path

For a truly tiny site where SQLite is acceptable:
1. Install the SQLite integration (dropin in `web/app/mu-plugins/` or the core plugin), point it at a file under `web/app/` (gitignored, backed up offsite).
2. **No cache service** — rely on WP's built-in object cache (in-process) + a simple page cache (file-based, e.g. WP Super Cache in "simple" mode) if the disk is fast (NVMe/SSD).
3. Keep PHP-FPM workers low (2–4) to match the tiny RAM.
4. Media on local disk (acceptable for a small site; monitor size).

For a small-but-not-tiny site (the more common "light" case), prefer **MySQL single + file page cache** over SQLite — fewer plugin-compat surprises, and MySQL is cheap on 2GB RAM.

```ini
# .env for MySQL-light (in-container service name)
DB_HOST=mysql
DB_NAME=wordpress
```

## When to upgrade

Move up a tier ([mariadb-redis.md](mariadb-redis.md)) when **any** of:
- RAM grows past ~8GB or you add a second service that could share a cache.
- Concurrency rises (concurrent logged-in users, WooCommerce, frequent writes).
- You hit SQLite write-lock errors or plugin incompatibilities.

The decision is reversible: the `.env` switch + a DB migration dump/restore is the whole move. Document the trigger that caused the upgrade so the next maintainer knows why Redis appeared.
