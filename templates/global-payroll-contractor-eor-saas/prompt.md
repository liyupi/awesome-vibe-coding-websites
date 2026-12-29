# Global Payroll Contractor EOR SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A warm humanist B2B fintech SaaS landing page for [BRAND], a global contractor payout, unified payroll, and Employer-of-Record platform operating across [COUNTRY_COUNT] countries. Includes an interactive above-the-fold multi-currency batch payout simulator, an 8-country statutory tax and employment cost calculator, a localized compliance readiness checklist, and a transparent per-seat headcount pricing estimator.

- Audience: VP of Finance, Controllers, Heads of People Operations, and remote-first startup founders hiring full-time employees and contractors internationally.
- Goal: Demonstrate instant local-rail payout clarity, transparent statutory employment costs, and ironclad local compliance through interactive calculators that drive high-intent demo bookings.
- Tone: Warm, trustworthy, executive, and numerically transparent — confident modern fintech without cold corporate jargon or crypto clichés.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all bundled assets load via relative paths with zero source maps.
  - Import self-hosted weights from @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Fraunces', Georgia, serif), sans ('Plus Jakarta Sans', system-ui, sans-serif), and mono ('JetBrains Mono', monospace).
  - Centralize all brand variables, multi-currency batch payout recipients, mid-market FX conversion rates, 8-country statutory tax formulas, compliance rulesets, pricing tiers, testimonials, and FAQs in src/content.ts.
  - Ensure all numeric currency and percentage readouts use tabular-nums (JetBrains Mono) so live calculations never jitter horizontally during slider movement.

## Variables
- [BRAND] — Brand name (default: "BorderlessPay"). Fictional global payroll and EOR SaaS brand
- [TAGLINE] — Hero subtitle (default: "Hire full-time teams and pay global contractors in 140+ countries — one click, local rails, zero entity setup."). Executive value proposition below the main heading
- [COUNTRY_COUNT] — Supported countries figure (default: "140+"). Headline country coverage count
- [PRIMARY_CTA] — Primary CTA button (default: "Book Live Payroll Demo"). Primary B2B conversion button
- [SECONDARY_CTA] — Secondary CTA button (default: "Estimate Hiring Cost"). Secondary anchor action scrolling to the statutory cost calculator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/global-payroll-contractor-eor-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/global-payroll-contractor-eor-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/global-payroll-contractor-eor-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
