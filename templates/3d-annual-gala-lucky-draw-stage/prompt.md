# 3D Annual Gala Lucky Draw Stage

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A full-bleed B2B corporate annual gala 3D lucky draw big-screen stage application for [BRAND], hosted for [HOST_ORG] at [VENUE_SUBTITLE]. It displays an interactive Three.js 3D Fibonacci-sphere nebula of luminous champagne-gold and ivory employee plaques surrounded by volumetric gala spotlights and brass orbital rings, complete with CSV/paste roster import, configurable Grand/First/Second/Third prize tiers, strict duplicate-exclusion draw logic, live winners ledger with CSV/JSON/2x PNG poster and 60fps WebM clip exports, procedural Web Audio drumroll and brass fanfare, localStorage persistence, fullscreen Stage Focus hotkeys, and single-file src/content.ts branding.

- Audience: Corporate event producers, HR and people operations teams, startup founders, and live gala MCs projecting onto banquet hall LED walls or operating draws from laptops and phones.
- Goal: Deliver an immediately usable, theater-grade interactive lucky draw stage that runs 100% locally in the browser with fair unbiased selection, dramatic ceremony pacing, instant roster replacement, and shareable visual exports.
- Tone: Ceremonial, gilded, authoritative, and theatrical without casino clutter—warm banquet hospitality fused with precision broadcast stagecraft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.minify: 'esbuild' so static relative paths work cleanly under any subpath.
  - Configure Tailwind CSS theme tokens for obsidian (#080608), bronze (#130F12), slate (#1C161A), champagne (#E6C27A), ivory (#F7E7C4), crimson (#C4243B), porcelain (#F5EFE6), travertine (#A99C8E), and emerald (#34C785), plus font families display ('Cormorant Garamond', Georgia, serif), sans ('Plus Jakarta Sans', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Import self-hosted Fontsource weights in src/main.tsx: @fontsource/cormorant-garamond (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600).
  - Centralize all default copy, organization metadata, prize tiers, and the 60-employee fictional roster inside a single documented src/content.ts module so event teams can rebrand in five minutes.
  - Isolate Three.js WebGL stage rendering in src/stage/GalaSphereEngine.ts, procedural Web Audio synthesis in src/audio/galaAudio.ts, unbiased crypto RNG + persistence in src/state/drawStore.ts, and offline 2x PNG poster & 60fps WebM recording helpers in src/export/stageExport.ts.
  - Keep preserveDrawingBuffer: true on the Three.js WebGLRenderer (or capture inside the animation frame) so both 2x PNG certificate posters and 60fps WebM captureStream(60) recordings work reliably across browsers without blank frames.

## Variables
- [BRAND] — Stage system brand name (default: "AurumGala Live"). Fictional gala stage system name shown in the top mark and page title
- [HOST_ORG] — Hosting company or organization (default: "Helios Foundry"). Fictional company hosting the annual party; editable live inside the Studio drawer and src/content.ts
- [EVENT_TITLE] — Annual gala headline (default: "Annual Gala Grand Draw"). Evergreen celebration title with zero calendar years or dates
- [VENUE_SUBTITLE] — Stage or hall subtitle (default: "Grand Ballroom Main Stage"). Short venue or ceremony line shown beneath the gala title
- [PRIMARY_CTA] — Primary draw launch button copy (default: "Launch Draw"). 2 to 3 action words on the main stage trigger button
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-annual-gala-lucky-draw-stage in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-annual-gala-lucky-draw-stage?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-annual-gala-lucky-draw-stage · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
