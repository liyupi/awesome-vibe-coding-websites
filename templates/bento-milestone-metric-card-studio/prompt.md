# Bento Milestone Metric Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A modular bento milestone card studio for [BRAND] preloaded with a crisp milestone showcase for '[DEFAULT_PRODUCT]' celebrating '[DEFAULT_METRIC]' ('[EXPORT_BADGE]'). Lets founders toggle themes, presets, aspect ratios, tile visibility, and custom copy/numbers, then export crisp 2x HTML5 Canvas PNGs offline.

- Audience: Indie SaaS founders, open-source maintainers, product marketers, and newsletter creators.
- Goal: Turn raw revenue, star-count, or user milestones into scroll-stopping bento graphic cards ready to share in seconds without opening heavy design software.
- Tone: Modern editorial design tool — vivid color craft, sharp tabular numbers, effortless tactile polish.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/bricolage-grotesque (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/bricolage-grotesque (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a true high-resolution HTML5 Canvas 2x PNG export engine that renders the exact active bento layout, selected theme palette, rounded tiles, hero metric, sparkline area chart, goal progress ring, quote tile, and subtle backdrop grain offline into a real downloadable .png file.

## Variables
- [BRAND] — Studio tool name (default: "BentoProof"). Invented visual card studio brand
- [BRAND_SLUG] — Export filename prefix (default: "bentoproof"). Used in exported PNG filenames
- [DEFAULT_METRIC] — Preloaded hero milestone metric (default: "$15,400 MRR"). Initial headline milestone number
- [DEFAULT_PRODUCT] — Preloaded startup name on card (default: "RelayDesk"). Invented SaaS product shown on card
- [EXPORT_BADGE] — Header capability badge (default: "2x Retina PNG · Zero Watermark"). Top bar quality pill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bento-milestone-metric-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bento-milestone-metric-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bento-milestone-metric-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
