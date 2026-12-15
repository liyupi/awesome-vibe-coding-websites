---
name: "3D Floorplan & Interior Studio"
colors:
  drafting_vellum: "#F5F2EB"
  warm_linen_panel: "#EDE8DE"
  architectural_ink: "#181715"
  studio_bronze: "#A06B3B"
  blueprint_slate: "#2A4359"
  hairline_stone: "#D6CFC1"
typography:
  studio_wordmark_preset_names_print_spec_headings: { family: "Cormorant Garamond", weights: [500, 600] }
  catalog_ui_inspector_controls_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  millimeter_dimensions_solar_azimuth_m_area_bom_pricing: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 1440x900 desktop architectural workbench: 52px top studio bar, left 260px Furniture & Material Catalog, central synchronized Split 2D/3D viewport (defaulting to dramatic sunlit 3D Cutaway + live 2D mini-blueprint or 50/50 split), right 290px Selected Element + Solar + Live Area/BOM Inspector. On mobile (390x844), intentional stacked layout with prominent 46vh 3D/2D canvas toggle on top and tabbed Catalog / Inspector / BOM drawer below."
radius: "Architectural restraint: 2px CAD canvases, 6px toolbar buttons & catalog cards, 999px view-mode & camera pills."
---

# 3D Floorplan & Interior Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Drafting Vellum** `#F5F2EB` — Primary sunlit workspace and 2D blueprint canvas background
- **Warm Linen Panel** `#EDE8DE` — Sidebars, catalog cards, and subtle elevated tool rails
- **Architectural Ink** `#181715` — Primary headings, structural wall strokes, and crisp high-contrast labels
- **Studio Bronze** `#A06B3B` — Active selection handles, solar arc indicator, and primary action accent
- **Blueprint Slate** `#2A4359` — Dimension callouts, structural grid markers, and secondary CAD badges
- **Hairline Stone** `#D6CFC1` — 1px architectural rules, toolbar dividers, and panel frames

## Typography
- **Studio wordmark, preset names & print spec headings** — Cormorant Garamond (OFL), weights 500/600. Self-host the font files.
- **Catalog UI, inspector controls & buttons** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Millimeter dimensions, solar azimuth, m² area & BOM pricing** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-bleed 1440x900 desktop architectural workbench: 52px top studio bar, left 260px Furniture & Material Catalog, central synchronized Split 2D/3D viewport (defaulting to dramatic sunlit 3D Cutaway + live 2D mini-blueprint or 50/50 split), right 290px Selected Element + Solar + Live Area/BOM Inspector. On mobile (390x844), intentional stacked layout with prominent 46vh 3D/2D canvas toggle on top and tabbed Catalog / Inspector / BOM drawer below.
- Radius: Architectural restraint: 2px CAD canvases, 6px toolbar buttons & catalog cards, 999px view-mode & camera pills.

## Motion
- Smooth damped Three.js camera glide between Isometric Cutaway, Eye-Level Walkthrough, and Top Elevation views.
- Real-time 60fps directional sunlight & soft shadow sweep across walls and furniture as users scrub the Solar Hour slider.
- Crisp magnetic snap feedback when dragging furniture items across the 0.1m blueprint grid.

## Imagery
100% procedural Three.js architectural geometry, code-generated PBR wood/stone/concrete textures, and vector architectural blueprint linework.

## Tone
Architectural clarity, calm drafting-table precision, warm tactile materiality, zero SaaS fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-floorplan-interior-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
