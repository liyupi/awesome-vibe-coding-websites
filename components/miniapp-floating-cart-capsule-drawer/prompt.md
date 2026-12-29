# MiniApp Floating Cart Capsule Drawer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome standalone UI component stage presenting the [BRAND] MiniApp Floating Cart Capsule Drawer centered on a warm alabaster studio backdrop (#F6F3EC). Above a sculpted high-contrast obsidian cart capsule (#171513) float 3 tactile quick-add mini product chips that fire smooth quadratic Bezier parabolic dot-fly animations into the shopping bag badge on tap. The obsidian capsule houses an integrated free-delivery progress ribbon toward [FREE_DELIVERY_THRESHOLD], a bouncing item-count badge, a vertically rolling tabular-nums price odometer, and a citrus-gold (#F4B426) [CHECKOUT_CTA] pill button. Clicking the capsule body smoothly expands a scrollable warm-porcelain item stepper drawer directly above the docked capsule, with full quantity controls, empty-bag recovery, inline checkout confirmation state, and optional procedural Web Audio micro-clicks. All playground triggers, TSX code export, and optional credit reside strictly inside a compact fixed bottom-4 right-4 pill tagged with data-vf-stage-chrome.

- Audience: Mobile commerce engineers, product designers, and mini-program teams crafting tactile add-to-bag physics, animated price counters, and expandable checkout sheets.
- Goal: Deliver an immediately interactive, museum-grade floating shopping cart capsule and expanding item-stepper drawer primitive with genuine parabolic trajectory physics, rolling price odometer, threshold progress meter, and copyable React + Tailwind TSX code.
- Tone: Warm humanist tactile minimalism — calm alabaster paper surface, crisp obsidian mass, and inviting citrus-gold action warmth.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static CDN subpath deployments work cleanly with zero source maps.
  - Import @fontsource-variable/plus-jakarta-sans and @fontsource/jetbrains-mono in src/main.tsx; configure Tailwind fontFamily sans and mono with font-variant-numeric: tabular-nums on price odometer and quantity counters.
  - Centralize [BRAND], [SHOP_CATEGORY], [FREE_DELIVERY_THRESHOLD], [CHECKOUT_CTA], the 3 quick-add mini product catalog items (name, flavor note, unit price, bespoke geometric SVG dish icon key, accent tint), initial pre-loaded cart quantities, accent presets, and copyable TSX snippet in src/content.ts.
  - Implement a lightweight procedural Web Audio synthesizer in src/lib/audio.ts (lazy AudioContext unlocked on first user gesture) generating soft wooden-pop launch cues, crisp bag-landing ticks, gentle stepper clicks, a subtle two-note free-delivery chime, and a warm checkout chord.
  - Implement parabolic dot-fly animations via requestAnimationFrame computing live DOM bounding rects from the tapped quick-add chip button center to the cart bag badge center with a curved elevated quadratic Bezier control point so particles arc cleanly at 60fps across both 1440px desktop and 390px mobile.
  - Set document <title> to '[BRAND] — MiniApp Floating Cart Capsule Drawer' and include an inline warm obsidian & citrus-gold bag SVG favicon in index.html.

## Variables
- [BRAND] — Fictional artisan mini-shop brand name (default: "Saffron Hearth"). Fictional bakery, cafe, or kitchen mini-shop name used in the page title, accessible aria labels, drawer subheader, and exported TSX code.
- [SHOP_CATEGORY] — Short product category label (default: "Bakery & Cold Brew"). Concise 2-3 word label shown quietly inside the expanded cart sheet header.
- [FREE_DELIVERY_THRESHOLD] — Free delivery threshold amount in USD (default: "20"). Numeric dollar threshold (e.g. 20) controlling the live progress bar and free-delivery unlock state.
- [CHECKOUT_CTA] — Primary checkout button label (default: "Checkout"). Concise 1-2 word CTA inside the citrus-gold pill button on the right edge of the obsidian cart capsule.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/miniapp-floating-cart-capsule-drawer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/miniapp-floating-cart-capsule-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/miniapp-floating-cart-capsule-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
