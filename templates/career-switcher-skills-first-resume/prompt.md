# Career Switcher Skills First Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode skills-first online resume for [BRAND] showcasing the transition '[PIVOT_HEADLINE]'. Gives hiring managers both an engaging interactive web dossier (featuring an interactive Transferable Competency Bridge Mapper, filterable Capstone Project Proof cards, and Prior Career Translation timeline) and a single-click ATS-Safe Print Mode that prints cleanly to 1–2 crisp A4/US Letter PDF pages.

- Audience: Hiring managers, product/design directors, and technical recruiters evaluating non-traditional candidates and career switchers.
- Goal: Reframe prior domain mastery as a rare unfair advantage within 15 seconds while ensuring seamless ATS parsing and crisp PDF export.
- Tone: Confident, structured, evidence-backed, and refreshingly transparent — never apologetic about changing fields.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx with zero external CDN links
  - Store 100% of candidate identity, bridge competency pairs, capstone case proofs, credentials, and translated prior roles inside a single editable src/content.ts file
  - Implement a dedicated @media print stylesheet in src/index.css that hides top control bars, mode switches, interactive pills, and footer credit chrome, forcing crisp pure-black text on pure white paper with break-inside: avoid on experience blocks

## Variables
- [BRAND] — Candidate full name (default: "Elena Vance"). Fictional candidate name
- [PIVOT_HEADLINE] — Career pivot transition line (default: "Spatial Architect -> Technical Product Manager"). Prior role arrow target role
- [LOCATION] — City and work preference (default: "Seattle, WA · Hybrid or Remote"). Location displayed in header
- [EMAIL] — Contact email address (default: "elena.vance@pivotcraft.example"). Used for copy-email and print header
- [CORE_THESIS] — 2-sentence transition summary (default: "Translating 6 years of multi-million-dollar commercial architecture delivery and stakeholder alignment into crisp product roadmaps, zero-to-one specs, and shipped software."). Executive thesis statement
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/career-switcher-skills-first-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Drafting Paper `#F6F8FC` — Primary interactive web canvas background
- Crisp Sheet `#FFFFFF` — Elevated dossier cards and ATS print paper sheet
- Blueprint Cobalt `#1D4ED8` — Primary brand accent, active competency bridge links, and target-role badges
- Terracotta Origin `#D95D39` — Secondary accent representing prior-domain heritage and skill bridge origin nodes
- Deep Ink `#0F172A` — Primary headings and high-contrast body text
- Graphite Muted `#475569` — Secondary metadata, durations, and explanatory labels
- Hairline Rule `#DCE3F0` — Architectural dividers and table borders

### Typography
- Candidate display name & section titles: Fraunces (OFL), weights 500/600/700
- Body copy, bullet points & UI controls: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Skill tags, duration pills & metric deltas: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Clean editorial 1040px max-width dossier grid with 28px–40px card padding in Interactive Mode; crisp 816px US-Letter sheet geometry in ATS Print Preview Mode.
- Radius: Crisp 8px editorial containers, 4px monospace skill chips, and 999px segmented mode switch pill.
- Motion: Smooth 180ms color and SVG connector stroke highlight when selecting a Transferable Skill Bridge pair
- Motion: Expandable Capstone Proof drawers with crisp height/opacity reveal (instant under prefers-reduced-motion)
- Motion: Instant zero-jank toggle between Interactive Dossier and ATS-Safe Sheet Preview
- Imagery: Custom geometric SVG Blueprint Monogram avatar + bespoke SVG Transferable Skill Bridge connector diagram + crisp mini-wireframe/metrics SVG previews inside Capstone Proof cards (no external photo URLs).

## Pages & Sections
### [BRAND] — Skills-First Resume (`index.html`)
1. **Sticky Utility Action Bar (Hidden in Print)** — Compact top toolbar housing a bold segmented Mode Switcher ('Interactive Dossier' vs 'ATS Print Preview'), plus one-click 'Copy Email' (with copied toast), 'Copy Markdown CV' (copies clean plain-text Markdown resume to clipboard), and primary Blueprint Cobalt 'Print / Save PDF' button triggering window.print().
   Layout: Full-width translucent white header bar with hairline bottom border; compact 2-row flex wrap on 390px mobile.
2. **Hero Identity & Pivot Thesis Band** — Features candidate name [BRAND] in Fraunces display type, a high-contrast two-tone transition pill showing '[PIVOT_HEADLINE]' (Terracotta Origin badge -> Blueprint Cobalt target badge), [LOCATION], [EMAIL], GitHub/Portfolio links, and [CORE_THESIS]. Right-side visual anchor: a bespoke geometric Blueprint Competency Radar SVG summarizing 5 verified transition pillars (Discovery, Roadmapping, Systems Thinking, Stakeholder Leadership, Technical Fluency) with score rings.
   Layout: 7/5 editorial split card on Crisp Sheet with top 4px Blueprint Cobalt & Terracotta dual-accent bar; clean single-column stack on mobile.
3. **Interactive Transferable Skill Bridge Mapper** — Signature interactive module pairing 4 Prior-Domain Mastery pillars on the left (Terracotta Origin cards: e.g. 'Spatial Systems & Code Compliance', 'Client Charettes & Discovery', 'CapEx Budget Tradeoffs', 'Cross-Trade Field Delivery') linked via crisp SVG bezier connectors to 4 Target-Role Competencies on the right (Blueprint Cobalt cards: 'Product Architecture & Specs', 'User Research & Synthesis', 'Prioritization & ROI Modeling', 'Agile Engineering Execution'). Clicking any pair highlights the active bridge connector and updates a rich bottom Evidence Drawer displaying the concrete artifact, before/after translation, and quantified outcome.
   Layout: Two-column interactive bridge diagram with central SVG curved linkage paths and live bottom evidence panel.
4. **Proof-of-Work Capstone & Shipped Projects** — Role-filterable showcase ('All Proofs', 'Product Specs', 'Shipped Prototypes', 'Analytics') featuring 3 substantive hands-on transition projects (e.g., 'PermitFlow — Civic Plan-Review Portal PRD & Prototype', 'ShiftPulse — Field Crew Scheduling Discovery Study', 'SpecDiff — Automated Design-Change Telemetry Tool'). Each card shows Problem, Role Actions, Quantified Outcome badge, Tech/Method Stack chips, and an expandable 'Inspect PRD / Key Decisions' accordion revealing structured bullet tradeoffs.
   Layout: Category filter pills above a 3-column desktop / 1-column mobile card grid with crisp inline mini-diagram SVG thumbnails.
5. **Translated Prior Career Experience** — 3 concise chronological roles reframed strictly in target-role impact language (zero calendar years — uses relative durations like 'Recent Transition · 1 yr', 'Prior Leadership · 4 yrs', 'Foundation · 2 yrs'). Includes a 'Show Original Domain Terms vs Translated Product Impact' toggle so recruiters immediately see how past achievements map to their org.
   Layout: Clean left-rail timeline with crisp horizontal dividers and quantified monospace metric callouts.
6. **Core Toolkit, Certifications & Education** — Structured 3-column competency matrix separating Target Role Tools (SQL, Figma, Linear, Amplitude, PRD Authoring), Prior Domain Superpowers (Systems Modeling, Executive Briefings, Regulatory Specs), and Continuous Credentials (Product Strategy Intensive, SQL Analytics Capstone, Master of Architecture — all fictional institutions, zero real schools or bootcamps).
   Layout: 3-column balanced bento footer block above a quiet optional credit line.
7. **ATS-Safe Single-Column Print View** — When toggled to 'ATS Print Preview' (or automatically whenever printing via @media print), renders an immaculate, high-contrast black-on-white US Letter / A4 resume with zero decorative SVG clutter, standard ATS section headings (SUMMARY, CORE COMPETENCIES, PRODUCT CAPSTONE PROJECTS, PROFESSIONAL EXPERIENCE, EDUCATION & CREDENTIALS), crisp 10.5pt typography, and guaranteed clean page breaks.
   Layout: Centered 816px paper sheet with subtle elevation shadow on screen and full-bleed zero-margin print geometry on paper.

## Assets
- font: Self-hosted via @fontsource/fraunces, @fontsource/plus-jakarta-sans, and @fontsource/jetbrains-mono
- icon: lucide-react (ISC license) for mode switcher, copy, print, filter, and bridge indicators
- image: Custom inline SVG Blueprint Competency Radar, interactive Transferable Skill Bridge bezier connectors, and crisp schematic capstone thumbnails

## Don'ts
- Always set base: './' in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
- No backend, form submission, external CDN scripts, or Google Fonts links — bundle all fonts and icons locally.
- No source maps in production build (build.sourcemap: false) and keep dist/ under 20 MB.
- Never mention real companies, bootcamps, or universities (no Google, Meta, Amazon, General Assembly, Springboard, Coursera, Harvard, MIT, Stanford).
- Never display specific calendar years in work dates, graduation dates, or footers (use relative spans such as 'Recent · 1 yr', '4 yrs', '2 yrs').
- Never allow @media print to render interactive buttons, sticky toolbars, dark backgrounds, or clipped text across page boundaries.
- Never hide elements with clip-path or zero height waiting on scroll triggers; everything must be visible and crisp on 1440x900 desktop and 390x844 mobile with zero console errors.

---
— Prompt by VibeFather · https://vibefather.ai/t/career-switcher-skills-first-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
