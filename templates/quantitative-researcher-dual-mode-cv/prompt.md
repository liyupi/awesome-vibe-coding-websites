# Quantitative Researcher Dual-Mode CV

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A razor-sharp dual-mode Swiss institutional resume for [CANDIDATE_NAME] ('[ROLE_TITLE]', '[LOCATION_LINE]', '[EMAIL_HANDLE]', '[HEADLINE_METRIC]'). Toggles seamlessly between Interactive Editorial Research Mode (expandable strategy dossiers, anonymized Sharpe/turnover SVG, BibTeX paper copy, competency filter) and Strict Single-Column ATS / Print-PDF Mode with 1-click Plain-Text ATS copy.

- Audience: Quantitative researchers, algorithmic traders, PhD ML scientists, and buy-side quant recruiters reviewing technical dossiers.
- Goal: Project unmistakable mathematical rigor and institutional calm while remaining 100% ATS-parseable and spotless when printed to a 1-page or 2-page PDF.
- Tone: Zurich institutional typography — crisp serif/sans hierarchy, archival paper restraint, zero skill-bar gimmicks, and mathematical clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/source-serif-4 (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/source-serif-4 (500, 600, 700), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build genuine `@media print` CSS rules hiding all interactive toolbars/drawers and rendering the crisp single-column A4/Letter academic-institutional CV seamlessly on `window.print()`, plus a real 1-click Copy Plain-Text ATS Resume generator and 1-click BibTeX citation copy for each publication.
  - Never use calendar years anywhere on roles, degrees, or publications — use clean tenure & volume descriptors (`Current · 4 yrs`, `Prior · 3 yrs`, `PhD · 5 yrs`, `Monograph Vol. IV`).

## Variables
- [CANDIDATE_NAME] — Researcher full name (default: "Dr. Adrian Lindqvist"). Invented quantitative researcher name
- [ROLE_TITLE] — Target institutional title (default: "Staff Quantitative Researcher · Market Microstructure"). Subtitle beneath candidate name
- [LOCATION_LINE] — Location & work authorization (default: "New York & Zurich · US / EU Authorized"). Header metadata line
- [EMAIL_HANDLE] — Direct contact email (default: "adrian.lindqvist@stochastic-cv.org"). Header contact link
- [HEADLINE_METRIC] — Key anonymized impact summary (default: "2.8 Live Net Sharpe · 14µs C++20 Path · 7 Papers"). Executive highlight line
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/quantitative-researcher-dual-mode-cv in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/quantitative-researcher-dual-mode-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/quantitative-researcher-dual-mode-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
