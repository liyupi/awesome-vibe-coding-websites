# Warm 35mm Film Burn Wipe Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed rich espresso-black (#0D0A08) 60fps deterministic 35mm cinema title wipe motion block featuring authentic perforated sprocket strip framing, animated organic analog film grain, and a radiant procedural Canvas 2D amber-crimson light-leak and chemical film burn sweeping smoothly between two lush editorial title plates ('[PLATE_A_TITLE]' and '[PLATE_B_TITLE]'). At t = 0.00s, Plate A ('ACT I · GOLDEN HOUR') is ALREADY sharply centered, warmly lit, and rich with cinema atmosphere—bold Playfair Display serif typography over warm sepia celluloid emulsion, delicate vignette lighting, crisp 35mm left/right sprocket holes, vintage frame-edge markings, and a glowing ember of warm amber-crimson halation already licking softly along the right film gate edge. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), a radiant additive-blended analog film burn swells diagonally across the frame with organic noise plumes and an incandescent halogen core flash, wiping cleanly into high-contrast nocturnal Plate B ('ACT II · MIDNIGHT REEL') and counter-burning back into Plate A. On initial load, only the live 60fps 35mm cinema stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Filmmakers, creative directors, editorial video producers, fashion/hospitality brands, and launch marketers crafting tactile analog 35mm chapter transitions and cinema reels.
- Goal: Deliver an unmistakably tactile, warm 60fps 35mm film burn wipe right from t = 0.00s with deterministic window.__vfSeek(t) seeking, authentic perforated sprocket framing, animated organic film grain, radiant procedural amber-crimson light-leak flares between Plate A and Plate B, gesture-gated soft film-projector Web Audio SFX with mute toggle, live custom plate text inputs, 3 analog stock presets, timeline scrubber, real offline 60fps WebM and 2x PNG export, and live synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Warm, nostalgic, tactile 35mm analog cinema — deep espresso shadow, toasted amber light leaks, vermilion chemical halation, fine organic celluloid grain, and high-craft editorial serif restraint.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/playfair-display/600.css, 700.css, 600-italic.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css) and define display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D serif plates and immediately re-render once ready so frame 0 renders with sharp editorial serif glyphs.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/filmBurn.ts, src/engine/grainTile.ts, src/engine/canvasRenderer.ts, src/engine/layers/sprocketGateLayer.ts, src/engine/layers/titlePlatesLayer.ts, src/engine/layers/filmBurnLeakLayer.ts, src/engine/layers/organicGrainLayer.ts, src/audio/projectorSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/FilmBurnStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderFilmBurnFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 8.0) (480 frames = 8.0s seamless loop at 60fps, speed-scalable 0.5x–2.0x; pre-generate deterministic seeded film-grain tiles in grainTile.ts indexed by quantized 24fps film frame Math.floor(t * 24) so grain dances authentically like real celluloid while remaining 100% deterministic for window.__vfSeek(t)) and expose window.__vfSeek, window.__vfDuration = 8.0, and window.__vfPlay on window.
  - Centralize all default variables ([BRAND], [PLATE_A_TITLE], [PLATE_B_TITLE], [SUB_CAPTION]), 3 curated cinema chapter presets ('Golden Hour / Midnight Reel', 'Prologue / Epilogue', 'Chapter I / Chapter II'), 3 analog film-stock tone palettes (Amber Tungsten default, Crimson Halation, Sepia Daylight), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional film studio or editorial imprint stamped subtly in the 35mm gate (default: "Celluloid Press"). Short invented cinema studio name etched subtly in the 35mm edge header and used as the exported WebM/PNG filename prefix.
- [PLATE_A_TITLE] — Primary editorial serif title for Plate A (default: "ACT I · GOLDEN HOUR"). Opening cinema chapter headline rendered in luminous warm ivory Playfair Display serif.
- [PLATE_B_TITLE] — Contrasting editorial serif title for Plate B revealed after the burn wipe (default: "ACT II · MIDNIGHT REEL"). Nocturnal chapter headline revealed cleanly as the amber-crimson light leak clears.
- [SUB_CAPTION] — Technical 35mm cinema edge-code subtitle beneath the plate headline (default: "ANAMORPHIC 35MM · REEL 01"). Short uppercase cinema stock telemetry (never include a real film brand or calendar year).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/warm-35mm-film-burn-wipe-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/warm-35mm-film-burn-wipe-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/warm-35mm-film-burn-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
