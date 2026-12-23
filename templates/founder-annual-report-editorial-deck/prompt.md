# Founder Annual Report Editorial Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade **12-Slide Editorial Annual Report & Investor Keynote Deck** for '[COMPANY_NAME]' titled '[REPORT_TITLE]' highlighting '[ARR_FIGURE]' ARR ('[GROWTH_RATE]'). Warm archival editorial palette (`#F7F4EE` fine cotton paper, `#121514` deep forest charcoal ink, `#0B6B4F` institutional emerald accent, `#C88A2E` burnished brass secondary highlight) with zero calendar years! Features crisp 16:9 presentation framing, smooth slide choreography, interactive data visualizations on key slides, keyboard (`←/→/Space/G/N`) navigation, 12-slide Thumbnail Overview Drawer, Presenter Notes & Speaking Timer panel, Theme Switch (`Cotton Paper` / `Boardroom Dark`), and clean 16:9 landscape `@media print` CSS so pressing Print yields a board-ready PDF deck: (01) Cover Monograph (`[COMPANY_NAME]` · `[REPORT_TITLE]`); (02) Executive Letter & 3 Defining Milestones; (03) Headline Financial Snapshot (`[ARR_FIGURE]`, `[GROWTH_RATE]`, 134% Net Dollar Retention, 82% Gross Margin); (04) Interactive Quarterly ARR Trajectory Chart (hover tooltips + toggleable Segment breakdown); (05) Product Velocity & Architecture Shipments; (06) Customer Cohort Retention Heatmap; (07) Interactive Unit Economics & Payback Simulator (adjust CAC/Expansion sliders live during Q&A!); (08) Global Footprint & Enterprise Mix; (09) Customer Case Studies (3 editorial proof cards); (10) Strategic Roadmap (Next 4 Quarters — no calendar years); (11) Capital Allocation & Runway Discipline; (12) Closing Thesis & Contact Colophon.

- Audience: Startup founders, CFOs, investor-relations leads, and design studios delivering board and annual decks.
- Goal: Provide an authoritative, publication-grade interactive 16:9 web keynote deck that presents live and exports crisply to landscape PDF.
- Tone: Stripe Press meets Swiss financial monograph: calm authority, generous margins, tabular financial typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/data/ (reportSlides.ts 12 slides structured data + presenter scripts), src/components/charts/ (ArrTrajectoryChart.tsx, CohortHeatmap.tsx, UnitEconomicsSim.tsx interactive SVG visualizations), and src/components/ (SlideFrame.tsx, DeckNavBar.tsx, OverviewGridModal.tsx, PresenterNotesDrawer.tsx, PrintAllSlides.tsx).
  - Include clean `@page { size: landscape; margin: 0; }` print styles rendering all 12 slides cleanly one-per-page.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [COMPANY_NAME] — Company name (default: "Meridian Cloud"). Company name on cover and footer
- [REPORT_TITLE] — Deck title (default: "Annual Shareholder Review"). Cover headline (no calendar years)
- [ARR_FIGURE] — Headline ARR figure (default: "$14.2M"). Primary metric on slide 3 & 4
- [GROWTH_RATE] — Headline growth badge (default: "+128% YoY"). Growth badge paired with ARR
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/founder-annual-report-editorial-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/founder-annual-report-editorial-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/founder-annual-report-editorial-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
