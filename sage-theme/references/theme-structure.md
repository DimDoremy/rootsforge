# theme-structure

## Table of Contents
1. [Sage theme directory layout](#sage-theme-directory-layout)
2. [Template hierarchy in Sage](#template-hierarchy-in-sage)
3. [Mapping ROUTE.md rows to files](#mapping-routemd-rows-to-files)

## Sage theme directory layout

```
web/app/themes/<theme>/
├── app/                       # theme PHP (Acorn-powered)
│   ├── Providers/             # service providers
│   ├── View/                  # view models / composers
│   ├── filters.php            # theme filters
│   └── setup.php              # theme setup (image sizes, supports, etc.)
├── resources/                 # source assets + views
│   ├── css/                   # stylesheets (Tailwind entry)
│   ├── fonts/
│   ├── images/
│   ├── js/                    # scripts
│   └── views/
│       ├── components/        # reusable Blade components  ← COMPONENTS.md "component"
│       ├── forms/             # form Blade templates       ← COMPONENTS.md "form"
│       ├── layouts/           # base layout templates      ← COMPONENTS.md "layout"
│       └── partials/          # partial Blade templates    ← COMPONENTS.md "partial"
├── public/                    # built assets (never edit)
├── vendor/                    # composer packages (never edit)
├── composer.json              # theme autoload
├── functions.php              # bootloader (don't add logic here)
├── index.php                  # template wrapper
├── package.json               # node deps + scripts
├── style.css                  # theme meta
└── vite.config.js             # Vite config
```

## Template hierarchy in Sage

Sage uses Blade + a template-wrapper pattern. WP's template hierarchy still drives *which* template loads, but each renders as Blade:

| WP template | Sage Blade file |
|---|---|
| Front page | `resources/views/front-page.blade.php` |
| Static page | `resources/views/page.blade.php` (or `page-{slug}.blade.php`) |
| Post archive | `resources/views/archive.blade.php` (or `archive-{post-type}.blade.php`) |
| Single post | `resources/views/single.blade.php` (or `single-{post-type}.blade.php`) |
| Search | `resources/views/search.blade.php` |
| 404 | `resources/views/404.blade.php` |

A Blade layout (e.g. `resources/views/layouts/app.blade.php`) wraps them via `@extends` / `<x-layouts.app>`.

## Mapping ROUTE.md rows to files

Each ROUTE.md row → exactly one Blade template + a route/template association:

| ROUTE.md row | Action |
|---|---|
| `/` Home → `front-page.blade.php` | create `resources/views/front-page.blade.php` |
| `/about` → `page-about.blade.php` | create `resources/views/page-about.blade.php` |
| `/blog` → `archive-post.blade.php` | create `resources/views/archive-post.blade.php` |
| `/blog/{slug}` → `single.blade.php` | create `resources/views/single.blade.php` |

When the user edits ROUTE.md (adds/removes a route), reconcile: create the new Blade file, or delete the orphaned one. Keep ROUTE.md and the `resources/views/` set in sync.
