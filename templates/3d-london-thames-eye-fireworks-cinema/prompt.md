# 3D London Thames Eye Fireworks Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D London riverside New Year midnight fireworks symphony uniting a giant illuminated cantilevered observation wheel with rim-mounted radial pyrotechnic launchers, an ornate Neo-Gothic clocktower with four backlit Roman-numeral faces and animated hands, an illuminated arched stone bridge streaming cascading golden waterfalls, and a custom GLSL shimmering Thames river mirroring every burst and lantern in real time. Features synchronized 12-stroke Westminster-style bronze chimes triggering radial ring-burst pyrotechnics directly off the wheel rim, 4 director camera angles (Southbank Waterfront, River Cruiser, Clocktower Aerial, Wheel Hero), live dynamic midnight countdown with 1-click Rehearse Midnight, floating sky-projection greeting with #wish= URL sharing, procedural Web Audio chimes and fireworks score, offline 60fps WebM recording, crisp 2x PNG poster export, and clean 390px mobile drawer controls.

- Audience: Event producers, luxury hospitality groups, creative studios, and individuals sending bespoke London riverside New Year greeting links or running a live midnight countdown celebration screen.
- Goal: Open immediately on frame one into a glowing London riverfront nightscape alive with the backlit observation wheel firing radial golden bursts, illuminated Gothic clocktower dials, cascading golden waterfalls over shimmering Thames reflections, and active sky fireworks, letting visitors direct fireworks suites, ring the 12-stroke chimes, personalize the sky-projection wish, copy #wish= links, toggle Web Audio, and export 60fps WebM videos or 2x PNG posters completely offline.
- Tone: Grand London riverside cinema, warm nocturnal luxury, symphonic midnight majesty — refined, atmospheric, and architectural, never cartoonish or cluttered.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks isolating three into a dedicated vendor chunk for lean static deployment.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never load external font CDNs.
  - Organize the Three.js cinema into modular TypeScript files under src/scene/ (ThamesEngine.ts, ObservationWheel.ts, GothicClocktower.ts, ThamesRiverWater.ts, WheelFireworksCinema.ts, SkyProjectionBanner.ts, CameraDirector.ts), procedural Web Audio Westminster chimes and pyrotechnics in src/audio/ThamesAudio.ts, URL hash persistence in src/utils/wishUrl.ts, offline WebM and 2x PNG poster capture in src/utils/exporter.ts, and all editable copy, fireworks suites, camera presets, and wish templates in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (so 2x PNG poster exports and 60fps MediaRecorder WebM streams always capture clean frames), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and tuned UnrealBloomPass (strength ~0.80, radius ~0.58, threshold ~0.35) so radial wheel-rim ring-bursts, cascading golden river waterfalls, backlit Gothic clock dials, and aerial willow trails glow with cinematic richness without blowing out crisp typography.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded four-digit calendar years or specific month/day strings anywhere in code, sky projections, presets, UI chrome, or exported posters.

## Variables
- [BRAND] — Riverside gala or host house name (default: "Albion Nocturne"). Displayed in the top HUD emblem, riverfront colophon, and exported 2x PNG commemorative poster.
- [EDITION_LABEL] — Evergreen holiday edition label (default: "New Year Edition"). Evergreen seasonal badge containing no calendar year.
- [WISH_HEADLINE] — Default sky-projection greeting headline (default: "Happy New Year"). Illuminated in the London night sky between the Gothic clocktower and giant observation wheel, and rendered on 2x PNG posters.
- [WISH_MESSAGE] — Default riverside blessing message (default: "May every midnight chime usher in wonder, warmth, and radiant horizons."). Editable live in Wish Studio and encoded cleanly into shareable #wish= URL links.
- [WISH_SENDER] — Default presenter or sender signature (default: "From Southbank Atelier"). Rendered beneath the floating sky projection and inside the 2x PNG poster colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-london-thames-eye-fireworks-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-london-thames-eye-fireworks-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-london-thames-eye-fireworks-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
