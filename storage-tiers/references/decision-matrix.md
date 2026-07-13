# decision-matrix

## Table of Contents
1. [Inputs to ask](#inputs-to-ask)
2. [Decision matrix](#decision-matrix)
3. [Container vs host DB address (the rule)](#container-vs-host-db-address-the-rule)
4. [Presenting the recommendation](#presenting-the-recommendation)

## Inputs to ask

Ask the user (one `AskUserQuestion` with the key axes, or a short exchange):

| Input | Why it matters |
|---|---|
| **vCPU count** | parallelism; replica/object-store viability |
| **RAM (GB)** | the primary axis for cache vs no-cache |
| **Disk type & size** | NVMe vs SSD vs HDD; media storage headroom |
| **Existing services** | managed DB? Redis/Valkey already up? Don't double-provision |
| **Expected concurrency** | the real driver for a cache layer |
| **Multi-site?** | Multisite / several WP installs → replica + shared cache |

## Decision matrix

Pick the first row whose condition matches. These are **defaults to recommend** — the user can override.

| Condition (first match) | DB | Cache | Media | Reference |
|---|---|---|---|---|
| RAM < 2GB OR single tiny low-traffic site | SQLite (or MySQL single) | WP file cache (none extra) | local disk | [sqlite-light.md](sqlite-light.md) |
| RAM 2–8GB, typical site | MariaDB single | none (or minimal) | local disk | this page |
| RAM > 8GB OR medium-high concurrency | MariaDB single | **Redis/Valkey** (object + page cache) | local disk | [mariadb-redis.md](mariadb-redis.md) |
| RAM > 16GB OR multi-site OR high concurrency | MariaDB primary + replica | Redis/Valkey | object storage (S3/R2) | [scaling.md](scaling.md) |

Rationale by tier:
- **No cache layer** when RAM is tight or traffic is low — Redis competes for scarce RAM and adds a moving part.
- **Redis/Valkey** earns its keep once RAM ≥ ~8GB **or** concurrency is medium-high — WP object cache + page cache give the biggest perceived speedup.
- **Replica + object storage** only at scale or multi-site — operational cost, only when justified.

## Container vs host DB address (the rule)

> Inside a container, `127.0.0.1` is that container's loopback — never the host's, never another service's.

| Perspective | DB host |
|---|---|
| WP/Bedrock app (inside compose) | **service name** (e.g. `db` / `mariadb`) + port |
| Host-side tools (`mysql`, GUI) | **`127.0.0.1`** on the published port (dev only) |

So `DB_HOST` in Bedrock `.env` (read by the app in-container) uses the **service name**. Document in README that host tools use `127.0.0.1`. Never put `127.0.0.1` in `DB_HOST` for a containerized app.

## Presenting the recommendation

When you have the specs, present **one** recommendation + rationale, and ask the user to confirm or override:

```
Specs you gave: 2 vCPU / 4GB RAM / 40GB SSD / no existing cache / low-medium traffic
Recommendation: MariaDB single, no cache layer (Redis not yet justified — would compete for limited RAM).
   DB_HOST=mariadb  DB_NAME=…  (in .env)
Confirm, or tell me to add Redis/Valkey anyway?
```

Only after the user confirms, wire the `.env` (next references). This respects "用户提供性能 → 选型" without auto-deciding.
