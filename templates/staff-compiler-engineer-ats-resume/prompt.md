# Staff Compiler Engineer ATS Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive staff compiler engineer dossier and print-ready single-column ATS resume ([CANDIDATE_NAME], '[ROLE_TITLE]', '[LOCATION]', specialty '[SPECIALTY]'). Features an interactive SSA IR optimization pass pipeline comparator, filterable compiler subsystems ledger, and spotless `@media print` ATS document with plain-text copy.

- Audience: AI silicon compiler leads, programming-language runtime teams, systems engineering VPs, and technical recruiters.
- Goal: Showcase rare compiler middle-end, register allocation, and kernel codegen impact in both an engaging interactive sheet and a bullet-proof ATS PDF.
- Tone: Swiss technical specification sheet — daylight blueprint ivory, razor-sharp carbon ink, tabular speedup metrics (`+1.42× geomean`), and spotless ink-friendly print styling.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a crisp top mode switch toggling `Interactive Dossier` (interactive SSA IR Optimization Pass Pipeline Inspector showing step-by-step IR snippet delta & cycle reduction + filterable Shipped Subsystems Ledger) and `ATS Print View` (single-column semantic resume layout) paired with spotless `@media print` CSS hiding interactive UI bars.
  - Include a genuine `Copy Plain-Text ATS` utility assembling clean recruiter-ready structured text copied straight to clipboard with visual confirmation toast.

## Variables
- [CANDIDATE_NAME] — Fictional compiler engineer full name (default: "Tomasz Kowalski"). Invented staff compiler engineer persona
- [ROLE_TITLE] — Headline compiler engineering title (default: "Staff Compiler & Optimizing Runtime Engineer"). Displayed beneath candidate name
- [LOCATION] — City and work flexibility (default: "Zurich / Munich · Hybrid / Remote"). Geographic header note
- [EMAIL] — Fictional contact email (default: "tomasz.kowalski@compilercv.example"). Used for one-click Copy Email
- [SPECIALTY] — Core compiler specialization (default: "SSA Middle-End Optimizations, Graph-Coloring RegAlloc & Tiered JITs"). Highlighted in summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/staff-compiler-engineer-ats-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/staff-compiler-engineer-ats-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/staff-compiler-engineer-ats-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
