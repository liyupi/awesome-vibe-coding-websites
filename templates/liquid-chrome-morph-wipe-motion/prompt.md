# Liquid Chrome Morph Wipe Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep midnight (#06070B) 60fps deterministic motion block showcasing a cinema-grade liquid mercury chrome morph wipe transition between two architectural high-contrast scenes ('SCENE A · [SCENE_A_TITLE]' and 'SCENE B · [SCENE_B_TITLE]'). At t = 0.00s, the focal stage is ALREADY rich, sharp, and visually captivating: Scene A ('SCENE A · SYNTHESIS') stands centered in bold sculptural Syne 800 silver-white typography over subtle optical crosshairs and an orbiting specular glass torus emblem, while a glossy crescent of molten liquid chrome with luminous iridescent Cobalt (#38BDF8) and Ultraviolet (#A78BFA) Fresnel edge reflections already crests and ripples along the right diagonal perimeter before sweeping cleanly across the viewport to reveal Scene B ('SCENE B · PRECISION') and sweeping seamlessly back in an 8.0-second deterministic loop exposed via window.__vfSeek(t). On initial load, only the live looping 60fps stage occupying >= 78% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Motion designers, creative directors, launch marketers, and creative technologists building futuristic Y2K showreel transitions, hero stingers, and glossy metallic product reveal clips.
- Goal: Deliver an unmistakably glossy, physical 60fps liquid-chrome morph wipe animation immediately on frame 0 with deterministic window.__vfSeek(t) seeking, live headline customization and Silver/Cobalt/Champagne chrome tint presets, gesture-gated procedural Web Audio metallic synth whoosh SFX with mute toggle, timeline scrubber and speed controls, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Sculptural, liquid-metallic, optical, avant-garde Y2K cinema — pitch midnight void contrasted with mirror-polished mercury highlights and thin-film prismatic Fresnel edges.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/syne/700.css, 800.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D typography and immediately re-render once loaded so Syne 800 headlines render sharply on frame 0.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/chromeWipe.ts, src/engine/waveField.ts, src/engine/canvasRenderer.ts, src/engine/layers/sceneALayer.ts, src/engine/layers/sceneBLayer.ts, src/engine/layers/liquidChromeLayer.ts, src/engine/layers/fresnelEdgeLayer.ts, src/audio/chromeWhooshSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/ChromeWipeStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderChromeWipeFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x) and expose window.__vfSeek = (t: number) => void, window.__vfDuration = 8.0, and window.__vfPlay = () => void on window so headless video recorders, timeline scrubbing, live playback, 2x PNG snapshots, and offline 60fps WebM exports render identical pixel-for-pixel frames.
  - Centralize all default variables ([BRAND], [SCENE_A_TITLE], [SCENE_B_TITLE], [SUB_CAPTION]), 3 one-click headline presets (Synthesis / Precision, Liquid / Kinetic, Vision / Artifact), 3 Chrome Tint palettes (Silver default, Cobalt, Champagne), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional studio or creative label etched subtly in the cinema frame telemetry (default: "Kroma Studio"). Short invented creative studio name displayed in the crisp corner channel index and used as the exported WebM/PNG filename prefix.
- [SCENE_A_TITLE] — Primary uppercase display title for Scene A (1–2 punchy words) (default: "SYNTHESIS"). Hero Syne 800 headline displayed cleanly on Scene A before and after the liquid chrome wave.
- [SCENE_B_TITLE] — Primary uppercase display title for Scene B (1–2 punchy words) (default: "PRECISION"). Contrasting hero Syne 800 headline revealed dynamically as the molten chrome wave sweeps across the stage.
- [SUB_CAPTION] — Compact technical monospace sub-caption beneath the scene title (default: "OPTICAL FLUID ENGINE · 60FPS"). Short uppercase subtitle anchoring the cinema frame telemetry below the hero headline.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-chrome-morph-wipe-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/liquid-chrome-morph-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-chrome-morph-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
