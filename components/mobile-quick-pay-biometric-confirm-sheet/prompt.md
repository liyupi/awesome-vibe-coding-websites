# Mobile Quick Pay Biometric Confirm Sheet

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] Mobile Quick Pay Biometric Confirm Sheet centered on a deep matte obsidian studio backdrop (#0A0B0F). Inside a sculpted smoked-glass checkout bottom sheet sit a merchant header for [MERCHANT_NAME], a switchable three-card payment source selector, a delivery destination row ([SHIPPING_LINE]) with shipping speed toggle, an expandable itemized subtotal/shipping/tax summary totaling [ORDER_TOTAL], and an interactive Pay Now trigger that morphs smoothly into a circular optical biometric face-ring scan before snapping into an animated emerald (#10B981) checkmark circle with celebratory procedural Web Audio feedback. All playground triggers, accent swatches, audio controls, copyable TSX code, and optional credit live strictly inside a compact bottom-right floating Controls & Code pill tagged with data-vf-stage-chrome.

- Audience: Fintech design engineers, checkout conversion specialists, and dark-mode UI developers building tactile mobile payment confirmation sheets.
- Goal: Showcase a museum-grade, immediately interactive obsidian glass quick-pay confirmation sheet featuring crisp tabular currency alignment, smooth card switching, expandable order breakdown, luminous biometric scan-to-emerald-check physics, and copyable React + Tailwind TSX code.
- Tone: Precision dark fintech craft, smoked obsidian optical glass, authoritative tabular clarity, and gratifying luminous confirmation physics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static output runs cleanly from any relative subpath with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono directly in src/main.tsx; configure Tailwind fontFamily sans and mono with font-variant-numeric: tabular-nums on all currency amounts, card digits, and tax rows.
  - Store [BRAND], [MERCHANT_NAME], [ORDER_TOTAL], [SHIPPING_LINE], [ACCENT_HEX], three fictional metallic payment cards, itemized cart lines, shipping speed options, accent presets, and the dynamic TSX snippet generator in src/content.ts.
  - Implement a procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked strictly on first pointer or keyboard gesture) producing soft frosted-glass click detents on card/drawer switches, a gentle harmonic dual-pulse radar hum during biometric scan, a low muted double-thud for declined demo state, and a warm ascending emerald major-ninth chime when payment confirms.
  - Set document <title> to '[BRAND] — Mobile Quick Pay Biometric Confirm Sheet' and include an inline geometric obsidian diamond-check SVG favicon in index.html.

## Variables
- [BRAND] — Fintech wallet or app name (default: "Aurex"). Fictional fintech wallet or checkout brand name shown in the sheet emblem, page title, and generated TSX code.
- [MERCHANT_NAME] — Merchant display name (default: "Aurex Studio Goods"). Fictional store or studio name displayed in the payment sheet header.
- [ORDER_TOTAL] — Default order total amount (default: "$184.50"). Base formatted grand total matching the default itemized subtotal plus tax before optional express courier upgrades.
- [SHIPPING_LINE] — Delivery address line (default: "418 Mercer Loft · Seattle, WA 98109"). Concise single-line fictional delivery street and city displayed in the shipping row.
- [ACCENT_HEX] — Primary luminous scan accent hex (default: "#38BDF8"). Luminous accent driving active card rim highlights, optical biometric scan rings, and the Pay Now specular edge.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-quick-pay-biometric-confirm-sheet in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-quick-pay-biometric-confirm-sheet?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-quick-pay-biometric-confirm-sheet · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
