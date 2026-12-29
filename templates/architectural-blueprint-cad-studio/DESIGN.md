---
name: "Architectural Blueprint CAD Studio"
rounded: "none"
colors:
  prussian_cyanotype_ground: "#0A2540"
  blueprint_vellum_surface: "#0D3158"
  deep_indigo_recess: "#071A2E"
  technical_chalk_ink: "#F0F7FF"
  drafting_cyan_accent: "#5EEAD4"
  blueprint_cobalt_grid: "#225388"
  surveyor_slate_muted: "#93B8DC"
  calibrated_amber_marker: "#F5C451"
  section_coral_datum: "#F87171"
typography:
  display_structural_headings: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  technical_editorial_body: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  coordinate_rulers_engineering_specs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Strict 8px modular drafting cadence inside a max-w-[1360px] framed drafting-sheet container offset by 28px exposed millimeter coordinate rulers on desktop (compact 16px ruler strip on mobile), with 1px #225388 structural grid lines separating 64px–88px section bands and generous 20px–28px panel padding."
radius: "Strict architectural CAD geometry: 0px sharp corners on blueprint sheets, coordinate rulers, viewport frames, and ISO title blocks; maximum 2px bevel on tactile toggle switches, layer chips, and action buttons."
---

# Architectural Blueprint CAD Studio — Design System

## Overview
A museum-grade architectural blueprint and CAD drafting studio specimen website for [BRAND], anchored by a deep cyanotype Prussian blue drafting table, exposed millimeter coordinate rulers, an interactive multi-layer structural CAD viewport with live point-to-point distance measurement, selectable orthographic scale plates, structural schedule specifications, and an offline ISO drafting sheet exporter with crisp Web Audio mechanical relay feedback.

- Audience: Structural architects, civil engineers, civic infrastructure commissioners, industrial designers, and design-minded engineering studios.
- Tone: Exact, unsentimental, instrument-grade, and quietly authoritative — written like a senior structural engineer annotating a signed drawing plate.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Prussian Cyanotype Ground** `#0A2540` — Primary canvas background and architectural drafting table ground
- **Blueprint Vellum Surface** `#0D3158` — Elevated CAD viewport panel, technical plate cards, and modal drafting sheet surface
- **Deep Indigo Recess** `#071A2E` — Recessed millimeter coordinate ruler tracks, toolbar wells, and spec table headers
- **Technical Chalk Ink** `#F0F7FF` — Primary foreground typography, crisp 1px white orthographic wall lines, and structural headings
- **Drafting Cyan Accent** `#5EEAD4` — Primary interactive accent for dimension callouts, live caliper vectors, active layer toggles, and primary CTA highlights
- **Blueprint Cobalt Grid** `#225388` — Exposed 1px major and minor coordinate gridlines, structural dividers, and hairline panel borders
- **Surveyor Slate Muted** `#93B8DC` — Secondary technical metadata, ruler millimeter numerals, axis annotations, and schedule notes
- **Calibrated Amber Marker** `#F5C451` — Secondary architectural accent for HVAC plenum ducts, load-bearing stress callouts, and datum registration arrows
- **Section Coral Datum** `#F87171` — Precision accent reserved for A-A elevation cut-plane lines, shear wall axes, and active measurement endpoint pins

## Typography
- **Display Structural Headings** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Technical Editorial Body** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Coordinate Rulers & Engineering Specs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Strict 8px modular drafting cadence inside a max-w-[1360px] framed drafting-sheet container offset by 28px exposed millimeter coordinate rulers on desktop (compact 16px ruler strip on mobile), with 1px #225388 structural grid lines separating 64px–88px section bands and generous 20px–28px panel padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke code-drawn architectural CAD SVG vector plates and procedural orthographic schematics: precision cyanotype floorplans, structural column grids, foundation caissons, HVAC air-handling routing, elevation cross-section cuts, wind-load shear diagrams, north compass roses, metric scale bars, and custom isometric wireframes rendered directly in crisp 1px SVG strokes — zero stock photos and zero external image URLs.

## Shapes
- Border radius: Strict architectural CAD geometry: 0px sharp corners on blueprint sheets, coordinate rulers, viewport frames, and ISO title blocks; maximum 2px bevel on tactile toggle switches, layer chips, and action buttons. (token: `none`)

## Components
- Exposed Millimeter Coordinate Rulers & Drafting Instrument Bar (Full-bleed sticky top instrument strip (#071A2E with 1px #225388 bottom border) integrated into an outer drafting-table frame with top and left millimeter ruler bars on desktop (>=1024px) and a streamlined top ruler strip on mobile (390px) with zero horizontal overflow.)
- Hero Drafting Table & Interactive Multi-Layer CAD Viewport (12-column asymmetric drafting-table hero inside the max-w-[1360px] framed blueprint canvas with 1px #225388 grid partitions, visible registration corner crosshairs (+), and immediate above-the-fold visual dominance of the SVG CAD viewport at 1440×900.)
- Orthographic Scale Plates Archive (Top scale selector toolbar + 2-column split (4-column selectable plate index list on left with crisp miniature SVG wireframes and drawing numbers; 8-column large interactive Orthographic Inspection Plate on right with compass rose, scale bar, and callout annotations). Stacks cleanly on 390px mobile.)
- Structural Schedule & Engineering Specification Matrix (Full-width 1px hairline blueprint ledger table (horizontally scrollable container with sticky code column on mobile so zero page overflow occurs) paired above with a 3-column summary strip showing Safety Factor (2.15×), Embodied Carbon Target (184 kgCO₂e/m²), and Seismic Drift Ratio (H/540) plus the bespoke SVG load-path elevation graphic.)
- Interactive Drafting Sheet Spec Exporter & Commission Inquiry (Two-column workbench (5-column drafting control panel + commission brief card on left; 7-column live ISO Cyanotype Sheet Preview with double-line architectural border, revision matrix, and export action bar on right).)
- ISO Architectural Title Block Footer (Structured multi-cell ISO architectural title-block grid spanning the full container width with 1px internal cell dividers, collapsing cleanly into a 2-column then 1-column technical block on mobile.)

## Do's and Don'ts
- Don't: No backend, API endpoints, databases, or external network requests of any kind at runtime.
- Don't: No calendar years (never write 2024, 2025, 2026, copyright years, or establishment years) anywhere in the visible UI or content file.
- Don't: No Google Fonts CDN, external scripts, analytics, or external image URLs — every font and visual asset must be bundled locally in dist/.
- Don't: No source maps in production build (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No real CAD software trademarks (AutoCAD, Revit, Rhino, ArchiCAD), real architecture firms, or real landmark plans.
- Don't: No generic rounded SaaS cards, glassmorphism blur blobs, neon purple-blue gradients, or emoji icons — maintain sharp 0px–2px architectural CAD discipline.
- Don't: Never hide sections with opacity: 0 or clip-path scroll-reveal traps; every section must render visible on initial load.
- Don't: Never auto-play audio on page load; Web Audio mechanical relay sounds must remain muted until the visitor explicitly clicks the top-bar audio toggle.
- Don't: Never cause horizontal page overflow on 390×844 mobile or 1440×900 desktop viewports, and ensure zero console errors.
- Don't: No mention of any competitor products or VibeFather inside the site copy except the optional [CREDIT] footer cell.

## Motion
- All sections render immediately visible at full opacity on initial load with zero opacity:0 or clip-path scroll-reveal traps; crisp 160ms–220ms cubic-bezier(0.2, 0.8, 0.2, 1) transitions govern structural layer fade/stroke reveals, scale-plate switches, and spec exporter drawer presentation.
- CAD structural SVG layers animate stroke-dashoffset draw-ins cleanly on toggle while keeping the base structural plan permanently visible; the coordinate rulers display live hairline cursor projection ticks tracking pointer X/Y in millimeters on desktop.
- All pointer-driven animations, layer stroke transitions, and live crosshair telemetry degrade cleanly to instant static states when prefers-reduced-motion is enabled.
- Optional Web Audio API mechanical relay clicks (18ms filtered noise burst + 1.8kHz detent ping) and caliper snap ticks trigger strictly after explicit user opt-in via the top-bar Sound toggle.

## Imagery
100% bespoke code-drawn architectural CAD SVG vector plates and procedural orthographic schematics: precision cyanotype floorplans, structural column grids, foundation caissons, HVAC air-handling routing, elevation cross-section cuts, wind-load shear diagrams, north compass roses, metric scale bars, and custom isometric wireframes rendered directly in crisp 1px SVG strokes — zero stock photos and zero external image URLs.

## Tone
Exact, unsentimental, instrument-grade, and quietly authoritative — written like a senior structural engineer annotating a signed drawing plate.

---
— Prompt by VibeFather · https://vibefather.ai/t/architectural-blueprint-cad-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
