---
name: "Terracotta Mediterranean Villa"
rounded: "full"
colors:
  sun_baked_limewash_plaster: "#F6EFE6"
  kiln_terracotta: "#C45A3B"
  aegean_cobalt: "#1D4E89"
  mediterranean_olive: "#566A46"
  sunlit_limestone_sand: "#EAE0D2"
  espresso_stone_ink: "#2B211A"
  warm_clay_slate: "#5A493E"
  sun_bleached_mortar_rule: "#DFD2C1"
  golden_hour_glaze: "#DDA15E"
typography:
  coastal_architectural_display_serif: { family: "Fraunces", weights: [400, 500, 600, 700] }
  sunlit_editorial_body_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  solar_azimuth_kiln_telemetry: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "Open sun-drenched coastal architectural pacing inside a max-w-[1280px] centered layout, generous plaster margins, 24px–36px arched alcove padding, glazed tile divider bands, and 72px–96px desktop vertical rhythm (48px on 390px mobile)."
radius: "Mediterranean masonry curvature: signature plastered arched portals (rounded-t-[160px] on hero portal and residency suites), soft 20px stone-terrace panels, crisp glazed tile squares, and rounded pebble solar presets."
---

# Terracotta Mediterranean Villa — Design System

## Overview
A sun-drenched coastal limestone sanctuary and ceramic residency website for [BRAND] at [VILLA_ADDRESS]. Grounded on sun-baked limewash plaster (#F6EFE6) with warm limestone sand (#EAE0D2), kiln terracotta (#C45A3B), Aegean cobalt (#1D4E89), Mediterranean olive (#566A46), golden-hour clay (#DDA15E), and espresso-stone ink (#2B211A), the site showcases graceful plastered arched portals, intricate geometric bespoke inline SVG Mediterranean glazed majolica tile friezes, warm Fraunces display typography, an illuminated hero arched courtyard vista, a centerpiece Interactive Courtyard Daylight-Angle Simulator (drag smoothly from Morning Light to Noon Sun to Golden Dusk to watch architectural arch shadows, pergola louver stripes, terracotta warmth, and coastal sea shimmer sweep continuously across the rendered villa terrace, plus pergola shade & floor tile pattern switchers persisted in localStorage), four arched residency studios and kiln spaces with expandable dossiers, a Mediterranean design grammar specimen with click-to-copy mineral pigment chips, and a tranquil gesture-gated Web Audio coastal breeze and ceramic wind-chime toggle.

- Audience: Coastal architectural sanctuaries, Mediterranean boutique retreats, ceramic artist residencies, interior studios, and frontend craftspeople exploring warm sunlit terracotta and limewash design systems.
- Tone: Sun-warmed, unhurried, tactile, and architecturally grounded—rooted in hand-troweled lime plaster, unglazed red clay, olive groves, sea salt light angles, and tranquil ceramic residency hospitality with strictly zero calendar years or dated seasons.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sun-Baked Limewash Plaster** `#F6EFE6` — Primary warm hand-troweled coastal plaster canvas radiating quiet Mediterranean daylight
- **Kiln Terracotta** `#C45A3B` — Signature sun-fired clay accents, primary CTA fills (paired with #F6EFE6 ink), vessel silhouettes, and solar-arc indicators
- **Aegean Cobalt** `#1D4E89` — Deep Mediterranean sea horizon, glazed majolica tile star motifs, active audio toggle, and secondary accent links
- **Mediterranean Olive** `#566A46` — Courtyard olive canopy foliage, ceramic botanical glaze accents, and shade-comfort badges
- **Sunlit Limestone Sand** `#EAE0D2` — Elevated arched alcove recesses, daylight simulator control terrace, and closing villa colophon band
- **Espresso Stone Ink** `#2B211A` — High-contrast serif headlines and architectural captions ensuring crisp legibility (WCAG AAA on #F6EFE6)
- **Warm Clay Slate** `#5A493E` — Calm, grounded residency prose, kiln notes, and solar telemetry labels (WCAG AA+ on #F6EFE6)
- **Sun-Bleached Mortar Rule** `#DFD2C1` — Subtle limestone architectural borders, arch trims, and tile frieze framing
- **Golden Hour Glaze** `#DDA15E` — Warm late-afternoon sunbeam glow, golden dusk highlights, and glazed tile diamond accents

## Typography
- **Coastal Architectural Display Serif** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Sunlit Editorial Body & Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Solar Azimuth & Kiln Telemetry** — IBM Plex Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Open sun-drenched coastal architectural pacing inside a max-w-[1280px] centered layout, generous plaster margins, 24px–36px arched alcove padding, glazed tile divider bands, and 72px–96px desktop vertical rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted Mediterranean architectural artistry: interactive multi-layered inline SVG triple-arched limestone courtyard with live solar-angle shadow casting and Aegean sea horizon, geometric inline SVG glazed majolica tile friezes (Solis Star, Cobalt Checker, Clay Herringbone), 4 arched architectural residency elevations, and 3 Mediterranean design grammar diagrams—zero external photos or paid raster generation.

## Shapes
- Border radius: Mediterranean masonry curvature: signature plastered arched portals (rounded-t-[160px] on hero portal and residency suites), soft 20px stone-terrace panels, crisp glazed tile squares, and rounded pebble solar presets. (token: `full`)

## Components
- Limewash Plaster & Coastal Chime Header (Sticky 76px sanctuary header inside max-w-[1280px]; collapses gracefully on 390px mobile keeping the arch emblem, brand title, Coastal Audio toggle, and menu button aligned in one clean row with zero horizontal overflow.)
- Hero Sun-Drenched Arched Portal & Aegean Vista (12-column coastal editorial split (5 cols Fraunces narrative & benchmarks / 7 cols tall arched SVG courtyard portal) inside max-w-[1280px]; stacks harmoniously on 390px mobile with the arched vista centered and vibrant.)
- Interactive Courtyard Daylight-Angle Simulator (Curved solar arc controls over a 12-column interactive SVG architectural terrace (8 cols live courtyard scene / 4 cols telemetry & architectural switches) inside max-w-[1280px]; collapses cleanly into a stacked vertical showcase on 390px mobile with full-width solar slider.)
- Arched Residency Suites, Ceramic Kiln & Tile Frieze Gallery (Full-width SVG tile frieze above a 4-column desktop / 2-column tablet / 1-column mobile arched gallery inside max-w-[1280px] with an accessible inline expandable residency dossier panel.)
- Mediterranean Design Grammar & Mineral Pigment Swatches (3-column balanced architectural grammar plates (28px gutters) over a responsive 6-tile horizontal swatch bar inside max-w-[1280px]; stacks smoothly to 1 column on 390px mobile.)
- Villa Sanctuary Colophon & Coastal Footer (3-column balanced coastal footer inside max-w-[1280px] framed by the SVG glazed tile frieze; stacks cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: No calendar years (no 2023, 2024, 2025, 2026) or seasonal dates anywhere in visible front-end copy, suite cards, or footer.
- Don't: No external font CDNs, remote audio files, stock photo URLs, third-party APIs, or paid raster image generation.
- Don't: No cold corporate gray, dark cyberpunk neon, or flat generic SaaS templates; keep the sun-baked limewash plaster (#F6EFE6), kiln terracotta (#C45A3B), Aegean cobalt (#1D4E89), Mediterranean olive (#566A46), and warm limestone sand (#EAE0D2) palette authentic throughout.
- Don't: No low-contrast pale tan text on limewash; keep all display headings and prose in high-contrast espresso-stone ink (#2B211A) or warm clay slate (#5A493E) (WCAG AA+/AAA on #F6EFE6), and ensure kiln terracotta (#C45A3B) and Aegean cobalt (#1D4E89) buttons carry crisp #F6EFE6 labels.
- Don't: No real hotels, resorts, travel agencies, ceramic brands, or competitor names anywhere in code or copy.
- Don't: No hidden sections gated on opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on first paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all solar presets, tile patterns, residency suites, and copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Continuous real-time solar shadow projection sweeping smoothly across the inline SVG plastered arches, pergola louvers, and terracotta courtyard tiles as the visitor drags the Daylight-Angle slider from Morning Light to Golden Dusk.
- Warm architectural ease (380ms cubic-bezier(0.22, 1, 0.36, 1)) for solar preset jumps, tile pattern swaps, and residency dossier reveals.
- Tranquil Web Audio Aegean breeze wave swell and gentle pentatonic ceramic wind-chime taps when Coastal Audio is enabled.
- Every section renders completely visible on initial paint (zero opacity: 0 or clip-path IntersectionObserver traps) and honors prefers-reduced-motion.

## Imagery
100% pure code-crafted Mediterranean architectural artistry: interactive multi-layered inline SVG triple-arched limestone courtyard with live solar-angle shadow casting and Aegean sea horizon, geometric inline SVG glazed majolica tile friezes (Solis Star, Cobalt Checker, Clay Herringbone), 4 arched architectural residency elevations, and 3 Mediterranean design grammar diagrams—zero external photos or paid raster generation.

## Tone
Sun-warmed, unhurried, tactile, and architecturally grounded—rooted in hand-troweled lime plaster, unglazed red clay, olive groves, sea salt light angles, and tranquil ceramic residency hospitality with strictly zero calendar years or dated seasons.

---
— Prompt by VibeFather · https://vibefather.ai/t/terracotta-mediterranean-villa · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
