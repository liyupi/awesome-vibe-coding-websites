---
name: "AI Credit Balance Usage Meter Card"
rounded: "full"
colors:
  obsidian_studio: "#0B0D0C"
  carbon_card: "#131715"
  graphite_well: "#1A201D"
  chalk_ink: "#F4F7F5"
  steel_sage: "#8B9891"
  carbon_hairline: "#26302B"
  volt_lime: "#C8FF2E"
  signal_cyan: "#2EE6D6"
  solar_amber: "#FFB020"
  orchid_pulse: "#A78BFA"
typography:
  balance_readout_card_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_controls_breakdown_labels: { family: "Inter", weights: [400, 500, 600] }
  tabular_numbers_pricing_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Uniform obsidian studio padding 24px on desktop and 16px on mobile; centered credit meter card max-width 490px with 22px–24px internal card padding, 16px–18px vertical section rhythm, and crisp visual balance so the standalone card sits framed cleanly inside 1440x900 desktop and 390x844 mobile."
radius: "22px outer card shell, 16px inner recharge slider panel, 10px segmented meter track, 12px breakdown popover and primary CTA button, 9999px status pills and slider thumb."
---

# AI Credit Balance Usage Meter Card — Design System

## Overview
A museum-grade standalone dark volt-fintech AI credit balance and token consumption meter card for [BRAND], centered on a zero-chrome uniform obsidian studio stage (#0B0D0C). Opens directly in its highest-recognition active state featuring a crisp remaining-balance readout, a multi-segment fictional engine consumption bar with interactive hover/click breakdown popover, a smooth tactile recharge pack slider with live projected meter extension and bonus tier pill, an auto-reload toggle, and a high-contrast electric volt-lime top-up CTA with genuine live balance commit animation. Includes a discreet bottom-right corner chrome pill tagged with data-vf-stage-chrome housing usage scenario presets, Web Audio toggle, and a copyable React/Tailwind TSX drawer.

- Audience: AI product engineers, fintech/billing UI developers, and SaaS founders building transparent credit meters and instant top-up widgets.
- Tone: High-precision, electric, confident, and restrained — dark fintech instrument legibility with kinetic volt-lime feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio** `#0B0D0C` — Uniform zero-chrome dark studio canvas backdrop surrounding the centered meter card
- **Carbon Card** `#131715` — Primary standalone credit meter card shell with crisp hairline border
- **Graphite Well** `#1A201D` — Recharge slider preview panel, floating breakdown popover surface, and recessed bar track
- **Chalk Ink** `#F4F7F5` — Primary balance figures, headings, active legend labels, and high-contrast values
- **Steel Sage** `#8B9891` — Secondary telemetry captions, burn-rate sublabels, and inactive step ticks
- **Carbon Hairline** `#26302B` — 1px outer card borders, sub-panel dividers, and popover rims
- **Volt Lime** `#C8FF2E` — Primary CTA fill (paired with #0B0D0C text), active recharge slider track/thumb, top engine bar segment, and projected credit preview pulse
- **Signal Cyan** `#2EE6D6` — Second engine telemetry segment (Aether Vision HD) and bonus credit tier badge
- **Solar Amber** `#FFB020` — Third engine telemetry segment (Pulse Flash Lite) and low-balance warning chip
- **Orchid Pulse** `#A78BFA` — Fourth engine telemetry segment (Vector Embed v4) and secondary accent dots

## Typography
- **Balance Readout & Card Title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Controls & Breakdown Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tabular Numbers, Pricing & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Uniform obsidian studio padding 24px on desktop and 16px on mobile; centered credit meter card max-width 490px with 22px–24px internal card padding, 16px–18px vertical section rhythm, and crisp visual balance so the standalone card sits framed cleanly inside 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-drawn dark volt-fintech telemetry graphics with subtle hatched volt projection pattern, crisp SVG sparkline/segment precision, subtle top specular inner rim, and Lucide icons. Zero external images or raster bitmaps.

## Shapes
- Border radius: 22px outer card shell, 16px inner recharge slider panel, 10px segmented meter track, 12px breakdown popover and primary CTA button, 9999px status pills and slider thumb. (token: `full`)

## Components
- Pure Obsidian Studio Stage (min-h-screen w-full flex items-center justify-center bg-[#0B0D0C] px-4 py-8 transition-colors duration-300.)
- Balance Hero Header & Burn Telemetry (Clean stacked header with flex-wrap alignment ensuring zero truncation or horizontal overflow at 390px mobile.)
- Segmented Model-Breakdown Bar & Interactive Popover (Full-width segmented track inside the card (`rounded-[10px] p-1 bg-[#1A201D] border border-[#26302B]`), anchored relative container for the hover popover (clamped safely within card bounds so it never clips on 390px mobile), followed by a crisp 2-column legend grid (`grid-cols-2 gap-2`).)
- Animated Recharge Slider Preview & High-Contrast CTA (Spacious vertical stack inside the card footer with >=44px touch targets on the slider thumb, preset stop buttons, auto-reload toggle, and primary volt button.)
- Minimal Corner Stage Chrome & Copyable TSX Drawer (Compact floating pill (`rounded-full px-2 py-1.5 bg-[#131715]/92 backdrop-blur-md border border-[#26302B] shadow-lg flex items-center gap-1`); clean scrollable code drawer max-w-[640px] with one-click copy button.)

## Do's and Don'ts
- Don't: Never add a top navigation bar, billing page sidebar, marketing heading outside the card, or footer chrome around the meter card — keep the #0B0D0C studio backdrop pure and uniform.
- Don't: Never omit the `data-vf-stage-chrome` attribute on the outermost fixed wrapper of the bottom-right floating corner controls pill.
- Don't: Never mention real AI labs, real model names, real payment processors, or fintech brands anywhere in copy, legend items, or code.
- Don't: Never include calendar dates, billing cycle year strings, or real API/payment endpoints anywhere in the UI or code.
- Don't: Never load external fonts, CDNs, analytics, or external media files.
- Don't: Never allow horizontal overflow or clipped hover popovers at 390x844 mobile viewport.
- Don't: Never ship source maps in dist/ (keep build.sourcemap: false) or include any backend requests.

## Motion
- Segmented consumption bar widths animate smoothly via Framer Motion spring (stiffness: 340, damping: 30) whenever a usage preset changes or a simulated top-up is committed.
- Hovering or focusing any bar segment or legend item elevates that segment with a subtle luminous halo, softens sibling opacity to 0.5, and glides a floating breakdown popover smoothly to align above the active segment (default state opens with an inline active breakdown strip visible so telemetry is immediately legible on first paint).
- Dragging the recharge pack slider animates the dashed Volt Lime projected-balance extension live on the meter track and smoothly transitions the credit total and cost figures.
- Clicking the Volt Lime CTA triggers a tactile press detent and morphs into a crisp confirmation pill ('+250,000 credits added') for 1800ms while genuinely increasing the available credit pool.
- All motion respects prefers-reduced-motion.

## Imagery
Pure code-drawn dark volt-fintech telemetry graphics with subtle hatched volt projection pattern, crisp SVG sparkline/segment precision, subtle top specular inner rim, and Lucide icons. Zero external images or raster bitmaps.

## Tone
High-precision, electric, confident, and restrained — dark fintech instrument legibility with kinetic volt-lime feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-credit-balance-usage-meter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
