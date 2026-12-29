# Fresh Seafood Butcher Box Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first artisanal morning-catch seafood and craft butcher delivery mini-program operating from [PORT_MARKET], curated by [HEAD_FISHMONGER], featuring daily drops led by [SIGNATURE_CUT] shipped inside [COLD_TEMP] insulated boxes. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer bezel; on desktop (>640px) it presents a clean minimalist warm-paper architectural mobile viewport container beside a synchronized live cold-chain crate ledger rail. Core workflows include live small-batch freshness cards with bespoke editorial SVG illustrations and stock counters, custom weight and butcher/fishmonger cut prep configurators, an insulated cold-chain relative delivery window selector, and a dynamically paired editorial chef recipe card with servings scaler — all persisted to localStorage with zero external calls and zero calendar dates.

- Audience: Home cooks ordering dayboat seafood and dry-aged craft meats, independent fishmongers and pasture butchers launching direct mobile crates, and warm editorial commerce UI builders.
- Goal: Let a shopper inspect dawn-landed seafood and heritage butcher cuts with live batch counts, customize weight and knife prep to order, reserve an insulated cold-chain delivery window, and unlock a matched chef recipe card in under a minute.
- Tone: Warm unbleached paper, organic artisanal craft market warmth, refined culinary print editorial restraint, tactile butcher-twine dividers, and trustworthy cold-chain precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and map them in tailwind.config.ts as display, sans, and mono.
  - Centralize all brand variables ([BRAND], [PORT_MARKET], [HEAD_FISHMONGER], [COLD_TEMP], [SIGNATURE_CUT]), 6 small-batch seafood and craft butcher products with provenance, live stock counts, weight tiers, and cut prep options, 4 relative insulated cold-chain delivery windows, and 3 paired editorial chef recipes with scalable ingredient lists in src/content.ts.
  - Persist crate items, selected weight tiers, custom cut prep options, butcher notes, chosen cold-chain delivery window, doorstep drop preference, recipe serving count, checked pantry ingredients, and confirmed dispatch stamp in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/catch, #/prep, #/delivery, #/recipe), defaulting cleanly to #/catch when opened with no hash.

## Variables
- [BRAND] — Seafood & craft butcher purveyor name (default: "HarborCrate"). Fictional artisanal morning-catch seafood and craft butcher delivery brand.
- [PORT_MARKET] — Harbor stall or butcher bench location (default: "Tidewater Pier · Stall 7"). Short fictional coastal market stall shown in the sticky header and dispatch stamp.
- [HEAD_FISHMONGER] — Lead fishmonger & craft butcher name (default: "Monger Nora Lind"). Fictional purveyor curator featured on the dawn drop banner and chef recipe card.
- [COLD_TEMP] — Cold-chain insulation temperature tag (default: "1.5°C Cold-Chain"). Chilled insulated crate status badge displayed in header and delivery tab.
- [SIGNATURE_CUT] — Lead daily catch highlight label (default: "Wild King Salmon · $26"). Featured dawn-drop cut highlighted in the editorial banner and overview rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/fresh-seafood-butcher-box-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/fresh-seafood-butcher-box-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/fresh-seafood-butcher-box-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
