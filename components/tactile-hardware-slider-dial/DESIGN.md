---
name: "Tactile Hardware Rotary Dial & Slider"
rounded: "full"
colors:
  pure_obsidian_stage: "#080A0D"
  anodized_chassis_slate: "#11151B"
  recessed_milled_well: "#07090C"
  brushed_aluminum_alloy: "#242B35"
  chamfer_hairline_steel: "#2A323E"
  luminous_amber_telemetry: "#F59E0B"
  signal_emerald_telemetry: "#10B981"
  peak_warm_coral: "#FB7185"
  engraved_titanium_ink: "#E5E9F0"
  muted_graphite_legend: "#7B8696"
typography:
  hardware_module_title_code_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_subtle_captions: { family: "Inter", weights: [400, 500, 600] }
  oled_db_hz_readouts_scale_ticks_percentages_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Pure full-bleed 100dvh centered flexbox stage positioning ONE singular machined hardware unit dead-center on #080A0D with generous dark studio margin. At 1440x900 desktop, the hardware enclosure measures a realistic reusable UI proportion of 580px wide by ~370px tall (never stretched artificially to fill 1440px), structured internally with 24px machined perimeter padding, a 54px integrated top OLED telemetry strip, and a balanced two-bay control surface (left 300px rotary encoder well + right 212px linear detent fader & peak meter bay separated by a 1px milled groove). At 390x844 mobile, the chassis fits cleanly within calc(100vw - 24px) with a crisp vertical stack of the rotary well and horizontal/compact fader bay, 44px+ touch targets, and 0px horizontal overflow. Bottom-right corner chrome sits strictly at 16px inset (bottom-4 right-4)."
radius: "22px machined outer hardware chassis with subtle inner bevel ring (16px recessed well corners), 9999px perfectly circular 168px rotary encoder knob and radial tick ring, 10px recessed OLED readout glass, 8px milled linear fader channel and tactile T-cap thumb, 9999px bottom-right floating corner pill, 18px Controls popover, 16px left radius on slide-over Code drawer."
---

# Tactile Hardware Rotary Dial & Slider — Design System

## Overview
A pure-stage standalone industrial hardware UI component for [BRAND] ([CHANNEL_LABEL]) centered on a uniform deep obsidian canvas (#080A0D) with zero permanent headers, sidebars, marketing copy, or footers. Combines a machined anodized aluminum rotary encoder knob ([ROTARY_LABEL], mouse drag + Shift fine-tune + scroll wheel + keyboard arrows, 29 calibrated radial LED ticks, angle-reactive conical specular highlight) with a paired precision linear detent fader ([FADER_LABEL], calibrated frequency scale, 5 magnetic snap detents, 12-segment peak telemetry LED ladder), an integrated recessed OLED live dB/Hz readout, and user-gesture-gated Web Audio API mechanical clicks with mute toggle. Opens immediately active at [DEFAULT_LEVEL]% (~68%) with luminous amber and emerald telemetry, while minimal floating Controls | Code pills sit pinned 16px from the bottom-right corner inside a wrapper marked with data-vf-stage-chrome.

- Audience: Audio UI developers, design engineers, creative coders, and hardware-inspired SaaS builders needing a self-contained, accessible React + Tailwind tactile rotary dial and linear detent fader.
- Tone: Machined, dark, tactile, precision-calibrated — like a finely milled boutique studio reference module resting on matte black slate.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#080A0D` — Full-bleed 100dvh uniform studio backdrop canvas with zero distracting gradients or stripes
- **Anodized Chassis Slate** `#11151B` — Primary machined aluminum-obsidian hardware enclosure surface with subtle top-edge chamfer highlight
- **Recessed Milled Well** `#07090C` — Deep recessed OLED telemetry screen, fader track slot, and rotary bezel shadow trough
- **Brushed Aluminum Alloy** `#242B35` — Machined rotary dial cap base and fader thumb carriage layered with metallic conic specular gradients
- **Chamfer Hairline Steel** `#2A323E` — 1px precision outer rim, panel seam dividers, and engraved scale graduation marks
- **Luminous Amber Telemetry** `#F59E0B` — Active rotary radial LED ticks, knob indicator slit glow, and live dB OLED readout
- **Signal Emerald Telemetry** `#10B981` — Power status LED, linear detent fader active track bar, fader cap hairline, and live Hz readout
- **Peak Warm Coral** `#FB7185` — Upper headroom warning ticks (>88%) on the rotary LED arc and top two segments of the peak LED strip
- **Engraved Titanium Ink** `#E5E9F0` — High-contrast primary unit typography, active value badges, and OLED sub-labels
- **Muted Graphite Legend** `#7B8696` — Secondary scale numerals, subtle silkscreen ticks, and recessed micro captions

## Typography
- **Hardware module title & code drawer headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls popover labels & subtle captions** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **OLED dB/Hz readouts, scale ticks, percentages & TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Pure full-bleed 100dvh centered flexbox stage positioning ONE singular machined hardware unit dead-center on #080A0D with generous dark studio margin. At 1440x900 desktop, the hardware enclosure measures a realistic reusable UI proportion of 580px wide by ~370px tall (never stretched artificially to fill 1440px), structured internally with 24px machined perimeter padding, a 54px integrated top OLED telemetry strip, and a balanced two-bay control surface (left 300px rotary encoder well + right 212px linear detent fader & peak meter bay separated by a 1px milled groove). At 390x844 mobile, the chassis fits cleanly within calc(100vw - 24px) with a crisp vertical stack of the rotary well and horizontal/compact fader bay, 44px+ touch targets, and 0px horizontal overflow. Bottom-right corner chrome sits strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted industrial SVG and optical CSS surfaces: precision vector 29-tick radial LED ring, concentric brushed-aluminum conic gradients, recessed milled fader track with engraved tick marks, glowing segmented peak-level LEDs, four subtle recessed corner hex screws, and crisp Lucide icons (zero photographs, bitmaps, or external assets).

## Shapes
- Border radius: 22px machined outer hardware chassis with subtle inner bevel ring (16px recessed well corners), 9999px perfectly circular 168px rotary encoder knob and radial tick ring, 10px recessed OLED readout glass, 8px milled linear fader channel and tactile T-cap thumb, 9999px bottom-right floating corner pill, 18px Controls popover, 16px left radius on slide-over Code drawer. (token: `full`)

## Components
- Pure Obsidian Studio Stage & Centered Machined Hardware Chassis (Full-bleed min-h-dvh w-full flex items-center justify-center p-4 sm:p-6 bg-[var(--stage-bg)] transition-colors duration-250. Centered enclosure max-w-[580px] w-full rounded-[22px] p-5 sm:p-6 border border-[var(--chassis-border)] bg-[var(--chassis-bg)] shadow-[0_32px_80px_rgba(0,0,0,0.68),inset_0_1px_0_rgba(255,255,255,0.08)]. Zero horizontal overflow at 390x844 and 1440x900.)
- Anodized Aluminum Rotary Encoder Knob Bay (Left column of the two-bay chassis grid (grid-cols-1 sm:grid-cols-[1.25fr_1fr] gap-5 items-stretch), framed inside a softly recessed sub-panel with centered 188px SVG+HTML rotary assembly and aligned bottom silkscreen caption.)
- Precision Linear Detent Fader & Live Peak Meter Bay (Right column of the two-bay chassis grid inside a matching recessed sub-panel (min-h-[244px] on desktop; compact calibrated layout on 390px mobile with >=44px thumb touch hit-area and zero overflow), cleanly aligning the vertical fader rail, scale ticks, and 12-segment LED strip side-by-side.)
- Bottom-Right Corner Chrome Pill, Controls Popover & Code Drawer (data-vf-stage-chrome) (Outer container carries data-vf-stage-chrome. Collapsed capsule: fixed bottom-4 right-4 z-30 h-[38px] inline-flex items-center rounded-full border backdrop-blur-xl. Controls popover: fixed bottom-[64px] right-4 z-40 w-[308px] max-w-[calc(100vw-32px)] rounded-[18px] p-4 border backdrop-blur-2xl. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l backdrop-blur-2xl.)

## Do's and Don'ts
- Don't: ALWAYS add the exact attribute data-vf-stage-chrome to the outer bottom-right floating corner chrome wrapper (wrapping the Controls | Code pill, popover, and drawer) pinned at 16px inset (bottom-4 right-4) so automated smart-camera thumbnails and hover videos cleanly hide it.
- Don't: NEVER render any permanent top website navbar, sidebar, hero marketing heading/paragraph, open control deck, or page footer anywhere on the #080A0D studio stage.
- Don't: NEVER render 'VibeFather' or 'Template by VibeFather' credit text, badges, or links anywhere in the live UI — omit [CREDIT] on this pure studio stage component.
- Don't: NEVER imitate recognizable commercial audio hardware brand silhouettes, enclosures, logos, or trademarked model names; use 100% original machined industrial design.
- Don't: NEVER autoplay Web Audio on page load and never load external .mp3 or .wav files; strictly synthesize tactile mechanical clicks via Web Audio API only inside user gesture handlers with a clear mute toggle.
- Don't: NEVER leave the rotary dial or linear fader at 0% on initial load; open immediately active at [DEFAULT_LEVEL]% (~68%) with luminous amber radial LEDs, emerald fader bar, and live dB/Hz OLED telemetry.
- Don't: NEVER duplicate the theme/finish switcher outside the single unified switcher inside the collapsed Controls popover.
- Don't: NEVER display keyboard shortcut chips (.kbd-hint) on touch/coarse-pointer devices; hide them cleanly with @media (hover: none), (pointer: coarse).
- Don't: NEVER include external CDN URLs, commercial fonts, calendar dates or years, backend code, or production source maps (build.sourcemap: false).
- Don't: NEVER allow horizontal overflow or clipped controls at 1440x900 desktop or 390x844 mobile, and respect prefers-reduced-motion across all animations.

## Motion
- Angle-reactive metallic specular sheen: rotating the anodized aluminum knob smoothly rotates the indicator slit and shifts subtle conic brushed-metal highlight planes at 60fps via pointer capture with zero React layout thrash.
- Calibrated 29-tick radial LED arc: each radial tick illuminates smoothly with soft amber (#F59E0B) bloom as the dial sweeps from -135deg to +135deg, transitioning warmly into signal coral (#FB7185) above 88% headroom.
- Magnetic detent fader snap: sliding the linear fader smoothly tracks the pointer while applying gentle magnetic resistance around calibrated stops (0%, 25%, 50%, 68%, 100%) when Detent Snap is enabled, flashing the matching scale tick momentarily in crisp emerald (#10B981).
- Live breathing 12-segment micro peak meter: soft requestAnimationFrame harmonic flicker modulated directly by the current rotary drive dB and fader cutoff Hz values, settling cleanly to steady bar illumination under prefers-reduced-motion: reduce.
- Gesture-gated Web Audio mechanical feedback: crisp 14ms bandpassed rotary ticks and 20ms damped detent thocks fire only after direct pointer/wheel/keyboard interaction and respect the instant mute toggle.
- Corner Controls popover and slide-over Code drawer open with crisp 180ms-220ms eased entrances and close cleanly on Escape or scrim click.

## Imagery
100% code-crafted industrial SVG and optical CSS surfaces: precision vector 29-tick radial LED ring, concentric brushed-aluminum conic gradients, recessed milled fader track with engraved tick marks, glowing segmented peak-level LEDs, four subtle recessed corner hex screws, and crisp Lucide icons (zero photographs, bitmaps, or external assets).

## Tone
Machined, dark, tactile, precision-calibrated — like a finely milled boutique studio reference module resting on matte black slate.

---
— Prompt by VibeFather · https://vibefather.ai/t/tactile-hardware-slider-dial · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
