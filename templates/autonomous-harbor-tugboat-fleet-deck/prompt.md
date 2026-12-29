# Autonomous Harbor Tugboat Fleet Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive Series A investor presentation deck for [BRAND], an electric autonomous harbor tugboat fleet operator deploying the [FLEET_CLASS] vessel class at [HOME_PORT], featuring Nordic maritime blueprint visuals, live azimuth vector-thruster telemetry, an interactive harbor collision-avoidance radar, a shore-charging shift simulator, a live port ROI calculator, speaker notes with timer, slide grid overview, and crisp 16:9 print-to-PDF export.

- Audience: Climate-tech venture partners, maritime infrastructure funds, port authority executives, and deep-tech industrial investors reviewing [ROUND_LABEL] materials.
- Goal: Demonstrate vessel engineering credibility, operational safety, and port-level payback economics through scannable 16:9 slides and live interactive telemetry simulations that double as a clean printable PDF deck.
- Tone: Nordic industrial-editorial, disciplined, quantitative, and naval-engineering precise.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs cleanly from any relative subpath without source maps.
  - Import @fontsource/barlow-condensed (600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) inside src/main.tsx and map them to Tailwind fontFamily tokens display, sans, and mono.
  - Centralize all slide titles, headlines, tabular metrics, vessel specs, speaker notes, ROI defaults, and variable substitutions in src/content.ts so swapping variables rewrites the entire deck coherently.
  - Configure dedicated @media print rules in src/index.css with @page { size: 16in 9in landscape; margin: 0; }, exact color preservation (-webkit-print-color-adjust: exact; print-color-adjust: exact;), hidden HUD/notes/grid chrome, and one forced 16:9 slide per printed page.
  - Respect prefers-reduced-motion across slide transitions, Canvas radar sweeps, and thruster water-wash particles so static states remain crisp and legible.

## Variables
- [BRAND] — Company or fleet operator name (default: "FjordVector"). Displayed in the top bridge bar, cover wordmark, financial model, and closing slide.
- [FLEET_CLASS] — Flagship vessel or platform class (default: "FV-90 Azimuth E-Tug"). Used on vessel blueprint schematics, thruster simulator headers, and charging cycle charts.
- [HOME_PORT] — Primary harbor or operating corridor (default: "Nordvik Deepwater Basin"). Referenced in pilot traction metrics, fairway radar map, and commercial rollout milestones.
- [ROUND_LABEL] — Financing round and target raise (default: "Series A · $42M"). Shown as the signal-orange badge on the cover slide and heading of the use-of-funds slide.
- [LEAD_CONTACT] — Investor relations contact email (default: "hello@fjordvector-marine.example"). Used for the closing slide contact card and one-click copy action.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-harbor-tugboat-fleet-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/autonomous-harbor-tugboat-fleet-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/autonomous-harbor-tugboat-fleet-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
