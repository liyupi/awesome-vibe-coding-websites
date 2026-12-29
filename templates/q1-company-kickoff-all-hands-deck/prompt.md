# Q1 Company Kickoff All-Hands Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a 12-slide 16:9 interactive corporate Q1 Kickoff and Annual All-Hands presentation deck for [BRAND], a fictional enterprise infrastructure software company. Styled with Swiss typographic precision on warm obsidian surfaces with champagne-gold, signal-emerald, and glacial-cobalt data accents, the deck delivers scannable executive visuals, a clickable org-architecture topology, a filterable Q1–Q4 roadmap, an interactive KPI and headcount scenario slider sandbox, a full presenter toolkit (keyboard/touch navigation, G thumbnail grid, N speaker notes with live timer, F fullscreen), and a dedicated 1-slide-per-page @media print PDF export. All content lives in a single src/content.ts file, with zero hardcoded calendar years or fixed dates.

- Audience: Founders, CEOs, COOs, VPs, and department leads presenting company strategy, annual highlights, org updates, and quarterly operating goals to the entire organization.
- Goal: Align the whole company around prior-cycle proof, organizational structure, Q1–Q4 priorities, and interactive financial targets in a crisp browser presentation that doubles as a clean 12-page print PDF.
- Tone: Executive, architectural, crisp, candid, and data-grounded — zero buzzword fluff, restrained text density, high visual authority.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative static asset paths resolve cleanly on subpath hosting with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and map display, sans, and mono font families in tailwind.config.js.
  - Centralize every variable ([BRAND], [SESSION_LABEL], [MISSION_STATEMENT], [LEAD_METRIC], [LEADERSHIP_CONTACT], [CREDIT]), all 12 slide records, presenter speaker notes, pacing durations, prior-cycle financial metrics, customer expansion cases, clickable org pods, Q1–Q4 strategic pillars, quarterly roadmap milestones, KPI scenario sandbox defaults and presets, reliability benchmarks, risk guardrails, cultural tenets, and Day-1 to Day-30 commitments in one cleanly typed src/content.ts file.
  - Sync active slide state (1–12) with URL hash (#/slide/1 through #/slide/12, defaulting seamlessly to Slide 1 when no hash is present) and persist KPI scenario slider inputs and active preset in localStorage keyed by [BRAND].
  - Create a dedicated @media print stylesheet in src/index.css with @page { size: 16in 9in; margin: 0; } and print-color-adjust: exact that hides all presenter chrome (top bar, bottom progress bar, speaker notes drawer, thumbnail grid modal, nav arrows) and renders a dedicated print-only container stacking all 12 slides at exact 16:9 dimensions with break-after: page so browser Print / Save PDF yields 12 spotless slides.
  - Provide crisp desktop 16:9 widescreen viewport framing on 1440x900 with zero overflow and adaptive vertical stacked layout on 390x844 mobile with touch swipe gestures and zero horizontal overflow.

## Variables
- [BRAND] — Company name (default: "Meridian Systems"). Fictional company name shown in the wordmark, top bar, cover, and document title.
- [SESSION_LABEL] — Kickoff session label (default: "Annual Q1 Kickoff & All-Hands"). Evergreen event label without hardcoded calendar years.
- [MISSION_STATEMENT] — Company mission line (default: "Precision infrastructure for autonomous enterprise operations"). One crisp line stating the company's core value proposition.
- [LEAD_METRIC] — Headline proof metric (default: "$68.4M ARR · 134% NRR"). Signature quantitative proof point featured on the cover badge.
- [LEADERSHIP_CONTACT] — All-Hands AMA email (default: "allhands@meridiansystems.example"). Internal Q&A or executive contact address shown on the closing slide with copy-to-clipboard.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/q1-company-kickoff-all-hands-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/q1-company-kickoff-all-hands-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/q1-company-kickoff-all-hands-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
