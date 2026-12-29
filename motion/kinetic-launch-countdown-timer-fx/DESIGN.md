---
name: "Kinetic Launch Countdown Timer FX"
rounded: "none"
colors:
  void_obsidian: "#050608"
  grid_slate: "#131720"
  signal_volt: "#D9FF2E"
  ignition_crimson: "#FF2A4B"
  flash_white: "#F5F7FA"
  telemetry_steel: "#8B98AE"
  cryo_cyan: "#00E5FF"
  console_carbon: "#0D1017"
typography:
  massive_countdown_numerals_and_launch_reveal_headline: { family: "Barlow Condensed", weights: [600, 700, 800] }
  event_telemetry_label_subtitle_and_studio_controls: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  millisecond_t_minus_readout_timecode_and_code_export: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Broadcast reticle safe-frame maintains crisp 20px–32px margins on desktop and 12px–16px margins on mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile)."
radius: "Sharp stark-grid broadcast geometry (0px–2px chamfered reticle ticks and segmented telemetry cells); floating bottom-right control pill uses 9999px pill radius and collapsible drawer uses crisp 12px tactical corners."
---

# Kinetic Launch Countdown Timer FX — Design System

## Overview
A pure full-viewport 60fps broadcast and keynote kinetic countdown timer motion studio for [BRAND]. Features massive condensed tabular digits, dual counter-rotating radial energy sweep rings, tactical crosshair grid telemetry, live millisecond progress bar, rhythmic Web Audio tension pulse and zero-second sub-drop, explosive shockwave reveal into [LAUNCH_HEADLINE], solid/transparent backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Live-stream producers, product launch keynote designers, esports broadcast motion artists, and frontend engineers needing deterministic 60fps countdown openers and overlay-ready exports.
- Tone: Tactical esports broadcast, razor-sharp, kinetic, high-voltage, and precision-engineered.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Void Obsidian** `#050608` — Deep broadcast arena backdrop canvas and high-contrast shadow ground
- **Grid Slate** `#131720` — Stark precision coordinate mesh hairlines, dial track grooves, and surface blocks
- **Signal Volt** `#D9FF2E` — Primary countdown radial energy sweep arc, active millisecond cells, and primary HUD accent
- **Ignition Crimson** `#FF2A4B` — Final-two-seconds danger shift, chromatic split edge flash, and zero-second shockwave pulse
- **Flash White** `#F5F7FA` — Massive condensed tabular countdown digits and post-detonation launch headline ink
- **Telemetry Steel** `#8B98AE` — T-minus mono readouts, corner bracket labels, and secondary HUD captions
- **Cryo Cyan** `#00E5FF` — Alternate Cryo Cyan preset energy ring and shard highlight color
- **Console Carbon** `#0D1017` — Translucent bottom-right control pill and collapsible studio drawer backdrop

## Typography
- **Massive countdown numerals and launch reveal headline** — Barlow Condensed (OFL), weights 600/700/800. Self-host the font files.
- **Event telemetry label, subtitle, and studio controls** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Millisecond T-minus readout, timecode, and code export** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure full-viewport studio canvas (100vw × 100dvh, overflow hidden) with 85%+ active motion area. Broadcast reticle safe-frame maintains crisp 20px–32px margins on desktop and 12px–16px margins on mobile. Collapsible studio pill pinned 16px from bottom-right on desktop (12px inset bottom floating bar on <640px mobile).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedurally drawn on HTML5 Canvas 2D with zero external raster assets: stark orthogonal tactical grid with crosshair intersections, chamfered broadcast safe-zone corner brackets, concentric radial energy sweep arcs, 60-segment tick bezel, segmented millisecond VU bar, expanding shockwave rings, seeded directional light shards, and crisp tabular display typography.

## Shapes
- Border radius: Sharp stark-grid broadcast geometry (0px–2px chamfered reticle ticks and segmented telemetry cells); floating bottom-right control pill uses 9999px pill radius and collapsible drawer uses crisp 12px tactical corners. (token: `none`)

## Components
- Full-Viewport Tactical Broadcast Countdown Stage (Fixed 100vw × 100dvh viewport (overflow: hidden). Center countdown core and telemetry bar scale dynamically from viewport min(width, height) so both 1440×900 desktop and 390×844 mobile display massive, razor-sharp, uncropped typography, full radial rings, and clean margins with zero horizontal overflow. Supports Full Bleed, 16:9 Broadcast, and 9:16 Vertical safe-frame guides.)
- Compact Bottom-Right Studio Pill & Collapsible Drawer (Pinned bottom-right (bottom: 16px, right: 16px, z-index: 30) with data-vf-stage-chrome on the outer wrapper. Stays compact (<= 46px tall) on desktop and transforms into a tidy bottom-docked floating bar (left: 12px, right: 12px, bottom: 12px) on mobile (< 640px). Expanded drawer floats cleanly above the pill (max-width: min(360px, calc(100vw - 24px)), max-height: 62dvh with internal scroll) and closes via toggle button, Escape key, or outside click.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, persistent sidebar, marketing copy sections, feature cards, or visible page footers outside the collapsible studio drawer — the motion canvas must occupy 85%+ of the viewport.
- Don't: Do not omit data-vf-stage-chrome on the outer wrapper of the bottom-right control pill and collapsible drawer.
- Don't: Do not display any calendar dates, years, scheduled event dates, or wall-clock timestamps anywhere in the UI or canvas (only T-minus countdown figures and clip playback seconds like 03.2s / 08.0s).
- Don't: Do not mention any real brands, esports leagues, broadcast networks, NLE/VFX software names, or competitor platforms anywhere in the UI, code, or generated snippets.
- Don't: Do not load any external fonts, images, audio clips, scripts, or CDN assets; bundle everything locally into dist/ with Vite base: './' and sourcemap: false.
- Don't: Do not use Math.random() inside the render loop — keep renderAt(elapsedSec) strictly deterministic for repeatable scrubbing and frame-accurate WebM/PNG export.
- Don't: Do not autoplay Web Audio on page load; initialize AudioContext strictly inside the user's explicit audio toggle click handler and prevent duplicate ticks when scrubbing.
- Don't: Do not allow digit jitter, horizontal overflow, cropped rings, or colliding UI pills at 390×844 mobile or 1440×900 desktop.

## Motion
- Deterministic 60fps two-act timeline over total duration (countdownStart + 3.0s, default 8.0s): Act I (0 to countdownStart) counts down cleanly second by second; Act II (countdownStart to end) detonates the shockwave and holds the revealed launch headline before wrapping smoothly.
- Second-boundary kinetic slam: on every integer tick, the active condensed digit snaps from scale 1.18 to 1.00 with an exponential spring-out curve (180ms), accompanied by a 90ms ±6px Signal Volt / Ignition Crimson horizontal chromatic rim ghost and an expanding circular pulse wave across the tactical grid.
- Continuous 60fps radial energy sweep: the primary circular progress arc depletes smoothly across each second (360° → 0°) with a blazing leading tip flare, flanked by an outer 60-segment precision dial and a counter-rotating dashed telemetry ring.
- Final-countdown escalation: during the final two seconds (<= 2.0s remaining), the sweep arc and status reticle shift smoothly from Signal Volt (#D9FF2E) into high-voltage Ignition Crimson (#FF2A4B) with accelerated subtle reticle lock-in.
- Zero-second shockwave reveal: at elapsedSec = countdownStart, dual concentric plasma shock rings and 36 seeded angular shard streaks burst outward at eased velocity while a clean horizontal curtain mask unveils [LAUNCH_HEADLINE] with tracking lock-in (0.28em → 0.08em) and animated side brackets.
- Respect prefers-reduced-motion: pause on a crisp high-impact countdown hero frame (T-00:03.250 with radial sweep at 75%) while keeping timeline scrubbing and manual Play fully responsive.

## Imagery
100% procedurally drawn on HTML5 Canvas 2D with zero external raster assets: stark orthogonal tactical grid with crosshair intersections, chamfered broadcast safe-zone corner brackets, concentric radial energy sweep arcs, 60-segment tick bezel, segmented millisecond VU bar, expanding shockwave rings, seeded directional light shards, and crisp tabular display typography.

## Tone
Tactical esports broadcast, razor-sharp, kinetic, high-voltage, and precision-engineered.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-launch-countdown-timer-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
