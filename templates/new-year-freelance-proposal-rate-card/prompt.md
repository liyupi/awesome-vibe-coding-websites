# New Year Freelance Proposal Rate Card

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Q1 independent consultant and boutique studio New Year rate card and live project scope proposal builder for [BRAND], led by [PRINCIPAL_NAME] ([STUDIO_CITY]). Set in a warm-paper Swiss editorial aesthetic, prospective clients toggle service modules (Brand Identity System, Component Design System, Marketing Flagship Website, Interactive Web App MVP), sprint velocity (Standard vs Accelerated), Q1 booking slots, and retainer add-ons to compute real-time itemized investment, milestone payment schedules, and a live SVG sprint timeline, browse a curated proof-of-work drawer, and export JSON or formal @media print PDF proposals—all powered by a single src/content.ts file.

- Audience: Founders, VP of Product, marketing directors, and procurement leads scoping Q1 brand, design system, marketing site, or web product engagements with an independent studio.
- Goal: Qualify inbound client budgets transparently, turn scope discovery into a self-serve interactive proposal, and produce an immediately printable or shareable formal project estimate.
- Tone: Direct, studio-crafted, calm, financially transparent, and deeply respectful of client time.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so the static bundle runs cleanly from any subpath without source maps.
  - Import @fontsource/newsreader (400/500/600), @fontsource/dm-sans (400/500/600/700), and @fontsource/jetbrains-mono (400/500/600) in src/main.tsx for 100% self-hosted typography.
  - Centralize 100% of studio metadata, Q1 booking slots, service modules, pricing, velocity multipliers, retainers, presets, curated case studies, and FAQ entries inside a single strictly typed src/content.ts file for 5-minute swapping.
  - Persist selected modules, sprint velocity, selected retainers, chosen Q1 slot, and personalized client brief fields in localStorage under a namespace derived from BRAND.
  - Include a comprehensive @media print stylesheet in src/index.css that hides unselected modules and interactive controls (.no-print) and prints a crisp US Letter / A4 formal studio proposal complete with client cover header, itemized ledger, milestone schedule, SVG timeline, and signature acceptance block.

## Variables
- [BRAND] — Studio or consultant name (default: "Studio Verve"). Fictional boutique design studio or independent practice name.
- [PRINCIPAL_NAME] — Principal / lead consultant name (default: "Clara Valois"). Invented founder or principal name shown in the studio bio and proposal signature block.
- [STUDIO_CITY] — Studio cities / timezones (default: "Basel & Brooklyn"). Operating cities shown in the masthead and footer.
- [SPECIALTY_LINE] — Core disciplines tagline (default: "Brand Systems, Flagship Web & Interactive Product Sprints"). Short discipline summary shown in the hero cover.
- [AVAILABILITY_STATUS] — Q1 booking availability badge (default: "2 of 3 Q1 Sprint Slots Open"). Evergreen quarterly availability text without calendar years.
- [CONTACT_EMAIL] — Proposals contact email (default: "proposals@studioverve.example"). Fictional studio proposals email address.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-freelance-proposal-rate-card in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-freelance-proposal-rate-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-freelance-proposal-rate-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
