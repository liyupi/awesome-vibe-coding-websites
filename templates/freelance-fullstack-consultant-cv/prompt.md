# Freelance Fullstack Consultant CV

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A sharp dual-mode full-stack engineering consultant CV and client-booking brief for [BRAND] ([ROLE_TITLE]), centralized cleanly in src/content.ts for 2-minute editing. Precision technical-editorial palette: clean drafting paper (#F8F9FA), pure white surfaces (#FFFFFF), slate carbon ink (#10141B), engineering cobalt (#1D4ED8), verified availability emerald (#059669), and subtle hairline borders (#DCE1E8). Sections: (1) Sticky Utility & Booking Bar (hidden in @media print): monogram badge + [BRAND], live Availability Status Dot ('Open for 2-Week Sprint · Booking Window 2'), Light/Dark theme switch, 'Copy Email' button, and prominent 'Print / Save PDF CV' CTA (`window.print()`); (2) Executive Consultant Hero & Verified Stack Strip: Left sets [BRAND], [ROLE_TITLE], concise 2-sentence engineering specialty, and 3 headline delivery KPIs ('14 Shipped Production Systems', '99.98% Uptime SLA', '<120ms Median P95'); Right displays Interactive Sprint Availability Calendar Strip (next 4 bi-weekly sprint slots showing Booked / Open status — zero calendar years) + 'Book Discovery Call' modal trigger; (3) Transparent Engagement Models & Interactive Scope Estimator: toggle between Day Rate ([DAY_RATE]) vs Fixed-Scope Sprint Packages (Architecture Audit 1 wk / MVP Build 3 wks / Performance Rescue 2 wks) plus interactive sliders for Weeks & Stack Complexity computing estimated investment & deliverables live; (4) Measurable Client Outcomes & Systems Index: filterable by stack domain (All / Backend & APIs / Frontend & Perf / Cloud Infra) across 4 invented client engagements (e.g. HarborPay, MetricFlow, Kestrel Logistics, PulseDoc) showing challenge, architecture shipped, and tabular before/after SVG metric bars; (5) Experience Chronology, Core Technical Stack & Education Ledger: crisp tabular history using tenure durations (zero calendar years); (6) Strict ATS-Friendly @media print CSS hiding interactive estimator sliders, filters, and top utility bar so Print / Save PDF outputs a razor-sharp 1-2 page black-ink-on-white A4/US Letter contractor capability sheet & CV ([CONTACT_EMAIL]).

- Audience: Independent full-stack developers, fractional tech leads, DevOps consultants, and freelance software architects pitching engineering retainers and fixed sprints.
- Goal: Deliver a high-trust engineering consultant site that converts CTO/founder visitors via clear sprint pricing & outcomes while printing to a clean 1-2 page ATS PDF CV.
- Tone: Direct, senior, metrics-driven, zero-hype — reliable principal engineering authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize consultant profile, sprint windows, packages, client outcomes, stack matrix, and experience history in src/content.ts.
  - Author strict @media print CSS in src/index.css formatting pure black ink on pure white A4/Letter sheets with break-inside: avoid and interactive chrome hidden.

## Variables
- [BRAND] — Consultant full name (default: "Daniel Cho"). Fictional independent consultant name
- [ROLE_TITLE] — Engineering specialty title (default: "Principal Full-Stack & Cloud Consultant"). Senior consulting positioning line
- [DAY_RATE] — Standard consulting day rate (default: "$1,250 / day"). Transparent consultant day rate
- [CONTACT_EMAIL] — Direct booking email (default: "daniel@cho-systems.example"). Fictional contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/freelance-fullstack-consultant-cv in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/freelance-fullstack-consultant-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/freelance-fullstack-consultant-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
