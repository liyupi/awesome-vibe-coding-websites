# 3D Electric Hydrofoil Surfboard Launch

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship Three.js 3D interactive electric hydrofoil surfboard product launch and custom build configurator for [BRAND] featuring the [CRAFT_MODEL]. Perched over stylized animated caustic water waves, the interactive 3D carbon hydrofoil board lets buyers switch board volume (95L Explorer, 75L All-Water, 58L Pro Carve), carbon weave colorway (Raw 3K Carbon Twill, Salt Alabaster, Signal Oxide), hydrofoil wing span (Cruiser 1600, Carving 1200, Speed 880), battery pack range, and Static Float vs. Foil Flight height—driving live speed/range telemetry gauges, a synchronized hydrodynamic cutaway explorer, a playable wireless throttle controller simulator, and a custom build reservation checkout drawer.

- Audience: Performance watersports enthusiasts, coastal boat owners, yacht tender buyers, and composite hardware connoisseurs researching custom electric hydrofoil craft.
- Goal: Showcase aerospace-grade composite craft in real-time interactive 3D, prove hydrodynamic range and speed performance transparently, and convert visitors into custom build slot reservations.
- Tone: Precision marine engineering, crisp daylight clarity, tactile industrial confidence, and concrete hydrodynamic numbers without hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static output loads cleanly on relative paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens for display ('Space Grotesk'), sans ('Inter'), and mono ('JetBrains Mono'), plus frosted daylight alabaster, carbon graphite, pelagic teal, and signal aviation orange tokens.
  - Centralize all brand strings, board volumes, carbon weave colorways, wing span hydrodynamics, battery range formulas, sea-trial logs, and FAQs in src/content.ts.
  - Build all 3D hydrofoil geometry (sculpted deck, EVA traction pad, mast, swept front carbon wing, fuselage, rear stabilizer, shrouded ducted impeller), animated caustic water plane, and procedural 3K carbon-weave CanvasTexture PBR maps inside src/components/HydrofoilScene3D.tsx using Three.js with ResizeObserver, pixelRatio <= 2, pointer drag orbit, and full GPU disposal on unmount.
  - Enforce overflow-x: clip on body and responsive wrapping on every stark grid, telemetry HUD, SVG chart, and drawer so 1440px desktop and 390px mobile render with zero horizontal overflow.

## Variables
- [BRAND] — Marine craft brand name (default: "VeloFoil Marine"). Fictional electric hydrofoil manufacturer shown in header, telemetry badges, drawer, and footer.
- [CRAFT_MODEL] — Flagship hydrofoil model code (default: "VF-01 Pelagic"). Short fictional model designation displayed in hero HUD and technical spec sheets.
- [HERO_HEADLINE] — Hero product launch headline (default: "Silent carbon flight over open water."). Crisp 5–7 word industrial headline paired with the 3D hydrofoil stage.
- [HARBOR_CITY] — Composite boatyard city (default: "Newport, Rhode Island"). Fictional marine fabrication harbor displayed in sea-trial notes and footer.
- [PRIMARY_CTA] — Primary reservation button label (default: "Reserve Custom Build"). Action button that opens the itemized custom build checkout drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-electric-hydrofoil-surfboard-launch in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-electric-hydrofoil-surfboard-launch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-electric-hydrofoil-surfboard-launch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
