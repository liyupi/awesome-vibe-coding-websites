# 3D Sydney Harbour Fireworks Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D harbour fireworks symphony staged across an illuminated parabolic steel-arch bridge with an iconic cascading golden spark-curtain waterfall, a sculptural multi-shell waterfront performing pavilion, glowing harbour spectator yachts, and real-time shimmering water mirror reflections. Includes an interactive fireworks palette and tempo choreography board, tap-to-launch aerial mortars, three cinematic camera angles, live dynamic midnight countdown with a one-click 10-second rehearsal trigger, customizable #wish= sky-message greeting banner, layered procedural Web Audio synthesis, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Event producers, luxury hospitality teams, creative agencies, and individuals sharing interactive New Year fireworks greeting links or presenting a live harbour midnight countdown display.
- Goal: Open immediately on frame one into a glowing nocturnal harbour panorama alive with the bridge golden curtain waterfall, active aerial fireworks, and shimmering reflections, empowering visitors to choreograph palettes, personalize a floating sky wish, copy a #wish= link, toggle procedural pyrotechnic audio, and download a 60fps WebM video or 2x PNG poster with zero backend.
- Tone: Grand waterfront cinema, warm nocturnal luxury, symphonic midnight spectacle — never cartoonish, cluttered, or harsh.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks isolating three into a dedicated vendor chunk for clean static output.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Structure the WebGL cinema into modular TypeScript files under src/scene/ (HarbourEngine.ts, HarbourBridge.ts, WaterfrontPavilion.ts, HarbourWater.ts, FireworksSymphony.ts, SkyMessageBanner.ts, CameraDirector.ts), procedural sound in src/audio/FireworksAudio.ts, URL hash persistence in src/utils/wishUrl.ts, offline export in src/utils/exporter.ts, and all editable copy/suites/presets in a single src/content.ts.
  - Configure WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (so 2x PNG poster capture and 60fps MediaRecorder frames never blank out), ACESFilmicToneMapping with toneMappingExposure: 1.16, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and cinematic UnrealBloomPass (strength ~0.76, radius ~0.60, threshold ~0.38) so cascading golden waterfall embers, aerial willow trails, and waterfront pavilion shells carry luminous photographic bloom without clipping highlights.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded calendar years or specific month/day strings anywhere in code, sky banner, UI, or exported posters.

## Variables
- [BRAND] — Harbour gala or host house name (default: "Cove Sovereign"). Displayed subtly in the top HUD emblem, harbour colophon, and exported 2x PNG commemorative poster.
- [EDITION_LABEL] — Evergreen ceremonial edition label (default: "New Year Edition"). Evergreen holiday label without any calendar year.
- [WISH_HEADLINE] — Default sky greeting headline (default: "Happy New Year"). Luminous headline projected cleanly in the night sky above the bridge arch and onto exported posters.
- [WISH_MESSAGE] — Default waterfront wish message (default: "May every tide bring brilliance, warmth, and unforgettable horizons."). Custom personal or company blessing displayed beneath the sky headline and editable live.
- [WISH_SENDER] — Default signature or presenter line (default: "From Harbour Atelier"). Signature credit rendered in the sky projection footer and exported 2x PNG poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-sydney-harbour-fireworks-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-sydney-harbour-fireworks-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-sydney-harbour-fireworks-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
