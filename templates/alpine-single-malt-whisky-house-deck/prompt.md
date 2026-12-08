# Alpine Single-Malt Whisky House Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 real-photo alpine single-malt whisky distillery & cask investment deck for [BRAND] ('[ROUND_BADGE]', '[TERROIR_NOTE]', '[HERO_METRIC]'). Pairs 4 atmospheric copper-and-oak photographs with an interactive 4-Cask Spirit Flavor Radar SVG and live Angel's Share / Investor Cask Yield Simulator.

- Audience: Luxury spirits investors, private cask syndicate members, family offices, and heritage hospitality partners.
- Goal: Unite unmistakable high-altitude provenance and artisanal copper distillation with transparent cask-inventory appreciation, founding-member pre-sales, and high-margin visitor-center economics.
- Tone: Heritage highland monograph — warm hammered copper, dignified charred oak depth, quiet linen spacing, and disciplined cask-asset math.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Download all 4 hosted real distillery photography plates from https://media.vibefather.ai/assets/7bd4b6af-5f75-4e36-babd-c649cc76b58e/ into public/images/ and reference via relative ./images/... paths.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css hiding interactive HUD/modals/notes and printing all 10 slides at exact 16:9 landscape aspect ratio with break-after: page.

## Variables
- [BRAND] — Single-malt whisky house name (default: "Cairnvale Distillery"). Invented alpine single-malt distillery name
- [BRAND_SLUG] — Lowercase domain handle (default: "cairnvale"). Used in cask society email contact
- [ROUND_BADGE] — Investment memo eyebrow (default: "Cask & Stillhouse Round · $16M Equity"). Confidential deck badge
- [TERROIR_NOTE] — Elevation & distillation proof (default: "1,380m Snowmelt Water · Floor-Malted Heirloom Barley"). Hero craft tagline
- [HERO_METRIC] — Lead cask asset & margin proof (default: "2.9× 10-Yr Cask Value · 480 Founding Barrels"). Hero financial metric
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/alpine-single-malt-whisky-house-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/alpine-single-malt-whisky-house-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/alpine-single-malt-whisky-house-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
