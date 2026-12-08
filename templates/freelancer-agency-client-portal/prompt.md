# Freelancer Agency Client Portal

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A complete client delivery portal web app for [BRAND], a [STUDIO_ROLE] based in [CITY], pre-seeded with two active engagements for [CLIENT_A] and [CLIENT_B]. Includes an engagement switcher, milestone progress overview, visual deliverable review screen with clickable numbered feedback pins and Approve/Request Revisions states, shared files library, invoices table with a printable invoice modal, threaded project messages and dark/light toggle persisted in localStorage.

- Audience: Freelancers, boutique agencies and their paying clients tracking project milestones, design reviews, files and invoices.
- Goal: Give clients one calm, high-trust workspace to review deliverables, leave pinned feedback, download files and inspect invoices.
- Tone: Clear, dependable, organized, calm and client-ready.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (600, 700), @fontsource/inter (400, 500, 600) and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure Tailwind darkMode: 'class' with localStorage persistence (default light mode for crisp client clarity).
  - Centralize both seeded client engagements ([CLIENT_A] and [CLIENT_B]), milestones, deliverables, pinned review notes, files, invoices and messages in src/content.ts, and persist mutations under a versioned localStorage key with a 'Reset Demo Data' action.
  - Include a clean @media print rule so clicking 'Print / Save PDF' inside any invoice modal outputs only the crisp formatted invoice sheet on white paper.

## Variables
- [BRAND] — Studio or agency name (default: "Vellum & Code"). Invented studio or freelancer brand
- [STUDIO_ROLE] — Studio specialty (default: "product design and frontend engineering studio"). Short descriptor of services
- [CLIENT_A] — Primary client engagement (default: "Harborline Logistics"). First pre-seeded client company
- [CLIENT_B] — Second client engagement (default: "Solstice Botanicals"). Second pre-seeded client company
- [CITY] — Studio city (default: "Denver, Colorado"). Address city printed on invoices
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/freelancer-agency-client-portal in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/freelancer-agency-client-portal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/freelancer-agency-client-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
