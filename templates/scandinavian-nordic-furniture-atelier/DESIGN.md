---
name: "Scandinavian Nordic Furniture Atelier"
rounded: "full"
colors:
  pale_birch_paper: "#F7F5F0"
  warm_oat_linen: "#EAE5DC"
  chalk_drafting_sheet: "#FDFCFA"
  muted_fjord_slate: "#4A5D6A"
  deep_spruce_charcoal: "#1D211F"
  stone_moss_muted: "#5A625E"
  soap_white_oak: "#D6BE9B"
  kiln_smoked_ash: "#8E7F70"
  oiled_heartwood_walnut: "#5C4332"
  hairline_birch_rule: "#D9D2C5"
typography:
  calm_humanist_architectural_display: { family: "Manrope", weights: [300, 400, 500, 600] }
  warm_serene_editorial_body: { family: "Source Sans 3", weights: [400, 500, 600] }
  millimeter_dimensions_craft_specs: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Generous Scandinavian gallery whitespace inside a max-w-[1320px] centered layout, wide 32px–48px architectural card padding, calm 1px hairline divisions, and unhurried 88px–112px desktop section rhythm (56px on 390px mobile)."
radius: "Quiet tailored Nordic geometry: crisp 2px–4px architectural blueprint frames (rounded-[4px]), refined 8px linen cards (rounded-lg), and soft circular timber/Boucle material swatches (rounded-full)."
---

# Scandinavian Nordic Furniture Atelier — Design System

## Overview
A serene Copenhagen architectural furniture and timber craft gallery specimen website for [BRAND] at [ATELIER_ADDRESS]. Built on pale birch paper (#F7F5F0), warm oat linen (#EAE5DC), muted fjord slate (#4A5D6A), and deep spruce charcoal (#1D211F), the layout honors generous gallery whitespace and crisp humanist sans typography. Its centerpiece is an Interactive Bespoke Timber & Textile Configurator featuring precision inline SVG architectural elevation drawings of original Nordic chairs, tables, and benches that switch live between White Oak, Smoked Ash, and Oiled Walnut timber grains and four woven Boucle fabric swatches, updating millimeter dimensions, provenance specifications, and live pricing in real time with a persistent localStorage Specification Folio.

- Audience: Furniture ateliers, bespoke woodworkers, interior architects, Scandinavian lifestyle brands, and UI designers seeking serene daylight warmth, architectural elevation craftsmanship, and restrained minimal elegance.
- Tone: Serene, measured, honest, and tactile—exact millimeter tolerances, Nordic timber grain descriptions, unbleached wool weights, and unhurried architectural craft with zero hype or calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pale Birch Paper** `#F7F5F0` — Primary serene daylight gallery canvas delivering generous Nordic breathing room
- **Warm Oat Linen** `#EAE5DC` — Tactile natural linen surface for configurator spec trays, collection mats, and footer band
- **Chalk Drafting Sheet** `#FDFCFA` — Crisp pale drafting ground inside architectural SVG furniture elevation frames
- **Muted Fjord Slate** `#4A5D6A` — Nordic coastal slate accent for millimeter dimension lines, blueprint ticks, active outline markers, and subtle links
- **Deep Spruce Charcoal** `#1D211F` — High-contrast primary display headings, body copy, and primary buttons (WCAG AAA on #F7F5F0)
- **Stone Moss Muted** `#5A625E` — Secondary architectural specifications, wood provenance captions, and showroom hours (WCAG AA on #F7F5F0)
- **Soap White Oak** `#D6BE9B` — Interactive timber swatch and SVG elevation fill for soap-finished Danish White Oak
- **Kiln Smoked Ash** `#8E7F70` — Interactive timber swatch and SVG elevation fill for heat-smoked Nordic Ash
- **Oiled Heartwood Walnut** `#5C4332` — Interactive timber swatch and SVG elevation fill for hand-oiled dark Walnut
- **Hairline Birch Rule** `#D9D2C5` — Whisper-thin 1px architectural dividers, elevation borders, and gallery table rules

## Typography
- **Calm Humanist Architectural Display** — Manrope (OFL), weights 300/400/500/600. Self-host the font files.
- **Warm Serene Editorial Body** — Source Sans 3 (OFL), weights 400/500/600. Self-host the font files.
- **Millimeter Dimensions & Craft Specs** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous Scandinavian gallery whitespace inside a max-w-[1320px] centered layout, wide 32px–48px architectural card padding, calm 1px hairline divisions, and unhurried 88px–112px desktop section rhythm (56px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-crafted architectural graphics: precision orthographic inline SVG elevation drawings (front and side profiles with fine #4A5D6A millimeter dimension lines, dynamic wood grain gradient fills, and woven SVG Boucle textile patterns) for three configurable furniture pieces, six miniature SVG catalog elevations, and three cross-sectional mortise-and-tenon joinery technical plates—zero external photos, stock links, or paid generated rasters.

## Shapes
- Border radius: Quiet tailored Nordic geometry: crisp 2px–4px architectural blueprint frames (rounded-[4px]), refined 8px linen cards (rounded-lg), and soft circular timber/Boucle material swatches (rounded-full). (token: `full`)

## Components
- Quiet Birch Gallery Header (Sticky 76px gallery header inside max-w-[1320px] with clean breathing room; folds into a calm birch linen drawer on 390px mobile while preserving brand mark and Spec Folio count with zero overflow.)
- Copenhagen Daylight Hero & Live Elevation Plate (12-column gallery split (5 cols serene typography / 7 cols matted architectural elevation plate) with generous top and bottom padding; stacks harmoniously on 390px mobile with crisp responsive SVG viewBox.)
- Interactive Bespoke Timber & Textile Configurator (12-column architectural drafting desk (7 cols elevation sheet / 5 cols linen specification panel) inside max-w-[1320px] bordered by 1px #D9D2C5 hairlines; stacks cleanly with drafting sheet above swatch controls on 390px mobile.)
- Curated Atelier Collection & Room Index (Minimal filter rail above a calm 3-column × 2-row architectural card grid (28px gutters, generous internal breathing room); adapts seamlessly to 1-column cards on 390px mobile.)
- Nordic Joinery Craft & Material Palette Study (3-column blueprint craft plates above a crisp 5-column horizontal swatch strip; collapses cleanly to 1-column plates and 2-column swatch grid on 390px mobile.)
- Atelier Colophon & Copenhagen Showroom Footer (Balanced 3-column editorial footer inside max-w-[1320px] with generous 56px vertical padding; stacks quietly into single column on 390px mobile.)

## Do's and Don'ts
- Don't: No calendar years (no 2024, 2025, 2026) or copyright dates anywhere on the site.
- Don't: No external font CDNs, stock photo hotlinks, third-party APIs, backend form submissions, or paid generated raster images.
- Don't: No neon colors, heavy drop shadows, cluttered badges, or noisy animations that break serene Scandinavian gallery whitespace.
- Don't: No real Nordic furniture brands, famous Danish chair patent silhouettes, designer names, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver triggers; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Keep all furniture elevation specs, timber pricing, Boucle fabric metadata, collection items, and showroom info centralized in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Unhurried natural transitions (320ms–420ms cubic-bezier(0.25, 0.1, 0.25, 1)): timber grain fills, Boucle cushion tones, and millimeter dimension callouts crossfade smoothly without flashy bounce.
- Elevation view switches (Front Elevation / Side Profile / Blueprint Grid) glide cleanly with crisp SVG linework legibility at every breakpoint.
- Every section renders immediately visible on first paint (never gated on opacity: 0 or clip-path IntersectionObserver traps) and respects prefers-reduced-motion cleanly.

## Imagery
100% bespoke code-crafted architectural graphics: precision orthographic inline SVG elevation drawings (front and side profiles with fine #4A5D6A millimeter dimension lines, dynamic wood grain gradient fills, and woven SVG Boucle textile patterns) for three configurable furniture pieces, six miniature SVG catalog elevations, and three cross-sectional mortise-and-tenon joinery technical plates—zero external photos, stock links, or paid generated rasters.

## Tone
Serene, measured, honest, and tactile—exact millimeter tolerances, Nordic timber grain descriptions, unbleached wool weights, and unhurried architectural craft with zero hype or calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/scandinavian-nordic-furniture-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
