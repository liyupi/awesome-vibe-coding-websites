# Staff AI Systems Engineer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A Swiss editorial dual-mode web resume & 1-page ATS print PDF for [NAME], [ROLE] based in [LOCATION] ([EMAIL], [HANDLE]). Combines an interactive Role-Emphasis Filter and clickable System Architecture Deep-Dive Drawers with a spotless single-page `@media print` ATS layout.

- Audience: AI lab engineering directors, staff technical recruiters, CTOs hiring principal distributed-systems leads, and engineers seeking a top-tier resume template.
- Goal: Signal immediate Staff/Principal systems mastery in 6 seconds of recruiter scanning — crisp quantifiable latency/throughput/cost proofs, zero decorative clutter, instant architecture depth on click, and flawless 1-page PDF export.
- Tone: Swiss archival monograph — confident typographic restraint, concrete systems metrics, zero buzzword fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/instrument-serif (400), @fontsource/inter (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated `@media print` stylesheet in src/index.css hiding interactive top controls, drawers, and filter bars, resetting paper margins cleanly to 0.45in, and guaranteeing a razor-sharp 1-page ATS-parseable Letter/A4 print layout.

## Variables
- [NAME] — Engineer full name (default: "Daniel Chen"). Invented candidate full name
- [ROLE] — Headline engineering title (default: "Staff AI Systems & Distributed Inference Engineer"). Primary role subtitle
- [LOCATION] — City and work location (default: "San Francisco · Open to Remote"). Candidate location line
- [EMAIL] — Contact email address (default: "daniel@chensystems.dev"). Used in copy-email action and print header
- [HANDLE] — Code profile / personal domain (default: "github.com/dchen-kernels"). Displayed in contact bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/staff-ai-systems-engineer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/staff-ai-systems-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/staff-ai-systems-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
