---
name: "Mobile Metronome & Practice Log App"
rounded: "full"
colors:
  anodized_obsidian_chassis: "#0B0D11"
  machined_graphite_panel: "#141820"
  knurled_steel_bevel: "#252D3D"
  matte_chalk_ink: "#F3F5F8"
  brushed_titanium_muted: "#8B95A8"
  signal_amber_pulse: "#FF9F1C"
  oscilloscope_cyan: "#22D3EE"
  downbeat_crimson_flash: "#F43F5E"
typography:
  app_headings_drill_titles_and_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_helper_captions_and_filter_pills: { family: "Inter", weights: [400, 500, 600] }
  large_bpm_readout_time_signatures_step_counters_ramp_telemetry_and_chart_numbers: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Tight, disciplined 4px industrial grid inside the 390px mobile viewport: 16px screen horizontal gutters, 12px module gaps, 14px internal card padding, machined 2px recessed bottom shadows on pressable keys, and >=44px touch targets on every BPM button, beat pad, tap-tempo pad, and bottom tab. On desktop (>640px), balanced 40px viewport padding separating a 410px dark telemetry rail and a 390px minimalist architectural mobile shell by 52px."
radius: "20px on hardware module cards, 12px on sequencer step pads and meter pills, 9999px on transport buttons and subdivision chips, 16px on practice chart bars and quick-log drawers, and 36px clean outer radius on the desktop mobile showcase shell."
---

# Mobile Metronome & Practice Log App — Design System

## Overview
Build [BRAND], a mobile-first musician precision tap-tempo metronome, polyrhythm subdivision trainer, BPM speed-ramp drill console, and daily instrument practice log for [INSTRUMENT] in [SESSION_STUDIO] (defaulting to [DEFAULT_BPM] BPM and a [DAILY_GOAL_MIN] daily goal). At viewports <=640px it runs edge-to-edge as a native dark mobile shell with zero outer chrome; at desktop viewports (>640px) it presents a clean minimalist architectural mobile showcase shell paired with a synchronized industrial telemetry overview rail. Core workflows include a real Web Audio API lookahead accented beat sequencer (3/4, 4/4, 5/8, 7/8) with a glowing SVG beat-pulse ring and tap-tempo pad, a dual-orbit polyrhythm trainer, an auto-incrementing BPM speed-ramp trainer, and an interactive weekly practice streak & session log persisted to localStorage with zero external network requests.

- Audience: Instrumentalists, session guitarists, drummers, music students, and indie developers crafting tactile audio-driven mobile web apps.
- Tone: Precise, machined, industrial, studio-grade, and focused like a matte-anodized pocket hardware rhythm unit.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Obsidian Chassis** `#0B0D11` — Primary industrial dark canvas for the mobile shell and desktop studio backdrop
- **Machined Graphite Panel** `#141820` — Elevated hardware module cards, sequencer pads, and bottom tab bar surface
- **Knurled Steel Bevel** `#252D3D` — Precision 1px hardware seams, dial tick hairlines, recessed button rims, and architectural showcase frame
- **Matte Chalk Ink** `#F3F5F8` — High-contrast tabular BPM numerals, primary headings, and active control icons
- **Brushed Titanium Muted** `#8B95A8` — Secondary labels, tempo markings, bar counters, and inactive tab icons
- **Signal Amber Pulse** `#FF9F1C` — Primary luminous accent for the glowing beat-pulse ring, accented beat LEDs, active CTA switches, and speed-ramp curve
- **Oscilloscope Cyan** `#22D3EE` — Secondary instrument accent for polyrhythm counter-layer orbit, subdivision LEDs, and completed practice streak bars
- **Downbeat Crimson Flash** `#F43F5E` — Peak downbeat-1 flash indicator, active recording/stop accent, and high-accent beat pads

## Typography
- **App headings, drill titles, and section labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, helper captions, and filter pills** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Large BPM readout, time signatures, step counters, ramp telemetry, and chart numbers** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Tight, disciplined 4px industrial grid inside the 390px mobile viewport: 16px screen horizontal gutters, 12px module gaps, 14px internal card padding, machined 2px recessed bottom shadows on pressable keys, and >=44px touch targets on every BPM button, beat pad, tap-tempo pad, and bottom tab. On desktop (>640px), balanced 40px viewport padding separating a 410px dark telemetry rail and a 390px minimalist architectural mobile shell by 52px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn industrial vector instruments and Lucide iconography with zero external image requests. Includes a bespoke circular machined SVG beat-pulse dial with 60 precision radial ticks, a dual-orbit SVG polyrhythm geometry wheel connecting hit nodes into amber/cyan polygons, an SVG step-ladder BPM speed-ramp progression chart, and a crisp 7-day SVG practice minutes bar chart with target dashed line.

## Shapes
- Border radius: 20px on hardware module cards, 12px on sequencer step pads and meter pills, 9999px on transport buttons and subdivision chips, 16px on practice chart bars and quick-log drawers, and 36px clean outer radius on the desktop mobile showcase shell. (token: `full`)

## Components
- Responsive Mobile Shell & Desktop Hardware Showcase (Mobile <=640px: full-viewport flex column with 56px sticky top instrument bar, scrollable main workspace, and fixed 66px 4-tab bottom hardware navigation bar. Desktop >640px: centered max-w-[980px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 comfortably inside 1440x900.)
- Instrument Status Top Bar (Sticky header (bg-[#0B0D11]/92 backdrop-blur-md border-b border-[#252D3D]) with 16px horizontal padding and >=44px icon tap target.)
- Precision Tap-Tempo Metronome & Accented Sequencer (#/pulse) (Single-column stacked hardware modules inside the 390px shell with 12px vertical rhythm, zero horizontal overflow, and crisp tactile 2px recessed bottom shadows on keys.)
- Dual-Orbit Polyrhythm Subdivision Trainer (#/poly) (Centered dark machined wheel module above a clean 2-column Primary/Counter voice control deck and horizontal preset strip.)
- Automated BPM Speed-Ramp Drill Trainer (#/ramp) (Top oscilloscope-style ramp staircase card, followed by preset pills, 2x2 parameter stepper grid, and full-width amber action bar.)
- Daily Practice Streak & Session Log Chart (#/log) (3-column KPI strip, compact SVG bar chart card (160px tall), quick-log trigger button, and stacked session log rows with monospace BPM/meter pills.)

## Do's and Don'ts
- Don't: Do NOT include any real musical instrument brand names, DAW names, commercial metronome app trademarks, or recognizable patented hardware synthesizer silhouettes; keep [BRAND] and every drill preset 100% fictional.
- Don't: Do NOT make any external network requests, external audio file downloads (.mp3/.wav), CDN font loads, remote image URLs, or backend API calls; synthesize all metronome and polyrhythm clicks locally via Web Audio API and persist state in localStorage.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or hardware brand mark on the desktop showcase container; use a clean minimalist architectural viewport shell on desktop (>640px) and render 100% edge-to-edge with zero outer frame at <=640px.
- Don't: Do NOT display any calendar years (no 2024/2025/2026/2027), full calendar dates, or copyright years anywhere in the app or practice log (use only Mon–Sun and relative labels like 'Today', 'Yesterday', '2 days ago', '12-day streak').
- Don't: Do NOT auto-play Web Audio on page load before a user gesture; always wait for user interaction and keep a visible mute/unmute button in the header.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT mention VibeFather anywhere inside the app other than the optional [CREDIT] attribution.

## Motion
- Every beat click triggers a crisp 160ms radial glow expansion on the SVG beat-pulse ring (Crimson/Amber peak on Beat 1, Amber on regular beats, Cyan micro-blip on subdivisions).
- Pressing machined sequencer pads, Tap Tempo, or BPM steppers delivers a tactile 1.5px translateY detent with recessed shadow compression in 110ms.
- On the Polyrhythm tab, dual concentric SVG phase playheads sweep smoothly at 60fps in sync with the Web Audio engine, flashing geometric polygon vertices on every primary and secondary hit.
- Switching tabs cross-fades panels cleanly in 180ms cubic-bezier(0.22, 1, 0.36, 1) with zero layout shift.
- All visual pulse animations and continuous sweeps honor prefers-reduced-motion: reduce with clean instant state highlighting.

## Imagery
100% pure code-drawn industrial vector instruments and Lucide iconography with zero external image requests. Includes a bespoke circular machined SVG beat-pulse dial with 60 precision radial ticks, a dual-orbit SVG polyrhythm geometry wheel connecting hit nodes into amber/cyan polygons, an SVG step-ladder BPM speed-ramp progression chart, and a crisp 7-day SVG practice minutes bar chart with target dashed line.

## Tone
Precise, machined, industrial, studio-grade, and focused like a matte-anodized pocket hardware rhythm unit.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-metronome-practice-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
