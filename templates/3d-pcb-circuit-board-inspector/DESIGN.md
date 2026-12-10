---
name: "3D PCB Circuit Board Inspector"
colors:
  esd_matte_obsidian: "#080B10"
  bench_slate: "#111620"
  silkscreen_white: "#EEF2F7"
  immersion_gold: "#F5C451"
  signal_cyan: "#38BDF8"
  copper_plane: "#E07A5F"
  classic_solder_emerald: "#0C3B2E"
  bench_hairline: "#1F2837"
typography:
  hardware_wordmark_board_model_section_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  clean_inspector_labels_component_descriptions: { family: "Inter", weights: [400, 500, 600] }
  refdes_u1_j1_temperatures_wattage_impedance_bom_usd: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Crisp 1440x900 desktop hardware inspection workbench (zero vertical clipping or overflow): 54px top engineering header, expansive central 3D PCB stage (~66% width) alongside a precision 400px right Stackup / Thermal / BOM Inspector console. Adapts cleanly on mobile (390x844) with a prominent top 3D PCB stage above tabbed Stackup / Component / BOM panels."
radius: "Precision hardware bench radii: 12px stage & inspector cards, 8px mode switches, 999px solder-mask swatches."
---

# 3D PCB Circuit Board Inspector — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **ESD Matte Obsidian** `#080B10` — Primary dark hardware bench canvas
- **Bench Slate** `#111620` — Docked component inspector, stackup controls, and BOM panel
- **Silkscreen White** `#EEF2F7` — Primary display titles, PCB silkscreen markings, and crisp telemetry
- **Immersion Gold** `#F5C451` — ENIG copper pads, trace highlights, active component glow, and primary CTA
- **Signal Cyan** `#38BDF8` — Animated data-bus trace pulses, pinout telemetry, and active layer pills
- **Copper Plane** `#E07A5F` — Internal power/ground copper layers and thermal hotspot mid-range
- **Classic Solder Emerald** `#0C3B2E` — Default deep translucent solder-mask PCB surface
- **Bench Hairline** `#1F2837` — 1px precision console dividers and datasheet table borders

## Typography
- **Hardware wordmark, board model & section headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Clean inspector labels & component descriptions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **RefDes (U1/J1), temperatures, wattage, impedance & BOM USD** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Crisp 1440x900 desktop hardware inspection workbench (zero vertical clipping or overflow): 54px top engineering header, expansive central 3D PCB stage (~66% width) alongside a precision 400px right Stackup / Thermal / BOM Inspector console. Adapts cleanly on mobile (390x844) with a prominent top 3D PCB stage above tabbed Stackup / Component / BOM panels.
- Radius: Precision hardware bench radii: 12px stage & inspector cards, 8px mode switches, 999px solder-mask swatches.

## Motion
- Smooth damped 3D orbit with animated camera flights ('Isometric Hero', 'Top Silkscreen', 'Bottom Copper', 'Side Stackup').
- Silky vertical layer separation as the user drags the 0-100% 4-Layer Stackup Explode slider, revealing internal L2 Ground and L3 Power copper planes and via barrels between FR-4 cores.
- Subtle luminous cyan/gold data packets traveling smoothly along key high-speed PCB differential traces, plus real-time thermal glow response when scrubbing Compute Load (W), with full prefers-reduced-motion compliance.

## Imagery
100% procedural Three.js 4-layer circuit board with chamfered FR-4 edges, metallic plated gold mounting holes, sculpted dark epoxy QFN packages with laser-etched pin-1 dots and gull-wing/pad metallic leads, stainless-steel USB-C shell, brushed aluminum RF shield can, copper-wound power inductors, tiny ceramic capacitors/resistors, animated trace signal glow, and live infrared thermal overlay.

## Tone
Precision hardware engineering — dark ESD bench elegance, surgical telemetry, luminous gold/copper craft, zero sci-fi clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-pcb-circuit-board-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
