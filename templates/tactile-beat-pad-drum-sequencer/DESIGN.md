---
name: "Tactile Beat Pad Drum Sequencer"
colors:
  chassis_warm: "#E8E5DF"
  deck_recess: "#D8D4CC"
  obsidian_display: "#141619"
  keycap_graphite: "#2A2D32"
  signal_orange: "#F05A28"
  amber_glow: "#F59E0B"
  phosphor_mint: "#34D399"
typography:
  chassis_wordmark_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  silkscreen_badges_bpm_step_numbers_oled_hud: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "Compact desktop hardware chassis filling the 1440x900 viewport cleanly with zero wasted scroll, precision machined bevel shadows, 4-beat grouping gaps across the 16 steps, and clean responsive scroll/stack layout on 390px mobile."
radius: "16px outer milled enclosure, 8px inset OLED screen, 6px tactile beveled rubber pads, circular rotary dials."
---

# Tactile Beat Pad Drum Sequencer — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **chassis-warm** `#E8E5DF` — Machined matte warm-gray aluminum enclosure
- **deck-recess** `#D8D4CC` — Recessed sequencer well & control panel
- **obsidian-display** `#141619` — OLED oscilloscope & BPM telemetry screen
- **keycap-graphite** `#2A2D32` — Inactive tactile rubber step pads
- **signal-orange** `#F05A28` — Active beat pads, Play trigger, and playhead LED
- **amber-glow** `#F59E0B` — Accent beats, chord steps, and peak meters
- **phosphor-mint** `#34D399` — Real-time OLED waveform oscilloscope trace

## Typography
- **Chassis wordmark & section labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Silkscreen badges, BPM, step numbers & OLED HUD** — JetBrains Mono (OFL), weights 400/500/700. Self-host the font files.

## Spacing & shape
- Spacing: Compact desktop hardware chassis filling the 1440x900 viewport cleanly with zero wasted scroll, precision machined bevel shadows, 4-beat grouping gaps across the 16 steps, and clean responsive scroll/stack layout on 390px mobile.
- Radius: 16px outer milled enclosure, 8px inset OLED screen, 6px tactile beveled rubber pads, circular rotary dials.

## Motion
- Physical downward key press travel (translateY 2px + inset shadow compression) on every pad and transport key
- 60fps smooth Web Audio AnalyserNode oscilloscope waveform & RMS level meter on OLED Canvas
- Crisp lookahead-scheduled step playhead LED sweep synchronized precisely to Web Audio AudioContext.currentTime

## Imagery
Pure industrial hardware rendered with CSS machined gradients, recessed bevel shadows, SVG rotary dial indicators, perforated speaker grille pattern, and live HTML5 Canvas OLED oscilloscope. Zero external photos or audio files.

## Tone
Precision industrial audio hardware—concise silkscreened technical labels, crisp monospace readouts, and zero filler marketing paragraphs.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-beat-pad-drum-sequencer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
