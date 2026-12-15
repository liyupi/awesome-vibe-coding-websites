---
name: "Browser Multi-Track DAW Studio"
colors:
  console_graphite: "#111318"
  rack_anodized: "#191D26"
  bezel_steel: "#2A303E"
  meter_ivory: "#F1F5F9"
  transport_amber: "#F59E0B"
  signal_emerald: "#10B981"
typography:
  console_brand_mark_rack_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  track_labels_session_picker_menus: { family: "Inter", weights: [400, 500, 600] }
  bpm_bar_beat_step_clock_note_pitches_db_hz_readouts: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 1440x900 studio workstation: 54px hardware Transport & Live FFT Top Bar, top 38% Multi-Track Arrangement & Clip Matrix (6 color-coded tracks with Mute/Solo/Volume & 4-bar MIDI mini-clips), bottom 62% Split Deck (left 68%: Precision Piano Roll / Drum Grid + Velocity Lane for the selected track; right 32%: Tabbed Selected Synth Patch Rack & Full 6-Channel Mixer Console). Mobile 390x844 cleanly stacks Transport + Track Selector + scrollable Piano Roll / Mixer tabs."
radius: "Audio hardware discipline: 2px MIDI note blocks & meters, 4px fader tracks & transport keys, 999px rotary knobs & LED indicators."
---

# Browser Multi-Track DAW Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Console Graphite** `#111318` — Primary studio shell and piano roll backdrop
- **Rack Anodized** `#191D26` — Track headers, mixer strips, and synth modules
- **Bezel Steel** `#2A303E` — 1px gridlines, bar beat dividers, and fader slots
- **Meter Ivory** `#F1F5F9` — Transport readouts, track names, and sharp UI copy
- **Transport Amber** `#F59E0B` — Playhead cursor, active beats, and primary synth accent
- **Signal Emerald** `#10B981` — Nominal VU levels, active clips, and audio-ready status

## Typography
- **Console brand mark & rack headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Track labels, session picker & menus** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **BPM, bar:beat:step clock, note pitches, dB & Hz readouts** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-bleed 1440x900 studio workstation: 54px hardware Transport & Live FFT Top Bar, top 38% Multi-Track Arrangement & Clip Matrix (6 color-coded tracks with Mute/Solo/Volume & 4-bar MIDI mini-clips), bottom 62% Split Deck (left 68%: Precision Piano Roll / Drum Grid + Velocity Lane for the selected track; right 32%: Tabbed Selected Synth Patch Rack & Full 6-Channel Mixer Console). Mobile 390x844 cleanly stacks Transport + Track Selector + scrollable Piano Roll / Mixer tabs.
- Radius: Audio hardware discipline: 2px MIDI note blocks & meters, 4px fader tracks & transport keys, 999px rotary knobs & LED indicators.

## Motion
- Sample-accurate 60fps glowing playhead sweep synchronized across Arrangement Timeline and Piano Roll.
- Live Canvas2D FFT spectrum bars and peak-hold stereo VU meters pulsing with actual Web Audio synthesis.
- Smooth rotary knob dial tracking and note audition flash on click.

## Imagery
100% procedural Canvas2D/SVG piano roll, MIDI clip waveforms, rotary hardware dials, and real-time audio spectrum analyzers.

## Tone
Tactile studio hardware meets Scandinavian audio precision: disciplined dark contrast, warm phosphor accents, crisp rhythmic clarity.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-multi-track-daw-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
