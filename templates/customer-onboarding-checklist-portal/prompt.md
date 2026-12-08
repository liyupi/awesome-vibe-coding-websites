# Customer Onboarding Checklist Portal

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp co-branded B2B SaaS Customer Onboarding & Mutual Action Plan portal featuring a live SVG Go-Live Readiness ring, 4 phased interactive implementation checklists with owner/status filters, a Client Portal vs CSM Admin mode switcher, expandable step playbooks, Shared Resource Vault preview modals, and live Activity Feed persisted in localStorage.

- Audience: B2B SaaS customer success managers, solutions engineers, and enterprise client stakeholders collaborating through a structured 30-day implementation.
- Goal: Replace messy onboarding spreadsheets with a high-trust, executive-ready mutual action plan where every completed step updates go-live readiness live.
- Tone: Composed, executive, reassuring, and structured—clean white surfaces, calm emerald completion states, and crystal-clear accountability.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [VENDOR_BRAND] — SaaS vendor name (default: "RelayPath"). Invented SaaS company hosting the onboarding portal
- [CLIENT_NAME] — Onboarding customer name (default: "Helios Logistics"). Invented enterprise client organization
- [CSM_NAME] — Implementation lead (default: "Maya Lin, Solutions Architect"). Assigned vendor onboarding lead
- [TARGET_LAUNCH_NOTE] — Go-live target label (default: "12 Days to Go-Live"). Relative launch countdown (no calendar year)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/customer-onboarding-checklist-portal in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- portal-canvas `#F7F8FA` — Calm light neutral backdrop
- card-pure `#FFFFFF` — Elevated phase cards, task rows & resource modals
- ink-slate `#0F172A` — Primary headings, task titles & completion % numerals
- muted-slate `#64748B` — Secondary descriptions, owner badges & due labels
- trust-cobalt `#2563EB` — Primary active phase accents & interactive CTA buttons
- done-emerald `#059669` — Completed milestones & SVG Go-Live progress ring
- risk-amber `#D97706` — Blocked / Needs Attention escalation pill

### Typography
- Headings, checklist tasks, instructions & modals: Inter (OFL), weights 400/500/600/700
- Completion %, phase indices (01/04), relative deadlines & CSV specs: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Balanced max-w-6xl two-column executive portal (8-col Phased Mutual Action Plan left + 4-col Readiness Ring, Lead Contact, Resource Vault & Activity Rail right), stacking cleanly on 390x844 mobile.
- Radius: 8px on buttons/pills, 12px on phase containers and preview modals.
- Motion: Smooth SVG circular progress ring animation whenever any onboarding milestone is checked off
- Motion: Crisp accordion expansion for task instructions and CSM internal note badges
- Imagery: Pure code-drawn executive UI: animated SVG Go-Live Readiness donut gauge, co-branded geometric logomarks ([VENDOR_BRAND] x [CLIENT_NAME]), monogram contact avatars, and crisp resource preview sheets. Zero external images.

## Pages & Sections
### RelayPath × Helios Logistics — Customer Onboarding Portal (`index.html`)
1. **Co-Branded Portal Top Bar & Client/CSM Mode Switch** — [VENDOR_BRAND] × [CLIENT_NAME] co-branded lockup, segmented toggle switching live between 'Client Portal' and 'CSM Admin Mode', filter pills (`All Tasks`, `Client Action`, `Vendor Action`, `Blocked`), and 'Reset Demo Plan' button.
   Layout: 64px crisp white sticky header with hairline border.
2. **Executive Go-Live Readiness Hero Banner** — Concise welcome summary paired with a live animated SVG Readiness Progress Ring (e.g. `62% Complete · 8 of 13 Milestones`), [TARGET_LAUNCH_NOTE] pill, Phase Progress bar across 4 phases, and 'Next Recommended Action' jump button scrolling straight to the next unchecked task.
   Layout: Clean structured summary card across top of workspace.
3. **Four-Phase Interactive Mutual Action Plan Checklist** — Four collapsible phase cards: Phase 01 Workspace & SSO Setup, Phase 02 Historical Data Import, Phase 03 Team Enablement Workshop, Phase 04 Production Cutover. Each task supports clicking the checkbox to toggle Done (updating progress ring and appending an entry to Activity Feed), Owner pill (`[CLIENT_NAME]` vs `[VENDOR_BRAND]`), relative due badge (`Week 1`, `Due in 3d` — zero calendar years), expandable step-by-step instructions & verification checklist, and in CSM Admin Mode: '+ Add Task to Phase' form, 'Flag Blocked' toggle, and internal CSM note badge—all persisted in localStorage.
   Layout: Main 8-column structured vertical checklist with crisp hover states.
4. **Right Utility Rail: Implementation Lead, Resource Vault & Live Activity** — Three focused cards: (1) Dedicated Implementation Team card featuring [CSM_NAME], Next Weekly Sync pill ('Thu · 10:00 PT'), and one-click 'Copy Email' / 'Request Sync Note' dialog; (2) Shared Resource Vault with 3 clickable document preview modals (Security & SOC2 Architecture Summary, CSV Import Column Schema with Copy CSV Header button, Webhook & API Quickstart); (3) Live Chronological Activity Feed recording seeded milestones and every live check-off or task addition.
   Layout: 4-column right rail stacking cleanly below checklist on 390px mobile.

## Assets
- font: Self-host @fontsource/inter and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for CheckCircle2, Circle, AlertTriangle, FileText, ShieldCheck, Calendar, Plus, ChevronDown, Copy, Check, and Users

## Don'ts
- Do not reference real customer-success or onboarding platforms (no Dock, Arrows, GuideCX, Rocketlane, Notion, Linear, Gainsight).
- Do not display specific calendar years on due dates, sync times, or footers (use 'Week 1', 'Due in 4 days', 'Completed · 2h ago').
- Do not load external fonts or CDN assets.
- Do not leave Client/CSM toggle cosmetic—CSM Admin Mode must unlock real task addition and Blocked flag toggling persisted in localStorage.
- Do not overflow horizontally on 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/customer-onboarding-checklist-portal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
