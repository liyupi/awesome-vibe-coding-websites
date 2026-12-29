# Mobile AI Flash Photo Editor App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], an interactive mobile-first film emulation LUT, adaptive flash-fill, and tactile darkroom photo grading studio powered by a real HTML5 Canvas procedural scene & pixel-grading engine with zero external image requests. On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a native darkroom editor app with zero horizontal overflow, top optical telemetry bar, crisp 4:5 live Canvas viewport, precision ruler controls, and bottom mode bar. On desktop viewports (> 640px, verified at 1440x900), present a matte-black architectural darkroom stage pairing a left-side Scenario & Scene Control Console with a centered-right frameless matte-aluminum/obsidian interactive mobile viewport container (402x812px, zero commercial smartphone silhouette).

- Audience: Photographers, creative app designers, frontend engineers, and mobile product builders exploring tactile darkroom controls.
- Goal: Deliver real, immediate visual pixel manipulation on an HTML5 Canvas where every LUT preset, ruler drag, AI Flash auto-balance, Before/After hold, RGB histogram reading, saved recipe, and PNG export works offline at 60fps.
- Tone: Tactile, industrial optical instrument precision — matte darkroom restraint, crisp hairline tick marks, concise photographic terminology, zero marketing fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so bundled static files load cleanly from any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx with zero external font CDNs.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk', sans-serif), sans ('Inter', sans-serif), and mono ('JetBrains Mono', monospace) with tabular-nums for all EV, shutter, and RGB telemetry.
  - Centralize brand copy, scene metadata, 8 original fictional film/flash LUT definitions, and initial saved grade recipes in src/content.ts so swapping variables rewrites all labels cleanly.
  - Implement the offscreen procedural scene renderer, real-time ImageData grading pipeline (Exposure, Contrast, Warmth, Grain, Vignette, Halation + Flash Fill curve), and 64-bin RGB histogram extractor inside src/lib/darkroomEngine.ts, plus optional Web Audio mechanical click synthesis in src/lib/detentAudio.ts.

## Variables
- [BRAND] — Photo studio app name (default: "SilverGrain Lab"). Fictional darkroom app brand shown in the top bar, desktop studio panel, and exported recipe header.
- [HERO_STOCK] — Featured default LUT stock (default: "SG-400 Amber"). Fictional film/flash emulation stock code selected on first load.
- [DEFAULT_SCENE] — Initial procedural canvas scene (default: "Brutalist Atrium"). Name of the initial procedural architectural/photographic canvas frame loaded on boot.
- [STUDIO_CODE] — Instrument badge code (default: "DARKROOM · MK-IV"). Short industrial badge code displayed in the studio console and optical telemetry strip.
- [STAGE_SUBTITLE] — Desktop stage subtitle (default: "Real-time HTML5 Canvas film emulation, adaptive flash fill, and precision ruler grading."). Concise one-line description displayed above the desktop scenario buttons.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-ai-flash-photo-editor-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-ai-flash-photo-editor-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-ai-flash-photo-editor-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
