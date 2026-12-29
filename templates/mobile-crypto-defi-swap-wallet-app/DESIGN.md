---
name: "Mobile Crypto DeFi Swap Wallet App"
rounded: "none"
colors:
  deep_obsidian_stage: "#05070B"
  vault_surface: "#0D1118"
  elevated_slate: "#151B26"
  electric_volt_lime: "#C8FF2E"
  cryo_cyan_accent: "#38E8FF"
  ice_white_ink: "#F4F7FB"
  cool_slate_ink: "#8B96AB"
  signal_coral: "#FF5C72"
  hairline_border: "#202938"
typography:
  display_balance_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_navigation: { family: "Inter", weights: [400, 500, 600] }
  addresses_gas_fees_route_data: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "4px micro-grid inside the mobile shell (16px horizontal screen padding, 12px card gaps, 44px minimum touch targets on every button and tab); desktop studio stage uses 48px outer gutters with a 12-column balanced split pairing a 360px scenario console and a 402x812px framed mobile viewport."
radius: "32px outer architectural frame radius on desktop (0px edge-to-edge on mobile <= 640px), 20px primary bento/swap cards, 14px token rows and inputs, 9999px pill toggles and network chips."
---

# Mobile Crypto DeFi Swap Wallet App — Design System

## Overview
Build [BRAND], an interactive mobile-first non-custodial multi-chain portfolio and instant token swap wallet app with 100% fictional tokens ([PRIMARY_TOKEN], SOLA, AURA, KOVA, HXD, ORBA) and fictional chains ([NETWORK_SUITE]). On mobile viewports (<= 640px, verified at 390x844), render edge-to-edge as a native mobile app shell with zero horizontal overflow, fixed 4-tab bottom navigation, and slide-up bottom sheets. On desktop viewports (> 640px, verified at 1440x900), present a sleek architectural dark studio showcase: a centered-right frameless matte-slate interactive mobile viewport container (402x812px, zero commercial phone hardware silhouette) paired with a left-side interactive scenario & market-regime control panel so desktop reviewers can jump straight into Portfolio, Swap, Receive QR, Biometric Send, or Privacy Mask states in one click.

- Audience: Fintech founders, Web3 product teams, mobile UI engineers, and consumers evaluating self-custody swap wallet ergonomics.
- Tone: Razor-sharp, disciplined, high-trust obsidian fintech precision — crisp tabular figures, concise micro-copy, zero hype clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#05070B` — Outer desktop studio backdrop and deepest app canvas
- **Vault Surface** `#0D1118` — Primary mobile screen container, cards, and bottom sheet surface
- **Elevated Slate** `#151B26` — Interactive token rows, swap input wells, pill controls, and active tabs
- **Electric Volt Lime** `#C8FF2E` — Primary CTA buttons, active chart sparkline stroke, positive delta badge, and biometric hold ring
- **Cryo Cyan Accent** `#38E8FF` — Secondary multi-chain route connectors, L2 network indicator, and secondary token highlights
- **Ice White Ink** `#F4F7FB` — Primary balance display, headlines, and high-contrast values
- **Cool Slate Ink** `#8B96AB` — Secondary labels, network subtitles, and muted tabular metadata
- **Signal Coral** `#FF5C72` — Negative 24h deltas, high price-impact warnings, and cancel states
- **Hairline Border** `#202938` — 1px precision borders framing cards, bottom bar, and desktop mobile shell

## Typography
- **Display & Balance Numerals** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **UI Body & Navigation** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Addresses, Gas Fees & Route Data** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: 4px micro-grid inside the mobile shell (16px horizontal screen padding, 12px card gaps, 44px minimum touch targets on every button and tab); desktop studio stage uses 48px outer gutters with a 12-column balanced split pairing a 360px scenario console and a 402x812px framed mobile viewport.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% crisp code-drawn graphics with zero external image requests: bespoke multi-layered geometric SVG token emblems for HLX, SOLA, AURA, KOVA, HXD, and ORBA, custom SVG chain badges, interactive SVG sparkline with linear volt-lime gradient fill, deterministic 25x25 vector QR code matrix, and animated SVG concentric biometric fingerprint/vault-seal progress ring.

## Shapes
- Border radius: 32px outer architectural frame radius on desktop (0px edge-to-edge on mobile <= 640px), 20px primary bento/swap cards, 14px token rows and inputs, 9999px pill toggles and network chips. (token: `none`)

## Components
- Adaptive Shell & Desktop Scenario Stage (Full-bleed 100% width flex-col on <= 640px; centered max-w-[1160px] min-h-screen flex items-center justify-center gap-12 px-8 py-6 on desktop.)
- Mobile Top Vault Header & Chain Filter (Sticky top bar (56px height) with backdrop blur over #0D1118/90, followed by a compact 36px chain chip row with 8px gap and hidden scrollbar.)
- Portfolio Balance Hero & Interactive Sparkline Chart (Single-column elevated card (#0D1118 to #121823 gradient with 1px #202938 hairline), 20px internal padding, 3 equal-width >=44px action buttons below the chart.)
- Multi-Chain Token Holdings List (Vertical stack of 68px interactive rows with 10px spacing, tabular right-aligned balances, >=44px tap area, and clean zero-overflow truncation.)
- Instant Multi-Chain Swap Calculator & Route Preview (Compact single-column mobile workspace with 12px stacked input wells, overlapping 40px flip button, collapsible route breakdown card, and sticky bottom CTA above the tab bar.)
- Activity Ledger & Vault Security Tabs (Clean grouped mobile list cards inside the scrollable viewport with 44px toggle switches and expandable receipt accordions.)

## Do's and Don'ts
- Don't: Do not include any real cryptocurrency, wallet, exchange, or blockchain brand names or logos (no MetaMask, Phantom, Coinbase, Uniswap, Binance, Ethereum, Solana, Bitcoin, USDC, USDT, Arbitrum, Base).
- Don't: Do not draw a recognizable commercial smartphone hardware silhouette (no Apple/Android branded bezels, Dynamic Island, camera notches, or side hardware buttons) on desktop — use a clean architectural matte-slate viewport frame only on desktop (> 640px) and render 100% edge-to-edge with zero frame on mobile (<= 640px).
- Don't: Do not display any calendar years, month-day dates, or copyright years anywhere in the frontend UI; use only relative elapsed labels like '2m ago' or '1d ago'.
- Don't: Do not make any external network requests: zero Google Fonts CDNs, zero external APIs, zero external images or audio files, and zero analytics scripts.
- Don't: Do not ship source maps or leave horizontal overflow at 390x844 mobile or 1440x900 desktop; verify dist/ builds cleanly via npm run build with relative paths (base: './').
- Don't: Do not hide elements permanently with clip-path or opacity: 0 waiting for scroll observers; all content must render visibly on initial paint and respect prefers-reduced-motion.
- Don't: Do not mention any competitor names or internal platform names in the generated code or copy except the optional [CREDIT] variable.

## Motion
- Spring tab indicator pill glide (220ms cubic-bezier(0.22, 1, 0.36, 1)) across the 4 bottom navigation tabs
- Interactive SVG sparkline stroke morph & live pointer-scrub crosshair dot following mouse/touch horizontally across 1D/1W/1M/1Y timeframes
- Privacy balance mask blur-and-redact transition (180ms ease-out) toggling numeric figures between crisp currency and geometric bullet masks
- 180-degree rotating swap-pair flip button (260ms cubic-bezier(0.34, 1.56, 0.64, 1)) with simultaneous amount recalculation
- Slide-up bottom sheet transitions (260ms ease-out) with dimmed backdrop inside the mobile viewport for Receive QR, Biometric Send, Token Picker, and Slippage settings
- Hold-to-confirm biometric ring sweep (1100ms continuous radial SVG progress fill on pointerdown/touchstart/Spacebar with tactile Web Audio ticks and completion chime, honoring prefers-reduced-motion)

## Imagery
100% crisp code-drawn graphics with zero external image requests: bespoke multi-layered geometric SVG token emblems for HLX, SOLA, AURA, KOVA, HXD, and ORBA, custom SVG chain badges, interactive SVG sparkline with linear volt-lime gradient fill, deterministic 25x25 vector QR code matrix, and animated SVG concentric biometric fingerprint/vault-seal progress ring.

## Tone
Razor-sharp, disciplined, high-trust obsidian fintech precision — crisp tabular figures, concise micro-copy, zero hype clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-crypto-defi-swap-wallet-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
