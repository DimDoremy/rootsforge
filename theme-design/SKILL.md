---
name: theme-design
description: Use when deciding the site's visual design. Runs a design questionnaire with the user, invokes ui-ux-pro-max to generate a design system, and lands it in the Sage theme as Tailwind tokens and Blade layouts.
---

# theme-design

## Overview

Owns the **visual design system**: what the site looks like. It runs a structured questionnaire with the user, invokes [`ui-ux-pro-max`](…) to generate a `design-system/MASTER.md` (+ page overrides), and bridges those design tokens into the Sage theme (Tailwind config + CSS variables + Blade layout structure).

It does **not** implement individual components (→ sage-theme) or own ROUTE.md/COMPONENTS.md (→ rootsforge-workflow). It produces the *design language* that sage-theme then implements.

## The questionnaire sub-flow

1. **Ask the user** (one topic per `AskUserQuestion` — see [references/design-questionnaire.md](references/design-questionnaire.md)):
   - product type (blog / corporate / e-commerce / portfolio / …)
   - tone (professional / playful / minimal / bold / …)
   - target audience + locale
   - brand color preference
   - typography leaning (serif/editorial vs sans/modern)
   - dark mode (yes/no/both)
   - density (spacious vs dense)
2. **Synthesize** a query string from the answers.
3. **Generate** the design system:
   ```bash
   python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "<project-name>"
   ```
   Produces `design-system/MASTER.md` (+ `design-system/pages/<page>.md` overrides for key pages).
4. **Bridge** MASTER.md → Sage: tokens into `tailwind.config.js` + `resources/css/` variables; style → Blade layout structure. See [references/ui-ux-bridge.md](references/ui-ux-bridge.md) + [references/tailwind-tokens.md](references/tailwind-tokens.md).

## How this skill relates to other layers

- *Implementing components from these tokens* → [sage-theme](../sage-theme/SKILL.md)
- *Project structure / theme dir* → [bedrock-acorn](../bedrock-acorn/SKILL.md)
- *Token consumer is* `tailwind.config.js` + `resources/css/` under the theme.

## Prerequisites

- `ui-ux-pro-max` skill installed in the host agent + `python3` available. If absent, fall back to a manual design decision (note the degraded path to the user).

## Quick reference

| Want to… | Read |
|---|---|
| Run the questionnaire (what to ask, how) | [references/design-questionnaire.md](references/design-questionnaire.md) |
| Bridge MASTER.md → Sage tokens | [references/ui-ux-bridge.md](references/ui-ux-bridge.md) |
| Map tokens → tailwind.config + CSS vars | [references/tailwind-tokens.md](references/tailwind-tokens.md) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Skipping the questionnaire, hardcoding a style | Always ask first; design follows user intent |
| ui-ux-pro-max unavailable, silently improvising | Tell the user (degraded path), then proceed manually |
| Hardcoding hex in Blade instead of tokens | Tokens flow MASTER.md → tailwind.config → Blade classes only |
| Not generating page overrides for key pages | Use `--page <name>` for home/landing/checkout that deviate from MASTER |
| Editing MASTER.md by hand after generation | Regenerate via ui-ux-pro-max; MASTER.md is generated, not hand-authored |
