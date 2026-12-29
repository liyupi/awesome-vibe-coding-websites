---
name: "Mobile Smart Tip Split Calculator Card"
rounded: "full"
colors:
  warm_alabaster: "#F7F4EE"
  cotton_paper: "#FFFDF9"
  rag_receipt_cream: "#F6F1E6"
  warm_bone_hairline: "#E4DCCE"
  espresso_ink: "#1F1A16"
  burnt_terracotta: "#C4572B"
  olive_sage: "#3D6B52"
  muted_stone: "#70655B"
typography:
  bistro_header_wordmark_editorial_accent: { family: "Newsreader Variable", weights: [500, 600] }
  controls_tip_pills_stepper_labels_cta_button: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  bill_input_receipt_line_items_check_tag_rolling_per_person_odometer: { family: "JetBrains Mono Variable", weights: [400, 500, 600, 700] }
spacing: "Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component width w-full max-w-[392px], compact vertical rhythm keeping total card height around 620px–660px so the entire serrated receipt bottom edge and Copy CTA remain completely unclipped with generous breathing margins inside 1440x900 desktop and 390x844 mobile."
radius: "Upper calculator card 24px top corners (rounded-t-[24px]) seamlessly bridged via semicircular paper punch notches into the serrated SVG receipt bottom edge; bill input well 16px (rounded-[16px]), tip pill track 14px (rounded-[14px]), tip pills 11px (rounded-[11px]), stepper buttons full circle (9999px), Copy CTA 14px (rounded-[14px]), corner Controls/Code pill full pill (9999px)."
---

# Mobile Smart Tip Split Calculator Card — Design System

## Overview
A standalone, zero-chrome mobile interactive restaurant tip and split-bill receipt card for [BRAND], centered on a warm alabaster (#F7F4EE) studio canvas. Features an editable tabular bill input, spring-animated tactile tip percentage pills (10% / 15% / 18% / 22% + Custom), a diner headcount stepper with optional Round Up toggle, an animated serrated-edge rag-paper receipt slip with a rolling digit odometer for the per-person share, a Copy Split Summary CTA with crisp inline toast feedback, optional gesture-unlocked Web Audio paper ticks, and a compact fixed bottom-4 right-4 Controls & Code pill.

- Audience: Mobile UI engineers, product designers, and consumer dining or fintech teams building tactile calculators, split-check flows, and micro-interactive receipt components.
- Tone: Warm cotton-paper craft, tactile hospitality minimalism, quiet editorial restraint, and precision numeric legibility.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F7F4EE` — Pure zero-chrome studio canvas backdrop with soft daylight warmth
- **Cotton Paper** `#FFFDF9` — Primary tactile calculator card chassis surface
- **Rag Receipt Cream** `#F6F1E6` — Subtle contrast surface for the recessed tip track, bill well, and animated serrated receipt slip
- **Warm Bone Hairline** `#E4DCCE` — 1px tactile dividers, dashed tear perforation, and recessed pill borders
- **Espresso Ink** `#1F1A16` — Primary ink, active tip pill background, per-person odometer numerals, and primary CTA surface
- **Burnt Terracotta** `#C4572B` — Warm tactile highlight for focused input ring, tip hospitality badge, and subtle accent icons
- **Olive Sage** `#3D6B52` — Copied confirmation toast badge and active Round Up indicator dot
- **Muted Stone** `#70655B` — Secondary receipt labels, table check code, and muted metadata copy

## Typography
- **Bistro header wordmark & editorial accent** — Newsreader Variable (OFL), weights 500/600. Self-host the font files.
- **Controls, tip pills, stepper labels & CTA button** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Bill input, receipt line items, check tag & rolling per-person odometer** — JetBrains Mono Variable (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport centered zero-chrome studio stage (min-h-[100dvh] w-full flex items-center justify-center px-4 py-6 on 390px mobile, p-8 on 1440px desktop) with strict 0px horizontal overflow. Standalone component width w-full max-w-[392px], compact vertical rhythm keeping total card height around 620px–660px so the entire serrated receipt bottom edge and Copy CTA remain completely unclipped with generous breathing margins inside 1440x900 desktop and 390x844 mobile.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn cotton paper stationery aesthetic: subtle CSS micro-paper tone contrast, clean semicircular receipt perforation cutouts along the dashed tear line, razor-sharp inline SVG serrated zig-zag bottom paper edge with matching soft drop shadow filter, Lucide React iconography, and zero external images or URLs.

## Shapes
- Border radius: Upper calculator card 24px top corners (rounded-t-[24px]) seamlessly bridged via semicircular paper punch notches into the serrated SVG receipt bottom edge; bill input well 16px (rounded-[16px]), tip pill track 14px (rounded-[14px]), tip pills 11px (rounded-[11px]), stepper buttons full circle (9999px), Copy CTA 14px (rounded-[14px]), corner Controls/Code pill full pill (9999px). (token: `full`)

## Components
- Zero-Chrome Warm Alabaster Studio Stage (Full-viewport centered flex canvas (`min-h-[100dvh] w-full flex items-center justify-center overflow-x-hidden px-4 py-6 sm:p-8`) presenting ONLY the standalone centered Mobile Smart Tip Split Calculator Card (`w-full max-w-[392px]`, 0px horizontal overflow at 390x844 and 1440x900).)
- Tactile Bill Input, Tip Percentage Pills & Diner Stepper (Clean vertical stack inside `rounded-t-[24px]` `#FFFDF9` card with `1px` `#E4DCCE` border, 18px–20px internal padding, 14px section rhythm, and crisp accessible >=44px touch targets on tip pills and stepper controls.)
- Animated Serrated Receipt Preview & Copy Split CTA (Seamless lower continuation of the `max-w-[392px]` card ending in a crisp 10px–12px SVG serrated sawtooth bottom edge (`filter: drop-shadow(...)`), keeping overall card height compact so bottom teeth sit comfortably above the viewport floor.)
- Floating Corner Controls & Code Chrome (Outer wrapper strictly `fixed bottom-4 right-4 z-50` with `data-vf-stage-chrome`; upward-opening tactile paper popover drawers (`w-[320px]` for Controls, `w-[440px]` for Code, `max-w-[calc(100vw-32px)]`) with Escape and outside-click dismiss.)

## Do's and Don'ts
- Don't: Do NOT add any outer page title, navbar, hero description, marketing paragraphs, or page footer outside the centered standalone receipt card component.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers.
- Don't: Do NOT place any VibeFather branding or credit on the #F7F4EE studio canvas; place the optional [CREDIT] link strictly inside the Controls drawer footer.
- Don't: Do NOT draw a fake smartphone hardware frame, bezel, notch, Dynamic Island, or mobile OS status bar around the card.
- Don't: Do NOT clip the serrated receipt bottom edge on either 1440x900 desktop or 390x844 mobile; keep vertical card proportions balanced and compact.
- Don't: Do NOT mention any real payment apps, POS companies, restaurant chains, or competitor names anywhere in copy, comments, or code.
- Don't: Do NOT display any calendar dates, years, or clock timestamps anywhere on the receipt or UI.
- Don't: Do NOT load external fonts, images, CDN scripts, remote audio files, or backend APIs — bundle fonts via Fontsource and synthesize optional clicks locally via Web Audio API.
- Don't: Do NOT emit source maps (`build.sourcemap: false`) and ensure strict 0px horizontal overflow at 390x844 mobile and 1440x900 desktop.

## Motion
- Shared-layout Motion spring (stiffness 500, damping 36, mass 0.72) smoothly slides the Espresso Ink (#1F1A16) active selection pill across 10% / 15% / 18% / 22% / Custom with a crisp press scale detent (0.97)
- Per-person total uses a dedicated per-character vertical digit-strip odometer (stiffness 420, damping 32) so each changing numeral rolls smoothly up or down with tabular-nums alignment and zero layout jitter
- Serrated cotton paper receipt slip responds to tip, bill, or diner edits with a subtle vertical micro-settle spring (y: -2px -> 0px) and gentle opacity pulse on the updated line item, keeping the zig-zag serrated bottom edge crisp at all times
- Diner headcount stepper buttons apply a tactile press compression (scale 0.92) and pop the numeric guest pill cleanly while recalculating the per-person odometer in real time
- Clicking Copy Split Summary morphs the CTA icon smoothly into a checkmark and springs up a compact Olive Sage (#3D6B52) confirmation toast ('Split summary copied') that auto-dismisses after 2.4s
- All springs and digit rolls honor prefers-reduced-motion by degrading to crisp 100ms crossfades with zero vertical drum travel

## Imagery
100% pure code-drawn cotton paper stationery aesthetic: subtle CSS micro-paper tone contrast, clean semicircular receipt perforation cutouts along the dashed tear line, razor-sharp inline SVG serrated zig-zag bottom paper edge with matching soft drop shadow filter, Lucide React iconography, and zero external images or URLs.

## Tone
Warm cotton-paper craft, tactile hospitality minimalism, quiet editorial restraint, and precision numeric legibility.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-smart-tip-split-calculator-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
