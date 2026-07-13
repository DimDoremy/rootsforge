---
name: rootsforge-workflow
description: Use when building or extending a WordPress site with the Roots stack (Bedrock + Acorn + Sage). Orchestrates the full build lifecycle and generates the route/component specs (ROUTE.md, COMPONENTS.md) the user edits to drive the build.
---

# rootsforge-workflow

## Overview

This skill is the **orchestrator** for building WordPress sites with the Roots stack. It sequences the build lifecycle, generates the two spec files the user drives the build with, and injects project-specific gates — deferring the *how* to the other five skills.

It is the entry point: when a user says "build me a WordPress site", this skill runs. It does not own any concrete mechanism (project structure, theme code, design, storage, tests) — those live in the sibling skills.

## How this skill relates to other layers

This skill owns the **map and the routing**. Deference rules:

- *Project structure, Acorn providers, wp-packages, scaffolding* → [bedrock-acorn](../bedrock-acorn/SKILL.md)
- *Sage theme: Blade components, layouts, Vite, Tailwind* → [sage-theme](../sage-theme/SKILL.md)
- *Visual design: questionnaire + ui-ux-pro-max → Sage tokens* → [theme-design](../theme-design/SKILL.md)
- *Storage/cache choice from server specs* → [storage-tiers](../storage-tiers/SKILL.md)
- *Per-step Pest HTTP + browser tests* → [testing-gates](../testing-gates/SKILL.md)

When two layers could apply, prefer the more specific one. Full routing table: [references/skill-routing.md](references/skill-routing.md).

## The build lifecycle

```
1. 问需求 (Ask)       agent + user agree on site type, pages, features (AskUserQuestion)
2. 起项目 (Scaffold)  composer create-project roots/bedrock  → bedrock-acorn
3. 存储选型 (Storage) agent asks server specs → storage-tiers decision table → user confirms
4. 设计问卷 (Design)  theme-design questionnaire → ui-ux-pro-max --design-system --persist
                      → design-system/MASTER.md → Sage CSS tokens / Blade layouts
5. 生成规约 (Spec)    → ROUTE.md + COMPONENTS.md into project root (user-editable)
6. 实现 (Build)       implement routes/components from the two specs via Sage Blade
7. 测试闸 (Test)      per-step HTTP (every route) + Browser (key pages) → testing-gates
8. 质量闸 (Quality)   pre-commit checklist (tests green, build passes, no debug, reversible)
9. 部署 (Deploy)      Trellis or user's existing CI
```

Details + the spec-generation sub-flow: [references/lifecycle.md](references/lifecycle.md).

## The site-spec sub-flow (ROUTE.md + COMPONENTS.md)

After step 1 (Ask) and step 4 (Design), generate **two independent markdown files into the Bedrock project root**:

- **`ROUTE.md`** — the route table. Columns: path / page name / Sage Blade template / data source / HTTP test status / notes. One row per route (home, about, post list, single, archive, contact, custom, …).
- **`COMPONENTS.md`** — the component table, grouped by page. Each component: name / type (layout/partial/component/form) / input props / visual ref (ui-ux-pro-max token) / reused-on pages / test coverage.

**These two files are the source of truth the user drives.** The user manually edits them to add/remove routes or components; the agent then reconciles the Sage implementation and tests to match — the vibe-engineering loop. Generation rules + templates: [references/lifecycle.md](references/lifecycle.md).

## Quick reference

| Want to… | Read |
|---|---|
| See the full lifecycle + spec generation rules | [references/lifecycle.md](references/lifecycle.md) |
| Decide which skill owns a task | [references/skill-routing.md](references/skill-routing.md) |
| Scaffold a Bedrock project | [bedrock-acorn](../bedrock-acorn/SKILL.md) |
| Build the Sage theme | [sage-theme](../sage-theme/SKILL.md) |
| Decide the visual design | [theme-design](../theme-design/SKILL.md) |
| Pick storage from server specs | [storage-tiers](../storage-tiers/SKILL.md) |
| Write/run per-step tests | [testing-gates](../testing-gates/SKILL.md) |

## Common mistakes

| Mistake | Fix |
|---|---|
| Implementing pages before ROUTE.md/COMPONENTS.md exist | Always generate the two specs first; they are the contract the user edits |
| Asking only once, then building | The specs are user-editable — re-read them each build cycle; reconcile diffs |
| Picking storage without asking server specs | Ask specs first → storage-tiers decision table → user confirms |
| Skipping browser tests on key pages | testing-gates requires browser tests for home/forms/checkout/navigation |
| Editing WP core / vendor / web/wp | Never edit `web/wp`, `vendor/`, `node_modules/` — they're managed |
| Hardcoding design instead of from MASTER.md | Design tokens come from theme-design's design-system/MASTER.md into Tailwind |
