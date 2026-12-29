---
name: "Usage Credit Tier Slider Checkout"
rounded: "full"
colors:
  studio_alabaster: "#F8FAFC"
  porcelain_card: "#FFFFFF"
  obsidian_slate: "#0F172A"
  cobalt_pulse: "#2563EB"
  mint_ledger: "#059669"
  emerald_wash: "#ECFDF5"
  mist_rail: "#F1F5F9"
  slate_muted: "#475569"
  hairline_silver: "#E2E8F0"
typography:
  display_ui_controls: { family: "Plus Jakarta Sans", weights: [500, 600, 700, 800] }
  tabular_pricing_numerals_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) framing a single checkout card constrained to max-w-[520px] w-full with 24px internal padding on desktop (20px on 390px mobile), 20px vertical rhythm between major zones, and 16px inset for the bottom-right corner chrome pill."
radius: "24px outer checkout card radius, 14px inner breakdown tray and tier chip radius, 12px primary CTA button radius, and full pill radius (9999px) for cadence switcher, savings badges, slider track, and corner chrome controls."
---

# Usage Credit Tier Slider Checkout — Design System

## Overview
A standalone, museum-grade metered billing checkout component for [BRAND] that lets customers purchase [UNIT_NAME] packs through a tactile spring-detent volume slider with live tier discount unlocks, rolling tabular-numeral price updates, an auto-refill bonus toggle, and a simulated instant receipt state—staged alone on a pure uniform daylight canvas with a minimal corner chrome pill for presets, sound toggle, and copyable TSX code.

- Audience: Founders, product engineers, and design engineers building usage-based AI apps, API platforms, or compute dashboards who want a high-converting credit top-up checkout widget they can preview and copy directly.
- Tone: Crisp, luminous, precise, and trustworthy fintech craft with tactile restraint and zero clutter.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Studio Alabaster** `#F8FAFC` — Flat uniform full-viewport studio canvas backdrop with zero patterns or outer chrome
- **Porcelain Card** `#FFFFFF` — Primary checkout card surface with layered hairline rim and soft optical elevation
- **Obsidian Slate** `#0F172A` — Primary hero price numerals, headings, active slider thumb core, and primary CTA button fill
- **Cobalt Pulse** `#2563EB` — Active slider track gradient endpoint, active tier milestone border, keyboard focus ring, and interactive accent
- **Mint Ledger** `#059669` — Unlocked discount badges, savings highlight pill text, slider origin hue, and purchase confirmation seal
- **Emerald Wash** `#ECFDF5` — Soft luminous tint behind active volume discount pills and unlocked savings callouts
- **Mist Rail** `#F1F5F9` — Unfilled slider track trough, cadence toggle well, and compact breakdown ledger tray
- **Slate Muted** `#475569` — Secondary unit pricing captions, tier thresholds, and ledger labels maintaining >= 7:1 WCAG AA contrast
- **Hairline Silver** `#E2E8F0` — Crisp 1px structural borders, ledger dividers, and corner pill outline

## Typography
- **Display & UI Controls** — Plus Jakarta Sans (OFL), weights 500/600/700/800. Self-host the font files.
- **Tabular Pricing Numerals & TSX Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered stage (min-h-[100dvh] flex items-center justify-center p-4 sm:p-8) framing a single checkout card constrained to max-w-[520px] w-full with 24px internal padding on desktop (20px on 390px mobile), 20px vertical rhythm between major zones, and 16px inset for the bottom-right corner chrome pill.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure code-crafted vector UI: custom inline SVG geometric brand mark for [BRAND], crisp 1.5px stroke icons from lucide-react, subtle radial emerald-cobalt sheen along the top 2px hairline of the card, and zero external bitmaps or photographic dependencies.

## Shapes
- Border radius: 24px outer checkout card radius, 14px inner breakdown tray and tier chip radius, 12px primary CTA button radius, and full pill radius (9999px) for cadence switcher, savings badges, slider track, and corner chrome controls. (token: `full`)

## Components
- Pure Studio Canvas Stage (Full viewport height flex container (min-h-[100dvh] w-full flex items-center justify-center bg-[#F8FAFC] px-4 py-8 sm:px-8) centering the single interactive checkout card at realistic production component dimensions (w-full max-w-[520px]) with zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.)
- Checkout Card Header & Cadence Switch (Responsive flex row on desktop (justify-between items-center gap-3) stacking cleanly into two balanced rows on 390px mobile; segmented toggle uses a Mist Rail (#F1F5F9) pill container with a sliding white elevated active indicator.)
- Live Price Readout & Effective Unit Cost (Two-column metric header (flex flex-wrap items-end justify-between gap-3) with clear visual hierarchy so total cost anchors left and per-unit rate + savings anchor right; adapts cleanly on 390px without clipping or wrapping mid-number.)
- Spring-Detent Volume Slider & Tier Unlock Rail (Full-width interactive rail with generous 44px touch hit area (for effortless thumb dragging on 390px mobile), followed by a 4-column tier chip grid on desktop (grid-cols-2 sm:grid-cols-4 gap-2) so each tier remains legible and >= 44px tall on mobile.)
- Breakdown Ledger & Instant Checkout CTA (Rounded-14px ledger card with 12px padding and aligned left/right tabular rows, followed by a 48px-tall full-width CTA button and a muted single-line security/rollover caption ('Instant balance credit · Unused credits roll over automatically').)
- Corner Stage Chrome Pill & TSX Code Drawer (Fixed bottom-right wrapper (fixed bottom-4 right-4 z-40) with attribute data-vf-stage-chrome='' styled as a translucent porcelain pill (bg-white/90 backdrop-blur-md border border-[#E2E8F0] rounded-full p-1 shadow-sm flex items-center gap-1). The code drawer stays closed by default so the stage remains 100% pure on initial load and opens as a 460px-wide right sheet (full-width sheet on 390px mobile) also carrying data-vf-stage-chrome=''.)

## Do's and Don'ts
- Don't: Do not add page headers, navigation bars, marketing hero text, feature grids, testimonials, or footers around the standalone component—keep the viewport a pure uniform #F8FAFC studio canvas.
- Don't: Do not omit the exact attribute data-vf-stage-chrome on the bottom-right corner chrome pill wrapper and its collapsible code drawer overlay.
- Don't: Do not distort or stretch the checkout card to 1440px wide; keep it at realistic reusable UI width (max-w-[520px]) centered on the studio stage.
- Don't: Do not start the component in an empty, zero-credit, or collapsed state; always open directly in the rich active Growth tier state (250,000 credits, 20% discount unlocked).
- Don't: Do not include any real payment processor names, card network logos, competitor names, or calendar years/dates anywhere in the UI copy or sample receipts.
- Don't: Do not load external Google Fonts, CDN scripts, remote images, or external audio files; self-host all Fontsource fonts and synthesize detent sounds purely via Web Audio API.
- Don't: Do not ship source maps or backend API calls; set build.sourcemap: false and base: './' in vite.config.ts and keep all interactions 100% client-side.
- Don't: Do not allow horizontal overflow or cramped controls at 390x844 mobile; keep touch targets >= 44px and tabular numerals aligned.

## Motion
- Spring-detent slider thumb glides with stiffness 420 and damping 32, scaling subtly from 1 to 1.08 on pointer press and snapping smoothly when pulled within 2.5% of a tier threshold.
- Rolling tabular numeral transitions animate individual price and unit-rate updates over 180ms cubic-bezier(0.22, 1, 0.36, 1) with zero horizontal width jitter (font-variant-numeric: tabular-nums).
- Tier unlock badge triggers a 260ms micro-spring pop (scale 0.94 to 1.04 to 1) and emerald glow pulse whenever the slider crosses into a higher discount bracket.
- Checkout CTA transitions seamlessly via AnimatePresence (240ms) from purchase mode into an inline verified receipt state with an SVG path-drawn checkmark.
- All spring animations collapse to instant clean transitions when prefers-reduced-motion is enabled.

## Imagery
Pure code-crafted vector UI: custom inline SVG geometric brand mark for [BRAND], crisp 1.5px stroke icons from lucide-react, subtle radial emerald-cobalt sheen along the top 2px hairline of the card, and zero external bitmaps or photographic dependencies.

## Tone
Crisp, luminous, precise, and trustworthy fintech craft with tactile restraint and zero clutter.

---
— Prompt by VibeFather · https://vibefather.ai/t/usage-credit-tier-slider-checkout · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
