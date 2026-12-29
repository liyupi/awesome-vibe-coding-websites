# Kinetic Split-Word Headline Slam Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed pitch obsidian (#08080A) 60fps deterministic motion block showcasing a high-energy brutalist-Swiss kinetic split-word headline slam. Crisp hairline grid divisions, precision corner registration crosshairs, and high-voltage acid lime (#C8FF00) and vermilion (#FF3B30) highlight ink slabs frame four monumental two-word kinetic beats ([BEAT_1] 'BUILD FASTER', [BEAT_2] 'ZERO BOILERPLATE', [BEAT_3] '60FPS CRAFT', [BEAT_4] 'SHIP GLOBAL') across a seamless 7.2s loop. Crucially, Beat 1 ('BUILD FASTER') is ALREADY boldly visible, centered, sharp, and unclipped right from t = 0.00s through t = 1.40s so the very first frame hits like a finished Swiss launch poster before slamming through elastic whole-word mask wipes, micro-camera impact shake, gesture-gated Web Audio sub-bass thump SFX, and deterministic window.__vfSeek(t). On initial load, only the live looping 60fps typography stage occupying >= 80% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Startup founders, launch marketers, design engineers, creative directors, and developer-tool teams creating high-impact brutalist typography trailers, keynote stings, and social announcement reels.
- Goal: Deliver an immediately legible, high-impact 60fps brutalist kinetic split-word headline slam from frame 0 with deterministic window.__vfSeek(t) seeking, live custom 4-beat headline editing, curated launch presets, gesture-gated Web Audio bass thump SFX with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Brutalist, razor-sharp, Swiss-engineered, kinetic, and explosive — stark pitch obsidian canvas cut by surgical grid hairlines, acid lime and vermilion ink slabs, and heavy grotesque impact typography.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/archivo-black (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/archivo-black/400.css; @fontsource/space-grotesk/500.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D typography so Archivo Black renders crisply on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/kineticSlam.ts, src/engine/easing.ts, src/engine/timeline.ts, src/engine/canvasRenderer.ts, src/engine/layers/gridFrameLayer.ts, src/engine/layers/headlineSlamLayer.ts, src/engine/layers/impactFxLayer.ts, src/audio/bassThumpSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/KineticStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderKineticSlamFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.2) (432 frames = 7.2s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 7.2, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [BEAT_1], [BEAT_2], [BEAT_3], [BEAT_4]), paired Swiss eyebrow metadata tags ('01 // VELOCITY', '02 // CLEAN CORE', '03 // DETERMINISTIC', '04 // LAUNCH READY'), 3 curated presets ('Launch Manifesto', 'Dev Tool Drop', 'Design System Reveal'), 4 brutalist color palettes, aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional studio or product name stamped in the Swiss top-left registration header (default: "Voltgrid Studio"). Short invented product or studio name rendered in uppercase JetBrains Mono and used as the exported WebM/PNG filename prefix.
- [BEAT_1] — Opening hero split-word headline (2 crisp words separated by space) (default: "BUILD FASTER"). Displayed immediately at full bold clarity on t = 0.00s; second word locks onto the signature Acid Lime highlight slab.
- [BEAT_2] — Second kinetic slam headline (2 crisp words separated by space) (default: "ZERO BOILERPLATE"). Slams in on Beat 2 with high-contrast Vermilion slab highlight behind the first word.
- [BEAT_3] — Third kinetic slam headline (2 crisp words separated by space) (default: "60FPS CRAFT"). Slams in on Beat 3 with Acid Lime highlight slab and brutalist offset wire-stroke echo.
- [BEAT_4] — Closing kinetic slam headline (2 crisp words separated by space) (default: "SHIP GLOBAL"). Final impact beat closing the 7.2s cycle with duo-tone lime-and-vermilion kinetic accents.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-split-word-headline-slam-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-split-word-headline-slam-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-split-word-headline-slam-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
