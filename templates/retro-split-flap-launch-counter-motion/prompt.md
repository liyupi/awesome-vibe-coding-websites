# Retro Split-Flap Launch Counter Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed dark matte charcoal (#0C0D10) 60fps deterministic motion block showcasing a precision-machined mechanical split-flap launch counter board. Fourteen oversized uppercase character flaps on the hero row and a paired compact secondary telemetry row cascade in left-to-right mechanical waves through four dramatic launch milestones ([PHRASE_1] 'NEW RELEASE', [PHRASE_2] '4.8X FASTER', [PHRASE_3] 'ZERO LATENCY', [PHRASE_4] 'SHIP TODAY'), complete with realistic upper/lower flap lighting and cast shadow depth, machined central axle pins, warm amber indicator LEDs, gesture-gated procedural Web Audio mechanical clack clicks, and deterministic window.__vfSeek(t) time control. On initial load, only the live looping 60fps split-flap stage occupying >= 75% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Product founders, developer-tool teams, launch marketers, and motion engineers creating tactile retro-industrial launch teasers, release announcements, and kinetic milestone loops.
- Goal: Deliver an unmistakable industrial-grade 60fps mechanical split-flap launch animation immediately on load with deterministic window.__vfSeek(t) seeking, live milestone presets and custom phrase editing, gesture-gated Web Audio mechanical clacks with mute toggle, timeline scrubber and playback speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code export with zero external network requests.
- Tone: Tactile, industrial, precision-machined, kinetic, and authoritative — matte dark aluminum hardware paired with warm tungsten-amber LED glow and crisp mechanical rhythm.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/barlow-condensed (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/barlow-condensed/600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define condensed display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D glyphs so Barlow Condensed uppercase characters render crisply on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/splitFlap.ts, src/engine/drumSequence.ts, src/engine/flapPhysics.ts, src/engine/canvasRenderer.ts, src/engine/layers/chassisLayer.ts, src/engine/layers/flapTileLayer.ts, src/engine/layers/ledRailLayer.ts, src/engine/layers/telemetryFooterLayer.ts, src/audio/mechanicalClackSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/SplitFlapStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderSplitFlapFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [PHRASE_1], [PHRASE_2], [PHRASE_3], [PHRASE_4]), paired secondary telemetry sub-phrases ('EDGE ENGINE', 'SUB-MS CORE', 'GLOBAL MESH', 'DEPLOY READY'), 3 one-click milestone presets (Launch Milestones, Server Telemetry, Hardware Drop), 4 machined finish palettes, aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional company or product name engraved on the top mechanical board fascia (default: "Kestrel Labs"). Short invented tech or hardware name stamped subtly onto the dark aluminum chassis plate and used as the exported WebM/PNG filename prefix.
- [PHRASE_1] — Milestone 1 split-flap headline (up to 14 uppercase characters) (default: "NEW RELEASE"). First launch milestone revealed across the 14-column hero split-flap row.
- [PHRASE_2] — Milestone 2 split-flap headline (up to 14 uppercase characters) (default: "4.8X FASTER"). Second launch milestone featuring a punchy quantitative speed or impact metric.
- [PHRASE_3] — Milestone 3 split-flap headline (up to 14 uppercase characters) (default: "ZERO LATENCY"). Third launch milestone highlighting core technical reliability or breakthrough.
- [PHRASE_4] — Milestone 4 split-flap headline (up to 14 uppercase characters) (default: "SHIP TODAY"). Fourth launch milestone closing the cycle with a bold call to action.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/retro-split-flap-launch-counter-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/retro-split-flap-launch-counter-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/retro-split-flap-launch-counter-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
