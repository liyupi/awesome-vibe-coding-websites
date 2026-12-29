---
name: "Mobile Quick Pay Biometric Confirm Sheet"
rounded: "full"
colors:
  matte_obsidian_canvas: "#0A0B0F"
  smoked_glass_sheet: "#131620"
  elevated_inset_row: "#1A1E2B"
  luminous_ice_cyan: "#38BDF8"
  fintech_indigo_aura: "#6366F1"
  confirm_emerald: "#10B981"
  decline_crimson: "#F43F5E"
  frost_white_ink: "#F8FAFC"
  slate_steel_secondary: "#94A3B8"
typography:
  merchant_header_row_labels_pay_cta: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  tabular_currency_card_last_4_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport fills 100svh on pure #0A0B0F with centered flex alignment and 12px horizontal safety inset (px-3) so the max-w-[392px] dark-glass checkout sheet fits 390px mobile with 0px overflow. Sheet internal padding 22px horizontal x 20px vertical; top grab handle 38px x 4px; 12px vertical rhythm between card selector, delivery row, itemized summary block, and the 56px tall Pay Now thumb-zone trigger."
radius: "Checkout bottom sheet 32px (rounded-[32px]), inner interactive card/shipping/summary surfaces 18px (rounded-[18px]), miniature metallic card badges 8px, Pay Now trigger 20px morphing smoothly to 9999px full circle during biometric scan & emerald confirmation, corner Controls & Code bar 9999px, collapsible drawers 20px."
---

# Mobile Quick Pay Biometric Confirm Sheet — Design System

## Overview
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Quick Pay Biometric Confirm Sheet centered on a deep matte obsidian studio backdrop (#0A0B0F). Inside a sculpted smoked-glass checkout bottom sheet sit a merchant header for [MERCHANT_NAME], a switchable three-card payment source selector, a delivery destination row ([SHIPPING_LINE]) with shipping speed toggle, an expandable itemized subtotal/shipping/tax summary totaling [ORDER_TOTAL], and an interactive Pay Now trigger that morphs smoothly into a circular optical biometric face-ring scan before snapping into an animated emerald (#10B981) checkmark circle with celebratory procedural Web Audio feedback. All playground triggers, accent swatches, audio controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Fintech design engineers, checkout conversion specialists, and dark-mode UI developers building tactile mobile payment confirmation sheets.
- Tone: Precision dark fintech craft, smoked obsidian optical glass, authoritative tabular clarity, and gratifying luminous confirmation physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Obsidian Canvas** `#0A0B0F` — Pure uniform zero-chrome deep obsidian studio backdrop filling the full viewport
- **Smoked Glass Sheet** `#131620` — Translucent dark-glass checkout bottom sheet body (rgba(19,22,32,0.88) + 28px backdrop blur) with crisp 1px top specular border
- **Elevated Inset Row** `#1A1E2B` — Interactive payment card row, shipping tile, and expandable itemized breakdown tray with subtle inner highlight
- **Luminous Ice Cyan** `#38BDF8` — Primary luminous accent ([ACCENT_HEX]) for biometric scan radar rings, rotating reticle sweep, and active payment card selection glow
- **Fintech Indigo Aura** `#6366F1` — Secondary optical mesh glow paired with Ice Cyan on the Pay Now specular rim and biometric scanning aura
- **Confirm Emerald** `#10B981` — Payment confirmed state illuminating the circular checkmark morph, radial burst glint, receipt badge, and subtle top glass sheen
- **Decline Crimson** `#F43F5E` — Optional declined-card error flash on the scan ring and retry prompt with damped horizontal spring shake
- **Frost White Ink** `#F8FAFC` — High-contrast sheet title, grand total tabular digits, active card names, and primary button text
- **Slate Steel Secondary** `#94A3B8` — Muted labels (Pay With, Deliver To, Subtotal, Tax), masked card prefixes, and secondary drawer labels

## Typography
- **Merchant Header, Row Labels & Pay CTA** — Plus Jakarta Sans Variable (OFL), weights 500/600/700. Self-host the font files.
- **Tabular Currency, Card Last-4 & Code Viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport fills 100svh on pure #0A0B0F with centered flex alignment and 12px horizontal safety inset (px-3) so the max-w-[392px] dark-glass checkout sheet fits 390px mobile with 0px overflow. Sheet internal padding 22px horizontal x 20px vertical; top grab handle 38px x 4px; 12px vertical rhythm between card selector, delivery row, itemized summary block, and the 56px tall Pay Now thumb-zone trigger.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original code-crafted smoked obsidian optical glass surfaces, hairline specular top edges, geometric SVG miniature metallic payment card artwork (no real card network logos), crisp Lucide icons, concentric optical reticle SVG geometry, and animated stroke checkmark. Zero photographs, zero remote assets, zero fake phone frames.

## Shapes
- Border radius: Checkout bottom sheet 32px (rounded-[32px]), inner interactive card/shipping/summary surfaces 18px (rounded-[18px]), miniature metallic card badges 8px, Pay Now trigger 20px morphing smoothly to 9999px full circle during biometric scan & emerald confirmation, corner Controls & Code bar 9999px, collapsible drawers 20px. (token: `full`)

## Components
- Pure Obsidian Studio Stage & Quick Pay Biometric Sheet (Full-viewport min-h-screen w-full bg-[#0A0B0F] flex items-center justify-center px-3 sm:px-6 py-6 overflow-x-hidden. Centered dark frosted sheet w-full max-w-[392px] rounded-[32px] bg-[#131620]/[0.90] backdrop-blur-2xl border border-white/[0.09] shadow-[0_34px_80px_-16px_rgba(0,0,0,0.82),inset_0_1px_0_rgba(255,255,255,0.10)] px-5 sm:px-6 py-5 relative overflow-hidden select-none. All currency values and card last-four digits render in JetBrains Mono with tabular-nums right alignment, maintaining 0px horizontal overflow across 390x844 mobile and 1440x900 desktop.)
- Corner Controls & Code Pill (data-vf-stage-chrome) (Fixed outer wrapper at fixed bottom-4 right-4 z-50 with exact HTML attribute data-vf-stage-chrome. Compact 40px rounded-full dark smoked-glass pill (bg-[#131620]/92 border border-white/12 text-slate-200); collapsible drawers anchored at absolute bottom-12 right-0 with widths w-[min(332px,calc(100vw-32px))] (Controls) and w-[min(468px,calc(100vw-32px))] (Code), max-h-[72vh] overflow-y-auto, guaranteeing 0px horizontal overflow on 390px mobile. Outside click or Escape dismisses the active drawer.)

## Do's and Don'ts
- Don't: No outer page headers, hero titles, marketing descriptions, permanent sidebars, or visible stage footers outside the compact bottom-right data-vf-stage-chrome pill and its collapsible Controls drawer.
- Don't: Never mention commercial mobile wallet names, proprietary biometric trademark terms, real payment processors, or real card network brands anywhere in UI copy, aria labels, card titles, or generated TSX code.
- Don't: Never draw a fake smartphone hardware frame, device bezel, notch, dynamic island, or simulated mobile status bar around the checkout sheet.
- Don't: Always pin the floating Controls & Code pill strictly at fixed bottom-4 right-4 with the exact HTML attribute data-vf-stage-chrome on its outer wrapper, keeping both drawers closed by default on load.
- Don't: Place the optional [CREDIT] link strictly inside the bottom of the collapsible Controls drawer (within data-vf-stage-chrome), never directly on the obsidian studio canvas.
- Don't: No calendar dates, years, or card expiry dates with calendar years anywhere in UI labels, receipt copy, or code snippets.
- Don't: No backend, no real payment processing network requests, no external APIs, no CDN scripts or stylesheets, no remote fonts, and no external audio files; synthesize all sound locally via the Web Audio API strictly after first user gesture.
- Don't: No competitor names anywhere in copy, code, or metadata.
- Don't: No source maps in production build (build.sourcemap: false) and always use relative asset base path (base: './').
- Don't: Ensure 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile viewports, and ensure the quick-pay sheet renders immediately visible on load without hiding behind IntersectionObserver triggers.
- Don't: Respect prefers-reduced-motion across accordion reveals, button-to-ring morphs, biometric radar scan rings, emerald sparkles, and declined-card spring shakes.

## Motion
- Card selector accordion spring: tapping the active payment source row expands the 3-card stack smoothly via CSS grid-template-rows (0fr -> 1fr over 260ms cubic-bezier(0.22, 1, 0.36, 1)) with crisp active border glide and 140ms micro-press scale detent (0.985).
- Itemized order breakdown reveal: tapping the order summary chevron smoothly expands the 3-item subtotal, shipping tier, and tax ledger while transitioning the grand total digits with a subtle 180ms luminous tabular cross-fade whenever shipping speed changes.
- Pay Now to Biometric Ring morph: clicking 'Pay Now' collapses the 100%-width luminous pill horizontally into a centered 68px circular dark-glass biometric reticle (320ms cubic-bezier(0.34, 1.36, 0.64, 1)), launching 2 staggered concentric Ice Cyan/Indigo radar pulse rings, a rotating 360deg corner-bracket optical scan arc, and a soft vertical scan beam across the geometric face/fingerprint icon for 1050ms.
- Emerald Checkmark Confirmation morph: at scan completion, the 68px biometric orb flashes with a soft radial emerald glow (#10B981), draws an animated SVG stroke-dashoffset checkmark (380ms ease-out), emits 8 subtle geometric emerald micro-sparks radiating outward and fading over 520ms, and subtly shifts the sheet's top specular ambient sheen to emerald while revealing a crisp confirmation receipt code and a one-tap 'Pay Again' reset pill.
- Declined card recovery physics: triggering 'Test Declined' flashes the 68px orb crimson (#F43F5E), executes a 420ms damped horizontal spring shake (0 -> -12px -> +10px -> -7px -> +4px -> 0), displays 'Card Verification Declined — Switch Card', and smoothly restores the Pay Now pill so the user can pick another card and succeed.
- Under prefers-reduced-motion: reduce, radar ring expansion, spark particles, spring shake, and button width morphs degrade cleanly to crisp instant state swaps.

## Imagery
100% original code-crafted smoked obsidian optical glass surfaces, hairline specular top edges, geometric SVG miniature metallic payment card artwork (no real card network logos), crisp Lucide icons, concentric optical reticle SVG geometry, and animated stroke checkmark. Zero photographs, zero remote assets, zero fake phone frames.

## Tone
Precision dark fintech craft, smoked obsidian optical glass, authoritative tabular clarity, and gratifying luminous confirmation physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-quick-pay-biometric-confirm-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
