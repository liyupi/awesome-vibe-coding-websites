---
name: "Cyberpunk Neural Telemetry Pill"
rounded: "full"
colors:
  pure_deep_carbon: "#07080D"
  obsidian_chassis_plate: "#0D101A"
  recessed_scope_bay: "#090B12"
  tactical_slate_hairline: "#1E2638"
  electric_cyan_beam: "#00F0FF"
  signal_magenta_surge: "#FF2A85"
  cyber_amber_caution: "#FACC15"
  frost_hud_white: "#F1F5F9"
  cool_signal_slate: "#94A3B8"
  cyan_glow_wash: "#082936"
typography:
  hud_heading_node_buttons_chamfered_display_badges: { family: "Chakra Petch", weights: [500, 600, 700] }
  tabular_telemetry_metrics_scope_axes_cipher_tags_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage displaying ONE sleek 45-degree chamfered telemetry pill over abundant #07080D pure deep carbon space. Desktop pill width clamp(520px, 46vw, 620px) with 22px internal horizontal / 20px vertical padding, 148px-tall dual-trace Canvas oscilloscope bay, 3-column 10px-gapped metric telemetry strip, and 3-column beveled node selector bar with >=44px touch targets. Mobile 390x844 spans calc(100vw - 24px) with 16px internal padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "Strict 45-degree chamfered octagonal bevel geometry (18px primary / 10px secondary clip-path cuts on outer pill, 8px diagonal cuts on node selectors and Overclock switch) with crisp SVG perimeter border strokes — zero soft pill-bubble roundness."
---

# Cyberpunk Neural Telemetry Pill — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep carbon solid canvas (#07080D) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE sleek 45-degree chamfered Cyberpunk tactical HUD status & neural telemetry pill framed with electric cyan (#00F0FF) and signal magenta (#FF2A85) vector bevel borders and corner targeting ticks. Features a live 60fps high-DPI HTML5 Canvas dual-trace waveform oscilloscope, interactive cluster node selector buttons ('CORE-01', 'EDGE-04', 'VAULT') with unique waveform signatures and telemetry profiles (latency, neural flux in [PRIMARY_UNIT], thermal index), a tactile 'OVERCLOCK' toggle shifting telemetry intensity, harmonic frequency, and cyan-to-magenta alert spectrum, and subtle gesture-gated Web Audio tactical HUD tones. Mute toggle, Controls popover (oscilloscope trace style, gain scale, reset), and a copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Frontend engineers, AI tooling teams, and dark-mode UI designers crafting futuristic status pills, live telemetry widgets, and cyberpunk tactical controls.
- Tone: High-contrast nocturnal cyberpunk, tactical military-grade HUD precision, crisp monospace telemetry, and controlled electric cyan/magenta energy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Deep Carbon** `#07080D` — Default uniform 100dvh pure solid studio stage canvas
- **Obsidian Chassis Plate** `#0D101A` — Centered 45-degree chamfered HUD telemetry pill shell
- **Recessed Scope Bay** `#090B12` — Canvas oscilloscope viewport and telemetry readout wells
- **Tactical Slate Hairline** `#1E2638` — Inactive node borders, scope graticule lines, and internal dividers
- **Electric Cyan Beam** `#00F0FF` — Nominal primary waveform trace, active node border, reticle corners, and live sync indicators
- **Signal Magenta Surge** `#FF2A85` — Secondary harmonic trace, Overclock active alert state, and thermal peak accent
- **Cyber Amber Caution** `#FACC15` — Overclock secondary trace accent and high-load threshold tick marks
- **Frost HUD White** `#F1F5F9` — Primary numeric telemetry readouts, HUD heading, and active node labels (>15:1 contrast)
- **Cool Signal Slate** `#94A3B8` — Metric captions, axis timestamps, and inactive node text (>6.5:1 contrast)
- **Cyan Glow Wash** `#082936` — Subtle filled background for active nominal node selector and Overclock off-state well

## Typography
- **HUD heading, node buttons & chamfered display badges** — Chakra Petch (OFL), weights 500/600/700. Self-host the font files.
- **Tabular telemetry metrics, scope axes, cipher tags & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage displaying ONE sleek 45-degree chamfered telemetry pill over abundant #07080D pure deep carbon space. Desktop pill width clamp(520px, 46vw, 620px) with 22px internal horizontal / 20px vertical padding, 148px-tall dual-trace Canvas oscilloscope bay, 3-column 10px-gapped metric telemetry strip, and 3-column beveled node selector bar with >=44px touch targets. Mobile 390x844 spans calc(100vw - 24px) with 16px internal padding and 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code HTML5 Canvas dual-trace oscilloscope, SVG 45-degree chamfer perimeter borders and targeting reticles, and Lucide vector icons — zero raster images or external URLs.

## Shapes
- Border radius: Strict 45-degree chamfered octagonal bevel geometry (18px primary / 10px secondary clip-path cuts on outer pill, 8px diagonal cuts on node selectors and Overclock switch) with crisp SVG perimeter border strokes — zero soft pill-bubble roundness. (token: `full`)

## Components
- Pure Deep Carbon Studio Stage (min-h-[100dvh] w-full bg-[#07080D] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Chamfered HUD Header & Overclock Toggle (flex items-center justify-between gap-3 pb-3.5 border-b border-[#1E2638].)
- Live 60fps Dual-Trace Canvas Oscilloscope Bay (relative h-[148px] sm:h-[164px] w-full bg-[#090B12] border border-[#1E2638] overflow-hidden mt-3.5.)
- Live Telemetry Readouts & Node Selector Bar (grid grid-cols-3 gap-2.5 mt-3.5 for metrics; grid grid-cols-3 gap-2.5 mt-3.5 for node buttons.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketing hero copy, sidebar, or page footer outside the centered telemetry pill.
- Don't: Do NOT paint viewport-wide grid lines, radial neon halos, or glowing scanlines touching the perimeter of the #07080D pure deep carbon stage; keep the outer viewport strictly uniform solid #07080D.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or absolute calendar dates anywhere in UI copy or telemetry timestamps.
- Don't: Do NOT use real sci-fi franchise names, game titles, or third-party infrastructure trademarks.
- Don't: Do NOT load external audio files, CDN fonts, or external network requests; synthesize HUD tones purely via gesture-gated Web Audio API and bundle fonts locally with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow clipped canvas graphics or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside CyberpunkNeuralTelemetryPill.tsx or the exported Copy TSX snippet.

## Motion
- Dual-trace Canvas oscilloscope: continuous 60fps requestAnimationFrame harmonic synthesis with crisp phosphor line glow, distinct per-node frequency envelopes, and dynamic amplitude boost when Overclock toggles ON.
- Overclock spectrum shift: 220ms cubic-bezier(0.22, 1, 0.36, 1) border, reticle, and thermal meter shift from Electric Cyan (#00F0FF) to Signal Magenta (#FF2A85) + Cyber Amber (#FACC15).
- Telemetry value interpolation: smooth 240ms numeric eased transition on Latency, Flux, and Thermal readouts whenever switching between CORE-01, EDGE-04, and VAULT.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, the oscilloscope renders a crisp static representative dual-trace frame for the selected node and Overclock state without continuous animation.

## Imagery
100% pure code HTML5 Canvas dual-trace oscilloscope, SVG 45-degree chamfer perimeter borders and targeting reticles, and Lucide vector icons — zero raster images or external URLs.

## Tone
High-contrast nocturnal cyberpunk, tactical military-grade HUD precision, crisp monospace telemetry, and controlled electric cyan/magenta energy.

---
— Prompt by VibeFather · https://vibefather.ai/t/cyberpunk-neural-telemetry-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
