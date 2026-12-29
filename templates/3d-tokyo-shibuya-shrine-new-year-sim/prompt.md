# 3D Tokyo Shibuya Shrine New-Year Sim

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D dual-world Tokyo New Year celebration combining two seamlessly connected nocturnal worlds: (1) an amber-lantern vermilion torii hillside shrine courtyard featuring a patinated cast-bronze temple bell struck by a physics-driven swinging wooden beam counting up to 108 midnight chimes plus an interactive wooden fortune-stick shaker drawing illustrated washi paper blessing slips, and (2) a one-click torii portal transition into a bustling rain-slick neon Tokyo crossing plaza with curved skyscraper LED billboards displaying live customizable personal or company greetings, crossing pedestrian light trails, and midnight aerial fireworks. Includes 4 director camera modes, dynamic next-midnight countdown computed from the local clock with 1-click Rehearse Midnight, procedural Web Audio harmonics, #wish= URL sharing, offline 60fps WebM recording, crisp 2x PNG keepsake posters, and clean 390px mobile drawer controls.

- Audience: Creative studios, hospitality and cultural brands, event directors, and individuals sharing personalized interactive Tokyo New Year greeting links or running a live midnight countdown display.
- Goal: Open immediately on frame one into a glowing, snow-dusted vermilion torii and amber-lantern shrine courtyard with an active hovering bronze temple bell, allowing visitors to strike the pendulum bell toward 108 chimes, shake a wooden fortune box for illustrated blessing slips, leap through a 1-click portal into a glowing neon crossing plaza with editable skyscraper LED greetings, copy #wish= links, toggle procedural Web Audio, and export 60fps WebM videos or 2x PNG posters completely offline.
- Tone: Atmospheric Tokyo cinema, reverent warm amber serenity paired with electric nocturnal crossing splendor — refined, tactile, and evocative, never cartoonish or cluttered.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks isolating three into a dedicated vendor chunk so static production bundles stay lean and deterministic.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never load any external font CDN.
  - Architect the Three.js dual-world simulation into clean TypeScript modules under src/scene/ (TokyoEngine.ts, ShrineWorld.ts, TempleBellPhysics.ts, ShibuyaCrossingWorld.ts, PortalTransition.ts, FireworksAndSnow.ts, CameraDirector.ts), procedural sound synthesis in src/audio/TokyoAudio.ts, fortune slip renderer and drawer in src/components/OmikujiModal.tsx, URL hash state encoding in src/utils/wishUrl.ts, offline WebM and 2x PNG poster capture in src/utils/exporter.ts, and all editable copy, billboards, fortunes, cameras, and wish presets in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (guaranteeing non-blank 2x PNG poster captures and steady 60fps MediaRecorder WebM streams), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and tuned UnrealBloomPass (strength ~0.78, radius ~0.58, threshold ~0.36) so swaying amber paper lanterns, acoustic bronze shockwave rings, curved neon LED billboards, and golden willow fireworks glow cinematically without washing out legible UI or billboard typography.
  - Compute the live midnight countdown strictly dynamically using JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded four-digit calendar years or specific month/day date strings anywhere in code, billboards, fortunes, UI chrome, or exported posters.

## Variables
- [BRAND] — Sanctuary or host studio name (default: "Akari Nocturne"). Displayed in the top HUD monogram emblem, skyscraper colophon ribbon, and exported 2x PNG keepsake poster.
- [EDITION_LABEL] — Evergreen holiday edition label (default: "New Year Edition"). Evergreen seasonal label containing no calendar year.
- [WISH_HEADLINE] — Default greeting headline for billboard and shrine plaque (default: "Happy New Year"). Displayed prominently on the giant curved crossing skyscraper LED billboard, the serene shrine lantern plaque, and exported 2x PNG posters.
- [WISH_MESSAGE] — Default personal or corporate blessing line (default: "May quiet lanternlight and electric horizons guide every step ahead."). Editable live in Wish Studio and encoded cleanly into shareable #wish= links.
- [WISH_SENDER] — Default presenter or sender signature (default: "From Akari House Tokyo"). Rendered on the skyscraper LED footer ticker, shrine wishing plaque, and 2x PNG poster colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-tokyo-shibuya-shrine-new-year-sim in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-tokyo-shibuya-shrine-new-year-sim?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-tokyo-shibuya-shrine-new-year-sim · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
