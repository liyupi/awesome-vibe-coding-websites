# Clear Aligner Dental Clinic Site

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion boutique cosmetic dentistry and clear aligner clinic flagship website for [BRAND] in [CITY]. Pairs frosted-daylight clinical luxury with deeply practical interactive tools: a live Week 1 to Week 24 tooth-alignment progression simulator in crisp procedural SVG/Canvas, transparent 3-tier aligner pricing cards, a live 0% APR monthly financing calculator, board-certified clinician profiles, a neighborhood studio locator with interactive SVG transit map, a clinical FAQ accordion, and an instant 3D-scan consultation booking modal persisted in localStorage. Strictly zero calendar dates or years anywhere.

- Audience: Design-conscious adults and young professionals researching doctor-supervised clear aligners who want to preview expected weekly movement, understand exact monthly financing without hidden lab fees, and book a complimentary 3D scan in seconds.
- Goal: Build calm clinical confidence through transparent pricing, interactive alignment visualization, and frictionless 3D-scan consultation booking.
- Tone: Serene, clinically authoritative, reassuring, and architecturally refined—like a sunlit private orthodontic atelier that explains every step clearly without pushy sales jargon.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all static assets load via relative paths with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Centralize all brand details, treatment case profiles, pricing tiers, financing rules, clinician bios, studio locations, FAQs, and relative scan slots inside src/content.ts so variable edits update every section seamlessly.
  - Persist booked 3D-scan consultation details and saved financing estimate parameters in localStorage under a namespace derived from [BRAND], allowing immediate view/reschedule on reload.
  - Keep every frosted surface strictly WCAG AA compliant with crisp 1px #D7E0E6 borders, >=44px interactive touch targets, and full prefers-reduced-motion support that pauses auto-play simulation and hero optical shimmer cleanly.

## Variables
- [BRAND] — Clinic brand name (default: "Aurelia Smile Studio"). Fictional boutique cosmetic dentistry or clear aligner clinic name (zero real trademarks).
- [CITY] — Clinic city (default: "Boston"). City displayed across studio locator and hero trust line.
- [FLAGSHIP_TIER] — Featured treatment tier (default: "Signature Complete"). Primary full-arch clear aligner treatment package highlighted in pricing and calculator.
- [MONTHLY_START] — Starting monthly financing rate (default: "$89/mo"). Headline 0% APR monthly financing callout shown in hero and pricing intro.
- [SCAN_DURATION] — Complimentary scan offer (default: "15-Minute 3D Scan"). Short label describing the complimentary in-clinic digital consultation.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/clear-aligner-dental-clinic-site in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/clear-aligner-dental-clinic-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/clear-aligner-dental-clinic-site · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
