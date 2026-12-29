# Bauhaus Kinetic Grid Opener Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed warm archival drafting paper (#F5F2EA) 60fps deterministic Bauhaus geometric kinetic grid motion opener featuring primary crimson (#D62828), cobalt (#1D4ED8), cadmium yellow (#EAB308), and pitch ink black (#111111) interlocking primitives gliding and rotating 90 degrees across crisp 1px construction rails. At t = 0.00s, the dramatic asymmetric Bauhaus poster composition is ALREADY locked, bold, and richly balanced—featuring oversized geometric Space Grotesk display typography ('[HEADLINE]', default 'FORM FOLLOWS MOTION'), a thick black architectural underline rule, crisp '[SUBTITLE]' caption, hairline construction grid lines, crosshair registration marks, and vividly colored circle, quarter-arc, square, and right-triangle blocks arranged in an iconic modernist grid. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the geometric modules execute four sharp 90-degree mechanical rotations and orthogonal rail slides with spring-detent locking while strictly honoring a protected typography zone so zero shapes ever collide with the headline on desktop or mobile. On initial load, only the live 60fps Bauhaus poster stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Design studios, motion directors, creative agencies, museum exhibitions, and product founders seeking museum-grade modernist kinetic title openers.
- Goal: Deliver an unmistakably bold, locked 60fps Bauhaus kinetic grid poster right from t = 0.00s with deterministic window.__vfSeek(t) seeking, crisp 90-degree interlocking circle/square/triangle choreography along hairline construction rails, gesture-gated mechanical woodblock/click Web Audio SFX with mute toggle, live custom headline inputs, 3 pigment palettes, timeline scrubber, real offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Museum-grade modernist precision — tactile warm drafting paper, uncompromising primary crimson/cobalt/cadmium pigments, pitch-black geometric grotesque type, hairline engineering rails, and crisp clockwork detents.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D typography and immediately re-render once ready so frame 0 renders with razor-sharp geometric grotesque glyphs.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/bauhaus.ts, src/engine/paperGrain.ts, src/engine/kinematics.ts, src/engine/canvasRenderer.ts, src/engine/layers/draftingRailsLayer.ts, src/engine/layers/geometricBlocksLayer.ts, src/engine/layers/typographyBlockLayer.ts, src/audio/woodblockSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/BauhausStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderBauhausFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x; pre-generate a subtle deterministic cotton-paper grain offscreen tile once in paperGrain.ts so rendering stays locked at 60fps and 100% reproducible for window.__vfSeek(t)) and expose window.__vfSeek, window.__vfDuration = 8.0, and window.__vfPlay on window.
  - Centralize all default variables ([BRAND], [HEADLINE], [SUBTITLE], [FOLIO_CODE]), 3 modernist headline presets ('Form Follows Motion', 'Primary Grid Study', 'Kinetic Architecture'), 3 Bauhaus pigment palettes (Drafting Paper default #F5F2EA, Graphite Blueprint #14161B, Archival Ochre #EFE6D0), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional modernist studio imprint etched in the poster footer rail (default: "Forma Werk"). Short invented design studio name stamped in the hairline margin and used as the exported WebM/PNG filename prefix.
- [HEADLINE] — Primary uppercase Bauhaus geometric display headline (default: "FORM FOLLOWS MOTION"). 2 to 4 bold uppercase words locked cleanly inside the protected asymmetric typography zone.
- [SUBTITLE] — Secondary modernist manifesto caption beneath the rule (default: "GEOMETRIC RHYTHM · MODULAR EDITION"). Concise uppercase secondary caption (never include calendar dates or years).
- [FOLIO_CODE] — Technical drafting grid index code stamped on the corner rail (default: "GRID 04 · 90° DETENT"). Short technical poster specimen code (zero calendar years or real institution names).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bauhaus-kinetic-grid-opener-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bauhaus-kinetic-grid-opener-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bauhaus-kinetic-grid-opener-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
