---
name: "Scrollytelling Climate Dossier"
rounded: "none"
colors:
  warm_newsprint_stone: "#F5F1E8"
  stark_grid_ivory_paper: "#FBF8F1"
  editorial_ink_black: "#141517"
  archive_graphite_muted: "#52565E"
  stark_hairline_rule: "#D6CFC2"
  deep_atlantic_cobalt: "#1B4B8A"
  signal_ochre: "#C96D1F"
  glacier_slate_wash: "#DCE7F3"
  ochre_thermal_wash: "#F4E2CC"
typography:
  broadsheet_display_headlines_chapter_titles_drop_caps_and_pull_quotes: { family: "Newsreader", weights: [400, 500, 600, 700] }
  navigation_ui_filter_tabs_labels_and_crisp_explanatory_deck_copy: { family: "Inter", weights: [400, 500, 600] }
  coordinates_telemetry_deltas_chart_axes_phase_markers_and_tabular_grid_metrics: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Disciplined broadsheet Swiss-grid cadence: 1360px max-width dossier frame bounded by 1px #D6CFC2 hairline borders, 20px mobile / 40px desktop gutters, comfortable 64ch editorial prose measure inside narrative cards, and 88px–120px vertical spacing between major documentary exhibits."
radius: "Stark editorial sharpness: 0px–2px crisp corners on broadsheet grids, tables, and chart enclosures, 4px subtle bevels on interactive filter buttons, and 9999px minimal pills solely for chapter jump dots and drag handles."
---

# Scrollytelling Climate Dossier — Design System

## Overview
An interactive scrollytelling longform data journalism and documentary essay website for [BRAND] presenting [DOSSIER_TITLE], an editorial investigation into global ocean currents, alpine glacier telemetry, and regional clean-grid transitions. Combines a warm newsprint stone broadsheet frontispiece, a 6-chapter sticky vector map and synchronized multi-layer telemetry stage, highlighted editorial pull quotes, an interactive Baseline vs Accelerated Shift split-curtain comparison slider, a filterable regional energy breakdown explorer, a slide-over source methodology drawer with local CSV export, and a local reader dispatch signup.

- Audience: Data journalists, policy researchers, climate scientists, editorial design directors, and engaged readers seeking interactive longform explanatory journalism.
- Tone: Authoritative, calm, museum-grade investigative print journalism—rigorous, legible, deeply structured, and entirely free of sensationalism.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Newsprint Stone** `#F5F1E8` — Primary archival broadsheet background across the full longform dossier
- **Stark Grid Ivory Paper** `#FBF8F1` — Elevated figure enclosures, narrative essay cards, methodology drawer, and data tables
- **Editorial Ink Black** `#141517` — Primary high-contrast literary serif display headlines and longform body ink
- **Archive Graphite Muted** `#52565E` — Captions, axis labels, bylines, coordinate graticules, and methodology notes
- **Stark Hairline Rule** `#D6CFC2` — Crisp 1px Swiss-editorial column rules, table dividers, and chart gridlines
- **Deep Atlantic Cobalt** `#1B4B8A` — Signature primary data accent for deep cold ocean currents, glacier mass contours, clean energy shares, and active chapter states
- **Signal Ochre** `#C96D1F` — Signature secondary data accent for warm surface thermal currents, +1.4°C shift anomalies, pull-quote rules, and interactive split-slider handles
- **Glacier Slate Wash** `#DCE7F3` — Soft ocean bathymetry plate tint and cold-baseline variance area fills
- **Ochre Thermal Wash** `#F4E2CC` — Warm thermal anomaly highlight bands and editorial emphasis callout tint

## Typography
- **Broadsheet display headlines, chapter titles, drop caps, and pull quotes** — Newsreader (OFL), weights 400/500/600/700. Self-host the font files.
- **Navigation UI, filter tabs, labels, and crisp explanatory deck copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Coordinates, telemetry deltas, chart axes, phase markers, and tabular grid metrics** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Disciplined broadsheet Swiss-grid cadence: 1360px max-width dossier frame bounded by 1px #D6CFC2 hairline borders, 20px mobile / 40px desktop gutters, comfortable 64ch editorial prose measure inside narrative cards, and 88px–120px vertical spacing between major documentary exhibits.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% locally authored vector SVG editorial cartography (stylized continental projections, animated thermohaline current splines, alpine topographic elevation contours, thermal isotherm maps), custom SVG multi-layer telemetry charts, and stark-grid typographic frontispieces. Zero external map tiles, zero stock photography, and zero external URLs.

## Shapes
- Border radius: Stark editorial sharpness: 0px–2px crisp corners on broadsheet grids, tables, and chart enclosures, 4px subtle bevels on interactive filter buttons, and 9999px minimal pills solely for chapter jump dots and drag handles. (token: `none`)

## Components
- Stark-Grid Masthead & Reading Progress Bar (Full-width fixed editorial bar aligned cleanly with the 1360px stark-grid hairline frame, zero dates or datelines.)
- Broadsheet Frontispiece Hero & Cartographic Plate (12-column stark-grid split above the fold (desktop 1440x900: 6 cols authoritative broadsheet typography + 3-cell metric strip on the left separated by a 1px vertical hairline rule from 6 cols framed cartographic atlas plate on the right; 390px mobile stacks the compact headline above the crisp SVG plate so both appear immediately in the first viewport).)
- Six-Chapter Scroll-Driven Sticky Vector Map & Telemetry Stage (Two-column scrollytelling grid inside a tall scroll runway (~500vh on desktop, items-start grid with ZERO overflow: hidden on any ancestor—use overflow-x: clip only on outer page wrapper). Desktop: 7 columns sticky visual stage (position: sticky; top: 64px; height: calc(100vh - 76px)) split internally into the upper dynamic SVG vector map (65% height, with live lat/lon header, active legend, and interactive hoverable data markers) and lower synchronized multi-layer SVG telemetry chart (35% height); 5 columns scrolling warm-ivory (#FBF8F1) editorial chapter blocks bordered by 1px #D6CFC2 hairlines. Mobile (< 1024px): compact sticky top map+chart stage (height: 44vh; top: 56px) stays pinned above concise chapter cards.)
- Editorial Pull-Quote Interlude (Centered 960px editorial block framed between top and bottom 1px #D6CFC2 broadsheet hairlines on #F5F1E8 with generous vertical breathing room.)
- Interactive Comparative Period Split-Curtain Slider (Full 1360px stark-grid exhibit enclosure (#FBF8F1 with 1px #D6CFC2 border): top bar holds the 3 dataset tabs and quick-snap presets; center holds a wide 16:9 (desktop) / 4:3 (mobile) interactive dual-layer SVG comparison stage with clipped foreground/background plates and an ochre-accented draggable grip handle; bottom strip renders 4 hairline-divided monospace metric cells.)
- Filterable Regional Clean-Grid Energy Breakdown (12-column stark-grid data board on #FBF8F1 bordered by 1px #D6CFC2 hairlines: filter toolbar spanning top width; 7 columns animated stacked bar chart + interactive hover legend on the left; 5 columns editorial region brief & comparative delta scorecard on the right; full-width sortable tabular matrix beneath.)

## Do's and Don'ts
- Don't: Do not reference or imitate any real newspapers, magazines, wire services, broadcasters, or data-journalism brands.
- Don't: Do not display any copyright years, calendar publication dates, datelines, or specific calendar years on the frontend UI; use comparative phase labels (Baseline Period, Phase I–IV, Decade 0 to +4) and relative deltas (+1.4°C) instead.
- Don't: Do not apply overflow: hidden or overflow-x: hidden to html, body, #root, or any ancestor wrapping position: sticky containers; always use overflow-x: clip so the 6-chapter sticky vector map and telemetry stage remain pinned while scrolling on desktop and mobile.
- Don't: Do not load external map tiles, Mapbox/Leaflet CDNs, remote GeoJSON files, remote images, Google Fonts CDN links, or external scripts; keep all vector cartography, charts, fonts, and CSV exports 100% local and self-contained.
- Don't: Do not hide essay sections or charts with opacity: 0 or clip-path: inset(0 0 100% 0) waiting on IntersectionObserver triggers; all narrative and graphic content must be visible by default.
- Don't: Do not emit source maps in dist/ or use absolute root asset paths; configure Vite with base: './' and build.sourcemap: false.
- Don't: Do not include any backend API calls, external newsletter endpoints, or mentions of VibeFather or competitors anywhere in the site copy or metadata (except the optional [CREDIT] footer slot).

## Motion
- Scroll-linked smooth SVG viewBox camera pan/zoom and ocean-current flow dash animation across 6 sticky documentary chapters
- Synchronized multi-layer chart curve and bar transitions keyed to active chapter index (01–06)
- Tactile pointer-drag and keyboard-accessible vertical split curtain across comparative Baseline vs Shifted earth-system maps
- Smooth stacked-bar width transitions and sortable row re-ordering inside the regional clean-grid explorer
- Crisp right-edge editorial drawer slide-in (240ms cubic-bezier(0.22, 1, 0.36, 1)) for the Source Methodology Dossier

## Imagery
100% locally authored vector SVG editorial cartography (stylized continental projections, animated thermohaline current splines, alpine topographic elevation contours, thermal isotherm maps), custom SVG multi-layer telemetry charts, and stark-grid typographic frontispieces. Zero external map tiles, zero stock photography, and zero external URLs.

## Tone
Authoritative, calm, museum-grade investigative print journalism—rigorous, legible, deeply structured, and entirely free of sensationalism.

---
— Prompt by VibeFather · https://vibefather.ai/t/scrollytelling-climate-dossier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
