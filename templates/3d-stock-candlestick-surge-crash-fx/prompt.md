# 3D Stock Candlestick Surge/Crash FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps isometric 3D financial candlestick surge and flash-crash motion FX studio built around a deterministic Canvas 2D volumetric renderer, tabular monospace telemetry HUD, synthesized Web Audio tension foley, local 60fps WebM and 2x PNG alpha export, and copyable Web, HyperFrames, and Remotion code snippets.

- Audience: Motion designers, data storytellers, video essay creators, and fintech product teams who need high-impact 3D market breakout and crash graphics ready to customize and export directly from the browser.
- Goal: Deliver an immediately recognizable, broadcast-grade 3D isometric candlestick animation occupying 90%+ of the viewport with live customization, deterministic scrubbing, transparent alpha video/still export, and clean code handoff.
- Tone: High-precision institutional fintech terminal meets kinetic neon cinema — crisp, volumetric, tactile, zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all static assets resolve cleanly from relative paths with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 700) in src/main.tsx and await document.fonts.ready before initial canvas text measurement so exported frames always render exact self-hosted fonts.
  - Keep all default content and variable-bound configuration centralized in src/content.ts so swapping [BRAND], [TICKER], [MODE], [PEAK_METRIC], and [EVENT_LABEL] updates both the live animation and the generated Web, HyperFrames, and Remotion code tabs simultaneously.
  - Implement the entire 60fps isometric 3D candlestick engine as a pure deterministic function renderAt(t, config, ctx, width, height) in src/engine/renderCandles.ts where t is normalized progress in [0, 1] over a 6.0-second cycle (360 frames at 60fps), enabling identical frame-accurate rendering across live playback, timeline scrubbing, 2x PNG export, and 60fps WebM recording.
  - Implement zero-dependency Web Audio synthesis in src/audio/synthEngine.ts (candle ticks, rising filtered tension swell, and climax impact chord) activated strictly after user interaction and muted cleanly on toggle.
  - Implement real client-side export in src/export/exporter.ts: 2x PNG at 3840x2160 via offscreen canvas toBlob('image/png') and 60fps WebM at 1920x1080 via MediaRecorder on captureStream(60) stepping renderAt(t) across all 360 frames with live progress feedback.

## Variables
- [BRAND] — Studio or index network mark (default: "KRONIX TELEMETRY"). Fictional terminal or motion studio mark displayed as a subtle top-left telemetry header inside the canvas.
- [TICKER] — Fictional index ticker symbol (default: "$KRNX"). Invented ticker symbol (never a real public stock ticker).
- [MODE] — Initial narrative mode (default: "surge"). Either 'surge' (emerald breakout climb) or 'crash' (crimson flash-crash cascade).
- [PEAK_METRIC] — Climax percentage move label (default: "+42.8%"). Headline delta displayed in the telemetry HUD and climax callout badge.
- [EVENT_LABEL] — Climax event callout annotation (default: "PARABOLIC BREAKOUT"). Short uppercase annotation badge pinned to the breakout or crash climax candle.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-stock-candlestick-surge-crash-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-stock-candlestick-surge-crash-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-stock-candlestick-surge-crash-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
