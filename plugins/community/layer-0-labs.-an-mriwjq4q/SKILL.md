---
name: "Layer 0 Labs. An"
category: Brands
surface: web
colors:
  canvas-white: "#ffffff"
  panel: "#f6f7f9"
  ink: "#0e1116"
  slate: "#4a5160"
  hairline: "#e3e6ec"
  solder-copper: "#c97b2b"
  signal-turquoise: "#14b8a6"
---

# Layer 0 Labs. An

> Category: Brands

> Surface: web

*ground · truth · tools*

Layer0Labs is an IT / OT company that builds a house of products — currently strongest in the OT / security-reporting space and moving into the AI market. The visual system is a branded house: a warm, instrument-like parent brand (Layer0Labs) that provides the substrate every product stands on, and product brands (ORCA, Product 01 — Reporting & Intel) that each own exactly one signal colour. Technical, professional, solid.

## Color Palette

| Role | Name | Hex | Usage |
| --- | --- | --- | --- |
| background | Canvas White | `#ffffff` | Light-theme page canvas (--bg). Documents/PDF default. Dark-theme canvas is Graphite #0b0e14. |
| surface | Panel | `#f6f7f9` | Cards, panels and raised fills on light (--bg-soft / --surface-2). Dark equivalent is #141923. |
| foreground | Ink | `#0e1116` | Primary text and headings on light (--text). Dark equivalent is #eceff5. |
| muted | Slate | `#4a5160` | Secondary text, metadata, mono eyebrows (--text-muted). Fainter tier is #8b95a7. |
| border | Hairline | `#e3e6ec` | Rules, dividers and control borders (--border). Stronger tier #c9ced7; hairline rule rgba(14,17,22,0.08). |
| accent | Solder Copper | `#c97b2b` | Layer0Labs corporate/parent accent — warm, engineered, instrument-like. The Iceberg glyph, the tagline, parent endorsements and primary corporate actions. Deep #8b5418 (Oxidized), light #e8b070 (Burnished). High-signal — use sparingly, never as a large wash. Never used as a product accent. |
| accent-secondary | Signal Turquoise | `#14b8a6` | ORCA product signal colour — the single per-product accent. 3px accent rail, mono section indices (§ 02 / 05), links, KPI card edge, active/selection states, ruler-ticks. Deep #0f8f84. Origin/legacy accent was Signal Blue #1f6feb — do not mix generations. Copper (parent) and Turquoise (product) never sit at equal weight in the same lockup. |

## Typography
- **Display:** IBM Plex Sans — weights 400, 500, 600, 700 — fallbacks: -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif
- **Body:** IBM Plex Sans — weights 400, 500, 600, 700 — fallbacks: -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif
- **Mono:** IBM Plex Mono — weights 400, 500, 600 — fallbacks: ui-monospace, SF Mono, Menlo, monospace

## Voice & Tone

- **Adjectives:** technical, professional, solid, instrument-like, grounded, precise
- **Tone:** Engineering-grade and evidence-first. Reads like an instrument panel, not a marketing page: mono kickers, section indices, and tabular data over adjectives. Confident and measured; states ground truth, avoids hype.

### Messaging pillars
- A house of products on one substrate — Layer0Labs provides the shared foundations (type, spacing, chrome, themes); each product owns exactly one signal colour and glyph.
- OT / security reporting is the current expression (ORCA — Reporting & Intel), with the house built to extend into AI and other sectors.
- Ground · truth · tools — precise, verifiable, professional. Severity and status are conventional signals, never decoration.

### Vocabulary
- **Use:** ground · truth · tools, substrate / Layer 0, signal colour, Reporting & Intel, evidence, severity, datum, OT, branded house
- **Avoid:** hype adjectives with no metric behind them, emoji feature icons, playful/consumer tone, colour as the only status signal, mixing copper and turquoise at equal weight

## Imagery

- **Style:** Instrument-like and diagrammatic. Single-colour strata glyphs, engineering ruler-ticks, mono section stamps, hairline rules. Flat, high-contrast, no gradients on brand chrome.
- **Subjects:** strata / layered-earth motifs, shield and datum-line marks, product UI (report designer, canvas, module palette, KPI dashboards), OT / security reporting surfaces
- **Treatment:** Light and dark both first-class. Copper stays with the parent; turquoise stays with the product. Accent used sparingly as rails, ticks and indices — never a full-bleed wash. Tabular numerals for all data.
- **Avoid:** gradient backgrounds, generic stock photography, emoji, warm beige/cream page canvases, hand-drawn illustration, using an accent as a large background fill

## Layout

- **Radius:** 8px
- **Border weight:** 1px
- **Spacing:** 4px baseline grid

### Posture rules
- Branded house: the product leads and the parent endorses ('ORCA — a Layer0Labs product'); the parent mark is always smaller, set in mono, preceded by a hairline. Never both marks at equal size.
- Each product owns exactly one signal colour and glyph; everything else (IBM Plex type, 4-base spacing, radii, severity scale, light/dark themes, page chrome) is inherited from the shared foundations.
- Component kit must cover: Button, Card, KPI card, Form field, Navigation/Tabs, Table, Severity badge, UID chip, Callout boxes, Code/evidence block, Page header/footer chrome.
- One accent per surface, used sparingly as rails/ticks/indices — never as a large fill. Data is tabular; status is text + dot, not colour alone.
- Light and dark render from the same markup — only the theme variables change.

## Product context

Layer0Labs is a **branded house**. The parent (Layer0Labs, the "substrate layer") supplies the foundations every product inherits; each product owns exactly one signal colour and one glyph. **ORCA — Product 01, Reporting & Intel** is the current expression: a report-designer application for OT / security reporting (editor shell, canvas rows, module palette, language-set manager, preview, settings, reports list — captured in `assets/brand-reference/` and `context/source-kit/.../examples/orca-product-ui/`). The house is built to extend into AI and other sectors; a future product takes a new hue + glyph and inherits everything else. Source of truth: `assets/ORCA-Reporting-_7_.zip` → `layer0labs_opendesign_kit/`.

## Components

Full CSS in `colors_and_type.css`; showcase in `ui_kits/app/index.html` and `preview/components-*.html`.

| Component | Class | Notes |
| --- | --- | --- |
| Button | `.btn .btn--primary` / `.btn--ghost` | 32px height, radius 8; primary = accent fill; `.corporate` scope switches accent to copper |
| Card | `.card` | surface + 1px border, radius 10, shadow-card |
| KPI card | `.kpi-card` | 3px accent left rail; mono uppercase label; 38px tabular value |
| Form field | `.field` | 1px border; focus = accent border + 3px accent-soft ring |
| Nav / Tabs | see UI kit | inset 3px accent rail (side nav) or 2px accent underline (tabs) on active |
| Table | `.table` `.num` | mono uppercase headers on surface-2, hairline rows, right-aligned tabular numerics |
| Severity badge | `.sev-badge .sev-*` | mono uppercase, dot + text; colour never alone |
| UID chip | `.uid-chip` | mono id token on surface-2, 1px border |
| Callout | `.card` + `border-left:3px` in a severity colour | info / warn / danger / success |
| Section chrome | `.eyebrow` `.index` `.rule--ticked` | mono kicker, `§ 02 / 05` index, ruler-ticks |

## Motion & interaction

Restrained and functional — motion confirms state, never decorates. Durations `--motion-fast 120ms` / `--motion-mid 200ms`, easing `cubic-bezier(0.4, 0, 0.2, 1)`. Animate colour/background on hover/focus and opacity/transform on enter; theme switches are instant (same markup, only the wrapper class changes). No parallax, no gradient sweeps, no attention loops. Respect `prefers-reduced-motion`.

## Anti-patterns

- ❌ Reintroducing **Inter** or blue **#1677ff / #1f6feb** — the system is IBM Plex + copper/turquoise.
- ❌ Washing a surface in copper or turquoise; accent is for rails, ticks, indices and single CTAs only.
- ❌ Setting the parent and product marks at equal weight, or copper as a product accent.
- ❌ Severity colours used decoratively, or status shown by colour alone (always text + dot).
- ❌ Gradients on brand chrome, emoji feature icons, stock photography, warm beige/cream canvases, hand-drawn illustration.
- ❌ More than one accent per surface.

## Package map

`brand.json` (canonical tokens) · `brand.html` (rendered kit) · `colors_and_type.css` (reusable tokens + components) · `guide.md` · `preview/` (8 cards) · `ui_kits/app/` (applied ORCA shell) · `assets/logos/` + `assets/brand-reference/` (real glyphs + renders) · `context/source-kit/` (extracted source of truth) · `system/` (antd engine bundle). See `README.md` / `SKILL.md`.

## Provenance

Formalized by Open Design from candidate b81c70ac-7af1-4115-a932-ed0b65def1b7.
