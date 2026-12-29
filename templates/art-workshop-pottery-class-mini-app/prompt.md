# Art Workshop Pottery Class Mini-App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a mobile-first weekend pottery wheel, rug-tufting, and soy-candle craft workshop booking mini-app located at [STUDIO_QUARTER], guided by [LEAD_MAKER], with [SOLO_PRICE] single seats and [DUO_DISCOUNT] paired tickets. At viewports <=640px it renders 100% edge-to-edge as a native mobile mini-program with zero outer frame; on desktop (>640px) it presents a clean minimalist framed interactive mobile viewport alongside a synchronized studio overview rail. All class slot selections, interactive ceramic glaze colorway preferences, solo/duo ticket bookings, and kiln-firing ready-for-pickup statuses persist to localStorage with zero external network calls.

- Audience: Weekend craft enthusiasts booking pottery wheel, rug-tufting, or candle workshops with friends, ceramicists managing studio kiln pickups, and creative workshop founders.
- Goal: Let guests browse weekend craft workshops, test ceramic glaze colorways live on an SVG stoneware vessel, claim a Solo or discounted Duo ticket bundle, and check when their fired ceramic piece is ready on the pickup shelf.
- Tone: Wabi-sabi tranquility, warm tactile paper, editorial craft magazine poise, unhurried and handmade.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly without source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700, 400 italic), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map them in tailwind.config.ts as serif, sans, and mono.
  - Centralize all brand variables ([BRAND], [STUDIO_QUARTER], [LEAD_MAKER], [SOLO_PRICE], [DUO_DISCOUNT]), 5 weekend craft workshops across Pottery Wheel, Rug Tufting, and Soy Candles with relative weekend slots, 5 authentic ceramic glaze colorways with SVG gradient stops and speckle configs, 4 stoneware vessel silhouettes, Solo/Duo bundle discount math, and 2 initial kiln-firing tracking pieces in src/content.ts.
  - Persist selected workshop and slot, chosen vessel silhouette and ceramic glaze colorway, Solo/Duo ticket mode, add-ons, confirmed studio bench passes, and kiln-firing stage/pickup window selections in localStorage keyed by [BRAND].
  - Synchronize the 4 screens via hash routes (#/classes, #/glaze, #/book, #/kiln), defaulting cleanly to #/classes when opened with no hash.

## Variables
- [BRAND] — Craft & pottery studio brand name (default: "KilnDay Studio"). Fictional weekend pottery, tufting, and candle workshop brand shown in header, kiln tags, and passes.
- [STUDIO_QUARTER] — Studio neighborhood & bench count (default: "Loom Lane · 8 Pottery Wheels"). Short fictional craft courtyard label displayed beneath the studio wordmark.
- [LEAD_MAKER] — Lead ceramicist & workshop host (default: "Hana Sato, Lead Ceramicist"). Fictional instructor name featured on wheel-throwing cards and kiln notes.
- [SOLO_PRICE] — Standard solo workshop ticket rate (default: "$68 / Seat"). Headline single-maker price displayed on pottery wheel workshop cards.
- [DUO_DISCOUNT] — Duo ticket bundle offer badge (default: "Duo Bundle · Save 16%"). Featured pair discount pill shown on the booking toggle and desktop rail.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/art-workshop-pottery-class-mini-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/art-workshop-pottery-class-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/art-workshop-pottery-class-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
