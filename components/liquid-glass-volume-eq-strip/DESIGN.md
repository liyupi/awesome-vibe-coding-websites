---
name: "Liquid Glass Volume & EQ Strip"
rounded: "full"
colors:
  pure_deep_obsidian: "#060911"
  refractive_glass_chassis: "#0D1424"
  recessed_fader_well: "#070C17"
  fresnel_rim_specular: "#334155"
  optical_snow_ink: "#F1F5F9"
  cool_mist_telemetry: "#94A3B8"
  luminous_emerald_fill: "#10B981"
  prism_cyan_glow: "#22D3EE"
  ice_specular_highlight: "#A5F3FC"
  master_volume_amber: "#34D399"
typography:
  console_title_acoustic_preset_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_ui_audition_button_drawer_headings: { family: "Inter", weights: [400, 500, 600] }
  frequency_labels_60hz_16khz_live_db_values_master_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE refractive optical-glass 5-band EQ & Master Volume console card over generous #060911 deep obsidian breathing room. Desktop card width clamp(560px, 50vw, 680px) with 24px internal padding, 76px harmonic SVG response curve visor, 6-column fader bank (5 EQ bands + subtle hairline divider + Master Volume rail) with 210px vertical fader travel and >=44px wide drag lanes. Mobile 390x844 spans calc(100vw - 24px) with crisp 6-column compact touch faders (176px travel), clean wrapping preset pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "26px optical liquid-glass console chassis with crisp top-left Fresnel specular border; 16px recessed response-curve visor; 9999px vertical fader troughs, preset pills, Audition Chord toggle, and bottom-right corner chrome capsule; 12px sculpted refractive glass fader thumb caps."
---

# Liquid Glass Volume & EQ Strip — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep obsidian solid canvas (#060911) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE refractive optical-glass 5-band audio equalizer & master volume fader strip ('60Hz', '250Hz', '1kHz', '4kHz', '16kHz' + 'MASTER') featuring draggable translucent glass fader caps with crisp Fresnel specular rim highlights, luminous emerald-cyan fill columns (#10B981 -> #22D3EE), live smooth SVG EQ response curve readout, 4 tactile preset pills ('Studio', 'Warm', 'Vocal', 'Sub'), and a real Web Audio test-chord synthesizer routed through 5 live BiquadFilterNode bands + master GainNode so dragging any fader audibly sculpts the live chord in real time (with prominent Play/Stop Chord toggle + mute toggle). Mute toggle, Controls popover (Chord Voicing selector, Glass Specular Intensity, Reset Flat 0dB), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative coders, audio software teams, and UI craftsmen building refractive liquid-glass controls and live Web Audio interfaces in React and Tailwind CSS.
- Tone: Optical liquid glass luxury, deep obsidian studio restraint, luminous emerald-cyan aurora energy, and tactile acoustic precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Deep Obsidian** `#060911` — Default uniform 100dvh pure solid studio stage canvas
- **Refractive Glass Chassis** `#0D1424` — Translucent optical-glass console body base surface (with layered Fresnel rim)
- **Recessed Fader Well** `#070C17` — Sunken vertical fader rail troughs and preset bar well
- **Fresnel Rim Specular** `#334155` — Refractive 1px optical border baseline paired with crisp white/30 top specular highlight
- **Optical Snow Ink** `#F1F5F9` — Strip title, active preset labels, active dB readouts, and primary glass controls (>14:1 contrast)
- **Cool Mist Telemetry** `#94A3B8` — Frequency labels (60Hz-16kHz), scale ticks, and inactive preset text (>6.2:1 contrast)
- **Luminous Emerald Fill** `#10B981` — Lower luminous fader fill column, active chord indicator, and bass energy glow
- **Prism Cyan Glow** `#22D3EE` — Upper luminous fader fill column, SVG EQ curve stroke, and Fresnel aurora accent
- **Ice Specular Highlight** `#A5F3FC` — Glass fader cap top-edge catchlight and active curve node peaks
- **Master Volume Amber** `#34D399` — Dedicated Master Volume fader fill and live output meter highlight

## Typography
- **Console title & acoustic preset labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls UI, audition button & drawer headings** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Frequency labels (60Hz-16kHz), live dB values, Master % & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE refractive optical-glass 5-band EQ & Master Volume console card over generous #060911 deep obsidian breathing room. Desktop card width clamp(560px, 50vw, 680px) with 24px internal padding, 76px harmonic SVG response curve visor, 6-column fader bank (5 EQ bands + subtle hairline divider + Master Volume rail) with 210px vertical fader travel and >=44px wide drag lanes. Mobile 390x844 spans calc(100vw - 24px) with crisp 6-column compact touch faders (176px travel), clean wrapping preset pills, and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code refractive optical-glass CSS surfaces, crisp inline SVG harmonic EQ response curve, live level meter bars, and Lucide vector icons — zero external images, audio samples, or CDN links.

## Shapes
- Border radius: 26px optical liquid-glass console chassis with crisp top-left Fresnel specular border; 16px recessed response-curve visor; 9999px vertical fader troughs, preset pills, Audition Chord toggle, and bottom-right corner chrome capsule; 12px sculpted refractive glass fader thumb caps. (token: `full`)

## Components
- Deep Obsidian Optical Studio Stage (min-h-[100dvh] w-full bg-[#060911] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Refractive Console Header, Presets & Test Chord Trigger (flex flex-col gap-3.5 pb-4 border-b border-white/10.)
- Harmonic Frequency Response SVG Visor (my-4 h-[74px] w-full rounded-[16px] bg-[#070C17]/90 border border-white/10 px-3 py-2 overflow-hidden.)
- Five-Band Optical Glass EQ & Master Volume Fader Bank (grid grid-cols-[repeat(5,minmax(0,1fr))_1px_minmax(0,1.15fr)] gap-2 sm:gap-3.5 items-stretch pt-1.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, DAW page chrome, marketing hero copy, sidebar, or page footer outside the centered Liquid Glass Volume & EQ Strip.
- Don't: Do NOT bleed radial aurora gradients to the outer viewport edges; keep the outer 100dvh canvas strictly uniform solid #060911 and clip any subtle glass refraction glow strictly inside the rounded card.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the strip.
- Don't: Do NOT use real audio hardware or DAW trademarks (no Ableton, Logic, Pro Tools, Teenage Engineering, Sony, Apple) or commercial mixer silhouettes.
- Don't: Do NOT load external audio files, images, CDN fonts, or external network requests; synthesize the polyphonic test chord and 5-band BiquadFilterNode chain strictly via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow horizontal overflow or clipped fader labels at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside LiquidGlassEqStrip.tsx or the exported Copy TSX snippet.

## Motion
- Preset curve glide: clicking 'Studio', 'Warm', 'Vocal', or 'Sub' smoothly interpolates all 5 fader positions, luminous emerald-cyan fill columns, and the SVG EQ curve over 320ms cubic-bezier(0.22, 1, 0.36, 1) while ramping live Web Audio BiquadFilter gains cleanly.
- Pointer fader response: direct 1:1 60fps pointer tracking with zero drag lag, active glass cap rim brightening, and subtle tactile detent pulse when crossing 0.0 dB center.
- Live output meter shimmer: while Test Chord is active, the slender segmented LED level meter beside Master Volume responds smoothly via Web Audio AnalyserNode at 60fps (showing gentle idle pulse when paused).
- Reduced-motion compliance: under prefers-reduced-motion: reduce, preset switches jump cleanly to target dB values and ambient shimmer halos stay static.

## Imagery
100% pure code refractive optical-glass CSS surfaces, crisp inline SVG harmonic EQ response curve, live level meter bars, and Lucide vector icons — zero external images, audio samples, or CDN links.

## Tone
Optical liquid glass luxury, deep obsidian studio restraint, luminous emerald-cyan aurora energy, and tactile acoustic precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-glass-volume-eq-strip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
