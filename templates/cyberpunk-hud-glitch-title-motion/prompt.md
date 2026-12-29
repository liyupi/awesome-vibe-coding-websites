# Cyberpunk HUD Glitch Title Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep carbon (#07080D) 60fps deterministic Cyberpunk HUD glitch title sting featuring chamfered 45-degree tactical cyan (#00F0FF) and signal magenta (#FF2A85) targeting brackets framing a razor-sharp grotesque and monospace title ('[TITLE_MAIN] [STATUS_TAG]', default 'NEURAL CORE // ONLINE'). At t = 0.00s, the tactical HUD targeting frame, corner 45-degree chamfer brackets, crisp Plasma White title lettering, faint background reticle grid, and live coordinate telemetry rails are ALREADY locked, balanced, and unmistakably legible—never blank, unlit, or scrambled beyond recognition. Over a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), luminous horizontal cyan laser scan-beam sweeps glide across the visor, controlled deterministic chromatic RGB split pulses kick brief crisp cyan/magenta micro-slices while keeping the core white title effortlessly readable, and live rolling azimuth/vector telemetry counters stay 100% consistent with the active lock-on state. On initial load, only the live 60fps Cyberpunk HUD stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: AI launch marketers, sci-fi creators, game studios, cybersecurity keynotes, and developer tool founders building high-impact tech title stings.
- Goal: Deliver a razor-sharp, immediately legible 60fps Cyberpunk HUD glitch title sting right from t = 0.00s with deterministic window.__vfSeek(t) seeking, chamfered 45-degree cyan/magenta targeting brackets, controlled chromatic RGB split pulses, horizontal scan-beam sweeps, rolling telemetry coordinates, gesture-gated HUD lock-on synth chirp Web Audio with mute toggle, live custom title inputs, 3 cyber neon palettes, timeline scrubber, real offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: High-craft tactical sci-fi precision — deep carbon black void, surgical neon cyan and signal magenta edge lighting, disciplined chromatic glitch micro-pulses, and military-grade telemetry clarity.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css) and define display, mono, and sans font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D HUD typography and immediately re-render once ready so frame 0 renders with razor-sharp glyphs.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/cyberHud.ts, src/engine/noiseSeed.ts, src/engine/canvasRenderer.ts, src/engine/layers/hudGridLayer.ts, src/engine/layers/chamferBracketsLayer.ts, src/engine/layers/glitchTitleLayer.ts, src/engine/layers/telemetryScanLayer.ts, src/audio/hudSynthSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/CyberHudStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderCyberHudFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.2) (432 frames = 7.2s seamless loop at 60fps, speed-scalable 0.5x–2.0x; use deterministic seeded pulse windows in noiseSeed.ts so every chromatic RGB micro-split, scanline sweep, and telemetry coordinate is 100% reproducible for window.__vfSeek(t)) and expose window.__vfSeek, window.__vfDuration = 7.2, and window.__vfPlay on window.
  - Centralize all default variables ([BRAND], [TITLE_MAIN], [STATUS_TAG], [SECTOR_CODE]), 3 sci-fi callout presets ('Neural Core // Online', 'Protocol Zero // Active', 'Quantum Mesh // Ready'), 3 cyber neon palettes (Tactical Cyan/Magenta default #00F0FF/#FF2A85, Acid Matrix #39FF88/#00F0FF, Crimson Overdrive #FF2A55/#F59E0B), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional tech division callsign stamped in the top HUD rail (default: "Vektor Labs"). Short invented sci-fi unit or product callsign shown in the HUD frame corner and used as the exported WebM/PNG filename prefix.
- [TITLE_MAIN] — Primary bold cyberpunk title before the slash delimiter (default: "NEURAL CORE"). 2 to 3 bold uppercase words rendered in razor-sharp Space Grotesk Plasma White inside the targeting visor.
- [STATUS_TAG] — Monospace slash status tag paired inline or stacked cleanly with the title (default: "// ONLINE"). Short uppercase tactical status tag rendered in glowing Tactical Cyan JetBrains Mono.
- [SECTOR_CODE] — Technical HUD sector callsign displayed along the lower bracket rail (default: "SEC-04 · LOCK ENGAGED"). Concise fictional HUD designation (never include calendar dates, years, or real franchises).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/cyberpunk-hud-glitch-title-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/cyberpunk-hud-glitch-title-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-hud-glitch-title-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
