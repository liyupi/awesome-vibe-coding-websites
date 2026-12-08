# Architectural Matcha Tea House Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo Kyoto architectural matcha tea house brand & expansion deck for [BRAND] ('[HARVEST_NOTE]', '[ROUND_BADGE]', '[HERO_METRIC]'). Pairs 4 serene real photographs with an interactive Japanese Cultivar Origin Map SVG and live Flagship Store Unit Economics Simulator.

- Audience: Consumer hospitality VCs, retail real-estate partners, specialty beverage investors, and architectural design leads.
- Goal: Balance serene minimalist tea-ceremony architecture with rock-solid store AUV, stone-milled retail tin gross margins, and fast 4-wall payback math.
- Tone: Kyoto architectural monograph — quiet timber warmth, luminous emerald restraint, crisp retail unit-economics rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real photography plates from https://media.vibefather.ai/assets/0b98d6ca-751d-4e97-be1f-fb78b3143e76/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Matcha tea house brand name (default: "SoraCha Atelier"). Invented architectural tea house brand
- [BRAND_SLUG] — Lowercase domain handle (default: "soracha"). Used in investor contact email
- [HARVEST_NOTE] — Sourcing & milling subtitle (default: "21-Day Shaded First Flush · Granite Milled"). Hero craft tagline
- [ROUND_BADGE] — Investment memo eyebrow (default: "Series A · $12M Architectural Hospitality"). Confidential deck badge
- [HERO_METRIC] — Lead retail AUV & EBITDA metric (default: "$2.2M Flagship AUV · 13-Mo Store Payback"). Hero financial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-matcha-tea-house-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-matcha-tea-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-matcha-tea-house-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
