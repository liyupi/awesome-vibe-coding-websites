---
name: "Legal Counsel Attorney Resume"
rounded: "none"
colors:
  archival_bone: "#F5F1E8"
  chambers_vellum: "#FCFBF7"
  judicial_obsidian: "#16181D"
  appellate_oxblood: "#7A1F2B"
  burnished_brass: "#9B7432"
  warm_ledger_stone: "#D9D1C3"
  slate_chancery: "#4E535E"
  chambers_charcoal: "#1E222B"
typography:
  high_contrast_editorial_display_serif: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  executive_legal_body_ui: { family: "Inter", weights: [400, 500, 600] }
  docket_codes_bar_rolls_valuations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Measured editorial proportions inside a max-w-[1180px] container with 24px mobile / 44px desktop horizontal gutters, 76px–100px vertical section cadence divided by classical double-hairline rules (#D9D1C3 and #9B7432), and generous table row breathing room."
radius: "Strict classical sharp-editorial geometry: 0px–2px corners across ledger rows, architectural plates, and buttons; subtle 2px borders on docket tags for bespoke print-monograph gravitas."
---

# Legal Counsel Attorney Resume — Design System

## Overview
A museum-grade authoritative quiet-luxury appellate and corporate counsel portfolio and dual-mode resume for [BRAND], [ROLE_TITLE] at [CHAMBERS] in [LOCATION] (headline record: [PRIMARY_METRIC]; chambers contact: [EMAIL]). Set on an archival bone, judicial obsidian, appellate oxblood, and burnished brass palette with high-contrast serif typography, web mode combines a bespoke code-drawn architectural chambers seal and appellate record SVG plate in the hero with an interactive Representative Matters & Verdict Case Ledger (complete with practice filters, dynamic SVG valuation mix bar, and expandable redacted case-brief drawers), a multi-jurisdiction Bar Admissions & Courtroom Experience Matrix, a partnership and judicial clerkship chronicle using timeless tenure labels, regulatory specialties and legal publications, optional subtle Web Audio tactile feedback, and a confidential counsel inquiry modal. Includes both an interactive Executive Dossier Preview toggle and a conservative monochrome @media print A4/Letter stylesheet driven by one centralized content file.

- Audience: Corporate boards, general counsel, executive legal recruiters, appellate co-counsel, and institutional litigation funders evaluating senior attorneys.
- Tone: Authoritative, measured, quiet-luxury, scholarly, and legally disciplined — zero flashiness, zero informal clichés.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Bone** `#F5F1E8` — Primary quiet-luxury parchment canvas background
- **Chambers Vellum** `#FCFBF7` — Elevated case ledger cards, matter drawers, and editorial panels
- **Judicial Obsidian** `#16181D` — Primary display serif headlines, body copy, and crisp high-contrast ink
- **Appellate Oxblood** `#7A1F2B` — Signature primary accent in hero chambers seal, active docket filters, verdict tags, and primary CTA
- **Burnished Brass** `#9B7432` — Secondary architectural accent in double-rule dividers, hero plate corner inlays, and bar distinction markers
- **Warm Ledger Stone** `#D9D1C3` — 1px hairline borders, ledger table rules, and structural grid lines
- **Slate Chancery** `#4E535E` — Secondary docket labels, forum subheads, tenure metadata, and legal citations
- **Chambers Charcoal** `#1E222B` — Deep dark architectural surface for the hero geometric chambers plate and executive summary band

## Typography
- **High-Contrast Editorial Display Serif** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Executive Legal Body & UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Docket Codes, Bar Rolls & Valuations** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Measured editorial proportions inside a max-w-[1180px] container with 24px mobile / 44px desktop horizontal gutters, 76px–100px vertical section cadence divided by classical double-hairline rules (#D9D1C3 and #9B7432), and generous table row breathing room.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn architectural and legal monograph vector craft: a dark Chambers Charcoal framed SVG architectural elevation and engraved circular counsel seal in the hero, a live interactive SVG practice-mix valuation chart above the case ledger, custom monogram emblem, and crisp Lucide icons — zero stock photographs and zero external image URLs.

## Shapes
- Border radius: Strict classical sharp-editorial geometry: 0px–2px corners across ledger rows, architectural plates, and buttons; subtle 2px borders on docket tags for bespoke print-monograph gravitas. (token: `none`)

## Components
- Sticky Quiet-Luxury Chambers Navigation Bar (Sticky top-0 z-40 h-16 bg-[#F5F1E8]/95 backdrop-blur-sm border-b border-[#D9D1C3]; centered max-w-[1180px] mx-auto px-5 lg:px-11 flex items-center justify-between.)
- Authoritative Editorial Masthead & Architectural Chambers Plate Hero (Asymmetric 12-column grid (lg:grid-cols-12 gap-8 lg:gap-12) inside max-w-[1180px] mx-auto pt-10 pb-14 border-b border-[#D9D1C3]; stacks cleanly with full legibility on 390px mobile.)
- Interactive Representative Matters & Verdict Case Ledger (Full-width max-w-[1180px] section: top #FCFBF7 valuation summary card with responsive SVG chart, filter toolbar, and structured editorial ledger rows separated by 1px #D9D1C3 hairlines with tabular monospace docket codes and valuation tags.)
- Bar Admissions & Courtroom Experience Matrix (12-column desktop split (lg:grid-cols-12 gap-8) with #FCFBF7 framed admission ledger on the left and structured courtroom matrix table on the right (horizontal-scroll safe on 390px mobile).)
- Partnership Career Chronicle, Judicial Clerkships & Legal Education (12-column editorial grid (lg:grid-cols-12 gap-10) with hairline-divided appointment rows on the left and a classically bordered academic credentials card on the right.)
- Regulatory Specialties & Selected Legal Scholarship (4-column desktop / 1-column mobile specialty grid (grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4) followed by a hairline-divided publication table inside max-w-[1180px].)

## Do's and Don'ts
- Don't: Do not include any calendar years, filing dates, graduation years, admission years, or copyright years anywhere in visible copy, docket numbers, bar roll entries, publications, print dossiers, or footers — strictly use timeless tenure durations and docket series labels such as 'Current Partnership · 9 yrs', 'Appellate Clerkship · 2 yrs', 'Series AP-408', and 'Vol. 88 · Monograph IV'.
- Don't: Do not reference any real law firms, legal directories, law schools, living attorneys, or real corporations/litigants (never mention Cravath, Wachtell, Skadden, Sullivan & Cromwell, Chambers & Partners, Harvard Law, Yale Law, or Oxford); keep every firm, counterparty, school, and journal 100% invented.
- Don't: Do not render 'VibeFather', 'Template by VibeFather', or any vibefather.ai URL anywhere in the rendered website header, hero, drawers, printable executive dossier, or footer chrome.
- Don't: Do not include external hyperlinks, stock photo hotlinks, CDN font links, or third-party scripts; every placeholder external link in the UI must use href='#' strictly, and internal section links must use hash anchors.
- Don't: Do not include any backend API calls, server endpoints, databases, or tracking scripts — every case filter, valuation calculation, redacted brief drawer, conflicts-check intake receipt, and audio click runs 100% locally in the browser.
- Don't: Do not autoplay Web Audio on page load; keep tactile UI sound muted by default until explicitly enabled via the visible header toggle.
- Don't: Do not omit the prominent 'Print / Save PDF' action button, the interactive 'Dossier Preview' toggle, or the dedicated conservative monochrome @media print A4/Letter stylesheet in src/index.css.
- Don't: Do not hide sections with opacity: 0 or clip-path: inset(...) waiting for scroll triggers; keep all content immediately visible by default and respect prefers-reduced-motion.
- Don't: Do not emit source maps in production (build.sourcemap: false), always configure Vite base: './', keep dist/ under 20 MB, and verify zero console errors and zero horizontal overflow on 1440x900 desktop and 390x844 mobile.

## Motion
- Every section renders visible by default with zero opacity:0 or clip-path reveal traps; crisp 180ms–240ms cubic-bezier(0.22, 1, 0.36, 1) transitions animate case-ledger filters, slide-over redacted matter briefs, and hero plate telemetry tabs.
- The hero SVG architectural seal subtly rotates its outer engraved degree ring on gentle hover (disabled under prefers-reduced-motion) while keeping inner geometry razor sharp.
- Optional Web Audio API mechanical clicks and soft brass-chime confirmations trigger strictly after explicit user opt-in via the header Sound toggle.

## Imagery
100% code-drawn architectural and legal monograph vector craft: a dark Chambers Charcoal framed SVG architectural elevation and engraved circular counsel seal in the hero, a live interactive SVG practice-mix valuation chart above the case ledger, custom monogram emblem, and crisp Lucide icons — zero stock photographs and zero external image URLs.

## Tone
Authoritative, measured, quiet-luxury, scholarly, and legally disciplined — zero flashiness, zero informal clichés.

---
— Prompt by VibeFather · https://vibefather.ai/t/legal-counsel-attorney-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
