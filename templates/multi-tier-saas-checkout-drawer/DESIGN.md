---
name: "Multi-Tier SaaS Checkout Drawer"
rounded: "full"
colors:
  luminous_alabaster: "#F6F8FC"
  porcelain_card: "#FFFFFF"
  mist_well: "#F1F4FA"
  slate_hairline: "#E2E8F0"
  cobalt_indigo: "#4F46E5"
  electric_sky: "#0EA5E9"
  mint_savings: "#059669"
  deep_ink: "#0F172A"
  muted_slate: "#64748B"
typography:
  card_header_plan_titles_and_bold_price_hero: { family: "Plus Jakarta Sans", weights: [600, 700, 800] }
  form_labels_badges_and_summary_copy: { family: "Inter", weights: [400, 500, 600] }
  card_digits_promo_codes_tabular_pricing_and_receipt_ids: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single checkout card at max-w-[496px] w-full (realistic drawer width with crisp 390px mobile fit); internal padding 20px mobile / 28px desktop with 16px section cadence."
radius: "Main checkout card 24px, nested tier cards and summary well 14px, inputs and primary CTA 12px, billing toggle and status badges 9999px."
---

# Multi-Tier SaaS Checkout Drawer — Design System

## Overview
A standalone pure-stage conversion-optimized SaaS subscription checkout component centered on a luminous alabaster studio canvas. Features smooth monthly-to-annual billing morphing with savings badge, selectable plan tiers, instant promo code validation, Card/Express/Wallet payment tabs, and a celebratory Web Audio + confetti completion receipt state.

- Audience: SaaS founders, frontend engineers, and product designers shipping high-trust upgrade drawers, pricing checkout modals, or billing flows.
- Tone: Luminous fintech precision: crisp, airy, trustworthy, high-contrast, and tactile.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Luminous Alabaster** `#F6F8FC` — Flat uniform pure studio backdrop behind the centered checkout card
- **Porcelain Card** `#FFFFFF` — Primary checkout drawer surface with multi-layer soft studio elevation
- **Mist Well** `#F1F4FA` — Segmented billing control track, order breakdown well, and inactive tab surfaces
- **Slate Hairline** `#E2E8F0` — Crisp 1px structural borders, input edges, and horizontal dividers
- **Cobalt Indigo** `#4F46E5` — Primary fintech accent for selected tier rings, active payment tab, and primary CTA
- **Electric Sky** `#0EA5E9` — Secondary luminous gradient highlight for CTA hover sheen and receipt aura
- **Mint Savings** `#059669` — Annual savings badge, verified promo pill, and completion checkmark
- **Deep Ink** `#0F172A` — Primary typography, bold price readouts, and active control labels
- **Muted Slate** `#64748B` — Helper labels, per-seat breakdown, and subtle trust micro-copy

## Typography
- **Card header, plan titles, and bold price hero** — Plus Jakarta Sans (OFL), weights 600/700/800. Self-host the font files.
- **Form labels, badges, and summary copy** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Card digits, promo codes, tabular pricing, and receipt IDs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single checkout card at max-w-[496px] w-full (realistic drawer width with crisp 390px mobile fit); internal padding 20px mobile / 28px desktop with 16px section cadence.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector craft: bespoke geometric SVG [BRAND] mark, original geometric abstract card-network emblem (no trademarked payment logos), Lucide icons (CreditCard, Zap, Wallet, Tag, Check, ShieldCheck, Lock, Sparkles, RotateCcw, Volume2, VolumeX, Code2, X), and local HTML Canvas confetti burst.

## Shapes
- Border radius: Main checkout card 24px, nested tier cards and summary well 14px, inputs and primary CTA 12px, billing toggle and status badges 9999px. (token: `full`)

## Components
- Pure Studio Stage Shell (Full-viewport flexbox stage (min-h-screen w-full bg-[#F6F8FC] flex items-center justify-center p-4 sm:p-8) containing only the centered checkout card and the detached corner chrome pill.)
- Tier Selector & Annual Savings Morph Header (Clean vertical flow inside the 496px card; 3-column responsive grid for tier pills (`grid-cols-3 gap-2.5`) that stays cleanly legible at 390px mobile without wrapping text awkwardly or overflowing.)
- Live Promo Validation & Payment Method Switcher (Tight, scannable fintech form rhythm (`gap-3`), two-column expiry/CVC grid, crisp focus rings (`ring-2 ring-[#4F46E5]/25 border-[#4F46E5]`), and zero horizontal overflow on 390px screens.)
- Confetti Completion Receipt & Corner Stage Chrome (In-card receipt view maintains realistic drawer proportions; bottom-right corner pill (`h-9 rounded-full bg-white/90 border border-[#E2E8F0] shadow-md`) and closed-by-default code drawer stay detached from the main component.)

## Do's and Don'ts
- Don't: Do not wrap the checkout card in a pricing landing page, top navbar, marketing hero text, comparison grid, or footer.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating corner pill wrapper or on the optional TSX code drawer.
- Don't: Do not display any real payment processor names, trademarked card network logos, or authentic card numbers.
- Don't: Do not include any calendar years or real-world dates in expiry placeholders, invoices, or receipts (use synthetic placeholders like 09 / 99 and relative labels like 'Billed annually').
- Don't: Do not load remote fonts, external scripts, analytics, or backend APIs.
- Don't: Do not emit source maps in dist/ or allow horizontal overflow at 390x844 mobile.
- Don't: Do not hide content with clip-path or IntersectionObserver gates on load.

## Motion
- Spring-sliding pill thumb inside the Monthly / Annual billing toggle (280ms cubic-bezier(0.22, 1, 0.36, 1)) accompanied by smooth animated number interpolation on the displayed monthly equivalent and due-today total.
- Spring height-and-opacity crossfade when switching between Card, Express Pay, and Digital Wallet payment tabs with zero layout jump.
- Verified promo badge pop-in (220ms cubic-bezier(0.34, 1.56, 0.64, 1)) and instant subtotal strikethrough reveal when a promo code validates.
- Primary CTA button hover specular sweep, tactile press scale(0.985), brief 650ms processing spinner, and transition to an animated stroke-draw checkmark + lightweight local Canvas confetti burst.
- Respects prefers-reduced-motion by disabling confetti particle flight and substituting instant crisp state switches.

## Imagery
100% code-drawn vector craft: bespoke geometric SVG [BRAND] mark, original geometric abstract card-network emblem (no trademarked payment logos), Lucide icons (CreditCard, Zap, Wallet, Tag, Check, ShieldCheck, Lock, Sparkles, RotateCcw, Volume2, VolumeX, Code2, X), and local HTML Canvas confetti burst.

## Tone
Luminous fintech precision: crisp, airy, trustworthy, high-contrast, and tactile.

---
— Prompt by VibeFather · https://vibefather.ai/t/multi-tier-saas-checkout-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
