---
name: "Mobile Circular Drag Timer Dial"
rounded: "full"
colors:
  matte_graphite_obsidian: "#0B0D12"
  anodized_chassis_card: "#131720"
  recessed_dial_well: "#0E1118"
  machined_steel_bevel: "#262E3F"
  chalk_telemetry_ink: "#F4F6FA"
  brushed_titanium_muted: "#8B95A8"
  luminous_signal_amber: "#FF7A1A"
  instrument_ice_cyan: "#38BDF8"
typography:
  card_title_mode_badge_preset_pills_transport_buttons_and_drawer_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  central_44px_tabular_mm_ss_countdown_radial_dial_indices_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome dark studio composition with zero outer header, marketing text, or footer and zero clipped edges. The standalone timer dial card measures w-[min(392px,calc(100vw-32px))] with 20px internal chassis padding, a prominent 264px circular SVG radial dial centered cleanly in the upper body, 14px vertical rhythm to the 4-pill preset bar, and >=44px tap targets on all presets and transport buttons."
radius: "32px standalone machined card chassis, 9999px circular dial well, draggable handle, preset pills, and transport buttons, and 18px floating Controls/Code popovers."
---

# Mobile Circular Drag Timer Dial — Design System

## Overview
A pure zero-chrome standalone Mobile Circular Drag Timer Dial UI component centered cleanly on a matte graphite obsidian studio stage (#0B0D12) for [BRAND] ('[DIAL_TITLE]', mode '[MODE_LABEL]', defaulting to [DEFAULT_MINUTES] minutes). Users drag a luminous machined handle around a 60-minute precision SVG tick dial with pointer-captured 360-degree angle tracking and synthesized Web Audio ratchet click detents, tap instant preset pills (5m / 15m / 25m / 45m), start and pause a smooth live countdown arc, and experience a concentric luminous '[COMPLETE_LABEL]' alarm pulse at 00:00 — paired with ONE compact floating Controls and Code pill strictly at fixed bottom-4 right-4.

- Audience: Design engineers, creative frontend developers, and mobile product teams crafting tactile radial controls and Web Audio feedback primitives in React and TypeScript.
- Tone: Industrial, machined, dark anodized precision with crisp luminous telemetry and satisfying tactile detents.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Graphite Obsidian** `#0B0D12` — Pure uniform zero-chrome full-viewport dark studio canvas
- **Anodized Chassis Card** `#131720` — Elevated standalone timer chassis housing the recessed circular dial and tactile buttons
- **Recessed Dial Well** `#0E1118` — Inset circular track trough and pressed button bed
- **Machined Steel Bevel** `#262E3F` — Precision 1px hardware border, inactive radial ticks, and subtle preset pill edges
- **Chalk Telemetry Ink** `#F4F6FA` — Primary 44px tabular MM:SS countdown numerals, card title, and active icons
- **Brushed Titanium Muted** `#8B95A8` — Secondary radial scale numerals (00, 15, 30, 45), mode subtitle, and inactive preset copy
- **Luminous Signal Amber** `#FF7A1A` — Primary glowing countdown arc, active dial ticks, draggable handle halo, and primary Start switch
- **Instrument Ice Cyan** `#38BDF8` — Secondary active-running telemetry badge, subtle +1m bump accent, and alternate theme highlight

## Typography
- **Card title, mode badge, preset pills, transport buttons, and drawer labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Central 44px tabular MM:SS countdown, radial dial indices, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome dark studio composition with zero outer header, marketing text, or footer and zero clipped edges. The standalone timer dial card measures w-[min(392px,calc(100vw-32px))] with 20px internal chassis padding, a prominent 264px circular SVG radial dial centered cleanly in the upper body, 14px vertical rhythm to the 4-pill preset bar, and >=44px tap targets on all presets and transport buttons.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn industrial SVG dial instrumentation and Lucide iconography with zero external image requests. Features a 264x264 concentric machined SVG dial with 60 precision radial tick marks, highlighted 5-minute indices, tabular cardinal numerals (00, 15, 30, 45), linear-gradient luminous countdown arc, knurled glowing drag knob, and concentric alarm wave rings.

## Shapes
- Border radius: 32px standalone machined card chassis, 9999px circular dial well, draggable handle, preset pills, and transport buttons, and 18px floating Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Matte Graphite Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#0B0D12] flex items-center justify-center p-4 py-8 relative, with a subtle restrained radial amber/slate ambient light strictly behind the dial chassis.)
- Standalone Circular Radial Drag Timer Dial Card (w-[min(392px,calc(100vw-32px))] rounded-[32px] bg-[#131720] border border-[#262E3F] shadow-[0_32px_80px_-24px_rgba(0,0,0,0.75),inset_0_1px_0_rgba(255,255,255,0.06)] p-5 flex flex-col items-center gap-4. SVG dial container uses touch-none select-none cursor-grab active:cursor-grabbing.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popovers constrain to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto with 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory paragraph, marketing cards, or visible footer outside the standalone timer dial chassis; keep the full studio backdrop pure #0B0D12.
- Don't: Do NOT clip the bottom of the timer dial card at 390x844 mobile or 1440x900 desktop; keep it comfortably centered with clean breathing room.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 floating Controls/Code wrapper, and keep the subtle [CREDIT] link strictly inside the Controls drawer.
- Don't: Do NOT use any real watch, thermostat, audio hardware, or productivity app brand names or recognizable commercial hardware silhouettes.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do NOT display any calendar years, full calendar dates, or copyright years anywhere in the UI (only countdown minutes/seconds like '25:00', '00:10', '5m', '45m').
- Don't: Do NOT make any external network requests, external audio file downloads, CDN font loads, or remote image fetches; synthesize all mechanical ratchet ticks and completion chimes purely via Web Audio API.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Pointer-captured radial handle tracks the user's pointer smoothly at 60fps around the 60-minute circumference with touch-action: none, expanding its luminous halo ring by 1.15x while held and snapping crisply to minute detents with synthesized Web Audio clicks.
- Tapping any preset pill (5m / 15m / 25m / 45m) smoothly interpolates the arc sweep and handle angle over 280ms cubic-bezier(0.22, 1, 0.36, 1) with a crisp switch click.
- During active countdown, the luminous SVG stroke-dashoffset arc shrinks fluidly every second while the live status LED breathes subtly in Instrument Ice Cyan.
- Reaching 00:00 fires three expanding concentric radial alarm pulse rings across the dial over 1.4s in a gentle loop until dismissed or reset, accompanied by a warm harmonic chime.
- All handle glow pulses, smooth sweeps, and alarm waves honor prefers-reduced-motion: reduce with clean instant state indicators.

## Imagery
100% pure code-drawn industrial SVG dial instrumentation and Lucide iconography with zero external image requests. Features a 264x264 concentric machined SVG dial with 60 precision radial tick marks, highlighted 5-minute indices, tabular cardinal numerals (00, 15, 30, 45), linear-gradient luminous countdown arc, knurled glowing drag knob, and concentric alarm wave rings.

## Tone
Industrial, machined, dark anodized precision with crisp luminous telemetry and satisfying tactile detents.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-circular-drag-timer-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
