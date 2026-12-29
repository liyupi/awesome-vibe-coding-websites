# Mobile Airport DutyFree Pickup Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first international terminal duty-free fragrance, skincare, and rare spirits preorder & departure-gate pickup mini-program for [BRAND] at [TERMINAL]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a refined alabaster editorial mini-app with zero outer frame and zero horizontal overflow; on desktop (>640px) it presents a gallery-alabaster architectural mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: International departures passengers, gift shoppers, and luxury travel-retail product teams looking for effortless airside preordering, crystal-clear duty-free tax savings, custom gift coffret personalization, and rapid gate-side QR pickup.
- Goal: Let travelers monitor their live flight preorder cutoff countdown, browse code-drawn sculptural beauty and spirits lookbook pieces with duty-free vs city-retail savings, customize monogrammed gift sets, verify customs liquid allowances in an express bag, and collect sealed STEB orders via a deterministic gate pickup QR pass persisted in localStorage.
- Tone: Luminous, sculptural, editorial, understated, and tactile—like a Parisian alabaster perfumery lookbook engineered for effortless departure-gate collection.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset resolves via relative paths with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all brand strings, flight cutoff details, 6 fictional artisanal houses and products (with duty-free vs city-retail prices, liquid ml volumes, and olfactory/tasting notes), gift coffret pairings, pickup counter locations, and past order summaries inside src/content.ts keyed by section.
  - Include a subtle Web Audio API boutique chime helper (src/sound.ts) synthesizing a delicate crystalline bell tone when adding a coffret or confirming gate pickup after user gesture, governed by a visible mute/unmute icon button.
  - Persist express bag items, quantities, silk wrap toggle, custom monogram initials, selected pickup counter, active order packing stage, and past orders in localStorage under a namespace derived from [BRAND], with a Reset Demo State control on desktop.
  - Respect prefers-reduced-motion cleanly across product drawer slides, shimmer ribbons, and QR scan animations.

## Variables
- [BRAND] — Duty-free boutique brand name (default: "Aether Duty-Free"). Fictional international terminal luxury duty-free boutique.
- [TERMINAL] — Airport terminal & concourse (default: "Terminal 2 · International Departures"). Fictional terminal wing displayed in the boutique header.
- [FLIGHT_BADGE] — Active flight & boarding gate (default: "Flight AE-802 · Gate C18"). Fictional departure flight and gate used for pickup timing.
- [PICKUP_COUNTER] — Express pickup counter label (default: "Counter C18 · 90s to Gate"). Primary airside collection counter near the boarding gate.
- [SAVINGS_HIGHLIGHT] — Headline tax-savings claim (default: "Up to 26% Below City Retail"). Editorial tax-free comparison banner highlight.
- [FLAGSHIP_HOUSE] — Featured fictional beauty house (default: "Maison Solis"). Fictional fragrance house featured in the runway hero lookbook.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-airport-dutyfree-pickup-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mobile-airport-dutyfree-pickup-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-airport-dutyfree-pickup-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
