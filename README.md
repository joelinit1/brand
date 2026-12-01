# joelinit1/brand

The single source of truth for the **jma.events** and **registration.space** brands: logos, icons, favicons, Onest fonts, design tokens and Blade components, synced into Laravel apps with one Artisan command.

| Brand | Mark | Primary | Guide |
|---|---|---|---|
| `jma-events` | J | Electric blue `#2F5BFF` | [brands/jma-events/BRAND.md](brands/jma-events/BRAND.md) |
| `registration-space` | r | Violet `#6D4AFF` | [brands/registration-space/BRAND.md](brands/registration-space/BRAND.md) |

## Adding a brand to an app

The package is a **development dependency**. `brand:sync` copies everything into the app and those files are committed, so production servers never need access to this private repo.

**1. Point Composer at this repo** (once per app), in `composer.json`:

```json
"repositories": [
    { "type": "vcs", "url": "https://github.com/joelinit1/brand" }
]
```

**2. Install it and sync a brand:**

```bash
composer require --dev joelinit1/brand
php artisan brand:sync registration-space   # or jma-events
```

**3. Wire it up** (once per app):

- Put `<x-brand.favicons />` inside your layout's `<head>`.
- Import the CSS: `@import './brand.css';` in `resources/css/app.css`. On Tailwind v4, this also gives you `bg-brand`, `text-ink`, `bg-brand-50…950` and `font-sans` set to Onest. On Tailwind v3, add `require('./tailwind.brand.preset.js')` to `presets` in `tailwind.config.js`.
- Use `<x-brand.logo />` and `<x-brand.icon />` in your views.
- For Filament panels, set the colour, font, logos, favicon and the aurora login background in the PanelProvider. See `brands/<brand>/tokens/filament-panel.php`.

## What `brand:sync` writes

| Path | Contents |
|---|---|
| `public/brand/` | Logos, icons, PNGs, fonts, tokens, `BRAND.md`, and `brand.json` (which brand and package version) |
| `public/favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `android-chrome-*.png`, `maskable-512.png`, `site.webmanifest` | Favicons. Existing `favicon-16x16.png`, `favicon-32x32.png`, `android-chrome-192x192.png` and `android-chrome-512x512.png` are refreshed too. It asks before overwriting changed files; `--force` skips the questions |
| `resources/css/brand.css` | Onest `@font-face` rules, CSS variables, and the Tailwind v4 `@theme` when the app uses v4 |
| `tailwind.brand.preset.js` | Only for Tailwind v3 apps |
| `resources/views/components/brand/` | `logo`, `icon`, `favicons` and `auth-aurora` Blade components |
| `app/Brand/` | Only with `--client-branding` (or once an app has it): `ClientBranding`, `ClientFavicon`, `ApplyClientBranding` and `HasClientBranding`. See [Client branding](#client-branding-white-label-panels) |

Don't edit the synced files by hand: change this repo and re-sync.

### Blade components

```blade
<x-brand.logo />                                   {{-- horizontal, colour, 2rem tall --}}
<x-brand.logo layout="stacked" tone="reversed" height="6rem" />
<x-brand.logo layout="wordmark" tone="mono-black" />
<x-brand.icon size="48" />                         {{-- 32 and below automatically use the small-size cut --}}
<x-brand.favicons />
<x-brand.auth-aurora />                             {{-- Filament auth background; :environment="false" hides the badge --}}
```

### Filament login background

`<x-brand.auth-aurora />` gives every Filament auth page (login, password reset, email verification) the same background: the brand ink colour with two slow glows in the primary and accent colours, and nothing else. The panel's own logo on the card is the only branding. Off production, it shows the app environment and `APP_NAME` in a badge at the bottom, so you can tell staging from local at a glance. It is pure CSS with no JavaScript, and the motion stops when the visitor's device asks for reduced motion.

Register it once in the PanelProvider, which the snippet in `tokens/filament-panel.php` already does:

```php
use Filament\View\PanelsRenderHook;
use Illuminate\Support\Facades\Blade;

$panel->renderHook(PanelsRenderHook::SIMPLE_LAYOUT_START, fn (): string => Blade::render('<x-brand.auth-aurora />'));
```

It is restyled by re-syncing, like everything else here.

## Client branding (white-label panels)

Apps used by several clients can show each client's own logo, favicon, name and primary colour in a Filament panel instead of the app's brand. URLs and emails stay the same. The client's data lives in the app's own database, never in this repo.

**1. Sync the classes** (once; later syncs keep them up to date):

```bash
php artisan brand:sync registration-space --client-branding
```

This writes `App\Brand\ClientBranding`, `ClientFavicon`, `ApplyClientBranding` and the `HasClientBranding` trait into `app/Brand/`. They're copied rather than loaded from the package because the package is a dev dependency.

**2. Give the app a client model.** By convention it's `App\Models\Client`, with `name`, `slug`, `brand_color` (hex), `logo` (a storage path) and an optional square `icon` (a storage path). `logoUrl()`/`iconUrl()` methods on the model win if it has them. The panel's tenant is either the client itself or has a `client` relationship leading to it, such as an event that belongs to a client. To use different names, set `brand.client_model`, `brand.tenant_client_relationship` or `brand.client_logo_disk` in `config/brand.php`.

**3. Use the trait in the PanelProvider,** wrapping the finished panel so its middleware runs after the cookie and session middleware:

```php
use App\Brand\HasClientBranding;

class AppPanelProvider extends PanelProvider
{
    use HasClientBranding;

    public function panel(Panel $panel): Panel
    {
        return $this->withClientBranding(
            $panel->id('app')->/* ... */->authMiddleware([Authenticate::class]),
            logo: asset('brand/logo/registration-space-horizontal-colour.svg'),
            darkModeLogo: asset('brand/logo/registration-space-horizontal-reversed.svg'),
            favicon: asset('favicon.svg'),
        );
    }
}
```

Inside a tenant, the branding follows that tenant's client. On the login and password pages there is no tenant yet, so a `?client=<slug>` link brands them (for example `/app/login?client=acme`). A year-long `brand_client` cookie then remembers the client for later visits. With no client, or a client without a logo or colour, the defaults above show. In dark mode the client logo sits on a small white plate.

**Favicons.** The browser tab uses the client's square `icon`. Without one, `ClientFavicon` makes a favicon from their logo: scaled to fit on a white 256px square, so a wide wordmark is never squashed. It's generated once per logo, stored on the logo's disk under `brand-favicons/`, and needs PHP's GD extension. SVG logos, or no GD, fall back to the logo itself.

**Pages outside the panel.** Public pages (a booking form, a check-in screen) have no tenant, so tell `ClientBranding` whose page it is from the page's `mount()`, then use it in the layout:

```php
app(\App\Brand\ClientBranding::class)->useClient($event->client, pageTitle: $event->name);
```

```blade
@php($branding = app(\App\Brand\ClientBranding::class))
<title>{{ $branding->title() ?? config('app.name') }}</title>
@if ($favicon = $branding->faviconUrl())
    <link rel="icon" href="{{ $favicon }}">
@else
    <x-brand.favicons />
@endif
```

`ClientBranding` is bound once per request by `HasClientBranding`. In an app without a client panel, bind it yourself with `$this->app->scoped(\App\Brand\ClientBranding::class)` in a service provider.

## Updating a brand

1. Edit `generator/brandkit.py` (colours, marks, wordmark) and regenerate:
   ```bash
   pip install fonttools uharfbuzz brotli cairosvg pillow
   python3 generator/brandkit.py            # all brands, or name one
   ```
2. Open a PR and merge it. The **Tag release** workflow tags `main` with the next version automatically: a patch bump by default, or put `[minor]`/`[major]` in the PR title for a bigger one, or `[skip tag]` to merge without releasing.
3. In each app: `composer update joelinit1/brand && php artisan brand:sync <brand> --force`, then commit.

## Adding a new brand

Add an entry to `BRANDS` in `generator/brandkit.py` with its own mark function, wordmark and palette, then regenerate. It becomes available to `brand:sync` straight away.
