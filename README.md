<p align="center"><img src="banner/portcove-readme-banner-dark.png" alt="Portcove" width="100%"></p>

# Portcove brand kit

Logo, app icon, banners, colors and fonts for Portcove.

- **Brand kit PDF:** [`docs/portcove-brand-kit.pdf`](docs/portcove-brand-kit.pdf), a 10-page summary for review and sharing
- **Source artwork:** `source/` holds the original icon and wordmark SVGs that every other file is built from

## Logo

| Piece | Files | Use |
|---|---|---|
| Icon | `logo/icon/portcove-icon.svg` | Primary mark, full color with gold rims |
| Icon, flat | `logo/icon/portcove-icon-flat.svg` | Small sizes (under 64px), no rims |
| Icon, one color | `logo/icon/portcove-icon-black.svg`, `-white.svg` | Single-color print, stamps, overlays |
| Wordmark | `logo/wordmark/portcove-wordmark.svg` | Full-color PORTCOVE lettering |
| Wordmark, one color | `logo/wordmark/portcove-wordmark-black.svg`, `-white.svg` | Single-color use |
| Lockups | `logo/lockup/portcove-lockup-horizontal*.svg`, `-stacked*.svg` | Icon and wordmark together |

Every SVG has a matching transparent PNG.

The full-color logo works on both light and dark backgrounds. On busy photos or mid-tone colors, use the black or white version.

### Clear space and minimum size

- **Clear space:** keep space around the logo equal to half the icon's width on every side.
- **Minimum size, horizontal lockup:** 160px wide on screen, 35mm in print.
- **Minimum size, icon:** 24px. Below 64px, use the flat icon.

### Don't

- Stretch, rotate or re-space the letters.
- Recolor the full-color logo or reorder the letter colors.
- Use the gold rim colors for text or interface elements.
- Place the full-color logo on red, yellow, green or blue backgrounds.

## App icon

- **Master:** `app-icon/portcove-app-icon.svg`, rounded, with a dark ink background.
- **Full-bleed square:** `portcove-app-icon-square.svg`, for iOS and Android, which round the corners themselves.
- **PNG sizes:** `app-icon/png/` holds 1024 to 128 using the full-color icon, and 64 to 16 using the flat icon.
- **Web:** `favicon.ico` (16, 32 and 48px), `favicon.svg`, `apple-touch-icon.png` (180px).

## Banners

- **README banners:** `banner/portcove-readme-banner-dark.png` and `-light.png`, 1280×320, exported at 2×.
- **GitHub social preview:** `banner/portcove-social-preview.png`, 1280×640, exported at 2×.

To use a banner in a README, place it at the top:

```md
<p align="center"><img src="brand/banner/portcove-readme-banner-dark.png" alt="Portcove" width="100%"></p>
```

## Color

| Token | Hex | Role |
|---|---|---|
| `--pc-blue` | `#2346D8` | Primary (the P) |
| `--pc-yellow` | `#FFC21A` | The C, highlights |
| `--pc-red` | `#EE3B2B` | Accents, alerts |
| `--pc-green` | `#069330` | Success, counters |
| `--pc-ink` | `#0E1116` | Dark background, text |
| `--pc-paper` | `#F4F5F7` | Light background |
| `--pc-mute` | `#5B6270` | Secondary text |
| `--pc-line` | `#DADDE3` | Borders |

The gold gradients are for the logo rim only.

Tokens are in `tokens/tokens.css` and `tokens/tokens.json`.

## Fonts

All three fonts are free on Google Fonts under the SIL Open Font License.

| Role | Font | Weights |
|---|---|---|
| Display and headings | Unbounded | 600, 700 |
| Body and UI | Geist | 400, 500, 600 |
| Code and labels | JetBrains Mono | 400, 500 |

The wordmark is custom lettering, not a font. Always use the logo files for "PORTCOVE"; never type it out as a stand-in for the logo.
