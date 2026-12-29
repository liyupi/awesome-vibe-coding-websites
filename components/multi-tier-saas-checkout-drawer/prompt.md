# Multi-Tier SaaS Checkout Drawer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone pure-stage conversion-optimized SaaS subscription checkout component centered on a luminous alabaster studio canvas. Features smooth monthly-to-annual billing morphing with savings badge, selectable plan tiers, instant promo code validation, Card/Express/Wallet payment tabs, and a celebratory Web Audio + confetti completion receipt state.

- Audience: SaaS founders, frontend engineers, and product designers shipping high-trust upgrade drawers, pricing checkout modals, or billing flows.
- Goal: Deliver a tactile, production-grade checkout UI component that balances luminous fintech clarity with joyful micro-interactions and provides copyable React/Tailwind TSX inside a clean corner drawer.
- Tone: Luminous fintech precision: crisp, airy, trustworthy, high-contrast, and tactile.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false for clean static hosting with zero source maps.
  - Import @fontsource/plus-jakarta-sans (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Define Tailwind font tokens (display: Plus Jakarta Sans, sans: Inter, mono: JetBrains Mono) and custom specular sheen / digit-roll / checkmark draw keyframes in src/index.css.
  - Store all plans, billing tiers, valid promo codes, default synthetic card details, and copyable TSX code cleanly in src/content.ts.
  - Implement src/audio.ts with pure Web Audio API synthesis for soft pill clicks, promo validation pop, and celebratory chord chime (only activated after user interaction, with mute control).

## Variables
- [BRAND] — SaaS product name (default: "AlderStack"). Fictional SaaS product name displayed in the checkout card header and receipt.
- [PLAN_NAME] — Highlighted plan tier (default: "Growth Studio"). Default active subscription tier pre-selected on load.
- [PROMO_CODE] — Applied promo code (default: "FOUNDER25"). Valid promotional code applied by default (25% off); users can also try LAUNCH15 or remove it.
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Single currency symbol prefixed to all plan prices and totals.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/multi-tier-saas-checkout-drawer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/multi-tier-saas-checkout-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/multi-tier-saas-checkout-drawer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
