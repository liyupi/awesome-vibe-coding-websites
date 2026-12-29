# 3D Times Square Ball Drop Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D metropolitan midtown skyscraper canyon staging an interactive crystal ball drop New Year countdown. The scene centers on a faceted glowing geodesic crystal ball descending an illuminated broadcast spire surrounded by towering dynamic LED billboards that display customizable personal confessions or company greetings, 3D aerodynamic confetti snowfall, volumetric searchlights, rooftop fireworks, four smooth director camera perspectives, URL hash wish sharing, procedural Web Audio synthesis, and offline 60fps WebM plus 2x PNG commemorative poster export.

- Audience: Creative studios, brand marketers, event producers, and individuals sending bespoke interactive New Year greeting links or displaying a full-screen midnight countdown centerpiece.
- Goal: Deliver an immediately breathtaking first-frame 3D nocturnal cinema experience that lets any visitor rehearse the ten-second midnight crystal ball drop, customize the towering city billboards with their own message, share a persistent #wish= link, enjoy procedural sound, and export a 60fps WebM video or 2x PNG poster with zero backend.
- Tone: Opulent metropolitan cinema, warm midnight ceremony, tactile luxury hospitality — never cartoonish, cluttered, or cheap.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks splitting three into its own vendor chunk so production output stays clean and fast.
  - Import self-hosted Fontsource weights in src/main.tsx for Cinzel (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Architect the Three.js WebGL scene into clean, dedicated TypeScript modules under src/scene/ (CinemaEngine.ts, SkyscraperCanyon.ts, CrystalBallSpire.ts, BillboardWall.ts, ConfettiAndFireworks.ts, CameraDirector.ts), procedural audio in src/audio/SoundEngine.ts, URL hash state in src/utils/wishUrl.ts, browser recording/poster export in src/utils/exporter.ts, and all editable copy/presets in a single src/content.ts.
  - Configure WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (required for reliable 2x PNG poster capture and MediaRecorder frames), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Use Three.js EffectComposer with RenderPass and subtle UnrealBloomPass (strength ~0.68, radius ~0.55, threshold ~0.42) so the geodesic crystal ball, spire rings, LED billboards, and rooftop pyrotechnics radiate genuine cinematic halation without washing out typography.
  - Compute the live midnight countdown strictly via dynamic JavaScript Date logic targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded calendar years or date strings anywhere in code, UI, billboards, or exported posters.

## Variables
- [BRAND] — Venue or celebration house name (default: "Aurelia Plaza"). Displayed subtly in the top HUD emblem, spire tower crest, and exported commemorative poster colophon.
- [EDITION_LABEL] — Evergreen edition badge (default: "New Year Edition"). Evergreen ceremonial subtitle without any calendar year.
- [WISH_HEADLINE] — Default hero billboard headline (default: "Happy New Year"). Large display greeting rendered across the central 3D skyscraper jumbotron and poster.
- [WISH_MESSAGE] — Default personal or company wish copy (default: "To bold horizons, midnight brilliance, and every dream ahead."). Secondary custom toast rendered on flanking LED billboards and editable live in the Wish Studio.
- [WISH_SENDER] — Default signature or host line (default: "From Atelier Meridian"). Signature credit displayed on the lower marquee ribbon and exported 2x PNG poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-times-square-ball-drop-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-times-square-ball-drop-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-times-square-ball-drop-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
