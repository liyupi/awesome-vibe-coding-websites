# 3D Contemporary Sculpture Museum

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A walkable and orbitable Three.js 3D contemporary art gallery pavilion for [BRAND] presenting the exhibition '[EXHIBITION_TITLE]', curated by [CURATOR_NAME] in [CITY]. Set inside a sunlit brutalist travertine concrete atrium with overhead slatted skylight louvers casting dramatic warm sunbeams across five original procedural 3D sculptural installations, visitors can freely orbit/pan, click any sculpture or press keys 1–5 (or Prev/Next guided tour arrows) to glide smoothly into intimate gallery framing with a slide-out Curatorial Placard drawer, switch architectural lighting between Morning Skylight, Noon Zen, and Evening Gallery Spotlights, navigate with an interactive 2D Pavilion Minimap, toggle subtle opt-in Web Audio resonant gallery harmonics, and open a printable Exhibition Catalog view.

- Audience: Museums, contemporary art galleries, architectural studios, cultural foundations, and digital artists showcasing spatial 3D exhibitions.
- Goal: Achieve serene architectural museum atmosphere on frame 1—real sunlit concrete, warm travertine texture, museum-grade procedural sculptures, and silky camera choreography.
- Tone: Architectural serenity, curatorial intellect, warm gallery daylight, restrained museum typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets work in any subdirectory.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D architectural elevation fallback if WebGL fails — zero console errors.
  - Generate procedural travertine limestone and honed concrete CanvasTextures for the atrium walls, plinths, and polished terrazzo floor so the gallery feels tactile and sun-drenched rather than flat untextured polygons.
  - Centralize brand variables, all 5 sculpture installations (titles, dimensions, materials, curatorial essays, camera focus coordinates), lighting moods, and keyboard shortcuts (1-5, ←/→, Esc) in src/content.ts.
  - Synthesize subtle opt-in resonant bronze-bell / ambient room harmonic tones purely in src/audio.ts via Web Audio API (initialized on user gesture, muted by default with a calm Sound toggle) plus a clean @media print Exhibition Catalog modal.

## Variables
- [BRAND] — Museum or gallery name (default: "Fondazione Sol"). Invented contemporary art foundation name
- [EXHIBITION_TITLE] — Exhibition title (default: "Gravity & Sunlit Form"). Current sculpture show title
- [CURATOR_NAME] — Curator credit (default: "Elena Marchetti"). Fictional curator name on gallery placard
- [CITY] — Museum city (default: "Milan"). City credit in header and printed catalog
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-contemporary-sculpture-museum in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-contemporary-sculpture-museum?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-contemporary-sculpture-museum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
