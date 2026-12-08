---
name: "Tactile Pomodoro Focus Timer Desk"
colors:
  studio_desk_linen: "#E4E0D6"
  ceramic_putty: "#F3F0E8"
  anodized_charcoal: "#1C1D20"
  signal_tangerine: "#FF5722"
  phosphor_sage: "#2E7D32"
  warm_brass: "#B08D57"
  graphite_hairline: "#CFC9BC"
typography:
  chassis_wordmark_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  task_list_items_ui_hints: { family: "Inter", weights: [400, 500, 600] }
  large_countdown_clock_engraved_scale_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Centered tactile workbench layout (max-w-[1160px]) pairing the Primary Rotary Hardware Module (left 7 cols) with the Ambient Soundscape Mixer + Session Queue & Focus Ring rack (right 5 cols) on desktop; clean stacked modules on 390x844 mobile."
radius: "Precision industrial moldings: 20px outer hardware chassis shell, 12px recessed sub-modules, 6px tactile keycaps, and perfectly circular rotary dial."
---

# Tactile Pomodoro Focus Timer Desk — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Studio Desk Linen** `#E4E0D6` — Outer calm workbench background surface
- **Ceramic Putty** `#F3F0E8` — Primary molded hardware chassis surface with subtle bevel shadows
- **Anodized Charcoal** `#1C1D20` — Recessed timer display readout bezel, tactile knobs, and primary ink
- **Signal Tangerine** `#FF5722` — Signature industrial accent: rotary dial pointer needle, Start/Pause primary key, active progress arc
- **Phosphor Sage** `#2E7D32` — LED running indicator, completed sprint dots, and ambient sound active ticks
- **Warm Brass** `#B08D57` — Subtle metallic knurling accents and secondary ring markers
- **Graphite Hairline** `#CFC9BC` — Molded panel seams, engraved tick grooves, and hairline dividers

## Typography
- **Chassis wordmark & section labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Task list items & UI hints** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Large countdown clock, engraved scale & telemetry** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Spacing & shape
- Spacing: Centered tactile workbench layout (max-w-[1160px]) pairing the Primary Rotary Hardware Module (left 7 cols) with the Ambient Soundscape Mixer + Session Queue & Focus Ring rack (right 5 cols) on desktop; clean stacked modules on 390x844 mobile.
- Radius: Precision industrial moldings: 20px outer hardware chassis shell, 12px recessed sub-modules, 6px tactile keycaps, and perfectly circular rotary dial.

## Motion
- Crisp physical key-press depression (translateY(2px) + shadow compression) on every tactile switch and button
- Smooth pointer-drag rotation on the SVG Rotary Focus Dial snapping to 5-minute detents with synchronized Web Audio micro-tick clicks
- All animated arcs and spring transitions respect prefers-reduced-motion cleanly

## Imagery
Sculptural CSS + SVG industrial hardware rendering: knurled aluminum rotary timer dial with 60 precision radial tick marks, Signal Tangerine pointer indicator, recessed LED matrix status strip, and vertical slotted studio fader tracks — zero external images.

## Tone
Calm, deliberate, tactile, Braun-inspired clarity — every switch has clear physical affordance and zero digital clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-pomodoro-focus-timer-desk · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
