---
name: "Mobile Gesture Lock Pattern Pad"
rounded: "full"
colors:
  pitch_obsidian_canvas: "#07090E"
  anodized_chassis_slate: "#0E131D"
  recessed_matrix_well: "#090C13"
  micro_etch_border_steel: "#1E283B"
  titanium_chalk_ink: "#F1F5F9"
  telemetry_slate_muted: "#7E8CA6"
  electric_cyan_beam: "#22D3EE"
  verified_emerald_pulse: "#10B981"
  alert_crimson_flash: "#F43F5E"
typography:
  pad_title_mode_switcher_pills_unlock_status_headline_and_controls_code_drawer_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  security_status_telemetry_live_node_sequence_counter_pattern_strength_badge_and_copyable_tsx_css_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome pitch obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden) with zero outer navbar, hero headline, sidebar, or visible footer. Standalone gesture lock pad card measures w-[min(392px,calc(100vw-32px))] with 20px internal chassis padding, a generous centered 288x288 (shrinking proportionally down to 264x264 on narrow screens) 3x3 precision node chamber with 96px center-to-center pitch and >=56px touch capture targets, 14px vertical rhythm to the compact status strip and bottom utility bar, and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop."
radius: "30px machined hardware chassis (rounded-[30px]), 22px recessed 3x3 node chamber (rounded-[22px]), full-circle (9999px) magnetic node sockets and expanding snap ripples, full pill (9999px) mode switcher, status badges, and bottom-right Controls/Code floating trigger, and 18px upward popovers."
---

# Mobile Gesture Lock Pattern Pad — Design System

## Overview
A pure zero-chrome standalone Mobile 3x3 Tactile Gesture Pattern Unlock Pad component for [BRAND] ('[PAD_TITLE]', default sequence [DEFAULT_PATTERN], verified state '[UNLOCK_LABEL]', max [MAX_ATTEMPTS] attempts) centered cleanly on a pitch obsidian studio canvas (#07090E). Features a precision 3x3 magnetic node matrix with collinear midpoint auto-capture, smooth elastic dual-layer SVG beam connectors following the active pointer, concentric node snap ripples, emerald verification shockwave vs crimson damped spring error shake, two-step Draw-to-Set custom pattern enrollment, and animated Auto-Demo replay — paired with ONE compact collapsed dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, mobile UI specialists, and frontend developers building tactile security gestures, vault authentication widgets, and spring-physics SVG micro-interactions in React, TypeScript, and Tailwind CSS.
- Tone: Dark futuristic precision instrumentation combining machined aerospace hardware tactility, crisp electric-cyan optical beams, emerald/crimson feedback clarity, and restrained high-contrast studio focus.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian Canvas** `#07090E` — Pure uniform zero-chrome full-viewport dark minimalist studio background
- **Anodized Chassis Slate** `#0E131D` — Standalone precision-machined gesture lock pad enclosure with subtle 1px top specular bevel
- **Recessed Matrix Well** `#090C13` — Deep sunken 3x3 node chamber housing the precision reticle grid and magnetic sockets
- **Micro-Etch Border Steel** `#1E283B` — 1px architectural enclosure border, recessed node outer rings, and hairline chamber grid
- **Titanium Chalk Ink** `#F1F5F9` — Primary pad title, active status text, and high-contrast node cores
- **Telemetry Slate Muted** `#7E8CA6` — Secondary captions, remaining attempt telemetry, mode labels, and subtle node coordinates
- **Electric Cyan Beam** `#22D3EE` — Signature active gesture SVG beam connector, magnetic node snap ripples, and subtle initial guide path
- **Verified Emerald Pulse** `#10B981` — Pattern match beam morph, expanding vault unlock shockwave, and verified status badge
- **Alert Crimson Flash** `#F43F5E` — Invalid trace error beam flash, spring shake border accent, and mismatch status indicator

## Typography
- **Pad title, mode switcher pills, unlock status headline, and Controls/Code drawer headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Security status telemetry, live node sequence counter, pattern strength badge, and copyable TSX/CSS code viewer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome pitch obsidian studio stage (min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden) with zero outer navbar, hero headline, sidebar, or visible footer. Standalone gesture lock pad card measures w-[min(392px,calc(100vw-32px))] with 20px internal chassis padding, a generous centered 288x288 (shrinking proportionally down to 264x264 on narrow screens) 3x3 precision node chamber with 96px center-to-center pitch and >=56px touch capture targets, 14px vertical rhythm to the compact status strip and bottom utility bar, and strict 0px horizontal overflow at both 390x844 mobile and 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn tactile vector & SVG instrumentation with zero external image requests. Combines a custom [BRAND] geometric hexagonal keymark SVG, precision 3x3 machined socket rings with radial metallic gradients, multi-layer glowing SVG beam connectors with directional micro-chevrons, subtle calibration corner ticks inside the recessed pad chamber, and crisp Lucide 1.75px stroke icons.

## Shapes
- Border radius: 30px machined hardware chassis (rounded-[30px]), 22px recessed 3x3 node chamber (rounded-[22px]), full-circle (9999px) magnetic node sockets and expanding snap ripples, full pill (9999px) mode switcher, status badges, and bottom-right Controls/Code floating trigger, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#07090E] flex items-center justify-center p-4 py-8 relative, with a restrained radial state-reactive ambient glow strictly behind the centered pad card (cyan idle/tracing, emerald verified, crimson error).)
- Standalone 3x3 Tactile Gesture Pattern Unlock Pad (w-[min(392px,calc(100vw-32px))] rounded-[30px] bg-[#0E131D] border border-[#1E283B] shadow-[0_32px_90px_-24px_rgba(0,0,0,0.9),inset_0_1px_0_rgba(255,255,255,0.07)] p-5 flex flex-col gap-3.5.)
- Collapsed Bottom-Right Controls & Code Corner Pill (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, navbar, hero headline, marketing copy, left/right sidebar, or visible page footer outside the standalone 3x3 pattern pad on the #07090E canvas.
- Don't: Do NOT open the Controls or Code drawer by default on initial load; keep them collapsed inside the compact bottom-4 right-4 floating pill, and ALWAYS place the data-vf-stage-chrome attribute on that floating wrapper and its open popovers, keeping [CREDIT] ('Template by VibeFather') tucked strictly at the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, hardware frame, notch, Dynamic Island, or mobile OS lock-screen clock/status bar around the component.
- Don't: Do NOT render calendar years (e.g. 2024, 2025, 2026, 2027), full calendar dates, or wall-clock dates/times anywhere in the interface.
- Don't: Do NOT use any real hardware, phone, OS, or security/wallet brand names (no Apple, Android, Samsung, Pixel, Ledger, Trezor, 1Password, Bitwarden, etc.).
- Don't: Do NOT use test-harness copy (such as 'Pattern Demo Component' or 'Test Lock UI'); keep every visible label authentic to a real vault security pad.
- Don't: Do NOT leave the 3x3 pad looking flat or inert on frame 0; display the subtle glowing initial guide path along [DEFAULT_PATTERN] and luminous machined sockets so the first paint looks unmistakable and inviting, while dissolving the guide cleanly the moment the user begins dragging.
- Don't: Do NOT make external network requests, load CDN fonts or scripts, emit source maps in dist/, or leave any horizontal overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Dragging across nodes renders a dual-layer luminous SVG beam (soft wide outer bloom + sharp inner laser core) with a live spring-smoothed elastic tether extending from the last captured node toward the active pointer.
- Each newly linked node fires a tactile 420ms expanding concentric snap ripple ring, pops its inner core with an overshoot spring scale (1.0 -> 1.38 -> 1.12), and reveals a crisp directional micro-chevron pointing along the active segment.
- On verified match, all linked nodes and beam segments crossfade smoothly to Verified Emerald (#10B981) while a radial verification shockwave sweeps outward across the recessed matrix well and the header lock emblem rotates/springs open.
- On mismatch or fewer than 4 nodes, the beam flashes Alert Crimson (#F43F5E) and the matrix chamber executes a damped 420ms horizontal spring shake (-10px -> +9px -> -6px -> +3px -> 0) before smoothly dissolving the trace.
- Auto-Demo replay animates a virtual luminous pointer smoothly along the saved pattern with cubic-bezier easing between waypoints, firing authentic node ripples, elastic beam growth, and the final emerald unlock pulse.
- All continuous glows, ripples, and shake animations honor prefers-reduced-motion: reduce with crisp, high-contrast instant feedback states.

## Imagery
100% pure code-drawn tactile vector & SVG instrumentation with zero external image requests. Combines a custom [BRAND] geometric hexagonal keymark SVG, precision 3x3 machined socket rings with radial metallic gradients, multi-layer glowing SVG beam connectors with directional micro-chevrons, subtle calibration corner ticks inside the recessed pad chamber, and crisp Lucide 1.75px stroke icons.

## Tone
Dark futuristic precision instrumentation combining machined aerospace hardware tactility, crisp electric-cyan optical beams, emerald/crimson feedback clarity, and restrained high-contrast studio focus.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-gesture-lock-pattern-pad · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
