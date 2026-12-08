# Newsletter Masthead Banner Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG editorial newsletter masthead & issue cover studio ([BRAND], sample publication '[SAMPLE_PUB]', '[SAMPLE_ISSUE]', headline '[SAMPLE_HEADLINE]'). Crafts pixel-faithful 2400×800 email mastheads, 2400×1260 issue OG covers, and 2160×2160 square cards across 5 newspaper/monograph print themes.

- Audience: Independent newsletter writers, technical essayists, media founders, and research analysts publishing weekly dispatches.
- Goal: Give independent writers an unmistakable newspaper-grade visual masthead and consistent weekly issue cover banner in 20 seconds offline.
- Tone: Heritage print broadsheet studio — warm uncoated newsprint tones, crisp double-rule editorial geometry, monumental serif mastheads, and effortless offline export.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a shared deterministic SVG generator (`src/lib/mastheadRenderer.ts`) handling classic newspaper double rules, centered vs asymmetric editorial mastheads, smart multi-line headline wrapping, and subtle colophon emblems so live proofing, standalone `.svg` download, and offscreen 2x HTML5 Canvas `.png` export match 100% cleanly across all 3 aspect ratios.
  - Persist saved publication mastheads in localStorage and include 6 curated starter publication styles.

## Variables
- [BRAND] — Newsletter masthead studio name (default: "GazetteHead"). Invented editorial visual-asset studio
- [BRAND_SLUG] — Lowercase domain handle (default: "gazettehead"). Used in exported PNG/SVG filename
- [SAMPLE_PUB] — Default publication masthead title (default: "THE QUIET COMPILER"). Editable newspaper masthead nameplate
- [SAMPLE_ISSUE] — Default issue metadata ribbon (default: "ISSUE #38 · WEEKLY ESSAY · 6 MIN READ"). Editable dateline without calendar years
- [SAMPLE_HEADLINE] — Default featured essay headline (default: "Designing Tools That Respect Human Attention"). Editable issue cover headline
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/newsletter-masthead-banner-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/newsletter-masthead-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/newsletter-masthead-banner-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
