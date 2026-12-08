# UX Research Findings Insights Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Warm tactile research-lab 11-slide 16:9 UX research findings and usability study readout presentation led by [RESEARCH_LEAD] for [PRODUCT_NAME]'s checkout redesign study ([PARTICIPANT_COUNT] moderated sessions). Styled in studio cream (#FAF8F4), crisp white synthesis cards (#FFFFFF), graphite ink (#191B1F), friction terracotta (#D45B3E), task-success teal (#1D7A72), and insight ochre (#D99B26) with Space Grotesk + DM Sans + JetBrains Mono clarity. Flows cleanly across 11 scannable 16:9 slides: (01) Research Study Cover ([PRODUCT_NAME], [STUDY_TITLE], [RESEARCH_LEAD], [PARTICIPANT_COUNT]); (02) Research Questions & Core Hypotheses; (03) Methodology & Participant Cohort Composition (moderated task breakdown + device/experience bars); (04) Headline Task Completion, Time-on-Task & SUS Scorecard (68% → 91% prototype lift); (05) Signature Interactive Slide — Checkout Usability Funnel & Friction Severity Explorer (toggle Participant Segment: All Users / First-Time Mobile / Returning Desktop / Express Wallet and click any of the 5 checkout steps — Cart Review → Shipping Address → Delivery Speed → Payment Entry → Confirmation — to inspect live SVG completion drop-off %, avg seconds spent, P0/P1 severity tag, verbatim participant quote, and recommended UI fix); (06) Top 3 Critical Friction Points with Sticky-Note Verbatim Evidence Cards; (07) Mobile vs Desktop Usability Gap Matrix; (08) Opportunity Sizing & Projected Checkout Conversion Lift SVG; (09) Prioritized Action Roadmap (Immediate Quick Wins / Sprint Next / Structural Rethink, zero calendar years); (10) Prototype Re-Test Validation Delta; (11) Research Repository & Study Desk ([RESEARCH_EMAIL]) with Print-to-PDF button. Full presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom progress bar, G overview grid, N speaker notes + live timer, F fullscreen, and @media print 16:9 landscape PDF export.

- Audience: UX researchers, product designers, product managers, and CRO leads presenting usability studies to product leadership.
- Goal: Transform messy user interview notes into a memorable, evidence-rich interactive readout deck where stakeholders can inspect friction by user segment live.
- Tone: Empathetic, crisp, observational, evidence-first — tactile UX research lab meets executive decision clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize all 11 slides, segment funnel numbers, participant verbatims, and presenter speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 11 16:9 slides cleanly one per landscape page with UI chrome hidden.

## Variables
- [PRODUCT_NAME] — Product or app studied (default: "Cartwright Market"). Fictional e-commerce or SaaS product name
- [STUDY_TITLE] — UX research study title (default: "Mobile Checkout Friction & Redesign Study"). 5-7 word research report headline
- [RESEARCH_LEAD] — Lead researcher attribution (default: "Nadia Patel · Staff UX Researcher"). Fictional researcher name and title
- [PARTICIPANT_COUNT] — Sample size badge (default: "n = 36 Moderated Sessions"). Participant count and study method
- [RESEARCH_EMAIL] — Research desk email (default: "uxr@cartwright.example"). Fictional research team email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ux-research-findings-insights-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Research Studio Cream `#FAF8F4` — Primary approachable 16:9 slide surface
- Crisp Synthesis Card White `#FFFFFF` — Elevated insight cards, funnel stage, and verbatim quotes
- Observational Graphite Ink `#191B1F` — High-contrast titles and primary body typography
- Friction Terracotta `#D45B3E` — Critical P0 usability drop-offs and error callouts
- Task-Success Teal `#1D7A72` — Completed funnel steps, SUS improvements, and progress rail
- Insight Ochre `#D99B26` — Participant verbatim badges and P1 warning tags

### Typography
- Clear modern slide headings and key study figures: Space Grotesk (OFL), weights 500/600/700
- Participant quotes, findings, and speaker notes: DM Sans (OFL), weights 400/500/600
- Sample sizes (n=36), task seconds, SUS scores, and slide index: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Centered 16:9 synthesis stage at 1440x900 with generous card gutters and scannable hierarchy; clean vertical fit at 390x844.
- Radius: Tactile 6px-8px research-card corners with crisp 1px borders.
- Motion: Smooth SVG funnel bar transitions when toggling user segments on Slide 05 and subtle fade transitions honoring prefers-reduced-motion.
- Imagery: Pure code-drawn SVG interactive checkout usability funnel, cohort distribution bars, conversion lift charts, and tactile quote synthesis cards — zero external photos.

## Pages & Sections
### [PRODUCT_NAME] — [STUDY_TITLE] (`index.html`)
1. **Minimal Presenter Controls & Shortcuts** — Top-right toolbar (Grid 'G', Notes 'N', Fullscreen 'F', Print PDF) + bottom teal progress rail with Prev/Next and '01 / 11' counter. Full keyboard (Arrows/Space/Home/End/G/N/F) and mobile swipe support.
   Layout: Unobtrusive perimeter toolbar framing the 16:9 canvas.
   Motion: Crisp hairline indicator.
2. **11 UX Research Synthesis 16:9 Slides** — Eleven crisp slides: 01 Cover ([PRODUCT_NAME], [STUDY_TITLE], [RESEARCH_LEAD], [PARTICIPANT_COUNT]), 02 Research Goals & Hypotheses, 03 Methodology & Participant Cohort Mix, 04 Task Completion & SUS Scorecard, 05 Signature Interactive Checkout Usability Funnel & Friction Explorer (segment switcher + clickable 5-step SVG funnel updating live drop-off %, avg seconds, severity, participant verbatim, and UI fix), 06 Top 3 Critical Friction Verbatims, 07 Mobile vs Desktop Gap Matrix, 08 Opportunity Sizing & Conversion Lift SVG, 09 Prioritized Action Roadmap (zero calendar years), 10 Prototype Validation Delta, 11 Research Repository & Desk ([RESEARCH_EMAIL]) + Print PDF action.
   Layout: Strict 16:9 stage fitting cleanly at 1440x900; clean responsive layout at 390x844.
   Motion: Interactive segment & step selection.
3. **Overview Grid (G), Speaker Notes (N) & Print CSS** — Compact miniature slide selector grid, presenter notes console with live readout timer, and @media print 16:9 landscape stylesheet printing all 11 slides cleanly one per page.
   Layout: Clean overlays with Esc close.
   Motion: Subtle fade.

## Assets
- image: Drawn in code (SVG): Interactive 5-step usability funnel diagram, cohort composition bar charts, and prototype validation comparison bars.
- icon: lucide-react (ISC) for search, users, alert-triangle, check-circle, message-square, chevron-left, chevron-right, layout-grid, sticky-note, maximize, printer, and x icons.
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/dm-sans, and @fontsource/jetbrains-mono (all OFL-1.1).

## Don'ts
- Do not reference real UX tools or companies (e.g. Figma, Miro, Maze, Dovetail, UserTesting, Shopify, Stripe, Amazon).
- Do not display specific calendar years anywhere on slides or footers.
- Do not render 'Template by VibeFather' or any VibeFather watermark anywhere.
- Do not use bare directory links like href='./' — every internal link must be '#section' or './index.html'.

---
— Prompt by VibeFather · https://vibefather.ai/t/ux-research-findings-insights-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
