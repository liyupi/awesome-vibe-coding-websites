# 3D Architectural Courtyard Villa

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a gallery-grade 3D architectural daylighting, shadow-study, and material specification web studio for [BRAND] showcasing [PROJECT_TITLE]. The centerpiece is an interactive, real-time procedural Three.js modernist courtyard villa with physical sun-path directional shadows driven by solar hour (05:30 to 20:30), solstice/equinox season, and site latitude. Users swap architectural material finishes in real time, orbit freely or glide across 5 curated architectural camera views bidirectionally synced with an interactive 2D SVG architectural floorplan and heliodon sun compass, toggle warm interior night lighting, and download crisp 2x high-DPI PNG sun-study render sheets directly from the browser.

- Audience: Architects, residential design studios, architectural visualization specialists, interior specifiers, and design-forward prospective clients exploring spatial light quality.
- Goal: Deliver an immediate, museum-grade interactive 3D daylighting instrument on first load that proves spatial and lighting mastery, paired with tactile editorial architecture specifications and offline high-DPI study export.
- Tone: Quiet, architectural, monograph-grade, precise, and unhurried—written like a printed architectural studio folio with zero marketing hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works cleanly under any subpath with no source maps.
  - Configure Tailwind theme colors for warm-paper (#F5F0E6), vellum (#FBF8F2), charcoal ink (#1B1917), stone (#6B645B), terracotta solar ochre (#C45B2C), deep architectural teal (#234C56), and brushed bronze (#A38560).
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx—never link external font CDNs.
  - Centralize all studio copy, variable defaults, material finish schedules, daylight study presets, camera annotations, and cross-section notes in a single src/content.ts module.
  - Structure the 3D engine cleanly into src/scene/solar.ts (physical solar azimuth/altitude ephemeris), src/scene/materials.ts (procedural CanvasTexture PBR albedo, bump, and roughness map generators), src/scene/courtyardVilla.ts (precision architectural geometry, louvers, reflecting pool, interior rooms, and heliodon sun arc), and src/scene/exportSheet.ts (offline 2x PNG architectural render sheet compositor).
  - CRITICAL WebGL stability: Initialize THREE.WebGLRenderer with { antialias: true, preserveDrawingBuffer: true, powerPreference: 'high-performance' }, ACESFilmicToneMapping (exposure 1.08), SRGBColorSpace, and PCFSoftShadowMap. NEVER use PMREMGenerator, HalfFloatType render targets, RoomEnvironment, EffectComposer, or external HDRI files so headless and mobile WebGL contexts render reliably with zero black-screen crashes.
  - Use a custom procedural GLSL sky dome (THREE.ShaderMaterial on BackSide sphere) with physically responsive zenith, horizon scatter, and solar disc uniforms driven directly by solar altitude and azimuth, paired with a shadow-casting DirectionalLight (2048x2048 shadow map, tight frustum [-16, 16, 16, -16], shadow.bias = -0.0004, shadow.normalBias = 0.025), a dynamically tinted HemisphereLight, and a soft opposing fill DirectionalLight so shaded concrete faces stay warmly legible rather than pure black.
  - Provide a clean WebGL fallback notice only if canvas WebGL context creation genuinely returns null, and handle ResizeObserver + unmount disposal cleanly to prevent GPU memory leaks.

## Variables
- [BRAND] — Studio name (default: "Soraia Courtyard Studio"). Fictional architectural practice name shown in the folio header, exported 2x study sheet, and colophon.
- [PROJECT_TITLE] — Residence study title (default: "Casa Vereda Courtyard Residence"). Name of the architectural residence being analyzed in the daylight studio.
- [STUDIO_CITY] — Studio location (default: "Lisbon & Porto"). Practice cities displayed in the editorial specification header and footer colophon.
- [SITE_COORDINATES] — Site latitude & topography (default: "38.7° N · Coastal Limestone Ridge"). Site coordinate descriptor displayed on the folio bar and sun-study sheet.
- [DEFAULT_SOLAR_NOTE] — Daylight study thesis (default: "Passive Brise-Soleil & Reflecting Court Study"). Short architectural thesis line describing the primary light and shadow strategy.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-architectural-courtyard-villa in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-architectural-sunlight-courtyard-villa?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-architectural-sunlight-courtyard-villa · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
