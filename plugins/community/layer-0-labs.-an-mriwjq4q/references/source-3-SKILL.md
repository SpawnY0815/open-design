---
name: layer-0-labs-an
description: Layer 0 Labs. An — a branded-house design system (Layer0Labs parent, Solder Copper #c97b2b; ORCA product, Signal Turquoise #14b8a6) on IBM Plex Sans/Mono/Serif, with first-class light and dark themes, a 4-base spacing scale, a functional severity scale, and an instrument-like, evidence-first voice. Use when designing anything for Layer0Labs or its products (ORCA — Reporting & Intel; OT / security / AI tooling).
user-invocable: true
---

# Layer 0 Labs. An

## What is inside

- `brand.json` — canonical tokens (roles + OKLCH, severity, light/dark themes, type, voice, imagery, layout, components).
- `DESIGN.md` — full spec incl. product context, components, motion, anti-patterns.
- `colors_and_type.css` — drop-in tokens + component classes (IBM Plex webfont, both themes, states).
- `preview/` — 8 focused review cards. `ui_kits/app/` — applied ORCA product shell.
- `assets/logos/` + `assets/brand-reference/` — real glyphs and rendered brand/product sheets.
- `context/source-kit/` — the full extracted upstream kit (source of truth). `system/` — antd engine bundle.

## Source context

Measured from `assets/ORCA-Reporting-_7_.zip` (`layer0labs_opendesign_kit/`). Branded house: the parent (Layer0Labs) owns copper + the Iceberg glyph + graphite substrate; each product owns one signal colour — ORCA = turquoise + Strata-Shield. Legacy Signal Blue `#1f6feb` (and its rounding `#1677ff`) is retired; do not reintroduce it or Inter.

## When to use this skill

- Any Layer0Labs corporate surface (deck, site, doc) — accent = copper, wordmark `LAYER0LABS`.
- Any ORCA / product surface — accent = turquoise, wordmark `ORCA`, endorsed by a smaller `a Layer0Labs product` firm-mark.
- OT / security reporting, dashboards, KPI/severity/evidence UIs, and upcoming AI-market products in the house.

## How to use

1. Read `DESIGN.md` (principles + anti-patterns) and `brand.json` (exact tokens).
2. Link `colors_and_type.css`; wrap in `class="l0 theme-light"` or `theme-dark`; add `corporate` for the copper parent accent.
3. Build from the component classes (`.btn`, `.card`, `.kpi-card`, `.field`, `.table`, `.sev-badge`, `.uid-chip`, `.eyebrow`, `.index`, `.rule--ticked`). Start from `ui_kits/app/index.html`.
4. Reference real marks in `assets/logos/`; do not redraw them. Review against `preview/` cards.

## Design system highlights

- **Two accents, strictly separated** — copper (parent) vs turquoise (product); one accent per surface, used sparingly as rails/ticks/indices, never as a wash.
- **IBM Plex everywhere** — Sans for display/body, Mono for wordmarks/eyebrows/indices/UIDs/data (tabular numerals), Serif optional.
- **Light + dark are both first-class** — same markup, only the wrapper class changes.
- **Severity is functional, never brand** — always a badge with dot + text, never colour alone.
- **Signature tells** — 3px accent rail, mono `§ 02 / 05` section index, engineering ruler-ticks, 4-base spacing, radii `sm 4 / md 6 / lg 10 / xl 14`.
