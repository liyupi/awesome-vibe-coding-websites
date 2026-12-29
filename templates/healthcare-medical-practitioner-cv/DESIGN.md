---
name: "Healthcare Medical Practitioner CV"
rounded: "full"
colors:
  warm_alabaster: "#F8F6F1"
  clinical_chalk: "#FFFFFF"
  surgical_obsidian: "#131B23"
  deep_surgical_teal: "#0D5C63"
  arterial_vermilion: "#B83B2A"
  warm_parchment_rule: "#DFD9CD"
  slate_graphite: "#4A5866"
  soft_scrub_mist: "#E6F0EE"
typography:
  editorial_display_section_headings: { family: "Newsreader", weights: [400, 500, 600] }
  clinical_body_interface_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_metrics_citation_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Generous Swiss editorial rhythm anchored to a max-w-[1180px] centered grid container with 24px mobile / 40px desktop outer gutters, 72px–96px section spacing separated by crisp 1px #DFD9CD horizontal rules, and 16px–24px internal card padding."
radius: "Precision architectural crispness: 2px–4px corners on dossier cards, clinical plates, and data tables; 999px pills reserved solely for status dots and compact specialty filter chips."
---

# Healthcare Medical Practitioner CV — Design System

## Overview
A museum-grade dual-mode clinical and academic physician curriculum vitae website for [BRAND], [SPECIALTY] at [INSTITUTION] in [LOCATION] (headline operative record: [PRIMARY_METRIC]; office contact: [EMAIL]). Web mode pairs warm Swiss editorial typography and a bespoke code-drawn cardiac-valve and hemodynamic SVG scientific plate in the hero with an interactive surgical fellowship timeline, a searchable peer-reviewed publication ledger with an interactive SVG citation trajectory graph and expandable clinical abstracts, a board certifications and Phase I–III investigator trials matrix, a grand-rounds teaching index, an interactive consultation and speaking inquiry modal, and optional subtle Web Audio API tactile sound feedback. Toggling A4 Print Preview or clicking Print / Save A4 CV renders a crisp monochrome multi-page academic CV stylesheet from the exact same centralized content file.

- Audience: Hospital credentialing committees, academic medical search chairs, referring specialist physicians, clinical trial sponsors, and medical symposium organizers.
- Tone: Calm, authoritative, Swiss-editorial, clinically precise, and understated — zero marketing hype or consumer-wellness tropes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Alabaster** `#F8F6F1` — Primary warm Swiss editorial paper background
- **Clinical Chalk** `#FFFFFF` — Elevated dossier panels, scientific plate frame, and modal surfaces
- **Surgical Obsidian** `#131B23` — Primary display serif headlines, body copy, and print-safe ink
- **Deep Surgical Teal** `#0D5C63` — Primary structural accent, hero telemetry accents, active filter pills, and primary CTA fill
- **Arterial Vermilion** `#B83B2A` — Secondary strong Swiss accent in hero registration marks, live hemodynamic waveform, and Phase III trial badges
- **Warm Parchment Rule** `#DFD9CD` — 1px Swiss editorial grid hairlines, timeline rules, and table dividers
- **Slate Graphite** `#4A5866` — Secondary metadata, tenure durations, journal series codes, and captions
- **Soft Scrub Mist** `#E6F0EE` — Subtle highlighted callout bands, active chart bars, and abstract summary surface

## Typography
- **Editorial Display & Section Headings** — Newsreader (OFL), weights 400/500/600. Self-host the font files.
- **Clinical Body & Interface Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry, Metrics & Citation Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Generous Swiss editorial rhythm anchored to a max-w-[1180px] centered grid container with 24px mobile / 40px desktop outer gutters, 72px–96px section spacing separated by crisp 1px #DFD9CD horizontal rules, and 16px–24px internal card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn clinical editorial graphics: a multi-layered vector aortic-valve & hemodynamic precision diagram with toggleable clinical layers in the hero, an interactive SVG citation trajectory graph, bespoke minimalist practitioner monogram mark, and Lucide clinical icons — zero stock photos, zero third-party image hotlinks, and zero external raster dependencies.

## Shapes
- Border radius: Precision architectural crispness: 2px–4px corners on dossier cards, clinical plates, and data tables; 999px pills reserved solely for status dots and compact specialty filter chips. (token: `full`)

## Components
- Sticky Swiss Navigation & Dual-Mode Utility Bar (Sticky top-0 z-40 h-16 bg-[#F8F6F1]/95 backdrop-blur-sm border-b border-[#DFD9CD]; inner flex container max-w-[1180px] mx-auto px-5 lg:px-10 justify-between items-center.)
- Editorial Masthead & Interactive Hemodynamic Visual Plate Hero (Asymmetric 12-column grid (lg:grid-cols-12 gap-8 lg:gap-12) inside max-w-[1180px] mx-auto pt-10 pb-14 border-b border-[#DFD9CD]; stacks cleanly on 390px mobile with zero horizontal overflow.)
- Surgical Fellowship, Residency & Clinical Appointment Timeline (Two-column asymmetric Swiss section: left 3-column sticky section index & filter sidebar, right 9-column hairline-divided vertical timeline with left monospace tenure column and right Newsreader title + expandable clinical impact list.)
- Interactive Clinical Publications Ledger & SVG Citation Trajectory Graph (Full-width max-w-[1180px] section: top 12-column SVG citation card (#FFFFFF with #DFD9CD border and responsive SVG viewBox), followed by horizontal filter/search bar and crisp hairline-ruled ledger rows with tabular monospace metrics on the right.)
- Board Certifications, Hospital Privileges & Phase I–III Investigator Trials Matrix (12-column split (lg:grid-cols-12 gap-8): left 5 columns for Board Certifications & Privileges ledger, right 7 columns for filterable Clinical Trials cards with #0D5C63 and #B83B2A phase accent rules.)
- Grand Rounds, Invited Lectures & Academic Teaching Index (Two-column desktop grid (lg:grid-cols-12 gap-10) with left 7-column Grand Rounds ledger and right 5-column Academic Mentorship & Editorial Service dossier card on #E6F0EE tinted surface.)

## Do's and Don'ts
- Don't: Do not include any calendar years, specific calendar dates, publication years, graduation years, or copyright years anywhere in visible copy, citations, timelines, charts, modals, A4 print sheets, or footers — strictly use timeless tenure and stage labels such as 'Current Appointment · 6 yrs', 'Senior Fellow · 3 yrs', 'Lead Investigator · Phase III', 'Vol. 42 · Issue 3', and 'Stage I – Stage V'.
- Don't: Do not reference any real hospitals, medical schools, universities, medical journals, or living physicians (never mention Mayo Clinic, Johns Hopkins, Cleveland Clinic, Harvard, Karolinska, NEJM, The Lancet, JAMA, or BMJ); keep every institution, journal, trial, and person 100% invented.
- Don't: Do not render 'VibeFather', 'Template by VibeFather', or any vibefather.ai URL anywhere in the rendered website header, hero, modals, A4 print sheet, or footer chrome.
- Don't: Do not use external URLs, third-party links, CDN scripts, Google Fonts CDN links, or hotlinked stock images; all placeholder external links in the UI must use href='#' strictly, and internal jumps must use section hash anchors.
- Don't: Do not include any backend API calls, form submission endpoints, analytics scripts, or local server dependencies — every filter, citation copy action, audio synthesizer, and inquiry receipt runs 100% locally in the browser.
- Don't: Do not autoplay Web Audio on page load; keep tactile UI sound muted by default until the visitor clicks the visible header Sound toggle, and keep tones soft and restrained.
- Don't: Do not omit the prominent 'Print / Save PDF' button, the live 'A4 Preview' mode toggle, or the dedicated monochrome @media print A4 stylesheet in src/index.css.
- Don't: Do not hide sections with opacity: 0 or clip-path: inset(...) waiting for scroll triggers; keep all content immediately visible by default and honor prefers-reduced-motion.
- Don't: Do not emit source maps in production (build.sourcemap: false), always configure Vite base: './', keep dist/ under 20 MB, and verify zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- All sections render visible by default with zero opacity:0 or clip-path reveal traps; subtle 160ms–220ms cubic-bezier(0.22, 1, 0.36, 1) micro-transitions animate active tab underlines, expandable abstracts, and scientific plate layer toggles.
- The hero hemodynamic SVG waveform glides smoothly along a continuous SVG stroke-dashoffset cycle when prefers-reduced-motion is not enabled, and freezes into a crisp diagnostic static curve when reduced motion is preferred.
- Optional Web Audio API tactile clicks (18ms filtered sine/triangle burst at 880Hz/520Hz) accompany filter clicks, SVG layer switches, and modal submission only when the visitor turns Sound On.

## Imagery
100% code-drawn clinical editorial graphics: a multi-layered vector aortic-valve & hemodynamic precision diagram with toggleable clinical layers in the hero, an interactive SVG citation trajectory graph, bespoke minimalist practitioner monogram mark, and Lucide clinical icons — zero stock photos, zero third-party image hotlinks, and zero external raster dependencies.

## Tone
Calm, authoritative, Swiss-editorial, clinically precise, and understated — zero marketing hype or consumer-wellness tropes.

---
— Prompt by VibeFather · https://vibefather.ai/t/healthcare-medical-practitioner-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
