# Autonomous Cargo Airship Pitch Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A viewport-locked 16:9 interactive climate-aviation investor pitch deck ([BRAND], headline payload '[PAYLOAD]', mission range '[RANGE_KM]', emissions cut '[CO2_REDUCTION]', funding target '[ROUND_TARGET]'). Combines crisp Swiss daylight aluminum paper and stratospheric navy contrast slides with an interactive SVG hull cutaway and live payload-range unit-economics calculator.

- Audience: Climate-tech venture capital funds, infrastructure private equity, offshore wind developers, and remote industrial logistics directors.
- Goal: Convince institutional investors that rigid-composite helium cargo airships unlock multi-billion-dollar runway-free freight corridors at a fraction of helicopter emissions and cost.
- Tone: Swiss aerospace technical monograph — brushed daylight aluminum paper, stratospheric navy dark chapters, international aviation orange safety callouts, and razor-sharp orthographic engineering linework.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a crisp viewport-locked 16:9 slide engine at desktop (1440x900 zero clipping) and clean stacked presentation cards on mobile (390x844), supporting ArrowLeft/ArrowRight, Space, G (9-slide overview modal), N (speaker notes drawer), F (fullscreen), and clickable progress ticks.
  - Draw all orthographic airship hull elevations, interactive clickable subsystem cutaways, payload-vs-range comparison curves, hover-winch crane diagrams, and fleet lease unit-economics charts in precision SVG.

## Variables
- [BRAND] — Cargo airship company name (default: "StratoLifter"). Invented zero-emission aerospace logistics brand
- [PAYLOAD] — Maximum cargo lift capacity (default: "50 Metric Tons"). Headline heavy-lift metric
- [RANGE_KM] — Unrefueled flight range (default: "2,800 km"). Point-to-point corridor distance
- [CO2_REDUCTION] — Carbon intensity reduction (default: "-92% CO2 / t·km"). Versus conventional air freight
- [ROUND_TARGET] — Financing round label (default: "$65M Series B"). Displayed on syndicate closing slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-cargo-airship-pitch-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/autonomous-cargo-airship-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-cargo-airship-pitch-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
