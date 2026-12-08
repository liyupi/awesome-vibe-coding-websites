# Product Roadmap Timeline Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG product roadmap timeline card studio ([BRAND], default heading '[SAMPLE_TITLE]', subtitle '[SAMPLE_SUBTITLE]'). Crafts clean multi-swimlane milestone graphics across 5 editorial themes and 3 aspect ratios with identical live SVG preview, `.svg` export, and 2x HTML5 Canvas `.png` export.

- Audience: Founders, heads of product, engineering managers, and DevRel teams building quarterly board decks, customer roadmaps, and changelog headers.
- Goal: Replace ugly spreadsheet Gantt screenshots with clean, publication-grade 2x retina roadmap visuals generated completely offline in 30 seconds.
- Tone: Swiss graphic-design studio desk — neutral daylight proofing stone, crisp architectural swimlane rules, balanced status badges, and instant export feedback.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic SVG generator (`src/lib/roadmapSvg.ts`) computing exact swimlane row geometry, phase column dividers (`Now / Next / Later` or `Phase I–IV` or `Q1–Q4` without calendar years), pill milestone bars with progress fills, diamond launch markers, and optional transparent backdrop so live preview, `.svg` download, and 2x HTML5 Canvas `.png` export match 100% cleanly.
  - Include 6 curated starter presets and a localStorage Saved Roadmaps shelf.

## Variables
- [BRAND] — Roadmap visual studio name (default: "MilestonePlate"). Invented visual-asset design studio brand
- [BRAND_SLUG] — Lowercase filename prefix (default: "milestoneplate"). Used in exported .png and .svg filenames
- [SAMPLE_TITLE] — Default roadmap card title (default: "Product Delivery Roadmap"). Editable main headline on the graphic
- [SAMPLE_SUBTITLE] — Default roadmap subtitle (default: "Now · Next · Later — Core Platform & SDK Milestones"). Editable deck subtitle without calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/product-roadmap-timeline-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/product-roadmap-timeline-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/product-roadmap-timeline-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
