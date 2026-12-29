---
name: "Biophilic Conservatory Eco Studio"
rounded: "full"
colors:
  sunlit_travertine: "#F7F5EE"
  rainforest_canopy: "#1C4332"
  warm_cedar_bark: "#9B6B43"
  mist_sage: "#DCE8DF"
  sunlit_limestone: "#EFECE1"
  fern_leaf_accent: "#3D7A5A"
  moss_slate_ink: "#365143"
  dappled_sunbeam: "#D8A85B"
typography:
  biophilic_display_arch_headings: { family: "Fraunces", weights: [400, 500, 600, 700] }
  architectural_body_interactive_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  botanical_telemetry_specimen_indices: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Generous sunlit architectural cadence inside a max-w-[1280px] centered layout, 24px–36px arched panel padding, thin warm-cedar hairline dividers, and 72px–96px desktop section rhythm (48px on 390px mobile)."
radius: "Organic rounded conservatory geometry: signature domed archway tops (rounded-t-[160px] on hero atrium and commission plates), soft 24px botanical workbench panels, 14px control wells, and full 9999px pebble pills."
---

# Biophilic Conservatory Eco Studio — Design System

## Overview
A radiant daylight biophilic living-architecture and indoor conservatory studio website for [BRAND] at [STUDIO_ADDRESS]. Grounded on warm sunlit travertine (#F7F5EE) with deep rainforest canopy green (#1C4332), warm cedar bark (#9B6B43), mist sage (#DCE8DF), sunlit limestone (#EFECE1), and fern leaf accents (#3D7A5A), the site features organic rounded conservatory arches, a real-time HTML5 Canvas and inline SVG dappled leaf-shadow atrium light study, an interactive Room Biome and Air-Purification Plant Planner with live species matching and animated CO2/O2 gauges persisted in localStorage, four arched living-architecture commissions with technical dossiers, a biophilic ornament and mineral swatch specimen, and a gentle gesture-gated acoustic raindrop Web Audio toggle.

- Audience: Living-architecture studios, biophilic interior designers, eco-hospitality founders, botanical installation teams, and frontend engineers studying authentic warm organic design systems.
- Tone: Warm, restorative, grounded, and architecturally precise—combining botanical Latin nomenclature, indoor air metrics, cedar-and-travertine material honesty, and calm sunlit clarity with strictly zero calendar years or dates.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Travertine** `#F7F5EE` — Primary warm architectural limestone ground providing daylight serenity and crisp readability
- **Rainforest Canopy** `#1C4332` — High-contrast primary display typography, arched frames, primary buttons, and deep foliage ink (WCAG AAA on #F7F5EE)
- **Warm Cedar Bark** `#9B6B43` — Architectural timber planters, arched trim highlights, active tab underlines, and organic soil warmth
- **Mist Sage** `#DCE8DF` — Elevated greenhouse specimen panels, botanical match badges, and breathable metric surfaces
- **Sunlit Limestone** `#EFECE1` — Secondary recessed surface bands, commission dossier panels, and closing conservatory footer
- **Fern Leaf Accent** `#3D7A5A` — Active biome range sliders, O2 replenishment arc fills, and living species health indicators
- **Moss Slate Ink** `#365143` — Readable secondary architectural prose, botanical Latin captions, and telemetry labels (WCAG AA on #F7F5EE)
- **Dappled Sunbeam** `#D8A85B` — Warm daylight angle glints, solar intensity accents, and sunlit archway highlight rings

## Typography
- **Biophilic Display & Arch Headings** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Architectural Body & Interactive UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Botanical Telemetry & Specimen Indices** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Generous sunlit architectural cadence inside a max-w-[1280px] centered layout, 24px–36px arched panel padding, thin warm-cedar hairline dividers, and 72px–96px desktop section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted biophilic visual architecture: a live HTML5 Canvas dappled leaf-shadow sunlight projector framed inside a multi-layered inline SVG travertine conservatory arch with potted botanical silhouettes, 10 bespoke inline SVG botanical leaf specimens, 4 arched architectural atrium elevations, and SVG biophilic grammar diagrams—zero stock photos or external raster assets.

## Shapes
- Border radius: Organic rounded conservatory geometry: signature domed archway tops (rounded-t-[160px] on hero atrium and commission plates), soft 24px botanical workbench panels, 14px control wells, and full 9999px pebble pills. (token: `full`)

## Components
- Sunlit Travertine & Raindrop Audio Header (Sticky 76px bar inside max-w-[1280px]; collapses cleanly on 390px mobile keeping the brand emblem, title, Raindrop Audio toggle, and menu trigger aligned in one row with zero horizontal overflow.)
- Hero Living Conservatory & Dappled Leaf-Shadow Arch (12-column daylight editorial split (5 cols Fraunces typography & metrics / 7 cols tall domed-arch live Canvas + SVG conservatory showcase) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the arched atrium fully framed and legible.)
- Interactive Room Biome & Air-Purification Plant Planner (12-column arched studio planner inside a mist-sage and warm-travertine workbench container (max-w-[1280px]); collapses smoothly to a single stacked column on 390px mobile with full-width sliders and touch-friendly species cards.)
- Living Architecture Commissions & Conservatory Dossiers (4-column desktop / 2-column tablet / 1-column mobile gallery of domed-arch plates inside max-w-[1280px] with an accessible inline expandable commission dossier panel.)
- Biophilic Design Grammar & Botanical Pigment Swatches (3-column balanced design-grammar cards (28px gaps) over a responsive 6-chip horizontal swatch strip inside max-w-[1280px]; stacks cleanly to 1 column on 390px mobile.)
- Conservatory Studio Colophon & Footer (3-column balanced footer inside max-w-[1280px] framed by subtle cedar top hairline; stacks neatly on 390px mobile with zero overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 2023, 2024, 2025, 2026) or dates anywhere in visible front-end copy, project cards, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No cold corporate gray or sterile neon-green styling; keep the sunlit warm travertine (#F7F5EE), deep rainforest canopy (#1C4332), warm cedar bark (#9B6B43), and mist sage (#DCE8DF) palette authentic throughout.
- Don't: No low-contrast light sage text on white or travertine; keep all body copy in #1C4332 rainforest canopy or #365143 moss slate (WCAG AA/AAA on #F7F5EE).
- Don't: No real architecture studios, botanical gardens, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all species data, commissions, presets, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Unrushed botanical ease (380ms cubic-bezier(0.22, 1, 0.36, 1)) for solar angle shifts, CO2/O2 gauge needle sweeps, and species list filtering.
- Continuous gentle 60fps dappled leaf-shadow sway across the hero travertine conservatory Canvas, pausing gracefully into a sunlit still composition under prefers-reduced-motion.
- Soft tactile spring press on light-level pebbles, room presets, and planting-plan toggles accompanied by subtle Web Audio water-droplet plinks when Raindrop Audio is enabled.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver reveal traps) and respects prefers-reduced-motion.

## Imagery
100% pure code-crafted biophilic visual architecture: a live HTML5 Canvas dappled leaf-shadow sunlight projector framed inside a multi-layered inline SVG travertine conservatory arch with potted botanical silhouettes, 10 bespoke inline SVG botanical leaf specimens, 4 arched architectural atrium elevations, and SVG biophilic grammar diagrams—zero stock photos or external raster assets.

## Tone
Warm, restorative, grounded, and architecturally precise—combining botanical Latin nomenclature, indoor air metrics, cedar-and-travertine material honesty, and calm sunlit clarity with strictly zero calendar years or dates.

---
— Prompt by VibeFather · https://vibefather.ai/t/biophilic-conservatory-eco-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
