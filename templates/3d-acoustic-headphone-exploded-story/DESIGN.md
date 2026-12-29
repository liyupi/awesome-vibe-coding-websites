---
name: "3D Acoustic Headphone Exploded Story"
rounded: "full"
colors:
  alabaster_studio: "#F2F5F9"
  optical_frost: "#FFFFFF"
  precision_slate_ink: "#101723"
  acoustic_cobalt: "#1D5EF2"
  voice_coil_copper: "#C96A34"
  titanium_mist: "#DCE3EE"
  graphite_technical: "#4B586B"
typography:
  sculptural_hardware_display_chapter_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  editorial_body_copy_interactive_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  frequency_readouts_tolerances_layer_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Crisp Swiss 8px spacing cadence: max-width 1320px containers with 20px mobile / 48px desktop horizontal padding, generous 96px section cadence below the sticky exploded story, and restrained frosted HUD docks pinned cleanly along viewport corners so the 3D headphone commands central negative space."
radius: "Precision machined radii: 20px on major frosted HUD panels and reservation cards, 12px on acoustic preset tiles and layer pills, 9999px pill toggles for finish swatches and ANC mode selectors."
---

# 3D Acoustic Headphone Exploded Story — Design System

## Overview
Build a museum-grade scroll-driven Three.js product launch website for [BRAND] unveiling [PRODUCT_MODEL], a 100% original planar-magnetic reference studio headphone engineered in [BRAND_CITY]. The site opens immediately onto a bright frosted-daylight WebGL2 studio canvas showcasing an original sculptural industrial silhouette (hexagonal open-back brushed titanium lattice earcups, twin-rail carbon-titanium floating headband, chamfered billet gimbal forks, walnut acoustic collar, and polygonal micro-suede cushions—never resembling any real commercial headphones). Scrolling or dragging the explode scrubber smoothly separates 7 internal acoustic layers, finish swatches update PBR materials live, and a pure Web Audio API acoustic lab lets visitors audition and compare ANC frequency attenuation live.

- Audience: Mastering engineers, audiophiles, industrial design enthusiasts, and boutique hardware collectors evaluating high-craft studio acoustics.
- Tone: Swiss precision industrial craft — calm, exacting, acoustically authoritative, tactile and restrained without superlative hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Studio** `#F2F5F9` — Luminous frosted-daylight backdrop canvas and primary light editorial surface
- **Optical Frost** `#FFFFFF` — Translucent glassmorphic HUD cards (74% opacity with 18px blur) and elevated spec surfaces
- **Precision Slate Ink** `#101723` — Primary headlines, dark acoustic engineering telemetry band, and high-contrast precision typography
- **Acoustic Cobalt** `#1D5EF2` — Primary interactive CTAs, live ANC attenuation curve trace, active chapter indicator, and explode slider accent
- **Voice-Coil Copper** `#C96A34` — Planar copper diaphragm conductor traces, warm bronze metallic accents, and phase markers
- **Titanium Mist** `#DCE3EE` — Architectural hairline dividers, frosted glass edge strokes, and technical axis grids
- **Graphite Technical** `#4B586B` — Body copy, calibration labels, and secondary telemetry metadata (WCAG AA compliant)

## Typography
- **Sculptural Hardware Display & Chapter Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Editorial Body Copy & Interactive Controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Frequency Readouts, Tolerances & Layer Indices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Crisp Swiss 8px spacing cadence: max-width 1320px containers with 20px mobile / 48px desktop horizontal padding, generous 96px section cadence below the sticky exploded story, and restrained frosted HUD docks pinned cleanly along viewport corners so the 3D headphone commands central negative space.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Three.js industrial studio headphone geometry with custom CanvasTexture brushed titanium metal maps, hexagonal perforated acoustic lattice mesh, serpentine copper planar diaphragm circuit pattern, natural walnut acoustic ring grain, and micro-suede normal maps, lit by procedural RoomEnvironment studio softboxes. Paired with live Canvas/SVG frequency curves and inline geometric brand icons. Zero external images or remote URLs.

## Shapes
- Border radius: Precision machined radii: 20px on major frosted HUD panels and reservation cards, 12px on acoustic preset tiles and layer pills, 9999px pill toggles for finish swatches and ANC mode selectors. (token: `full`)

## Components
- Frosted Studio Navigation Bar (Sticky 68px full-width frosted header (#F2F5F9/88 with backdrop-blur-lg and 1px #DCE3EE bottom hairline), max-width 1320px inner flex container.)
- Full-Bleed 3D Sculptural Headphone Hero & Live Finish Stage (Desktop: min-height 780px (calc(100vh - 68px)) full-bleed Alabaster Studio (#F2F5F9) radial-lit canvas with subtle architectural grid hairline, headphone centered prominently with generous clean daylight whitespace, editorial lockup pinned top-left (max-width 420px), and floating optical-frost finish/explode dock centered at bottom. Mobile (390x844): stacked clean editorial header above a crisp 380px full-width interactive Three.js viewport and compact 2-row frosted control tray below (zero text covering the headphone).)
- Scroll-Choreographed 7-Layer Exploded Acoustic Story (Desktop: 12-column split (7 cols sticky 620px frosted-framed 3D exploded canvas on the left — ensure NO overflow:hidden on ancestor wrappers so position:sticky works reliably — paired with 5 cols vertically paced chapter cards & 7-layer interactive inspector on the right). Mobile (390x844): sticky compact 320px 3D canvas + interactive scrub bar and horizontal chapter tabs with crisp spec card beneath.)
- Interactive Web Audio ANC & Frequency Response Laboratory (Light Alabaster Studio section housing a centered max-w-6xl Optical Frost (#FFFFFF) precision instrument console with hairline #DCE3EE borders, crisp grid ticks, and 3-column bottom telemetry strip (stacks cleanly on 390px mobile).)
- Acoustic Engineering Telemetry & Precision Spec Sheet (Full-bleed Precision Slate Ink (#101723) band with 12-column desktop layout (5 cols KPI grid + 7 cols interactive SVG lab graph and materials table); clean vertical stack on 390px mobile.)
- Bespoke Finish Configurator & Studio Reservation Drawer (12-column desktop split (7 cols interactive options, 5 cols sticky summary & reservation card) above a clean max-w-4xl FAQ accordion; stacks cleanly on 390px mobile.)

## Do's and Don'ts
- Don't: STRICT ORIGINALITY: The procedural 3D headphone silhouette MUST be 100% original (hexagonal open-back titanium lattice earcups, twin-rail arched headband, angular chamfered billet gimbal forks, walnut ring) — NEVER model rounded-rectangle aluminum cups, telescoping round stems, or any silhouette resembling recognizable commercial consumer headphones.
- Don't: No real audio hardware brand names, acoustic trademarks, or competitor platform names anywhere in code, comments, or copy.
- Don't: No external audio files (.mp3/.wav), external HDRIs, stock photos, or CDN font/script links — synthesize all Web Audio live and generate all textures and studio reflections procedurally in code.
- Don't: Never pass failIfMajorPerformanceCaveat: true to THREE.WebGLRenderer, and never gate the initial 3D headphone hero behind a loading spinner or click-to-enter screen.
- Don't: Never put overflow: hidden on ancestors of the sticky 3D exploded-view container (use overflow-x: clip on page wrappers if needed) so position: sticky always functions properly while scrolling.
- Don't: No backend calls, external APIs, or form network submissions; keep base: './' and build.sourcemap: false in vite.config.ts.
- Don't: Never use href='./' or bare directory links — use #section anchors throughout.
- Don't: Never display calendar years or copyright dates anywhere in the UI or footer.
- Don't: Never auto-start Web Audio before an explicit user click — keep a visible audio mute/unmute toggle in the top bar and an explicit 'Start Live Audio Audition' button inside the lab.
- Don't: Never hide sections with opacity: 0 or clip-path: inset(0 0 100% 0) waiting for IntersectionObserver, and ensure zero horizontal overflow on 390x844 mobile.

## Motion
- Continuous smooth damped orbital presentation with gentle 0.25 Hz vertical buoyancy on the assembled headphone and responsive pointer drag rotation via OrbitControls.
- Scroll-linked + manually scrubbable axial exploded-view interpolation (progress 0.0 to 1.0) separating all 7 acoustic assemblies smoothly along the X-axis with subtle camera angle choreography per chapter (Front 3/4 -> Side Planar Core -> Diaphragm Close-Up -> Full Exploded Axonometric).
- Smooth 350ms PBR material transitions when toggling Bead-Blasted Titanium, Smoked Walnut Bronze, Nordic Cobalt, and Glacier Ceramic anodized finishes.
- 60fps live Canvas FFT frequency spectrum bars and animated logarithmic frequency-response curve morphing smoothly across Open-Back Reference, Passive Seal, and Adaptive Hybrid ANC modes.
- Respect prefers-reduced-motion: disable idle buoyancy drift and camera glide interpolation while preserving instant chapter jumping, manual explode scrubbing, and full Web Audio spectrum visualization.

## Imagery
100% original procedural Three.js industrial studio headphone geometry with custom CanvasTexture brushed titanium metal maps, hexagonal perforated acoustic lattice mesh, serpentine copper planar diaphragm circuit pattern, natural walnut acoustic ring grain, and micro-suede normal maps, lit by procedural RoomEnvironment studio softboxes. Paired with live Canvas/SVG frequency curves and inline geometric brand icons. Zero external images or remote URLs.

## Tone
Swiss precision industrial craft — calm, exacting, acoustically authoritative, tactile and restrained without superlative hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-acoustic-headphone-exploded-story · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
