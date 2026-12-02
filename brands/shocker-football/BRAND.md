# shocker.football — Brand guidelines

**Version 1.0 · November 2026**
Brand name: **shocker.football** · shocker.football (a JMA Event Services Ltd product)

Logos, icons, favicons, fonts and design tokens for shocker.football. It is the sister brand of jma.events: same type, same construction system, its own colour.

## 1. The logo

- **The s icon:** a geometric s made of two pieces with a narrow parallel split, ink on a rounded floodlight green tile.
- **The wordmark:** `shocker.football` in Onest. **shocker** is Bold (700), the **full stop** is #0B7F47 on light backgrounds and #00FF85 on dark ones, and **football** is Regular (400), all tracked at −0.035em.

| File | Use it for |
|---|---|
| `logo/shocker-football-horizontal-colour.svg` | **Default.** Light backgrounds |
| `logo/shocker-football-horizontal-reversed.svg` | Dark backgrounds |
| `logo/shocker-football-stacked-*.svg` | Square or tall spaces |
| `logo/shocker-football-wordmark-*.svg` | When the icon is already shown nearby |
| `icon/shocker-football-icon.svg` | App icons, avatars and favicons |
| `icon/shocker-football-mark*.svg` | The s without its tile |
| `*-mono-black` / `*-mono-white` | One-colour print, embroidery and etching |

Lettering is converted to outlines, so the files don't need Onest installed.

**Clear space:** keep a gap of ¼ of the icon tile's height on every side.
**Minimum sizes:** horizontal lockup 140 px / 35 mm wide · stacked lockup 100 px / 25 mm · icon 16 px / 6 mm.
**At 32 px and below,** use `icon/shocker-football-icon-small.svg`. Its wider split stays visible.

### Icon construction
- **Grid unit u** is the height of each piece. Each piece is 1.7u wide.
- **Two radii,** as in the registration.space r: u for the outer curves (top-left, bottom-right), ½u for the inner corners.
- **The flick:** each piece's inner end grows a tail that wraps the other piece's inner corner at the same distance as the split, so the split is one constant-width swoosh.
- **The split** is 4% of the s's height, widened to 10% in the small cut (same overall height).
- **In the tile,** the mark is 56% of the tile height and mathematically centred. The tile's corner radius is 22% of its size.

### Don't
- Change the colours, or put a coloured mark on a coloured tile.
- Close or remove the split.
- Re-type the wordmark, add capitals, or drop the full stop.
- Stretch, rotate, outline, or add shadows or gradients.

## 2. Colour

| Name | Hex | Role |
|---|---|---|
| **Floodlight green** | `#00FF85` | Icon tile, full stop, primary actions |
| **Ink** | `#0B0F0D` | Text, dark backgrounds |
| **Accent** | `#00FF85` | Full stop and highlights on ink |
| **Surface** | `#EEF8F2` | Light tinted backgrounds |
| **White** | `#FFFFFF` | Backgrounds, text on colour |

| Pairing | Ratio | Passes |
|---|---|---|
| Ink on Floodlight green | 14.37:1 | AAA |
| Floodlight green on White | 1.34:1 | Decorative only |
| Full stop on White | 5.07:1 | AA for all text |
| Floodlight green on Surface | 1.24:1 | Decorative only |
| Ink on White | 19.29:1 | AAA |
| Ink on Surface | 17.77:1 | AAA |
| White on Ink | 19.29:1 | AAA |
| Accent on Ink | 14.37:1 | AAA |
| Floodlight green on Ink | 14.37:1 | AAA |

## 3. Typography

**Onest** throughout (SIL Open Font License, see `fonts/OFL.txt`).

| Use | Weight |
|---|---|
| Display / H1 | Bold 700, −0.02em |
| H2–H4 | Semibold 600 |
| UI labels | Medium 500 |
| Body | Regular 400 |

## 4. Files

- `tokens/tokens.json`: the source of truth.
- `tokens/brand.css`: `@font-face` rules and `--sf-*` variables.
- `tokens/tailwind.theme.css`: the Tailwind v4 theme.
- `tokens/tailwind.preset.js`: the Tailwind v3 preset.
- `tokens/filament-panel.php`: Filament panel branding.
- `favicon/`: the favicon files and a `head-snippet.html` to paste into your layout.
- `png/`: PNG exports. Use the logo PNGs in emails.

## 5. Using it in a Laravel app

Install the `joelinit1/brand` package as a development dependency, then run `php artisan brand:sync shocker-football`. The command copies everything an app needs into the app itself, so production servers never need access to the brand repo:

- `public/brand/`: logos, icons, PNGs, fonts and tokens.
- `public/`: the favicon files and `site.webmanifest`.
- `resources/css/brand.css`: the Onest `@font-face` rules, the `--sf-*` variables and, for Tailwind v4, the `@theme` block.
- `resources/views/components/brand/`: the `<x-brand.logo />`, `<x-brand.icon />` and `<x-brand.favicons />` Blade components.

To pick up a new brand release, run `composer update joelinit1/brand`, re-run `brand:sync` and commit the changes.
