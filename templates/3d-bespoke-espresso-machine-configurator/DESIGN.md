---
name: "3D Bespoke Espresso Machine Configurator"
rounded: "full"
colors:
  warm_linen_paper: "#F5EFE6"
  travertine_panel: "#EAE0D1"
  roasted_espresso_ink: "#1E1713"
  umber_slate: "#5E4F45"
  burnished_copper: "#B85324"
  aged_brushed_brass: "#B98B38"
  florentine_forest: "#1D4A3B"
  hairline_warm_stone: "#D4C6B4"
typography:
  display_headings_and_atelier_logotype: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_controls_descriptions_and_material_catalog: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  pressure_telemetry_pid_readouts_prices_and_build_serial_codes: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-viewport desktop atelier studio (100dvh split: 68% interactive 3D stage on left, 420px scrollable tactile configurator rail on right; 56px slim top bar; 16px-20px interior card padding and crisp 1px architectural stone dividers). On mobile (< 1024px), clean vertical stack with a 54vh (min 360px) 3D stage above the tabbed configurator dock with generous 44px minimum touch targets and zero horizontal overflow."
radius: "Crisp precision instrument geometry: 12px outer studio panels, 8px tactile material swatch cards and sliders, 9999px pill toggles for camera presets and stage triggers."
---

# 3D Bespoke Espresso Machine Configurator — Design System

## Overview
Build a museum-grade interactive Three.js 3D bespoke dual-boiler lever espresso machine configurator and live extraction physics studio for [BRAND] showcasing the [MODEL_NAME] crafted in [ATELIER_CITY]. Visitors orbit and inspect a fully procedural 3D machine with custom finishes, toggle an internal dual-boiler X-Ray cutaway with animated thermal plumbing and clickable engineering callouts, pull the interactive 3D brew lever to run a real-time 9-bar pressure-profiling extraction with animated golden crema pouring into a glass demitasse and synchronized analog brass gauges, listen to synthesized Web Audio pump and steam acoustics, and export a bespoke PNG specification sheet or printable PDF atelier quote.

- Audience: Discerning home espresso enthusiasts, specialty cafe founders, industrial design collectors, and bespoke hardware buyers configuring made-to-order machines.
- Tone: Refined Milanese industrial atelier—warm, tactile, mechanically authoritative, restrained, and exact.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Linen Paper** `#F5EFE6` — Primary studio backdrop, page canvas, and sunlit atelier surface
- **Travertine Panel** `#EAE0D1` — Configurator dock cards, recessed instrument wells, and plinth tone
- **Roasted Espresso Ink** `#1E1713` — Primary headings, high-contrast display typography, and primary dark actions
- **Umber Slate** `#5E4F45` — Secondary labels, technical captions, and metadata readouts (WCAG AA on linen)
- **Burnished Copper** `#B85324` — Primary terracotta-copper accent for live brew pressure curves, primary CTAs, and active toggles
- **Aged Brushed Brass** `#B98B38` — Gauge accents, nameplate trim, golden crema indicators, and luxury metallic details
- **Florentine Forest** `#1D4A3B` — Secondary strong heritage accent for sweet-spot extraction status, active camera pills, and enamel finish
- **Hairline Warm Stone** `#D4C6B4` — 1px architectural dividers, gauge borders, and tactile control outlines

## Typography
- **Display headings and atelier logotype** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **UI controls, descriptions, and material catalog** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Pressure telemetry, PID readouts, prices, and build serial codes** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-viewport desktop atelier studio (100dvh split: 68% interactive 3D stage on left, 420px scrollable tactile configurator rail on right; 56px slim top bar; 16px-20px interior card padding and crisp 1px architectural stone dividers). On mobile (< 1024px), clean vertical stack with a 54vh (min 360px) 3D stage above the tabbed configurator dock with generous 44px minimum touch targets and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js industrial geometry and dynamically generated HTML5 Canvas PBR textures (turned timber wood grain, brushed metalwork, hammered copper, dual analog pressure dial faces, and live laser-etched brass badge) paired with crisp Lucide icons and SVG extraction oscilloscope curves. Zero external images, zero CDN HDRIs, zero third-party 3D model files.

## Shapes
- Border radius: Crisp precision instrument geometry: 12px outer studio panels, 8px tactile material swatch cards and sliders, 9999px pill toggles for camera presets and stage triggers. (token: `full`)

## Components
- Top Atelier Navigation & Studio Bar (Fixed-height 56px top bar on #F5EFE6/95 backdrop with 1px bottom hairline #D4C6B4, crisp flex distribution, zero search inputs or marketing clutter, responsive wrapping/icon compaction at 390px mobile.)
- Procedural Three.js 3D Espresso Machine Stage (Dominant left canvas region (approx 68% width, full remaining height on 1440x900 desktop; 54vh min 380px full-width on 390x844 mobile). Includes a compact semi-translucent warm-paper telemetry HUD strip pinned top-left of the stage (Brew Bar, Steam Bar, PID Temp, Shot Timer, Yield g) and a floating tactile Direct Extraction Action Pill pinned bottom-center of the stage ('Pull 9-Bar Shot' / 'Stop Shot' primary copper button, smooth 'Lever' manual pull slider 0-100%, 'Purge Steam' button, and 'Reset Orbit' icon button). Ensure overlay HUDs never obscure the center of the machine at either 1440x900 or 390x844.)
- Tactile Configurator Dock — Tab 1: Bespoke Materials & Engraving (Right 420px dock panel on desktop (internally scrollable while keeping the tab switcher and live total bar pinned); full-width section below the 3D canvas on mobile with responsive 2-column swatch grids.)
- Tactile Configurator Dock — Tab 2: Live Extraction Physics & Telemetry (Clean stacked instrument modules inside the right configurator dock using hairline stone borders, JetBrains Mono tabular numerals (tabular-nums), and an uncluttered 210px-tall responsive SVG telemetry chart.)
- Tactile Configurator Dock — Tab 3: Engineering Dossier & Offline Quote Export (Editorial ledger layout with crisp horizontal rules, tabular pricing alignment, 2-column technical specification grid, and full-width primary Copper + secondary Espresso Ink export buttons.)
- Printable Warm-Editorial Specification Sheet (@media print) (Clean A4/Letter single-page print layout using dark espresso ink on crisp paper with balanced 2-column top showcase + specification ledger below.)

## Do's and Don'ts
- Don't: Never mention or imitate any real espresso machine brands, appliance companies, commercial model codes (including E61), or real industrial designers; keep [BRAND] and [MODEL_NAME] 100% original and fictional.
- Don't: Never display any hardcoded calendar years or dates anywhere in the UI, engraving defaults, serial codes, printed quotes, or footer copy.
- Don't: Never use external CDN scripts, stylesheets, Google Fonts links, external HDRI .hdr/.exr files, third-party .glb/.gltf downloads, or external .mp3/.wav audio URLs.
- Don't: Never use fragile HalfFloatType or PMREMGenerator pipelines that can crash or render a black canvas under headless Chromium or software WebGL; use a procedural CanvasTexture equirectangular studio reflection map paired with balanced physical directional, spot, and hemisphere lights.
- Don't: Never add backend calls, API routes, authentication, analytics, or external form submissions; keep every feature including PNG spec sheet export, print quote, clipboard copy, and Web Audio synthesis 100% client-side offline.
- Don't: Never emit source maps in production builds (build.sourcemap must be false) and keep total dist/ size well under 20 MB.
- Don't: Never use clip-path or opacity:0 intersection-observer traps that leave sections hidden on initial load; ensure the 3D machine renders immediately on the first screen at both 1440x900 desktop and 390x844 mobile with zero console errors or horizontal overflow.
- Don't: Never auto-play Web Audio before a user interaction; unlock AudioContext cleanly on the first click/pointer gesture and always provide a clearly labeled mute/unmute toggle.
- Don't: Never mention VibeFather inside the generated site copy except the optional subtle [CREDIT] link.

## Motion
- Smooth exponential camera damping (lerp factor ~0.08 per frame) when transitioning between Hero 3/4, Grouphead Close-Up, Top Gallery, Steam & Gauges, and X-Ray Cutaway presets, immediately yielding control when the user drags to orbit.
- Continuous 60fps mechanical animation on the 3D machine: spring-loaded brew lever rotation (0 to 62 degrees), smooth dual analog brass gauge needle deflection, glossy animated espresso crema stream pouring into the glass demitasse with rising liquid and hazelnut foam surface, gentle rising translucent steam wisps on purge, and animated thermal fluid pulses inside the X-Ray boiler plumbing.
- Tactile micro-interactions on material swatches, toggle pills, and lever controls with subtle 150ms cubic-bezier(0.22, 1, 0.36, 1) transitions and press detents.
- Full prefers-reduced-motion compliance: when enabled, disable idle turntable drift and steam particle motion while keeping manual orbit, instant camera preset jumps, X-Ray inspection, and live telemetry fully functional.

## Imagery
100% procedural WebGL Three.js industrial geometry and dynamically generated HTML5 Canvas PBR textures (turned timber wood grain, brushed metalwork, hammered copper, dual analog pressure dial faces, and live laser-etched brass badge) paired with crisp Lucide icons and SVG extraction oscilloscope curves. Zero external images, zero CDN HDRIs, zero third-party 3D model files.

## Tone
Refined Milanese industrial atelier—warm, tactile, mechanically authoritative, restrained, and exact.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-espresso-machine-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
