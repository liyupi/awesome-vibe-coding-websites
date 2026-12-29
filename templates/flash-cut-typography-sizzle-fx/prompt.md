# Flash Cut Typography Sizzle FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a full-viewport 100vw x 100vh beat-synced keynote flash-cut typography sizzle opener for [BRAND] in a crisp frosted-daylight aesthetic with rapid kinetic word slams, hard polarity inversion frames, electric cobalt and vermilion flash cuts, spring punch-in zooms, deterministic micro camera shake, optional Web Audio percussion hits, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Product marketers, founders, creative directors, and short-form video creators producing launch trailers, keynote openers, and high-retention Reels and YouTube intros.
- Goal: Deliver an electric, immediately recognizable kinetic typography stage that slams onto a crisp frosted-daylight hero wordmark right at t=0, loops seamlessly over 10 beats at deterministic 60fps, supports live script and palette editing, and exports clean offline 60fps WebM video, 2x PNG frames, and framework code.
- Tone: Razor-sharp Swiss keynote cinematography: stark daylight porcelain against obsidian black inversions, punchy cobalt and vermilion signal flashes, crisp geometric registration marks, relentless rhythmic discipline.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static builds run from any relative subpath with no source maps.
  - Import @fontsource/syne (700, 800), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready before initial canvas draw.
  - Store default script beats, brand copy, palette presets, and BPM settings derived from [BRAND], [HEADLINE_ONE], [HEADLINE_TWO], [KEY_METRIC], and [FINALE_CTA] in src/content.ts.
  - Build a purely deterministic HTML5 Canvas 2D engine renderScene(ctx, width, height, t, config) in src/engine/renderer.ts with analytical spring punch curves and seeded hash camera micro-shake (zero Math.random()), exposing window.__vfRenderAt = (t: number) => void and window.__vfDuration = 4.8.
  - Implement offline 2x PNG and 60fps WebM export in src/engine/exporter.ts using an offscreen high-DPI canvas and MediaRecorder (video/webm;codecs=vp9 with vp8/webm fallback) with zero chrome or watermarks.
  - Implement optional Web Audio API percussive synthesis (sub-bass kick, sharp noise rim-snap, high-pass riser before finale) in src/engine/audio.ts, muted by default until user gesture.

## Variables
- [BRAND] — Brand or product name (default: "Solis Engine"). Fictional product name revealed in the climax lockup and corner registration stamps.
- [HEADLINE_ONE] — Opening slam phrase (default: "BUILD FASTER"). Bold 2-word opener slammed immediately at t=0.
- [HEADLINE_TWO] — Polarity inversion phrase (default: "ZERO LATENCY"). 2-word phrase revealed on the first obsidian black polarity flash.
- [KEY_METRIC] — Hero numeric punch stamp (default: "60 FPS"). Short bold metric displayed on the electric cobalt flash frame.
- [FINALE_CTA] — Climax badge label (default: "LAUNCHING NOW"). Short 2-word pill stamp beneath the final brand lockup.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/flash-cut-typography-sizzle-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/flash-cut-typography-sizzle-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/flash-cut-typography-sizzle-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
