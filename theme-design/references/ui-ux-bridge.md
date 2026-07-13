# ui-ux-bridge

## Table of Contents
1. [What ui-ux-pro-max produces](#what-ui-ux-pro-max-produces)
2. [The bridge: MASTER.md → Sage](#the-bridge-mastermd--sage)
3. [Page overrides (hierarchical retrieval)](#page-overrides-hierarchical-retrieval)
4. [Degraded path (no ui-ux-pro-max)](#degraded-path-no-ui-ux-pro-max)

## What ui-ux-pro-max produces

`--design-system --persist` writes into the project:
- `design-system/MASTER.md` — the **global source of truth**: pattern, style, colors, typography, effects, anti-patterns.
- `design-system/pages/<page>.md` — **per-page overrides** (only for pages where you passed `--page`).

`MASTER.md` contains design tokens: a color palette (with hex), a font pairing (headings + body), a spacing/radius/shadow scale, and style guidance (e.g. "minimalism", "glassmorphism"). It is **generated**, not hand-authored.

> Note: ui-ux-pro-max's stack list targets React Native / JavaFX / etc. — **not** Sage/Blade. So it gives design *guidance + tokens*, but no Sage-specific code. This skill bridges that gap.

## The bridge: MASTER.md → Sage

Three landing spots in the Sage theme (`web/app/themes/<theme>/`):

1. **`tailwind.config.js`** — colors, fonts, radius, shadow scales. See [tailwind-tokens.md](tailwind-tokens.md) for the exact mapping.
2. **`resources/css/app.css`** (or a `tokens.css`) — CSS custom properties mirroring the tokens, so non-Tailwind contexts ( Blade inline styles, third-party CSS) can use them:
   ```css
   :root {
     --color-brand: #…;       /* from MASTER.md */
     --color-surface: #…;
     --font-display: 'Playfair Display', serif;
     --radius-card: 12px;
     --shadow-card: 0 4px 12px rgb(0 0 0 / .08);
   }
   ```
3. **Blade layout structure** — MASTER.md's chosen style drives the layout skeleton (e.g. minimalism → single-column content-first `layouts/app.blade.php`; bento → grid layouts). The style guidance shapes *structure*, tokens shape *appearance*.

Token flow is strictly **MASTER.md → config/CSS → Blade classes**. Never reverse it; never hardcode tokens in Blade.

## Page overrides (hierarchical retrieval)

When implementing a specific page, check `design-system/pages/<page>.md` first:
1. If it exists, its rules **override** MASTER.md for that page.
2. If not, use MASTER.md exclusively.

Prompt pattern for the agent when building a page:
> "I am building the `[Page]` page. Read `design-system/MASTER.md`. Also check `design-system/pages/[page].md`. If the page file exists, prioritize its rules; else use MASTER.md. Now generate the Blade…"

This matches ui-ux-pro-max's intended hierarchical-retrieval design.

## Degraded path (no ui-ux-pro-max)

If `ui-ux-pro-max` is not installed or `python3` is missing:
1. **Tell the user** the design system can't be auto-generated (don't silently improvise).
2. Make design decisions manually from the questionnaire answers — pick a style (e.g. minimalism), a 2-color palette meeting 4.5:1 contrast, a font pairing (e.g. Inter + system), a radius/shadow scale.
3. Write a **hand-authored** `design-system/MASTER.md` capturing these decisions, so the token flow (MASTER.md → tailwind.config → Blade) still holds.
4. Note in the file header it was hand-authored due to missing ui-ux-pro-max.

The bridge (MASTER.md → Sage) is identical either way; only the *origin* of MASTER.md differs.
