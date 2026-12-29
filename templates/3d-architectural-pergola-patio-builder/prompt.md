# 3D Architectural Pergola Patio Builder

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A flagship architectural e-commerce website and interactive Three.js 3D configurator for [BRAND], a maker of precision-extruded motorized louvered aluminum pergolas and outdoor patio pavilions. The first screen anchors a sunlit 3D patio viewport beside tactile drafting-table controls that adjust dimensions, powder-coat finishes, motorized louver tilt, live sun-angle shadow stripes, and modular shade/lighting upgrades with real-time itemized quoting. Below the studio, editorial architectural sections present engineering cross-sections, finish specimens, loadable courtyard case studies, fabrication stages, and technical FAQs.

- Audience: Homeowners, landscape architects, hospitality designers, and residential builders specifying custom outdoor shade structures and motorized patio pavilions.
- Goal: Let visitors visually test how a custom louvered pergola shapes sunlight, shadow, privacy, and evening glow on their terrace, then generate a transparent itemized architectural quote in minutes.
- Tone: Calm, exact, sunlit architectural monograph — grounded in structural numbers, tactile materials, and honest pricing without sales hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly from any subpath.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Build the 3D scene directly with Three.js (WebGLRenderer with PCFSoftShadowMap, ACESFilmicToneMapping, OrbitControls, procedural CanvasTextures for teak deck slats, travertine stone pavers, brushed powder-coat metal, and lime plaster) inside a clean React component with proper ResizeObserver and WebGL cleanup on unmount.
  - Centralize all copy, pricing schedules, architectural finishes, engineering hotspots, case-study presets, process stages, and FAQs in src/content.ts.
  - Include a clean @media print stylesheet so the Quote & Spec Sheet modal prints cleanly to a single architectural page.

## Variables
- [BRAND] — Architectural pergola brand name (default: "SolShade Works"). Fictional outdoor structure manufacturer name used in the header, hero, spec sheet, and footer.
- [TAGLINE] — Short architectural positioning tagline (default: "Precision Motorized Louvered Pergolas"). Displayed in the hero kicker and printed spec sheet header.
- [SHOWROOM_CITY] — Design studio / showroom locations (default: "Santa Barbara & Austin"). Shown in the top navigation bar, fabrication process note, and footer studio block.
- [PRIMARY_CTA] — Main quote button label (default: "Review Spec & Quote"). Primary action label on the configurator summary bar and header.
- [CONTACT_EMAIL] — Fictional specification inquiry email (default: "studio@solshadeworks.example"). Displayed in the quote modal and footer contact block.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-architectural-pergola-patio-builder in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-architectural-pergola-patio-builder?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-architectural-pergola-patio-builder · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
