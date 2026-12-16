---
name: "Broadcast Lower-Third HUD Studio"
colors:
  control_room_black: "#0B0D12"
  switcher_graphite: "#151922"
  on_air_tally_red: "#EF4444"
  preview_bus_emerald: "#10B981"
  broadcast_cyan: "#38BDF8"
  monitor_white: "#F8FAFC"
typography:
  bold_broadcast_display_lower_thirds_and_chapter_slates: { family: "Space Grotesk", weights: [500, 600, 700] }
  copy_editor_forms_switcher_labels_and_ticker_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  on_air_timecode_hotkey_badges_1_6_safe_zone_specs_and_chroma_hex: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Authentic 1440x900 broadcast desk: 48px top Package/Backdrop/SafeZone/Export bar, dominant 16:9 Program Monitor above a crisp 128px tactile 6-pad On-Air Switcher Bus (`[1]`..`[6]` with live ON AIR tally LEDs + `Play 16s Cue Show`), and 316px right Live Copy & Brand Color Inspector. Mobile 390x844 stacks the 16:9 Program Monitor over compact Switcher/Copy/Export tabs."
radius: "Broadcast console discipline: 4px tactile switcher pads and inputs, 8px program monitor bezel, 999px ON-AIR status pills."
---

# Broadcast Lower-Third HUD Studio — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Control Room Black** `#0B0D12` — Primary broadcast desk backdrop
- **Switcher Graphite** `#151922` — Cue button bank, copy inspector, and monitor bezel
- **On-Air Tally Red** `#EF4444` — Active ON AIR tally indicators and Record WebM CTA
- **Preview Bus Emerald** `#10B981` — Chroma-key indicator and ready-state LEDs
- **Broadcast Cyan** `#38BDF8` — Safe-zone reticles and active graphics package badges
- **Monitor White** `#F8FAFC` — Crisp legible interface and overlay text

## Typography
- **Bold broadcast display lower-thirds and chapter slates** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Copy editor forms, switcher labels, and ticker copy** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **ON-AIR timecode, hotkey badges (1–6), safe-zone specs, and chroma hex** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Authentic 1440x900 broadcast desk: 48px top Package/Backdrop/SafeZone/Export bar, dominant 16:9 Program Monitor above a crisp 128px tactile 6-pad On-Air Switcher Bus (`[1]`..`[6]` with live ON AIR tally LEDs + `Play 16s Cue Show`), and 316px right Live Copy & Brand Color Inspector. Mobile 390x844 stacks the 16:9 Program Monitor over compact Switcher/Copy/Export tabs.
- Radius: Broadcast console discipline: 4px tactile switcher pads and inputs, 8px program monitor bezel, 999px ON-AIR status pills.

## Motion
- Crisp masked wipe-in, accent-bar sweep, and smooth retract state machines for all 6 broadcast overlays.
- Seamless horizontal marquee ticker scroll with zero frame stutter.
- Immediate glowing tally feedback and optional subtle Web Audio transition cues.

## Imagery
100% live 60fps Canvas2D broadcast overlays composited cleanly over simulated studio bokeh, Chroma Green, Chroma Blue, or Alpha Checker.

## Tone
Authoritative broadcast control room: precision tally lights, silky masked typography wipes, zero amateur clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/broadcast-lower-third-hud-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
