# 3D Taipei Skyline Tower Fireworks Show

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D nocturnal East-Asian architectural fireworks extravaganza anchored by an original eight-tier upward-flaring pagoda-inspired supertall glass tower. Synchronized 360-degree four-facade wing-burst pyrotechnics fire cascading champagne-gold, festive vermilion, and jade-amber plumes from all eight structural levels above glowing urban avenue traffic light-trails and a mountain-ringed night skyline. Includes an interactive illuminated LED spire crown greeting marquee, four dramatic director camera angles, a live dynamic midnight countdown computed from the local clock with one-click 10-second Rehearse Midnight finale, #wish= share URLs, procedural Web Audio rhythmic ceremonial percussion plus pyrotechnic bursts, offline 60fps WebM video recording, crisp 2x PNG keepsake poster export, and a clean 390px mobile drawer.

- Audience: Cultural destinations, architectural landmark teams, event producers, creative studios, and individuals sending personalized interactive 3D skyline fireworks greeting links or running a widescreen midnight countdown showcase.
- Goal: Open immediately on frame one into an electrifying nocturnal urban basin where the illuminated eight-tier Celestial Pagoda Spire blazes with synchronized champagne-gold and vermilion wing-burst fireworks cascading off all four facades above glowing boulevard traffic light-trails, letting visitors project custom greetings onto the 3D spire crown LED marquee, direct choreography suites and 4 camera angles, copy #wish= share URLs, enable procedural drum percussion and firework Web Audio, and export 60fps WebM clips or 2x PNG keepsake posters completely offline.
- Tone: Monumental neo-Chinese architectural cinema, disciplined obsidian-and-celadon night luxury illuminated by warm champagne gold and festive lacquer vermilion — dramatic, intricate, and stately, never cartoonish or garish neon clutter.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.rollupOptions.output.manualChunks isolating three into a dedicated vendor chunk so static production bundles remain lean and deterministic.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Architect the Three.js WebGL spectacle into modular TypeScript files under src/scene/ (PagodaSkylineEngine.ts, PagodaSpireTower.ts, WingBurstPyrotechnics.ts, UrbanBoulevardScene.ts, CameraDirector.ts), procedural Web Audio synthesis in src/audio/PagodaAudio.ts, URL hash state persistence in src/utils/wishUrl.ts, offline 60fps WebM and 2x PNG keepsake poster export in src/utils/exporter.ts, and all editable UI copy, show suites, camera presets, wish templates, and defaults in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (guaranteeing non-blank 2x PNG poster captures and steady 60fps MediaRecorder WebM streams), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and cinematic UnrealBloomPass (strength ~0.82, radius ~0.60, threshold ~0.34) so the 360-degree wing-burst firework plumes, glowing spire crown LED marquee, under-eave amber uplights, and flowing boulevard traffic light-trails bloom richly while preserving crisp architectural silhouette edges.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded four-digit calendar years or specific calendar month/day strings anywhere in code, spire LED marquee, presets, UI chrome, or exported posters.

## Variables
- [BRAND] — Landmark spire or celebration host name (default: "Celestial Pagoda Spire"). Rendered in the top HUD architectural emblem, quiet bottom colophon, and exported 2x PNG keepsake poster.
- [EDITION_LABEL] — Evergreen holiday showcase edition label (default: "New Year Fireworks Gala"). Timeless celebratory subtitle containing no calendar year or date.
- [WISH_HEADLINE] — Default illuminated spire crown marquee headline (default: "HAPPY NEW YEAR"). High-luminance greeting rendered live around the 3D spire crown LED marquee and on exported 2x PNG keepsake posters.
- [WISH_MESSAGE] — Default skyline blessing message (default: "May cascading golden light bring courage, warmth, and brilliance to every chapter ahead."). Scrolling LED marquee ribbon message editable in real time inside the Spire Wish Studio and saved in #wish= share links.
- [WISH_SENDER] — Default presenter or sender signature (default: "From Celestial Basin Pavilion"). Displayed on the crown marquee signature strip and exported 2x PNG keepsake poster colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-taipei-skyline-tower-fireworks-show in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-taipei-skyline-tower-new-year-fireworks?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-taipei-skyline-tower-new-year-fireworks · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
