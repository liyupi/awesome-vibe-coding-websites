---
name: "Tactile Polyrhythm Metronome Trainer Lab"
colors:
  brushed_silver_aluminum: "#E7E5DF"
  warm_cream_instrument_dial: "#FAF8F2"
  matte_graphite: "#1C1E22"
  signal_orange: "#F95724"
  electric_cobalt: "#2563EB"
  machined_bezel_shadow: "#C8C4BA"
typography:
  instrument_nameplate_giant_bpm_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_engraving_labels_preset_buttons: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  millisecond_intervals_ratio_notation_bar_counters: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Centered tactile desktop hardware console fitting cleanly inside 1440x900 desktop with generous brushed-aluminum bevel margins (Left: Concentric Polyrhythm Clock Dial + Linear Phase Timeline; Right: Rotary BPM Encoder + Layer A/B Voice & Step Accent Bays + Speed Ramp); cleanly stacked instrument cards on 390x844 mobile."
radius: "Precision 16px outer anodized chassis, circular 360px recessed clock well, circular rotary BPM encoder, and 6px mechanical chiclet keycaps."
---

# Tactile Polyrhythm Metronome Trainer Lab — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Brushed Silver Aluminum** `#E7E5DF` — Primary machined industrial desktop chassis surface
- **Warm Cream Instrument Dial** `#FAF8F2` — Recessed geometric polyrhythm clock face and LCD readout window
- **Matte Graphite** `#1C1E22` — Tactile transport buttons, rotary dial core, and engraved typography
- **Signal Orange** `#F95724` — Primary Layer A outer polygon/nodes, Start/Stop LED, and accent beats
- **Electric Cobalt** `#2563EB` — Secondary Layer B inner polygon/nodes and counter-rhythm LED pulses
- **Machined Bezel Shadow** `#C8C4BA` — Crisp 1px recessed panel seams and scale tick marks

## Typography
- **Instrument nameplate & giant BPM numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Control engraving labels & preset buttons** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.
- **Millisecond intervals, ratio notation, bar counters** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Centered tactile desktop hardware console fitting cleanly inside 1440x900 desktop with generous brushed-aluminum bevel margins (Left: Concentric Polyrhythm Clock Dial + Linear Phase Timeline; Right: Rotary BPM Encoder + Layer A/B Voice & Step Accent Bays + Speed Ramp); cleanly stacked instrument cards on 390x844 mobile.
- Radius: Precision 16px outer anodized chassis, circular 360px recessed clock well, circular rotary BPM encoder, and 6px mechanical chiclet keycaps.

## Motion
- Silky 60fps requestAnimationFrame sweeping clock hand synchronized tightly with AudioContext.currentTime
- Crisp pulse-ring expansion on each polygon vertex beat hit (subtle static glow under prefers-reduced-motion)

## Imagery
Custom geometric SVG dual-ring horological polyrhythm dial (inscribed polygons connecting Layer A Signal Orange vertices and Layer B Electric Cobalt vertices, radial tick bezel, sweeping phase needle) plus machined CSS/SVG rotary BPM dial.

## Tone
Mid-century German industrial horology — brushed aluminum, recessed tactile detents, crisp mechanical clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
