---
name: "Thermal Heatwave Reveal Transition"
rounded: "none"
colors:
  deep_ultraviolet_void: "#07061A"
  ultraviolet_indigo_base: "#2E1065"
  ironbow_plasma_magenta: "#C026D3"
  thermal_ember_orange: "#F97316"
  incandescent_peak_yellow: "#FEF08A"
  optical_chalk_white: "#F8FAFC"
  reticle_dark_scrim: "#0F0C24"
  sensor_lavender_gray: "#A5A3C6"
typography:
  centered_display_lettering_thermal_lock_342_6_k: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_palette_chips_capsule_controls: { family: "Inter", weights: [400, 500, 600] }
  calibrated_kelvin_scale_readouts_290_k_360_k_mode_pill_scan_mode_peak_signal_reticle_telemetry_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep ultraviolet (#07061A) infrared canvas with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the procedural Ironbow thermal bloom and concentric glowing isotherm contours radiate symmetrically across the central 72% of the frame behind razor-sharp centered display lettering ('THERMAL LOCK · 342.6 K', 60px–68px Space Grotesk 700 with subtle dark optical contrast halo so lettering stays crystal clear over the incandescent yellow-orange bloom!) and a crisp mode status pill ('SCAN MODE' <-> 'PEAK SIGNAL') directly beneath, bounded by clean 28px corner optical reticle brackets. Along the right compositional margin (inset 56px from right edge, vertically centered from 20% to 74% height so it stays generously above the bottom-right capsule!) stands the calibrated vertical Kelvin temperature scale bar (18px wide Ironbow gradient ramp with tick marks at 360 K, 340 K, 320 K, 300 K, 290 K and a live triangular indicator tracking the real-time peak Kelvin reading). On 9:16 and 390x844 portrait mobile, the thermal bloom fills the central stage cleanly, the display title stacks gracefully ('THERMAL LOCK' above '342.6 K'), the Kelvin scale bar switches cleanly to a sleek horizontal calibrated bar below the mode pill with >= 76px bottom clearance above the compact icon-only capsule (16px inset, <= 40px tall)."
radius: "0px razor-sharp optical targeting reticle brackets and calibrated Kelvin scale tick bars; 999px full capsule on the live mode status pill ('SCAN MODE' / 'PEAK SIGNAL') and bottom-right floating action capsule; 14px sleek dark-ultraviolet glass corners on the Controls/Export popover; 8px on presets and inputs."
---

# Thermal Heatwave Reveal Transition — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep ultraviolet (#07061A) 60fps deterministic FLIR false-color infrared thermal reveal transition for fictional optics lab [BRAND] ('Pyron Optics'). Right at t = 0.00s, the vivid infrared composition is ALREADY glowing, sharp, and unmistakable—never opening on pitch darkness—featuring a luminous Ironbow thermal-spectrum heatmap bloom (#2E1065 -> #C026D3 -> #F97316 -> #FEF08A) radiating behind razor-sharp centered display lettering ('[PRIMARY_READOUT] · [KELVIN_VALUE]', default 'THERMAL LOCK · 342.6 K'), fine optical reticle corner brackets, and a calibrated vertical Kelvin temperature scale bar ('290 K – 360 K') anchored cleanly along the right compositional rail above the bottom-right capsule. Across a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), smooth procedural Canvas thermal waves and glowing isotherm contour bands ripple outward across the field while the live optical telemetry transitions cleanly between 'SCAN MODE' and 'PEAK SIGNAL' (from [MODE_STATES]) with a synchronized Kelvin needle marker before wrapping invisibly back to t = 0.00s. On initial load, only the live 60fps infrared thermal stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Motion designers, AI and deep-tech product launch teams, creative directors, visual musicians, and filmmakers crafting high-contrast false-color infrared title transitions.
- Tone: High-precision infrared optical instrumentation — deep ultraviolet void, radiant Ironbow magenta-tangerine-incandescent-yellow heat plumes, crisp isotherm contours, and disciplined scientific telemetry.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Ultraviolet Void** `#07061A` — Full-bleed 100dvh cold infrared sensor background framing the luminous heatwave bloom
- **Ultraviolet Indigo Base** `#2E1065` — Cool outer Ironbow thermal corona and deep peripheral isotherm bands
- **Ironbow Plasma Magenta** `#C026D3` — Mid-temperature false-color infrared band and rippling concentric heatwave contours
- **Thermal Ember Orange** `#F97316` — High-energy mid-core infrared heat plume and active Kelvin temperature bar needle
- **Incandescent Peak Yellow** `#FEF08A` — Hottest central thermal bloom core, peak isotherm spark highlights, and active capsule fill
- **Optical Chalk White** `#F8FAFC` — Razor-sharp 'THERMAL LOCK · 342.6 K' display typography, reticle corner ticks, and scale ticks
- **Reticle Dark Scrim** `#0F0C24` — Subtle frosted dark optical scrim behind high-contrast text pills and bottom-right action capsule
- **Sensor Lavender Gray** `#A5A3C6` — Secondary reticle axis markers, emissivity telemetry ('EMISSIVITY 0.96'), and popover labels

## Typography
- **Centered Display Lettering ('THERMAL LOCK · 342.6 K')** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover Labels, Palette Chips & Capsule Controls** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Calibrated Kelvin Scale Readouts ('290 K – 360 K'), Mode Pill ('SCAN MODE' / 'PEAK SIGNAL'), Reticle Telemetry & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep ultraviolet (#07061A) infrared canvas with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the procedural Ironbow thermal bloom and concentric glowing isotherm contours radiate symmetrically across the central 72% of the frame behind razor-sharp centered display lettering ('THERMAL LOCK · 342.6 K', 60px–68px Space Grotesk 700 with subtle dark optical contrast halo so lettering stays crystal clear over the incandescent yellow-orange bloom!) and a crisp mode status pill ('SCAN MODE' <-> 'PEAK SIGNAL') directly beneath, bounded by clean 28px corner optical reticle brackets. Along the right compositional margin (inset 56px from right edge, vertically centered from 20% to 74% height so it stays generously above the bottom-right capsule!) stands the calibrated vertical Kelvin temperature scale bar (18px wide Ironbow gradient ramp with tick marks at 360 K, 340 K, 320 K, 300 K, 290 K and a live triangular indicator tracking the real-time peak Kelvin reading). On 9:16 and 390x844 portrait mobile, the thermal bloom fills the central stage cleanly, the display title stacks gracefully ('THERMAL LOCK' above '342.6 K'), the Kelvin scale bar switches cleanly to a sleek horizontal calibrated bar below the mode pill with >= 76px bottom clearance above the compact icon-only capsule (16px inset, <= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D FLIR false-color infrared thermal field on deep ultraviolet (#07061A): smooth multi-harmonic Ironbow heatmap bloom (#2E1065 -> #C026D3 -> #F97316 -> #FEF08A), crisp glowing marching/parametric isotherm contour ripples, subtle optical scanline grain, precision targeting reticle corner brackets, calibrated vertical Kelvin gradient scale bar with live needle, and crisp high-contrast display typography. Zero external infrared video clips, WebGL shaders required, or real camera trademarks.

## Shapes
- Border radius: 0px razor-sharp optical targeting reticle brackets and calibrated Kelvin scale tick bars; 999px full capsule on the live mode status pill ('SCAN MODE' / 'PEAK SIGNAL') and bottom-right floating action capsule; 14px sleek dark-ultraviolet glass corners on the Controls/Export popover; 8px on presets and inputs. (token: `none`)

## Components
- Full-Bleed Ultraviolet 60fps FLIR Thermal Bloom Stage (Fixed 100vw x 100dvh deep ultraviolet (#07061A) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop (vertical Kelvin scale bar clearly separated above the bottom-right capsule) and 390x844 portrait mobile (stacked 'THERMAL LOCK' / '342.6 K' heading, sleek horizontal Kelvin bar, and >= 76px bottom clearance above the compact capsule) with zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Thermal Palette, Kelvin Readout & Export Popover (Fixed bottom-16 right-4 z-40 dark-ultraviolet glass panel (bg-[#0F0C24]/96 backdrop-blur-2xl border border-[#FEF08A]/20 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#08071A]/97 backdrop-blur-2xl border-l border-[#C026D3]/28 text-[#F8FAFC] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep ultraviolet (#07061A) 100dvh stage must center the Ironbow thermal bloom, display typography, and Kelvin scale bar at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a dark empty canvas or unreadable low-contrast text during t = 0.00s–1.20s: right at t = 0.00s, the luminous Ironbow thermal heatmap bloom (#2E1065 -> #C026D3 -> #F97316 -> #FEF08A), rippling contours, crisp 'THERMAL LOCK · 342.6 K' display lettering, 'SCAN MODE' badge, and calibrated Kelvin scale bar MUST already be vivid and crystal-clear.
- Don't: Ensure the vertical Kelvin temperature scale bar NEVER collides with the bottom-right floating capsule on 1440x900 desktop, and switches cleanly to a non-overlapping layout with >= 76px bottom clearance on 390x844 mobile.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real thermal imaging vendor trademarks or military weapons HUD symbology, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors and zero horizontal overflow at both 1440x900 and 390x844.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderThermalFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) using periodic sinusoidal thermal field harmonics (2*pi*t/7.5) so heatmap plumes, rippling isotherm contours, Kelvin needle drift, and mode transitions loop with zero discontinuity.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on an empty ultraviolet void or dark unreadable type! Right at t = 0.00s, the radiant Ironbow thermal-spectrum heatmap bloom (#2E1065 -> #C026D3 -> #F97316 -> #FEF08A) and concentric glowing isotherm contours ALREADY pulse vividly behind razor-sharp 'THERMAL LOCK · 342.6 K' display lettering, optical corner brackets, active 'SCAN MODE' badge, and the calibrated vertical Kelvin scale bar.
- Phase 1 — Scan Wave Expansion ('SCAN MODE', 0.00s–2.80s): Subtle horizontal infrared scanline sweeps downward through the reticle while 6 crisp luminous procedural isotherm contour waves expand radially outward from the central hotspot, gradually warming the core readout smoothly from 334.2 K toward 342.6 K as the Kelvin scale pointer climbs.
- Phase 2 — Heatwave Crest & Lock Transition ('PEAK SIGNAL', 2.80s–5.30s): A dramatic false-color thermal shockwave crest ripples outward through the magenta-orange-yellow bands; at t = 3.00s the telemetry pill transitions crisply via a rapid optical bracket flash from 'SCAN MODE' to 'PEAK SIGNAL', the central display lettering acquires a tight crisp incandescent rim glow, peak temperature holds at '342.6 K', and the optional sonar ping Web Audio tone chimes cleanly.
- Phase 3 — Thermal Equilibrium Exhale & Periodic Wrap (5.30s–7.50s): Concentric outer isotherm contours expand gently into the ultraviolet margin while the core bloom exhales smoothly from 'PEAK SIGNAL' back to 'SCAN MODE' equilibrium matching exact t = 0.00s coordinates (never extinguishing the thermal bloom or lettering) for an imperceptible loop. Clicking the stage triggers a fresh thermal shockwave ripple and cycles the 3 infrared presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 3.80s (peak Ironbow bloom, vivid isotherm contours, 'PEAK SIGNAL' locked at '342.6 K') while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D FLIR false-color infrared thermal field on deep ultraviolet (#07061A): smooth multi-harmonic Ironbow heatmap bloom (#2E1065 -> #C026D3 -> #F97316 -> #FEF08A), crisp glowing marching/parametric isotherm contour ripples, subtle optical scanline grain, precision targeting reticle corner brackets, calibrated vertical Kelvin gradient scale bar with live needle, and crisp high-contrast display typography. Zero external infrared video clips, WebGL shaders required, or real camera trademarks.

## Tone
High-precision infrared optical instrumentation — deep ultraviolet void, radiant Ironbow magenta-tangerine-incandescent-yellow heat plumes, crisp isotherm contours, and disciplined scientific telemetry.

---
— Prompt by VibeFather · https://vibefather.ai/t/thermal-heatwave-reveal-transition · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
