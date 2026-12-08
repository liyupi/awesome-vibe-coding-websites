---
name: "Parametric Audio EQ & FFT Spectrum"
colors:
  anodized_studio_graphite: "#0F1216"
  rack_module_charcoal: "#171C23"
  spectrum_phosphor_teal: "#2DD4BF"
  bell_curve_amber: "#F59E0B"
  peak_clip_vermilion: "#F43F5E"
  console_silk_screen: "#2A323D"
typography:
  hardware_labels_preset_names_transport_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  hz_khz_db_gain_q_factor_lufs_dbfs_metering: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Single-screen mastering rack fitting full-width FFT analyzer + 5-band channel strip cleanly at 1440x900 desktop; responsive stacked controls on 390x844 mobile."
radius: "Crisp 8px rack panels, 6px backlit hardware buttons, and circular 999px draggable EQ nodes."
---

# Parametric Audio EQ & FFT Spectrum — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Anodized Studio Graphite** `#0F1216` — Primary mastering console hardware chassis
- **Rack Module Charcoal** `#171C23` — EQ analyzer frame, band parameter cards, and metering tray
- **Spectrum Phosphor Teal** `#2DD4BF` — Live Post-EQ FFT spectrum fill and active playback glow
- **Bell-Curve Amber** `#F59E0B` — Composite EQ transfer curve line and active selected band highlight
- **Peak-Clip Vermilion** `#F43F5E` — Bypass active warning, band solo badge, and >0 dBFS peak LEDs
- **Console Silk Screen** `#2A323D` — 1px logarithmic grid lines and module bezels

## Typography
- **Hardware labels, preset names & transport controls** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Hz / kHz, ±dB gain, Q factor, LUFS / dBFS metering** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Single-screen mastering rack fitting full-width FFT analyzer + 5-band channel strip cleanly at 1440x900 desktop; responsive stacked controls on 390x844 mobile.
- Radius: Crisp 8px rack panels, 6px backlit hardware buttons, and circular 999px draggable EQ nodes.

## Motion
- Silky 60fps Canvas FFT spectrum analyzer + peak-hold trace + stereo L/R VU output meter bars reacting live to audio output
- Direct drag-and-drop node movement with immediate visual transfer-curve redraw and zero audio zipper noise (`setTargetAtTime`)

## Imagery
Pure precision dark-console vector/Canvas audio visualization (zero external images).

## Tone
Precision studio hardware console — brushed dark anodized graphite, phosphor-crisp frequency readouts, subtle glowing transfer curves, and zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/parametric-audio-eq-fft-spectrum · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
