---
name: "3D Architectural Pergola Patio Builder"
rounded: "full"
colors:
  warm_drafting_paper: "#F4EFE6"
  sunlit_plaster_surface: "#FAF7F1"
  limestone_hairline: "#D9D0C1"
  espresso_architectural_ink: "#1F1D1A"
  muted_stone_slate: "#5E584F"
  terracotta_kiln_clay: "#C25732"
  mediterranean_olive_sage: "#3A5A44"
  solar_gold: "#D4952A"
typography:
  architectural_display: { family: "Fraunces", weights: [400, 500, 600] }
  ui_editorial_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  dimensions_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1380px editorial grid for the configurator studio and 1200px container for lower monograph sections; generous 80px–104px vertical section rhythm on desktop, 48px on mobile; crisp 1px architectural rule lines separating control groups with 16px–24px internal padding."
radius: "Crisp architectural geometry: 2px–4px corners on studio viewport frames, technical panels, and spec tables; 999px pill controls strictly for solar preset chips, camera view pills, and status badges."
---

# 3D Architectural Pergola Patio Builder — Design System

## Overview
A flagship architectural e-commerce website and interactive Three.js 3D configurator for [BRAND], a maker of precision-extruded motorized louvered aluminum pergolas and outdoor patio pavilions. The first screen anchors a sunlit 3D patio viewport beside tactile drafting-table controls that adjust dimensions, powder-coat finishes, motorized louver tilt, live sun-angle shadow stripes, and modular shade/lighting upgrades with real-time itemized quoting. Below the studio, editorial architectural sections present engineering cross-sections, finish specimens, loadable courtyard case studies, fabrication stages, and technical FAQs.

- Audience: Homeowners, landscape architects, hospitality designers, and residential builders specifying custom outdoor shade structures and motorized patio pavilions.
- Tone: Calm, exact, sunlit architectural monograph — grounded in structural numbers, tactile materials, and honest pricing without sales hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Drafting Paper** `#F4EFE6` — Primary page ground evoking heavy cotton architectural paper
- **Sunlit Plaster Surface** `#FAF7F1` — Elevated panel cards, control drawer, and spec-sheet surface
- **Limestone Hairline** `#D9D0C1` — 1px architectural drafting borders, table rules, and technical dividers
- **Espresso Architectural Ink** `#1F1D1A` — Primary headings, body typography, and active technical readouts (WCAG AAA on warm paper)
- **Muted Stone Slate** `#5E584F` — Secondary labels, engineering captions, and unit annotations
- **Terracotta Kiln Clay** `#C25732` — Signature architectural accent for primary CTAs, active louver indicators, and solar arc highlights
- **Mediterranean Olive Sage** `#3A5A44` — Secondary botanical accent for weather-seal badges, shade efficiency gauges, and 3D courtyard planters
- **Solar Gold** `#D4952A` — Sun-position slider track, warm LED cove indicator, and golden-hour highlight

## Typography
- **Architectural Display** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **UI & Editorial Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Dimensions & Telemetry** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1380px editorial grid for the configurator studio and 1200px container for lower monograph sections; generous 80px–104px vertical section rhythm on desktop, 48px on mobile; crisp 1px architectural rule lines separating control groups with 16px–24px internal padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time Three.js architectural visualization + custom procedural CanvasTextures (warm travertine stone pavers with subtle mortar joints, oiled teak deck planks with natural wood grain, brushed powder-coated aluminum, warm stucco plaster courtyard wall) paired with minimalist 3D patio lounge furniture, ceramic olive planters, and precision technical SVG orthographic cross-sections. Zero third-party stock photography.

## Shapes
- Border radius: Crisp architectural geometry: 2px–4px corners on studio viewport frames, technical panels, and spec tables; 999px pill controls strictly for solar preset chips, camera view pills, and status badges. (token: `full`)

## Components
- Architectural Top Bar (Sticky 64px top bar on translucent warm paper (#F4EFE6/92 with backdrop-blur), bottom 1px #D9D0C1 architectural rule, mobile hamburger drawer below 900px.)
- 3D Pergola & Patio Configurator Studio (Hero) (Full-bleed 1380px split studio: 8-col Three.js canvas framed in 1px #D9D0C1 border on the left (height ~620px on 1440px desktop), 4-col sunlit plaster control rail on the right; stacks cleanly on mobile with 3D viewport on top and full-width controls beneath.)
- Engineering Cutaway & Louver Mechanics (12-column asymmetric monograph split: 7-col warm-paper blueprint SVG diagram with interactive numbered callout markers on the left, 5-col structured specification readout and key load badges on the right.)
- Powder-Coat Finishes & Weather Specimens (5-column responsive specimen grid on desktop (2-column on tablet, single stack on mobile) framed by crisp 1px #D9D0C1 dividers and monospace specimen codes.)
- Built Courtyard Case Studies (Loadable Presets) (3-column architectural case-study grid with crisp top orthographic SVG elevation header, structured spec rows, and bottom terracotta action link.)
- Fabrication & Site Installation Timeline (4-column horizontal numbered timeline separated by 1px hairline verticals on desktop, stacked vertical rule layout on mobile.)

## Do's and Don'ts
- Don't: Do not include any calendar years or dates (such as 2024, 2025, 2026, 2027, or copyright years) anywhere in the visible UI, quote sheet, or footer.
- Don't: Do not mention any real pergola, shade structure, aluminum extrusion, or outdoor furniture brands or trademarks.
- Don't: Do not load external CDN scripts, external fonts, external HDRIs, or remote stock images; keep every texture, icon, and font 100% local and procedural.
- Don't: Do not generate source maps in dist/ and keep dist/ cleanly under 20 MB with relative base: './' asset paths.
- Don't: Do not use a dark cyberpunk or gaming HUD look; preserve the warm drafting-paper, sunlit daylight architectural monograph identity.
- Don't: Do not hide any content section at opacity 0 or clip-path inset waiting for an IntersectionObserver reveal; every section must render visible by default.
- Don't: Do not add backend API calls, analytics, or forms that submit to external servers; keep all quote actions and preset loading purely client-side.

## Motion
- Smooth spring-interpolated 3D louver blade rotation (lerp factor ~0.12 per frame) when dragging the tilt slider or clicking rain/shade/open presets so all extruded aluminum blades pivot in unison with visible torque-bar motion
- Continuous directional sun-arc interpolation updating shadow matrix, sky gradient backdrop, ambient fill tint, and warm LED cove intensity smoothly across morning, noon, golden hour, and evening dusk
- Motorized wind screen smoothly unrolls vertically along the bay tracks (0% to 85% drop height) when toggled on, and slatted cedar privacy wall fades/slides into position cleanly
- Subtle 220ms cubic-bezier(0.22, 1, 0.36, 1) hover detents on finish swatches, preset buttons, and hotspot engineering tabs; full prefers-reduced-motion support pauses auto-orbit and snaps transitions cleanly

## Imagery
100% real-time Three.js architectural visualization + custom procedural CanvasTextures (warm travertine stone pavers with subtle mortar joints, oiled teak deck planks with natural wood grain, brushed powder-coated aluminum, warm stucco plaster courtyard wall) paired with minimalist 3D patio lounge furniture, ceramic olive planters, and precision technical SVG orthographic cross-sections. Zero third-party stock photography.

## Tone
Calm, exact, sunlit architectural monograph — grounded in structural numbers, tactile materials, and honest pricing without sales hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-architectural-pergola-patio-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
