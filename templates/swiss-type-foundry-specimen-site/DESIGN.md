---
name: "Swiss Type Foundry Specimen Site"
rounded: "none"
colors:
  archival_paper: "#F5F4F0"
  monograph_ink: "#111111"
  swiss_vermilion: "#E03C28"
  neutral_ash: "#6B6B66"
typography:
  display: { family: "Space Grotesk", weights: [500, 700] }
  editorial: { family: "Instrument Serif", weights: [400] }
  experimental: { family: "Syne", weights: [700, 800] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Strict 12-column exposed hairline grid with 48px vertical rhythm and 0px border-radius precision."
radius: "0px architectural sharp corners across panels and grids; 999px range thumbs only."
---

# Swiss Type Foundry Specimen Site — Design System

## Overview
Build an iconic **Swiss International Typographic Style Foundry & Interactive Specimen Website** for '[FOUNDRY_NAME]' in '[CITY_NAME]' spotlighting flagship typeface '[FLAGSHIP_FAMILY]'. Strict 12-column Swiss grid with exposed hairline black rules, pure archival off-white paper (`#F5F4F0`), jet ink (`#111111`), and single Swiss signal vermilion accent (`#E03C28`), plus an instant **Invert Paper/Ink Dark Mode** switch. Sections deliver genuine typographic utility: (1) **Monumental Editable Hero Specimen** — visitors can literally click and type directly into the 160px hero headline with live instant Weight, Tracking (`-0.06em` to `+0.12em`), Leading, and Alignment switches; (2) **4-Family Interactive Type Tester** comparing bundled OFL families (`Space Grotesk`, `Syne`, `Instrument Serif`, `JetBrains Mono`) with editable sample copy, pangram presets (`Editorial / Code / Numerals / German / French`), and real-time OpenType tabular-numerals & case toggles; (3) **Interactive 96-Glyph Anatomical Inspector** — clicking any character magnifies it onto an architectural coordinate canvas showing live Cap Height, X-Height, Baseline, Descender, Sidebearings, and Unicode hex code; (4) **Live Swiss Poster Composition Playground** — customize headline, grid columns, and vermilion/ink/paper colorway, then export a crisp 2x PNG poster; (5) **Transparent Seat & Web-Traffic Licensing Calculator** (Desktop / Web / App checkboxes + company size slider updating price live + interactive Trial Pack cart drawer); (6) **Print-Ready `@media print` A4 Specimen Sheet**.

- Audience: Type designers, brand studios, creative agencies, and editorial designers who live for precision typography.
- Tone: Zurich museum monograph: relentless grid alignment, monumental scale contrast, bold vermilion accents, zero ornamental fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Paper** `#F5F4F0` — Primary Swiss monograph background
- **Monograph Ink** `#111111` — Monumental typography and crisp 1px grid rules
- **Swiss Vermilion** `#E03C28` — Metric guide lines, active sliders, and primary CTA
- **Neutral Ash** `#6B6B66` — Coordinate labels and secondary metadata

## Typography
- **Display** — Space Grotesk (OFL), weights 500/700. Self-host the font files.
- **Editorial** — Instrument Serif (OFL), weights 400. Self-host the font files.
- **Experimental** — Syne (OFL), weights 700/800. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Strict 12-column exposed hairline grid with 48px vertical rhythm and 0px border-radius precision.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% monumental typography, precision SVG metric overlays, and interactive Canvas poster export; zero stock photos.

## Shapes
- Border radius: 0px architectural sharp corners across panels and grids; 999px range thumbs only. (token: `none`)

## Components
- Monumental Editable Hero Specimen (Full-width 12-column Swiss grid hero)
- Multi-Family Interactive Type Tester (Exposed hairline stacked rows)
- 96-Glyph Anatomical Inspector (50/50 split Swiss module)
- Live Swiss Poster Lab & License Calculator (2-column architectural grid)

## Do's and Don'ts
- Don't: Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Don't: Never use real trademarked company/product names or calendar years.
- Don't: Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Don't: Keep border-radius strictly sharp (0px–2px); never add soft rounded gradients or playful shadows.

## Motion
- Instant crisp hairline focus transitions and smooth glyph anatomy crosshairs

## Imagery
100% monumental typography, precision SVG metric overlays, and interactive Canvas poster export; zero stock photos.

## Tone
Zurich museum monograph: relentless grid alignment, monumental scale contrast, bold vermilion accents, zero ornamental fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-type-foundry-specimen-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
