# Photonic AI Interconnect Chip Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 optical semiconductor Series B pitch deck for [BRAND] building [CHIP_CODE] ('[ROUND_BADGE]', '[HERO_SPEC]'). Turns dense silicon-photonics physics, GPU cluster power savings, and co-packaged die layouts into interactive investor visuals.

- Audience: Semiconductor venture capital, hyperscaler infrastructure architects, foundry partners, and sovereign deep-tech funds.
- Goal: Demonstrate undeniable physics-level power and reach superiority over legacy copper SerDes interconnects for 100K+ GPU AI clusters.
- Tone: Cleanroom optical-engineering monograph — precision wafer geometry, razor-sharp telemetry, zero hype.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Photonics chip company name (default: "LumenDie"). Invented silicon-photonics brand
- [BRAND_SLUG] — Lowercase domain handle (default: "lumendie"). Used in investor contact email
- [CHIP_CODE] — Flagship optical chiplet designation (default: "LD-64T Silicon Photonics Chiplet"). Invented silicon die code
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $88M Optical Silicon"). Confidential deck badge
- [HERO_SPEC] — Headline energy & bandwidth metric (default: "2.1 pJ/bit · 10x Reach vs Copper"). Hero engineering proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/photonic-ai-interconnect-chip-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/photonic-ai-interconnect-chip-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/photonic-ai-interconnect-chip-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
