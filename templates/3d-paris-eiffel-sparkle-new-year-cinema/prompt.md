# 3D Paris-Eiffel Sparkle New Year Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A cinema-grade, full-viewport Three.js 3D Parisian iron lattice tower champagne-sparkle and Seine midnight fireworks symphony featuring thousands of strobing golden lattice bulbs, rotating twin volumetric summit searchlights, synchronized riverfront pyrotechnics mirrored on custom GLSL Seine waves, illuminated stone bridge arches and gliding riverboats, four director camera perspectives, live dynamic midnight countdown with one-click 10-second rehearsal finale, customizable #wish= sky greeting banner, layered procedural Web Audio orchestral chimes and champagne fizz, and offline 60fps WebM plus 2x PNG poster export.

- Audience: Luxury hospitality houses, event directors, creative studios, and individuals sending interactive Parisian midnight sparkle greeting links or projecting an atmospheric New Year countdown centerpiece.
- Goal: Open immediately on frame one into a glowing Parisian midnight riverfront alive with the sparkling iron lattice tower, sweeping apex searchlights, active fireworks, and shimmering Seine mirror reflections, letting visitors direct tower sparkle patterns, launch sky shells on click, customize a floating sky wish with a shareable #wish= URL, enable procedural orchestral chimes and sparkle audio, and export 60fps WebM clips or 2x PNG keepsake posters with zero backend.
- Tone: Nocturnal Parisian haute cinema, warm champagne elegance, luminous architectural grandeur — never garish, cartoonish, or cluttered.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks isolating three into a dedicated vendor chunk so static deployment stays crisp and modular.
  - Import self-hosted Fontsource font weights in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference any external font CDN.
  - Organize the WebGL cinema into modular TypeScript files under src/scene/ (ParisCinemaEngine.ts, IronLatticeTower.ts, ApexSearchlights.ts, SeineRiverfront.ts, FireworksSymphony.ts, SkyGreetingBanner.ts, CameraDirector.ts), procedural Web Audio in src/audio/ParisAudio.ts, URL hash state in src/utils/wishUrl.ts, offline WebM/PNG export in src/utils/exporter.ts, and all editable copy, presets, suites, and camera definitions in a single src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (so 2x PNG poster generation and 60fps MediaRecorder streams never blank out), ACESFilmicToneMapping with toneMappingExposure: 1.15, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Compose Three.js EffectComposer with RenderPass and cinematic UnrealBloomPass (strength ~0.82, radius ~0.64, threshold ~0.34) so thousands of strobing tower champagne bulbs, twin volumetric summit searchlights, and aerial willow trails glow with authentic photographic halation without crushing dark shadows.
  - Compute the live midnight countdown strictly dynamically via JavaScript Date targeting new Date(now.getFullYear() + 1, 0, 1, 0, 0, 0) with zero hardcoded calendar years or specific calendar month/day strings anywhere in code, sky projection, presets, UI, or exported posters.

## Variables
- [BRAND] — Parisian gala or host atelier name (default: "Lumiere Seine"). Displayed delicately in the top cinema header emblem, bottom-left colophon, and exported 2x PNG commemorative poster.
- [EDITION_LABEL] — Evergreen ceremonial edition label (default: "New Year Gala"). Timeless celebration label without any calendar year.
- [WISH_HEADLINE] — Default sky greeting headline (default: "Happy New Year"). Luminous headline projected gently in the starlit Parisian sky and onto exported 2x PNG posters.
- [WISH_MESSAGE] — Default Parisian wish blessing (default: "May every midnight sparkle with warmth, grace, and unforgettable light."). Personal or corporate greeting displayed beneath the sky headline and editable live in the Wish Studio.
- [WISH_SENDER] — Default signature or presenter credit (default: "From Atelier Lumiere"). Signature credit rendered in the sky projection footer and exported commemorative poster.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-paris-eiffel-sparkle-new-year-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-paris-eiffel-sparkle-new-year-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-paris-eiffel-sparkle-new-year-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
