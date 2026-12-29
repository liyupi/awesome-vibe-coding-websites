# 3D Custom Bicycle Frame Builder Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion desktop flagship storefront for [BRAND], a bespoke titanium and carbon gravel bicycle workshop in [WORKSHOP_CITY]. The page centers on a real-time interactive Three.js 3D bike builder for the flagship [MODEL_NAME] frame, surrounded by stark 1px architectural grids, precision engineering telemetry, an interactive rider sizing and frame-geometry guide, and a live build-sheet reservation drawer.

- Audience: Discerning gravel cyclists, endurance riders, and custom-frame buyers who care about exact frame geometry, component weight in grams, metallurgy, and tactile industrial craft.
- Goal: Let visitors inspect the sculptural 3D bike from every angle, tailor finishes and wheel specs while watching total weight and pricing update live, verify their frame size against millimeter geometry charts, and reserve a custom build slot.
- Tone: Machined, technical, restrained, and authoritative—like an industrial design monograph paired with a precision bike-fitting bench.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets resolve cleanly under static subpath hosting with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500, 600) directly in src/main.tsx.
  - Centralize all brand strings, component options, weight tables, geometry numbers, FAQ entries, and workshop details in src/content.ts so swapping variables updates the entire site cleanly.
  - Use Three.js OrbitControls and RoomEnvironment (from three/examples/jsm/...) with PMREMGenerator for crisp metallic studio reflections purely in code with zero external HDRI or GLB fetches.

## Variables
- [BRAND] — Workshop brand name (default: "VeloForge Cycles"). Fictional bespoke bicycle workshop name shown in the header, 3D stage watermark, and footer.
- [MODEL_NAME] — Flagship gravel frame model (default: "Kestrel Ti-G"). Short model designation for the configurable titanium and carbon gravel bike.
- [WORKSHOP_CITY] — Workshop city and region (default: "Bellingham, WA"). Location shown in the engineering spec bar and studio footer.
- [PRIMARY_CTA] — Primary build reservation CTA (default: "Reserve Build Slot"). Main action button text in the configurator panel and top navigation bar.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-bicycle-frame-builder-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-bicycle-frame-builder-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-bicycle-frame-builder-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
