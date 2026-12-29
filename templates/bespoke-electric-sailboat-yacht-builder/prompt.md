# Bespoke Electric Sailboat Yacht Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade interactive Three.js 3D solar-electric coastal sailing yacht configurator website for [BRAND], a bespoke Nordic clean-marine shipyard in [SHIPYARD_CITY] crafting the [YACHT_MODEL]. The site launches immediately into a full-bleed sunlit coastal ocean scene rendered with a custom GLSL Gerstner wave shader where visitors orbit the procedural yacht, customize hull paint, deck planking, sailcloth, solar-bimini hardtop, and battery bank size, toggle an animated 3D Cabin Cutaway exposing interior wood joinery and bilge lithium cells, inspect the underwater electric pod drive, run a live solar & hydro-regeneration nautical range calculator, and export an offline printable Build Specification Sheet.

- Audience: Coastal sailors, bespoke yacht commissioners, sustainable marine hospitality operators, and clean-propulsion enthusiasts configuring custom zero-emission vessels.
- Goal: Deliver a tactile real-time 3D naval customization experience coupled with transparent electric propulsion engineering so prospective owners configure their vessel and export a complete shipyard build sheet.
- Tone: Scandinavian maritime engineering — serene, precise, sunlit, seaworthy, grounded in naval data rather than luxury clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve cleanly from any relative path.
  - Configure Tailwind CSS 3.4 with custom palette tokens: sea-mist (#EFF4F7), optical-frost (#FFFFFF), fjord-navy (#0C2233), maritime-teal (#0E7C86), solar-amber (#E08E26), driftwood (#D7E2E8), slate-harbor (#425A6B), and fonts (display: Outfit, sans: Inter, mono: JetBrains Mono).
  - Import @fontsource/outfit (400, 500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Initialize Three.js WebGLRenderer with { antialias: true, alpha: false, powerPreference: 'default', preserveDrawingBuffer: true } (NEVER pass failIfMajorPerformanceCaveat: true), enable ACESFilmicToneMapping and PCFSoftShadowMap, generate procedural coastal daylight reflections via PMREMGenerator + RoomEnvironment (zero external HDRI downloads), and cap devicePixelRatio at Math.min(window.devicePixelRatio, 2).
  - Author a custom procedural GLSL ocean ShaderMaterial using multi-directional Gerstner waves, Fresnel sky reflection tint, sun specular highlights, translucent crest depth color, and a subtle trailing foam wake behind the stern, synchronizing gentle buoyant yacht pitch/roll to the wave phase.
  - Centralize all vessel copy, customization options, pricing formulas, battery/solar/hydro engineering constants, naval blueprints data, and FAQs in src/content.ts, and add a clean @media print stylesheet in src/index.css for offline printable Build Specification Sheets.

## Variables
- [BRAND] — Bespoke shipyard name (default: "Skagen Marine Works"). Fictional electric sailing yacht shipyard name.
- [YACHT_MODEL] — Flagship sailing yacht model (default: "Skagen E-42 Coastal"). Fictional 42-foot solar-electric sailing vessel designation.
- [SHIPYARD_CITY] — Shipyard coastal city (default: "Aarhus, Denmark"). Coastal city displayed in yard provenance and footer address.
- [STUDIO_EMAIL] — Shipyard commission email (default: "commissions@skagenmarine.example"). Fictional contact address shown in sea-trial drawer and build sheet.
- [PRIMARY_CTA] — Primary specification CTA label (default: "Export Build Sheet"). Primary action button in header and live configurator summary.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-electric-sailboat-yacht-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-electric-sailboat-yacht-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-electric-sailboat-yacht-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
