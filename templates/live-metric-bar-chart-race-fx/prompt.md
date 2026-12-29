# Live Metric Bar Chart Race FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps animated Bar Chart Race data storytelling motion studio for [BRAND]. Six customizable contenders smoothly overtake each other across twelve abstract benchmark stages (Stage 01 to Stage 12 / Phase I to Phase IV, strictly zero calendar years) with deterministic spring row-swapping physics, dynamically rescaling stark-grid metric ticks, rolling tabular counters, an active #1 leader glow beam with overtake pulse flares, optional Web Audio tick and overtake chimes, Dark/Light stage surface and Solid/Transparent backdrop toggles, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Data storytellers, SaaS marketers, keynote designers, video creators, and frontend developers needing deterministic 60fps bar chart race animations and broadcast-ready exports.
- Goal: Open immediately into a mesmerizing, deterministic 60fps precision-dark bar chart race occupying 85%+ of the viewport, featuring unmistakable spring row overtaking, rolling tabular telemetry, and one-click WebM, 2x PNG, and code exports.
- Tone: Precision dark SaaS telemetry, stark editorial grid, kinetic, crisp, and data-driven.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false for clean relative static deployment with no source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and await document.fonts.ready before painting Canvas 2D labels and rolling counters.
  - Centralize all default editable copy, variable bindings ([BRAND], [RACE_TITLE], [RACE_SUBTITLE], [METRIC_UNIT], [STAGE_PREFIX]), 6-contender 12-stage dramatic overtaking trajectories (engineered with 4 distinct #1 lead changes and mid-pack battles), palette presets, and parameterized code-export templates inside src/content.ts.
  - Implement the deterministic 60fps Canvas 2D renderer in src/engine/barRaceRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state): evaluate smooth monotonic cubic spline values across stages 1..12, compute 100% deterministic spring-damped rank Y positions via causal fixed-step lookback filtering over [elapsedSec - 0.6s, elapsedSec] (so scrubbing backward or forward yields identical silky row-swapping trajectories with zero teleportation), compute smooth dynamic X-axis scale with sliding 'nice' power-of-10 gridlines, and render leader glow beams and overtake spark flares with zero Math.random() per frame.
  - Implement client-side 60fps WebM video recording (deterministic 60fps canvas capture via captureStream(60) + MediaRecorder with vp9/vp8 codec fallback) and 2x PNG snapshot download (preserving genuine alpha transparency when transparent backdrop mode is active) in src/engine/exporter.ts.
  - Implement a procedural Web Audio data-tick synthesizer in src/engine/raceAudio.ts triggering crisp subtle mechanical ticks on stage transitions and a clean harmonic dual-tone overtake chime whenever the #1 leader changes — strictly initialized inside the user's explicit audio toggle click handler and silenced during manual scrub drags.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic scrubbing and automated frame checks.

## Variables
- [BRAND] — Telemetry studio or index label (default: "Aether Telemetry"). Fictional analytics house shown in the subtle top-right broadcast index callout and code header
- [RACE_TITLE] — Main bar chart race headline (default: "Inference Engine Throughput Race"). Concise broadcast title displayed cleanly at the top-left of the chart stage
- [RACE_SUBTITLE] — Secondary benchmark subtitle (default: "LIVE BENCHMARK PROGRESSION · PHASE I TO PHASE IV"). Short uppercase descriptor under the headline (strictly no calendar dates or years)
- [METRIC_UNIT] — Metric suffix or unit readout (default: "K TOK/S"). Short unit suffix placed beside rolling tabular counters and axis header
- [STAGE_PREFIX] — Progress stage counter prefix (default: "STAGE"). Generic non-date counter word paired with 01–12 watermark (e.g. STAGE, ROUND, EPOCH — never years)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/live-metric-bar-chart-race-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/live-metric-bar-chart-race-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/live-metric-bar-chart-race-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
