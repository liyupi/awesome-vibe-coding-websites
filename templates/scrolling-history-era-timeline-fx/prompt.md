# Scrolling History Era Timeline FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps horizontal documentary era timeline generator featuring a four-tier Swiss tick-mark ruler, inertia deceleration curves, magnetic milestone lock-on with archival serif stat cards and vector schematic glyphs, synthesized Web Audio mechanical ratchet clicks, live milestone/palette editing, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Documentary filmmakers, video essayists, science explainers, editorial motion studios, and educators producing chronological or phased visual breakdowns.
- Goal: Provide a museum-grade, zero-clutter browser studio where creators design, scrub, hear, and export transparent or obsidian-backed 60fps documentary timeline overlays with zero external dependencies or proprietary plugins.
- Tone: Archival Swiss documentary authority: deep matte obsidian, burnished brass precision instruments, crisp vermilion crosshair telemetry, and dignified editorial serif hierarchy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript + Canvas 2D
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so dist/ runs cleanly from any static subpath with zero source maps.
  - Import @fontsource/newsreader (400, 500, 600, 400-italic), @fontsource/ibm-plex-mono (400, 500, 600), and @fontsource/inter (400, 500, 600) locally in src/main.tsx and await document.fonts.ready before painting or exporting the Canvas.
  - Centralize all default variables, the six default ordinal epoch milestones (using ERA 01 through ERA 06 without any calendar years), color presets, speed curve parameters, and code-export template generators in src/content.ts.
  - Implement the entire 60fps animation as a pure deterministic function renderAt(ctx, timeSec, config, width, height) in src/engine/renderTimeline.ts covering a seamless 12.00-second cycle (720 frames at 60fps), including procedural micro-grain tile caching, smooth speed-curve easing (quintic inertia, expo decel, spring overshoot), horizontal tick-ruler rendering, and six bespoke Canvas vector schematic icons.
  - Implement pure Web Audio API mechanical foley synthesis in src/audio/ratchetFoley.ts: velocity-modulated brass escapement micro-ticks on every 0.1 sub-tick crossing plus a resonant low-frequency detent lock thud when snapping onto each Era marker, unlocked only on user gesture.
  - Implement offline 3840x2160 2x PNG export (preserving true transparency in Alpha mode) and 1920x1080 60fps WebM export via canvas.captureStream(60) + MediaRecorder (VP9 preferred with safe codec fallback and frame counter progress) in src/engine/exporter.ts.

## Variables
- [BRAND] — Documentary imprint name (default: "Meridian Press"). Rendered subtly in the archival editorial index strip inside the canvas header plate.
- [SERIES_TITLE] — Timeline series title (default: "Evolution of Signal Networks"). Editorial serif documentary deck title shown in the upper archival plate.
- [ERA_PREFIX] — Epoch index prefix (default: "ERA"). Ordinal prefix paired with two-digit milestone indices (e.g. ERA 01, EPOCH 01, PHASE 01) — never calendar years.
- [ACCENT_HEX] — Primary brass accent hex (default: "#D6A954"). Drives major ruler graduations, card hairline borders, metric callouts, and progress fill.
- [RETICLE_HEX] — Center reticle indicator hex (default: "#E04632"). High-contrast Swiss needle color marking the active locked point along the scrolling ruler.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scrolling-history-era-timeline-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/scrolling-history-era-timeline-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scrolling-history-era-timeline-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
