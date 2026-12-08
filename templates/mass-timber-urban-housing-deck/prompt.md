# Mass-Timber Urban Housing Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 warm architectural mass-timber urban housing investment deck for [BRAND] ('[PROJECT_TAG]', '[CARBON_METRIC]', '[TARGET_YIELD]'). Combines tactile clay-and-timber monograph craft with an interactive 6–18 Story CLT vs Concrete Carbon & Speed Simulator and clickable Mixed-Use Block Floorplan SVG.

- Audience: Sustainable real-estate private equity, urban housing funds, municipal planning boards, and climate-tech investors.
- Goal: Prove that precision prefabricated cross-laminated timber builds urban mid-rise and tall housing faster, cleaner, and at higher risk-adjusted yields than legacy poured concrete.
- Tone: Architectural design monograph meets institutional real-estate underwriting — warm, grounded, structurally rigorous.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape dimensions with break-after: page.

## Variables
- [BRAND] — Timber development platform name (default: "Sylva Urban"). Invented mass-timber housing developer name
- [BRAND_SLUG] — Lowercase domain handle (default: "sylvaurban"). Used in investor contact email
- [PROJECT_TAG] — Development memo eyebrow (default: "Urban Housing Fund · Prefab Mass-Timber"). Top deck eyebrow
- [CARBON_METRIC] — Lead climate & build-speed proof (default: "-58% Embodied CO2 · 28% Faster Schedule"). Hero impact line
- [TARGET_YIELD] — Lead underwriting target (default: "18.8% Target Net IRR · 6.4% Yield-on-Cost"). Hero financial proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mass-timber-urban-housing-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mass-timber-urban-housing-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mass-timber-urban-housing-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
