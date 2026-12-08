# Nordic Eco Resort Development Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo architectural hospitality development deck for [BRAND] at [SITE_REGION] ([ROUND_LABEL], '[HERO_METRIC]'). Pairs 4 lush architectural daylight plates with an interactive SVG Fjord Masterplan, live ADR/Occupancy RevPAR Financial Simulator, and full presentation ergonomics.

- Audience: Hospitality private equity funds, architectural real-estate investors, and sustainable tourism developers.
- Goal: Convey museum-grade architectural restraint alongside rock-solid RevPAR, off-grid energy resilience, and cash-on-cash hospitality yields.
- Tone: Nordic architectural monograph — serene, tactile, grounded in real photography and tabular underwriting rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html always emits relative ./assets/... paths
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/a01ac51e-d700-485a-bd27-611b068b41ac/ into public/images/ and reference them with relative ./images/... paths so every slide renders crisp local photography
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive UI bars/modals/notes and outputting all 10 slides at exact 16:9 landscape dimensions with break-after: page

## Variables
- [BRAND] — Eco-resort sanctuary name (default: "Skjold Fjord"). Invented Nordic sanctuary name
- [BRAND_SLUG] — Lowercase domain handle (default: "skjoldfjord"). Used in investor contact email
- [SITE_REGION] — Coastal coordinates & region (default: "Western Fjord Headland · 61.2N"). Fictional Nordic location badge
- [ROUND_LABEL] — Investment memo eyebrow (default: "Project Equity · Sustainable Hospitality"). Confidential deck badge
- [HERO_METRIC] — Lead return metric (default: "21.8% Target Levered IRR · Net-Zero"). Headline underwriting proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/nordic-eco-resort-development-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/nordic-eco-resort-development-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/nordic-eco-resort-development-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
