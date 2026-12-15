---
name: "Editorial Magazine Layout Studio"
colors:
  light_table_linen: "#E9E5DC"
  archival_paper: "#FAF8F3"
  press_carbon_ink: "#151514"
  swiss_vermilion: "#C83E2B"
  cyan_registration_guide: "#2563EB"
  stone_rule: "#D4CEC2"
typography:
  editorial_cover_headlines_drop_caps_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  swiss_grotesque_subheads_decks_workbench_ui_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  folio_numbers_pica_mm_margins_cpl_measure_ink_coverage: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Balanced 1440x900 editorial light-table workbench: 52px top command bar, left 200px Spread Binder thumbnail rail (Spreads 01–06 + Add/Duplicate), central generous open two-page magazine spread canvas with crisp registration crop marks and floating bottom Overlay/Zoom bar, right 310px Content, Grid & Typography Inspector + Typesetting Telemetry. On mobile (390x844), interactive single-page/spread swipe canvas on top with clean Spread Picker and Typography/Copy editor tabs below."
radius: "Print-shop sharpness: 0px–2px magazine paper edges, 6px workbench controls, 999px overlay toggles."
---

# Editorial Magazine Layout Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Light Table Linen** `#E9E5DC` — Workspace light-table desk backdrop framing the open magazine spread
- **Archival Paper** `#FAF8F3` — Default crisp cotton spread page surface
- **Press Carbon Ink** `#151514` — Primary serif display type, body copy, and crop registration marks
- **Swiss Vermilion** `#C83E2B` — Editorial folio accents, drop caps, pull-quote rules, and active controls
- **Cyan Registration Guide** `#2563EB` — Toggleable baseline grid & column guide hairlines
- **Stone Rule** `#D4CEC2` — 1px workbench panel borders and spread divider rules

## Typography
- **Editorial cover headlines, drop caps & pull quotes** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Swiss grotesque subheads, decks, workbench UI & captions** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Folio numbers, pica/mm margins, CPL measure & ink coverage %** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Balanced 1440x900 editorial light-table workbench: 52px top command bar, left 200px Spread Binder thumbnail rail (Spreads 01–06 + Add/Duplicate), central generous open two-page magazine spread canvas with crisp registration crop marks and floating bottom Overlay/Zoom bar, right 310px Content, Grid & Typography Inspector + Typesetting Telemetry. On mobile (390x844), interactive single-page/spread swipe canvas on top with clean Spread Picker and Typography/Copy editor tabs below.
- Radius: Print-shop sharpness: 0px–2px magazine paper edges, 6px workbench controls, 999px overlay toggles.

## Motion
- Crisp editorial spread cross-slide when navigating between the 6 spreads (instant under prefers-reduced-motion).
- Live real-time column reflow, baseline snapping, and procedural halftone plate re-coloring when switching Paper Stock or Column Count.
- Subtle hover elevation on spread thumbnails in the left binder.

## Imagery
100% bespoke procedural editorial print plates (halftone shadow compositions, architectural elevation diagrams, geometric Swiss graphics) drawn in Canvas2D/SVG.

## Tone
Basel/Zurich print monograph prestige, surgical typographic precision, tactile paper and ink restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-magazine-layout-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
