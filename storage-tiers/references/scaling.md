# scaling

## Table of Contents
1. [When this tier applies](#when-this-tier-applies)
2. [MariaDB primary + replica](#mariadb-primary--replica)
3. [Object storage for media](#object-storage-for-media)
4. [CDN / edge cache](#cdn--edge-cache)

## When this tier applies

Per [decision-matrix.md](decision-matrix.md): RAM > 16GB **or** multi-site **or** high concurrency. Adds operational complexity — only when the previous tier (MariaDB + Redis/Valkey) is saturated.

## MariaDB primary + replica

- **Primary** handles writes; **replica(s)** serve reads. WP is read-heavy, so read offload helps most pages.
- Split reads in Bedrock via a DB read/write split (a dropin or plugin that respects a `DB_READ_HOST` vs `DB_HOST`).
- Keep the replica on the same low-latency network; async replication lag must stay well below page-render budget.
- Backups taken from a replica (no load on primary).

```ini
# .env (illustrative; the read-split mechanism dictates exact keys)
DB_HOST=mariadb-primary       # writes
DB_READ_HOST=mariadb-replica  # reads
```

## Object storage for media

Move `web/app/uploads/` off local disk to S3/R2/etc. (WordPress media offload). Benefits: unlimited media growth, backups handled by the object store, cheap egress via CDN.

- Composer-install a Roots-compatible offload (e.g. `humanmade/s3-uploads` or equivalent) — confirm Acorn/Bedrock compatibility before committing.
- Keep a local fallback dir for the offload's resized thumbnails during regeneration.
- Document the bucket + region in `.env` (gitignored) and IAM keys in secrets, never in repo.

## CDN / edge cache

Only once origin (MariaDB + Redis) is saturated:
- Edge cache (Cloudflare/Fastly/etc.) in front of `WP_HOME` for static + cacheable pages.
- Purge on publish/update (hook WP save_post → CDN purge by URL).
- The cache layers stack: **object cache (Redis) → page cache → CDN edge**. Add each only when the one below it is saturated; don't deploy all three on a site that doesn't need it.

## Operational guardrails

- Each added service = one more healthcheck + one more failure mode. Only add when justified; document the trigger.
- Reversibility: every scale change has a rollback path (e.g. read-split can be disabled by pointing reads back at primary).
- Multi-site: shared MariaDB + shared Redis + per-site prefixes + per-site object-storage buckets or prefixes.
