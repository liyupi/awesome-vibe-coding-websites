---
name: "Realtime Collaborative Spreadsheet SaaS"
rounded: "lg"
colors:
  frosted_daylight: "#F3F6FA"
  glacial_mist: "#DCEBFF"
  pure_pane: "#FFFFFF"
  midnight_slate: "#0F1B2D"
  calm_steel: "#4A5D75"
  electric_cobalt: "#1D5BFF"
  emerald_ledger: "#0D9473"
  amber_assumption: "#D97706"
  grid_hairline: "#D5DFEC"
typography:
  display_section_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  ui_labels_body_copy: { family: "Inter", weights: [400, 500, 600] }
  formulas_cell_coordinates_tabular_figures: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Spacious calm-workspace rhythm: 1280px max content container with 24px desktop horizontal padding (16px mobile), 88px vertical separation between major bands, 24px–32px internal padding inside frosted glass cards, and crisp 40px row heights in the interactive hero spreadsheet."
radius: "Refined daylight SaaS geometry: 16px on the hero spreadsheet window frame and primary feature panels, 10px on inner cards and scenario buttons, 6px on cell focus rings and formula pills."
---

# Realtime Collaborative Spreadsheet SaaS — Design System

## Overview
A commercial B2B SaaS landing page for [BRAND], a real-time multiplayer spreadsheet and automated financial modeling workspace headquartered in [CITY]. The hero embeds a genuinely editable live financial grid with real formula recalculation, inline SVG sparklines, scenario presets, and simulated collaborator cursors, followed by a filterable workbook template gallery, an interactive cell-lineage diagram, and a transparent seat-based pricing calculator.

- Audience: Finance leads, RevOps analysts, startup founders, and operations teams replacing brittle legacy spreadsheets with live, multiplayer financial models.
- Tone: Calm, crystalline, analytical, and trustworthy—daylight-lit software clarity with Swiss financial precision and zero marketing clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight** `#F3F6FA` — Primary luminous workspace page background paired with soft atmospheric daylight gradients.
- **Glacial Mist** `#DCEBFF` — Hero ambient frosted-glass radial wash and active formula bar tint.
- **Pure Pane** `#FFFFFF` — Translucent frosted cards, spreadsheet grid surface, and pricing panels.
- **Midnight Slate** `#0F1B2D` — Primary headings, tabular cell numbers, and crisp high-contrast body text.
- **Calm Steel** `#4A5D75` — Secondary copy, spreadsheet column headers, and subtle technical descriptions.
- **Electric Cobalt** `#1D5BFF` — Primary interactive CTA, active cell selection border, formula highlights, and primary sparkline stroke.
- **Emerald Ledger** `#0D9473` — Secondary strong accent for positive growth deltas, live sync indicators, and positive cashflow sparklines.
- **Amber Assumption** `#D97706` — Editable input cell indicator dot, scenario assumption badge, and third collaborator presence tag.
- **Grid Hairline** `#D5DFEC` — Crisp 1px cell dividers, frosted card strokes, and subtle section rules.

## Typography
- **Display & Section Headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **UI Labels & Body Copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Formulas, Cell Coordinates & Tabular Figures** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Spacious calm-workspace rhythm: 1280px max content container with 24px desktop horizontal padding (16px mobile), 88px vertical separation between major bands, 24px–32px internal padding inside frosted glass cards, and crisp 40px row heights in the interactive hero spreadsheet.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure high-craft interactive product UI and bespoke inline SVG visualizations: a genuinely editable frosted-glass hero spreadsheet with live inline SVG sparklines, custom SVG mini-workbook thumbnails in the template gallery, and an interactive SVG cell-lineage dependency graph. Zero external images or static screenshots.

## Shapes
- Border radius: Refined daylight SaaS geometry: 16px on the hero spreadsheet window frame and primary feature panels, 10px on inner cards and scenario buttons, 6px on cell focus rings and formula pills. (token: `lg`)

## Components
- Frosted Daylight Floating Navigation (Centered 1280px flex container with balanced spacing and crisp hairline bottom rule.)
- Hero Headline & Interactive Live Spreadsheet Workbench (Centered hero headline block (`max-w-3xl`) directly above the full-width 1280px interactive spreadsheet card; on desktop the spreadsheet shows all columns cleanly without crowding, and on mobile 390px the grid body scrolls smoothly inside its own `overflow-x-auto` card container while the KPI strip wraps into a 2x2 grid with strictly 0px page horizontal overflow.)
- Workspace Proof Bar & Three-Pillar Frosted Capabilities (4-column hairline metric strip above a 3-column frosted card grid (`grid-cols-1 lg:grid-cols-3 gap-6`).)
- Interactive Financial Template Gallery (Header row with category pills above a clean 3-column responsive card grid (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`).)
- Interactive Cell-Lineage & Formula Audit Inspector (Split 5/7 frosted daylight panel (`bg-white/85 border border-[#D5DFEC] rounded-2xl p-6 lg:p-8`) with full mobile responsiveness.)
- Transparent Pricing & Team Seat Estimator (Centered billing toggle + seat slider bar above a 3-column pricing card grid (`grid-cols-1 lg:grid-cols-3 gap-6`).)

## Do's and Don'ts
- Don't: Never mention or imitate any real commercial spreadsheet, BI, or SaaS brand names or logos; all data connectors, teammates, and sample companies must be 100% fictional.
- Don't: Never display any calendar year, fiscal year number, copyright year, or date anywhere in spreadsheet headers, formulas, copy, or footer; use period labels like Q1, Q2, Q3, Q4, Month 1–6, or Cycle Total.
- Don't: Never replace the interactive hero spreadsheet with a static mockup or non-editable table; visitors must be able to genuinely edit numeric input cells and see formulas and SVG sparklines recalculate immediately.
- Don't: Never fetch external fonts, CDNs, chart scripts, images, or backend APIs; everything must run 100% client-side from local bundled files.
- Don't: Never ship source maps (build.sourcemap must be false) or copy src/ into dist/; keep dist/ under 20 MB and use Vite base: './'.
- Don't: Never allow horizontal overflow on the page viewport at 1440x900 desktop or 390x844 mobile; keep wide spreadsheet tables inside overflow-x-auto containers.
- Don't: Never hide sections behind opacity: 0 or clip-path awaiting IntersectionObserver; keep content visible by default and respect prefers-reduced-motion.
- Don't: Never mention VibeFather inside site copy except the optional [CREDIT] footer link, and never mention any competitor product names.

## Motion
- Instant 120ms cell selection highlight and brief 380ms soft Emerald Ledger (#0D9473/15) flash on dependent formula cells whenever an input cell changes.
- Smooth 220ms SVG path recalculation on all inline row sparklines and KPI summary counters (tabular-nums) as inputs or scenarios change.
- Gentle, restrained collaborator presence badge movement between sample cells every 5s (automatically paused when prefers-reduced-motion is active or while the user is actively typing).
- Smooth 180ms pill slide for the Monthly / Annual billing toggle and template category filters.

## Imagery
Pure high-craft interactive product UI and bespoke inline SVG visualizations: a genuinely editable frosted-glass hero spreadsheet with live inline SVG sparklines, custom SVG mini-workbook thumbnails in the template gallery, and an interactive SVG cell-lineage dependency graph. Zero external images or static screenshots.

## Tone
Calm, crystalline, analytical, and trustworthy—daylight-lit software clarity with Swiss financial precision and zero marketing clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/realtime-collaborative-spreadsheet-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
