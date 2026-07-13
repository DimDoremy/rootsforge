# scaffolding

## Table of Contents
1. [Create the Bedrock project](#create-the-bedrock-project)
2. [Environment config](#environment-config)
3. [Install Sage into the theme dir](#install-sage-into-the-theme-dir)
4. [First-run checks](#first-run-checks)

## Create the Bedrock project

```bash
composer create-project roots/bedrock <project-dir>
cd <project-dir>
```

This produces the Bedrock layout (see [project-structure.md](project-structure.md)). WordPress core lands in `web/wp/` (never edit it).

## Environment config

Copy the example env and fill it:

```bash
cp .env.example .env
```

Key variables:
```ini
WP_HOME=https://example.test
WP_ENVIRONMENT_TYPE=development
DB_NAME=wordpress
DB_USER=root
DB_PASSWORD=
DB_HOST=127.0.0.1   # ← host tools use 127.0.0.1; inside compose use the service name (see storage-tiers)
```

`WP_HOME` is the canonical site URL — the same one `site_url`/Pest tests use. Env-specific overrides live in `config/environments/{development,staging,production}.php`.

## Install Sage into the theme dir

```bash
cd web/app/themes
composer create-project roots/sage <theme-name>
cd <theme-name>
composer install
npm install
npm run build
```

Then activate the theme (WP admin, or `wp theme activate <theme-name>`). The theme now has Acorn + Blade + Vite. See [sage-theme](../../sage-theme/SKILL.md) for building it out.

## First-run checks

```bash
# 1. site responds
curl -I $WP_HOME          # expect 200

# 2. theme built assets exist
ls web/app/themes/<theme-name>/public/

# 3. Acorn boots (from theme dir)
wp acorn                  # should print Acorn console help

# 4. (later) tests — see testing-gates
```

At this point the project shell is alive: Bedrock structure, Acorn booted, Sage theme installed (empty). Next: choose storage ([storage-tiers](../../storage-tiers/SKILL.md)), then design ([theme-design](../../theme-design/SKILL.md)), then generate ROUTE.md/COMPONENTS.md ([rootsforge-workflow](../../rootsforge-workflow/SKILL.md)).
