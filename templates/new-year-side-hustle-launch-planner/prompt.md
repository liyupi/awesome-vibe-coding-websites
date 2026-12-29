# New Year Side Hustle Launch Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a precision dark-mode 90-day New Year side-hustle and micro-SaaS launchpad web application for shipping [PRODUCT_NAME] ([PRODUCT_PITCH]) for [TARGET_AUDIENCE]. Styled with obsidian telemetry surfaces, hairline grid borders, electric volt-lime action/revenue accents, and signal-cyan phase flow indicators, the app opens directly into a rich, pre-populated interactive workspace featuring: (1) a live Hero Sprint Telemetry Deck with a custom SVG radial launch readiness gauge and 4 dynamic KPI readouts; (2) an interactive 12-week horizontal Gantt shipping timeline (Week 1–12 across Validation, MVP, Waitlist, Public Launch, and First 10 Paying Customers) with clickable status cycling, inline editing, phase filtering, and milestone creation; (3) a real-time Reverse MRR Funnel Calculator with sliders, scenario presets, a 4-stage SVG funnel diagram, and an ARPU sensitivity matrix; (4) a filterable multi-channel Customer Acquisition Playbook checklist; (5) a Week 1–12 Weekly Revenue & Traction Log with an interactive SVG cumulative MRR vs. target curve; and (6) automatic localStorage persistence, 1-click Markdown launch plan export (copy + .md download), JSON backup/restore, and clean @media print support. All copy and seed data live in a single src/content.ts file with zero hardcoded calendar years or fixed dates.

- Audience: Indie hackers, solo developers, product designers, and side-project founders executing a disciplined 90-day sprint from raw idea to first recurring revenue.
- Goal: Give solo makers an immediately usable launch operating system where adjusting revenue targets, toggling Gantt milestones, checking off distribution tasks, and logging weekly traction all synchronize live and export cleanly to Markdown or print.
- Tone: Architectural, crisp, pragmatic, telemetry-driven, and founder-focused — zero motivational cliches, zero fluff, every metric actionable.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so static assets resolve cleanly on subpath hosting with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and configure fontFamily.display, fontFamily.sans, and fontFamily.mono in tailwind.config.js.
  - Store every configurable variable ([BRAND], [PRODUCT_NAME], [PRODUCT_PITCH], [FOUNDER_HANDLE], [TARGET_AUDIENCE], [CREDIT]), the 5 launch phase definitions, 16 initial 12-week Gantt milestones, 3 reverse MRR presets, 16 customer acquisition playbook items, and initial Week 1–6 revenue log entries in a single cleanly typed src/content.ts file.
  - Persist all user state (active sprint week 1–12, Gantt milestones, reverse funnel calculator inputs, acquisition checklist state, and weekly revenue ledger) in localStorage under a slugged key derived from [BRAND] (e.g. firstdollar-os-state-v1), with one-click JSON export, JSON import, and Reset Demo Data actions.
  - Implement deterministic client-side Markdown export (copy to clipboard + Blob download as 90-day-launch-plan.md) compiling live brand metadata, funnel math, phase-grouped Gantt checklist, acquisition progress, and the weekly revenue markdown table.
  - Include a dedicated @media print stylesheet in src/index.css that hides top navigation buttons, floating modals, and form controls, switches backgrounds to crisp white ink-friendly surfaces with high-contrast dark text and borders, and formats the Sprint Summary, 12-Week Roadmap, Funnel Targets, and Revenue Log cleanly across printable pages.
  - Apply font-variant-numeric: tabular-nums on every KPI readout, week label, slider number, funnel metric, and ledger cell so numbers never jitter during live interaction.
  - Ensure flawless desktop (1440x900) and mobile (390x844) layout with zero horizontal page overflow: on mobile, wrap the 12-week Gantt grid in a contained horizontal scroller with a compact card-list toggle, stack calculator controls above the SVG funnel, and collapse header navigation into clean scrollable jump pills.

## Variables
- [BRAND] — Workspace OS name (default: "FirstDollar OS"). Fictional launch workspace brand name displayed in the top bar, wordmark, document title, and Markdown export header.
- [PRODUCT_NAME] — Side-hustle product name (default: "InvoicePulse"). Fictional micro-SaaS or digital product being launched during the 90-day sprint.
- [PRODUCT_PITCH] — One-line product pitch (default: "Automated late-invoice recovery and cashflow alerts for solo agencies"). Concise one-sentence positioning line shown in the Sprint Telemetry Deck and exported launch plan.
- [FOUNDER_HANDLE] — Maker handle (default: "@maya_ships"). Fictional solo maker handle shown in the workspace badge and exported launch dossier.
- [TARGET_AUDIENCE] — Target customer segment (default: "Freelance studios and boutique design agencies"). Specific niche customer group referenced in validation milestones, funnel notes, and acquisition tasks.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-side-hustle-launch-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-side-hustle-launch-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-side-hustle-launch-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
