# blade-components

## Table of Contents
1. [Component anatomy](#component-anatomy)
2. [Layouts, partials, components, forms](#layouts-partials-components-forms)
3. [View models / composers](#view-models--composers)
4. [Mapping COMPONENTS.md rows to files](#mapping-componentsmd-rows-to-files)

## Component anatomy

A Sage Blade component is a `.blade.php` file. Anonymous class components live under `resources/views/components/`:

```blade
{{-- resources/views/components/hero.blade.php --}}
@props(['title', 'subtitle', 'cta' => null])

<section {{ $attributes->merge(['class' => 'hero']) }}>
  <h1 class="hero__title">{{ $title }}</h1>
  @if ($subtitle)<p class="hero__subtitle">{{ $subtitle }}</p>@endisset
  @isset($cta)<a href="{{ $cta['url'] }}" class="btn btn--primary">{{ $cta['label'] }}</a>@endisset
</section>
```

Use it anywhere:
```blade
<x-hero :title="__('Welcome')" :subtitle="__('We build things')" :cta="['url' => '/about', 'label' => __('Learn more')]" />
```

Classes (Tailwind tokens, not raw values) come from MASTER.md — see [theme-design/references/tailwind-tokens.md](../../theme-design/references/tailwind-tokens.md).

## Layouts, partials, components, forms

These map 1:1 to the COMPONENTS.md `type` column:

| Type | Directory | Purpose |
|---|---|---|
| `layout` | `resources/views/layouts/` | base page wrapper (header/footer slot) — used via `<x-layouts.app>` |
| `partial` | `resources/views/partials/` | reusable page chunks (`@include` or `<x-partials.nav>`) |
| `component` | `resources/views/components/` | self-contained UI with props (`<x-hero>`) |
| `form` | `resources/views/forms/` | form markup, often wired to a handler/CF7/Acorn form |

Convention: each component is one file, one responsibility, named in kebab-case matching the COMPONENTS.md `name`.

## View models / composers

When a component needs derived data (not passed as props), use an Acorn view composer or view model rather than a WP query inside Blade:

```php
// app/View/Composers/RecentPosts.php
namespace App\View\Composers;
use Roots\Acorn\View\Composer;

class RecentPosts extends Composer {
    protected static $views = ['front-page'];
    public function with(): array {
        return ['recent' => get_posts(['numberposts' => 3])];
    }
}
```

Now `front-page.blade.php` has `$recent` available without a query in the template. Keeps Blade clean and testable.

## Mapping COMPONENTS.md rows to files

Each COMPONENTS.md entry → one Blade file at the path implied by its type + name:

| COMPONENTS.md row | File |
|---|---|
| `Hero` (component) | `resources/views/components/hero.blade.php` |
| `PostCard` (partial) | `resources/views/partials/post-card.blade.php` |
| `Header` (layout) | `resources/views/layouts/header.blade.php` (or part of `layouts/app.blade.php`) |
| `ContactForm` (form) | `resources/views/forms/contact-form.blade.php` |

When the user edits COMPONENTS.md (adds/renames/removes), reconcile the Blade files and the references in the layouts/templates that use them. Keep COMPONENTS.md and `resources/views/` in sync — every component row resolves to exactly one file.
