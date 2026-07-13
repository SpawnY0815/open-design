# Layer 0 Labs. An — design system

**ground · truth · tools** · a *branded house*: Layer0Labs (parent, Solder Copper) + ORCA (product, Signal Turquoise), on IBM Plex, light **and** dark first-class.

Registered Open Design design system `user:layer-0-labs-an` (brand id `layer-0-labs-an-468284`).

## Product context

Layer0Labs is an IT / OT company running a house of products — strongest today in OT / security reporting (**ORCA** — Product 01, Reporting & Intel) and extending into AI. The parent provides shared foundations (IBM Plex type, 4-base spacing, radii, severity scale, light/dark themes, page chrome); each product owns exactly one signal colour and one glyph. A future product inherits everything else and takes a new hue + mark.

## Source & provenance

Measured — not inferred — from the uploaded kit **`assets/ORCA-Reporting-_7_.zip`**, extracted to `context/source-kit/layer0labs_opendesign_kit/` (upstream `DESIGN.md`, `tokens/*.css`, `tokens/*.json`, `glyphs/*.svg`, `primitives.jsx`, `examples/*.png`). An earlier programmatic pass fell back to Inter + antd blue `#1677ff`; this package corrects that to the true IBM Plex + copper/turquoise system. `#1677ff` was a rounding of the retired legacy Signal Blue `#1f6feb`.

## Package contents

| Path | What it is |
| --- | --- |
| `brand.json` | Canonical machine-readable brand (7 roles + OKLCH, severity, themes, type, voice, imagery, layout, components). |
| `brand.html` | Rendered kit page (regenerated from `brand.json` via `od brand preview`). |
| `DESIGN.md` | Full spec: palette, type, voice, imagery, layout, product context, components, motion, anti-patterns. |
| `guide.md` | Short brand guide. |
| `colors_and_type.css` | Reusable tokens + component classes (IBM Plex webfont, light/dark, severity, spacing, radii, states). |
| `preview/` | 8 focused review cards (see manifest). |
| `ui_kits/app/` | Applied ORCA product shell + README. |
| `assets/logos/` | Real Iceberg + Strata-Shield glyphs (SVG, currentColor). |
| `assets/brand-reference/` | Rendered brand & product sheets (light + dark, architecture, product UI). |
| `context/source-kit/` | Full extracted upstream kit (source of truth). |
| `system/` | antd-derived engine bundle (seed → tokens → kit → artifacts); see `system/BRAND-SYSTEM.md`. |

## Preview Manifest

- `preview/colors-primary.html` — brand accents (copper + turquoise), tints, severity scale.
- `preview/colors-themes.html` — light & dark neutral ramps side by side.
- `preview/typography-specimens.html` — IBM Plex display / eyebrow / index / body / mono / serif.
- `preview/spacing-tokens.html` — 4-base spacing scale (`--s-1` … `--s-10`).
- `preview/radius-tokens.html` — radius scale + signature elements (rule, ruler-ticks, index).
- `preview/components-buttons.html` — buttons, tabs, form fields, UID chip.
- `preview/components-cards.html` — KPI cards, data table, severity badges, callout.
- `preview/brand-assets.html` — real glyphs + reference renders from `assets/`.

## Reuse workflow

1. Read `DESIGN.md` for principles and `brand.json` for exact tokens.
2. Link `colors_and_type.css` and wrap content in `class="l0 theme-light"` (or `theme-dark`); add `corporate` to switch the accent to Layer0Labs copper.
3. Compose from the component classes; copy the applied shell in `ui_kits/app/index.html` as a starting point.
4. Keep one accent per surface, mono for data/indices, severity as text + dot. See `DESIGN.md → Anti-patterns`.

See also `SKILL.md` for agent-facing usage.
