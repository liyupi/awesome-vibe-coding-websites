# Mobile Floating Cart Morph Bar

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone Mobile Floating Checkout Cart Bar component for [BRAND] ('[CART_LABEL]', currency '[CURRENCY_SYMBOL]', complimentary courier above [CURRENCY_SYMBOL][FREE_SHIP_THRESHOLD], primary CTA '[CHECKOUT_CTA]') centered cleanly on a pure white minimalist studio canvas (#FFFFFF). Fluidly morphs with spring layout choreography between a compact pill-shaped floating cart bar and an expandable itemized order summary sheet with live +/- quantity steppers, a rolling vertical digit odometer price counter, parabolic flying-badge micro-pop on item add, complimentary courier progress meter, and animated Express Checkout confirmation — paired with ONE compact collapsed floating Controls & Code pill strictly at fixed bottom-4 right-4 tagged with data-vf-stage-chrome.

- Audience: Design engineers, luxury e-commerce interaction designers, and frontend developers building morphing mobile checkout docks, rolling price odometers, and tactile cart micro-interactions in React, TypeScript, and Tailwind CSS.
- Goal: Deliver one singular, museum-grade minimal luxury tactile floating cart bar that smoothly morphs into an itemized order summary drawer at authentic mobile dimensions with zero outer chrome, exact live math, silky odometer digit rolls, parabolic flying-badge micro-pops, and copyable React/Tailwind/shadcn TSX code.
- Tone: Minimalist luxury atelier craft — sculpted matte obsidian lacquer against pure gallery white, satin champagne brass accents, editorial serif-and-mono contrast, tactile mechanical detents, and zero clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' } so the static production bundle runs cleanly under any subpath with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and map serif, sans, and mono font families in tailwind.config.ts.
  - Centralize all default variables ([BRAND], [CART_LABEL], [CURRENCY_SYMBOL], [FREE_SHIP_THRESHOLD], [CHECKOUT_CTA]), three starting curated luxury objects (Hinoki Glass Vessel at 96, Brushed Brass Tray at 68, Bergamot Solid Balm at 54 -> exact initial subtotal 218.00 + 14.00 courier = 232.00 total, 32.00 from complimentary courier at 250), one optional quick-add companion item (Linen Travel Pouch at 42), surface finish tokens (Obsidian Lacquer and Alabaster Porcelain), spring speed presets, and clean copyable React/Tailwind/shadcn FloatingCartMorphBar TSX & CSS snippets inside src/content.ts.
  - Implement a crisp vertical-rolling tabular digit odometer component in src/components/PriceOdometer.tsx that smoothly animates every changing digit column (0-9 vertical reel with tabular-nums and clean masked overflow) whenever quantities or shipping totals change, with zero flicker and strict arithmetic accuracy.
  - Implement the standalone morphing cart component in src/components/FloatingCartMorphBar.tsx with smooth spring container morphing between Compact Floating Pill (width 348px max, height 64px, rounded-full) and Expanded Itemized Summary Sheet (width 404px max, rounded-[30px]), parabolic flying-badge micro-pop particles launched via requestAnimationFrame / WAAPI from clicked Add/+ triggers directly into the cart count badge (bouncing the badge on impact), live +/- steppers (removing an item cleanly if stepped to 0 with an inline Restore option when empty), and an Express Checkout state machine (idle -> authorizing shimmer -> confirmed luxury receipt checkmark -> Reset Bag).
  - Implement a zero-dependency Web Audio API tactile audio engine in src/lib/cartAudio.ts (strictly muted until toggled on by user click): crisp mechanical watch-crown tick on +/- stepper press, soft velvet filter sweep on pill-to-sheet morph, delicate harmonic chime on flying-badge catch or complimentary-shipping unlock, and warm luxury triad on order confirmation. Honor @media (prefers-reduced-motion: reduce) everywhere.

## Variables
- [BRAND] — Fictional luxury atelier or object brand (default: "Maison Verve"). Short invented luxury studio or atelier name displayed subtly in the cart drawer header.
- [CART_LABEL] — Shopping bag header label (default: "Atelier Bag"). Concise title for the expandable order summary sheet.
- [CURRENCY_SYMBOL] — Single-character currency symbol (default: "$"). Currency prefix rendered ahead of all odometer prices (e.g. $, €, £).
- [FREE_SHIP_THRESHOLD] — Complimentary courier threshold amount (integer) (default: "250"). Numeric subtotal target that unlocks complimentary express courier shipping.
- [CHECKOUT_CTA] — Primary checkout button label (default: "Express Checkout"). Concise action label on both the compact floating pill and expanded drawer CTA.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-floating-cart-morph-bar in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-floating-cart-morph-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-floating-cart-morph-bar · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
