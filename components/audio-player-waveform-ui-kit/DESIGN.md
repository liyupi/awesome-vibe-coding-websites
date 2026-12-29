---
name: "Audio Player & Waveform UI Kit"
rounded: "full"
colors:
  studio_obsidian: "#0A0C10"
  braun_alabaster: "#F3F2EE"
  anodized_panel: "#141820"
  signal_amber: "#F59E0B"
  studio_mint: "#10B981"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "24px rack grid spacing, 24px player chassis internal padding."
radius: "18px player modules, 999px transport buttons and fader thumbs."
---

# Audio Player & Waveform UI Kit — Design System

## Overview
Build a deeply satisfying **8-Widget Interactive Audio Player & Waveform UI Library** for '[STUDIO_NAME]' featuring live playable Web Audio tracks for '[EPISODE_TITLE]' by '[HOST_NAME]'. Top studio bar provides Theme Switcher (`Braun Warm Light` / `Studio Dark OLED`), Accent LED Color (`Amber / Emerald / Cyan / Vermilion`), Master Volume slider, and Global Play/Stop button. Every single one of the **8 audio UI components** is wired to a shared procedural Web Audio ambient/groove/podcast synthesizer (100% self-contained, zero MP3 downloads, smooth fade-in/out on play/pause!) and renders crisp 60fps HTML5 Canvas visualizations: (1) **Scrubbable Multi-Bar Waveform Player** (click/drag anywhere on 96 animated amplitude bars with timestamp tooltip); (2) **Floating Dock Mini Transport Pill** (album art disc, play/pause morph, compact progress ring); (3) **Podcast Chapter & Speed Player** (`0.75x / 1x / 1.25x / 1.5x / 2x` pill + clickable chapter markers on timeline); (4) **5-Channel Ambient Focus Mixer** (Rain, Warm Tape, Vinyl Crackle, Soft Pad, Sub Pulse individual vertical faders wired to real procedural noise/oscillators); (5) **Live 64-Band FFT Frequency Spectrogram** (real `AnalyserNode` animated bars + peak-hold caps); (6) **Voice Note Waveform Capture Widget** (simulated live mic wave generator + playback scrub); (7) **Tactile Tape Speed & Pitch Scrub Wheel** (rotary dial modulating tempo/pitch live); (8) **Synced Lyric/Transcript Audio Card** (clicking any sentence jumps the playhead and highlights active words). Each widget includes `Inspect & Copy TSX` with clean React/Tailwind source and AI prompt.

- Audience: Podcasters, music-tech startups, AI audio apps, and creative frontend developers.
- Tone: Precision studio audio hardware meets crisp modern web UI: Dieter Rams restraint, crisp LED indicators, buttery waveform scrubbing.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Obsidian** `#0A0C10` — Dark hardware rack canvas
- **Braun Alabaster** `#F3F2EE` — Warm light tactile hardware mode
- **Anodized Panel** `#141820` — Elevated dark player chassis
- **Signal Amber** `#F59E0B` — Played waveform bars and VU peak LEDs
- **Studio Mint** `#10B981` — Active channel indicator and live pulse

## Typography
- **Display** — Space Grotesk (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 24px rack grid spacing, 24px player chassis internal padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Crisp procedural Canvas waveforms, spectrograms, geometric album cover art, and LED status dots; zero external images or MP3s.

## Shapes
- Border radius: 18px player modules, 999px transport buttons and fader thumbs. (token: `full`)

## Components
- Audio Rack Control Bar (Sticky rack top bar)
- 8 Playable Audio & Waveform Modules (2-column spacious hardware showcase grid)
- Code & Prompt Inspector Modal (Centered modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: Never auto-play audio on page load; start audio cleanly on user gesture and gracefully handle muted/suspended AudioContext.

## Motion
- 60fps Canvas bar interpolation and peak-hold decay
- Tactile spring detent on speed pills and mute switches

## Imagery
Crisp procedural Canvas waveforms, spectrograms, geometric album cover art, and LED status dots; zero external images or MP3s.

## Tone
Precision studio audio hardware meets crisp modern web UI: Dieter Rams restraint, crisp LED indicators, buttery waveform scrubbing.

---
— Prompt by VibeFather · https://vibefather.ai/t/audio-player-waveform-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
