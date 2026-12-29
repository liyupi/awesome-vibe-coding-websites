# QR Table Ordering Restaurant Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive mobile-first QR table ordering and group dining mini-app for [BRAND] ([CUISINE_SUBTITLE]), located at [LOCATION]. Diners scanning a table QR code land directly at [TABLE_CODE] to browse categorized dishes with bespoke SVG food art, customize spice and add-ons in a bottom sheet, coordinate a multi-diner shared table cart, track live kitchen firing rounds, and settle an itemized split-bill receipt.

- Audience: Sit-down restaurant guests dining solo or in groups of 2 to 6 on smartphones, plus hospitality founders and product teams previewing the full ordering loop on desktop.
- Goal: Deliver an effortless, tactile scan-to-order dining experience with zero friction from menu browsing to multi-diner cart coordination, live kitchen visibility, and split-bill checkout, all backed by deterministic local state.
- Tone: Warm, appetizing, unhurried, and hospitality-forward — like a tactile printed bistro menu paired with a crisp modern dining companion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting under any subpath works with zero source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Define custom CSS tokens and spring easing keyframes (--ease-spring: cubic-bezier(0.22, 1, 0.36, 1)) plus prefers-reduced-motion overrides in src/index.css.
  - Keep all restaurant branding, menu categories, 14 dishes, modifiers, diner personas, initial shared cart, initial kitchen round, and scenario presets centralized in src/content.ts so swapping variables updates the whole app cleanly.
  - Persist shared cart items, active diner, kitchen rounds, tip percentage, split mode, and per-diner payment status in localStorage under a brand-derived key, with an instant Reset Demo action.
  - Use hash-based navigation (#/, #/kitchen, #/bill) synchronized with React state so every internal tab and scenario switcher updates the URL hash and opens cleanly on direct load.

## Variables
- [BRAND] — Restaurant name (default: "Saffron Hearth Bistro"). Fictional restaurant or dining venue name shown in the header, QR pass, and receipt.
- [CUISINE_SUBTITLE] — Cuisine subtitle (default: "Wood-Fired Levantine & Spice Kitchen"). Short culinary tagline under the restaurant name.
- [LOCATION] — Neighborhood address (default: "214 Mercer Courtyard, Portland"). Invented street address displayed in the venue info sheet and checkout receipt.
- [TABLE_CODE] — Default table label (default: "Table 08 · Courtyard Booth"). Table identifier shown on the active dining session header.
- [CURRENCY] — Currency symbol (default: "$"). Price prefix used with tabular-nums formatting across menu cards, cart, and split bill.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/qr-table-ordering-restaurant-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/qr-table-ordering-restaurant-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/qr-table-ordering-restaurant-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
