# acorn-providers

## Table of Contents
1. [What Acorn gives you](#what-acorn-gives-you)
2. [Creating a service provider](#creating-a-service-provider)
3. [Registering the provider](#registering-the-provider)
4. [When to use a provider vs a Blade component](#when-to-use-a-provider-vs-a-blade-component)

## What Acorn gives you

Acorn 3.x brings Laravel's plumbing into WordPress:
- **Service container** — dependency injection, bindings.
- **Service providers** — boot/register lifecycle hooks in `app/Providers/`.
- **Blade** — the templating engine used by Sage.
- **Console** — `wp acorn` (Artisan-equivalent commands).
- **Facades** (optional) — e.g. `Log::`, `View::`.

It runs *inside* WordPress, on the theme. WordPress hooks (`add_action`, `add_filter`) still work everywhere; Acorn sits on top for app-level structure.

Install/upgrade (project root):
```bash
composer require roots/acorn ^3.0 -W    # -W: pulls Laravel deps too
```

## Creating a service provider

A provider is where you bind things into the container, register configs, or hook into WP at the right lifecycle point.

```php
// web/app/themes/<theme>/app/Providers/ExampleServiceProvider.php
namespace App\Providers;

use Roots\Acorn\ServiceProvider;

class ExampleServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        // bind into the container
        $this->app->singleton('example', fn () => new \App\Services\ExampleService());
    }

    public function boot(): void
    {
        // WP hooks, view composers, etc.
        add_action('wp_enqueue_scripts', fn () => wp_enqueue_style('site', …));
    }
}
```

## Registering the provider

Sage's default `app/Providers/` is auto-discovered via its `composer.json` autoload + the theme's bootstrap. If you add a new provider that isn't auto-discovered, register it in the theme's `config/app.php` (create if absent):

```php
// web/app/themes/<theme>/config/app.php
return [
    'providers' => [
        \App\Providers\ExampleServiceProvider::class,
    ],
];
```

Run `wp acorn optimize` (or `wp acorn package:discover`) to (re)build the provider cache.

## When to use a provider vs a Blade component

| Need | Use |
|---|---|
| Bind a service / external API client into the container | provider (`register`) |
| Site-wide WP hook (enqueue, image sizes, theme supports) | provider (`boot`) or theme `setup.php` |
| Share data with a view across many templates | provider + view composer |
| Render a reusable UI piece | Blade component (see [sage-theme](../../sage-theme/references/blade-components.md)) |
| One-off page data fetch | view model or controller-like helper in `app/` |

Rule: **providers own cross-cutting wiring; Blade owns presentation.** If it's "how the app behaves", provider. If it's "how a thing looks", Blade.
