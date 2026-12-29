---
name: "Mobile Multi-Currency FX Converter Card"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  porcelain_card_surface: "#FFFFFF"
  recessed_currency_well: "#F8FAFC"
  luminous_cobalt_primary: "#2563EB"
  fresh_emerald_savings: "#059669"
  mint_savings_tint: "#ECFDF5"
  obsidian_slate_ink: "#0F172A"
  cool_mist_secondary_ink: "#64748B"
typography:
  ui_headings_currency_labels_buttons: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  tabular_fx_amounts_rates_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered zero-chrome daylight studio stage with standalone converter card sized w-[min(380px,calc(100vw-32px))], 20px card padding, 10px gap between stacked currency wells bridged by the overlapping 44px swap orb, and clean 12px internal rhythm for quick presets, fee pill, and sparkline."
radius: "28px outer converter card, 18px recessed currency wells, 9999px circular swap orb, currency selector pills, and fee savings chips, 14px primary CTA button and floating Controls/Code drawers."
---

# Mobile Multi-Currency FX Converter Card — Design System

## Overview
A museum-grade standalone Mobile Instant Multi-Currency FX Converter Card UI component centered on a zero-chrome frosted daylight studio stage (#F5F7FA). Engineered for [BRAND], the luminous white card pairs dual interactive currency wells with a spring-rotating swap orb, real-time bidirectional tabular input plus toggleable tactile mobile keypad, live mid-market fee-comparison pill, and a scrubbable SVG 7-point trend sparkline.

- Audience: Fintech product designers, mobile UI engineers, and frontend teams crafting transparent multi-currency converters, remittance cards, and treasury calculators.
- Tone: Crisp, transparent, luminous daylight fintech minimalism with calm precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Stage** `#F5F7FA` — Pure clean solid light studio stage backdrop
- **Porcelain Card Surface** `#FFFFFF` — Elevated standalone FX converter card surface with crisp border definition
- **Recessed Currency Well** `#F8FAFC` — Soft frosted input wells for source and target currencies and fee summary bar
- **Luminous Cobalt Primary** `#2563EB` — Active swap orb hover ring, sparkline curve stroke, keypad active accent, and primary CTA
- **Fresh Emerald Savings** `#059669` — Live rate indicator dot, fee-savings comparison badge ink, and positive trend delta
- **Mint Savings Tint** `#ECFDF5` — Soft luminous pill fill highlighting savings vs typical bank markup
- **Obsidian Slate Ink** `#0F172A` — Primary numeric input figures, currency codes, and card headings
- **Cool Mist Secondary Ink** `#64748B` — Secondary row labels, fee metadata, and inactive keypad captions

## Typography
- **UI Headings, Currency Labels & Buttons** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **Tabular FX Amounts, Rates & Code Viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered zero-chrome daylight studio stage with standalone converter card sized w-[min(380px,calc(100vw-32px))], 20px card padding, 10px gap between stacked currency wells bridged by the overlapping 44px swap orb, and clean 12px internal rhythm for quick presets, fee pill, and sparkline.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Zero external images, zero flag CDNs, zero stock photos. All visuals are pure geometric code: custom crisp circular SVG currency emblem badges for USD, EUR, GBP, JPY, CHF, and SGD, a hand-crafted SVG smooth Bezier trend sparkline with soft linear area gradient, and clean Lucide icons.

## Shapes
- Border radius: 28px outer converter card, 18px recessed currency wells, 9999px circular swap orb, currency selector pills, and fee savings chips, 14px primary CTA button and floating Controls/Code drawers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 relative, with a barely perceptible cool cobalt ambient glow centered behind the card.)
- Standalone Multi-Currency FX Converter Card (w-[min(380px,calc(100vw-32px))] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_64px_-20px_rgba(15,23,42,0.10),0_4px_12px_-4px_rgba(15,23,42,0.04)] p-5 flex flex-col gap-3.5 relative.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popover width constrained to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto for 0px overflow on 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page header, navbar, hero headline, descriptive paragraph, or visible page footer outside the standalone FX converter card; keep the studio backdrop pure #F5F7FA frosted daylight.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code wrapper (including its popovers and the subtle [CREDIT] link inside the Controls drawer).
- Don't: Do NOT mention any real remittance apps, digital banks, card networks, or third-party financial brands anywhere in UI copy, identifiers, or code.
- Don't: Do NOT fetch live exchange rates or flag icons from any external API or CDN; bundle all rates, sparkline points, and SVG currency emblems locally.
- Don't: Do NOT display any calendar dates, months, timestamps, or years anywhere on the sparkline axis, rate badge, or lock confirmation.
- Don't: Do NOT draw a fake smartphone hardware frame, notch, status bar, or commercial device bezel around the card.
- Don't: Do NOT emit source maps in dist/ or use absolute /assets/ paths; keep vite base set to './' and guarantee zero horizontal overflow at 390x844 mobile and zero console errors.

## Motion
- Tapping the floating swap orb triggers a crisp 180-degree spring rotation (cubic-bezier(0.34, 1.56, 0.64, 1), 360ms) with subtle scale detent (0.92 -> 1.0) while currency labels smoothly cross-fade and recalculate.
- Live rate and converted figures animate with subtle opacity/translate micro-tick and tabular-nums alignment so digits never jitter horizontally while typing or pressing keypad keys.
- Expanding the optional 3x4 mobile numeric keypad smoothly transitions grid-template-rows (0fr -> 1fr) over 220ms with crisp tactile key-press scale (0.95) on each numeric button.
- Scrubbing horizontally across the SVG 7-point trend sparkline glides a luminous cobalt marker dot and vertical crosshair smoothly across data points in real time.
- All spring rotations, expand animations, and micro-pulses honor prefers-reduced-motion: reduce with clean instant transitions.

## Imagery
Zero external images, zero flag CDNs, zero stock photos. All visuals are pure geometric code: custom crisp circular SVG currency emblem badges for USD, EUR, GBP, JPY, CHF, and SGD, a hand-crafted SVG smooth Bezier trend sparkline with soft linear area gradient, and clean Lucide icons.

## Tone
Crisp, transparent, luminous daylight fintech minimalism with calm precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-multi-currency-fx-converter-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
