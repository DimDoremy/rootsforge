# design-questionnaire

## Table of Contents
1. [The questions](#the-questions)
2. [Asking via AskUserQuestion](#asking-via-askuserquestion)
3. [Synthesizing the ui-ux-pro-max query](#synthesizing-the-ui-ux-pro-max-query)

## The questions

Ask **one topic per `AskUserQuestion`** (don't batch into one giant prompt). Each shapes the design system:

| # | Topic | Example options |
|---|---|---|
| 1 | **Product type** | blog / corporate / e-commerce / portfolio / docs / community |
| 2 | **Tone** | professional / playful / minimal / bold / elegant / content-first |
| 3 | **Audience & locale** | (open) primary language(s), region, age group context |
| 4 | **Brand color** | (open or swatches) existing brand color, or "let design decide" |
| 5 | **Typography** | editorial (serif display) / modern (sans) / techy (mono accents) / let design decide |
| 6 | **Dark mode** | light only / dark only / both |
| 7 | **Density** | spacious (marketing) / standard / dense (dashboard) |

Optional dials (if the user wants fine control): `--variance`, `--motion`, `--density` (1–10) — see ui-ux-pro-max's Step 2c.

## Asking via AskUserQuestion

Use the tool with multiple-choice options (2–4 each). Example for tone:

```
question: "站点的设计调性偏好？"
header: "调性"
options:
  - { label: "专业沉稳", description: "企业/商务，中性配色，克制动效" }
  - { label: "极简留白", description: "content-first，大量留白，单色调" }
  - { label: "活泼鲜明", description: "高饱和配色，圆润，生动动效" }
  - { label: "优雅编辑", description: "serif 标题，杂志感排版" }
```

Keep one question per call; adapt follow-ups to the answer (e.g. if "dark only", skip light-palette questions). Do not start generating the design system until all core topics are answered.

## Synthesizing the ui-ux-pro-max query

Combine the answers into a single keyword query for `--design-system`:

```
<product type> <industry/context> <tone> <density keyword> <dark/light>
```

Examples:
- Blog, minimal tone, spacious, light → `"blog content-first minimal spacious light"`
- E-commerce, bold tone, dense, dark → `"ecommerce retail bold dense dark"`
- Corporate, professional, standard, light → `"corporate professional standard light"`

Then run (from the Bedrock project root, so `design-system/` lands there):
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "<project-name>"
```

For a key page that deviates from the global style (e.g. a bold landing hero vs. a calm blog), add `--page <name>`:
```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "<project>" --page landing
```

The result (`design-system/MASTER.md` + `design-system/pages/*.md`) is the input to [ui-ux-bridge.md](ui-ux-bridge.md).
