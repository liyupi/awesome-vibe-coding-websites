# Vaporwave Horizon Title Opener

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed dusk indigo (#110826) 60fps deterministic vaporwave and retrowave synth title opener for fictional audio label [BRAND] ('Vesper Wave'). Right from t = 0.00s, the iconic full-bleed Canvas 2D horizon scene is ALREADY ablaze and razor-sharp—never dim or empty—featuring a twinkling dusk-indigo starfield, glowing distant wireframe mountain peaks, a massive radiant striped tangerine-to-magenta retro sun (#FF9E2C -> #FF4D79 -> #D91E85) anchored on the horizon, an infinite luminous perspective neon grid scrolling smoothly toward the viewer, and bold iridescent beveled chrome display lettering ('[TITLE_MAIN]', default 'MIDNIGHT SIGNAL') with animated four-point specular star glints and crisp '[SUBTITLE_TAG]' tagline. Across a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), the perspective grid travels forward with integer-periodic smoothness, horizon sun slices drift downward in rhythmic harmony, metallic reflection gradients sweep across the chrome letter bevels, and bright star glints twinkle sharply on key letter vertices. On initial load, only the full-bleed 60fps vaporwave horizon stage occupying >= 86% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Synthwave musicians, game trailer directors, stream producers, indie creators, and retro-futuristic brand designers producing instant vaporwave title sequences.
- Goal: Deliver an unmistakably iconic, razor-sharp 60fps vaporwave horizon title opener right from t = 0.00s with deterministic window.__vfSeek(t) seeking, smooth scrolling perspective neon grid, radiant striped tangerine-to-magenta sun, iridescent chrome display lettering ('MIDNIGHT SIGNAL') with animated specular star glints, gesture-gated warm retrowave synth pad Web Audio toggle, live custom title inputs, 3 vaporwave palettes, offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Iconic analog retrowave cinema — deep dusk indigo twilight, electric magenta and cyan laser perspective geometry, molten tangerine sunset warmth, and mirror-bright iridescent chrome lettering.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/orbitron (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/orbitron/700.css, 800.css, 900.css; @fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D chrome lettering and immediately re-render once ready so frame 0 renders crisp beveled typography.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/vaporwave.ts, src/engine/canvasRenderer.ts, src/engine/layers/twilightSkyLayer.ts, src/engine/layers/stripedSunLayer.ts, src/engine/layers/perspectiveGridLayer.ts, src/engine/layers/chromeTitleLayer.ts, src/audio/synthPadSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/VaporwaveStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderVaporwaveFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.2) (432 frames = 7.2s seamless loop at 60fps, speed-scalable 0.5x–2.0x) using integer-periodic perspective Z-depth scrolling (12 grid cells per 7.2s cycle), periodic striped sunset slices, deterministic chrome specular sweep, and 4-point diamond star glints. Expose window.__vfSeek = (t: number) => void, window.__vfDuration = 7.2, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [TITLE_MAIN], [SUBTITLE_TAG], [SIGNAL_CODE]), 3 retrowave title presets ('MIDNIGHT SIGNAL', 'NEON HORIZON', 'SYNTH ODYSSEY'), 3 vaporwave palettes (Sunset Magenta default #FF9E2C/#FF2AA4/#22E4FF, Miami Cyan #22E4FF/#A855F7/#F472B6, Solar Dusk #FBBF24/#F43F5E/#818CF8), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional synth label or studio imprint displayed subtly above the chrome title (default: "Vesper Wave"). Short invented audio or studio imprint shown in the crisp micro-header and used as the exported WebM/PNG filename prefix.
- [TITLE_MAIN] — Hero iridescent chrome display title centered across the vaporwave horizon (default: "MIDNIGHT SIGNAL"). 2 to 3 bold uppercase words rendered in gleaming beveled chrome Orbitron with specular star glints.
- [SUBTITLE_TAG] — Electric cyan tracked subtitle glowing cleanly beneath the chrome title (default: "SYNTHWAVE EDITION · HI-FI STEREO"). Concise tracked retro subtitle without any calendar years or real franchise names.
- [SIGNAL_CODE] — Subtle retro broadcast channel readout positioned along the lower horizon rail (default: "CH-04 · ANALOG LOCK"). Short fictional broadcast callsign (never include calendar years like 1984 or 2026).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vaporwave-horizon-title-opener in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vaporwave-horizon-title-opener?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vaporwave-horizon-title-opener · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
