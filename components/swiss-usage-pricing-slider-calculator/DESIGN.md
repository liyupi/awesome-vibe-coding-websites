---
name: "Swiss Usage Pricing Slider Calculator"
rounded: "none"
colors:
  swiss_alabaster_stage: "#F5F4F0"
  drafting_paper_white: "#FFFFFF"
  carbon_swiss_ink: "#161614"
  signal_vermilion: "#E03C28"
  hairline_structural_rule: "#D8D5CC"
  graphite_slate_ink: "#5A5852"
  recessed_alabaster_cell: "#EFECE5"
  savings_forest_green: "#166534"
  archival_drafting_grey: "#E6E4DC"
  nocturnal_swiss_dark: "#121211"
typography:
  tabular_grotesque_price_numerals_tier_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_billing_toggle_sla_note_action_button: { family: "Inter", weights: [400, 500, 600, 700] }
  index_stamp_tick_values_unit_cost_metrics_tsx_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage placing ONE sharp-cornered Swiss usage pricing calculator dead-center with generous #F5F4F0 breathing space on all sides. Desktop card width clamp(460px, 38vw, 540px) with 24px cell padding, crisp 1px interior rules separating 5 structural horizontal bands, and >=44px touch targets. Mobile 390x844 spans calc(100vw - 28px) with 18px cell padding and 0px horizontal overflow. Outer bottom-right chrome pill pins strictly at 16px inset (bottom-4 right-4)."
radius: "2px architectural corner radius on outer Swiss card shell, Monthly/Annual switch frame, and primary CTA button; 0px razor-sharp corners on exposed hairline dividers and Vernier ruler tick marks; 1px subtle bevel on machined slider cursor thumb; 2px sharp capsule on bottom-right corner chrome pill and Controls popover."
---

# Swiss Usage Pricing Slider Calculator — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform Swiss alabaster canvas (#F5F4F0) with zero permanent headers, navbars, hero copy, sidebars, or footers. Presents ONE sharp-cornered (0-2px radius) Swiss usage pricing calculator card built with exposed 1px hairline structural dividers (#161614 and #D8D5CC), a bold tabular grotesque price readout, a Monthly/Annual (-20%) crisp switch, a calibrated 8-step magnetic range slider from 10K to 5M [UNIT_LABEL] with signal-vermilion (#E03C28) progress fill and precision Vernier tick marks, a live 3-column unit-cost breakdown strip, and user-gesture mechanical detent Web Audio clicks. Optional canvas finish, currency, mute, and copyable shadcn/Tailwind React TypeScript code drawer fold cleanly into a single collapsed bottom-right floating corner pill wrapped in data-vf-stage-chrome.

- Audience: SaaS product teams, developer-tool founders, and frontend design engineers building high-conversion metered billing widgets in React and Tailwind CSS.
- Tone: Disciplined, Swiss-grid architectural, ultra-legible, tactile, and mechanically exact — inspired by classic Swiss typography and precision Vernier measuring instruments.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Swiss Alabaster Stage** `#F5F4F0` — Default uniform 100dvh pure solid studio backdrop
- **Drafting Paper White** `#FFFFFF` — Crisp architectural pricing calculator card surface
- **Carbon Swiss Ink** `#161614` — Primary display numerals, 1px structural outer frame, active toggle fill, and Vernier thumb (>16:1 contrast)
- **Signal Vermilion** `#E03C28` — Magnetic slider active progress fill, Vernier thumb index hairline, active tier dot, and primary hover accent
- **Hairline Structural Rule** `#D8D5CC` — Exposed 1px interior architectural dividers and slider track rail
- **Graphite Slate Ink** `#5A5852` — Secondary labels, tick numerals, and unit-cost captions (>6.5:1 contrast)
- **Recessed Alabaster Cell** `#EFECE5` — Subtle tint for the inactive toggle well and unit-cost breakdown strip
- **Savings Forest Green** `#166534` — High-contrast annual 20% discount readout and locked-estimate confirmation indicator
- **Archival Drafting Grey** `#E6E4DC` — Alternate studio canvas finish option in Controls popover
- **Nocturnal Swiss Dark** `#121211` — Alternate high-contrast dark Swiss studio finish option in Controls popover

## Typography
- **Tabular grotesque price numerals & tier headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI labels, billing toggle, SLA note & action button** — Inter (OFL), weights 400/500/600/700. Self-host the font files.
- **Index stamp, tick values, unit-cost metrics & TSX snippet** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage placing ONE sharp-cornered Swiss usage pricing calculator dead-center with generous #F5F4F0 breathing space on all sides. Desktop card width clamp(460px, 38vw, 540px) with 24px cell padding, crisp 1px interior rules separating 5 structural horizontal bands, and >=44px touch targets. Mobile 390x844 spans calc(100vw - 28px) with 18px cell padding and 0px horizontal overflow. Outer bottom-right chrome pill pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-crafted Swiss International Style architectural geometry, 1px hairline structural rules, precision Vernier slider ticks, tabular typography, and Lucide vector icons — zero raster images or external URLs.

## Shapes
- Border radius: 2px architectural corner radius on outer Swiss card shell, Monthly/Annual switch frame, and primary CTA button; 0px razor-sharp corners on exposed hairline dividers and Vernier ruler tick marks; 1px subtle bevel on machined slider cursor thumb; 2px sharp capsule on bottom-right corner chrome pill and Controls popover. (token: `none`)

## Components
- Pure Swiss Alabaster Studio Stage (min-h-[100dvh] w-full bg-[#F5F4F0] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- Header Band & Monthly/Annual (-20%) Switch (Grid/flex split separated by crisp 1px #D8D5CC bottom border, px-5 sm:px-6 py-4 flex flex-wrap items-center justify-between gap-3.)
- Tabular Grotesque Price Readout Band (px-5 sm:px-6 py-6 border-b border-[#D8D5CC] flex items-end justify-between gap-4.)
- Calibrated Magnetic Stepped Range Slider Band (px-5 sm:px-6 py-6 border-b border-[#D8D5CC] flex flex-col gap-4.)
- Live Unit-Cost Breakdown Strip & Action Footer (3-column grid divide-x divide-[#D8D5CC] border-b border-[#D8D5CC] bg-[#EFECE5]/65; footer band px-5 sm:px-6 py-4 flex flex-wrap items-center justify-between gap-3.)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, FAQ, feature comparison grid, sidebar, or page footer outside the centered Swiss calculator card.
- Don't: Do NOT put viewport-wide gradients, dot matrices, or grid lines touching the outer #F5F4F0 studio backdrop perimeter; keep the outer studio backdrop strictly uniform solid #F5F4F0.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar dates or years (like 2024, 2025, or 2026) anywhere in UI copy or billing notes.
- Don't: Do NOT use real SaaS, cloud, or API company names or trademarks anywhere in UI copy or exported TSX.
- Don't: Do NOT load external CDN fonts, scripts, images, or external audio files; bundle all fonts via Fontsource with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT initialize or play Web Audio before the first user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow or overlapping slider tick labels at 390x844 mobile or 1440x900 desktop, and never hide the calculator behind IntersectionObserver opacity-0 gating.
- Don't: Do NOT import demo chrome inside SwissPricingCalculator.tsx or the exported Copy TSX snippet.

## Motion
- Magnetic stepped slider snap: dragging or clicking any calibrated tick snaps the machined Vernier thumb smoothly onto the exact tier notch with 150ms cubic-bezier(0.2, 0.9, 0.25, 1) ease-out while updating the signal-vermilion progress rail.
- Smooth tabular price interpolation: changing tiers or flipping Monthly/Annual animates the large Space Grotesk price figure smoothly over 220ms using tabular-nums with zero horizontal layout jitter.
- Monthly/Annual (-20%) crisp switch detent: sliding dark indicator bar transitions cleanly across the 2px bordered switch in 160ms while revealing the live annual savings line.
- Gesture-gated mechanical detent audio: crisp 9ms Web Audio Vernier ticks scaled subtly in pitch across the 8 volume tiers plus tactile switch clicks, muted cleanly from the data-vf-stage-chrome pill.
- Reduced-motion compliance: prefers-reduced-motion: reduce switches price and slider updates to immediate crisp transitions without overshoot.

## Imagery
100% crisp code-crafted Swiss International Style architectural geometry, 1px hairline structural rules, precision Vernier slider ticks, tabular typography, and Lucide vector icons — zero raster images or external URLs.

## Tone
Disciplined, Swiss-grid architectural, ultra-legible, tactile, and mechanically exact — inspired by classic Swiss typography and precision Vernier measuring instruments.

---
— Prompt by VibeFather · https://vibefather.ai/t/swiss-usage-pricing-slider-calculator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
