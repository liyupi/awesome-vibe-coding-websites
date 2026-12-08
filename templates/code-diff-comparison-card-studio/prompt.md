# Code Diff Comparison Card Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure client-side offline 2x PNG and vector SVG syntax-highlighted before/after code diff card studio ([BRAND], sample file '[SAMPLE_FILE]', caption '[SAMPLE_CAPTION]'). Uses a real deterministic LCS diff + syntax tokenizer driving identical live SVG proofing, `.svg` download, and 2x HTML5 Canvas `.png` export across 5 editor themes and 3 aspect ratios.

- Audience: Software engineers, developer advocates, open-source maintainers, and technical writers sharing refactors in posts, changelogs, and conference talks.
- Goal: Turn raw Before/After code snippets into unmistakably crisp, legible 2x retina diff cards in 15 seconds completely offline.
- Tone: Swiss typography meets precision IDE proofing bench — calm daylight stone canvas, razor-sharp monospace diff syntax, subtle emerald/coral highlight bands, and effortless export.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a deterministic zero-dependency LCS line diff engine and lightweight keyword/string/comment/number syntax tokenizer (`src/lib/diffRenderer.ts`) producing clean SVG `<tspan>` token spans for both Split and Unified views so live proofing, `.svg` export, and 2x HTML5 Canvas `.png` download match 100% faithfully.
  - Include 6 authentic engineering refactor presets and a localStorage Saved Diff Cards shelf.

## Variables
- [BRAND] — Code diff card studio name (default: "DiffPlate"). Invented developer visual-asset studio brand
- [BRAND_SLUG] — Lowercase filename prefix (default: "diffplate"). Used in exported .png and .svg filenames
- [SAMPLE_FILE] — Default code window filename (default: "src/api/queryOrders.ts"). Displayed in window header chrome
- [SAMPLE_CAPTION] — Default refactor annotation badge (default: "Replace N+1 loop with single indexed JOIN (-82% query time)"). Displayed cleanly on card header/footer
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/code-diff-comparison-card-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/code-diff-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/code-diff-comparison-card-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
