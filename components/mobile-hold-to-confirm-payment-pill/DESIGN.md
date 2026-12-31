---
name: "Mobile Hold-to-Confirm Payment Pill"
rounded: "full"
colors:
  pure_obsidian_stage: "#07090E"
  machined_onyx_chassis: "#0E121B"
  recessed_titanium_well: "#151B28"
  molten_emerald_core: "#10B981"
  brushed_champagne_gold: "#E5B85B"
  luminous_pale_gold_glint: "#FDE68A"
  crisp_alabaster_ink: "#F8FAFC"
  refined_slate_silver: "#94A3B8"
  architectural_rim_hairline: "#1F2937"
typography:
  capsule_brand_title_recipient_line_72px_hold_pill_label_verified_state_headline_and_controls_code_drawer_headings: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  44px_tabular_payment_amount_live_countdown_percentage_badge_1_2s_0_5s_58_masked_vault_digits_and_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh flex-centered studio stage with minimum 20px outer padding on mobile and generous gallery breathing room on 1440x900 desktop; standalone dark luxury payment capsule fixed at max-w-[404px] w-full with 24px interior padding so the 72px-tall hold pill anchors the visual weight."
radius: "32px outer machined obsidian capsule, 9999px full capsule geometry for the 72px Hold-to-Confirm Pill, 44px circular inner biometric crest medallion, and 9999px collapsed bottom-right Controls & Code corner pill."
---

# Mobile Hold-to-Confirm Payment Pill — Design System

## Overview
A zero-chrome pure obsidian minimalist stage (#07090E) showcasing ONE atomic Mobile Press-and-Hold Payment Confirmation Pill component for [BRAND] (transferring [AMOUNT] to [RECIPIENT], default hold duration [HOLD_DURATION]s). Holding pointer, touch, or Space/Enter smoothly sweeps a molten emerald-gold radial fill and luminous SVG rounded-pill perimeter edge trace with a glowing leading glint around a generously scaled 72px machined pill, morphing at 100% via spring physics into a verified checkmark burst with radiating gold-emerald sparks and a subtle synthesized Web Audio confirmation chime. Tucks a single compact Controls & Code pill strictly at fixed bottom-4 right-4 with data-vf-stage-chrome (collapsed by default) offering Reset, speed/theme/accent controls, audio mute, and copyable React/Tailwind/shadcn TSX.

- Audience: Design engineers, fintech UI specialists, and React developers building tactile high-value confirmation controls with obsidian-gold luxury polish and physical spring responsiveness.
- Tone: Horology-inspired private banking minimalism: matte pitch obsidian surfaces, brushed titanium bevels, molten emerald and brushed champagne-gold luminescence, crisp tabular numerals, and deliberate tactile weight.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#07090E` — Default zero-chrome full-viewport pitch-dark studio canvas (switchable to Porcelain Luxury #FAFAFA in Controls)
- **Machined Onyx Chassis** `#0E121B` — Centered floating payment confirmation capsule with subtle top specular chamfer highlight and deep ambient elevation shadow
- **Recessed Titanium Well** `#151B28` — Unfilled interior track of the 72px hold-to-confirm pill with crisp inset bezel shadow
- **Molten Emerald Core** `#10B981` — Primary emerald radial progress wave, verified checkmark halo, and active authorization aura
- **Brushed Champagne Gold** `#E5B85B` — Luxury metallic gradient partner for the luminous SVG perimeter sweep, leading spark particles, and resting bevel sheen
- **Luminous Pale Gold Glint** `#FDE68A` — High-intensity travelling edge highlight tip and checkmark burst core specular flash
- **Crisp Alabaster Ink** `#F8FAFC` — 44px tabular payment amount, primary pill command text, and verified status heading (high contrast on dark)
- **Refined Slate Silver** `#94A3B8` — Recipient line, masked fictional vault label ('Treasury Vault •••• 4820'), and 12px hold cue typography (WCAG AA compliant)
- **Architectural Rim Hairline** `#1F2937` — 1px machined capsule borders, subtle horizontal ledger divider, and collapsed corner pill rim

## Typography
- **Capsule brand title, recipient line, 72px hold pill label, verified state headline, and Controls/Code drawer headings** — Plus Jakarta Sans (OFL), weights 500/600/700. Self-host the font files.
- **44px tabular payment amount, live countdown & percentage badge ('1.2s' / '0.5s · 58%'), masked vault digits, and TSX code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh flex-centered studio stage with minimum 20px outer padding on mobile and generous gallery breathing room on 1440x900 desktop; standalone dark luxury payment capsule fixed at max-w-[404px] w-full with 24px interior padding so the 72px-tall hold pill anchors the visual weight.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn SVG geometric vault crest, rounded-pill perimeter sweep glow, biometric ring medallion, animated SVG verification checkmark with radiating geometric micro-sparks, and lucide-react icons. Zero external images, zero real bank or card network logos.

## Shapes
- Border radius: 32px outer machined obsidian capsule, 9999px full capsule geometry for the 72px Hold-to-Confirm Pill, 44px circular inner biometric crest medallion, and 9999px collapsed bottom-right Controls & Code corner pill. (token: `full`)

## Components
- Pure Obsidian Zero-Chrome Studio Stage (min-h-[100dvh] w-full flex items-center justify-center p-4 sm:p-8 relative overflow-hidden bg-[#07090E] text-[#F8FAFC])
- Machined Payment Capsule & 72px Hold-to-Confirm Pill (w-full max-w-[404px] rounded-[32px] border border-white/[0.09] bg-[#0E121B] p-6 shadow-[0_32px_90px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.1)] relative; generous 72px-tall rounded-full interactive pill button (w-full h-[72px] touch-none select-none cursor-pointer) with overlaid exact-fit SVG perimeter beam and overflow-hidden molten radial fill layer.)
- Collapsed Corner Controls & Code Pill (fixed bottom-4 right-4 z-40 with data-vf-stage-chrome attribute; compact h-10 rounded-full dark-glass pill with 1px border-white/10 and backdrop-blur-md; popover and code drawer anchor upward at bottom-16 right-4 without ever shifting the centered payment capsule.)

## Do's and Don'ts
- Don't: Do not add any top navigation bar, page header, hero marketing title, explanatory blurb, sidebar, or page footer outside the centered payment confirmation capsule.
- Don't: Do not include any real payment network logos, card scheme marks (no Visa, Mastercard, Amex, Apple Pay, Stripe, PayPal), or real bank names anywhere in code or UI.
- Don't: Do not draw a fake smartphone frame, bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do not hardcode any calendar year (such as 2024, 2025, 2026, or 2027) or calendar date anywhere in receipts, metadata, code comments, or UI copy.
- Don't: Do not leave the Controls popover or Code drawer expanded on initial load; both must start strictly collapsed inside the bottom-right corner pill tagged with data-vf-stage-chrome.
- Don't: Do not use tiny low-contrast micro-text below 12px; keep all captions, vault digits, and timer readouts at 12px or larger with >= 4.5:1 contrast against dark obsidian surfaces.
- Don't: Do not instantiate or resume Web Audio AudioContext on initial page load; initialize strictly inside a user pointer, click, or keyboard gesture to guarantee zero console errors or autoplay warnings.
- Don't: Do not load external CDN fonts, scripts, stylesheets, or remote images; bundle all Fontsource fonts locally with zero external network requests.
- Don't: Do not emit source maps in production (sourcemap: false) and do not copy src/ files into dist/.
- Don't: Do not mention VibeFather anywhere inside the payment component UI copy.

## Motion
- Physical press detent on pointerdown/touchstart/keydown (pill scales subtly to 0.978 with deeper inner rim compression) and spring overshoot settle (1.028 -> 1.0) upon 100% confirmation
- Continuous 60fps molten emerald-to-champagne-gold radial progress wave sweeping smoothly across the pill interior synchronized 1:1 with the SVG rounded-pill perimeter edge stroke and travelling specular glint dot
- Elastic damped rollback animation if the user releases before 100%, smoothly draining the perimeter trace and radial glow back to idle without abrupt snapping
- Verified checkmark burst choreography: left medallion icon morphs into a crisp drawn SVG checkmark, 12 emerald-gold radial micro-sparks burst outward with cubic ease-out decay, and the pill glows softly in emerald-gold Verified state until Reset or Replay

## Imagery
100% code-drawn SVG geometric vault crest, rounded-pill perimeter sweep glow, biometric ring medallion, animated SVG verification checkmark with radiating geometric micro-sparks, and lucide-react icons. Zero external images, zero real bank or card network logos.

## Tone
Horology-inspired private banking minimalism: matte pitch obsidian surfaces, brushed titanium bevels, molten emerald and brushed champagne-gold luminescence, crisp tabular numerals, and deliberate tactile weight.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-hold-to-confirm-payment-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
