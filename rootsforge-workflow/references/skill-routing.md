# skill-routing

## Table of Contents
1. [The six-way division of labor](#the-six-way-division-of-labor)
2. [Task → skill routing table](#task--skill-routing-table)
3. [Conflict-resolution rules](#conflict-resolution-rules)

## The six-way division of labor

```
rootsforge-workflow  → build lifecycle orchestration + ROUTE.md/COMPONENTS.md generation
bedrock-acorn        → project structure, Acorn/Laravel providers, wp-packages, scaffolding
sage-theme           → Sage theme: Blade components, layouts, Vite build, Tailwind
theme-design         → design questionnaire + ui-ux-pro-max bridge → Sage design tokens
storage-tiers        → storage/cache choice from server specs
testing-gates        → per-step Pest HTTP (all routes) + browser (key pages) tests
```

External layers (not in this pack) that cooperate:
- **ui-ux-pro-max** → design-system generation (invoked by theme-design)
- **superpowers** (if installed) → execution mechanics (brainstorm → plan → TDD → finish)
- **context7** (if available) → up-to-date Roots/Laravel/Blade docs

## Task → skill routing table

| Task | Skill | Tool / action |
|---|---|---|
| "Build me a WP site" | rootsforge-workflow | start lifecycle, generate specs |
| `composer create-project roots/bedrock` | bedrock-acorn | [scaffolding.md](../../bedrock-acorn/references/scaffolding.md) |
| Add Acorn service provider | bedrock-acorn | [acorn-providers.md](../../bedrock-acorn/references/acorn-providers.md) |
| Choose a wp-packages.org package | bedrock-acorn | [wp-packages.md](../../bedrock-acorn/references/wp-packages.md) |
| Understand Bedrock folder layout | bedrock-acorn | [project-structure.md](../../bedrock-acorn/references/project-structure.md) |
| Create a Blade layout/component | sage-theme | [blade-components.md](../../sage-theme/references/blade-components.md) |
| Sage theme structure | sage-theme | [theme-structure.md](../../sage-theme/references/theme-structure.md) |
| Vite build / HMR / Tailwind | sage-theme | [build-pipeline.md](../../sage-theme/references/build-pipeline.md) |
| Decide the visual design | theme-design | [design-questionnaire.md](../../theme-design/references/design-questionnaire.md) |
| Bridge ui-ux design → Sage | theme-design | [ui-ux-bridge.md](../../theme-design/references/ui-ux-bridge.md) |
| Design tokens → Tailwind | theme-design | [tailwind-tokens.md](../../theme-design/references/tailwind-tokens.md) |
| Pick DB/cache from server specs | storage-tiers | [decision-matrix.md](../../storage-tiers/references/decision-matrix.md) |
| Configure MariaDB + Redis/Valkey | storage-tiers | [mariadb-redis.md](../../storage-tiers/references/mariadb-redis.md) |
| Low-RAM SQLite path | storage-tiers | [sqlite-light.md](../../storage-tiers/references/sqlite-light.md) |
| Scale (multi-site / replica / object store) | storage-tiers | [scaling.md](../../storage-tiers/references/scaling.md) |
| Pest + WP test setup | testing-gates | [pest-wp-setup.md](../../testing-gates/references/pest-wp-setup.md) |
| HTTP test for a route | testing-gates | [http-tests.md](../../testing-gates/references/http-tests.md) |
| Browser test for a key page | testing-gates | [browser-tests.md](../../testing-gates/references/browser-tests.md) |
| Which test for which build step | testing-gates | [per-step-gates.md](../../testing-gates/references/per-step-gates.md) |

## Conflict-resolution rules

1. **Workflow vs specifics** — rootsforge-workflow decides *what* and *when*; the five specifics decide *how*. If a task is "do X", workflow routes it; if it's "how to do X", go to the specific skill.
2. **Design vs theme** — theme-design owns the *design system* (tokens, MASTER.md); sage-theme owns *implementing* components from those tokens. Design tokens flow design → theme, never the reverse.
3. **Storage vs project structure** — bedrock-acorn owns where things live; storage-tiers owns the DB/cache choice and its `.env` wiring. They cooperate on `.env`, storage-tiers leads the DB/cache vars.
4. **Testing vs everything** — testing-gates owns *how to test*; every other skill's output gets a matching test. "Is this done?" is answered by testing-gates' per-step gates.
5. When in doubt, the orchestrator (rootsforge-workflow) arbitrates.
