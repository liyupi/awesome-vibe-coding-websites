# Specialty Coffee Order Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a production-ready, mobile-first specialty pour-over coffee and espresso bar ordering mini-app for [BRAND] in [CITY]. The viewport itself is the app across all breakpoints (mobile bottom tab bar, tablet/desktop adaptive left rail + persistent order-ticket sidebar — never draw a fake phone frame). Ship a pre-populated editorial ordering experience with origin & process menu filtering, a deep drink customizer featuring a real-time 5-axis SVG tasting-note radar, a live interactive 4-stage brew queue tracker, a tiered [LOYALTY_CLUB] membership card with redeemable vouchers, a deterministic SVG QR pickup pass, a nearby roastery store selector with an interactive SVG neighborhood map, optional Web Audio tactile click feedback with a visible mute toggle, and full localStorage persistence backed by a single-file src/content.ts branding & catalog config.

- Audience: Specialty coffee regulars, mobile pick-up commuters, and boutique roastery owners who want tactile, frictionless ahead-of-line pour-over and espresso ordering.
- Goal: Let customers discover single-origin drinks, dial in exact bean/roast/milk/ice/shot specifications with instant flavor feedback, place an order that advances live through brew stages, earn and redeem loyalty stars, and flash a pickup QR pass at their chosen neighborhood bar.
- Tone: Warm, tactile, unhurried, and deeply knowledgeable — like an uncoated letterpress tasting card handed across a sunlit cedar coffee bar.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set `base: './'` and `build: { sourcemap: false }` in vite.config.ts so the static bundle runs from any subpath with zero source maps.
  - Import self-hosted weights of `@fontsource/fraunces`, `@fontsource/plus-jakarta-sans`, and `@fontsource/jetbrains-mono` in `src/main.tsx` and map `font-display`, `font-sans`, and `font-mono` in `tailwind.config.js`.
  - Centralize ALL editable brand strings, city & roastery bars, single-origin microlot beans, menu drinks, pastries, customizer modifiers, loyalty tiers, reward vouchers, and default pre-populated cart/queue orders in one cleanly typed `src/content.ts` file.
  - Implement hash-based view routing (`#/`, `#/queue`, `#/pass`, `#/stores`) in React state synced with `window.location.hash` so direct deep links and back/forward navigation always resolve without a server.
  - Persist cart items, active & completed brew queue orders, selected pickup roastery bar, loyalty star balance, redeemed reward vouchers, and audio mute preference in `localStorage` under a single versioned key derived from `[BRAND]`, always seeding rich pre-populated defaults on first visit.
  - Create a lightweight `src/lib/sound.ts` module using pure Web Audio API synthesis (subtle warm wood-tap clicks, slider ticks, and a soft ceramic harmonic chime on order placement) that starts only after a user gesture, defaults cleanly with an always-visible mute/unmute button in the top bar / left rail, and respects `prefers-reduced-motion`.
  - Create a deterministic pure-SVG QR matrix generator (`src/lib/qr.ts`) that renders a sharp, scannable-looking Finder-pattern + data-module SVG matrix directly from the active order ticket code and member ID with zero external APIs or libraries.

## Variables
- [BRAND] — Roastery brand name (default: "Koffie Roasters"). Fictional specialty coffee roastery name shown in the wordmark, order tickets, and pass card
- [CITY] — Home city (default: "Portland"). City used for neighborhood roastery bar locations and walking-map copy
- [SIGNATURE_LOT] — Featured single-origin microlot (default: "Yirgacheffe Kochere"). Flagship seasonal single-origin coffee highlighted in the hero and default pour-over customizer
- [LOYALTY_CLUB] — Loyalty membership card name (default: "Koffie Star Pass"). Name of the tiered star-loyalty program displayed on the membership card
- [CURRENCY] — Currency symbol (default: "$"). Currency prefix rendered next to menu prices, modifier upcharges, and cart totals
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/specialty-coffee-order-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/specialty-coffee-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/specialty-coffee-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
