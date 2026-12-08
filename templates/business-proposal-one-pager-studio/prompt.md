# Business Proposal One Pager Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Commercial-utility split-screen client proposal and executive one-pager generator for [BRAND], a fictional studio proposal workstation. Opens immediately above the fold at 1440x900 into a sharp two-pane drafting workspace: (1) Sticky 56px Top Action Bar featuring geometric document SVG mark + [BRAND] wordmark, 4 one-click Visual Theme pills (Swiss Grid / Editorial Monograph / Obsidian Executive / Technical Blueprint), Paper Size toggle (A4 / US Letter), 'Export High-DPI PNG' button (genuinely renders the live proposal sheet onto a clean 2x offscreen HTML5 Canvas using bundled fonts and downloads a crisp .png with zero canvas taint), 'Print / Save PDF' button (triggers dedicated single-page @media print CSS hiding all editor chrome), and 'Saved Drafts (N)' drawer button persisted in localStorage; (2) Left Live Editor Rail (420px desktop, tabbed Edit/Preview toggle on 390px mobile) cleanly organized into 4 collapsible/tabbed sections — Project & Client Header (Studio Name [STUDIO_NAME], Client Name [CLIENT_NAME], Proposal Title [PROPOSAL_TITLE], Validity Window, Accent Swatch picker), Scope & Deliverables (add/edit/reorder/remove concrete deliverable items with hours/owner tags), Phased Timeline (4 editable Week 1–Week 4 milestones), and 3-Tier Investment & Terms (edit Essential / Recommended / Embedded tiers, prices $, toggle Recommended highlight, adjust Deposit % 25%–50%, with live calculated deposit due and net-14 terms); (3) Right Live Paper Sheet Canvas rendering an accurate proportioned A4 / US Letter proposal sheet with subtle paper elevation shadow, updating instantaneously on every keystroke and theme switch — featuring studio header & proposal ref number, executive objective summary, structured deliverables ledger, visual horizontal 4-week milestone bar, 3-column investment matrix highlighting the recommended tier, live deposit breakdown, and clean dual signature approval block; (4) Slide-Over Saved Drafts Drawer pre-seeded with 2 realistic agency proposals in localStorage supporting Save New Draft, Duplicate, Load, and Delete.

- Audience: Design agencies, freelance developers, strategy consultants, and B2B founders closing high-ticket retainers and project sprints.
- Goal: Give consultants and agencies a blazing-fast, design-studio quality one-pager proposal tool that exports genuinely crisp PNG and single-page PDF client deliverables completely offline.
- Tone: Crisp, executive, utilitarian, high-trust — Swiss editorial print craft meets zero-friction SaaS speed.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/fraunces (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Build src/lib/exportPng.ts using pure offscreen HTML5 Canvas 2D drawing (at 1654x2339 for A4 / 1700x2200 for Letter) reading the exact live proposal state and active theme colors so Export High-DPI PNG works 100% reliably offline with zero DOM-taint errors.
  - Include a dedicated @media print stylesheet (@page { size: A4 portrait; margin: 0; }) hiding the editor/header chrome and printing only the crisp single-page proposal sheet cleanly; centralize starter proposals in src/content.ts and persist drafts in localStorage.

## Variables
- [BRAND] — Studio tool name (default: "FolioBrief"). Fictional proposal one-pager generator app name
- [STUDIO_NAME] — Default sender studio (default: "Northstar Product Studio"). Fictional agency sending the starter proposal
- [CLIENT_NAME] — Default client name (default: "Vellum Commerce"). Fictional client company on starter proposal
- [PROPOSAL_TITLE] — Default proposal title (default: "Checkout Redesign & Design System Sprint"). Realistic 5-7 word client project title
- [STUDIO_EMAIL] — Default studio email (default: "proposals@northstarstudio.example"). Fictional agency contact email on the proposal sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/business-proposal-one-pager-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/business-proposal-one-pager-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/business-proposal-one-pager-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
