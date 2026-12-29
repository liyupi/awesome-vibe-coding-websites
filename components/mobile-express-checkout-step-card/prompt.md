# Mobile Express Checkout Step Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Express Checkout Step Card UI component centered cleanly on a bright frosted daylight studio stage (#F5F7FA) for [BRAND] featuring [PRODUCT_NAME] ([SUBTOTAL]) shipping to [CUSTOMER_NAME] at [SHIPPING_CITY]. The 3-step interactive accordion (1. Shipping -> 2. Delivery Speed -> 3. Payment) opens in its high-recognition active state (Step 1 cleanly collapsed into an emerald summary row, Step 2 expanded with live price-updating speed tiers, Step 3 queued below). Completing each step smoothly collapses it into a crisp emerald summary row with one-tap Edit while opening the next step via spring height interpolation, culminating in an animated Place Order confirmation burst and synthesized Web Audio chime — accompanied by a single compact floating Controls and Code pill fixed at bottom-4 right-4.

- Audience: Frontend engineers, mobile product designers, and e-commerce founders prototyping calm, high-conversion multi-step checkout accordion primitives in React and TypeScript.
- Goal: Deliver a museum-grade, immediately interactive 3-step express checkout card with silky spring height transitions, crisp emerald completed summary rows, live order subtotal recalculation, tactile order confirmation burst, and copyable self-contained TSX source code.
- Tone: Calm, minimal, frosted daylight precision with reassuring emerald confirmation cues and tactile spring mechanics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static paths resolve cleanly on any subpath with zero source maps.
  - Import @fontsource/plus-jakarta-sans (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them as sans and mono in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [PRODUCT_NAME], [SUBTOTAL], [CUSTOMER_NAME], [SHIPPING_CITY]), saved address presets, 3 fictional delivery speed tiers (Standard Parcel Free, Express Courier $9.00, Same-Day Local $18.00), 3 generic payment methods (Saved Card •••• 4821, Instant Wallet, Split 3x), and promo code STUDIO10 in src/content.ts.
  - Implement a pure Web Audio API tactile sound synthesizer in src/lib/checkoutAudio.ts that activates lazily after first user gesture, honors a visible mute toggle, and plays crisp muted clicks on radio selection, a gentle rising interval on step completion, and a warm emerald chord chime on Place Order.
  - Animate accordion height cleanly with spring-like CSS grid-template-rows (0fr -> 1fr) transitions and guard all celebration burst keyframes under @media (prefers-reduced-motion: reduce).

## Variables
- [BRAND] — Fictional merchant store name (default: "Loom & Clay"). Short invented design-goods shop label displayed in the compact checkout card header.
- [PRODUCT_NAME] — Cart item summary title (default: "Ceramic Pour-Over Set"). Concise physical item name shown in the compact top order pill.
- [SUBTOTAL] — Base item price before shipping (default: "$68.00"). Base numeric currency amount that updates dynamically as delivery speed or promo changes.
- [CUSTOMER_NAME] — Default recipient full name (default: "Nora Vance"). Fictional customer name shown in the Shipping step and collapsed emerald summary row.
- [SHIPPING_CITY] — Default street and city address (default: "214 Cedar Ln, Portland"). Invented street address and city displayed in the Shipping summary.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-express-checkout-step-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-express-checkout-step-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-express-checkout-step-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
