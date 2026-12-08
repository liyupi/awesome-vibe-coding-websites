# Sales Growth Leader Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A crisp editorial dual-mode Sales & Growth Leader resume featuring instant toggling between Executive Portfolio Mode (GTM domain filters, inline SVG ARR Scaling & 8-Quarter Quota Attainment charts, expandable flagship deal playbooks) and ATS-Safe Print Mode (strict @media print PDF layout), plus Copy Email and Copy Markdown CV actions.

- Audience: Founders, CEOs, executive recruiters, and GTM leaders evaluating or showcasing proven revenue scaling leadership.
- Goal: Present quantified commercial leadership and repeatable enterprise GTM playbooks with editorial gravitas while preserving 100% ATS print clarity.
- Tone: Executive, commercial, crisp, and evidence-backed—concrete ARR figures, retention percentages, and zero empty sales buzzwords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [CANDIDATE_NAME] — Executive full name (default: "Rachel Holloway"). Invented VP Sales or Growth Leader name
- [HEADLINE] — Executive headline (default: "VP of Global Sales · Enterprise B2B & PLG Expansion"). Concise GTM leadership positioning
- [LOCATION] — Location & availability (default: "New York, NY · Global Travel"). Home metro and territory scope
- [EMAIL] — Direct email (default: "rachel@holloway-gtm.com"). Fictional contact email
- [ARR_HEADLINE] — Signature ARR milestone (default: "$18M → $64M ARR"). Flagship revenue scaling stat in header
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/sales-growth-leader-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- editorial-stone `#F6F5F1` — Subtle warm sheet surround
- sheet-white `#FFFFFF` — Crisp executive resume document sheet
- ink-charcoal `#121417` — Primary headings, numbers & ATS print ink
- slate-body `#4B5563` — Role accomplishments and deal summaries
- revenue-emerald `#0F6B4E` — Quota beat bars, NDR highlights & active filter pills
- navy-accent `#1E3A5F` — Executive dividers, ARR scaling bar & secondary tags

### Typography
- Executive name & major editorial section headings: Fraunces (OFL), weights 500/600
- Accomplishment bullets, deal stories & mode controls: Inter (OFL), weights 400/500/600
- ARR figures, quota % (138%), ACV & tenure stamps: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Refined max-w-4xl centered sheet on desktop with crisp 1px rules (#E5E2DA), clean @media print rules hiding all interactive bars.
- Radius: 4px-6px refined editorial buttons and metric cards.
- Motion: Smooth GTM filter highlighting and expandable enterprise deal case drawers in Executive Portfolio Mode
- Motion: Zero animation clutter in ATS-Safe Print Mode
- Imagery: Pure typographic & inline SVG commercial exhibits: 8-Quarter Quota Attainment vs 100% Target bar chart, ARR Scaling Trajectory mini-chart, and clean geometric monogram mark. Zero external portraits.

## Pages & Sections
### Rachel Holloway — VP Sales & Growth Leader Resume (`index.html`)
1. **Sticky Dual-Mode Action Bar (Hidden on Print)** — Segmented switcher toggling between 'Executive Portfolio Mode' and 'ATS-Safe Print Mode', quick actions (`Copy Email`, `Copy Markdown CV`, `Print / Export PDF`), and GTM Track Filter pills (`All`, `Enterprise Outbound`, `PLG Expansion`, `Channel & Alliances`, `RevOps`) active in Portfolio Mode.
   Layout: Compact 56px top toolbar omitted cleanly in @media print.
2. **Executive Masthead & 4-Metric Commercial Scoreboard** — [CANDIDATE_NAME], [HEADLINE], [LOCATION], clickable [EMAIL], executive summary, and a high-contrast 4-column scoreboard ([ARR_HEADLINE], '138% 8-Quarter Quota Avg', '124% Net Dollar Retention', '42-Person Global GTM Org') plus an interactive inline SVG 8-Quarter Quota Attainment vs 100% Target chart in Portfolio Mode.
   Layout: Balanced editorial masthead over 4 crisp KPI cells and horizontal SVG attainment chart.
3. **Leadership Experience Timeline & Expandable Flagship Deal Playbooks** — Three executive roles at invented B2B software firms (VP Global Sales at Veridian Cloud, Director of Enterprise Sales at Northbeam Data, Enterprise Account Executive at Meridian Ops) using relative tenures ('Present · 3 yrs', 'Prior · 3.5 yrs', 'Prior · 2.5 yrs' — zero calendar years). Each role carries filterable GTM domain tags, concrete quantified bullets (ACV lift, sales-cycle compression, multi-year enterprise deals), and an expandable 'Inspect Flagship Deal Playbook' drawer in Portfolio Mode detailing deal size, champion strategy, and expansion motion.
   Layout: Two-column executive layout in Portfolio Mode collapsing to strict single-column ATS hierarchy in Print Mode.
4. **GTM Methodologies, Advisory Roles & Education** — Structured Core Competencies (MEDDPICC Enterprise Qualification, Multi-Year Value Contracting, PLG-to-Enterprise Motion, Board Pipeline Forecasting), Startup GTM Advisory roles, and Education (B.A. Economics at Pacific Coast University — invented university, zero calendar years).
   Layout: Clean 2-column grid in Portfolio Mode and linear ATS blocks in Print Mode.

## Assets
- font: Self-host @fontsource/fraunces, @fontsource/inter, and @fontsource/jetbrains-mono via npm imports in src/main.tsx
- icon: Use lucide-react icons for Printer, Copy, Check, TrendingUp, Briefcase, ChevronDown, Mail, MapPin, and Award

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- Do not reference real B2B SaaS employers, schools, or real people (no Salesforce, HubSpot, Snowflake, Stripe, Datadog, Gong, Harvard, Wharton).
- Do not display specific calendar years in experience ranges, graduation dates, or footers (use 'Present · 3 yrs', 'Prior · 3.5 yrs', 'Q1..Q8').
- Do not let ATS-Safe Print Mode keep interactive filter bars or multi-column clipping when printing—include a clean @media print stylesheet.
- Do not load external fonts or CDN scripts.

---
— Prompt by VibeFather · https://vibefather.ai/t/sales-growth-leader-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
