---
name: "3D Metallic Checkout Card Input"
rounded: "full"
colors:
  pure_obsidian_stage: "#07080B"
  matte_carbon_tray: "#101218"
  anodized_alloy_core: "#171A23"
  recessed_input_well: "#0B0D12"
  chamfered_steel_rim: "#272C38"
  brushed_champagne_gold: "#D6B676"
  gilded_highlight_cream: "#F0DCAC"
  platinum_titanium_ink: "#F2F4F8"
  slate_alloy_muted: "#8891A4"
  signal_emerald_verified: "#34D399"
typography:
  card_issuer_wordmark_network_titles_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  form_labels_helper_controls_status_badges: { family: "Inter", weights: [400, 500, 600] }
  embossed_card_number_expiry_cvv_tsx_code_snippet: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE unified checkout card assembly dead-center on uniform #07080B with generous dark gallery whitespace around all four edges. At 1440x900 desktop, the entire assembly spans a realistic reusable UI proportion of 448px wide by ~536px tall (never stretched across 1440px): the floating 3D metallic card sits cleanly at 396px wide by 248px tall (1.596 ISO ratio) with subtle architectural elevation, centered directly above the 448px matte-obsidian input tray (20px internal padding, 14px vertical field rhythm, 44px tall crisp input wells). At 390x844 mobile, the assembly adapts cleanly to calc(100vw - 28px) with the 3D card scaling fluidly via aspect-[1.586/1] and >=44px touch targets with 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "18px chamfered 3D metallic payment card corners with 1px inner specular highlight rim, 20px matte-obsidian checkout tray enclosure, 10px recessed input fields and confirm button, 9999px network selector pills and bottom-right corner chrome capsule, 16px Controls popover, 14px left radius on Code drawer."
---

# 3D Metallic Checkout Card Input — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform deep obsidian canvas (#07080B) with zero permanent headers, navbars, hero copy, sidebars, or footers. Pairs a sculpted 3D anisotropic metallic payment card (pointer-reactive perspective tilt, directional brushed-metal specular sheen, original laser-etched SVG chip, live fictional network detection for Aurelia / Meridian / Solstice, and smooth 180-degree Y-axis 3D flip on CVV focus revealing a brushed-gold magnetic strip and highlighted CVV window) directly above a compact synchronized checkout input tray (auto-grouped card number, embossed cardholder name, MM/YY expiry, CVV with mask toggle, and local authorization state). Includes subtle user-gesture Web Audio mechanical key clicks and flip acoustics, with mute toggle, finish controls, and a clean copyable shadcn/Tailwind React TypeScript Code drawer folded inside a bottom-right floating corner pill marked with data-vf-stage-chrome.

- Audience: Frontend engineers, design engineers, indie founders, and fintech product teams seeking a drop-in high-conversion luxury card checkout widget.
- Tone: Quiet luxury, dark-mode obsidian, machined champagne-gold metallic precision, and restrained tactile craft.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Obsidian Stage** `#07080B` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero background gradients or bands
- **Matte Carbon Tray** `#101218` — Compact recessed checkout input container surface beneath the floating 3D metallic card
- **Anodized Alloy Core** `#171A23` — Primary sculpted metallic card body base layered with anisotropic brushed-grain specular lighting
- **Recessed Input Well** `#0B0D12` — Dark inset text field background and CVV cutout window on the card back
- **Chamfered Steel Rim** `#272C38` — 1px precision metallic border, field hairlines, and subtle inner bevel dividers
- **Brushed Champagne Gold** `#D6B676` — Primary luxury accent for card magnetic strip, Aurelia network emblem, laser-etched chip sheen, and active focus rings
- **Gilded Highlight Cream** `#F0DCAC` — Peak metallic specular glint along the angled card edge and brushed-gold strip center
- **Platinum Titanium Ink** `#F2F4F8` — High-contrast embossed card numerals, primary input values, and cardholder typography
- **Slate Alloy Muted** `#8891A4` — Micro uppercase field labels (CARD NUMBER, CARDHOLDER, EXPIRES, CVV) and subtle helper metadata
- **Signal Emerald Verified** `#34D399` — Live card format validity indicator dot and post-authorization confirmation badge

## Typography
- **Card issuer wordmark, network titles & drawer headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Form labels, helper controls & status badges** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Embossed card number, expiry, CVV & TSX code snippet** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE unified checkout card assembly dead-center on uniform #07080B with generous dark gallery whitespace around all four edges. At 1440x900 desktop, the entire assembly spans a realistic reusable UI proportion of 448px wide by ~536px tall (never stretched across 1440px): the floating 3D metallic card sits cleanly at 396px wide by 248px tall (1.596 ISO ratio) with subtle architectural elevation, centered directly above the 448px matte-obsidian input tray (20px internal padding, 14px vertical field rhythm, 44px tall crisp input wells). At 390x844 mobile, the assembly adapts cleanly to calc(100vw - 28px) with the 3D card scaling fluidly via aspect-[1.586/1] and >=44px touch targets with 0px horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-crafted precision SVG and CSS metallic surfaces: custom laser-etched geometric EMV-style contact chip SVG, minimalist contactless arc SVG, three completely original geometric fictional network emblems (Aurelia double-crescent starburst, Meridian interlocking orbital diamonds, Solstice radiant octagon), micro-hatched signature security band, laser-engraved back hologram seal SVG, anisotropic CSS brushed-metal grain gradients, and Lucide icons (zero photographs, bitmaps, or external network assets).

## Shapes
- Border radius: 18px chamfered 3D metallic payment card corners with 1px inner specular highlight rim, 20px matte-obsidian checkout tray enclosure, 10px recessed input fields and confirm button, 9999px network selector pills and bottom-right corner chrome capsule, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#07080B] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- 3D Anisotropic Metallic Payment Card (Centered 3D perspective stage (perspective: 1200px) with stacked card wrapper (-mb-7 z-20 relative mx-auto w-full max-w-[396px] aspect-[1.586/1]) casting a grounded soft dark contact shadow onto the tray below.)
- Synchronized Checkout Input Tray (w-full max-w-[448px] rounded-[20px] border border-[#272C38] bg-[#101218] pt-11 px-5 pb-5 shadow-[0_28px_70px_rgba(0,0,0,0.65)] flex flex-col gap-3.5.)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#272C38] bg-[#101218] p-4 shadow-[0_24px_60px_rgba(0,0,0,0.75)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l border-[#272C38] bg-[#0B0D12] text-[#F2F4F8]; both dismiss on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open control bar, or page footer anywhere on the studio stage.
- Don't: Do NOT put large radial gradients, stripes, vignettes, or glowing halos across the full-viewport #07080B studio backdrop; keep the outer studio backdrop strictly uniform solid #07080B.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT use real payment network names, logos, BIN prefixes, or fintech trademarks anywhere in UI copy, code, or exported TSX (NEVER Visa, Mastercard, American Express, Discover, UnionPay, Apple Pay, or Stripe — use only fictional Aurelia, Meridian, and Solstice).
- Don't: Do NOT display any 4-digit calendar years (like 2024, 2025, or 2026) or copyright footers anywhere in visible UI copy; keep card expiry strictly in MM/YY format (e.g. 08/29).
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never hide the component behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT include backend API calls, form network submissions, source maps (build.sourcemap must be false), or any copied third-party component library code.

## Motion
- Pointer-reactive 3D perspective tilt: moving the pointer over the metallic card smoothly interpolates rotateX (+/-11deg) and rotateY (+/-13deg) while gliding an anisotropic directional specular sheen across the brushed alloy face, easing gracefully back to neutral on pointer leave.
- Automatic 180-degree Y-axis 3D card flip: focusing the CVV input (or clicking the subtle Flip button on the card edge) smoothly rotates the card 180deg over 620ms cubic-bezier(0.22, 1, 0.36, 1) with true backface-visibility separation, spotlighting the brushed-gold magnetic strip and pulsing a soft champagne-gold highlight frame around the live CVV digits; focusing front fields smoothly flips back to 0deg.
- Live active-field optical spotlight: focusing Card Number, Cardholder, or Expiry illuminates a delicate 1px champagne-gold hairline frame around the corresponding live text region on the metallic card front for immediate spatial correspondence.
- Network emblem cross-fade: typing a prefix matching Aurelia (4), Meridian (5), or Solstice (6/3) cross-fades and scales the bespoke SVG network emblem over 200ms while gently shifting the card's secondary metallic rim reflection.
- Local authorization sweep: clicking the confirm button sends a single crisp 500ms champagne-gold metallic glint across the card face and transitions the button into an emerald-verified Authorized pill with a 1-click Reset action.
- Gesture-gated Web Audio tactile acoustics: quiet 10ms mechanical key clicks on input edits, soft 120ms filtered metallic flip sweep on 180deg rotation, and gentle confirmation chime on authorization, all respecting the mute toggle and prefers-reduced-motion.

## Imagery
100% code-crafted precision SVG and CSS metallic surfaces: custom laser-etched geometric EMV-style contact chip SVG, minimalist contactless arc SVG, three completely original geometric fictional network emblems (Aurelia double-crescent starburst, Meridian interlocking orbital diamonds, Solstice radiant octagon), micro-hatched signature security band, laser-engraved back hologram seal SVG, anisotropic CSS brushed-metal grain gradients, and Lucide icons (zero photographs, bitmaps, or external network assets).

## Tone
Quiet luxury, dark-mode obsidian, machined champagne-gold metallic precision, and restrained tactile craft.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-metallic-checkout-card-input · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
