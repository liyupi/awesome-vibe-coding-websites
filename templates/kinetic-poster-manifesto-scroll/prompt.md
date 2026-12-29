# Kinetic Poster Manifesto Scroll

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed crisp alabaster (#F5F4F0) 60fps deterministic Swiss brutalist kinetic manifesto poster motion block featuring monumental stacked grotesque bands ('[BAND_ONE]' default 'CLARITY OVER NOISE' / '[BAND_TWO]' default 'BUILT FOR SPEED' / '[BAND_THREE]' default 'ZERO BOILERPLATE') gliding in crisp opposing horizontal velocities with bold signal vermilion (#E03C28) and pitch black (#111111) contrast, framed by hairline 1px Swiss structural grid rules, corner registration crosshairs, and numbered index rail markers ('01', '02', '03'). At t = 0.00s, all three massive typographic bands, the inverted vermilion middle ribbon, crisp Swiss folio bar ('[BRAND]' default 'Norma Press' and '[FOLIO_TAG]' default 'MANIFESTO SPECIMEN · NO. 04'), and velocity rail readouts are ALREADY bold, razor-sharp, and heroically balanced across the poster frame—never opening on a blank canvas. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), alternating bands stream in exact integer-period opposing horizontal velocities punctuated by taut rhythmic cadence pulses every 2.0 seconds and subtle Swiss index bar accents. On initial load, only the live 60fps Swiss poster stage occupying >= 86% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Design agencies, creative developers, typography studios, product marketing teams, and founders seeking high-impact Swiss brutalist kinetic manifesto visuals.
- Goal: Deliver an unmistakably bold, razor-sharp 60fps Swiss kinetic manifesto poster right from t = 0.00s with deterministic window.__vfSeek(t) seeking, three monumental stacked grotesque bands gliding in crisp opposing horizontal velocities framed by hairline Swiss index markers, gesture-gated rhythmic mechanical click Web Audio SFX with mute toggle, live custom inputs for all three slogans, 3 Swiss palettes, timeline scrubber, real offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Uncompromising Swiss brutalist editorial authority — matte archival alabaster stock, high-voltage signal vermilion ribbon, razor-black grotesque letterforms, 1px hairline engineering rules, and disciplined typographic rhythm.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before measuring and painting Canvas 2D grotesque marquee bands and immediately re-render once ready so frame 0 letter spacing and kerning are razor-sharp.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/manifesto.ts, src/engine/paperSurface.ts, src/engine/kinematics.ts, src/engine/canvasRenderer.ts, src/engine/layers/swissGridLayer.ts, src/engine/layers/kineticBandsLayer.ts, src/engine/layers/indexRailLayer.ts, src/audio/swissClickSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/ManifestoStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderManifestoFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x; compute exact measured tile widths per band so each band travels an exact integer multiple of its phrase period over 8.0s, guaranteeing pixel-perfect seamless wrapping at t = 8.00s ≡ 0.00s and 100% reproducibility for window.__vfSeek(t)) and expose window.__vfSeek, window.__vfDuration = 8.0, and window.__vfPlay on window.
  - Centralize all default variables ([BRAND], [BAND_ONE], [BAND_TWO], [BAND_THREE], [FOLIO_TAG]), 3 Swiss manifesto presets ('Clarity / Speed / Boilerplate', 'Craft / Systems / 60FPS', 'Form / Signal / Precision'), 3 Swiss palettes (Alabaster Signal default #F5F4F0/#E03C28/#111111, Obsidian Signal #0E0E0E/#E03C28/#F5F4F0, Cobalt Print #F5F4F0/#1D4ED8/#111111), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional Swiss print press or studio imprint in the top folio rail (default: "Norma Press"). Short invented design studio or print house name stamped in the hairline Swiss header and used as the exported WebM/PNG filename prefix.
- [BAND_ONE] — Top monumental kinetic grotesque manifesto slogan (default: "CLARITY OVER NOISE"). 2 to 4 bold uppercase words gliding smoothly leftward across Band 01.
- [BAND_TWO] — Center inverted signal-vermilion opposing-velocity manifesto slogan (default: "BUILT FOR SPEED"). 2 to 4 bold uppercase words gliding rightward across the high-impact vermilion centerpiece band.
- [BAND_THREE] — Bottom kinetic grotesque manifesto slogan with solid/outline cadence (default: "ZERO BOILERPLATE"). 2 to 4 bold uppercase words gliding leftward across Band 03.
- [FOLIO_TAG] — Swiss poster specimen code displayed on the top-right rail (default: "MANIFESTO SPECIMEN · NO. 04"). Short editorial specimen label (never include calendar dates or years).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-poster-manifesto-scroll in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/kinetic-poster-manifesto-scroll?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-poster-manifesto-scroll · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
