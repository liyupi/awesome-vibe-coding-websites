---
name: "3D Stacked Payment Card Wallet"
rounded: "full"
colors:
  vault_void: "#07090D"
  dock_carbon: "#10141C"
  electric_volt: "#C8FF2E"
  titanium_slate: "#1C222E"
  anodized_cobalt: "#2563EB"
  burnished_amber: "#F59E0B"
  frost_cyan: "#38BDF8"
  pure_alabaster: "#F8FAFC"
  graphite_muted: "#8B95A8"
typography:
  card_tier_titles_wallet_brand_mark_and_hero_balance: { family: "Space Grotesk", weights: [500, 600, 700] }
  utility_buttons_status_chips_and_labels: { family: "Inter", weights: [400, 500, 600] }
  embossed_card_numbers_expiry_cvv_peek_and_tabular_balances: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single wallet widget container capped at max-w-[460px] w-full; realistic ISO-card 1.586:1 aspect ratio cards stacked vertically with 34px visible peeking spines above the active card, paired directly above a compact 16px-padded utility dock."
radius: "Payment cards 20px with crisp 1px specular inner rim, utility dock 20px, action pills 12px, status badges and corner chrome pill 9999px."
---

# 3D Stacked Payment Card Wallet — Design System

## Overview
A standalone pure-stage interactive 3D stacked physical and virtual payment card wallet centered on a uniform deep studio canvas. Clicking, arrow-keying, or wheeling springs any of the four metallic and electric-volt cards to the front with pointer-tracked specular glare, live balance peek, card freeze frost state, and spend limit telemetry.

- Audience: Fintech product teams, indie developers, and UI designers crafting neobank card managers, virtual card portals, or premium tactile billing widgets.
- Tone: High-voltage industrial fintech luxury: obsidian carbon, razor-sharp electric volt, brushed metal sheen, and crisp tabular precision.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Vault Void** `#07090D` — Flat uniform deep obsidian studio backdrop filling the viewport
- **Dock Carbon** `#10141C` — Integrated active-card utility dock surface beneath the 3D card deck
- **Electric Volt** `#C8FF2E` — Signature lead card highlight, active index dot, and high-contrast spend gauge
- **Titanium Slate** `#1C222E` — Brushed metallic dark card body and elevated interactive control surfaces
- **Anodized Cobalt** `#2563EB` — Virtual SaaS card primary gradient tone and interactive focus accents
- **Burnished Amber** `#F59E0B` — Treasury metallic card sheen and high-utilization indicator
- **Frost Cyan** `#38BDF8` — Frozen-card ice rim tint and snowflake lock badge
- **Pure Alabaster** `#F8FAFC` — Primary card numbers, available balance digits, and high-contrast dock text
- **Graphite Muted** `#8B95A8` — Secondary card metadata, spend limit labels, and subtle keyboard hint

## Typography
- **Card tier titles, wallet brand mark, and hero balance** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Utility buttons, status chips, and labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Embossed card numbers, expiry, CVV peek, and tabular balances** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Centered studio stage (min-h-screen flex items-center justify-center p-4 sm:p-8); single wallet widget container capped at max-w-[460px] w-full; realistic ISO-card 1.586:1 aspect ratio cards stacked vertically with 34px visible peeking spines above the active card, paired directly above a compact 16px-padded utility dock.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn vector and CSS material craft: custom inline SVG metallic EMV chip, contactless wave glyph, bespoke double-orbit geometric issuer mark, subtle SVG diagonal micro-line guilloche patterns, and Lucide icons (Eye, EyeOff, Snowflake, Copy, Check, ChevronUp, ChevronDown, ShieldCheck, Volume2, VolumeX, Code2, SlidersHorizontal, X).

## Shapes
- Border radius: Payment cards 20px with crisp 1px specular inner rim, utility dock 20px, action pills 12px, status badges and corner chrome pill 9999px. (token: `full`)

## Components
- Pure Studio Stage Shell (Full-viewport flexbox stage (min-h-screen w-full bg-[#07090D] flex items-center justify-center p-4 sm:p-8) framing only the single centered wallet unit and the detached corner chrome pill.)
- 3D Fanned Card Deck (Relative 3D stage (`w-full aspect-[1.586/1]` per card anchored inside a stacked deck wrapper) where each card's depth offset (`translateY`, `translateZ`, `scale`, `opacity`, `zIndex`) is computed deterministically from its circular stack distance from the active card.)
- Active Card Utility & Freeze Dock (Single unified dock matching the 3D deck's exact width (`max-w-[460px] w-full`), 3-button action strip (`grid-cols-3 gap-2`) sized cleanly with >= 40px touch height and zero overflow on 390px mobile.)
- Corner Stage Chrome & TSX Code Drawer (Detached floating bottom-right corner pill (`h-9 rounded-full bg-[#10141C]/90 backdrop-blur-md border border-[#263042]`) plus closed-by-default slide-over code drawer (`max-w-[520px] w-[calc(100vw-2rem)]`).)

## Do's and Don'ts
- Don't: Do not add any neobank sidebar, transaction table, top header bar, marketing headline, or footer around the 3D wallet widget.
- Don't: Do not omit the data-vf-stage-chrome attribute on the bottom-right floating corner pill wrapper or on the optional slide-over TSX code drawer.
- Don't: Do not draw any phone frame, hardware bezel, real bank logo, or trademarked card-network emblem.
- Don't: Do not use real card numbers, real people names, or calendar years/dates (use synthetic expiry like 09/99).
- Don't: Do not load external fonts, CDN scripts, remote images, or backend APIs.
- Don't: Do not emit source maps in dist/ or cause horizontal overflow on 390x844 mobile viewports.
- Don't: Do not gate initial visibility behind scroll observers or clip-path reveal traps.

## Motion
- True CSS 3D perspective (1200px) stack spring transition (420ms cubic-bezier(0.22, 1, 0.36, 1)) moving selected cards forward along translateZ, translateY, scale, and rotateX while fanning remaining cards neatly behind.
- Pointer-tracked 3D micro-tilt (up to ±7deg rotateX/rotateY) and dynamic radial specular glare gradient sweeping smoothly across the active front card on hover.
- Smooth wheel-scroll and keyboard ArrowUp/ArrowDown/ArrowLeft/ArrowRight deck cycling with debounced tactile spring snapping.
- Instant frost-glass overlay transition (300ms ease-out) with backdrop blur, crystalline diagonal sheen, and icy #38BDF8 rim glow when toggling Freeze Card.
- Full prefers-reduced-motion support flattening 3D tilt/glare motion into crisp accessible card-layer swaps.

## Imagery
100% code-drawn vector and CSS material craft: custom inline SVG metallic EMV chip, contactless wave glyph, bespoke double-orbit geometric issuer mark, subtle SVG diagonal micro-line guilloche patterns, and Lucide icons (Eye, EyeOff, Snowflake, Copy, Check, ChevronUp, ChevronDown, ShieldCheck, Volume2, VolumeX, Code2, SlidersHorizontal, X).

## Tone
High-voltage industrial fintech luxury: obsidian carbon, razor-sharp electric volt, brushed metal sheen, and crisp tabular precision.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-stacked-payment-card-wallet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
