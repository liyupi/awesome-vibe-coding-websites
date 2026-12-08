# Freelance Time Invoice Mobile App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A fast, daily-utility responsive mobile-first time tracker and invoice generator PWA for [BRAND] ([FREELANCER_NAME]). CRITICAL: NEVER draw a fake phone frame or bezel around the app — the viewport itself IS the live app (<768px mobile uses a crisp 4-tab bottom bar with >=44px tap targets: Timer, Projects, Invoices, Reports; >=768px desktop uses a 236px left rail + spacious split view). Sharp fintech-ledger palette: alabaster canvas (#F7F7F4), crisp white surfaces (#FFFFFF), obsidian ink (#12151B), ledger emerald (#059669), unbilled amber (#D97706), and active cobalt (#2563EB). Pre-populated with rich realistic data on load (never empty): (1) Timer Tab: Live ticking tabular-numeral stopwatch (`01:24:18`) with Project/Task picker, Start/Pause & 'Log Session' buttons, quick manual time entry drawer/form, and Today's Logged Sessions list showing live billable amount (`hrs x hourly rate`) persisted in localStorage; (2) Projects Tab: 4 invented client engagements (e.g. NordGrid Cloud, Atelier Loom, Harbor Health, Kinetic Labs) showing hourly rate, unbilled hours, unbilled total $, and a prominent one-tap 'Convert Unbilled Hours -> Invoice' CTA on any project with unbilled time; (3) Invoices Tab: List of Sent / Paid / Draft numbered invoices (`INV-0104`, etc., zero calendar years — uses 'Net 15' / 'Issued 4 days ago') + Click-to-Preview Crisp Itemized Invoice Sheet with Mark Paid toggle and 'Print / Save PDF Receipt' (`window.print()` with clean @media print hiding app navigation so only the pure white invoice prints); (4) Reports Tab: Clean SVG Monthly Billable Revenue & Utilization bar chart, Client Revenue Split breakdown, and Effective Hourly Rate KPI summary.

- Audience: Solo freelancers, independent software consultants, fractional designers, and boutique contractors tracking hours and issuing crisp client invoices.
- Goal: Deliver a genuinely usable, responsive zero-bezel time-and-billing PWA that goes from live stopwatch -> one-tap itemized printable invoice in seconds with localStorage persistence.
- Tone: Crisp, trustworthy, swift, zero-friction — calm financial clarity built for independent pros.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Author @media print rules in src/index.css hiding navigation rails/tabs so clicking 'Print / Save PDF' outputs a razor-sharp clean A4/Letter itemized client invoice.
  - Centralize starter client projects, logged sessions, and invoices in src/content.ts; persist all timer sessions, projects, and converted invoices cleanly in localStorage.

## Variables
- [BRAND] — Freelance billing app name (default: "Billclock"). Fictional freelance time & invoicing app name
- [FREELANCER_NAME] — Default solo studio name (default: "Owen Park Studio"). Fictional freelancer or consultancy name
- [DEFAULT_RATE] — Default hourly rate (default: "$145/hr"). Default consultant hourly rate
- [STUDIO_EMAIL] — Billing contact email (default: "billing@owenpark.example"). Fictional billing email on invoices
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/freelance-time-invoice-mobile-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/freelance-time-invoice-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/freelance-time-invoice-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
