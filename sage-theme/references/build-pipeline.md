# build-pipeline

## Table of Contents
1. [Commands](#commands)
2. [Vite + asset loading](#vite--asset-loading)
3. [Tailwind configuration](#tailwind-configuration)
4. [Pre-commit build check](#pre-commit-build-check)

## Commands

From the theme dir (`web/app/themes/<theme>/`):

```bash
npm install        # first time
npm run dev        # dev: HMR, hot reload during step 6 (Build)
npm run build      # production build → public/  (run before commit/deploy)
```

Always `npm run dev` while implementing pages so changes reflect instantly. Run `npm run build` as a pre-commit gate (see [testing-gates/references/per-step-gates.md](../../testing-gates/references/per-step-gates.md)) — never commit while only `dev` artifacts exist.

## Vite + asset loading

Sage's Vite config (`vite.config.js`) handles entry CSS/JS and exposes them via Acorn's asset loader. In Blade, you don't hardcode `<link>`/`<script>` to built files — use Sage's directives:

```blade
{{-- in layouts/app.blade.php <head> --}}
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

This injects the correct hashed URLs from the manifest. For images/fonts, place under `resources/images/`, `resources/fonts/` and reference via Vite.

Hot reload: `npm run dev` starts the Vite dev server; Sage auto-detects HMR when `WP_ENVIRONMENT_TYPE=development`. Don't edit `public/` — it's generated.

## Tailwind configuration

`tailwind.config.js` lives in the theme. Crucial: **design tokens from `design-system/MASTER.md` land here** (see [theme-design/references/tailwind-tokens.md](../../theme-design/references/tailwind-tokens.md)):

```js
// tailwind.config.js (excerpt)
export default {
  content: ['./resources/views/**/*.{blade.php}', './resources/js/**/*.{js}'],
  theme: {
    extend: {
      colors: {
        // ← from design-system/MASTER.md
        brand: { DEFAULT: '#…', … },
        surface: 'var(--color-surface)',
      },
      fontFamily: {
        // ← from MASTER.md font pairing
        sans: ['Inter', 'ui-sans-serif', 'system-ui'],
        display: ['Playfair Display', 'serif'],
      },
      borderRadius: { /* ← MASTER.md radius scale */ },
      boxShadow:     { /* ← MASTER.md shadow scale */ },
    },
  },
};
```

Token flow is one-way: **MASTER.md → tailwind.config.js + `resources/css/` CSS variables → Blade classes**. Never hardcode hex in Blade.

## Pre-commit build check

Before committing theme work:
```bash
cd web/app/themes/<theme>
npm run build         # must succeed
git status public/    # built assets should be regenerated (commit them)
```
A failing build = quality gate failure; fix before committing.
