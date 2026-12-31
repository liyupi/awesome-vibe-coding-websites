# Autonomous Fleet Investor Keynote Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship 12-slide 16:9 interactive investor keynote presentation deck for [BRAND], an autonomous electric mobility fleet operator raising [TARGET_RAISE] in its [ROUND_NAME] to scale commercial driverless deployments across [CITY_CORRIDOR]. The web application behaves like a precision cinema-grade keynote deck: each slide fits cleanly inside the viewport on desktop without page scrolling, adapts smoothly into a touch-friendly vertical card flow on mobile, supports full keyboard and presenter controls (arrow keys, Space, Home, End, G overview grid, N speaker notes drawer with live timer, F fullscreen, and clean one-slide-per-page print-to-PDF), and embeds live interactive financial and telemetry sandboxes directly inside the slides.

- Audience: Institutional venture capital partners, infrastructure debt lenders, sovereign mobility funds, and municipal transit stakeholders reviewing autonomous fleet commercialization readiness.
- Goal: Convince institutional investors that [BRAND] has crossed the autonomous unit-economics and safety inflection point, enabling them to stress-test per-vehicle profitability, ODD rollout density, hardware BOM compression, and SPV fleet financing live inside the deck.
- Tone: Authoritative, surgical, hardware-engineered, institutional, and visually cinematic with restrained slide copy and high-signal quantitative proof.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the compiled static bundle runs cleanly from any subpath with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Centralize all 12 slides' copy, KPI values, ODD deployment phase datasets, hardware BOM generations, safety curve series, unit-economics defaults, capex waterfall tranches, leadership bios, and per-slide speaker notes inside a single strongly typed src/content.ts file.
  - Sync active slide index with window.location.hash (#/slide/1 through #/slide/12), defaulting to Slide 1 whenever the hash is empty or unrecognized.
  - Include a dedicated @media print stylesheet in src/index.css with @page { size: 16in 9in; margin: 0; }, print-color-adjust: exact, hidden presenter chrome/modals, and a print-only view rendering all 12 slides sequentially at 16:9 with break-after: page so browser Print / Save as PDF outputs a clean 12-page deck.
  - On desktop (>= 768px), scale a fixed logical 1280x720 16:9 slide stage smoothly to fit within the available viewport above the minimal bottom presenter bar using ResizeObserver or CSS aspect-ratio framing so nothing clips or scrolls vertically; on mobile (< 768px), render the active slide in a responsive scrollable card stage with touch swipe support and >= 44px bottom nav buttons.
  - Respect prefers-reduced-motion across all canvas animations, slide transitions, and pulse indicators so reduced-motion users see crisp static frames immediately.

## Variables
- [BRAND] — Company Name (default: "Wayline Autonomy"). Fictional autonomous fleet operator name displayed across the deck.
- [ROUND_NAME] — Financing Round (default: "Series C Commercialization Round"). Institutional round label shown on cover and ask slides.
- [TARGET_RAISE] — Target Equity Raise (default: "$145M"). Primary equity round size linked to the financing waterfall and closing ask.
- [CITY_CORRIDOR] — Primary Metro Corridor (default: "Pacific Metro Corridor"). Launch metropolitan geography highlighted on the animated ODD heatmap.
- [FOUNDER_NAME] — CEO / Lead Presenter (default: "Devon Alvarez"). Name of the chief executive featured on the leadership slide.
- [CONTACT_EMAIL] — Investor Relations Email (default: "ir@wayline-autonomy.example"). Fictional IR contact email shown on the closing data-room card.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/autonomous-fleet-investor-keynote-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/ev-autonomous-fleet-investor-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ev-autonomous-fleet-investor-keynote-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
