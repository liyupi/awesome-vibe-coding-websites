---
name: "Spring Bottom Sheet Drawer"
rounded: "none"
colors:
  studio_pure_white: "#FFFFFF"
  architectural_slate_ink: "#0F172A"
  cobalt_signal: "#2563EB"
  terracotta_pulse: "#EA580C"
  teal_confirm: "#0D9488"
  gallery_vessel_mist: "#F8FAFC"
  hairline_border_stone: "#E2E8F0"
  muted_telemetry_slate: "#64748B"
  warm_alabaster_paper: "#F8F6F1"
  carbon_obsidian_ink: "#090B10"
typography:
  sheet_heading_backdrop_workspace_title_popover_headers_code_drawer_title: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  action_row_labels_descriptions_floating_pill_triggers_physics_control_labels: { family: "Inter", weights: [400, 500, 600] }
  live_detent_percentage_telemetry_58_40_65_90_physics_slider_values_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh pure minimalist studio stage: zero top navbar, zero permanent side/bottom docks, and zero footer. The centered sculptural interactive preview card occupies heroic scale dead-center (w-[min(480px,calc(100vw-24px))] h-[min(680px,calc(100dvh-64px))] on 1440x900 desktop; w-[calc(100vw-24px)] h-[min(740px,calc(100dvh-48px))] on 390x844 mobile) surrounded by abundant pure #FFFFFF breathing room, while one compact <= 40px translucent Controls + Code pill rests quietly at bottom-4 right-4 sm:bottom-5 sm:right-5."
radius: "Centered sculptural preview card 32px (rounded-[32px]), scaled-down depth backdrop inner corners morphing dynamically 0px -> 20px, spring bottom sheet top corners 28px (rounded-t-[28px]), tactile grab handle 9999px capsule, action rows 16px (rounded-2xl), detent selector & floating bottom-right pill 9999px full capsules, floating Controls glass popover 20px, Code slide-over drawer 24px."
---

# Spring Bottom Sheet Drawer — Design System

## Overview
A pure minimalist studio stage for [BRAND] rendered on a full-bleed 100dvh crisp studio white (#FFFFFF) canvas centering a single sculptural floating interactive Spring Bottom Sheet Drawer preview card at heroic scale. On initial paint, the sheet is ALREADY OPEN at its balanced 58% resting detent so the machined tactile grab handle, clickable 40% / 65% / 90% snap detent pills, continuous pointer drag-to-dismiss with upper rubber-band over-stretch resistance, live backdrop depth scale-down, and crisp interactive action rows are immediately tangible and playable. Dismissing the sheet reveals an instant centered Re-open Sheet pill for endless open/drag/snap loops. Zero top navbar, zero open preset racks, zero open code bar, and zero footer—only one compact bottom-right floating translucent pill (Controls + Code, <= 40px tall, collapsed by default) opening a glass Controls popover (one unified 4-finish switcher, physics sliders, gesture-gated Web Audio SFX toggle) and a slide-over 1-click Copy TSX drawer backed by a cleanly isolated standalone React 19 + Tailwind CSS 4 component.

- Audience: Frontend engineers, design engineers, and product teams building tactile gesture-driven bottom sheets, drawers, and spring modal surfaces in React.
- Tone: Museum-grade Swiss studio minimalism: crisp architectural white space, tactile hardware precision, silky damped spring physics, and zero chrome clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Pure White** `#FFFFFF` — Default full-bleed 100dvh minimalist studio canvas and crisp floating sheet body surface
- **Architectural Slate Ink** `#0F172A` — Primary WCAG AAA high-contrast sheet title, action row labels, and active grab handle fill
- **Cobalt Signal** `#2563EB` — Signature primary accent ([ACCENT_HEX]) for the active detent pill, primary action icon badge, slider thumbs, and Copy TSX CTA
- **Terracotta Pulse** `#EA580C` — Secondary warm accent for the Export Vector Package action badge, upper rubber-band tension cue, and Warm Alabaster preset highlight
- **Teal Confirm** `#0D9488` — Interactive row completion checkmarks, active SFX LED indicator, Copied TSX badge, and Frosted Mist preset accent
- **Gallery Vessel Mist** `#F8FAFC` — Calm architectural backdrop card canvas inside the centered sculptural preview vessel separating depth scale-down cleanly from the pure #FFFFFF outer stage
- **Hairline Border Stone** `#E2E8F0` — Crisp 1px structural borders framing the preview vessel, sheet top rim, action row separators, and floating bottom-right pill
- **Muted Telemetry Slate** `#64748B` — Action row subtitles, live detent percentage readout, and quiet slider labels
- **Warm Alabaster Paper** `#F8F6F1` — Warm Alabaster finish preset outer studio canvas paired with tactile crisp white sheet elevation
- **Carbon Obsidian Ink** `#090B10` — Carbon Ink finish preset dark studio backdrop paired with elevated #141821 dark sheet surface

## Typography
- **Sheet heading, backdrop workspace title, popover headers & code drawer title** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Action row labels, descriptions, floating pill triggers & physics control labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Live detent percentage telemetry (58%, 40%, 65%, 90%), physics slider values & TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh pure minimalist studio stage: zero top navbar, zero permanent side/bottom docks, and zero footer. The centered sculptural interactive preview card occupies heroic scale dead-center (w-[min(480px,calc(100vw-24px))] h-[min(680px,calc(100dvh-64px))] on 1440x900 desktop; w-[calc(100vw-24px)] h-[min(740px,calc(100dvh-48px))] on 390x844 mobile) surrounded by abundant pure #FFFFFF breathing room, while one compact <= 40px translucent Controls + Code pill rests quietly at bottom-4 right-4 sm:bottom-5 sm:right-5.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn sculptural optical UI surfaces: pure crisp #FFFFFF full-bleed studio stage, architectural frameless preview card with layered ambient elevation shadows (strictly zero fake phone bezels, notches, or OS status bars), crisp geometric [BRAND] vector thumbnail tiles inside the live depth backdrop, Lucide vector icons, and pure-TS syntax-highlighted TSX drawer. Zero external images or stock bitmaps.

## Shapes
- Border radius: Centered sculptural preview card 32px (rounded-[32px]), scaled-down depth backdrop inner corners morphing dynamically 0px -> 20px, spring bottom sheet top corners 28px (rounded-t-[28px]), tactile grab handle 9999px capsule, action rows 16px (rounded-2xl), detent selector & floating bottom-right pill 9999px full capsules, floating Controls glass popover 20px, Code slide-over drawer 24px. (token: `none`)

## Components
- Pure Studio White Stage & Sculptural Interactive Bottom-Sheet Preview Card (Full-bleed h-dvh w-full flex items-center justify-center p-3 sm:p-6 overflow-hidden relative. Preview card sizes cleanly to w-[min(480px,calc(100vw-24px))] h-[min(680px,calc(100dvh-64px))] on desktop and w-full max-w-[366px] h-[min(740px,calc(100dvh-48px))] on 390x844 mobile with zero horizontal or vertical overflow.)
- Collapsed Bottom-Right Floating Pill (Controls + Code) (Fixed bottom-right z-40 inline-flex items-center h-[38px] px-1.5 rounded-full backdrop-blur-xl with subtle 1px border and crisp shadow; adapts smoothly across all 4 finish presets and stays clear of the centered preview card on both 1440x900 desktop and 390x844 mobile.)
- Floating Glass Controls Popover (Fixed bottom-16 right-4 sm:right-5 z-50 w-[min(308px,calc(100vw-32px))] rounded-[20px] p-4 backdrop-blur-2xl border shadow-2xl; compact vertical stack with clean 12px rhythm and zero scroll clipping on 390x844 mobile.)
- Slide-Over Copyable React TSX Code Drawer (Fixed overlay slide-over panel with soft translucent scrim, sticky tab header + Copy TSX CTA, and independently scrollable monospace `<pre>` body; closes cleanly via Escape, scrim tap, or close icon.)

## Do's and Don'ts
- Don't: NEVER render a full-width top navigation bar, permanent open multi-row control/preset panel, open code bar, or page footer on the studio stage; initial load MUST display ONLY the pure #FFFFFF canvas, the dead-center sculptural bottom-sheet preview card, and the single collapsed bottom-right Controls + Code pill (<= 40px tall).
- Don't: NEVER render the Spring Bottom Sheet closed on initial load; it MUST open immediately at its crisp 58% resting detent on first paint so the grab handle, 40% / 65% / 90% snap detents, scaled-down backdrop, and action rows are instantly visible and playable.
- Don't: NEVER draw a fake phone bezel, speaker notch, Dynamic Island, battery/signal status bar, or commercial OS window traffic-light dots around the preview card.
- Don't: NEVER duplicate finish/theme switchers across multiple panels; keep ONE unified 4-preset finish switcher solely inside the collapsed floating Controls popover.
- Don't: NEVER display 'VibeFather' or 'Template by VibeFather' anywhere in the live demo UI, sheet rows, backdrop, floating pill, Controls popover, or generated Copy TSX snippets.
- Don't: NEVER include external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in index.html, TypeScript, CSS, comments, or copyable TSX code strings.
- Don't: NEVER show desktop keyboard shortcut hints on touch/coarse-pointer devices; hide all .kbd-chip elements cleanly using both hidden sm:inline-flex and @media (hover: none), (pointer: coarse).
- Don't: NEVER use href='./' or bare directory links; use semantic <button type='button'> elements or href='#' with event.preventDefault().
- Don't: NEVER autoplay Web Audio on load or fetch external audio files; synthesize optional tactile ticks purely via the Web Audio API strictly after an explicit user click on the SFX toggle.
- Don't: NEVER use real company or OS brand names or calendar dates/years, never emit production source maps (build.sourcemap: false), never hide content via clip-path + IntersectionObserver, and guarantee zero console errors and 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Initial paint renders the Spring Bottom Sheet ALREADY OPEN at its crisp 58% resting detent (never closed on load) with the underlying depth backdrop visibly scaled down to 0.94, corner-rounded, and dimmed beneath a calibrated translucent scrim.
- Continuous 60fps pointer-capture drag on the tactile grab handle and sheet header tracks vertical travel 1:1 with the pointer, widening and darkening the grab handle subtly on press while streaming live percentage telemetry.
- Pulling upward above the 90% detent ceiling applies logarithmic rubber-band over-stretch resistance (over * resistance / (1 + over / 140)) and displays a subtle Terracotta Pulse elastic rim cue before springing crisply back to 90% upon release.
- Releasing mid-drag projects pointer velocity (position + velocity * 0.12) to snap cleanly into the nearest tactile detent (40% compact peek, 65% working sheet, or 90% full expanded view) using tunable spring stiffness (default 380) and damping (default 32), or smoothly dismisses off the bottom edge when dragged below 26% or flicked downward past 520px/s.
- Backdrop depth scale-down (scale 1.0 -> 0.91, translateY 0px -> 12px, borderRadius 0px -> 20px, scrim alpha 0 -> 0.34) interpolates continuously in lockstep with the sheet's real-time drag fraction.
- Dismissing the sheet smoothly springs the depth backdrop back to scale 1.0 and pops in a centered sculptural Re-open Sheet pill so users can test endless open/drag/snap/dismiss cycles.
- Gesture-gated Web Audio API sound engine (muted by default; toggled inside the Controls popover) synthesizes ultra-soft mechanical detent ticks on snap, cushioned air-release pops on dismiss/re-open, and gentle clicks on action rows with zero external audio files.
- Full prefers-reduced-motion compliance replaces spring travel and overshoot with crisp 120ms opacity and direct position transitions.

## Imagery
100% code-drawn sculptural optical UI surfaces: pure crisp #FFFFFF full-bleed studio stage, architectural frameless preview card with layered ambient elevation shadows (strictly zero fake phone bezels, notches, or OS status bars), crisp geometric [BRAND] vector thumbnail tiles inside the live depth backdrop, Lucide vector icons, and pure-TS syntax-highlighted TSX drawer. Zero external images or stock bitmaps.

## Tone
Museum-grade Swiss studio minimalism: crisp architectural white space, tactile hardware precision, silky damped spring physics, and zero chrome clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-bottom-sheet-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
