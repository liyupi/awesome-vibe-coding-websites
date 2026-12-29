---
name: "Retro Split-Flap Launch Counter Motion"
rounded: "full"
colors:
  matte_charcoal_stage: "#0C0D10"
  machined_chassis_housing: "#15171D"
  upper_flap_anodized_slate: "#1E212B"
  lower_flap_shaded_carbon: "#161921"
  axle_seam_void: "#07080B"
  ivory_drum_ink: "#F4F1EA"
  warm_amber_led: "#F59E0B"
  tungsten_filament_glow: "#FDE68A"
  brushed_steel_bezel: "#363B48"
  signal_emerald_ready: "#10B981"
typography:
  mechanical_split_flap_character_tiles: { family: "Barlow Condensed", weights: [600, 700] }
  popover_controls_preset_labels: { family: "Inter", weights: [400, 500, 600] }
  engraved_chassis_telemetry_milestone_counter_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh dark matte charcoal (#0C0D10) stage with zero page scroll and zero permanent top/side/bottom chrome. The precision machined split-flap cabinet sits dead-center occupying ~82% viewport width on 1440x900 desktop (generous matte framing margins) and scales cleanly with crisp padding on 9:16 and 390x844 mobile (re-flowing the 14-column hero board gracefully or cleanly fitting full cabinet width with zero clipping or horizontal overflow). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "16px machined chamfered outer housing corners on the anodized aluminum split-flap board; 6px subtle corner rounding on individual upper/lower character flap plates; 999px full circular recessed LED indicator lenses and bottom-right floating action capsule; 16px on the dark-slate Controls/Export popover; 10px on segmented switches, inputs, and code tabs."
---

# Retro Split-Flap Launch Counter Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed dark matte charcoal (#0C0D10) 60fps deterministic motion block showcasing a precision-machined mechanical split-flap launch counter board. Fourteen oversized uppercase character flaps on the hero row and a paired compact secondary telemetry row cascade in left-to-right mechanical waves through four dramatic launch milestones ([PHRASE_1] 'NEW RELEASE', [PHRASE_2] '4.8X FASTER', [PHRASE_3] 'ZERO LATENCY', [PHRASE_4] 'SHIP TODAY'), complete with realistic upper/lower flap lighting and cast shadow depth, machined central axle pins, warm amber indicator LEDs, gesture-gated procedural Web Audio mechanical clack clicks, and deterministic window.__vfSeek(t) time control. On initial load, only the live looping 60fps split-flap stage occupying >= 75% dead-center and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Product founders, developer-tool teams, launch marketers, and motion engineers creating tactile retro-industrial launch teasers, release announcements, and kinetic milestone loops.
- Tone: Tactile, industrial, precision-machined, kinetic, and authoritative — matte dark aluminum hardware paired with warm tungsten-amber LED glow and crisp mechanical rhythm.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Charcoal Stage** `#0C0D10` — Full-bleed 100dvh viewport surround and deep matte studio backdrop behind the mechanical board
- **Machined Chassis Housing** `#15171D` — Brushed dark anodized aluminum split-flap cabinet bezel and recessed module casing
- **Upper Flap Anodized Slate** `#1E212B` — Top static and folding character flap plates with subtle overhead studio sheen
- **Lower Flap Shaded Carbon** `#161921` — Bottom static and unfolding character flap plates catching progressive fold shadow
- **Axle Seam Void** `#07080B` — Deep recessed character cell well, 2px central hinge gap, and dynamic cast shadow beneath folding flaps
- **Ivory Drum Ink** `#F4F1EA` — High-contrast matte screen-printed uppercase Barlow Condensed characters stamped onto each flap
- **Warm Amber LED** `#F59E0B` — Recessed circular milestone indicator lamps, active flip wave beacon, and Controls active highlight
- **Tungsten Filament Glow** `#FDE68A` — Bright inner specular core inside illuminated amber LED lenses and metallic rim catch-lights
- **Brushed Steel Bezel** `#363B48` — Precision 1px machined cabinet chamfer highlight, left/right flap hinge pins, and subtle screw heads
- **Signal Emerald Ready** `#10B981` — Final milestone ready status indicator lamp and Code Drawer copied confirmation check

## Typography
- **Mechanical Split-Flap Character Tiles** — Barlow Condensed (OFL), weights 600/700. Self-host the font files.
- **Popover Controls & Preset Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Engraved Chassis Telemetry, Milestone Counter & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh dark matte charcoal (#0C0D10) stage with zero page scroll and zero permanent top/side/bottom chrome. The precision machined split-flap cabinet sits dead-center occupying ~82% viewport width on 1440x900 desktop (generous matte framing margins) and scales cleanly with crisp padding on 9:16 and 390x844 mobile (re-flowing the 14-column hero board gracefully or cleanly fitting full cabinet width with zero clipping or horizontal overflow). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D mechanical split-flap hardware illustration on matte charcoal (#0C0D10): brushed anodized cabinet frame with subtle machined corner hex bolts, recessed cell cavities, beveled upper/lower matte character flaps with central axle slit and twin steel hinge pins, Lambertian fold lighting and cast drop shadows, engraved monospace [BRAND] badge, rotating 01/04 index flap drum, and glowing amber glass-lens indicator LEDs. Zero external images, zero bitmaps, and zero third-party logos.

## Shapes
- Border radius: 16px machined chamfered outer housing corners on the anodized aluminum split-flap board; 6px subtle corner rounding on individual upper/lower character flap plates; 999px full circular recessed LED indicator lenses and bottom-right floating action capsule; 16px on the dark-slate Controls/Export popover; 10px on segmented switches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Dark Matte 60fps Mechanical Split-Flap Stage (Fixed 100vw x 100dvh dark matte charcoal (#0C0D10) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 75% focal dominance across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Split-Flap Controls & Export Popover (Fixed bottom-16 right-4 z-40 dark matte-slate glass panel (bg-[#15171D]/95 backdrop-blur-2xl border border-[#363B48] rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0F1116]/96 backdrop-blur-2xl border-l border-[#363B48] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed matte charcoal (#0C0D10) 100dvh stage must center the mechanical split-flap launch board at >= 75% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real trademarked split-flap manufacturer names, tech brands, or competitors (no Solari, Vestaboard, Apple, Linear, Stripe, Vercel, AWS, Cloudflare, Figma), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; the full-bleed matte charcoal split-flap board must paint immediately visible on frame 0 with crisp legible flaps and glowing amber LEDs, maintaining zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderSplitFlapFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every single flap angle, cast shadow opacity, intermediate drum character, and LED glow is 100% reproducible.
- Four balanced 2.0-second milestone beats across the 8.0s loop: Beat 1 (0.00s–2.00s) opens with [PHRASE_1] ('NEW RELEASE') already crisply cascading its final trailing columns into lock at t = 0.00 so frame 0 opens with immediate mechanical readability and dramatic action, holding solidly before Beat 2 (2.00s–4.00s) cascades across into [PHRASE_2] ('4.8X FASTER'), Beat 3 (4.00s–6.00s) ripples into [PHRASE_3] ('ZERO LATENCY'), and Beat 4 (6.00s–8.00s) flips decisively into [PHRASE_4] ('SHIP TODAY') before seamlessly cascading back toward Beat 1.
- Authentic split-flap 3D perspective fold kinematics per tile: each intermediate flip step takes 78ms–96ms with gravity-accelerated ease-in on the falling top half (0° -> 90°, vertical scaleY cosine compression, darkening Lambertian face shade) followed by crisp snap ease-out on the unfolding bottom half (90° -> 180°, specular catch-light glint along the bottom edge, progressive dark cast shadow projected onto the static lower plate underneath, and subtle 1.5px final settle bounce).
- Staggered left-to-right cascading drum ripple: each of the 14 columns triggers with a 32ms wave offset and deterministic Mulberry32-seeded step count (3 to 7 intermediate drum glyphs per flip) so columns rattle organically like real electro-mechanical solenoids rather than flipping in robotic unison.
- Warm amber LED choreography: 4 recessed amber indicator lamps along the upper-right chassis rail illuminate progressively per milestone with soft radial filament bloom, pulse subtly while flaps are actively cycling, and lock into a crisp confirmation cadence on Beat 4; under prefers-reduced-motion: reduce, pause deterministically on the crisp locked hero frame of Beat 1 (t = 0.85s) while keeping scrubbing, preset switching, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D mechanical split-flap hardware illustration on matte charcoal (#0C0D10): brushed anodized cabinet frame with subtle machined corner hex bolts, recessed cell cavities, beveled upper/lower matte character flaps with central axle slit and twin steel hinge pins, Lambertian fold lighting and cast drop shadows, engraved monospace [BRAND] badge, rotating 01/04 index flap drum, and glowing amber glass-lens indicator LEDs. Zero external images, zero bitmaps, and zero third-party logos.

## Tone
Tactile, industrial, precision-machined, kinetic, and authoritative — matte dark aluminum hardware paired with warm tungsten-amber LED glow and crisp mechanical rhythm.

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-split-flap-launch-counter-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
