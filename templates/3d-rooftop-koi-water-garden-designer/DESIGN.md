---
name: "3D Rooftop Koi Water Garden Designer"
rounded: "full"
colors:
  washi_paper: "#F4EFE6"
  warm_alabaster: "#FAF7F2"
  basalt_ink: "#161B1D"
  pond_jade: "#1E5B55"
  kohaku_vermilion: "#C84228"
  hinoki_gold: "#C48B3B"
  moss_celadon: "#4D7358"
  stone_hairline: "#D6CEC0"
typography:
  display_headings_and_editorial_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  interface_controls_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  hydraulic_telemetry_dimensions_and_pricing_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100svh interactive 3D hero stage (minimum 720px on desktop, 560px on mobile) with 20px outer HUD safe insets and 16px internal panel rhythm; below the stage, generous 88px vertical section cadence inside a 1280px max-width architectural editorial grid with 24px gutters and crisp 1px hairline dividers."
radius: "Refined architectural corners: 12px for floating translucent HUD cards and specification containers, 8px for material swatches and camera pills, 999px only for compact status dots and feed/audio badges, and crisp 4px for tabular engineering cells."
---

# 3D Rooftop Koi Water Garden Designer — Design System

## Overview
Build a museum-grade, interactive Three.js 3D architectural rooftop koi water garden configurator and specification studio for [BRAND] ([CITY]). The centerpiece is a full-viewport real-time WebGL rooftop courtyard featuring a procedural stepped basalt pond basin, an animated cascading slate waterfall weir with mist spray, an arched mortise-and-tenon timber bridge, undulating V-notched lily pads with lotus blossoms, a sculpted overhanging Japanese maple canopy, carved stone lanterns, and twelve fluidly swimming procedural multi-segment 3D koi fish (Kohaku, Taisho Sanke, and Golden Yamabuki Ogon) that gracefully school toward user clicks on the water surface. Translucent warm washi-paper HUD panels let visitors adjust basin stone, bridge timber, lighting hour (Morning Mist, Golden Noon, Lantern Dusk), weir flow rate, koi count, and pond depth while computing live bio-filter water clarity, dissolved oxygen, turnover time, and rooftop structural load. Include a procedural Web Audio API waterfall and water-drop ambient soundscape with a clear mute toggle, 2x PNG snapshot export, print-ready specification sheet, and a calm Japanese editorial dossier below the stage. Centralize all editable copy, material specs, engineering constants, and koi lineage data in a single src/content.ts file so swapping [BRAND], [CITY], [TAGLINE], [PRIMARY_CTA], and [STUDIO_EMAIL] seamlessly re-themes every section.

- Audience: Architectural landscape clients, penthouse and boutique-hotel developers, residential sanctuary architects, and design-minded homeowners commissioning custom rooftop water ecosystems.
- Tone: Serene, architectural, tactile, and deeply technical—resembling a Kyoto landscape architecture monograph paired with a precision hydraulic instrument.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Washi Paper** `#F4EFE6` — Primary editorial background, floating translucent studio HUD panels, and specification sheet canvas
- **Warm Alabaster** `#FAF7F2` — Elevated cards, specification table rows, and high-contrast input surfaces
- **Basalt Ink** `#161B1D` — Primary display and body typography, architectural drafting lines, and dark stone reference
- **Pond Jade** `#1E5B55` — Water clarity highlights, active hydraulic filter states, emerald depth accents, and secondary action fills
- **Kohaku Vermilion** `#C84228` — Primary interactive CTA accent, Hanko-inspired seal mark, maple foliage, and Kohaku koi highlight
- **Hinoki Gold** `#C48B3B` — Lantern dusk glow indicators, Yamabuki Ogon koi accent, and warm cypress material highlights
- **Moss Celadon** `#4D7358` — Bio-filter optimal status badges, lily-pad botanical tags, and ecological equilibrium metrics
- **Stone Hairline** `#D6CEC0` — 1px architectural border dividers, ledger rules, and subtle HUD card frames

## Typography
- **Display headings and editorial titles** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Interface controls and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Hydraulic telemetry, dimensions, and pricing figures** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100svh interactive 3D hero stage (minimum 720px on desktop, 560px on mobile) with 20px outer HUD safe insets and 16px internal panel rhythm; below the stage, generous 88px vertical section cadence inside a 1280px max-width architectural editorial grid with 24px gutters and crisp 1px hairline dividers.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL 3D architectural scene paired with offscreen Canvas2D-synthesized PBR textures (flamed basalt, Kyoto pale granite, moss slate, Hinoki cypress, Shou Sugi Ban charred cedar, weathered teak, organic Kohaku/Sanke/Yamabuki koi scale patterns, veined lily pads, and water caustics) plus crisp inline SVG botanical specimen plates and a bio-filter hydraulic cutaway diagram. Zero external image or HDRI downloads.

## Shapes
- Border radius: Refined architectural corners: 12px for floating translucent HUD cards and specification containers, 8px for material swatches and camera pills, 999px only for compact status dots and feed/audio badges, and crisp 4px for tabular engineering cells. (token: `full`)

## Components
- Architectural Masthead & Audio/Export Toolbar (Fixed/sticky 64px top bar inside the hero with translucent Washi Paper backdrop (`rgba(244, 239, 230, 0.84)`, backdrop-blur 12px) and 1px Stone Hairline bottom border, max-width 1440px centered with 20px horizontal padding.)
- Interactive Three.js 3D Rooftop Koi Water Garden Viewport (100% width hero stage (`height: 100svh`, min-height 720px on desktop; 560px canvas height on mobile with controls cleanly stacked below so nothing obscures the 3D garden or overflows horizontally). Default initial camera frames the entire courtyard at an elevated 3/4 architectural isometric-cinematic perspective showcasing bridge, waterfall, overhanging maple, stone lanterns, and all 12 swimming koi simultaneously.)
- Floating Material, Atmosphere & Hydraulic Configurator Dock (328px wide floating right rail on desktop (`top: 80px`, `right: 20px`, `max-height: calc(100svh - 104px)`, internal vertical scroll if viewport is short); full-width structured control panel below the 3D canvas on mobile (`< 1024px`).)
- Bio-Filter Hydraulic Schematic & Structural Engineering Dossier (Max-width 1280px centered editorial container on #F4EFE6 paper with 88px vertical padding; 12-column grid placing the interactive SVG hydraulic cutaway on 7 columns and the live JetBrains Mono engineering ledger on 5 columns (stacking cleanly on mobile).)
- Living Koi Lineage Ledger & Material Finish Atelier (3-column balanced editorial card grid on desktop, 1-column stack on mobile; cards sit on Warm Alabaster (#FAF7F2) with 1px Stone Hairline borders, 12px radius, and restrained typographic hierarchy.)
- Architectural Estimate Calculator, Export Bar & Commission Drawer (Split 7/5 layout on desktop: itemized engineering table & export bar on the left, studio consultation card & architectural FAQ accordion on the right; single-column flow on mobile.)

## Do's and Don'ts
- Don't: No backend, no server routes, no external API calls, and no forms that submit over the network—the consultation drawer must run 100% client-side with local confirmation state.
- Don't: No external CDN scripts, stylesheets, Google Fonts links, HDRI environment maps, GLTF models, stock photos, or external audio MP3/WAV files—everything must be bundled locally or generated procedurally in code.
- Don't: No fragile WebGL2 HalfFloatType render targets, PMREMGenerator, RoomEnvironment, or heavy EffectComposer post-processing passes that risk black-screen crashes under headless Chromium SwiftShader—use crisp physically-tuned Hemisphere/Directional/Point lighting with ACESFilmicToneMapping and PCFSoftShadowMap.
- Don't: No calendar years (such as 2024, 2025, 2026, or 2027), copyright dates, or date stamps anywhere in the UI, exported snapshot block, print sheet, or footer.
- Don't: No real architectural firms, koi breeders, stone/pump manufacturers, trademarked brand names, or competitor names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false), no absolute root asset URLs (always Vite base: './'), and keep total dist/ bundle well under 20 MB.
- Don't: Never start Web Audio playback before an explicit user gesture; always expose a clearly labeled mute/unmute soundscape toggle in the top bar.
- Don't: Never hide sections with opacity: 0 or clip-path waiting on IntersectionObserver triggers—all content must render visible immediately on load and scroll, and both 1440x900 desktop and 390x844 mobile must have zero horizontal overflow and zero console errors.
- Don't: Never leave the 3D pond obstructed by modal overlays or cookie banners on first paint—the full rooftop koi garden with swimming 3D fish, cascading weir, bridge, and maple canopy must be immediately visible and animated on load.

## Motion
- Continuous 60fps Three.js render loop driving 12 articulated koi fish with phase-shifted traveling sine-wave body and caudal-tail undulation proportional to instantaneous swim speed
- Interactive water raycasting: clicking the pond surface triggers expanding circular GLSL ripple waves (up to 8 concurrent rings), drops buoyant golden feed pellets, and smoothly curves nearby koi into gentle schooling orbits toward the ripple point
- Animated cascading waterfall weir with continuous scrolling foam flow shader, 120 rising/falling splash mist particles, churning plunge-pool whitewater ring, and drifting fallen maple leaf particles
- Smooth 850ms cubic-out camera target and position interpolation when switching among the four preset architectural viewpoints (Courtyard Overview, Bridge & Koi Close-Up, Waterfall Weir, Lantern Canopy)
- Smooth 600ms color and intensity interpolation across Morning Mist, Golden Noon, and Lantern Dusk lighting presets, including warm flickering point-light cores inside the carved stone lanterns
- Full prefers-reduced-motion compliance: slows ambient water drift and disables camera auto-sway while keeping 3D rendering, orbit controls, and click interactions fully visible and immediate

## Imagery
100% procedural WebGL 3D architectural scene paired with offscreen Canvas2D-synthesized PBR textures (flamed basalt, Kyoto pale granite, moss slate, Hinoki cypress, Shou Sugi Ban charred cedar, weathered teak, organic Kohaku/Sanke/Yamabuki koi scale patterns, veined lily pads, and water caustics) plus crisp inline SVG botanical specimen plates and a bio-filter hydraulic cutaway diagram. Zero external image or HDRI downloads.

## Tone
Serene, architectural, tactile, and deeply technical—resembling a Kyoto landscape architecture monograph paired with a precision hydraulic instrument.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-rooftop-koi-water-garden-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
