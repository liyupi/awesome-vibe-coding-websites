---
name: "3D Alpine Timber Sauna Configurator"
rounded: "full"
colors:
  birch_paper: "#F3EEE6"
  pale_aspen: "#FAF7F2"
  charred_cedar: "#1C1917"
  volcanic_ember: "#D45123"
  fjord_slate: "#2B5B6C"
  nordic_pine: "#3D5A47"
  warm_birch_border: "#D8CFC2"
  granite_mist: "#6E6A63"
typography:
  display_headings_and_architectural_section_titles: { family: "Fraunces", weights: [400, 500, 600] }
  ui_controls_material_notes_and_editorial_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  thermodynamics_telemetry_kw_ratings_u_values_and_quote_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100svh interactive 3D cliffside hero stage (minimum 720px on desktop, 560px on mobile) with 20px outer HUD safe margins and crisp 16px internal panel rhythm; below the 3D stage, calm 88px vertical editorial spacing within a 1280px max-width Nordic architectural grid with 24px gutters and 1px hairline dividers."
radius: "Tactile Nordic architectural corners: 12px for floating translucent HUD panels and dossier cards, 8px for wood/cladding swatches and camera framing pills, 999px only for compact status pills and live steam/audio indicators, and crisp 4px for tabular engineering cells."
---

# 3D Alpine Timber Sauna Configurator — Design System

## Overview
Build a museum-grade Nordic luxury Three.js 3D panoramic cliffside timber sauna cabin configurator and thermal comfort simulator for [BRAND] ([CITY]). The centerpiece is a full-viewport real-time WebGL architectural sauna cabin cantilevered over a faceted alpine granite promontory, featuring procedural charred-cedar and pale-aspen PBR timber textures, frameless triple-glazed panoramic windows, L-tiered slatted benches with warm indirect backrest light, a glowing volcanic-rock stove (switchable between Wood-Fired Hearth with chimney flue and Architectural Electric Pillar), continuous rising animated steam plumes with an interactive Cast Löyly Water ladle trigger, a smooth vertical removable cutaway roof view, and an optional cantilevered cedar cold-plunge deck add-on. Tactile minimal birch-paper HUD panels let architects and homeowners customize exterior cladding, interior wood species, stove power (kW), outdoor alpine temperature, panoramic window orientation, and cutaway inspection mode while driving a real-time heat-up time, kWh/wood consumption, and thermal stratification calculator. Include an optional procedural Web Audio API crackling hearth and steam-hiss soundscape (strictly gesture-gated with a visible mute toggle), offline 2x framed PNG render export, print-ready architectural quote PDF layout, and an editorial thermodynamics dossier below the stage. Keep all brand strings, timber specifications, physics constants, pricing tiers, and FAQs inside one src/content.ts module so swapping [BRAND], [CITY], [TAGLINE], [PRIMARY_CTA], and [STUDIO_EMAIL] updates every view cleanly.

- Audience: Luxury alpine homeowners, boutique hospitality and wellness resort developers, Scandinavian residential architects, and landscape specifiers evaluating prefabricated timber sauna structures.
- Tone: Architectural, tactile, serene, and physically grounded—combining Scandinavian material restraint with verifiable building-physics rigor.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Birch Paper** `#F3EEE6` — Primary warm Nordic editorial paper canvas, translucent HUD rails, and printable spec backdrop
- **Pale Aspen** `#FAF7F2` — Elevated architectural cards, specification tables, and crisp light interior wood reference
- **Charred Cedar** `#1C1917` — Primary display/body ink, architectural rules, and dark Shou Sugi Ban exterior reference
- **Volcanic Ember** `#D45123` — Primary CTA accent, glowing volcanic stove highlight, Cast Löyly trigger, and upper-bench thermal curve
- **Fjord Slate** `#2B5B6C` — Glacial cold-plunge accent, panoramic triple-glazing telemetry, and Electric Pillar stove highlight
- **Nordic Pine** `#3D5A47` — Thermal envelope efficiency badge, wood-fiber insulation callout, and optimal ventilation indicator
- **Warm Birch Border** `#D8CFC2` — 1px tactile hairline dividers, swatch borders, and architectural ledger grid lines
- **Granite Mist** `#6E6A63` — Secondary engineering notes, axis ticks, and muted architectural annotations

## Typography
- **Display headings and architectural section titles** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **UI controls, material notes, and editorial prose** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Thermodynamics telemetry, kW ratings, U-values, and quote pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100svh interactive 3D cliffside hero stage (minimum 720px on desktop, 560px on mobile) with 20px outer HUD safe margins and crisp 16px internal panel rhythm; below the 3D stage, calm 88px vertical editorial spacing within a 1280px max-width Nordic architectural grid with 24px gutters and 1px hairline dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL 3D architectural cliffside cabin scene with offscreen Canvas2D-synthesized PBR wood, charred cedar, granite rock, snow, volcanic stone, and steam-puff textures, paired with an interactive inline SVG thermal stratification & wall-envelope cutaway schematic and a live SVG heat-up curve chart. Zero external image or HDRI fetches.

## Shapes
- Border radius: Tactile Nordic architectural corners: 12px for floating translucent HUD panels and dossier cards, 8px for wood/cladding swatches and camera framing pills, 999px only for compact status pills and live steam/audio indicators, and crisp 4px for tabular engineering cells. (token: `full`)

## Components
- Nordic Masthead & Audio/Snapshot Bar (Sticky/fixed 64px top bar with translucent Birch Paper backdrop (`rgba(243, 238, 230, 0.86)`, backdrop-blur 12px) and 1px Warm Birch Border bottom hairline, centered up to 1440px with 20px horizontal inset.)
- Interactive Three.js 3D Alpine Timber Sauna Viewport (100% width hero stage (`height: 100svh`, minimum 720px on desktop; 560px canvas height on mobile with configurator controls neatly stacked below so mobile has zero clutter or horizontal overflow). Initial default camera frames a dramatic 3/4 alpine elevation showing the cantilevered charred-cedar cabin, warm glowing interior benches through panoramic glass, glowing stove, rising steam, and granite cliff backdrop immediately on load.)
- Floating Timber, Stove & Thermal Configurator Dock (332px wide floating right rail on desktop (`top: 80px`, `right: 20px`, `max-height: calc(100svh - 104px)`, internal vertical scroll if viewport is compact); full-width structured control panel below the 3D canvas on mobile (`< 1024px`).)
- Thermodynamics Simulator, Airflow Cutaway & Heat-Up Curve (Max-width 1280px centered container with 88px vertical padding; 12-column grid placing the interactive SVG architectural airflow cutaway on 7 columns and the live reactive SVG heat-up chart + physics ledger on 5 columns (stacking cleanly on mobile).)
- Nordic Timber & Stove Craft Atelier (3-column balanced card grid for timber library followed by a 2-column comparison ledger on desktop; clean single-column stack on mobile with 1px Warm Birch Border frames and 12px radius.)
- Bespoke Architect Quote, Export Suite & Site Assessment Drawer (Split 7/5 layout on desktop: itemized architectural quote ledger & export buttons on the left, studio consultation callout card & 4-item FAQ accordion on the right; single-column flow on mobile.)

## Do's and Don'ts
- Don't: No backend, no server routes, no external API requests, and no forms that submit over the network—the site assessment modal must validate and confirm 100% locally in the browser.
- Don't: No external CDN scripts, stylesheets, Google Fonts links, HDRI environment maps, GLTF models, stock photographs, or external audio files—all assets, PBR textures, and optional Web Audio hearth/steam effects must be bundled locally or synthesized in code.
- Don't: No fragile WebGL2 HalfFloatType render targets, PMREMGenerator, RoomEnvironment, or heavy EffectComposer post-processing passes that risk black-screen crashes under headless Chromium SwiftShader—use crisp physically-tuned Hemisphere/Directional/Point lighting with ACESFilmicToneMapping and PCFSoftShadowMap.
- Don't: No calendar years (such as 2024, 2025, 2026, or 2027), copyright dates, or date stamps anywhere in the UI, exported PNG title block, printable PDF quote, or footer.
- Don't: No real Nordic sauna manufacturers, stove brands, architectural firms, trademarked material names, or competitor names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false), no absolute root asset paths (always Vite base: './'), and keep total dist/ size well under 20 MB.
- Don't: Never start Web Audio synthesis before an explicit user gesture; always expose a clearly labeled mute/unmute toggle in the top bar.
- Don't: Never hide sections with opacity: 0 or clip-path waiting on IntersectionObserver triggers—all sections must render visible immediately on load and scroll, with zero horizontal overflow and zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Never obscure the 3D alpine sauna cabin behind modal dialogs or banners on first paint—the glowing cantilevered cliffside cabin with panoramic glazing, volcanic stove, and rising steam must be immediately visible and interactive on load.

## Motion
- Continuous 60fps Three.js render loop animating rising soft-alpha volumetric steam plumes above the volcanic stove, subtle ember glow flicker, gentle chimney smoke wisps in Wood-Fired mode, and sparse drifting alpine snow motes
- Smooth 700ms ease-out vertical cutaway roof elevation (+2.4m) and opacity fade revealing structural timber rafters, insulation layering, slatted L-tier pale-aspen benches, and interior hearth geometry
- Interactive Cast Löyly Water burst (via HUD pill or clicking the 3D stove directly): dispatches 65 billowing volumetric steam particles rising toward the ceiling, pulses volcanic-stone ember radiance, plays synthesized Web Audio steam hiss when audio is enabled, and briefly elevates live perceived-humidity telemetry
- Smooth 800ms damped camera position and target interpolation across four architectural viewpoints (Cliffside Exterior, Cutaway Interior, Volcanic Stove Close-Up, Cold-Plunge Terrace)
- Instant zero-jank live material swaps for exterior cladding, interior timber species, Wood-Fired vs Electric stove assemblies, panoramic glass orientation, and cantilevered cold-plunge deck visibility
- Full prefers-reduced-motion compliance: calms ambient snow drift and reduces steam turbulence while maintaining instant cutaway inspection, orbit controls, and full visibility of all content

## Imagery
100% procedural WebGL 3D architectural cliffside cabin scene with offscreen Canvas2D-synthesized PBR wood, charred cedar, granite rock, snow, volcanic stone, and steam-puff textures, paired with an interactive inline SVG thermal stratification & wall-envelope cutaway schematic and a live SVG heat-up curve chart. Zero external image or HDRI fetches.

## Tone
Architectural, tactile, serene, and physically grounded—combining Scandinavian material restraint with verifiable building-physics rigor.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-alpine-timber-sauna-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
