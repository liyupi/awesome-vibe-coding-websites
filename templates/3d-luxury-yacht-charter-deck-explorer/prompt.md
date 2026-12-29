# 3D Luxury Yacht Charter Deck Explorer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sunlit frosted-daylight, runway-lookbook luxury yacht charter flagship website anchored by an interactive procedural Three.js 3D sailing catamaran floating on an animated GLSL Mediterranean ocean with Noon/Sunset lighting modes, 4 clickable 3D deck hotspots with smooth camera fly-tos (Flybridge, Master Suite, Aft Lounge, Tender Garage), interactive SVG multi-level architectural deck-plan blueprints, a 7-night Mediterranean route chart, an onboard atelier showcase, and an interactive weekly charter configurator.

- Audience: Luxury yacht charter houses, private marine concierges, bespoke travel ateliers, and naval design studios presenting a flagship multi-hull vessel online.
- Goal: Deliver an unmistakable, museum-grade 3D marine charter experience with zero external assets, crisp above-the-fold WebGL visual majesty, intuitive hotspot exploration, cohesive runway-editorial typography, effortless 1440x900 desktop and 390x844 mobile ergonomics, and zero console errors.
- Tone: Sunlit Riviera editorial restraint: crisp porcelain airiness, luminous Aegean cerulean water, warm honey-teak and champagne brass accents, refined serif typography, and calm, confident hospitality.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/cormorant-garamond (weights 400, 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) locally in src/main.tsx.
  - Centralize all vessel copy, naval specifications, 4 hotspot camera coordinates and dossiers, 3-level deck blueprint room records, 3 Mediterranean 7-night itineraries (Day 01–Day 07, no calendar dates), crew & culinary atelier profiles, and weekly charter pricing tiers in a single src/content.ts file.
  - Build a modular procedural Three.js scene in src/scene/YachtScene.ts with OrbitControls (enableZoom: false by default with explicit zoom +/- buttons so vertical page scrolling is never hijacked), a procedural PMREM studio sky-and-ocean environment map for crisp physical glass and chrome reflections, procedural CanvasTextures for teak wood decking with dark caulking and foredeck trampoline mesh, a custom GLSL animated cerulean ocean shader with specular sun glints, a custom GLSL sky dome, smooth 900ms Noon/Sunset lighting interpolation, damped hotspot camera transitions, billowing sail animation, hydraulic stern tender platform animation, and a graceful SVG fallback if WebGL context is unavailable.
  - Synthesize gentle Mediterranean ocean breeze and soft water-lap ambient sound purely via Web Audio API filtered noise with slow wave LFOs in src/utils/oceanAudio.ts, muted by default and unlocked strictly on user toggle.

## Variables
- [BRAND] — Charter house brand name (default: "VelaSol Yachting"). Fictional luxury marine charter house or bespoke sailing atelier name (never a real shipyard or broker).
- [VESSEL_NAME] — Flagship catamaran model name (default: "VELASOL 78"). Fictional flagship sailing catamaran name displayed across the 3D hero, blueprints, and booking ledger.
- [HERO_TAGLINE] — Editorial hero subtitle (default: "Sculpted twin-hull architecture crafted for unhurried Mediterranean passages."). One crisp editorial sentence describing the yacht's character and cruising ethos.
- [HOME_PORT] — Mediterranean home marina (default: "Port d'Andratx, Balearic Islands"). Embarkation harbor displayed in the telemetry bar and editorial footer.
- [WEEKLY_BASE_RATE] — Base weekly charter rate (EUR) (default: "58000"). Integer base EUR price for a 7-night shoulder-season charter used to calculate live configurator totals.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-luxury-yacht-charter-deck-explorer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
