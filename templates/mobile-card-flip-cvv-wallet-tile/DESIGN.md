---
name: "Mobile Card Flip CVV Wallet Tile"
rounded: "full"
colors:
  deep_obsidian_canvas: "#090B10"
  smoked_glass_tile: "#11151F"
  brushed_titanium_core: "#181D2A"
  specular_rim_hairline: "#2C3548"
  porcelain_platinum_ink: "#F6F8FC"
  muted_graphite_silver: "#8E99AD"
  champagne_palladium_gold: "#D6B272"
  crystalline_frost_cyan: "#7DD3FC"
  verified_jade: "#34D399"
typography:
  issuer_wordmark_tier_labels_tactile_action_buttons_spend_telemetry_and_drawer_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  16_digit_pan_numerals_masked_dots_3_digit_cvv_validity_code_08_31_allowance_amounts_and_tsx_css_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Optically centered zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer header, marketing text, or footer. Standalone wallet card tile measures `w-[min(416px,calc(100vw-32px))]` with 20px internal smoked-glass padding, an ISO-proportion `aspect-[1.586/1]` 3D metal card centerpiece, 16px rhythm to the 4-column tactile action pill deck (each button >=48px tall), and a sleek bottom allowance strip with zero vertical clipping at 390x844 mobile or 1440x900 desktop."
radius: "28px smoked-glass wallet tile (`rounded-[28px]`), 20px engraved virtual metal card (`rounded-[20px]`), 16px tactile action buttons, full pill (`9999px`) status badges, floating copy confirmation toast, and bottom-right Controls/Code pill, and 18px upward popovers."
---

# Mobile Card Flip CVV Wallet Tile — Design System

## Overview
A pure zero-chrome standalone Mobile 3D Flip Virtual Metal Card UI component for [BRAND] ([CARD_TIER], cardholder [CARDHOLDER], ending in [LAST_FOUR], allowance [SPEND_LIMIT]) centered cleanly on an obsidian studio canvas (#090B10). Features a silky 180-degree 3D perspective flip between a pointer-reactive holographic specular metal front and a satin magnetic-stripe CVV back, an eye toggle to reveal or mask card digits and CVV, an optical freeze-card ice-frost glass overlay, and one-tap copy confirmation feedback — paired with ONE compact dark-glass Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Fintech product designers, design engineers, and mobile frontend teams building luxury virtual card vaults, 3D perspective flip interactions, and tactile payment UI primitives.
- Tone: Quiet private-wealth luxury, brushed obsidian titanium, subtle champagne palladium specular highlights, smoked architectural glass, and crisp tactile feedback.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Canvas** `#090B10` — Pure uniform zero-chrome full-viewport dark studio canvas
- **Smoked Glass Tile** `#11151F` — Standalone translucent dark-glass wallet container framing the metal card and action deck
- **Brushed Titanium Core** `#181D2A` — Primary engraved virtual metal card body with layered metallic micro-grain gradient
- **Specular Rim Hairline** `#2C3548` — Precision 1px metallic bevel border around the card, wallet chassis, and tactile buttons
- **Porcelain Platinum Ink** `#F6F8FC` — Engraved 16-digit card numbers, CVV digits, cardholder typography, and active action labels
- **Muted Graphite Silver** `#8E99AD` — Subtle micro-captions ('VALID THRU', 'SECURITY CODE', allowance subtitle) and inactive icons
- **Champagne Palladium Gold** `#D6B272` — Machined EMV smart-chip engraving, holographic foil highlight peak, and allowance bar accent
- **Crystalline Frost Cyan** `#7DD3FC` — Freeze-card optical frost glass tint, crystalline fracture highlights, and Frozen status indicator
- **Verified Jade** `#34D399` — Active card status dot and one-tap Copy confirmation chip highlight

## Typography
- **Issuer wordmark, tier labels, tactile action buttons, spend telemetry, and drawer controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **16-digit PAN numerals, masked dots, 3-digit CVV, validity code '08/31', allowance amounts, and TSX/CSS code inspector** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome obsidian studio stage (`min-h-[100dvh] w-full flex items-center justify-center p-4 py-8 overflow-x-hidden`) with zero outer header, marketing text, or footer. Standalone wallet card tile measures `w-[min(416px,calc(100vw-32px))]` with 20px internal smoked-glass padding, an ISO-proportion `aspect-[1.586/1]` 3D metal card centerpiece, 16px rhythm to the 4-column tactile action pill deck (each button >=48px tall), and a sleek bottom allowance strip with zero vertical clipping at 390x844 mobile or 1440x900 desktop.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn luxury metallic card craftsmanship with zero external image requests. Includes bespoke vector brushed-metal hairline texture, machined Champagne Palladium EMV chip SVG with fine contact traces, contactless RF wave icon, original fictional [BRAND] geometric diamond crest and dual-orbit network hallmark, holographic foil shimmer band on the card back, and crystalline frost-fracture SVG overlay for Freeze mode.

## Shapes
- Border radius: 28px smoked-glass wallet tile (`rounded-[28px]`), 20px engraved virtual metal card (`rounded-[20px]`), 16px tactile action buttons, full pill (`9999px`) status badges, floating copy confirmation toast, and bottom-right Controls/Code pill, and 18px upward popovers. (token: `full`)

## Components
- Zero-Chrome Obsidian Studio Stage (min-h-[100dvh] w-full overflow-x-hidden bg-[#090B10] flex items-center justify-center p-4 py-8 relative, with an ultra-subtle restrained champagne/indigo studio glow strictly behind the centered wallet tile.)
- Standalone 3D Flip Virtual Metal Card Wallet Tile (w-[min(416px,calc(100vw-32px))] rounded-[28px] bg-[#11151F]/92 border border-white/[0.08] shadow-[0_34px_90px_-24px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.07)] p-5 flex flex-col gap-4.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome. Popovers constrain to min(344px, calc(100vw - 32px)) for Controls and min(440px, calc(100vw - 32px)) for Code, max-h-[72dvh] overflow-y-auto, strict 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory copy, marketing badges, or visible footer outside the standalone virtual metal card wallet tile on the #090B10 canvas.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 Controls/Code pill wrapper and its open drawers, and keep [CREDIT] ('Template by VibeFather') tucked strictly inside the bottom of the Controls drawer.
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the component.
- Don't: Do NOT use any real payment network, fintech, or banking brand names or logos (no Visa, Mastercard, Amex, Discover, Apple Card, Chase, Revolut, Stripe, Mercury, etc.).
- Don't: Do NOT display any 4-digit calendar years (e.g. 2024, 2025, 2026, 2027) or full calendar dates anywhere in the UI — use only the compact non-year two-digit validity stamp '08/31' and clean allowance figures.
- Don't: Do NOT use test-harness copy (e.g. 'Demo Card', 'Test Holder', 'Flip Demo'); keep every label authentic to a luxury private-wealth virtual card.
- Don't: Do NOT make external network requests, CDN font loads, or external image/audio fetches; synthesize all subtle tactile clicks and flip cues purely via Web Audio API after user gesture.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow or vertical clipping at 390x844 mobile or 1440x900 desktop.

## Motion
- Hovering or dragging across the metal card smoothly tilts it along X/Y axes (up to ±8deg) while tracking a holographic champagne-and-violet specular light band across the brushed grain in real time at 60fps.
- Clicking the card or tapping `Flip` rotates the entire 3D card smoothly 180 degrees around the Y-axis over 640ms `cubic-bezier(0.22, 1, 0.36, 1)` with clean backface swap between the engraved front and magnetic-stripe CVV back.
- Toggling the `Reveal` eye button unmasks or masks both the 16-digit PAN and 3-digit CVV simultaneously with a crisp 180ms opacity/blur crossfade and subtle monospace micro-settle.
- Tapping `Freeze` sweeps a frosted glass crystalline veil (`backdrop-blur-[6px]`) and radial ice-vein SVG pattern cleanly across the card over 360ms while dropping saturation gently and illuminating the `Frozen` crystal pill.
- One-tap copying the card number or CVV raises a floating dark-glass confirmation chip (`Copied · •••• [LAST_FOUR]` or `CVV Copied · 842`) with a 2.2s gentle auto-dismiss, and all animations degrade gracefully under `prefers-reduced-motion: reduce`.

## Imagery
100% pure code-drawn luxury metallic card craftsmanship with zero external image requests. Includes bespoke vector brushed-metal hairline texture, machined Champagne Palladium EMV chip SVG with fine contact traces, contactless RF wave icon, original fictional [BRAND] geometric diamond crest and dual-orbit network hallmark, holographic foil shimmer band on the card back, and crystalline frost-fracture SVG overlay for Freeze mode.

## Tone
Quiet private-wealth luxury, brushed obsidian titanium, subtle champagne palladium specular highlights, smoked architectural glass, and crisp tactile feedback.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-card-flip-cvv-wallet-tile · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
