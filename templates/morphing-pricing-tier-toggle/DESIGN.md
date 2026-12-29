---
name: "Morphing Pricing Tier Toggle"
rounded: "full"
colors:
  obsidian_stage: "#0B0D12"
  graphite_card_surface: "#131722"
  recessed_track_well: "#0D1018"
  electric_amber: "#F59E0B"
  signal_mint: "#10B981"
  cobalt_indigo: "#4F6BFF"
  crisp_chalk_ink: "#F4F6FA"
  slate_muted_ink: "#94A0B8"
  studio_porcelain: "#F6F7FA"
typography:
  display_odometer_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_feature_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_math_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Calm studio grid centered within max-w-5xl; minimal top bar 56px tall desktop (52px mobile); hero stage centers the 460px-max-width pricing card with 24px–32px internal padding, 16px mobile outer margin, and balanced whitespace so the toggle, rolling odometer card, CTA, and 1-click Copy TSX action sit cleanly above the fold on both 1440x900 desktop and 390x844 mobile."
radius: "Card shell 24px (rounded-3xl), recessed toggle track 999px (rounded-full) with 4px inner inset, morphing active pill 999px (dynamically pinching slightly during travel), CTA button 14px, control chips 10px, savings pills 999px."
---

# Morphing Pricing Tier Toggle — Design System

## Overview
A standalone atomic UI component studio presenting one generously scaled, centered interactive pricing component for [BRAND]: a spring-animated Monthly / Annual / Lifetime billing cadence toggle linked to a rolling mechanical odometer price card with live savings badges, instant USD / EUR / GBP currency switching, seat scaling, subtle Web Audio tactile clicks, one unified 4-finish material bar, and a 1-click Copy TSX drawer outputting clean self-contained React + Tailwind code.

- Audience: [AUDIENCE] and frontend engineers inspecting, testing, and copying high-craft pricing primitives into React and Tailwind applications.
- Tone: Architectural, tactile, restrained, and mathematically precise — like a Swiss industrial component instrument rather than a noisy marketing page.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage** `#0B0D12` — Default studio background canvas with ultra-subtle 28px architectural dot matrix and restrained 6% top radial lift
- **Graphite Card Surface** `#131722` — Primary elevated pricing card body with 1px #252C3D hairline border and delicate inset top specular highlight
- **Recessed Track Well** `#0D1018` — Sunken segmented pill container housing the Monthly / Annual / Lifetime switcher
- **Electric Amber** `#F59E0B` — Active morphing toggle highlight accent, Lifetime value glow ring, and tactile focus halo
- **Signal Mint** `#10B981` — Live savings pill badge (Save 25% / Save 50%), verified feature checkmarks, and cadence confirmation pulse
- **Cobalt Indigo** `#4F6BFF` — Primary CTA button fill (paired with #FFFFFF text) and subtle transient spring border glow on cadence change
- **Crisp Chalk Ink** `#F4F6FA` — Primary headings, rolling odometer numerals, and active segment labels on dark finishes
- **Slate Muted Ink** `#94A0B8` — Secondary descriptors, billing math footnotes, and studio metadata (>5.5:1 WCAG AA contrast)
- **Studio Porcelain** `#F6F7FA` — Porcelain light finish canvas paired with #FFFFFF card surface, #111827 ink, #4B5563 subtext, and #047857 deep emerald savings badge

## Typography
- **Display & Odometer Numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Body & Feature Copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry, Math & TSX Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Calm studio grid centered within max-w-5xl; minimal top bar 56px tall desktop (52px mobile); hero stage centers the 460px-max-width pricing card with 24px–32px internal padding, 16px mobile outer margin, and balanced whitespace so the toggle, rolling odometer card, CTA, and 1-click Copy TSX action sit cleanly above the fold on both 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn architectural vector craft: custom geometric SVG emblem for [BRAND] in the header, crisp hairline grid background (CSS radial dot matrix at 3.5% opacity), refined low-opacity top studio lamp wash (<= 6% opacity — zero hard-edged gradient ribbons or giant glowing spheres), and Lucide SVG icons.

## Shapes
- Border radius: Card shell 24px (rounded-3xl), recessed toggle track 999px (rounded-full) with 4px inner inset, morphing active pill 999px (dynamically pinching slightly during travel), CTA button 14px, control chips 10px, savings pills 999px. (token: `full`)

## Components
- Minimal Studio Top Bar (Sticky top bar, 56px height on desktop and 52px on mobile, max-w-5xl centered container with 16px–24px horizontal padding, subtle 1px bottom hairline divider, single horizontal row that never wraps into two cramped lines on 390px mobile (on mobile, finish swatches render as crisp 22px tactile color dots inside one compact pill so brand, finishes, mute, and Copy TSX stay aligned on one clean bar).)
- Centered Atomic Pricing Stage (Centered flex column taking min-h-[calc(100svh-140px)] on desktop with comfortable vertical centering and compact mobile padding (pt-4 pb-6 on 390px) so the cadence toggle, entire rolling odometer price card, CTA, and Copy TSX header button all fit cleanly above the fold at 390x844 with zero overflow. PricingCard max-width 460px on desktop, 100% width with 16px gutters on mobile.)
- Compact Studio Control Dock (Centered pill dock (max-w-[540px], flex-wrap on narrow screens with comfortable 44px touch targets on mobile) resting 20px below the PricingCard inside the hero viewport on 1440x900 and neatly tucked right below the CTA on mobile.)
- Reconciled Math & Props Specification Strip (Max-w-5xl centered section separated by subtle 1px hairline border, 2-column grid on md+ (gap-6) collapsing to single column on mobile, generous breathing room, and compact 1-row footer with zero dates or third-party credits.)
- Interactive Copy TSX Code Drawer (Right-aligned slide-over panel (max-w-2xl desktop, full-height bottom/side sheet on 390px mobile) with sticky drawer header, syntax-tinted JetBrains Mono scrollable code pane, and zero horizontal page bleed.)

## Do's and Don'ts
- Don't: Do NOT display 'VibeFather', 'Template by VibeFather', or any third-party template marketplace credit anywhere in the visible UI, header, footer, or exported TSX code (omit the optional [CREDIT] footer link so the demo stays 100% white-label for [BRAND]).
- Don't: Do NOT include any calendar dates, copyright years, release timestamps, or real-world brand names anywhere in the visible UI, sample data, or copyable TSX strings.
- Don't: Do NOT include any external CDN URLs (no fonts.googleapis.com, unpkg, jsdelivr, external images, or remote script links) in index.html, CSS, TypeScript, OR inside the copyable TSX code drawer strings.
- Don't: Do NOT render duplicate theme/dark-light switchers: provide ONLY the single unified 4-finish FinishBar in the top bar.
- Don't: Do NOT place hard-edged blue-purple gradient ribbons, loud neon streaks, or giant competing glowing background spheres behind the component; keep studio lighting calm and <= 6–8% opacity.
- Don't: Do NOT leave any financial rounding discrepancy: Monthly, Annual (exact 25% off), and Lifetime (exact 18-month payback / 50% off 3-year monthly) must reconcile 100% across USD, EUR, GBP, and 1/3/5 seats from src/lib/pricingMath.ts.
- Don't: Do NOT show keyboard shortcut keycaps (<kbd>) on touch devices: hide all .kbd-hint elements under @media (hover: none), (pointer: coarse).
- Don't: Do NOT crowd mobile 390x844 viewports with tall hero marketing prose or multi-row stacked control bars that push the pricing card or Copy TSX button below the fold.
- Don't: Do NOT use bare directory links or external URLs for placeholder navigation; use href='#' only, zero backend/API calls, zero source maps in dist/, and keep base: './' in vite.config.ts.
- Don't: Do NOT copy source code or animations from restricted UI kits (such as Aceternity UI or Tailwind Plus); implement every spring, odometer strip, and Web Audio synthesizer cleanly from scratch.

## Motion
- Morphing cadence capsule slides across measured segment bounds using spring-like cubic-bezier(0.22, 1.24, 0.36, 1) over 360ms (adjustable via Snappy 240ms / Silky 440ms / Crisp 320ms physics presets), with a brief horizontal stretch and tactile press detent (scale 0.97) on pointer down.
- Rolling mechanical odometer translates each individual 0–9 digit reel vertically inside an overflow-hidden tabular-nums mask with staggered per-column durations (320ms + 45ms per digit column from left to right) so multi-digit transitions cascade smoothly without layout shift.
- Switching billing cadence triggers a restrained 520ms radial border glow bloom around the pricing card edge in Signal Mint (Annual), Electric Amber (Lifetime), or Cobalt Indigo (Monthly) at <= 32% peak opacity.
- Savings pill cross-fades and springs vertically (translateY 6px to 0, 260ms) when changing between Monthly, Annual, and Lifetime, while never clipping or shifting the card header height.
- Synthesized Web Audio API mechanical switch click (short filtered triangle + high-pass noise transient at 18ms) on toggle press and crisp softer detent ticks on currency/seat/finish change; initialized strictly after first user gesture and controlled by a top-bar mute button.
- All motion respects prefers-reduced-motion: reduce by disabling spring overshoot, digit reel vertical travel, and ambient glow animations in favor of crisp 120ms opacity transitions.

## Imagery
100% code-drawn architectural vector craft: custom geometric SVG emblem for [BRAND] in the header, crisp hairline grid background (CSS radial dot matrix at 3.5% opacity), refined low-opacity top studio lamp wash (<= 6% opacity — zero hard-edged gradient ribbons or giant glowing spheres), and Lucide SVG icons.

## Tone
Architectural, tactile, restrained, and mathematically precise — like a Swiss industrial component instrument rather than a noisy marketing page.

---
— Prompt by VibeFather · https://vibefather.ai/t/morphing-pricing-tier-toggle · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
