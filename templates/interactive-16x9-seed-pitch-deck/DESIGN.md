---
name: "Interactive 16x9 Seed Pitch Deck"
rounded: "full"
colors:
  daylight_glacier_mist: "#F3F5F8"
  architectural_white: "#FFFFFF"
  frosted_slate_panel: "#E9EEF4"
  swiss_obsidian_ink: "#0D1117"
  slate_graphite: "#4F5B6B"
  swiss_signal_vermilion: "#E13C2A"
  precision_cobalt: "#1F56D8"
  hairline_grid_rule: "#D7DFE9"
typography:
  swiss_grotesque_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  deck_body_notes: { family: "Inter", weights: [400, 500, 600] }
  kpi_numerals_grid_indices: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "On desktop (>=768px), centered locked 16:9 slide viewport scaled cleanly inside the 1440x900 window with generous Daylight Glacier Mist margins, a 48px frosted top presenter bar, and a 44px bottom progress + keyboard-hint bar. Inside each slide, disciplined 12-column Swiss grid with 48px outer slide padding and restrained text density (never dense walls of copy). On mobile (<768px, e.g. 390x844), active slide adapts gracefully to full-width legible vertical card layout with touch swipe left/right, compact top controls, and zero horizontal overflow."
radius: "Crisp Swiss architectural geometry: 12px outer 16:9 slide sheet frame, 8px frosted metric cards and diagram nodes, 6px keyboard hint caps (`G`, `N`, `F`, `←`, `→`), and 9999px interactive slider thumbs."
---

# Interactive 16x9 Seed Pitch Deck — Design System

## Overview
Build [BRAND], a 12-slide 16:9 interactive startup Seed/Series-A fundraising pitch deck pitching '[TAGLINE]' ([ROUND_ASK], headline traction: [LEAD_METRIC], contact: [FOUNDER_CONTACT]). Styled in crisp Swiss International Typographic grids and frosted-daylight minimalism, the presentation delivers keyboard (ArrowLeft/ArrowRight/Space/Home/End), touch-swipe, and button navigation, a subtle bottom progress bar with slide counter (01 / 12), a 'G' thumbnail-grid overview modal, an 'N' speaker-notes drawer with live presentation timer, an 'F' fullscreen toggle, and a dedicated '@media print' stylesheet rendering exactly one clean 16:9 slide per PDF page with chrome hidden. Four slides are genuinely interactive — a clickable 4-layer product architecture diagram, an interactive TAM/SAM/SOM market segment explorer, a live ARR runway & unit-economics slider model, and a toggleable Seed allocation scenario chart — with strictly Stage 1–3 and Cycle Q1–Q6 timeline labels and zero calendar years or dates anywhere.

- Audience: Seed and Series-A startup founders, technical CEOs, developer-tools teams, and venture partners reviewing interactive investor presentations in the browser or exported PDF.
- Tone: Swiss International Typographic authority and frosted-daylight clarity: crisp flush-left hierarchy, restrained slide density, unshakeable tabular precision, zero startup hype filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Daylight Glacier Mist** `#F3F5F8` — Outer presentation studio stage backdrop and subtle frosted daylight chrome surround.
- **Architectural White** `#FFFFFF` — Primary 16:9 slide deck surface, elevated metric tiles, and clean print-to-PDF background.
- **Frosted Slate Panel** `#E9EEF4` — Translucent daylight bento cards, diagram containers, comparison matrix bands, and thumbnail tiles.
- **Swiss Obsidian Ink** `#0D1117` — Bold flush-left Space Grotesk display headlines, large KPI numerals, and primary body text.
- **Slate Graphite** `#4F5B6B` — Secondary slide annotations, axis labels, speaker notes copy, and subtle running footer.
- **Swiss Signal Vermilion** `#E13C2A` — Iconic Swiss typographic accent: slide numbers (01–12), key rule lines, bottleneck highlights, and primary ask callouts.
- **Precision Cobalt** `#1F56D8` — Interactive ARR runway curve, slider active tracks, clickable architecture data paths, and SAM/SOM active rings.
- **Hairline Grid Rule** `#D7DFE9` — 1px Swiss column grid dividers, slide sheet perimeter border, chart baselines, and keyboard shortcut badges.

## Typography
- **Swiss Grotesque Display** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Deck Body & Notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **KPI Numerals & Grid Indices** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: On desktop (>=768px), centered locked 16:9 slide viewport scaled cleanly inside the 1440x900 window with generous Daylight Glacier Mist margins, a 48px frosted top presenter bar, and a 44px bottom progress + keyboard-hint bar. Inside each slide, disciplined 12-column Swiss grid with 48px outer slide padding and restrained text density (never dense walls of copy). On mobile (<768px, e.g. 390x844), active slide adapts gracefully to full-width legible vertical card layout with touch swipe left/right, compact top controls, and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% razor-sharp custom inline SVG graphics and Swiss typographic visual anchors: cover schematic data-mesh grid graphic, 4-layer clickable system architecture diagram, Cycle Q1–Q6 traction bar/line growth chart, nested concentric TAM/SAM/SOM market diagram, interactive 18-month ARR & Cash Runway SVG chart, competitive quadrant matrix, and Use-of-Funds allocation ring. Zero external photographs or bitmap charts.

## Shapes
- Border radius: Crisp Swiss architectural geometry: 12px outer 16:9 slide sheet frame, 8px frosted metric cards and diagram nodes, 6px keyboard hint caps (`G`, `N`, `F`, `←`, `→`), and 9999px interactive slider thumbs. (token: `full`)

## Components
- Frosted Presenter Top Bar & Bottom Progress Chrome (Full-width sticky frosted bars framing the centered 16:9 slide stage on desktop; condensed cleanly to prev/next, slide counter, Grid, Notes, and PDF controls on 390px mobile.)
- Slides 01–04: Cover, Problem, Solution & Why Now (Strict 12-column Swiss 16:9 slide grids with 48px margins, bold tabular numerals, and balanced breathing room.)
- Slides 05–08: Interactive Architecture, Traction, Interactive TAM/SAM/SOM & GTM (Asymmetric 7/5 Swiss split grids balancing interactive SVG diagrams left and concise scannable metric panels right.)
- Slides 09–12: Interactive ARR Runway Slider Model, Competition, Interactive Ask & Closing (Interactive two-column workbench on Slide 9, clean Swiss quadrant & donut splits on Slides 10–11, and balanced executive closing grid on Slide 12.)
- Slide Overview Thumbnail Grid ('G'), Presenter Speaker Notes ('N') & Print-to-PDF Layout (Centered 4x3 modal overlay for Thumbnail Grid; sleek bottom-docked 220px frosted presenter panel for Speaker Notes; dedicated `@media print` 16:9 full-bleed pages.)

## Do's and Don'ts
- Don't: Do not display any calendar years or dates (2024, 2025, 2026, 2027, 2028, or month-year stamps) anywhere on any slide, chart axis, roadmap, speaker note, or footer — strictly use Cycle Q1–Q6, Stage 1–3, Month 1–18, and Cohort A–D labels.
- Don't: Do not mention any real companies, startups, venture capital funds, cloud vendors, or competitor trademarks anywhere in the deck.
- Don't: Do not pack slides with walls of prose; preserve Swiss typographic breathing room, scannable metrics, and visual diagram anchors on every slide.
- Don't: Do not omit keyboard navigation (ArrowLeft/ArrowRight/Space/Home/End/G/N/F), touch swipe, thumbnail grid, speaker notes + live timer, or the 1-slide-per-page `@media print` PDF stylesheet.
- Don't: Do not load any external CDN fonts, scripts, images, or remote APIs (no fonts.googleapis.com, unpkg, or jsdelivr URLs anywhere in code or comments).
- Don't: Do not include any backend code or source maps in the production build (`build.sourcemap: false`, `base: './'`).
- Don't: Do not clip slides with `clip-path: inset(...)` or cause horizontal overflow at 1440x900 desktop or 390x844 mobile; keep console errors at zero.
- Don't: Do not mention VibeFather inside the deck slides except for the optional subtle [CREDIT] link on the closing slide.

## Motion
- Crisp 220ms cubic-bezier(0.22, 1, 0.36, 1) directional horizontal slide crossfade when stepping forward or backward (instant under prefers-reduced-motion).
- Smooth 180ms interactive SVG path highlight and metric card transition when clicking architecture layers on Slide 5 or toggling TAM/SAM/SOM segments on Slide 7.
- Real-time 60fps SVG polyline and metric recalculation as investors drag the ARR Runway & Unit-Economics sliders on Slide 9.
- 200ms frosted backdrop fade + subtle scale-in for the 'G' 12-Slide Thumbnail Overview Grid and 'N' Presenter Speaker Notes drawer.

## Imagery
100% razor-sharp custom inline SVG graphics and Swiss typographic visual anchors: cover schematic data-mesh grid graphic, 4-layer clickable system architecture diagram, Cycle Q1–Q6 traction bar/line growth chart, nested concentric TAM/SAM/SOM market diagram, interactive 18-month ARR & Cash Runway SVG chart, competitive quadrant matrix, and Use-of-Funds allocation ring. Zero external photographs or bitmap charts.

## Tone
Swiss International Typographic authority and frosted-daylight clarity: crisp flush-left hierarchy, restrained slide density, unshakeable tabular precision, zero startup hype filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-seed-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
