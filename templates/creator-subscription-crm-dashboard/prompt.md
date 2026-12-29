# Creator Subscription CRM Dashboard

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Luminous Fintech multi-view SaaS revenue analytics and subscriber CRM workspace for [BRAND], pre-loaded for independent publication [CREATOR_STUDIO]. Features live MRR/NRR/LTV/churn charts, an 8-cohort retention heatmap, a searchable filterable subscriber ledger with slide-over member profiles and CSV export, an automated email trigger rules studio persisted to localStorage, and a crisp Light/Dark theme switcher.

- Audience: Independent newsletter writers, paid community founders, digital course creators, and solo SaaS operators tracking recurring subscriber health.
- Goal: Deliver a tactile, executive-grade financial workspace that feels immediately live and actionable on frame 1 across both 1440px desktop and 390px mobile screens.
- Tone: Luminous, authoritative, clear, calm, fintech-grade precision with crisp tabular legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, outDir: 'dist' } for static hosting.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Enable Tailwind darkMode: 'class' and persist the user's Light/Dark theme preference, automation rule toggles, custom created rules, and subscriber tier/credit edits in localStorage.
  - Centralize brand tokens, creator studio identity, timeframe datasets (30D, 90D, 12M), 8-cohort retention matrices, 18 fictional subscriber records, and default automation workflows inside src/content.ts.
  - Route between the 4 workspace views cleanly via URL hash (#/overview, #/cohorts, #/subscribers, #/automations) defaulting to #/overview when no hash is present, with zero bare href='./' links.
  - Never draw a fake device bezel around the workspace; render a true responsive left rail on desktop (>= 1024px) and a clean native-feeling bottom 4-tab bar + top bar on mobile (< 768px) with >= 44px touch targets and zero horizontal overflow.
  - Use strictly date-free relative labels ('P1'..'P12', 'Cohort C1'..'Cohort C8', 'M0'..'M7', '14m tenure', '2h ago') so zero calendar years or calendar dates ever appear on screen.

## Variables
- [BRAND] — CRM platform brand name (default: "Crestledger"). Fictional creator revenue CRM platform name.
- [CREATOR_STUDIO] — Active creator workspace name (default: "Kora & Field Dispatch"). Fictional independent publication or studio displayed inside the workspace.
- [MONTHLY_GOAL] — Monthly recurring revenue target (default: "$55,000"). Target shown on the sidebar MRR goal progress meter.
- [PRIMARY_CTA] — Top bar primary action label (default: "New Trigger Rule"). Opens the modal to create a new automated retention email trigger.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/creator-subscription-crm-dashboard in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/creator-subscription-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/creator-subscription-crm-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
