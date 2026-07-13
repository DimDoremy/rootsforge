# project-structure

## Table of Contents
1. [Bedrock layout](#bedrock-layout)
2. [Acorn within a theme](#acorn-within-a-theme)
3. [Where things go (decision table)](#where-things-go-decision-table)

## Bedrock layout

```
<project>/
├── composer.json             # → WP, plugins, deps versions
├── .env                      # → env vars (gitignored)
├── config/
│   ├── application.php       # → primary WP config (wp-config equivalent)
│   └── environments/
│       ├── development.php   # → dev-specific
│       └── staging.php       # → staging-specific
├── vendor/                   # → Composer packages (never edit)
└── web/                      # → document root
    ├── app/                  # → wp-content equivalent
    │   ├── mu-plugins/
    │   ├── plugins/
    │   ├── themes/<theme>/   # → your Sage theme lives here
    │   └── uploads/
    ├── wp-config.php         # → required by WP (never edit)
    ├── index.php             # → WP view bootstrapper
    └── wp/                   # → WP core (never edit)
```

**Hard rules:**
- `web/wp/`, `vendor/`, `node_modules/` — never edit; Composer/npm manages them.
- No editable `wp-config.php` at project root — config goes in `config/application.php` + `config/environments/*.php`.

## Acorn within a theme

With Sage installed, Acorn gives the theme a Laravel-shaped app directory:

```
web/app/themes/<theme>/
├── app/                      # → theme PHP (Acorn-powered)
│   ├── Providers/            # → service providers
│   └── View/                 # → view models
├── resources/                # → source assets + views
│   └── views/                # → Blade (compiled)
├── public/                   # → built assets (never edit)
└── vendor/                   # → composer packages (never edit)
```

Acorn's storage/cache (`cache/acorn/{app,framework,logs}/`) lives under `wp-content/cache/` (i.e. `web/app/cache/` in Bedrock).

## Where things go (decision table)

| You want to add… | It goes in… |
|---|---|
| A WP plugin | `web/app/plugins/<plugin>` (or `composer require wpackagist-plugin/<slug>`) |
| A must-use plugin | `web/app/mu-plugins/<plugin>` |
| A site-wide constant | `config/application.php` |
| An env-only value | `config/environments/<env>.php` + `.env` |
| A theme PHP class / provider | `web/app/themes/<theme>/app/` |
| A Blade view | `web/app/themes/<theme>/resources/views/` |
| A composer dependency | project-root `composer.json` (not the theme's, unless theme-local) |
| A Vite/Tailwind dep | the theme's `package.json` |

When a thing could go in either Bedrock-root or the theme: **Bedrock-root for WP/site-level**, **theme for presentation/logic tied to the design**. Route table + component table (ROUTE.md/COMPONENTS.md) describe the *what*; this table describes the *where*.
