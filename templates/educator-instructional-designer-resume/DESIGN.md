---
name: "Educator Instructional Designer Resume"
rounded: "none"
colors:
  sunlit_linen: "#F7F2E8"
  atelier_cream: "#FFFDF8"
  deep_forest_teal: "#114B47"
  terracotta_clay: "#B84A2C"
  sunlit_ochre: "#E2AA49"
  espresso_ink: "#1C2522"
  sage_graphite: "#4D5E59"
  linen_rule: "#DDD3C0"
typography:
  sunlit_editorial_display_serif: { family: "Newsreader", weights: [400, 500, 600, 700] }
  humanist_ui_curriculum_body_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  syllabus_codes_mastery_telemetry_catalog_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Balanced editorial folio cadence inside a max-w-[1180px] container with 20px mobile / 44px desktop horizontal padding, 72px–96px vertical section separation anchored by numbered monospace section markers and 1px #DDD3C0 structural rules, and generous card interior padding (24px–32px)."
radius: "Refined warm editorial geometry: 4px–6px corners on folio cards, blueprint containers, and buttons; 2px sharp framing on drafting plates and monospace catalog tags; full-pill 999px reserved only for compact track/filter toggles."
---

# Educator Instructional Designer Resume — Design System

## Overview
A warm sunlit editorial learning-experience and instructional designer portfolio and dual-mode curriculum vitae for [BRAND], [ROLE_TITLE] at [INSTITUTION] in [LOCATION] (headline impact: [PRIMARY_METRIC]; studio contact: [EMAIL]). Composed on a sunlit linen paper canvas with deep forest teal architectural plates, kiln terracotta accents, sunlit ochre drafting details, and Newsreader editorial serif typography, web mode combines a bespoke code-drawn hero Curriculum Blueprint & Mastery Compass SVG plate with an interactive Course-Architecture Blueprint Explorer (live toggles across K-12 STEM, University Seminar, and Enterprise Cohort syllabi with reactive SVG completion and mastery-lift charts), a filterable Course Portfolio & Learner-Outcome Case Ledger with slide-over blueprint drawers, Teaching Philosophy & Pedagogical Framework cards with bespoke vector schematics, a Workshop Decks & Facilitator Archive with expandable outlines, an Appointments, Academic Degrees & Certifications chronicle using strictly timeless tenure durations, an interactive local Workshop Inquiry modal, and an optional muted-by-default Web Audio tactile feedback toggle. Includes both an on-screen A4 CV Preview mode and an ATS-friendly @media print A4/Letter stylesheet driven by one centralized src/content.ts file.

- Audience: University search committees, K-12 curriculum superintendents, chief learning officers, enterprise L&D leaders, faculty development chairs, and conference organizers evaluating senior instructional designers and curriculum architects.
- Tone: Warm, luminous, scholarly, lucid, and practitioner-grounded — balancing academic rigor with approachable studio editorial polish.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Linen** `#F7F2E8` — Primary sunlit linen editorial paper canvas background
- **Atelier Cream** `#FFFDF8` — Elevated course cards, syllabus panels, framework cards, modal dialogs, and A4 paper sheet
- **Deep Forest Teal** `#114B47` — Signature primary editorial surface for the hero architectural blueprint plate, active syllabus track pills, primary CTA buttons, and SVG completion bars
- **Terracotta Clay** `#B84A2C` — Signature warm secondary accent for hero editorial rules, mastery-lift callouts, active nav underline, SVG competency trend lines, and workshop inquiry triggers
- **Sunlit Ochre** `#E2AA49` — Luminous tertiary drafting accent for hero blueprint registration ticks, compass rings, certification markers, and secondary SVG telemetry arcs on dark teal
- **Espresso Ink** `#1C2522` — High-contrast primary display serif headlines, body prose, and readable dark typography
- **Sage Graphite** `#4D5E59` — Secondary syllabus metadata, institution subtitles, tenure stamps, and diagram captions
- **Linen Rule** `#DDD3C0` — Crisp 1px structural dividers, ledger hairlines, table rules, and subtle drafting-paper frames

## Typography
- **Sunlit Editorial Display Serif** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **Humanist UI & Curriculum Body Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Syllabus Codes, Mastery Telemetry & Catalog Indices** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Balanced editorial folio cadence inside a max-w-[1180px] container with 20px mobile / 44px desktop horizontal padding, 72px–96px vertical section separation anchored by numbered monospace section markers and 1px #DDD3C0 structural rules, and generous card interior padding (24px–32px).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn editorial drafting & instructional-architecture SVG craft: a Deep Forest Teal HeroBlueprintPlate with concentric curriculum scaffolding compass rings and interactive lens telemetry, a reactive MasteryImpactChartSvg comparing completion and mastery gains across syllabus units, four bespoke geometric pedagogy schematic SVGs inside the framework cards, an open-folio compass monogram mark in the header, and crisp Lucide icons — zero stock photos and zero external image URLs.

## Shapes
- Border radius: Refined warm editorial geometry: 4px–6px corners on folio cards, blueprint containers, and buttons; 2px sharp framing on drafting plates and monospace catalog tags; full-pill 999px reserved only for compact track/filter toggles. (token: `none`)

## Components
- Sticky Sunlit Editorial Navigation Bar (Sticky top-0 z-40 h-16 bg-[#F7F2E8]/95 backdrop-blur-sm border-b border-[#DDD3C0]; inner max-w-[1180px] mx-auto px-5 lg:px-11 flex items-center justify-between gap-4.)
- Sunlit Editorial Masthead & Curriculum Blueprint Plate Hero (12-column responsive grid (grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-start) inside max-w-[1180px] mx-auto px-5 lg:px-11 pt-10 pb-14 border-b border-[#DDD3C0].)
- Interactive Course-Architecture Blueprint Explorer (Full-width max-w-[1180px] section with top segmented track switcher bar and 12-column interactive split (lg:grid-cols-12 gap-8) pairing the modular syllabus inspector on the left (7 cols) with the sticky-safe MasteryImpactChartSvg telemetry folio on the right (5 cols); stacks cleanly on 390px mobile.)
- Course Portfolio & Learner-Outcome Case Ledger (Max-w-[1180px] section featuring an elevated #FFFDF8 filter/search toolbar above a 2-column responsive editorial card grid (grid-cols-1 md:grid-cols-2 gap-6) with tabular JetBrains Mono outcome badges; CourseDetailDrawer slides smoothly from the right (max-w-lg w-full).)
- Teaching Philosophy & Pedagogical Framework Cards (Max-w-[1180px] section pairing a full-width editorial manifesto panel above a 4-card responsive grid (grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5).)
- Workshop Decks, Talks & Facilitator Artifacts Index (Max-w-[1180px] section with inline format filter pills above a hairline-divided #FFFDF8 editorial catalog table/list; stacks cleanly into legible cards on 390px mobile.)

## Do's and Don'ts
- Don't: Do not include any calendar years, graduation years, cohort dates, workshop dates, or copyright years anywhere in visible copy, catalog numbers, publications, credentials, printable A4 CV sheets, or footers — use strictly timeless tenure durations and edition/cycle labels such as 'Current Principal Appointment · 6 yrs', 'Edition IV', 'Cycle III', and 'Catalog WK-104'.
- Don't: Do not reference any real universities, real school districts, commercial MOOC providers, LMS vendors, authoring software trademarks, social media brands, or living educators; keep every school, university, district, cohort partner, certification body, and journal 100% invented.
- Don't: Do not render 'VibeFather', 'Template by VibeFather', or any vibefather.ai URL anywhere in the rendered website header, hero, drawers, modal, printable A4 CV sheet, or footer chrome.
- Don't: Do not include external hyperlinks, stock photo hotlinks, CDN font links, or third-party scripts; every placeholder external link in the UI must use href='#' strictly, and internal section navigation must use hash anchors.
- Don't: Do not include any backend API calls, server endpoints, databases, or analytics scripts — every blueprint track toggle, SVG mastery chart transition, course search/filter, drawer copy action, workshop inquiry receipt, and Web Audio tick must run 100% locally in the browser.
- Don't: Do not autoplay Web Audio on page load; keep tactile UI sound strictly muted by default until explicitly enabled via the visible header Audio toggle.
- Don't: Do not omit the prominent 'Print / Save PDF' button, the interactive 'A4 CV Preview' toggle, or the dedicated ATS-friendly @media print A4/Letter stylesheet in src/index.css.
- Don't: Do not hide sections with opacity: 0 or clip-path: inset(...) waiting for scroll triggers; keep all content immediately visible on load and respect prefers-reduced-motion across every transition and SVG animation.
- Don't: Do not emit source maps in production (build.sourcemap: false), always configure Vite base: './', keep dist/ under 20 MB, and verify zero console errors and zero horizontal overflow on 1440x900 desktop and 390x844 mobile.

## Motion
- All sections render immediately visible on load with zero opacity:0 or clip-path scroll-reveal traps; crisp 180ms–240ms cubic-bezier(0.22, 1, 0.36, 1) transitions animate syllabus track switches, SVG mastery bar morphing, course detail drawer slides, and workshop outline accordions.
- The hero Deep Forest Teal architectural blueprint plate animates radial compass telemetry arcs smoothly on track lens clicks and shifts outer drafting hairline markers subtly on hover (disabled cleanly under prefers-reduced-motion).
- Optional Web Audio API tactile paper clicks and soft wooden-marimba inquiry chimes execute only after explicit user gesture via the header Audio toggle (muted by default).

## Imagery
100% code-drawn editorial drafting & instructional-architecture SVG craft: a Deep Forest Teal HeroBlueprintPlate with concentric curriculum scaffolding compass rings and interactive lens telemetry, a reactive MasteryImpactChartSvg comparing completion and mastery gains across syllabus units, four bespoke geometric pedagogy schematic SVGs inside the framework cards, an open-folio compass monogram mark in the header, and crisp Lucide icons — zero stock photos and zero external image URLs.

## Tone
Warm, luminous, scholarly, lucid, and practitioner-grounded — balancing academic rigor with approachable studio editorial polish.

---
— Prompt by VibeFather · https://vibefather.ai/t/educator-instructional-designer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
