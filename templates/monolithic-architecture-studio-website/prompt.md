# Monolithic Architecture Studio Website

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A serene, museum-grade architectural practice monograph website for [BRAND] in [CITY] ('[TAGLINE]', [EMAIL]). Set in warm limestone cream, charred cedar ink, raw patina bronze, and deep forest moss, it replaces generic stock photos with an interactive procedural Canvas2D architectural courtyard elevation in the hero where visitors scrub solar azimuth from Dawn to Dusk and watch crisp cast shadows sweep across cantilevered concrete, timber louvers, and reflecting water. A site-wide Daylight / Dusk toggle transforms the architectural mood across 6 curated architectural project plates, each opening an orthographic SVG Floorplan & Cross-Section Monograph Drawer with structural spans, material palettes, and a bespoke commission inquiry modal.

- Audience: Architecture studios, spatial design practices, bespoke real estate developers, and cultural building curators.
- Goal: Convey quiet, timeless Pritzker-level architectural prestige on frame 1 with genuine spatial drawing craft and tactile daylight interactivity.
- Tone: Monolithic calm, print-monograph precision, tactile materiality, restrained editorial luxury.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets resolve cleanly anywhere.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Render the Hero Sunlit Courtyard Architectural Elevation and all 6 asymmetric project architectural facade plates procedurally in crisp high-DPI Canvas2D / SVG with real geometric perspective, board-formed concrete texture grain, cast directional shadows linked to the Solar Time / Daylight-Dusk state, and subtle warm interior window glow at Dusk.
  - Centralize brand variables, 6 fictional architectural commissions (complete with coordinates, gross floor area m², structural system, materials palette, orthographic floorplan SVG paths, and longitudinal cross-section diagrams), studio honors, and commission phases in src/content.ts.
  - Respect prefers-reduced-motion cleanly and guarantee zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Architecture practice name (default: "Atelier Kova"). Invented architectural firm name
- [CITY] — Primary studio city (default: "Zurich"). Practice headquarters shown in header and colophon
- [TAGLINE] — Practice architectural thesis (default: "Monolithic form carved by natural light."). Short hero thesis statement
- [EMAIL] — Practice contact email (default: "studio@atelierkova.ch"). Fictional studio inquiry address
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/monolithic-architecture-studio-website in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/monolithic-architecture-studio-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/monolithic-architecture-studio-website · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
