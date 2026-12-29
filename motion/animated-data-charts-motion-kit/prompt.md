# Animated Data Charts Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, publication-grade **12-Block Deterministic Animated Data Visualization Studio** for '[STUDIO_NAME]' titled '[CHART_HEADLINE]' (hero callout '[HERO_STAT]'). Features a 3-pane motion workstation with **12 deterministic 60fps animated chart blocks** rendered cleanly on high-DPI HTML5 Canvas: (1) **Animated Bar Race** (smooth rank swapping & value counters); (2) **Multi-Series Line Draw-In** with animated tip badges; (3) **Stacked Area Growth Curve**; (4) **Radial Concentric Progress Rings**; (5) **Editorial Donut Breakdown** with leader callouts; (6) **Big Hero KPI Milestone Counter** (`[HERO_STAT]` with odometer roll + sparkline); (7) **Before / After Waterfall Delta Chart**; (8) **Scatter Bubble Correlation Reveal**; (9) **Animated Slope Comparison Graph**; (10) **100-Dot Waffle Percentage Grid**; (11) **Horizontal Diverging Benchmark Bars**; (12) **Timeline Milestone Node Sequence**. Includes live inline Data Editor (edit labels & numeric values and watch the animated chart update instantaneously), Theme Switcher (`Editorial Warm Paper` / `Obsidian Broadcast` / `Transparent Alpha`), `16:9 / 9:16` toggle, scrubbable 0–4s playhead, **Export 60fps WebM & 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy tabs.

- Audience: Data journalists, YouTube science/finance explainers, founders making pitch videos, and Remotion/HyperFrames creators.
- Goal: Turn raw numbers into broadcast-quality animated data graphics in seconds with deterministic video and code export.
- Tone: Financial Times & Economist editorial clarity meets precision motion engineering.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/motion/ (chartBlocks.ts 12 pure deterministic `renderChartAt(ctx, w, h, t, data, theme)` renderers, defaultDatasets.ts editable sample data, codeExport.ts GSAP/Remotion generators), src/export/ (capture.ts WebM & 2x PNG), and src/components/ (ChartSidebar.tsx, CanvasStage.tsx, DataInspector.tsx).
  - Initialize playhead at `t = 0.78` so all bars, curves, and annotations are crisply revealed on initial capture.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [STUDIO_NAME] — Studio brand name (default: "ChartReel"). Header studio name
- [CHART_HEADLINE] — Default chart headline (default: "Quarterly Developer Adoption"). Main title rendered inside chart canvas
- [HERO_STAT] — Featured KPI stat (default: "3.4M+"). Hero milestone number
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/animated-data-charts-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Editorial Cream `#F6F1E7` — Warm publication paper stage theme
- Broadcast Ink `#0B1018` — Dark workstation frame and dark stage mode
- Charcoal Type `#18181B` — Crisp chart titles and axis ticks on light paper
- Signal Teal `#0D9488` — Primary data series fill
- Editorial Coral `#E1523D` — Highlight benchmark comparison series
- Ochre Gold `#D97706` — Tertiary series accent

### Typography
- Display: Instrument Serif (OFL), weights 400
- Body: Inter (OFL), weights 400/500/600
- Mono: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Balanced 3-pane motion studio with 24px chart margin safe zones.
- Radius: 14px monitor frame, 8px inspector fields and data rows.
- Motion: Pure deterministic eased growth curves, staggered bar launches, and smooth interpolated numeric counters
- Imagery: Pure crisp Canvas data graphics, tabular numerals, and editorial hairlines; zero external images.

## Pages & Sections
### Animated Data Charts Motion Kit (`index.html`)
1. **12-Chart Block Selector** — Left preset gallery covering all 12 animated data-storytelling chart types.
   Layout: 260px left sidebar
2. **Live Canvas Monitor & Timeline** — Centered 16:9/9:16/Alpha preview monitor with frame-accurate scrubber and play/loop toggle.
   Layout: Fluid center monitor
3. **Editable Data Table, Export & Code Tabs** — Inline editable labels/values, theme switcher, WebM/PNG export, and GSAP/Remotion code copy.
   Layout: 310px right inspector

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus pure procedural Canvas/WebGL/SVG motion rendering.

## Don'ts
- Never include external CDN URLs (jsdelivr, unpkg, cdnjs, fonts.googleapis) even inside copyable code strings.
- Never use real trademarked company/product names or calendar years.
- Never use unseeded Math.random() inside frame rendering; all motion blocks must be pure deterministic functions of time t.
- Never write overlapping axis text or unformatted floating decimals; format every tick cleanly with tabular numerals.

---
— Prompt by VibeFather · https://vibefather.ai/t/animated-data-charts-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
