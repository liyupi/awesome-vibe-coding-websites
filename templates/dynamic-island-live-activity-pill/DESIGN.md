---
name: "Dynamic Island Live Activity Pill"
rounded: "full"
colors:
  studio_alabaster_light: "#F6F7F9"
  obsidian_matte_pill: "#0A0B0E"
  frosted_daylight_glass: "#FFFFFF"
  ink_primary: "#0F172A"
  capsule_white: "#F8FAFC"
  capsule_muted: "#94A3B8"
  pulse_emerald: "#34D399"
  signal_sky: "#38BDF8"
  route_amber: "#F59E0B"
  hangup_coral: "#F43F5E"
typography:
  primary_ui_labels_track_titles_merchant_caller_names: { family: "Inter", weights: [400, 500, 600, 700] }
  tabular_timestamps_upload_percentages_transfer_rates_eta_countdowns_and_tsx_code_view: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport flex centering (min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4). The morphing capsule and its tight frosted glass mode switcher pill sit stacked vertically with a 20px gap inside one unified centered stage wrapper. Internal capsule padding scales naturally per state: 10px 18px in Idle, 18px 20px in Music, 16px 20px in Upload, 16px 20px in Delivery, and 16px 18px in Voice Call. Corner chrome sits strictly at fixed bottom-4 right-4 (16px inset)."
radius: "Continuous organic pill geometry dynamically interpolated per state: 22px in Compact Idle, 36px in Music Player, 30px in Live Upload, 34px in Delivery Countdown, 32px in Voice Call; 9999px pill radius on the frosted glass mode dock, circular media/call buttons, and corner Controls/Code pills."
---

# Dynamic Island Live Activity Pill — Design System

## Overview
A pure zero-chrome standalone interactive Live Activity Morphing Pill UI component centered on a crisp #F6F7F9 light studio canvas, using real spring physics to morph seamlessly across five live states (Compact Idle, Music Player, Live Upload Progress, Delivery Countdown, Voice Call) with procedural Web Audio haptic ticks and collapsible bottom-right Controls and Code drawers.

- Audience: Frontend engineers, interaction designers, and design-system builders looking for a drop-in spring-physics morphing status capsule component.
- Tone: Ultra-refined frosted daylight tactile studio: crisp #F6F7F9 canvas, deep obsidian #0A0B0E capsule with hairline specular sheen, buoyant spring physics, zero visual clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Alabaster Light** `#F6F7F9` — Pure uniform zero-chrome studio canvas backdrop
- **Obsidian Matte Pill** `#0A0B0E` — Primary morphing capsule body with subtle 1px rgba(255,255,255,0.09) inner specular rim
- **Frosted Daylight Glass** `#FFFFFF` — Translucent 78% opacity mode switcher dock and corner controls with crisp backdrop blur and 1px rgba(15,23,42,0.08) border
- **Ink Primary** `#0F172A` — High-contrast icons and labels on frosted light glass surfaces
- **Capsule White** `#F8FAFC` — Primary typography, play icon, and active labels inside the dark capsule
- **Capsule Muted** `#94A3B8` — Secondary artist text, transfer speed, and elapsed time readouts inside the capsule
- **Pulse Emerald** `#34D399` — Stereo EQ highlights, idle ready pulse, completed upload ring, and live voice waveform accent
- **Signal Sky** `#38BDF8` — Active circular upload progress ring stroke and subtle secondary audio spectrum gradient
- **Route Amber** `#F59E0B` — Delivery ETA badge and live route progress bar glow
- **Hangup Coral** `#F43F5E` — Voice call end-call circular button and subtle muted-mic indicator

## Typography
- **Primary UI labels, track titles, merchant & caller names** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular timestamps, upload percentages, transfer rates, ETA countdowns, and TSX code view** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport flex centering (min-h-dvh w-screen bg-[#F6F7F9] flex items-center justify-center p-4). The morphing capsule and its tight frosted glass mode switcher pill sit stacked vertically with a 20px gap inside one unified centered stage wrapper. Internal capsule padding scales naturally per state: 10px 18px in Idle, 18px 20px in Music, 16px 20px in Upload, 16px 20px in Delivery, and 16px 18px in Voice Call. Corner chrome sits strictly at fixed bottom-4 right-4 (16px inset).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% vector SVG and CSS craft — zero external photos, zero device bezels, zero phone notch outlines. Procedural geometric album covers (concentric vinyl rings, glass prisms, and duotone meshes) for 3 tracks, procedural SVG circular progress ring, custom SVG route courier marker, procedural geometric caller monogram badge, and crisp Lucide micro-icons.

## Shapes
- Border radius: Continuous organic pill geometry dynamically interpolated per state: 22px in Compact Idle, 36px in Music Player, 30px in Live Upload, 34px in Delivery Countdown, 32px in Voice Call; 9999px pill radius on the frosted glass mode dock, circular media/call buttons, and corner Controls/Code pills. (token: `full`)

## Components
- Pure Zero-Chrome Studio Stage & Morphing Live Activity Pill (Fixed full-viewport centered canvas (min-h-dvh w-screen bg-[#F6F7F9] flex flex-col items-center justify-center px-4 py-8 overflow-hidden). Reserve a fixed-height centered slot (min-h-[168px] flex items-center justify-center) for the morphing capsule so the frosted 5-state switcher pill directly underneath remains rock-steady while the capsule breathes vertically and horizontally.)
- Corner Floating Controls & Code Chrome (Corner trigger bar at fixed bottom-4 right-4 z-30 flex items-center gap-1.5 with data-vf-stage-chrome. Popover drawer anchored cleanly above the bottom-right trigger (fixed bottom-16 right-4 w-[316px] max-w-[calc(100vw-2rem)] z-40 rounded-2xl bg-white/88 backdrop-blur-xl border border-slate-900/10 shadow-2xl p-4). Code modal centered or right-anchored with max-w-xl w-[calc(100vw-2rem)] max-h-[76dvh].)

## Do's and Don'ts
- Don't: No outer page header, navbar, hero headline, subtitle paragraph, feature cards, branding badges, or footer around the component — pure zero-chrome #F6F7F9 studio stage only.
- Don't: No fake smartphone bezels, device frames, screen notches, status bars, or commercial hardware silhouettes — render ONLY the pure floating UI capsule and its tight mode switcher.
- Don't: No real hardware, OS, streaming, delivery, or software brand names anywhere in titles, copy, tracks, presets, or code.
- Don't: No calendar dates, months, or years anywhere in the UI or activity data — only relative durations (1:24, 00:42, 4 min).
- Don't: Always place the Controls and Code corner pills and their floating drawers inside elements tagged with data-vf-stage-chrome at fixed bottom-4 right-4, and keep both drawers closed on initial load.
- Don't: Do not open in the tiny Compact Idle state on load — open directly in the rich, high-recognition Music Player state so the component immediately shines.
- Don't: No external network requests, CDN scripts or fonts, external audio files (.mp3/.wav), analytics, or backend calls.
- Don't: No source maps in production build (build.sourcemap: false) and always configure Vite base: './'.
- Don't: Never start Web Audio before a user interaction or throw AudioContext errors in headless browsers.
- Don't: Ensure crisp zero-overflow responsiveness at both 1440x900 desktop and 390x844 mobile with zero console errors.

## Motion
- Primary capsule shell animates width, height, and borderRadius simultaneously with spring physics (default stiffness: 380, damping: 30, mass: 0.9), creating fluid organic expansion and contraction with zero abrupt reflow snaps.
- Inner state views transition via AnimatePresence mode='popLayout' with 170ms subtle blur-scale crossfade (opacity 0 -> 1, scale 0.96 -> 1, filter blur 6px -> 0px) so typography and icons dissolve cleanly as the pill resizes.
- Active Music Player state animates 6 stereo EQ bars smoothly via staggered vertical scale oscillations plus gentle continuous rotation on the procedural vinyl emblem; toggling Pause settles EQ bars to calm minimal dots immediately.
- Upload state drives a live SVG strokeDashoffset circular ring from 64% to 100% with crisp tabular percentage ticks, pulsing emerald checkmark completion pop and soft Web Audio chime at 100%.
- Delivery state animates a custom SVG courier marker gliding along a glowing route progress track with live ETA countdown ticks and interactive stage advancement.
- Voice Call state oscillates a 14-bar symmetric SVG vocal waveform driven by layered sine harmonics that smoothly flatten to a quiet horizontal line when Mute Mic is pressed.
- Frosted 5-state dock uses a shared motion layoutId dark pill highlight gliding between Idle, Music, Upload, Delivery, and Call with tactile 0.97 press detents.
- Respect prefers-reduced-motion: switch spring transitions to clean 120ms opacity fades and pause continuous decorative bar/waveform oscillations while keeping every interactive state fully usable.

## Imagery
100% vector SVG and CSS craft — zero external photos, zero device bezels, zero phone notch outlines. Procedural geometric album covers (concentric vinyl rings, glass prisms, and duotone meshes) for 3 tracks, procedural SVG circular progress ring, custom SVG route courier marker, procedural geometric caller monogram badge, and crisp Lucide micro-icons.

## Tone
Ultra-refined frosted daylight tactile studio: crisp #F6F7F9 canvas, deep obsidian #0A0B0E capsule with hairline specular sheen, buoyant spring physics, zero visual clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/dynamic-island-live-activity-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
