---
name: bedrock-acorn
description: Use when scaffolding a Bedrock project or wiring Acorn service providers and wp-packages. Owns the project structure, composer-based deps, environment config, and the Laravel-in-WordPress layer.
---

# bedrock-acorn

## Overview

Owns the **project shell**: the Bedrock folder structure, Composer-managed dependencies, environment config, and Acorn — the package that brings Laravel's container, service providers, and Blade into WordPress. This skill is where a new site begins (`composer create-project roots/bedrock`).

It does **not** own theme code (→ sage-theme), design (→ theme-design), storage choice (→ storage-tiers), or tests (→ testing-gates).

## How this skill relates to other layers

- *The Sage theme* lives under `web/app/themes/<theme>/` → [sage-theme](../sage-theme/SKILL.md)
- *Design tokens* feed the theme's CSS → [theme-design](../theme-design/SKILL.md)
- *DB/cache `.env` vars* are chosen by → [storage-tiers](../storage-tiers/SKILL.md)
- *Testing the project shell* (boot, providers) → [testing-gates](../testing-gates/SKILL.md)

## Stack baseline

- **PHP 8.3+**, Composer 2
- **Bedrock** (latest) — `web/` document root, `config/environments/` env-specific config
- **Acorn 3.x** — `roots/acorn ^3.0`, Laravel container + Blade + service providers
- **wp-packages.org** ecosystem packages (Logistics, etc.) via Composer

## Quick reference

| Want to… | Read |
|---|---|
| Scaffold a new Bedrock project | [references/scaffolding.md](references/scaffolding.md) |
| Understand the folder layout | [references/project-structure.md](references/project-structure.md) |
| Add / wire an Acorn service provider | [references/acorn-providers.md](references/acorn-providers.md) |
| Pick a wp-packages.org package | [references/wp-packages.md](references/wp-packages.md) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Editing `web/wp/` (WordPress core) | Never — it's Composer-managed; config goes in `config/application.php` |
| Putting DB host as `127.0.0.1` in container | Use the service name inside compose; `127.0.0.1` is host-tools only (see storage-tiers) |
| `composer require roots/acorn ^3.0` without `-W` | Acorn pulls Laravel deps — always use `-W` (`--with-all-dependencies`) |
| Defining env logic in `wp-config.php` | Bedrock has no editable `wp-config.php` at root; use `config/environments/<env>.php` |
| Forgetting to set `WP_ENVIRONMENT_TYPE` | Set in env config (`development` / `staging` / `production`) |
