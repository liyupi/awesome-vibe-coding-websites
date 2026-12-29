# New Year SaaS Annual Pricing Campaign

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-high-conversion New Year Annual Plan promotional campaign landing page for [BRAND] ([PRODUCT_CATEGORY]). Designed in a precision obsidian-and-champagne-volt aesthetic so founders can swap every brand detail, pricing tier, seat formula, voucher code, testimonial, and FAQ inside one single src/content.ts file in five minutes. Features a live rolling New Year campaign countdown computed strictly via new Date() (zero hardcoded calendar years or fixed month-day dates), an interactive Hero Rate-Lock Telemetry Card, a localStorage-persisted Team Seat & Annual ROI Savings Calculator computing exact annual dollar/percentage savings plus payback weeks with an interactive 12-cycle SVG cost curve, transparent Starter / Pro / Team / Lifetime pricing cards, an interactive Feature Unlock & Tool Consolidation Checklist, a filterable comparison matrix, founder proof wall, FAQ accordion, subtle Web Audio tactile clicks with top-bar mute toggle, and a printable CFO Quote Preview modal.

- Audience: Engineering leaders, SaaS founders, indie makers, and FinOps decision-makers evaluating annual software upgrades during a seasonal rate-lock window.
- Goal: Drive decisive upgrades from monthly billing or trial tiers into locked annual plans and Founder Lifetime Passes by making dollar savings, payback weeks, and feature unlocks transparent and tangible.
- Tone: Razor-sharp, transparent, financial-grade technical clarity — concrete numbers, zero inflated marketing fluff, calm confidence.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for clean static hosting with relative paths and zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Define CSS custom properties in src/index.css for the obsidian, carbon slate, champagne-volt, champagne-gold, signal emerald, and precision hairline palette, plus an ink-on-white @media print stylesheet for printing the CFO Quote Preview modal cleanly.
  - Centralize every single brand string, countdown label, pricing tier definition (Starter, Pro, Team, Lifetime), calculator formula defaults, voucher codes, 8 interactive feature-unlock checklist items, comparison matrix categories/rows, founder testimonials, and FAQ answers inside one cleanly typed src/content.ts file.
  - Implement a pure Web Audio API tactile sound synthesizer in src/lib/sound.ts (crisp dial tick on seat slider steps, mechanical switch click on billing mode toggle, clean harmonic volt ping on voucher apply and quote lock) initialized strictly after the first user gesture with a persistent header mute toggle.
  - Persist team seat count, selected plan, billing mode, ROI assumptions, checked feature-unlock items, active voucher code, and sound preference in localStorage.

## Variables
- [BRAND] — SaaS product brand name (default: "CadenceCloud"). Fictional developer workflow and release observability SaaS platform.
- [PRODUCT_CATEGORY] — Product category descriptor (default: "Release & Workflow Telemetry Cloud"). Concise product category label shown in eyebrows and hero badges.
- [CAMPAIGN_HEADLINE] — Hero campaign headline (default: "Lock annual SaaS pricing at 38% off"). Primary high-impact New Year campaign hero headline without any calendar year.
- [ANNUAL_DISCOUNT_LABEL] — Annual savings badge copy (default: "Save 38% on Annual Plans"). Short savings callout used on switches and campaign ribbons.
- [LIFETIME_PRICE] — Founder Lifetime Pass price (default: "$499"). One-time price for the limited seasonal Founder Lifetime Pass.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-saas-annual-pricing-campaign in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-saas-annual-pricing-campaign?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-saas-annual-pricing-campaign · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
