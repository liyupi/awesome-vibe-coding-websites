# Annual Performance Promotion Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Crisp modern product-craft 11-slide 16:9 annual performance review and Staff Engineer promotion packet for [CANDIDATE_NAME], a fictional [CURRENT_ROLE] targeting [TARGET_LEVEL] at [COMPANY_NAME]. Styled in bright architectural paper (#FBFBF9), pure card white (#FFFFFF), deep graphite ink (#141518), precision cobalt (#2563EB), and emerald delta badges (#059669) with Space Grotesk + DM Sans + JetBrains Mono clarity. Flows cleanly across 11 scannable 16:9 promotion-committee slides: (01) Promotion Packet Cover ([CANDIDATE_NAME], [CURRENT_ROLE] → [TARGET_LEVEL], [COMPANY_NAME], cycle scope pill, zero calendar years); (02) Cycle-at-a-Glance Bento Impact Scorecard (4 oversized verified KPIs: -64% p99 Checkout Latency, $420K Annual Cloud Savings, 99.99% Payment Availability, 5 Engineers Mentored); (03) Flagship Project #1 — Distributed Ledger Cache Architecture (clean problem → decision → SVG architecture schematic → quantified outcome); (04) Flagship Project #2 — Zero-Downtime Multi-Region Failover & Cost Tuning; (05) Signature Interactive Slide — Engineering Impact & Competency Explorer (filter shipped initiatives by Promotion Pillar: All / Architecture / Reliability / Mentorship / Business Impact and toggle Before vs After SVG benchmark bars inspecting exact p99 ms, monthly spend, and incident-rate deltas); (06) Cross-Team Technical Leadership & RFC Track Record (6 authored RFCs adopted across 4 squads); (07) Mentorship, Hiring Loops & Onboarding Multiplier; (08) Peer & Cross-Functional Stakeholder Endorsements (3 sharp attributed quotes from Staff PM, Principal Eng, Engineering Manager); (09) Honest Growth Reflection & Engineering Lessons Learned; (10) Next-Cycle Staff Scope & Multi-Quarter Roadmap (Next Half / Horizon +1, zero calendar years); (11) Committee Appendix, Artifacts Index & Contact ([CANDIDATE_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and clean @media print 16:9 landscape PDF export.

- Audience: Senior software engineers, staff candidates, engineering managers, product managers, and designers preparing annual reviews or promotion packets.
- Goal: Give busy tech professionals an immediately customizable, committee-ready promotion deck that frames technical work in crisp business and architectural leverage.
- Tone: Clear, objective, evidence-backed, understated — senior technical rigor without hype or fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all candidate profile details, 11 slides, filterable impact initiatives, RFC ledger, peer quotes, and presenter speaker notes in src/content.ts so users can edit in two minutes.
  - Include a dedicated @media print stylesheet rendering all 11 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [CANDIDATE_NAME] — Candidate name (default: "Hannah Lindqvist"). Fictional engineer or product lead name
- [CURRENT_ROLE] — Current title & org (default: "Senior Backend Engineer · Core Platform"). Current role and team
- [TARGET_LEVEL] — Target promotion level (default: "Staff Software Engineer (L6)"). Target promotion level or review milestone
- [COMPANY_NAME] — Employer name (default: "Kestrel Pay"). Fictional tech company name
- [CANDIDATE_EMAIL] — Candidate contact email (default: "hannah.l@kestrelpay.example"). Fictional internal work email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/annual-performance-promotion-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Architectural Paper `#FBFBF9` — Primary bright 16:9 slide background
- Pure Bento Surface `#FFFFFF` — Crisp elevated KPI cards, matrices, and quote blocks
- Deep Graphite Ink `#141518` — Primary display headings, body ink, and dark contrast accents
- Precision Cobalt `#2563EB` — Primary pillar filter active state, architecture links, and progress rail
- Emerald Impact Delta `#059669` — Quantified improvements (-64% latency, $420K saved, +99.99% SLA)
- Crisp Hairline Gray `#E5E7EB` — 1px bento card borders and subtle metric grid lines

### Typography
- Crisp neo-grotesque slide titles and oversized KPI metrics: Space Grotesk (OFL), weights 500/600/700
- Concise bullet takeaways, peer quotes, and speaker notes: DM Sans (OFL), weights 400/500/600
- Latency ms, savings $, RFC IDs, level badges, and slide counter: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered 16:9 bento presentation stage at 1440x900 with clean 16px-20px card gutters and generous breathing room; clean vertical fit at 390x844.
- Radius: Clean 8px modern product-craft bento corners.
- Motion: Smooth SVG Before/After bar transitions on Slide 05 competency filter and subtle slide transitions honoring prefers-reduced-motion.
- Imagery: Pure code-drawn SVG system-architecture diagrams, interactive Before/After telemetry benchmark charts, and crisp bento metric cards — zero external photos.

## Pages & Sections
### [CANDIDATE_NAME] — Annual Review & Promotion Packet (`index.html`)
1. **Minimal Presenter Bar & Shortcuts** — Compact top-right controls (Grid 'G', Notes 'N', Fullscreen 'F', Print PDF) + cobalt bottom progress strip with Prev/Next and '01 / 11' counter. Full keyboard (Arrows/Space/Home/End/G/N/F) and mobile swipe support.
   Layout: Minimal light toolbar leaving maximum room for the 16:9 bento stage.
   Motion: Crisp hairline indicator.
2. **11 High-Signal 16:9 Promotion Packet Slides** — Eleven tightly edited slides: 01 Cover ([CANDIDATE_NAME], [CURRENT_ROLE] → [TARGET_LEVEL], [COMPANY_NAME]), 02 Bento Impact Scorecard, 03 Flagship Project #1 Architecture SVG, 04 Flagship Project #2 Reliability & Cost, 05 Interactive Engineering Impact & Competency Explorer (filter by Architecture/Reliability/Mentorship/Business Impact + Before/After SVG benchmark bars), 06 Cross-Team RFC Leadership Ledger, 07 Mentorship & Hiring Multiplier, 08 Peer & Stakeholder Endorsements, 09 Growth Reflection & Lessons Learned, 10 Next-Cycle Staff Scope (zero calendar years), 11 Appendix Index & Contact ([CANDIDATE_EMAIL]) + Print PDF action.
   Layout: Strict 16:9 stage fitting cleanly at 1440x900 and clean responsive fit at 390x844.
   Motion: Instant filter & animated SVG before/after comparisons.
3. **Overview Grid (G), Speaker Notes (N) & Print CSS** — Compact miniature slide selector grid, presenter notes console with live review timer, and @media print 16:9 landscape stylesheet printing all 11 slides cleanly one per page.
   Layout: Clean overlays with Esc close.
   Motion: Subtle fade.

## Assets
- image: Drawn in code (SVG): Distributed architecture block diagram, interactive Before/After benchmark bar chart, and bento scorecard visuals.
- icon: lucide-react (ISC) for arrow-up-right, check-circle, cpu, users, layers, chevron-left, chevron-right, layout-grid, sticky-note, maximize, printer, and x icons.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/dm-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real people, employers, or tech companies (e.g. Google, Meta, Stripe, Linear, Vercel, Amazon, Netflix).
- Do not display specific calendar years (e.g. 2024, 2025, 2026) — use relative cycle labels like Current Cycle, Half 1, Half 2, Next Cycle.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.
- Do not turn slides into dense prose resumes — keep each slide scannable with crisp headlines and quantified KPI badges.

---
— Prompt by VibeFather · https://vibefather.ai/t/annual-performance-promotion-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
