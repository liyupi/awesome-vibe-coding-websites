---
name: "New Year SaaS Annual Pricing Campaign"
rounded: "none"
colors:
  obsidian_void: "#080A0E"
  carbon_slate: "#0F131B"
  elevated_graphite: "#161C27"
  champagne_volt: "#D9F96B"
  burnished_champagne_gold: "#E5C573"
  chalk_white: "#F4F6FA"
  cool_slate_steel: "#9CA6BA"
  signal_emerald: "#34D399"
  precision_hairline: "#222B3B"
typography:
  display_headlines_and_pricing_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_feature_lists_and_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_timers_roi_figures_voucher_codes_and_quote_ids: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max container width 1280px with 20px mobile / 40px desktop side gutters, 72px-96px section rhythm, 24px-28px card padding, and crisp 1px precision hairline dividers throughout."
radius: "Sharp precision-instrument geometry: 8px on primary buttons, inputs, and segmented tabs; 12px on pricing cards, calculator console, and modals; 999px only for compact status pills and live allocation badges."
---

# New Year SaaS Annual Pricing Campaign — Design System

## Overview
Build an ultra-high-conversion New Year Annual Plan promotional campaign landing page for [BRAND] ([PRODUCT_CATEGORY]). Designed in a precision obsidian-and-champagne-volt aesthetic so founders can swap every brand detail, pricing tier, seat formula, voucher code, testimonial, and FAQ inside one single src/content.ts file in five minutes. Features a live rolling New Year campaign countdown computed strictly via new Date() (zero hardcoded calendar years or fixed month-day dates), an interactive Hero Rate-Lock Telemetry Card, a localStorage-persisted Team Seat & Annual ROI Savings Calculator computing exact annual dollar/percentage savings plus payback weeks with an interactive 12-cycle SVG cost curve, transparent Starter / Pro / Team / Lifetime pricing cards, an interactive Feature Unlock & Tool Consolidation Checklist, a filterable comparison matrix, founder proof wall, FAQ accordion, subtle Web Audio tactile clicks with top-bar mute toggle, and a printable CFO Quote Preview modal.

- Audience: Engineering leaders, SaaS founders, indie makers, and FinOps decision-makers evaluating annual software upgrades during a seasonal rate-lock window.
- Tone: Razor-sharp, transparent, financial-grade technical clarity — concrete numbers, zero inflated marketing fluff, calm confidence.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Void** `#080A0E` — Primary dark precision canvas background
- **Carbon Slate** `#0F131B` — Pricing cards, calculator console, comparison table, and quote modal surfaces
- **Elevated Graphite** `#161C27` — Highlighted Pro tier card, active segmented controls, and interactive input surfaces
- **Champagne Volt** `#D9F96B` — Signature New Year high-signal accent for primary CTAs, savings curve, active toggles, and key dollar readouts (paired with #080A0E text)
- **Burnished Champagne Gold** `#E5C573` — Secondary New Year flagship accent for Founder Lifetime Pass border, rate-lock badge, and campaign framing
- **Chalk White** `#F4F6FA` — Primary display typography, headings, and crisp numeric figures
- **Cool Slate Steel** `#9CA6BA` — Body copy, plan subtitles, chart axis labels, and comparison specs with WCAG AA contrast
- **Signal Emerald** `#34D399` — Unlocked savings pills, included feature checkmarks, voucher confirmed badges, and SLA indicators
- **Precision Hairline** `#222B3B` — Crisp 1px structural card borders, matrix dividers, and SVG chart gridlines

## Typography
- **Display headlines and pricing numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body copy, feature lists, and controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Countdown timers, ROI figures, voucher codes, and quote IDs** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max container width 1280px with 20px mobile / 40px desktop side gutters, 72px-96px section rhythm, 24px-28px card padding, and crisp 1px precision hairline dividers throughout.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Precision code-drawn technical and financial visuals: a live-updating Hero Rate-Lock Telemetry Card with dual-curve SVG spend comparison, an interactive 12-cycle Cumulative Cost & Break-Even SVG chart with hoverable milestone tooltips, a circular SVG Tool-Consolidation Readiness Gauge, geometric brand mark, and crisp Lucide iconography — zero stock photography or generic neon blobs.

## Shapes
- Border radius: Sharp precision-instrument geometry: 8px on primary buttons, inputs, and segmented tabs; 12px on pricing cards, calculator console, and modals; 999px only for compact status pills and live allocation badges. (token: `none`)

## Components
- Dynamic Rolling Campaign Countdown Strip & Sticky Precision Header (Full-width 38px countdown banner stacked over a 68px sticky header inside a 1280px container.)
- High-Contrast Campaign Hero & Live Rate-Lock Telemetry Console (12-column asymmetric hero grid (6 columns left pitch + CTAs, 6 columns right interactive telemetry console) with 40px desktop gap, stacking cleanly with full readability at 390px mobile.)
- Interactive Team Seat & Annual ROI Savings Calculator (#calculator) (12-column precision split console (5 columns interactive inputs left, 7 columns KPI tiles + interactive SVG cost curve right) inside a 1px Precision Hairline container.)
- Transparent 4-Tier Pricing Deck (#pricing) (4-column balanced card grid on desktop (2x2 on tablet, single stack on 390px mobile) with equal-height aligned CTA footers.)
- Interactive Feature Unlock & Tool-Consolidation Checklist (#unlock) (12-column split (7 columns 2-column checklist grid left, 5 columns sticky SVG readiness gauge card right).)
- Filterable Plan Comparison Matrix (#compare) (Full-width 1280px bordered table on desktop with sticky tier header row; compact dual-tier comparison view on 390px mobile.)

## Do's and Don'ts
- Don't: Never write any four-digit calendar year or fixed month-and-day calendar date anywhere in UI copy, countdown strips, chart axes (use M1-M12 cycle labels), invoices, testimonials, or FAQs; compute all campaign countdowns dynamically via new Date().
- Don't: Never mention real commercial SaaS companies, cloud vendors, payment processors, or trademarked product names.
- Don't: No backend calls, no external API requests, no checkout redirects, no external font/script CDNs, and no hotlinked external image URLs.
- Don't: No source maps in production build (sourcemap: false) and keep dist/ cleanly under 20 MB.
- Don't: Never use blue-purple AI clichés, heavy neon outer glows, blurred gradient soup, emoji icons, or generic placeholder copy.
- Don't: Never hide sections with clip-path or opacity: 0 waiting on IntersectionObserver; keep content immediately visible and respect prefers-reduced-motion.
- Don't: Guarantee zero horizontal overflow and >= 44px touch targets on 390px mobile viewports alongside crisp precision alignment at 1440x900 desktop.
- Don't: Document all bundled packages/assets cleanly in ASSETS.md at the project root.

## Motion
- Rolling New Year campaign countdown ticks every 1000ms using tabular-nums with subtle separator pulse and zero layout shift.
- Team Seat slider and ROI assumptions interpolate annual dollar savings, payback weeks, and SVG cost-trajectory paths smoothly (180ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by subtle Web Audio dial ticks.
- Billing cycle segmented switch glides a crisp Champagne Volt highlight pill beneath the active mode with instant price recalculation across all four tiers.
- Feature Unlock Checklist dynamically animates the circular SVG consolidation readiness ring and updates the recommended tier badge on each toggle.
- All motion respects prefers-reduced-motion: reduce by switching to crisp instant state updates without transforms.

## Imagery
Precision code-drawn technical and financial visuals: a live-updating Hero Rate-Lock Telemetry Card with dual-curve SVG spend comparison, an interactive 12-cycle Cumulative Cost & Break-Even SVG chart with hoverable milestone tooltips, a circular SVG Tool-Consolidation Readiness Gauge, geometric brand mark, and crisp Lucide iconography — zero stock photography or generic neon blobs.

## Tone
Razor-sharp, transparent, financial-grade technical clarity — concrete numbers, zero inflated marketing fluff, calm confidence.

---
— Prompt by VibeFather · https://vibefather.ai/t/new-year-saas-annual-pricing-campaign · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
