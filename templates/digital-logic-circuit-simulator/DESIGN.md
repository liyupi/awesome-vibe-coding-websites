---
name: "Digital Logic Circuit Simulator"
colors:
  lab_slate_obsidian: "#0B0F14"
  instrument_chassis: "#131922"
  phosphor_emerald: "#10B981"
  clock_amber: "#F59E0B"
  crisp_lab_white: "#F1F5F9"
  low_signal_slate: "#334155"
typography:
  brand_wordmark_circuit_preset_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  component_library_categories_explanatory_notes: { family: "Inter", weights: [400, 500, 600] }
  pin_labels_truth_tables_hex_readouts_hz_clock_netlist_stats: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Precision hardware workbench at 1440x900: 52px top simulation bar (Brand, 6 Circuit Presets dropdown, Run/Pause + Single-Step Clock + Hz slider, Undo/Redo, Export SVG/PNG/JSON), left 220px Component Library palette, central schematic canvas occupying top ~66% of main column with a docked 170px Multi-Channel Logic Analyzer oscilloscope directly underneath, right 285px Inspector & Auto Truth Table panel. On mobile (390x844), interactive schematic viewport on top (44vh) with quick Run/Step/Toggle controls and tabbed Components / Timing Scope / Truth Table panels below."
radius: "Lab hardware crispness: 4px IC blocks & inputs, 6px toolbar keys, 8px waveform chassis."
---

# Digital Logic Circuit Simulator — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Lab Slate Obsidian** `#0B0F14` — Primary dot-grid schematic canvas and oscilloscope background
- **Instrument Chassis** `#131922` — Component library rail, header, and truth-table inspector
- **Phosphor Emerald** `#10B981` — Active HIGH (1) signal wires, lit LEDs, and live waveform traces
- **Clock Amber** `#F59E0B` — Master clock pulses, 7-segment active segments, and probe tags
- **Crisp Lab White** `#F1F5F9` — Gate outlines, pin labels, and monospace truth-table headings
- **Low Signal Slate** `#334155` — LOW (0) wires, subtle dot-grid markers, and hairline dividers

## Typography
- **Brand wordmark & circuit preset titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Component library categories & explanatory notes** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Pin labels, truth tables, hex readouts, Hz clock & netlist stats** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Precision hardware workbench at 1440x900: 52px top simulation bar (Brand, 6 Circuit Presets dropdown, Run/Pause + Single-Step Clock + Hz slider, Undo/Redo, Export SVG/PNG/JSON), left 220px Component Library palette, central schematic canvas occupying top ~66% of main column with a docked 170px Multi-Channel Logic Analyzer oscilloscope directly underneath, right 285px Inspector & Auto Truth Table panel. On mobile (390x844), interactive schematic viewport on top (44vh) with quick Run/Step/Toggle controls and tabbed Components / Timing Scope / Truth Table panels below.
- Radius: Lab hardware crispness: 4px IC blocks & inputs, 6px toolbar keys, 8px waveform chassis.

## Motion
- Real-time luminous signal propagation along orthogonal traces on every clock edge or switch toggle.
- Continuous smooth scrolling digital square-wave traces inside the Multi-Channel Logic Analyzer Canvas.
- Crisp visual snap rings when hovering over input/output pin terminals during wiring.

## Imagery
100% vector ANSI/IEEE logic gates, glowing 7-segment hex displays, live wire traces, and Canvas2D oscilloscope timing diagrams.

## Tone
Laboratory oscilloscope precision, tactile hardware engineering craft, luminous dark-bench clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/digital-logic-circuit-simulator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
