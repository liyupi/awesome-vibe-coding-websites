# Biotech Clinical Director ATS Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive biotech clinical executive dossier and print-ready single-column ATS resume ([CANDIDATE_NAME], '[ROLE_TITLE]', based in '[LOCATION]', focus '[PRIMARY_AREA]'). Features a filterable Phase I–III clinical trial portfolio matrix, regulatory approval track record, leadership chronology, publications, and instant ATS plain-text copy & PDF print.

- Audience: Biotech executive search partners, Chief Medical Officers, clinical-stage biopharma boards, and life-sciences hiring committees.
- Goal: Present deep Phase I–III clinical trial leadership and regulatory approval proof in both an engaging recruiter-friendly interactive dossier and an unbreakable ATS print resume.
- Tone: Medical journal monograph meets Swiss editorial precision — serene ivory paper, deep clinical spruce authority, high-legibility typography, and zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/source-serif-4 (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/source-serif-4 (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement a seamless top utility bar switching between `Interactive Dossier` (filterable trial portfolio table, expandable program impact summaries, therapeutic domain filter) and `ATS Print View` (single-column semantic document layout using clean headings and bullet lists), paired with crisp `@media print` CSS hiding interactive UI chrome so `window.print()` produces a spotless 1–2 page executive PDF.
  - Include a real `Copy Plain-Text ATS` button generating a cleanly formatted ASCII/UTF-8 ATS-ready plain-text version copied straight to clipboard with visual confirmation toast.

## Variables
- [CANDIDATE_NAME] — Fictional clinical executive full name (default: "Dr. Clara Lindholm, MD PhD"). Invented medical director persona
- [ROLE_TITLE] — Executive clinical title (default: "Senior Director, Global Clinical Development"). Headline title under candidate name
- [LOCATION] — Location and mobility note (default: "Boston, MA · Hybrid / Global"). City and relocation note
- [EMAIL] — Fictional professional email (default: "clara.lindholm@clinicaldossier.example"). Used for one-click Copy Email
- [PRIMARY_AREA] — Core therapeutic specialization (default: "Autoimmune Biologics & Rare Neurology"). Highlighted in summary and credentials
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/biotech-clinical-director-ats-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/biotech-clinical-director-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/biotech-clinical-director-ats-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
