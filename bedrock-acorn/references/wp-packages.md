# wp-packages

## Table of Contents
1. [What wp-packages.org is](#what-wp-packagesorg-is)
2. [Installing a package](#installing-a-package)
3. [Common packages](#common-packages)
4. [Choosing: plugin vs wp-package vs custom](#choosing-plugin-vs-wp-package-vs-custom)

## What wp-packages.org is

[wp-packages.org](https://wp-packages.org/) is the Roots ecosystem's directory of Composer-installable packages for WordPress — maintained by the Roots community, designed to fit Bedrock + Acorn. Packages are installed via Composer (not the WP admin plugin installer), so they're version-pinned and reproducible.

## Installing a package

From the **project root** (Bedrock), not the theme:
```bash
composer require <vendor>/<package>
```
For plugins distributed via wpackagist, the form is `wpackagist-plugin/<slug>`.

Some Roots packages are meant to be required by the **theme** (if they're presentation/build tooling) — check the package's README. When unsure, project-root for site-level, theme for presentation.

## Common packages

| Package | Purpose |
|---|---|
| `roots/acorn` | Laravel container + Blade in WP (already in Sage) |
| `log1x/...` family | various Roots-flavored helpers (navi, poi, sitemap, etc.) |
| `stoutlogic/acf-builder` | ACF field groups in code (when using ACF) |
| Roots nav builders | cleaner nav data to Blade |

> The catalog evolves — browse https://wp-packages.org/ for the current set. Prefer packages that are Acorn-aware (provide service providers / Blade integration) over raw plugins when building a Sage theme.

## Choosing: plugin vs wp-package vs custom

| Need | Choose |
|---|---|
| Standard WP feature (SEO, forms, caching) that has a Roots-friendly composer package | wp-package via composer |
| A widely-used plugin with no composer package | `wpackagist-plugin/<slug>` (Bedrock supports it) |
| Site-specific logic tied to your design/data | custom Sage Blade component + Acorn provider |
| Heavy feature better kept out of the theme (headless-ish) | custom mu-plugin under `web/app/mu-plugins/` |

Guideline: keep the **theme** for presentation; push **site behavior** into providers/mu-plugins or composer packages so the theme stays swappable. Anything you install should get a matching test entry in ROUTE.md/COMPONENTS.md.
