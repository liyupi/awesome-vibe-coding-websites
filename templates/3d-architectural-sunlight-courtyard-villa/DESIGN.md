---
name: "3D Architectural Courtyard Villa"
rounded: "none"
colors:
  archival_warm_paper: "#F5F0E6"
  elevated_vellum: "#FBF8F2"
  architectural_charcoal_ink: "#1B1917"
  weathered_stone: "#6B645B"
  terracotta_solar_ochre: "#C45B2C"
  courtyard_slate_teal: "#234C56"
  brushed_architectural_bronze: "#A38560"
typography:
  architectural_display: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  editorial_ui_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  solar_spec_monospace: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp drafting-sheet grid with 1px architectural hairlines (#1B1917 at 12% opacity), 56px top folio bar, 16px studio gutter padding, 20px–24px internal inspector padding, and 72px–96px editorial section rhythm below the studio fold."
radius: "Disciplined architectural precision: 2px sharp corners on technical frames, floorplan boxes, and material swatches; 6px on floating translucent viewport controls; 9999px only for compact solar-phase indicator pills and active compass dots."
---

# 3D Architectural Courtyard Villa — Design System

## Overview
Build a gallery-grade 3D architectural daylighting, shadow-study, and material specification web studio for [BRAND] showcasing [PROJECT_TITLE]. The centerpiece is an interactive, real-time procedural Three.js modernist courtyard villa with physical sun-path directional shadows driven by solar hour (05:30 to 20:30), solstice/equinox season, and site latitude. Users swap architectural material finishes in real time, orbit freely or glide across 5 curated architectural camera views bidirectionally synced with an interactive 2D SVG architectural floorplan and heliodon sun compass, toggle warm interior night lighting, and download crisp 2x high-DPI PNG sun-study render sheets directly from the browser.

- Audience: Architects, residential design studios, architectural visualization specialists, interior specifiers, and design-forward prospective clients exploring spatial light quality.
- Tone: Quiet, architectural, monograph-grade, precise, and unhurried—written like a printed architectural studio folio with zero marketing hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Warm Paper** `#F5F0E6` — Primary page ground, editorial dossier background, and architectural export sheet margin.
- **Elevated Vellum** `#FBF8F2` — Inspector rail cards, floating timeline dock, material swatch tiles, and specification panels.
- **Architectural Charcoal Ink** `#1B1917` — Primary display typography, active state pills, floorplan poché walls, and crisp hairline borders at 12% opacity.
- **Weathered Stone** `#6B645B` — Secondary architectural captions, axis scale labels, and specification metadata (WCAG AA compliant on warm paper).
- **Terracotta Solar Ochre** `#C45B2C` — Signature strong accent: active solar azimuth ray, sun position marker, active camera view cone, and primary export button.
- **Courtyard Slate Teal** `#234C56` — Secondary strong color visible in the hero: reflecting pool architectural key, twilight/night lighting indicator, and cross-section water diagram.
- **Brushed Architectural Bronze** `#A38560` — Heliodon compass rings, subtle drafting rules, material schedule codes, and active swatch frames.

## Typography
- **Architectural Display** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Editorial UI Sans** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Solar & Spec Monospace** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Crisp drafting-sheet grid with 1px architectural hairlines (#1B1917 at 12% opacity), 56px top folio bar, 16px studio gutter padding, 20px–24px internal inspector padding, and 72px–96px editorial section rhythm below the studio fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-generated 3D architectural geometry, procedurally synthesized CanvasTexture PBR material maps (board-formed concrete plank grain and tie-rod dimples, honed travertine veins and ashlar joints, charred cedar wood striations, warm red cedar slats, brushed bronze streaks, fine limestone gravel), custom SVG architectural floorplan and 1:100 cross-section elevation drawings, and Lucide vector iconography. Zero external raster photos or remote CDN assets.

## Shapes
- Border radius: Disciplined architectural precision: 2px sharp corners on technical frames, floorplan boxes, and material swatches; 6px on floating translucent viewport controls; 9999px only for compact solar-phase indicator pills and active compass dots. (token: `none`)

## Components
- Top Architectural Folio Bar (Sticky 56px full-width top bar on #FBF8F2/95 backdrop blur with 1px bottom drafting border (#1B1917/12). On mobile (<768px), collapses telemetry into a compact pill beneath the studio name while keeping Interior Lights and Export 2× PNG immediately reachable.)
- Interactive 3D Courtyard Villa Viewport & Solar Timeline Dock (Left/center primary stage occupying 68–72% width on desktop (1440x900) inside a balanced full-viewport studio shell (min-height calc(100vh - 56px)) with zero wasted blank margin. On mobile (390x844), renders cleanly at 420px tall full-width above the tabbed inspector controls with touch-safe OrbitControls.)
- Architectural Inspector Rail: 2D Floorplan Compass, Solar Ephemeris & Material Matrix (Fixed 376px right architectural rail on desktop (#FBF8F2 surface, 1px left drafting hairline, clean internal 1px dividers between modules). On mobile (<1024px), transforms smoothly into a full-width cleanly padded workspace directly beneath the 3D canvas.)
- Diurnal Shadow Study Quartet (Editorial Folio Strip) (Max-width 1380px centered editorial dossier on #F5F0E6 archival paper separated by a 1px drafting rule, 4-column architectural card grid on desktop (2x2 on tablet, 1 column on mobile) with 1px hairline frames and generous paper whitespace.)
- Spatial Section Diagram & Material Specification Dossier (Max-width 1380px centered architectural folio spread with 1px drafting borders, generous vertical breathing room (72px–88px), and crisp monospaced index numbers ('FIG. 01', 'SPEC 01–03').)
- Minimal Architectural Colophon Footer (Full-width archival warm-paper footer with 1px top drafting border and 3-column horizontal alignment (stacked cleanly on mobile).)

## Do's and Don'ts
- Don't: No backend, API calls, authentication, analytics, or external CDN scripts, stylesheets, HDRIs, or font URLs.
- Don't: No source maps in production output (build.sourcemap: false) and always use relative asset paths (base: './').
- Don't: NEVER use PMREMGenerator, HalfFloatType render targets, RoomEnvironment, EffectComposer post-processing, or remote HDRI maps in Three.js—keep rendering rock-solid with standard DirectionalLight PCFSoftShadowMap, HemisphereLight, fill light, and a custom procedural GLSL sky dome so WebGL never black-screens.
- Don't: Never use real architect names, real architecture practices, trademarked building names, or real commercial building material brand names anywhere in the code, UI, or export sheet.
- Don't: Never hardcode calendar years or dates (such as 2025, 2026, 2027, or copyright years) anywhere in the interface, footer, project IDs, or exported PNG sheets.
- Don't: Never mention VibeFather inside the site copy except the optional [CREDIT] link in the footer colophon.
- Don't: Never clip or hide entire sections with clip-path or opacity:0 waiting for IntersectionObserver so all content remains visible on initial load and clean screenshots.
- Don't: Must render cleanly with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Critically-damped 3D camera glides (750ms ease-out cubic interpolation on both camera position and OrbitControls target) when selecting any of the 5 architectural views or clicking a floorplan station marker, yielding control cleanly the instant the user drags the viewport.
- Real-time continuous solar ephemeris loop: scrubbing Solar Hour or pressing Play animates directional sun trajectory, shadow sweep across cedar louvers and travertine pavers, sky dome atmospheric scattering, and automatic twilight transition into warm interior architectural lighting.
- Subtle living water surface animation on the courtyard reflecting pool via gentle dual-wave normal shimmer and crisp sun specular glints.
- Instant bidirectional 2D SVG floorplan synchronization: live solar ray rotates seamlessly around the compass ring while the active camera FOV wedge tracks user orbit yaw in real time.
- Respect prefers-reduced-motion: disable continuous water ripple animation and automatic diurnal playback by default, and shorten camera transitions to crisp 150ms cross-fades.

## Imagery
100% code-generated 3D architectural geometry, procedurally synthesized CanvasTexture PBR material maps (board-formed concrete plank grain and tie-rod dimples, honed travertine veins and ashlar joints, charred cedar wood striations, warm red cedar slats, brushed bronze streaks, fine limestone gravel), custom SVG architectural floorplan and 1:100 cross-section elevation drawings, and Lucide vector iconography. Zero external raster photos or remote CDN assets.

## Tone
Quiet, architectural, monograph-grade, precise, and unhurried—written like a printed architectural studio folio with zero marketing hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-architectural-courtyard-villa · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
