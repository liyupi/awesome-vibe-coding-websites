# Benchmark Chart Card PNG Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG editorial benchmark chart card studio ([BRAND], default headline '[SAMPLE_TITLE]', subtitle '[SAMPLE_SUBTITLE]'). Renders ranked horizontal bars, grouped dual-metric comparisons, and Pareto frontier scatter plots identically across live SVG preview, `.svg` download, and 2x HTML5 Canvas `.png` export.

- Audience: Technical writers, AI/systems researchers, DevRel teams, and founders publishing benchmark graphics in decks, blog posts, and social threads.
- Goal: Craft unmistakable print-magazine-grade 2x retina benchmark charts in 25 seconds completely offline.
- Tone: Heritage data-journalism meets Swiss graphic precision — salmon newsprint and uncoated ivory themes, bold highlight-bar hierarchy, razor-sharp axis ticks, and zero chartjunk.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/source-serif-4 (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/source-serif-4 (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic pure-SVG chart generator (`src/lib/benchmarkChartSvg.ts`) supporting Ranked Horizontal Bars, Grouped Dual-Metric Bars, and Cost-vs-Quality Pareto Frontier Scatter (computing the real convex/staircase Pareto frontier line dynamically!) so live proofing, `.svg` export, and 2x HTML5 Canvas `.png` export match 100% cleanly.
  - Include 6 authentic invented synthetic engineering benchmark datasets (using strictly invented system names like `Orion-Fast`, `Helix-7B`, `Quasar-Edge` — NEVER real AI model/company names!) and localStorage Saved Charts.

## Variables
- [BRAND] — Editorial chart studio name (default: "ChartPress"). Invented data-viz visual-asset studio brand
- [BRAND_SLUG] — Lowercase filename prefix (default: "chartpress"). Used in exported .png and .svg filenames
- [SAMPLE_TITLE] — Default chart headline (default: "Query Engine p99 Latency Benchmark"). Editable main headline on the chart card
- [SAMPLE_SUBTITLE] — Default chart subtitle (default: "10M-row analytical join · Milliseconds (Lower is better)"). Editable deck subtitle without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/benchmark-chart-card-png-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/benchmark-chart-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/benchmark-chart-card-png-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
