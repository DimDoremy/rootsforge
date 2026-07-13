---
name: storage-tiers
description: Use when choosing the storage and cache stack for the WordPress site based on target server specs. Owns the decision matrix (MariaDB+Redis/Valkey vs lighter options) and the Bedrock .env wiring, with the user confirming the final choice.
---

# storage-tiers

## Overview

Owns the **storage/cache decision**: given the target server's specs (vCPU/RAM/disk/existing services/concurrency), recommend a DB + cache combination, then let the user confirm. WordPress + Bedrock is the consumer; this skill decides *which* DB and *whether* a cache layer (Redis/Valkey) earns its keep, and wires it into `.env`.

It does **not** own the project structure (→ bedrock-acorn), the theme (→ sage-theme), or tests (→ testing-gates).

## The decision (always: ask specs → recommend → user confirms)

1. **Ask** the user for server specs (one `AskUserQuestion` or a short exchange): vCPU count, RAM, disk type & size, existing services (managed DB? Redis already running?), expected concurrency.
2. **Recommend** from the [decision matrix](references/decision-matrix.md).
3. **User confirms** — never auto-decide. Present 1 recommended + the rationale; let them override.
4. **Wire** the choice into Bedrock `.env` (`DB_*`, cache/object-cache dropin).

## Tier summary (detail in references)

| Specs | Recommendation |
|---|---|
| <2GB RAM, single low-traffic site | SQLite or MySQL single + WP file cache → [sqlite-light.md](references/sqlite-light.md) |
| 2–8GB RAM, typical site | MariaDB single (WP default-ish) |
| >8GB RAM or medium-high concurrency | MariaDB + **Redis/Valkey** (object cache + page cache) → [mariadb-redis.md](references/mariadb-redis.md) |
| >16GB / multi-site / high concurrency | MariaDB primary+replica + Redis/Valkey + object storage for media → [scaling.md](references/scaling.md) |

## How this skill relates to other layers

- *Where `.env` and config live* → [bedrock-acorn/references/project-structure.md](../bedrock-acorn/references/project-structure.md)
- *Container-vs-host DB address rule* → [references/decision-matrix.md](references/decision-matrix.md) (container uses service name; host tools use `127.0.0.1`)
- *Testing DB-backed pages* → [testing-gates](../testing-gates/SKILL.md)

## Quick reference

| Want to… | Read |
|---|---|
| Decide storage from specs | [references/decision-matrix.md](references/decision-matrix.md) |
| Configure MariaDB + Redis/Valkey | [references/mariadb-redis.md](references/mariadb-redis.md) |
| Low-RAM / SQLite path | [references/sqlite-light.md](references/sqlite-light.md) |
| Scale out | [references/scaling.md](references/scaling.md) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Defaulting to Redis "just in case" | Only add cache when specs/concurrency justify it (matrix) |
| `127.0.0.1` in container `DB_HOST` | Use the compose service name inside containers; `127.0.0.1` is host tools only |
| Deciding storage without asking specs | Always ask → recommend → user confirms |
| Forgetting the test DB | Pest WP tests need their own DB + `site_url` (see testing-gates) |
| Media on local disk at scale | Move to object storage (S3/R2) via `scaling.md` |
