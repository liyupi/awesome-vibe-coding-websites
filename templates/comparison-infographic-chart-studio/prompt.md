# Comparison Infographic Chart Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Publication-grade comparison infographic and social chart card studio for [BRAND], a fictional visual data card workstation for creators and founders. Opens immediately above the fold at 1440x900 into a sharp split-screen studio: (1) Sticky 56px Top Action Bar with geometric bar-chart emblem + [BRAND] wordmark, 4 Layout Switcher pills (Benchmark Bars / Before-After Split / Feature Matrix / Metric Grid), Aspect Ratio toggle (16:9 X & Slide / 4:5 LinkedIn / 1:1 Square), 'Export 2x PNG' button (genuinely renders the live infographic card at 2x resolution via pure non-tainting offscreen HTML5 Canvas 2D), 'Export SVG' button (downloads a clean standalone vector .svg), and 'Saved Charts (N)' drawer button persisted in localStorage; (2) Left Live Data & Style Editor Rail (400px desktop, Edit/Preview tabs on 390px mobile) offering 4 Editorial Card Palettes (Swiss Paper / Obsidian Dev / Ledger Parchment / Botanical Slate), editable Kicker ([DEFAULT_KICKER]), Card Headline ([DEFAULT_TITLE]), Subtitle, Source Footnote, Highlight Winner toggle, Unit Suffix (`ms`, `%`, `x`, `$`), and live Add/Edit/Reorder/Delete data rows pre-populated with realistic fictional benchmark numbers (never empty); (3) Right Live Publication Artboard Stage rendering the exact proportioned 16:9, 4:5, or 1:1 infographic card with crisp editorial typography, tabular numeral callouts, delta pills, and publication framing updating instantaneously on every keystroke; (4) Slide-Over Saved Charts Drawer pre-seeded with 3 distinct starter infographics (API Latency Benchmark, Before/After Conversion Lift, Plan Feature Matrix) persisted in localStorage.

- Audience: Indie hackers, SaaS marketers, technical bloggers, research analysts, and newsletter authors publishing sharp data visuals on social media and pitch decks.
- Goal: Deliver a fast, zero-bloat infographic generator whose output looks like it came from a world-class data journalism desk and exports cleanly as crisp 2x PNG or vector SVG completely offline.
- Tone: Crisp, analytical, publication-ready, high-signal — Economist/Swiss data desk meets instant creator utility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement src/lib/renderInfographicSvg.ts generating a clean self-contained SVG string for all 4 layouts & 3 aspect ratios, shared by both 'Export SVG' and 'Export 2x PNG' (drawn via offscreen Canvas at 2x DPI with bundled fonts, zero taint).
  - Centralize starter benchmark datasets, 4 editorial palettes, and layout configs in src/content.ts; persist saved infographics in localStorage.

## Variables
- [BRAND] — Infographic studio name (default: "Chartpress"). Fictional infographic and benchmark chart studio name
- [DEFAULT_KICKER] — Default chart kicker (default: "LATENCY BENCHMARK · P99 COLD START"). Short uppercase data category label
- [DEFAULT_TITLE] — Default infographic headline (default: "Edge Worker Runtime Cuts Cold Starts by 71%"). Punchy data-journalism headline
- [DEFAULT_SOURCE] — Default footnote source (default: "Source: Internal load test across 10,000 concurrent requests · Lower is faster"). Realistic data methodology footnote without calendar years
- [STUDIO_EMAIL] — Support contact email (default: "hello@chartpress.example"). Fictional studio email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/comparison-infographic-chart-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/comparison-infographic-chart-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/comparison-infographic-chart-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
