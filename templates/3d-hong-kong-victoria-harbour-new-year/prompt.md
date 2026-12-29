# 3D Hong Kong Victoria Harbour New Year

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D Victoria Harbour twin-skyline New Year pyromusical light and fireworks showcase uniting thirty-two illuminated waterfront skyscrapers backed by a twinkling mountain ridge, synchronized giant skyscraper LED countdown facade walls accepting custom personal or corporate wishes, an animated heritage double-decker harbour ferry with an interactive bow-deck perspective, three-tier golden waterfall fireworks cascading over custom GLSL shimmering harbour wave reflections, sweeping rooftop searchlight beams, and interactive barge mortar bursts. Built as a modular Vite + React + TypeScript + Tailwind CSS + Three.js studio with single-file editable content in src/content.ts, four director camera modes (Kowloon Pier, Ferry Bow, Peak Overlook, Harbour Aerial), dynamic evergreen midnight countdown with 1-click Rehearse Midnight ten-second skyscraper-wall finale, #wish= URL sharing, zero-file procedural Web Audio pyromusical synth and firework crackles, real 60fps MediaRecorder WebM capture, 2x PNG keepsake poster export, and a crisp 390px mobile drawer.

- Audience: Luxury hospitality venues, waterfront event directors, creative agencies, corporate teams, and individuals sharing bespoke Victoria Harbour New Year greeting links or running a full-screen midnight countdown cinema.
- Goal: Open immediately on frame one into a glowing Victoria Harbour twin-skyline nightscape with illuminated architectural LED countdown facades, sweeping rooftop searchlights, golden waterfall sparks cascading over shimmering harbour waves, a gliding heritage double-decker ferry, and active aerial fireworks—letting visitors switch director cameras, rehearse the midnight skyline countdown, personalize the skyscraper LED wishes, copy #wish= share links, toggle Web Audio pyromusical sound, and export 60fps WebM videos or 2x PNG posters completely offline.
- Tone: Cinematic Hong Kong harbourfront majesty, warm nocturnal obsidian and champagne-gold luxury, architectural precision, and grand pyromusical drama—refined, luminous, and atmospheric, never cartoonish or cluttered.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false, target: 'es2020' }, and manualChunks isolating three into a dedicated vendor chunk for lean static CDN delivery.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never request Google Fonts or external CDNs.
  - Structure the Three.js harbour cinema into modular TypeScript files under src/scene/ (HarbourEngine.ts, TwinSkylines.ts, LedFacadeWalls.ts, HeritageFerry.ts, HarbourWater.ts, PyromusicalFireworks.ts, RooftopLasers.ts, CameraDirector.ts), procedural Web Audio pyromusical synth and firework foley in src/audio/HarbourAudio.ts, URL hash state encoding in src/utils/wishUrl.ts, dynamic countdown logic in src/utils/countdown.ts, offline 60fps WebM and 2x PNG poster capture in src/utils/exporter.ts, and all editable copy, pyromusical suites, camera presets, and wish templates in a single src/content.ts.
  - Initialize WebGLRenderer with { antialias: true, alpha: false, powerPreference: 'high-performance', preserveDrawingBuffer: true } (NEVER set failIfMajorPerformanceCaveat: true so headless software WebGL always renders crisply), ACESFilmicToneMapping with toneMappingExposure: 1.18, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and carefully tuned UnrealBloomPass (strength ~0.76, radius ~0.55, threshold ~0.34) with safe fallback rendering so skyscraper LED countdown facades, golden waterfall cascades, rooftop searchlights, and aerial chrysanthemum bursts glow with cinema richness without clipping typography or blanking frames.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded four-digit calendar years or specific month/day strings anywhere in code, skyscraper LED walls, wish presets, UI chrome, or exported 2x PNG posters.

## Variables
- [BRAND] — Harbourfront gala or host pavilion name (default: "Harbour Meridian"). Displayed in the top HUD crest, quiet colophon, and exported 2x PNG commemorative poster (original fictional name, zero real brands).
- [EDITION_LABEL] — Evergreen New Year edition subtitle (default: "New Year Pyromusical"). Timeless celebratory badge containing zero calendar years or dates.
- [WISH_HEADLINE] — Default skyscraper LED facade wish headline (default: "Happy New Year"). Synchronized live across the hero waterfront skyscraper LED facade walls and rendered onto exported 2x PNG posters.
- [WISH_MESSAGE] — Default harbour celebration greeting message (default: "May golden horizons, calm tides, and radiant new beginnings illuminate every night ahead."). Editable live inside Skyline Wish Studio, displayed across the LED architectural media curtains, and encoded into shareable #wish= links.
- [WISH_SENDER] — Default presenter or sender signature (default: "From Victoria Promenade Studio"). Illuminated on the secondary skyscraper facade wall and stamped cleanly in the 2x PNG poster colophon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-hong-kong-victoria-harbour-new-year in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-hong-kong-victoria-harbour-new-year?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-hong-kong-victoria-harbour-new-year · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
