# Restaurant POS Interface

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A fast, tactile touch-first Restaurant Point-of-Sale (POS), Dining Floor Map, Split-Check Settlement, and live Kitchen Display System (KDS) terminal with course firing, dietary modifiers, and localStorage state persistence.

- Audience: Hospitality software teams, restaurant operators, and SaaS builders designing realistic front-of-house POS and back-of-house kitchen workflows.
- Goal: Deliver unmistakable speed and clarity under busy dinner-service ergonomics—large touch targets, instant table switching, real kitchen ticket firing, and airtight check math.
- Tone: Crisp, calm, high-contrast operational utility—zero decorative marketing chrome, 100% real floor-service ergonomics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Restaurant name (default: "Bistro Ember"). Invented independent restaurant or bar name
- [SERVICE_SHIFT] — Active service shift (default: "Dinner Service · Main Floor"). Shift badge in top terminal bar
- [SERVER_NAME] — Logged-in server (default: "Maya R."). Active staff member badge
- [TAX_RATE_LABEL] — Local sales tax rate (default: "8.875%"). Tax percentage applied to check subtotals
- [CURRENCY_SYMBOL] — Currency symbol (default: "$"). Currency prefix on menu tiles and checks
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/restaurant-pos-interface in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/restaurant-pos-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/restaurant-pos-interface · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
