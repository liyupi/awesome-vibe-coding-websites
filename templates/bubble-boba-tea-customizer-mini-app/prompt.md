# Craft Boba & Tea Customizer App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A boutique hand-crafted boba and fresh fruit tea ordering mini-app for [BRAND] in [CITY_DISTRICT], centered around an interactive procedural layered SVG cup studio that fills dynamically with selected tea base, milk style, toppings, ice level, and sweetness while computing real-time kcal, caffeine, and pricing alongside a house menu, pickup queue tracker, eight-stamp loyalty card, and persistent localStorage cart checkout.

- Audience: Neighborhood boba and specialty tea drinkers ordering quick mobile pickup, plus boutique beverage founders and product teams needing a tactile ordering PWA.
- Goal: Make drink customization joyful, transparent, and fast by giving immediate visual cup feedback, live nutrition and price clarity, one-tap barista presets, and frictionless pickup ordering.
- Tone: Warm, handcrafted, playful yet disciplined — like a sunlit neighborhood tea counter with stamped kraft-paper menus and crisp tactile detents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static hosting works from any subpath without shipping source maps.
  - Import @fontsource/fraunces (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (500, 600, 700) in src/main.tsx and bind fontFamily tokens in tailwind.config.js.
  - Centralize all brand variables, tea bases, milk styles, toppings, signature presets, house menu drinks, neighborhood pickup bars, stamp rewards, and initial seed orders in src/content.ts so changing variables rewrites copy cleanly.
  - Keep localStorage persistence (cart, active & past pickup orders, stamp count, redeemed vouchers, saved custom recipes, selected store bar, sound preference) in src/storage.ts with defensive JSON parsing.
  - Synthesize subtle, pleasant tactile clicks, cup-shake ice clinks, pearl pops, and ink-stamp thuds via the Web Audio API in src/sound.ts (lazy AudioContext created strictly after the first user gesture, muted toggle exposed in the top bar).
  - Use hash routing (#/customize, #/menu, #/queue, #/stamps) defaulting to #/customize when opened without a hash or with an unknown hash, and define smooth spring keyframes and prefers-reduced-motion fallbacks in src/index.css.

## Variables
- [BRAND] — Tea bar brand name (default: "Mochi Leaf Tea"). Fictional boutique boba or craft tea bar name.
- [CITY_DISTRICT] — Neighborhood or district (default: "Maple Arcade"). Fictional neighborhood name for the flagship pickup counter.
- [SIGNATURE_DRINK] — Flagship signature drink name (default: "Roasted Oolong Cheese Cloud"). Hero drink loaded by default in the Cup Lab customizer.
- [PICKUP_PREFIX] — Queue ticket letter prefix (default: "M"). Single uppercase letter used for pickup tickets like M-042.
- [PROMO_CODE] — Demo cart discount code (default: "MOCHI15"). Short uppercase promo code granting 15% off inside the checkout drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/craft-boba-tea-customizer-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bubble-boba-tea-customizer-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bubble-boba-tea-customizer-mini-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
