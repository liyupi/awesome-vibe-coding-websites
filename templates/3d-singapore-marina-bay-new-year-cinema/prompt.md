# 3D Singapore Marina Bay New Year Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, futuristic-luxury full-viewport Three.js 3D Marina Bay New Year waterfront laser-fountain and pyrotechnic showcase uniting a monumental three-tower cantilevered sky-garden skyline, sculpted lotus waterfront pavilion, illuminated double-helix pedestrian bridge, twenty-eight glowing translucent floating wish spheres drifting across custom GLSL bay mirror reflections, choreographed volumetric laser cones, an animated holographic water-curtain midnight countdown rising from bay fountains, and synchronized sky-garden rooftop fireworks bursts. Built as a clean modular Vite + React + TypeScript + Tailwind CSS + Three.js studio with single-file editable copy in src/content.ts, four director camera modes (Bay Promenade, Wish-Sphere Drift, Sky-Garden Deck, Bayfront Aerial), dynamic evergreen midnight countdown with 1-click Rehearse Midnight laser-fountain crescendo, interactive custom wish-sphere release, #wish= URL sharing, procedural Web Audio ambient synth and celebratory crescendo, real 60fps MediaRecorder WebM capture, crisp 2x PNG keepsake poster export, and a streamlined 390px mobile drawer.

- Audience: Futuristic hospitality destinations, luxury event producers, creative studios, corporate hosts, and individuals sending bespoke Marina Bay floating-sphere New Year greeting links or displaying a full-screen midnight countdown cinema.
- Goal: Open immediately on frame one into a glowing Marina Bay nocturnal waterfront alive with the illuminated three-tower cantilevered sky-garden firing golden rooftop bursts, sweeping volumetric laser fans, a luminous holographic water-curtain countdown above active bay fountains, twenty-eight translucent floating wish spheres drifting across shimmering bay mirror reflections, and active sky fireworks—enabling visitors to release custom wish spheres, rehearse the midnight laser-fountain finale, switch 4 director cameras, share #wish= links, toggle Web Audio synth, and export 60fps WebM videos or 2x PNG posters completely offline.
- Tone: Futuristic tropical bayfront cinema, warm obsidian and champagne-gold nocturnal luxury accented by crisp aqua holographic light—architectural, poetic, and luminous, never cartoonish or cluttered.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false, target: 'es2020' }, and manualChunks isolating three into a dedicated vendor chunk for lean static delivery.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never request external font CDNs.
  - Organize the Three.js bayfront cinema into focused TypeScript modules under src/scene/ (MarinaEngine.ts, SkyGardenSkyline.ts, FloatingWishSpheres.ts, HolographicWaterCurtain.ts, LaserFountainShow.ts, RooftopFireworks.ts, BayMirrorWater.ts, CameraDirector.ts), procedural Web Audio ambient synth and celebratory crescendo in src/audio/MarinaAudio.ts, URL hash state encoding in src/utils/wishUrl.ts, dynamic countdown logic in src/utils/countdown.ts, offline 60fps WebM and 2x PNG poster capture in src/utils/exporter.ts, and all editable copy, light-show suites, camera presets, and community sphere wishes in a single src/content.ts.
  - Initialize WebGLRenderer with { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true } (NEVER set failIfMajorPerformanceCaveat: true so headless software WebGL always renders crisply), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and tuned UnrealBloomPass (strength ~0.78, radius ~0.56, threshold ~0.34) with safe direct-render fallback so glowing translucent floating wish spheres, holographic water-curtain projections, volumetric sky-garden lasers, and rooftop fireworks radiate cinema luminosity without blowing out HUD clarity or blanking frames.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded four-digit calendar years or specific month/day strings anywhere in code, holographic water curtains, floating wish spheres, presets, UI chrome, or exported 2x PNG posters.

## Variables
- [BRAND] — Waterfront celebration pavilion or host name (default: "Solstice Bayfront"). Displayed in the top HUD emblem, discreet colophon, and exported 2x PNG commemorative poster (original fictional name, zero real brands).
- [EDITION_LABEL] — Evergreen holiday cinema edition label (default: "New Year Light Symphony"). Timeless celebratory subtitle containing zero calendar years or dates.
- [WISH_HEADLINE] — Default holographic water-curtain & hero wish-sphere headline (default: "Happy New Year"). Projected onto the luminous holographic water curtain and hero floating bay sphere, and rendered on 2x PNG posters.
- [WISH_MESSAGE] — Default floating wish-sphere blessing message (default: "May radiant horizons, bold curiosity, and serene tides illuminate every chapter ahead."). Editable live in Wish Sphere Studio, displayed on the hero floating sphere and holographic bay projection, and encoded into #wish= share links.
- [WISH_SENDER] — Default presenter or sender signature (default: "From Bayfront Light Atelier"). Displayed beneath the holographic water-curtain blessing and in the 2x PNG keepsake poster colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-singapore-marina-bay-new-year-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-singapore-marina-bay-new-year-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-singapore-marina-bay-new-year-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
