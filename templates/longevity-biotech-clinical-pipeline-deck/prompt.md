# Longevity Biotech Clinical Pipeline Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 Swiss clinical-editorial Series B biotech pitch deck for [BRAND] advancing [LEAD_ASSET] ('[ROUND_BADGE]', '[KEY_ENDPOINT]'). Turns translational clinical readouts, molecular mechanism pathways, and Series B runway underwriting into crisp interactive slides.

- Audience: Biotech venture funds, pharma business development teams, clinical advisory boards, and institutional crossover investors.
- Goal: Establish immediate scientific rigor and clinical-trial credibility through disciplined Swiss typography, interactive biomarker data plots, and transparent capital-to-inflection modeling.
- Tone: Translational medicine monograph — crisp, peer-reviewed clarity, authoritative restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and outputting all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Biotech company name (default: "Virex Bio"). Invented longevity therapeutics company
- [BRAND_SLUG] — Lowercase domain handle (default: "virexbio"). Used in investor contact email
- [LEAD_ASSET] — Lead drug candidate code (default: "VTX-402 Selective Senolytic"). Invented small-molecule identifier
- [ROUND_BADGE] — Financing round eyebrow (default: "Series B · $72M Clinical Financing"). Confidential deck badge
- [KEY_ENDPOINT] — Headline clinical readout (default: "-41% Inflammatory Biomarker · p = 0.0014"). Hero translational proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/longevity-biotech-clinical-pipeline-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/longevity-biotech-clinical-pipeline-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/longevity-biotech-clinical-pipeline-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
