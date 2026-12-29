# 3D Dubai-Skyline Laser New Year Show

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D supertall desert-metropolis glass spire New Year LED facade, volumetric sky laser, wrap-around radial pyrotechnics, and choreographed dancing golden water-fountain extravaganza. Features an interactive high-resolution LED pixel curtain rendering visitor wishes and dynamic countdown choreography right up the towering stepped spire, multi-tier radial fireworks bursting outward from setback terraces, sweeping volumetric sky lasers, thousands of golden dancing fountain arcs mirrored on a custom GLSL crescent lagoon, four director cameras, live dynamic midnight countdown with a one-click 10-second rehearsal trigger, #wish= share links, procedural Web Audio synth bass plus laser sweeps and fireworks, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Luxury hospitality destinations, flagship event producers, futuristic brand studios, and individuals sending personalized interactive skyscraper LED wish links or running an ultra-wide midnight countdown display.
- Goal: Open immediately on frame one into an electrifying desert-metropolis midnight panorama alive with the illuminated LED spire curtain, sweeping sky lasers, soaring golden fountain arcs, radial spire bursts, and shimmering lagoon mirror reflections, enabling visitors to project custom wishes directly onto the 3D skyscraper facade, direct show suites and cameras, copy a #wish= URL, enable procedural bass and laser Web Audio, and export 60fps WebM clips or 2x PNG posters with zero backend.
- Tone: Monumental futuristic luxury cinema, architectural precision, warm gold-and-obsidian nocturnal grandeur — never cluttered, cartoonish, or jarring neon slop.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks isolating three into a dedicated vendor chunk for clean static delivery.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Organize the WebGL cinema into modular TypeScript files under src/scene/ (SpireCinemaEngine.ts, DesertSpireTower.ts, VolumetricLaserArray.ts, DancingFountainLake.ts, RadialSpirePyrotechnics.ts, CameraDirector.ts), procedural Web Audio in src/audio/SpireAudio.ts, URL hash persistence in src/utils/wishUrl.ts, offline WebM/PNG export in src/utils/exporter.ts, and all editable copy, show suites, camera presets, and wish templates in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (ensuring 2x PNG poster generation and 60fps MediaRecorder frames never blank out), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and cinematic UnrealBloomPass (strength ~0.85, radius ~0.62, threshold ~0.34) so the high-resolution LED facade pixel curtain, sweeping sky lasers, golden fountain jets, and wrap-around radial pyrotechnics bloom with luminous photographic depth without blowing out dark glass contours.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded calendar years or specific calendar month/day strings anywhere in code, spire LED facade, presets, UI, or exported posters.

## Variables
- [BRAND] — Skyline gala or pavilion house name (default: "Meridian Spire"). Displayed cleanly in the top HUD architectural emblem, quiet colophon, and exported 2x PNG commemorative poster.
- [EDITION_LABEL] — Evergreen ceremonial edition label (default: "New Year Laser Gala"). Timeless celebration label without any calendar year.
- [WISH_HEADLINE] — Default spire LED facade headline (default: "HAPPY NEW YEAR"). High-contrast luminous headline displayed directly up the 3D spire LED pixel curtain and on exported 2x PNG posters.
- [WISH_MESSAGE] — Default skyline greeting message (default: "May every horizon shine with bold vision, warmth, and brilliance."). Scrolling or stacked facade blessing projected on the LED spire curtain and editable live in the Wish Studio.
- [WISH_SENDER] — Default signature or presenter line (default: "From Meridian Pavilion"). Signature credit rendered in the facade display footer and exported 2x PNG keepsake poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-dubai-burj-skyline-laser-new-year in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-dubai-burj-skyline-laser-new-year?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-dubai-burj-skyline-laser-new-year · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
