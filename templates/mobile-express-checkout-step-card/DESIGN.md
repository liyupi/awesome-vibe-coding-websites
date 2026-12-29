---
name: "Mobile Express Checkout Step Card"
rounded: "full"
colors:
  frosted_studio_canvas: "#F5F7FA"
  porcelain_checkout_card: "#FFFFFF"
  frosted_step_surface: "#F8FAFC"
  hairline_cloud_border: "#E2E8F0"
  calm_slate_ink: "#0F172A"
  muted_workspace_slate: "#64748B"
  completed_emerald_accent: "#059669"
  focus_cobalt_accent: "#2563EB"
typography:
  step_titles_option_labels_buttons_summary_rows_and_drawer_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  tabular_prices_masked_card_digits_order_confirmation_code_and_tsx_code_inspector: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Optically centered zero-chrome bright studio composition with zero outer header, hero text, or footer and zero clipped bottom edges. The standalone checkout card measures w-[min(412px,calc(100vw-32px))] with 18px internal padding, 10px vertical rhythm between the 3 accordion step cards, and >=44px tap heights on every radio option, Edit button, and primary Continue/Place Order action."
radius: "28px outer express checkout card shell, 18px inner accordion step cards and emerald summary rows, 14px selectable delivery and payment option tiles, 9999px segmented progress pills and Edit badges, and 18px floating Controls/Code popovers."
---

# Mobile Express Checkout Step Card — Design System

## Overview
A pure zero-chrome standalone Mobile Express Checkout Step Card UI component centered cleanly on a bright frosted daylight studio stage (#F5F7FA) for [BRAND] featuring [PRODUCT_NAME] ([SUBTOTAL]) shipping to [CUSTOMER_NAME] at [SHIPPING_CITY]. The 3-step interactive accordion (1. Shipping -> 2. Delivery Speed -> 3. Payment) opens in its high-recognition active state (Step 1 cleanly collapsed into an emerald summary row, Step 2 expanded with live price-updating speed tiers, Step 3 queued below). Completing each step smoothly collapses it into a crisp emerald summary row with one-tap Edit while opening the next step via spring height interpolation, culminating in an animated Place Order confirmation burst and synthesized Web Audio chime — accompanied by a single compact floating Controls and Code pill fixed at bottom-4 right-4.

- Audience: Frontend engineers, mobile product designers, and e-commerce founders prototyping calm, high-conversion multi-step checkout accordion primitives in React and TypeScript.
- Tone: Calm, minimal, frosted daylight precision with reassuring emerald confirmation cues and tactile spring mechanics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Studio Canvas** `#F5F7FA` — Pure uniform zero-chrome full-viewport bright studio stage
- **Porcelain Checkout Card** `#FFFFFF` — Primary standalone accordion card surface with crisp 1px slate hairline and soft layered elevation
- **Frosted Step Surface** `#F8FAFC` — Subtle recessed resting fill for queued steps, input fields, and unselected delivery tiles
- **Hairline Cloud Border** `#E2E8F0` — Crisp 1px structural dividers between accordion rows and tactile button rims
- **Calm Slate Ink** `#0F172A` — Primary step headings, live order total numerals, active radio titles, and primary CTA fill
- **Muted Workspace Slate** `#64748B` — Secondary address snippets, shipping ETA hints, and queued step labels
- **Completed Emerald Accent** `#059669` — Crisp completed-step checkmarks, emerald summary row tints (#ECFDF5), progress bar fill, and Place Order confirmation burst
- **Focus Cobalt Accent** `#2563EB` — Active step indicator ring, selected delivery/payment option border, and keyboard focus outlines

## Typography
- **Step titles, option labels, buttons, summary rows, and drawer UI** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tabular prices, masked card digits, order confirmation code, and TSX code inspector** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Optically centered zero-chrome bright studio composition with zero outer header, hero text, or footer and zero clipped bottom edges. The standalone checkout card measures w-[min(412px,calc(100vw-32px))] with 18px internal padding, 10px vertical rhythm between the 3 accordion step cards, and >=44px tap heights on every radio option, Edit button, and primary Continue/Place Order action.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure code-drawn minimalist vector emblems and Lucide iconography with zero external image requests. Includes a bespoke geometric ceramic-vessel SVG mini thumbnail for [PRODUCT_NAME], crisp generic payment card & wallet line vectors (zero real card-network trademarks), and an animated SVG emerald burst seal for order confirmation.

## Shapes
- Border radius: 28px outer express checkout card shell, 18px inner accordion step cards and emerald summary rows, 14px selectable delivery and payment option tiles, 9999px segmented progress pills and Edit badges, and 18px floating Controls/Code popovers. (token: `full`)

## Components
- Zero-Chrome Frosted Daylight Studio Stage (min-h-screen w-full overflow-x-hidden bg-[#F5F7FA] flex items-center justify-center p-4 py-8 relative, with a whisper-subtle cool daylight radial wash behind the card.)
- Standalone 3-Step Express Checkout Accordion Card (w-[min(412px,calc(100vw-32px))] rounded-[28px] bg-white border border-[#E2E8F0] shadow-[0_24px_64px_-20px_rgba(15,23,42,0.10),0_4px_12px_-4px_rgba(15,23,42,0.04)] p-[18px] flex flex-col gap-[12px]. Each accordion step uses a smooth grid-rows transition container with overflow-hidden so expanded content never clips.)
- Floating Corner Controls & Code Chrome (fixed bottom-4 right-4 z-50 flex flex-col items-end gap-2 with data-vf-stage-chrome on the outer wrapper. Popovers constrain to min(340px, calc(100vw - 32px)) and max-h-[70vh] overflow-y-auto with 0px horizontal overflow at 390x844 mobile.)

## Do's and Don'ts
- Don't: Do NOT render any outer page navbar, hero heading, explanatory paragraph, marketing cards, or visible footer outside the standalone checkout card; keep the entire studio backdrop pure #F5F7FA.
- Don't: Do NOT clip the bottom of the checkout card or wrap it in a cut-off viewport frame; ensure the full card fits cleanly with breathing room at both 390x844 mobile and 1440x900 desktop.
- Don't: Do NOT omit the data-vf-stage-chrome attribute on the fixed bottom-4 right-4 floating Controls/Code wrapper, and keep the subtle [CREDIT] link strictly inside the Controls drawer.
- Don't: Do NOT use any real payment network, digital wallet, checkout platform, or shipping courier trademark names anywhere (no card-brand names, wallet brands, or real parcel carriers).
- Don't: Do NOT draw a commercial smartphone bezel, notch, Dynamic Island, or OS status bar around the card.
- Don't: Do NOT display any calendar years, calendar dates, expiry dates, or copyright years anywhere in the interface (use relative ETAs like 'Next-day priority', '2–3 business days', 'Within 3 hrs' and 'Verified').
- Don't: Do NOT make any external network requests, CDN font loads, remote image fetches, or live payment API calls; keep everything 100% offline with Web Audio API synthesis.
- Don't: Do NOT emit source maps in dist/ or cause horizontal page overflow at 390x844 mobile or 1440x900 desktop.

## Motion
- Expanding or collapsing any step interpolates height cleanly over 340ms cubic-bezier(0.22, 1.15, 0.36, 1) using CSS grid-template-rows (0fr -> 1fr) with simultaneous opacity and subtle 6px vertical glide so neighboring steps glide without jarring jumps.
- Completing a step snaps its numeric badge into a filled emerald check circle (#059669) with a 240ms spring pop and softly tints the collapsed summary row in pale mint (#ECFDF5) with an aligned Edit pill.
- Switching delivery speed tiers or applying promo code STUDIO10 pulses the live tabular total in the card header with a crisp 180ms numeric highlight.
- Clicking Place Order runs a brisk 420ms tactile processing shimmer on the button before morphing smoothly into the Order Confirmed view featuring an animated SVG stroke checkmark and a 12-ray emerald radial confetti ring burst.
- All spring transitions, confirmation burst rays, and shimmer states respect prefers-reduced-motion: reduce with clean instant states.

## Imagery
100% pure code-drawn minimalist vector emblems and Lucide iconography with zero external image requests. Includes a bespoke geometric ceramic-vessel SVG mini thumbnail for [PRODUCT_NAME], crisp generic payment card & wallet line vectors (zero real card-network trademarks), and an animated SVG emerald burst seal for order confirmation.

## Tone
Calm, minimal, frosted daylight precision with reassuring emerald confirmation cues and tactile spring mechanics.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-express-checkout-step-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
