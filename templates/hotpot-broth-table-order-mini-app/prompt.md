# Hotpot Broth & Table Order Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile, warm Neo-Chinese mobile-first table ordering and live cooking companion web app for [BRAND], a boutique hotpot house in [CITY]. Diners at [TABLE_LABEL] configure dual or quad split-pot broths (featuring [SIGNATURE_BROTH]), browse categorized fresh ingredients with live per-item boil countdown timers and gentle Web Audio chimes, compose custom dipping sauces, and split the shared table check per guest with full localStorage persistence.

- Audience: Table-side hotpot diners ordering together on smartphones, plus hosts and small dining groups browsing on tablets or desktop screens.
- Goal: Make communal hotpot ordering intuitive, tactile, and joyful from first broth selection through perfectly timed dips and frictionless per-seat bill splitting.
- Tone: Warm, editorial, craft-forward Neo-Chinese hospitality — calm stoneware tactility paired with appetizing sensory precision, never loud fast-food clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load cleanly from any subpath.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Register custom color tokens (paper, stoneware, walnut, smoked, cinnabar, saffron, celadon, hairline) and subtle spring transitions in tailwind.config.ts and src/index.css, honoring @media (prefers-reduced-motion: reduce).
  - Centralize all restaurant copy, broth options, ingredients catalog, dipping sauce recipes, preset timers, and initial guest table state in a single clean src/content.ts file driven by template variables.
  - Implement a zero-dependency Web Audio API sound module in src/lib/audio.ts that initializes lazily after the first user gesture, synthesizes soft porcelain click detents and a gentle singing-bowl completion chime, and respects a persistent mute/unmute toggle.
  - Persist pot configuration, active guest roster, cart items, sent kitchen waves, custom sauce recipes, active boil timers, tip percentage, and sound mute state in localStorage under a key derived from the brand slug, with a one-click Reset Demo Table action.

## Variables
- [BRAND] — Restaurant brand name (default: "Hearth & Broth"). Invented boutique hotpot house name used in the seal badge, header, and receipt.
- [CITY] — Restaurant city (default: "Portland"). City displayed in the dining room subtitle and kitchen receipt header.
- [TABLE_LABEL] — Active table & room label (default: "Table 08 · Courtyard"). Table identifier shown in the sticky status strip and table ticket.
- [SIGNATURE_BROTH] — House signature mala broth name (default: "Sichuan Mala Tallow"). Name of the flagship crimson broth featured in Chamber A of the split pot.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Prefix for all menu, pot surcharge, sauce bar, and split-bill amounts.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/hotpot-broth-table-order-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/hotpot-broth-table-order-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/hotpot-broth-table-order-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
