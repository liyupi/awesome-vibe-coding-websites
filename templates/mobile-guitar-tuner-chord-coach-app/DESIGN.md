---
name: "Mobile Guitar Tuner Chord Coach App"
rounded: "full"
colors:
  anodized_carbon_chassis: "#0C0D10"
  machined_gunmetal_plate: "#15171C"
  recessed_dial_well: "#1D2027"
  signal_strobe_orange: "#FF5A1F"
  lock_in_emerald_led: "#22C55E"
  tungsten_brass_amber: "#F59E0B"
  brushed_silver_ink: "#F3F4F6"
  machined_pewter_ink: "#9CA3AF"
  beveled_seam_border: "#2A2E38"
typography:
  engraved_faceplate_headers_chord_titles: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_presets_drill_guidance: { family: "Inter", weights: [400, 500, 600] }
  pitch_hz_cent_offsets_bpm_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Tight tactile hardware density on <=640px with 14px faceplate gutters, 12px module gaps, >=44px stomp/peg touch targets, and a 68px anodized bottom tab bar. On desktop (>640px), centered two-column audio bench showcase (max-w-1160px, 48px gap) pairing the 396px x 812px framed mobile instrument and 420px scenario deck cleanly within 1440x900."
radius: "Chamfered industrial hardware geometry: 18px for gauge faceplates and fretboard panels, 12px for tactile stomp switches and chord chips, 9999px for knurled tuning pegs and LED lamps, and 36px for the unbranded desktop showcase viewport."
---

# Mobile Guitar Tuner Chord Coach App — Design System

## Overview
A mobile-first precision chromatic guitar tuner, Karplus-Strong Web Audio 6-string reference plucker, interactive chord fingering library, and tactile BPM metronome app for [BRAND]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a tactile dark studio utility with zero outer bezel and zero horizontal overflow; on desktop (>640px) it presents an unbranded industrial anodized mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Acoustic and electric guitarists, beginner learners practicing chord changes, and music-tech makers seeking studio-grade analog needle feedback, authentic code-synthesized string plucks, and zero-latency tactile controls.
- Tone: Industrial, tactile, exact, and musical—like a CNC-machined studio strobe pedal compressed into a pocket-sized dark hardware instrument.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Anodized Carbon Chassis** `#0C0D10` — Primary mobile instrument housing and matte studio workbench backdrop
- **Machined Gunmetal Plate** `#15171C` — Elevated tuner gauge faceplate, chord stage, and desktop control deck
- **Recessed Dial Well** `#1D2027` — Instrument meter wells, inactive push buttons, and fretboard backing
- **Signal Strobe Orange** `#FF5A1F` — Primary tactile accent, analog cent needle, active tuning peg, and finger dots
- **Lock-In Emerald LED** `#22C55E` — Zero-cent in-tune strobe lock glow, beat-1 LED, and mastered badges
- **Tungsten Brass Amber** `#F59E0B` — Wound string metallic sheen, A4 calibration tag, and subtle scale ticks
- **Brushed Silver Ink** `#F3F4F6` — Engraved note glyph, BPM display, and high-contrast faceplate labels
- **Machined Pewter Ink** `#9CA3AF` — Cent tick labels, frequency unit suffixes, and secondary finger hints
- **Beveled Seam Border** `#2A2E38` — Crisp 1px recessed hardware seams, panel edges, and desktop frame rim

## Typography
- **Engraved Faceplate Headers & Chord Titles** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls, Presets & Drill Guidance** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Pitch Hz, Cent Offsets & BPM Counters** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Tight tactile hardware density on <=640px with 14px faceplate gutters, 12px module gaps, >=44px stomp/peg touch targets, and a 68px anodized bottom tab bar. On desktop (>640px), centered two-column audio bench showcase (max-w-1160px, 48px gap) pairing the 396px x 812px framed mobile instrument and 420px scenario deck cleanly within 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-drawn visuals with zero external requests: a precision semi-circular SVG analog cent-meter dial with strobe LEDs, a symmetric non-trademark geometric 3+3 industrial guitar headstock SVG with vibrating strings and knurled pegs, an interactive multi-fret SVG chord fretboard diagram with numbered finger positions and barre arcs, and Lucide hardware icons.

## Shapes
- Border radius: Chamfered industrial hardware geometry: 18px for gauge faceplates and fretboard panels, 12px for tactile stomp switches and chord chips, 9999px for knurled tuning pegs and LED lamps, and 36px for the unbranded desktop showcase viewport. (token: `full`)

## Components
- Dual-Mode Responsive App Shell & Desktop Scenario Showcase (CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column bench showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) cleanly inside 1440x900.)
- Anodized Instrument Top Bar & Calibration Controls (54px sticky gunmetal top bar (#15171C) with 1px #2A2E38 beveled bottom seam and engraved micro-screw corner dots.)
- Tuner Tab — Analog Cent-Meter Needle & Karplus-Strong 6-String Headstock (Stacked hardware faceplate modules inside 14px side padding: preset strip, recessed analog gauge panel, compact offset scrubber bar, and full-width interactive 6-string headstock canvas.)
- Chords Tab — Interactive Fretboard Library, Capo Shift & Karplus-Strong Strum (Horizontal category & chord chips above a beveled fretboard inspection card, followed by capo stepper and split Strum / Mastered 48px hardware buttons.)
- Metronome Tab — Precision BPM Strobe Engine & Tap Tempo Pad (Recessed LED beat bar and oversized mono BPM counter, inline stepper controls + slider, 2-column Tap Tempo & Start/Stop tactile switches, and compact signature/sound selector rows.)
- Coach Tab — Bar-Synced Chord Transition Drill & Persistent Tab Bar (Progression selector pills, 4-tile active loop rail with mini preview fretboard, live rep counter card, Start/Stop drill stomp button, and fixed 68px anodized bottom tab bar.)

## Do's and Don'ts
- Don't: No backend, external APIs, external audio sample files (.mp3/.wav), external images, stock photos, or CDN font links; all instrument visuals and plucked guitar pitches must be 100% code-drawn and synthesized via Web Audio API locally.
- Don't: No calendar dates, month names, or years anywhere in practice history, mastery counters, or footers.
- Don't: No real guitar tuner app brands, no real guitar maker logos or trademarked headstock outlines, and no recognizable commercial smartphone hardware bezels/notches on the desktop showcase frame.
- Don't: Never render the desktop showcase frame or scenario panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- Don't: No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- Don't: No empty states on load; pre-populate the analog cent-meter gauge, 6-string headstock, 12 chord diagrams, BPM metronome, and 4 chord progression drills immediately.
- Don't: Never start Web Audio before user interaction, and always expose a visible Mute/Unmute toggle in the top instrument bar.
- Don't: Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; honor prefers-reduced-motion cleanly.
- Don't: No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

## Motion
- Spring-damped SVG analog cent-meter needle rotation (cubic-bezier(0.22, 1, 0.36, 1)) smoothly tracking detune offset and snapping to glowing #22C55E emerald lock-in within ±3 cents
- Damped transverse string vibration wave on the clicked SVG guitar string whenever plucked on the 6-string headstock or strummed on the chord fretboard
- Crisp LED strobe flash synced to the exact Web Audio metronome beat interval (emerald accent on Beat 1, signal orange on offbeats)
- Tactile mechanical press detent (active:translate-y-[1px] active:scale-[0.98]) across tuning pegs, Tap Tempo pad, and stomp buttons

## Imagery
100% original code-drawn visuals with zero external requests: a precision semi-circular SVG analog cent-meter dial with strobe LEDs, a symmetric non-trademark geometric 3+3 industrial guitar headstock SVG with vibrating strings and knurled pegs, an interactive multi-fret SVG chord fretboard diagram with numbered finger positions and barre arcs, and Lucide hardware icons.

## Tone
Industrial, tactile, exact, and musical—like a CNC-machined studio strobe pedal compressed into a pocket-sized dark hardware instrument.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-guitar-tuner-chord-coach-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
