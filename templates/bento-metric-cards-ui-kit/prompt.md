# Bento Metric Cards UI Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a crisp, immediately interactive **12-Card Bento Metric & Telemetry UI Component Library** titled '[KIT_TITLE]' for '[WORKSPACE_NAME]' (headline revenue card showing '[PRIMARY_METRIC]'). Features a clean studio header (Light/Dark mode toggle, Timeframe switcher `7D / 30D / 90D / 1Y` that animates ALL 12 cards simultaneously, Accent Color swatch picker Emerald/Cobalt/Amber/Coral, and `Shuffle Live Data` button) above an asymmetric 12-column Bento grid of **12 distinct interactive metric cards**: (1) Scrubbable Area Sparkline Revenue Card (`[PRIMARY_METRIC]` with hover vertical crosshair); (2) 90-Day Service Uptime Bar Strip (interactive day tooltips); (3) Semi-Circular Radial Quota Gauge; (4) Stacked Channel Attribution Bar with hover breakdown; (5) P50/P95/P99 API Latency Distribution Histogram; (6) 7×12 Activity Contribution Heatmap; (7) Live Active Regions Mini Dot-Matrix Map; (8) Multi-Currency Wallet Balance Switcher; (9) Goal Milestone Progress Track with interactive target slider; (10) Cohort Retention Mini Matrix; (11) Build Pipeline Pass-Rate Donut Ring; (12) Real-Time Event Velocity Ticker. Clicking `Copy Code` on any card opens a clean slide-over inspector showing production React + Tailwind TSX and AI prompt copy.

- Audience: Frontend developers, indie hackers, and product designers building SaaS dashboards and analytics interfaces.
- Goal: Provide 12 high-craft, zero-dependency interactive Bento metric cards with instant hover feedback and clean copyable React/Tailwind source.
- Tone: Swiss precision data typography: tabular numerals, crisp hairline borders, quiet ceramic light and deep slate dark themes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Organize 18+ modular files across src/data/ (metricsData.ts deterministic datasets for 7D/30D/90D/1Y, cardSnippets.ts clean TSX source strings), src/components/cards/ (12 dedicated card components with real SVG hover states), and src/components/ (StudioBar.tsx, CodeDrawer.tsx).
  - Ensure tabular-nums across every numeric figure and crisp contrast in both light and dark modes.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [KIT_TITLE] — Component kit title (default: "Bento Metric Cards"). Gallery heading
- [PRIMARY_METRIC] — Hero revenue figure (default: "$94,280"). Displayed on the lead MRR sparkline card
- [WORKSPACE_NAME] — Sample workspace name (default: "Meridian Analytics"). Invented SaaS company name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-metric-cards-ui-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Ceramic Ground `#F7F8FA` — Light mode studio canvas
- Obsidian Canvas `#090D14` — Dark mode canvas
- Graphite Ink `#111827` — Primary metric numerals and titles
- Signal Emerald `#10B981` — Positive delta badges and primary sparkline
- Cobalt Metric `#3B82F6` — Secondary chart series accent

### Typography
- Display: Inter (OFL), weights 600/700
- Body: Inter (OFL), weights 400/500
- Mono: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: 16px Bento grid gutters, 24px card internal padding, 1360px max container width.
- Radius: 16px Bento cards, 8px inner badges, 999px timeframe pills.
- Motion: Smooth 280ms SVG path morph and bar height spring when switching 7D/30D/90D/1Y timeframes
- Motion: Instant crosshair tracking tooltip on sparklines and heatmaps
- Imagery: Pure crisp SVG micro-visualizations, tabular typography, and subtle grid lines; zero external images.

## Pages & Sections
### Bento Metric Cards UI Kit (`index.html`)
1. **Global Telemetry Control Bar** — Timeframe switcher (7D/30D/90D/1Y), Light/Dark toggle, accent palette switcher, and Shuffle Live Data trigger.
   Layout: Compact top studio toolbar
2. **12-Card Interactive Bento Grid** — Asymmetric multi-span grid showcasing 12 interactive KPI & analytics components with hover tooltips and per-card Copy TSX trigger.
   Layout: 12-column responsive Bento grid
3. **Slide-Over TSX & Prompt Inspector** — Clean drawer showing the isolated selected card plus 1-click Copy React/Tailwind TSX and Copy AI Prompt.
   Layout: Right slide-over sheet

## Assets
- font: Self-hosted @fontsource OFL typefaces bundled locally via Vite.
- icon: Crisp lucide-react ISC vector icons plus custom inline procedural SVG filters and diagrams.

## Don'ts
- Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Never use real company, OS, or commercial hardware brand names or calendar years.
- Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- No cluttered chart legends or overlapping axis labels; every card must read cleanly in 1 second.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-metric-cards-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
