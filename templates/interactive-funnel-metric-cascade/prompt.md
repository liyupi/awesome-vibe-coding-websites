# Interactive Funnel Metric Cascade

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed deep obsidian (#070B12) 60fps deterministic SaaS conversion funnel motion block for fictional growth platform [BRAND] ('Kestrel Metrics'). At t = 0.00s, the complete 4-stage glowing geometric funnel inside a subtle bento-framed technical chamber is ALREADY populated, illuminated, and razor-sharp—showing Traffic 120K, Signups 18.4K, Activated 9.2K, and Paid Pro 2.8K with mathematically exact stage-to-stage conversion badges (15.3%, 50.0%, 30.4%), overall 2.3% yield readout, and luminous micro-particles actively streaming downward through each tapered geometric throat. Across a seamless 7.2-second deterministic loop exposed via window.__vfSeek(t), an energy pulse cascades gracefully from Traffic down through Paid Pro, gently intensifying particle velocity and pulsing each conversion-rate pill badge in sequence while keeping all four tiers vivid and legible on every single frame. On initial load, only the centered 60fps funnel stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: SaaS founders, growth marketers, revenue leaders, and pitch-deck designers creating crisp animated conversion funnel visuals for presentations and launch videos.
- Goal: Deliver an immediately legible, mathematically consistent 60fps 4-stage conversion funnel motion right from t = 0.00s with deterministic window.__vfSeek(t) seeking, streaming micro-particles, pulsing conversion-rate badges (15.3%, 50.0%, 30.4%), live metric editing with automatic percentage recalculation, 3 growth presets, gesture-gated ascending synth pluck Web Audio toggle, offline 60fps WebM and 2x PNG export, and synchronized React/Motion, GSAP, and Plain HTML code tabs with zero external network requests.
- Tone: Precision technical bento clarity — deep obsidian glass, crisp cyan-to-emerald luminous geometry, disciplined monospace numbers, and executive pitch-deck authority.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, target: 'es2020', outDir: 'dist' } so dist/ deploys cleanly as static files with relative paths.
  - Import self-hosted Fontsource faces in src/main.tsx (@fontsource/space-grotesk/600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css, 700.css) and configure display, sans, and mono font tokens in src/index.css via @theme. Explicitly await document.fonts.ready before painting Canvas 2D metrics and re-render immediately once ready so frame 0 renders crisp glyphs.
  - Organize the project into clean modular TypeScript/TSX files: src/main.tsx, src/App.tsx, src/content.ts, src/types/funnel.ts, src/engine/funnelMath.ts, src/engine/canvasRenderer.ts, src/engine/layers/obsidianGridLayer.ts, src/engine/layers/funnelGeometryLayer.ts, src/engine/layers/particleStreamLayer.ts, src/engine/layers/metricBadgesLayer.ts, src/audio/synthPluckSfx.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/FunnelStage.tsx, src/components/FloatingActionCapsule.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic time engine renderFunnelFrame(ctx, width, height, elapsedSec, config) driven solely by elapsed seconds t in [0, 7.2) (432 frames = 7.2s seamless loop at 60fps, speed-scalable 0.5x–2.0x) where every streaming particle position uses closed-form periodic phase wraps (zero stateful Euler drift) and funnelMath.ts parses numeric shorthand (e.g. 120K, 18.4K, 9.2K, 2.8K) to compute exact stage-to-stage percentages (15.3%, 50.0%, 30.4%) and overall conversion (2.3%) automatically. Expose window.__vfSeek = (t: number) => void, window.__vfDuration = 7.2, and window.__vfPlay = () => void on window.
  - Centralize all default variables ([BRAND], [FUNNEL_TITLE], [STAGE_LABELS], [STAGE_VALUES]), 3 growth presets ('PLG SaaS' 120K/18.4K/9.2K/2.8K, 'Enterprise Demo' 48K/6.0K/2.7K/810, 'Developer API' 240K/43.2K/21.6K/5.4K), 3 technical dark palettes (Cyan Emerald default, Cobalt Violet, Amber Cyan), aspect dimensions (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080), and export filename helpers in src/content.ts.

## Variables
- [BRAND] — Fictional SaaS product name shown in the funnel header chip (default: "Kestrel Metrics"). Short invented SaaS brand name displayed cleanly in the technical bento header and used as the WebM/PNG filename prefix.
- [FUNNEL_TITLE] — Concise uppercase pitch-deck funnel heading (default: "GROWTH CONVERSION FUNNEL"). 2 to 4 crisp uppercase words naming the conversion cascade (no calendar dates or years).
- [STAGE_LABELS] — Comma-separated labels for the 4 funnel tiers from top to bottom (default: "Traffic, Signups, Activated, Paid Pro"). Exactly 4 concise SaaS funnel stage labels rendered inside the glowing geometric funnel tiers.
- [STAGE_VALUES] — Comma-separated numeric volume metrics for the 4 funnel tiers (default: "120K, 18.4K, 9.2K, 2.8K"). Exactly 4 descending figures (supports K/M shorthand); stage-to-stage conversion badges auto-compute exact percentages (15.3%, 50.0%, 30.4%).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-funnel-metric-cascade in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-funnel-metric-cascade?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-funnel-metric-cascade · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
