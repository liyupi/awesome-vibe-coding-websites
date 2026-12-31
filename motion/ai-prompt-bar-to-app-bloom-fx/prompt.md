# AI Prompt Bar-to-App Bloom FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic AI product trailer motion studio for [BRAND] ('[PROMPT_TEXT]', workspace '[APP_TITLE]', primary KPI '[METRIC_LABEL]: [METRIC_VALUE]', aurora primary tint [AURORA_HEX]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A luminous frosted glass prompt bar is already centered, sharp, and actively typing at t=0.4s before firing a crisp concentric optical pulse that blooms smoothly into layered floating 3D-perspective dark-SaaS dashboard cards with live curves, gauges, and specular glass rims. Includes live editable prompt brief/title/metrics, 4 aurora palette presets, 16:9 / 1:1 / 9:16 switcher, Obsidian Dark / Transparent Alpha / Frosted Pearl backdrop toggle, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: AI product founders, developer-tool teams, SaaS marketers, and motion designers creating flagship launch videos, changelog teasers, and hero product reels.
- Goal: Deliver a deterministic 60fps high-DPI HTML5 Canvas 2D glass-aurora product launch studio where BOTH t=0.4s-0.85s (centered active luminous prompt bar over crisp blueprint horizon) and the bloomed 3D dashboard phase (t=2.3s-5.8s) look museum-grade, centered with balanced top/bottom padding, strictly clipped inside every card, responsive across 1440px desktop and 390px mobile with zero cropped badges or overlapping pills, genuine alpha WebM/2x PNG export, and zero external requests.
- Tone: Precision dark SaaS optical glass: obsidian void depth, silky aurora cyan-violet dispersion, crisp 1px hairline Fresnel edges, and effortless weighted spring choreography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/inter, @fontsource-variable/plus-jakarta-sans, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize default variables ([BRAND], [PROMPT_TEXT], [APP_TITLE], [METRIC_LABEL], [METRIC_VALUE], [AURORA_HEX]), 4 aurora optical presets (Aurora Cyan #38BDF8/#818CF8, Ultraviolet Bloom #A78BFA/#38BDF8, Emerald Prism #34D399/#22D3EE, Solar Amber #F59E0B/#FB7185), aspect ratios ('16:9', '1:1', '9:16'), and backdrop modes ('obsidian', 'transparent', 'pearl') in src/content.ts.
  - Build the deterministic high-DPI HTML5 Canvas 2D optical glass bloom engine in src/engine/renderPromptBloomFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependency, and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Render true layered depth using explicit 2.5D/3D affine-projected card transforms (subtle perspective skew/scale/Z-lift with back-to-front painter's order) AND wrap EVERY card and prompt bar draw call in a strict rounded-rectangle `ctx.save(); roundedRectPath(...); ctx.clip(); ... ctx.restore()` guard so chart curves, progress bars, specular sweeps, and pills never bleed past card borders.
  - Compose four ultra-crisp, non-overlapping glass dashboard panels during the bloom phase: (1) Central primary analytics canvas card showing `[APP_TITLE]`, 3 top KPI micro-tiles (`[METRIC_LABEL]`/`[METRIC_VALUE]`, `UPTIME 99.98%`, `THROUGHPUT 4.8x`), and a glowing multi-stop cubic spline area chart with animated live readout dot (`W1`..`W6`, strictly NO calendar years); (2) Left tilted telemetry queue glass card with 3 crisp pipeline items (`Ingest Stream`, `Vector Index`, `Edge Sync`) and animated emerald/cyan progress bars; (3) Right tilted efficiency ring glass card with a luminous 270-degree radial gauge (`94%`), subtle mini histogram bars, and `+38.4%` emerald delta pill; and (4) Foreground elevated prompt-docked command bar cleanly positioned above the bloomed workspace with zero overlap. In 9:16 vertical mode or compact 390px screens, reflow cleanly into an optically balanced stacked 3-tier vertical layout with full legibility.
  - Synthesize an ultra-subtle harmonic aurora swell + crystalline tactile click on the Generate pulse trigger in src/engine/sound.ts via Web Audio API unlocked strictly after user gesture and muted by default.
  - Build live parameter-synced code generators for Web (HTML5 Canvas), HyperFrames (deterministic 7.0s launch trailer), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional AI product or studio name (default: "Vela Studio"). Invented AI workspace brand displayed in the prompt bar emblem pill and dashboard header.
- [PROMPT_TEXT] — Customizable prompt brief typed live (default: "Build a live telemetry workspace with latency curves and sprint velocity"). Concise 8-13 word product prompt typed inside the luminous glass command bar.
- [APP_TITLE] — Generated dashboard workspace title (default: "Vela Telemetry OS"). Concise 2-4 word application title displayed at the top of the bloomed center glass card.
- [METRIC_LABEL] — Primary hero KPI label (default: "P99 LATENCY"). Short uppercase metric heading featured on the lead glass KPI tile.
- [METRIC_VALUE] — Primary hero KPI value (default: "14.2 ms"). Crisp tabular numeric hero value paired with the lead KPI tile.
- [AURORA_HEX] — Primary aurora specular hex (default: "#38BDF8"). Core optical pulse ring, spline glow, and glass rim dispersion color.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-prompt-bar-to-app-bloom-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/ai-prompt-bar-to-app-bloom-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-prompt-bar-to-app-bloom-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
