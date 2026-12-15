---
name: "3D CNC G-Code Toolpath Simulator"
colors:
  machine_bed_dark: "#0C0F14"
  gunmetal_panel: "#151A23"
  machined_steel: "#263041"
  dro_white: "#F1F5F9"
  feed_cyan: "#22D3EE"
  rapid_amber: "#F59E0B"
typography:
  brand_mark_machine_mode_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_controls_presets_setup_sheet_copy: { family: "Inter", weights: [400, 500, 600] }
  g_code_console_xyz_dro_readouts_rpm_feedrate_cycle_times: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 1440x900 CAM workbench: 48px top program bar, 320px left Syntax-Highlighted Editable G-Code Console, central Three.js 3D Toolpath Viewport docked above a 68px dual Segment & Z-Layer Transport Scrubber, and 286px right Live XYZ DRO Readout, Display Toggles & Machining Cycle Telemetry rail. Mobile 390x844 stacks a bold 46vh 3D viewport + transport scrubber above tabbed DRO, G-Code, and Telemetry panels."
radius: "Industrial CAM rigor: 2px DRO displays & code editors, 4px controls, 999px camera & color-mode pills."
---

# 3D CNC G-Code Toolpath Simulator — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Machine Bed Dark** `#0C0F14` — 3D CAM viewport backdrop
- **Gunmetal Panel** `#151A23` — G-code editor, DRO console, and transport deck
- **Machined Steel** `#263041` — 1px bezels, line-number gutters, and slider tracks
- **DRO White** `#F1F5F9` — XYZ digital readout coordinates and headings
- **Feed Cyan** `#22D3EE` — Linear cutting passes and active spindle progress
- **Rapid Amber** `#F59E0B` — Rapid positioning moves, warnings, and primary Play CTA

## Typography
- **Brand mark & machine mode headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Inspector controls, presets & setup sheet copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **G-code console, XYZ DRO readouts, RPM, feedrate & cycle times** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-bleed 1440x900 CAM workbench: 48px top program bar, 320px left Syntax-Highlighted Editable G-Code Console, central Three.js 3D Toolpath Viewport docked above a 68px dual Segment & Z-Layer Transport Scrubber, and 286px right Live XYZ DRO Readout, Display Toggles & Machining Cycle Telemetry rail. Mobile 390x844 stacks a bold 46vh 3D viewport + transport scrubber above tabbed DRO, G-Code, and Telemetry panels.
- Radius: Industrial CAM rigor: 2px DRO displays & code editors, 4px controls, 999px camera & color-mode pills.

## Motion
- Smooth 60fps interpolated 3D spindle traversal along linear and helical arc segments with rotating fluted tool.
- Instant live toolpath geometry regeneration on any G-code edit.
- Smooth camera glides between Isometric, Top XY, Front XZ, and Side YZ machining views.

## Imagery
100% procedural Three.js 3D CNC toolpaths, translucent billet stock, spinning fluted endmill, and digital DRO console.

## Tone
Machined industrial precision: high-contrast dark optical viewport, crisp DRO digital readouts, zero bloat.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-cnc-g-code-toolpath-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
