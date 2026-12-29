---
name: "3D Modular Greenhouse Garden Builder"
rounded: "full"
colors:
  warm_paper_canvas: "#F4EFE6"
  alabaster_card: "#FAF7F1"
  conservatory_forest: "#1F4A38"
  kiln_terracotta: "#B85A3A"
  solar_amber: "#D99B38"
  garden_slate_ink: "#1C221E"
  limestone_muted: "#58605A"
  architectural_hairline: "#D8D0C2"
typography:
  editorial_display_serif_for_hero_heading_section_titles_and_case_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  clean_humanist_sans_serif_for_controls_body_copy_and_drawer_forms: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  technical_monospace_for_dimensions_solar_angles_pricing_figures_and_engineering_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Max-width 1380px editorial container with 24px desktop / 16px mobile outer padding, crisp 1px architectural borders (#D8D0C2), generous 88px vertical section rhythm on desktop (56px mobile), and zero horizontal overflow at both 1440px and 390px."
radius: "Refined architectural geometry: 12px on the 3D viewport frame and primary cards, 8px on controls and toggles, 999px only on small telemetry pills and camera viewpoint chips."
---

# 3D Modular Greenhouse Garden Builder — Design System

## Overview
An editorial architectural showcase and live Three.js 3D configurator for [BRAND], a maker of modular glass conservatories and backyard raised-bed garden structures based in [LOCATION]. Visitors configure frame finishes, bay lengths, automated roof vents, interior cedar benches, raised herb beds, and seasonal sun angles in real time, then open an itemized turnkey build quote drawer.

- Audience: Design-conscious homeowners, kitchen gardeners, botanical collectors, and residential landscape architects planning a permanent backyard conservatory.
- Tone: Calm, architectural, tactile, and precise — like a printed monograph from a master conservatory workshop rather than a generic hardware catalog.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Paper Canvas** `#F4EFE6` — Primary page background with subtle tactile warmth
- **Alabaster Card** `#FAF7F1` — Elevated panels, configurator cards, and quote drawer surfaces
- **Conservatory Forest** `#1F4A38` — Primary brand accent, active architectural pills, CTA fill, and botanical highlights
- **Kiln Terracotta** `#B85A3A` — Secondary warm accent for terracotta planters, solar telemetry tags, and interactive callouts
- **Solar Amber** `#D99B38` — Sun-path arc indicator, golden-hour lighting badge, and passive thermal curve accent
- **Garden Slate Ink** `#1C221E` — High-contrast headlines, primary copy, and crisp architectural rules (WCAG AAA on paper)
- **Limestone Muted** `#58605A` — Secondary descriptions, structural labels, and technical metadata (WCAG AA compliant)
- **Architectural Hairline** `#D8D0C2` — 1px editorial dividers, table borders, and schematic grid lines

## Typography
- **Editorial display serif for hero heading, section titles, and case headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Clean humanist sans-serif for controls, body copy, and drawer forms** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Technical monospace for dimensions, solar angles, pricing figures, and engineering specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Max-width 1380px editorial container with 24px desktop / 16px mobile outer padding, crisp 1px architectural borders (#D8D0C2), generous 88px vertical section rhythm on desktop (56px mobile), and zero horizontal overflow at both 1440px and 390px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural real-time Three.js architectural 3D geometry with generated canvas grain/stone/gravel textures, paired with crisp inline architectural elevation SVGs and Lucide icons. Zero external images or CDN requests.

## Shapes
- Border radius: Refined architectural geometry: 12px on the 3D viewport frame and primary cards, 8px on controls and toggles, 999px only on small telemetry pills and camera viewpoint chips. (token: `full`)

## Components
- Top Architectural Navigation (Sticky 64px top bar on #F4EFE6/95 with backdrop blur and a 1px bottom border (#D8D0C2).)
- Hero 3D Architectural Greenhouse Studio (12-column desktop split (8 cols 3D WebGL stage + 4 cols alabaster configurator rail) inside max-w-[1380px] container; stacks cleanly vertically on mobile with touch-friendly >=44px controls and zero overflow.)
- Material & Joinery Craft Showcase (3-column equal grid on desktop (1-column on mobile) with 1px #D8D0C2 frames on #FAF7F1 alabaster surfaces and editorial numbered index markers (01, 02, 03).)
- Live Synchronized Elevation Schematic & Structural Specs (Asymmetric 7/5 desktop split on an alabaster bordered drafting card; single column on mobile with responsive SVG viewBox.)
- Four-Season Microclimate & Raised-Bed Planting Guide (Tabbed alabaster container with 2-column desktop interior (SVG thermal chart + metrics on left, 2x2 crop guide cards on right), stacking cleanly on mobile.)
- Selected Residential Installations (3-column editorial card grid on desktop, 1-column on mobile.)

## Do's and Don'ts
- Don't: No backend, API endpoints, database calls, or real network form submissions — all quote confirmations and spec downloads run strictly client-side.
- Don't: No external CDN links, Google Fonts <link> tags, external HDRIs, external 3D models (.glb/.gltf), or stock photographs — zero external HTTP requests at runtime.
- Don't: No calendar years, copyright years, or dates anywhere on the frontend UI (use seasonal labels Spring/Summer/Autumn/Winter only).
- Don't: No real greenhouse manufacturer names, trademarks, or recognizable proprietary finials; use only [BRAND] and invented fictional client names.
- Don't: No source maps in production build (build.sourcemap: false) and keep relative Vite base ('./') with dist/ well under 20 MB.
- Don't: Never hide sections with clip-path or opacity: 0 waiting for IntersectionObserver; every section must remain visible by default.
- Don't: Ensure 0px horizontal overflow at both 1440px desktop and 390px mobile viewports, and dispose Three.js renderer/geometries cleanly on unmount.
- Don't: Never mention VibeFather anywhere in site copy except the optional [CREDIT] footer link, and never name any competitor.

## Motion
- Smooth damped Three.js OrbitControls rotation and camera preset transitions (650ms cubic ease-out interpolation between 3/4 Garden, Front Gable, Interior Walk, and Sun Overhead viewpoints)
- Continuous hinged roof vent actuation (lerped vent flap angle 0 to 38 degrees when automation mode or vent opening slider changes)
- Real-time directional sun light orbital sweep with live shadow-map projection across interior gravel, pavers, and raised beds as season and hour sliders move
- Subtle tactile button press detent (150ms scale 0.98) and smooth slide-over quote drawer transition (280ms cubic-bezier(0.22, 1, 0.36, 1))
- Respect prefers-reduced-motion: disable idle turntable drift and shorten camera/drawer transitions to instant snaps

## Imagery
100% procedural real-time Three.js architectural 3D geometry with generated canvas grain/stone/gravel textures, paired with crisp inline architectural elevation SVGs and Lucide icons. Zero external images or CDN requests.

## Tone
Calm, architectural, tactile, and precise — like a printed monograph from a master conservatory workshop rather than a generic hardware catalog.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-greenhouse-garden-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
