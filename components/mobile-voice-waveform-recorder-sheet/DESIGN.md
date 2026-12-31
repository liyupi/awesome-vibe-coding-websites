---
name: "Mobile Voice Waveform Recorder Sheet"
rounded: "full"
colors:
  pure_obsidian_stage: "#07090E"
  smoked_dark_glass_sheet: "#0F141E"
  recessed_acoustic_well: "#090D16"
  tactile_rail_slate: "#151C2B"
  glacial_acoustic_cyan: "#38BDF8"
  spectral_indigo_tail: "#818CF8"
  signal_recording_crimson: "#F43F5E"
  pure_alabaster_ink: "#F8FAFC"
  instrument_silver_muted: "#94A3B8"
typography:
  recorder_header_context_slide_to_cancel_cue_status_pills_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  live_tabular_elapsed_timer_00_12_4_real_time_peak_db_meter_14_2_db_scrub_timestamp_readout_playback_speed_1_0x_and_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh flex-centered studio stage with minimum 16px outer padding on 390px mobile and generous gallery breathing room on 1440x900 desktop; standalone dark-glass voice recorder capsule scales crisply to max-w-[440px] w-full with 24px internal padding so it holds strong visual presence on desktop while fitting effortlessly on mobile."
radius: "32px outer dark-glass voice recorder sheet, 20px recessed acoustic waveform chamber, 9999px full capsule geometry for the slide-to-cancel rail, lock-up toggle, circular action orbs, and bottom-right Controls & Code corner pill."
---

# Mobile Voice Waveform Recorder Sheet — Design System

## Overview
A zero-chrome pure obsidian minimalist stage (#07090E) showcasing ONE atomic Mobile Voice Note Waveform Recorder & Slide-to-Cancel Bar component for [BRAND] ('[CHANNEL_LABEL]', waveform accent [ACCENT_HEX], max clip [MAX_DURATION]s). Centers a sleek frosted dark-glass recording capsule that opens directly in live recording mode with a 60fps 48-bar reactive frequency waveform powered by a realistic offline synthetic human voice envelope (zero mic permission prompts), live tabular elapsed timer and dB meter, interactive slide-left-to-cancel red trash morph, lock-up hands-free toggle, and pause/play pointer-scrubbable waveform preview — paired with ONE compact collapsed bottom-right Controls & Code corner pill tagged with data-vf-stage-chrome containing copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, audio UI specialists, and mobile React developers building tactile voice recording sheets with fluid gesture physics and reactive audio visualizers.
- Tone: Architectural dark-glass minimalism meets acoustic precision: smoked obsidian translucency, hairline specular rim light, electric glacial-cyan and indigo spectral bars, signal crimson discard affordance, and effortless gesture responsiveness.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#07090E` — Default zero-chrome full-viewport pitch-dark studio canvas (switchable to Porcelain Glass #FFFFFF in Controls)
- **Smoked Dark-Glass Sheet** `#0F141E` — Translucent dark-glass voice recorder capsule with backdrop blur, 1px hairline border, and crisp top specular rim
- **Recessed Acoustic Well** `#090D16` — Deep sunken 112px waveform chamber with inner top shadow and calibrated center zero-crossing line
- **Tactile Rail Slate** `#151C2B` — Slide-to-cancel gesture track, lock-up capsule housing, and secondary circular control buttons
- **Glacial Acoustic Cyan** `#38BDF8` — Primary 60fps reactive waveform bar luminance, active scrub playhead, and Send action orb (driven by [ACCENT_HEX])
- **Spectral Indigo Tail** `#818CF8` — Secondary frequency gradient harmonic partner across high-amplitude vocal peaks
- **Signal Recording Crimson** `#F43F5E` — Pulsing live recording LED, slide-left-to-cancel danger sweep, and morphing trash discard burst
- **Pure Alabaster Ink** `#F8FAFC` — Tabular elapsed timer ('00:12.4'), active header title, and primary icons (WCAG AAA contrast on dark)
- **Instrument Silver Muted** `#94A3B8` — Live dB readout ('-14.2 dB'), slide-to-cancel prompt text, and 12px–13px secondary metadata (WCAG AA compliant)

## Typography
- **Recorder header context, slide-to-cancel cue, status pills, and Controls/Code drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Live tabular elapsed timer ('00:12.4'), real-time peak dB meter ('-14.2 dB'), scrub timestamp readout, playback speed ('1.0x'), and TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh flex-centered studio stage with minimum 16px outer padding on 390px mobile and generous gallery breathing room on 1440x900 desktop; standalone dark-glass voice recorder capsule scales crisply to max-w-[440px] w-full with 24px internal padding so it holds strong visual presence on desktop while fitting effortlessly on mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn responsive 48-bar reactive waveform visualizer, glowing scrub playhead, animated trash lid discard icon, pulsing recording LED ring, and lucide-react icons. Zero external images or audio files.

## Shapes
- Border radius: 32px outer dark-glass voice recorder sheet, 20px recessed acoustic waveform chamber, 9999px full capsule geometry for the slide-to-cancel rail, lock-up toggle, circular action orbs, and bottom-right Controls & Code corner pill. (token: `full`)

## Components
- Pure Obsidian Zero-Chrome Studio Stage (min-h-[100dvh] w-full flex items-center justify-center p-4 sm:p-8 relative overflow-hidden bg-[#07090E] text-[#F8FAFC])
- Dark-Glass Voice Waveform Recorder Capsule (w-full max-w-[440px] rounded-[32px] border border-white/[0.11] bg-[#0F141E]/85 backdrop-blur-2xl p-5 sm:p-6 shadow-[0_32px_90px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.14)] relative; top telemetry row, 112px recessed acoustic chamber (rounded-[20px] bg-[#090D16] border border-white/[0.06] shadow-[inset_0_2px_10px_rgba(0,0,0,0.55)]), and 56px interactive gesture/control bar with >= 44px touch targets and generous spacing at 390px.)
- Collapsed Corner Controls & Code Pill (fixed bottom-4 right-4 z-40 with data-vf-stage-chrome attribute; compact h-10 rounded-full dark-glass pill with 1px border-white/10 and backdrop-blur-md; popover and code drawer anchor upward at bottom-16 right-4 without ever shifting the centered recorder sheet.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, page header, hero marketing title, descriptive blurb, sidebar, bottom-left attribution line, or page footer outside the centered voice recorder sheet.
- Don't: Do not request navigator.mediaDevices.getUserMedia() or show microphone permission prompts on load; drive the reactive waveform strictly via the offline synthetic human voice cadence engine.
- Don't: Do not include real messaging brand names or logos (no WhatsApp, Telegram, iMessage, Slack, Discord, WeChat) anywhere in UI copy or code.
- Don't: Do not draw a fake smartphone frame, hardware bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do not hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or calendar date anywhere in UI copy, metadata, or sample clips; use tabular clip duration timers ('00:12.4') only.
- Don't: Do not place artificial 'Demo' or 'Simulate' test buttons inside the voice recorder sheet itself; keep state-testing shortcuts strictly inside the collapsed Controls popover.
- Don't: Do not leave the Controls popover or Code drawer expanded on initial load; both must start strictly collapsed inside the bottom-right corner pill tagged with data-vf-stage-chrome.
- Don't: Do not use low-contrast micro-text smaller than 12px; keep all timers, dB values, and slide labels >= 12px with >= 4.5:1 contrast and ensure clean horizontal spacing on 390px mobile.
- Don't: Do not instantiate Web Audio AudioContext on initial page load; initialize strictly after explicit user opt-in and gesture.
- Don't: Do not load external CDN fonts, scripts, stylesheets, audio files, or remote images; bundle all Fontsource fonts locally with zero external network requests.
- Don't: Do not emit source maps in production (sourcemap: false) and do not copy src/ files into dist/.
- Don't: Do not mention VibeFather anywhere inside the voice recorder UI copy.

## Motion
- Continuous 60fps 48-bar reactive frequency waveform driven by an offline multi-syllable synthetic voice cadence envelope with smooth spring-damped bar heights and glowing peak tips
- Interactive slide-left-to-cancel gesture physics: horizontal drag smoothly shifts the mic orb, cross-fades the waveform luminance from glacial cyan to signal crimson, scales and opens the left trash-can lid at threshold, and triggers a crisp spring discard collapse
- Lock-up hands-free morph: tapping or sliding up on the Lock pill smoothly transitions the bottom bar via spring choreography from live slide-to-cancel into a 3-control locked & scrubbable playback bar (Trash, Pause/Play Preview with speed cycle, and Send)
- Direct pointer/touch scrubbing across the paused waveform chamber with a razor-sharp glowing vertical playhead line, real-time tabular scrub clock, and crisp cyan/dimmed bar playback split

## Imagery
100% code-drawn responsive 48-bar reactive waveform visualizer, glowing scrub playhead, animated trash lid discard icon, pulsing recording LED ring, and lucide-react icons. Zero external images or audio files.

## Tone
Architectural dark-glass minimalism meets acoustic precision: smoked obsidian translucency, hairline specular rim light, electric glacial-cyan and indigo spectral bars, signal crimson discard affordance, and effortless gesture responsiveness.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-voice-waveform-recorder-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
