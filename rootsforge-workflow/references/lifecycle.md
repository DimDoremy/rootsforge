# lifecycle

## Table of Contents
1. [The nine stages in detail](#the-nine-stages-in-detail)
2. [ROUTE.md generation rules](#routemd-generation-rules)
3. [COMPONENTS.md generation rules](#componentsmd-generation-rules)
4. [The vibe-engineering loop](#the-vibe-engineering-loop)

## The nine stages in detail

### 1. Ask (问需求)
Use `AskUserQuestion` to settle, one topic at a time:
- **Site type**: blog / corporate / e-commerce / portfolio / documentation / community / custom.
- **Pages needed**: home, about, services, blog (list + single), contact, product/shop, etc.
- **Features**: search, auth, forms, i18n, e-commerce, multilingual, RSS.
- **Audience & locale**: primary language(s), locales.
Do not start scaffolding until pages + features are agreed.

### 2. Scaffold (起项目)
`composer create-project roots/bedrock <dir>` (see [bedrock-acorn/references/scaffolding.md](../../bedrock-acorn/references/scaffolding.md)). Then `.env` (`WP_HOME`, DB creds), `composer install`, install Sage into `web/app/themes/<theme>`.

### 3. Storage (存储选型)
Ask server specs (vCPU / RAM / disk type & size / existing services / expected concurrency). Feed into the [storage-tiers](../../storage-tiers/SKILL.md) decision table. **Present the recommendation, let the user confirm** — never auto-decide storage. Configure via Bedrock `.env` + WP config.

### 4. Design (设计问卷)
Run the [theme-design](../../theme-design/SKILL.md) questionnaire sub-flow: ask product type / tone / palette / typography / dark mode / density → invoke `ui-ux-pro-max --design-system --persist` → produces `design-system/MASTER.md` (+ `pages/` overrides) in the project. Bridge tokens into Sage: `tailwind.config.js` + `resources/css/` variables + Blade layout structure.

### 5. Spec (生成规约)
Generate `ROUTE.md` + `COMPONENTS.md` into the **Bedrock project root** (rules below). These are the contract.

### 6. Build (实现)
For each row in ROUTE.md: create the Sage Blade template + register the route/template. For each component in COMPONENTS.md: create the Blade component/partial. Wire data sources (WP query / custom post type / Acorn service).

### 7. Test (测试闸)
Per-step: HTTP test for **every** route (status, key content, auth); browser test for **key pages** only (home, forms, checkout, navigation, responsive breakpoints). See [testing-gates](../../testing-gates/SKILL.md).

### 8. Quality (质量闸)
Pre-commit: `wp test` (Pest) green, `npm run build` (Vite) passes, no debug leftovers (`dd`, `var_dump`, `console.log`), `.env` not committed, changes reversible. See [testing-gates/references/per-step-gates.md](../../testing-gates/references/per-step-gates.md).

### 9. Deploy (部署)
Roots ships [Trellis](https://roots.io/trellis/) for Ansible-based deploys; alternatively the user's existing CI/CD. Out of scope to mandate — document the chosen path in the project.

## ROUTE.md generation rules

Generate a markdown table at `<bedrock-root>/ROUTE.md`:

```markdown
# Route table

| Path | Page | Sage template | Data source | HTTP test | Notes |
|---|---|---|---|---|---|
| `/` | Home | front-page.blade.php | WP main query | ✅ | hero + latest 3 posts |
| `/about` | About | page-about.blade.php | static page | ✅ | |
| `/blog` | Post list | archive-post.blade.php | WP query (paged) | ✅ | 9 per page |
| `/blog/{slug}` | Single post | single.blade.php | WP query | ✅ | |
| `/contact` | Contact | page-contact.blade.php | CF7 / Acorn form | ✅ | browser-tested form |
```

- One row per route. Cover every page from stage 1.
- `Sage template` = the Blade file under `resources/views/`.
- `HTTP test` = ✅ once the Pest HTTP test exists (stage 7); otherwise ⏳.
- User edits this file to add/remove/rename routes → agent reconciles.

## COMPONENTS.md generation rules

Generate a markdown file at `<bedrock-root>/COMPONENTS.md`, grouped by page:

```markdown
# Component table

## Home
- **Hero** (component) — props: title, subtitle, cta — token: hero-gradient — reused: landing — test: browser
- **PostCard** (partial) — props: post — token: card-surface — reused: blog, home — test: http

## Layout (all pages)
- **Header** (layout) — props: nav, logo — token: nav-bar — test: browser
- **Footer** (layout) — props: columns — token: footer-surface — test: http

## Contact
- **ContactForm** (form) — props: fields — token: form-input — test: browser
```

- Type ∈ `layout` / `partial` / `component` / `form`.
- `token` = the design token from `design-system/MASTER.md` this component uses.
- `reused` = other pages this component appears on.
- `test` = `http` or `browser` (which gate covers it).
- User edits this file to add/remove components → agent reconciles Blade + tests.

## The vibe-engineering loop

```
user edits ROUTE.md / COMPONENTS.md
   → agent diffs against current Sage implementation
   → adds/removes routes & components in Blade
   → adds/removes matching HTTP/browser tests
   → runs test gates
   → commits
   → (repeat)
```

The two md files are the single source of truth for "what the site is". Code follows them, not the other way around. Re-read them at the start of every build cycle.
