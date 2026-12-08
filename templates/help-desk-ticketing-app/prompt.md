# Help Desk Ticketing App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-velocity B2B customer support inbox and SLA ticketing web app for [BRAND] ([TEAM_NAME]). Opens immediately above the fold at 1440x900 into a live, pre-populated 3-pane support workstation (never empty on load): (1) Left Queue & Navigation Rail (220px desktop, drawer on 390px mobile): headset-check mark + [BRAND], live Queue filters with auto-updating unread/open badges ('Unassigned', 'Urgent SLA', 'Assigned to Me', 'All Open', 'Resolved'), 'CSAT & SLA Analytics' tab, and agent status badge ([AGENT_NAME] · Online); (2) Ticket List Column (320px): search input, Priority/Tag filter, and 9 realistic fictional customer tickets (e.g. 'SSO SAML certificate rotation failing', 'Webhook retry spikes on batch import', 'Seat proration invoice inquiry' — invented companies, relative times '12m left SLA', '1h ago', zero calendar years) with Urgent red SLA countdown pills; (3) Live Ticket Thread & Composer Pane: header with Ticket ID (`TKT-4082`), live Status dropdown (Open / Pending / Resolved), Priority dropdown (Urgent / High / Normal), Assignee switcher, and editable tags; chronological conversation messages distinguishing crisp white Customer/Public bubbles from warm amber Internal Agent Notes; bottom Composer featuring a clean 'Public Reply' vs 'Internal Note' tab toggle, clickable 'Macros' dropdown (inserting pre-written troubleshooting responses with one click), 'KB Snippet' picker (inserting short help-article references), and working 'Send Reply / Resolve' button updating the thread and queue counts immediately in localStorage; (4) Right-Hand Customer Context Sidebar (290px): fictional customer profile, organization plan tier ('Enterprise · 140 Seats'), MRR, recent product health indicators, and clickable Past Tickets list; (5) Support Analytics View: dedicated KPI strip (Median First Response `6m 14s`, SLA Compliance `97.4%`, CSAT `4.88 / 5.0`) + crisp SVG Daily Ticket Volume & Response-Time bar charts persisted with live resolved-ticket counts in localStorage.

- Audience: B2B SaaS support teams, customer success leads, technical account managers, and internal IT service desks.
- Goal: Deliver a fast, distraction-free multi-pane help desk inbox where SLA queues, Public vs Internal replies, canned macros, customer context, and CSAT analytics work seamlessly offline.
- Tone: Crisp, calm under pressure, efficient, high-signal — modern engineering-grade support operations.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize 9 rich fictional B2B support tickets, 6 canned response macros, 5 knowledge-base snippets, customer account profiles, and analytics data in src/content.ts; persist all replies, internal notes, status/assignee updates, and resolved tickets in localStorage.

## Variables
- [BRAND] — Help desk product name (default: "RelayDesk"). Fictional customer support platform name
- [TEAM_NAME] — Support team label (default: "Enterprise Support Ops"). Workspace queue team title
- [AGENT_NAME] — Signed-in support agent (default: "Samira Haddad"). Fictional support lead name
- [SLA_TARGET_MIN] — Urgent first-response SLA (default: "15m SLA"). Urgent ticket SLA badge label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/help-desk-ticketing-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/help-desk-ticketing-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/help-desk-ticketing-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
