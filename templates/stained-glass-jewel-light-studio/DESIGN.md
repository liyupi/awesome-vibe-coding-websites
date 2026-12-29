---
name: "Stained Glass Jewel Light Studio"
rounded: "full"
colors:
  deep_leaded_obsidian: "#0B0D11"
  leaded_mullion_charcoal: "#111317"
  cut_stone_chamber_slate: "#1A1E26"
  warm_vellum_ivory: "#F5F1E8"
  silvered_tracery_mist: "#B8B3A6"
  backlit_jewel_ruby: "#DC2626"
  cobalt_sapphire_glass: "#2563EB"
  cathedral_emerald_glass: "#059669"
  luminous_amber_gold: "#D97706"
  lead_came_hairline: "#272B35"
typography:
  architectural_lapidary_display_serif: { family: "Cinzel", weights: [400, 500, 600, 700] }
  glassworks_atelier_body_serif: { family: "Lora", weights: [400, 500, 600] }
  solar_azimuth_optics_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Monumental 12-column architectural gallery layout inside max-w-[1280px] with dramatic dark-chamber framing, 24px–32px leaded panel padding, and stately 76px–100px vertical section rhythm (48px on 390px mobile)."
radius: "Cathedral architectural geometry: pointed lancet arches and pure circular 9999px rose windows framed inside crisp 2px–4px cut-stone rectangular mullions and flat leaded control plates."
---

# Stained Glass Jewel Light Studio — Design System

## Overview
A radiant architectural stained-glass atelier and interactive optical light-refraction showcase for [BRAND] based at [ATELIER_LOCATION]. Set against deep leaded obsidian (#0B0D11), leaded mullion charcoal (#111317), and cut-stone chamber slate (#1A1E26), the studio illuminates backlit jewel ruby (#DC2626), cobalt sapphire (#2563EB), cathedral emerald (#059669), and luminous amber gold (#D97706) stained-glass geometry alongside warm vellum ivory (#F5F1E8) Cinzel lapidary headings and Lora editorial notes. Features a live backlit geometric Rose-Window & Twin Lancet Hero casting real-time pointer-responsive colored caustic shafts across dark stone, a centerpiece Interactive Rose-Window & Solar-Azimuth Refraction Studio (4 architectural window geometries, 4 jewel glass palettes, live solar azimuth -65° to +65° and elevation 15° to 75° controls, lead came weight toggle, backlight radiance slider, optional gentle solar drift respecting prefers-reduced-motion, localStorage persistence, and offline high-DPI PNG export), a 4-commission glassworks archive with expandable lead-and-kiln dossiers, and a 3-part Stained Glass design grammar guide with click-to-copy jewel swatches.

- Audience: Architectural glass studios, lighting designers, cultural exhibition directors, visual art directors, and frontend craftspeople exploring rich dark-mode jewel optics, Canvas caustics, and geometric tracery.
- Tone: Luminous, reverent, architectural, and artisan-luxurious—celebrating mouth-blown pot-metal glass, hand-soldered H-channel lead cames, kiln-fired trace lines, and shifting solar light with strictly zero real monument names or calendar years.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Leaded Obsidian** `#0B0D11` — Primary dark stone-chamber backdrop creating dramatic theatrical contrast for backlit stained glass
- **Leaded Mullion Charcoal** `#111317` — Heavy H-channel lead came tracery, window mullions, sticky header bar, and structural dark panels
- **Cut-Stone Chamber Slate** `#1A1E26` — Elevated architectural dossier cards, refraction control trays, and studio specification surfaces
- **Warm Vellum Ivory** `#F5F1E8` — Primary high-contrast Cinzel headings and luminous readable typography (WCAG AAA on #0B0D11 and #111317)
- **Silvered Tracery Mist** `#B8B3A6` — Calm Lora atelier prose, mineral oxide notes, and secondary architectural metadata (WCAG AA+ on #111317)
- **Backlit Jewel Ruby** `#DC2626` — Gold-chloride pot-metal ruby stained glass panes, crimson caustic floor beams, and rose medallion accents
- **Cobalt Sapphire Glass** `#2563EB` — Deep cobalt-oxide cathedral blue panes, nocturnal backlit aura, and primary structural window facets
- **Cathedral Emerald Glass** `#059669` — Copper-oxide botanical emerald lancet panes, spandrel jewels, and optical calibration indicators
- **Luminous Amber Gold** `#D97706` — Silver-stained amber glass highlights, solar azimuth indicator, and radiant primary CTA button fill (paired with #0B0D11 obsidian ink)
- **Lead Came Hairline** `#272B35` — Crisp 1px–1.5px leaded seam borders separating stone cards, control consoles, and architectural frames

## Typography
- **Architectural Lapidary Display Serif** — Cinzel (OFL), weights 400/500/600/700. Self-host the font files.
- **Glassworks Atelier Body Serif** — Lora (OFL), weights 400/500/600. Self-host the font files.
- **Solar Azimuth & Optics Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Monumental 12-column architectural gallery layout inside max-w-[1280px] with dramatic dark-chamber framing, 24px–32px leaded panel padding, and stately 76px–100px vertical section rhythm (48px on 390px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-crafted luminous stained-glass optics: high-DPI interactive HTML5 Canvas & SVG geometric rose windows, pointed Gothic lancets, prism medallions, and modernist clerestory grids framed in #111317 leaded mullions with backlit ruby (#DC2626), sapphire (#2563EB), emerald (#059669), and amber (#D97706) glass textures, real-time colored caustic light projections, offline PNG export, and 3 Stained Glass craft diagrams—zero external photos or paid image generation.

## Shapes
- Border radius: Cathedral architectural geometry: pointed lancet arches and pure circular 9999px rose windows framed inside crisp 2px–4px cut-stone rectangular mullions and flat leaded control plates. (token: `full`)

## Components
- Leaded Tracery Header & Solar Telemetry Bar (Sticky 72px architectural bar inside max-w-[1280px]; collapses cleanly on 390px mobile with emblem, brand, and compact menu button aligned with zero horizontal overflow.)
- Hero Backlit Rose-Window & Lancet Chamber (12-column architectural sanctuary split (5 cols lapidary serif authority / 7 cols backlit Canvas/SVG rose window with caustic floor reflection) inside max-w-[1280px]; stacks cleanly on 390px mobile with responsive interactive window stage.)
- Interactive Rose-Window & Solar-Azimuth Refraction Studio (4-geometry switcher over a 12-column optical bay (7 cols interactive backlit Canvas/SVG refraction stage / 5 cols glazier control console) inside max-w-[1280px]; stacks smoothly on 390px mobile with touch-friendly sliders and zero horizontal overflow.)
- Commissioned Architectural Glass Archive (2×2 desktop / 1-column mobile leaded gallery grid inside max-w-[1280px] with clean inline expandable fabrication dossiers.)
- Stained Glass Optical Grammar & Jewel Pigment Swatch Strip (3-column leaded architectural plates over a 6-swatch jewel pigment strip inside max-w-[1280px]; wraps cleanly to 2×3 swatches and 1-column plates on 390px mobile.)
- Glassworks Kiln Colophon & Atelier Footer (3-column architectural colophon footer inside max-w-[1280px]; collapses cleanly on 390px mobile with zero horizontal overflow.)

## Do's and Don'ts
- Don't: STRICT ZERO CALENDAR YEARS OR CENTURIES: Never include any calendar years (no 1194, 1260, 1890, 2024, 2025, 2026) or historical century dates anywhere in commissions, optical readouts, descriptions, or footer—use architectural dimensions and kiln batch codes like 'BATCH LUM-04 · 4.8M ROSE'.
- Don't: STRICT ZERO REAL CATHEDRALS OR GLASSMAKERS: Never mention Notre-Dame, Chartres, Sainte-Chapelle, Tiffany, Chagall, or any real cathedral, landmark, or living/historical glass artist; all commissions and studios are 100% fictional originals.
- Don't: No external font CDNs, remote stained-glass photographs, stock images, third-party APIs, or paid raster image generation.
- Don't: No flat pastel rainbow gradients or translucent white SaaS glassmorphism—every stained-glass window MUST sit inside thick dark leaded charcoal mullions (#111317) on deep obsidian (#0B0D11) so the backlit ruby (#DC2626), cobalt (#2563EB), emerald (#059669), and amber (#D97706) panes and colored caustic shafts radiate authentically.
- Don't: Ensure WCAG AA+ contrast for all text on dark stone panels (#F5F1E8 and #B8B3A6 on #0B0D11/#111317/#1A1E26, and dark #0B0D11 ink on #D97706 amber buttons).
- Don't: No hidden sections gated by opacity: 0 or clip-path IntersectionObserver traps; every section must render visible on initial paint and respect prefers-reduced-motion.
- Don't: No source maps in dist/ (build.sourcemap: false) and always configure Vite with base: './'.
- Don't: Centralize all 4 commission records, jewel palette tokens, and editorial copy in src/content.ts with zero horizontal overflow at 1440x900 desktop and 390x844 mobile.

## Motion
- Real-time 60fps pointer- and slider-driven solar azimuth caustic projection across the backlit stained-glass canvas, smoothly shifting specular facet highlights and floor light shafts.
- Optional slow meditative Solar Drift sweep cycling dawn-to-dusk light angles; freezes gracefully to user-controlled crisp presets under prefers-reduced-motion.
- Measured 240ms cubic-bezier(0.22, 1, 0.36, 1) jewel palette crossfades and leaded border illumination on hover.
- Every section renders completely visible on initial paint with zero opacity: 0 or clip-path IntersectionObserver traps.

## Imagery
100% pure code-crafted luminous stained-glass optics: high-DPI interactive HTML5 Canvas & SVG geometric rose windows, pointed Gothic lancets, prism medallions, and modernist clerestory grids framed in #111317 leaded mullions with backlit ruby (#DC2626), sapphire (#2563EB), emerald (#059669), and amber (#D97706) glass textures, real-time colored caustic light projections, offline PNG export, and 3 Stained Glass craft diagrams—zero external photos or paid image generation.

## Tone
Luminous, reverent, architectural, and artisan-luxurious—celebrating mouth-blown pot-metal glass, hand-soldered H-channel lead cames, kiln-fired trace lines, and shifting solar light with strictly zero real monument names or calendar years.

---
— Prompt by VibeFather · https://vibefather.ai/t/stained-glass-jewel-light-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
