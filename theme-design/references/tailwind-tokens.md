# tailwind-tokens

## Table of Contents
1. [Token mapping table](#token-mapping-table)
2. [tailwind.config.js template](#tailwindconfigjs-template)
3. [CSS variables](#css-variables)
4. [Dark mode tokens](#dark-mode-tokens)

## Token mapping table

Read `design-system/MASTER.md`, extract each design token, map it into Tailwind's `theme.extend`:

| MASTER.md token | Tailwind key | Example |
|---|---|---|
| Primary / brand color | `colors.brand.DEFAULT` + shades | `brand: { DEFAULT: '#…', 50…950 }` |
| Surface / background | `colors.surface` | `surface: 'var(--color-surface)'` |
| Semantic (success/error/warn) | `colors.success/error/warning` | with icon/text, not color-only |
| Heading font | `fontFamily.display` | `['Playfair Display', 'serif']` |
| Body font | `fontFamily.sans` | `['Inter', 'ui-sans-serif', 'system-ui']` |
| Spacing scale | `spacing.*` (if non-default) | e.g. dense → smaller base |
| Border radius | `borderRadius` | `card: '12px'` |
| Shadow / elevation | `boxShadow` | `card: '0 4px 12px rgb(0 0 0 / .08)'` |
| Motion duration | `transitionDuration` | 150–300ms micro (per MASTER.md) |

## tailwind.config.js template

```js
// web/app/themes/<theme>/tailwind.config.js
export default {
  content: [
    './resources/views/**/*.{blade.php}',
    './resources/js/**/*.{js}',
  ],
  darkMode: 'class',  // or 'media' if MASTER.md uses auto dark mode
  theme: {
    extend: {
      colors: {
        brand: { DEFAULT: '#<from MASTER.md>', /* +shades */ },
        surface: 'var(--color-surface)',
        'on-surface': 'var(--color-on-surface)',
        success: 'var(--color-success)',
        error:   'var(--color-error)',
      },
      fontFamily: {
        display: ['<heading from MASTER.md>', 'serif'],
        sans:    ['<body from MASTER.md>', 'ui-sans-serif', 'system-ui'],
      },
      borderRadius: { card: '<from MASTER.md>' },
      boxShadow:     { card: '<from MASTER.md>' },
      transitionDuration: {
        micro: '200ms',  // MASTER.md motion tier
      },
    },
  },
};
```

## CSS variables

Mirror the tokens into `resources/css/app.css` so non-Tailwind CSS / inline styles share them:

```css
:root {
  --color-brand: #<…>;
  --color-surface: #<…>;
  --color-on-surface: #<…>;
  --color-success: #<…>;
  --color-error: #<…>;
  --font-display: '<heading>', serif;
  --radius-card: 12px;
  --shadow-card: 0 4px 12px rgb(0 0 0 / .08);
}
```

Then Blade uses only token classes / vars:
```blade
<section class="bg-surface rounded-card shadow-card">
  <h1 class="font-display text-on-surface">{{ $title }}</h1>
</section>
```
Never `style="color:#…"` or `class="text-[#123456]"`.

## Dark mode tokens

If MASTER.md / the questionnaire includes dark mode:
- Add `darkMode: 'class'` (toggle via `.dark` on `<html>`) or `'media'`.
- Define dark variants of each color token (desaturated/lighter, not inverted — see ui-ux-pro-max `color-dark-mode`):
  ```css
  .dark {
    --color-surface: #<dark surface>;
    --color-on-surface: #<dark on-surface>;
  }
  ```
- Test dark-mode contrast **independently** (≥4.5:1 body, ≥3:1 secondary) — don't assume light values work.
