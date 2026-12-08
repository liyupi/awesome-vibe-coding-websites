# Principal Game Engine Engineer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive game engine engineer dossier and print-ready single-column ATS resume ([CANDIDATE_NAME], '[ROLE_TITLE]', '[LOCATION]', specialty '[SPECIALTY]'). Combines an interactive 16.6ms GPU frame-budget optimization visualizer and filterable subsystem ledger with a spotless `@media print` ATS document and plain-text copy.

- Audience: AAA and indie game studio CTOs, Technical Directors, real-time simulation teams, and graphics engineering recruiters.
- Goal: Showcase rare low-level C++/Vulkan performance engineering impact in an engaging interactive dossier while guaranteeing 100% clean ATS parsing and ink-friendly PDF printing.
- Tone: Swiss technical specification sheet — daylight blueprint ivory, razor-sharp carbon ink, tabular millisecond metrics, and zero dark-mode ink bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Provide a crisp top mode switch between `Interactive Dossier` (interactive 16.6ms Before-vs-After GPU Frame-Budget timeline + filterable Shipped Subsystems Ledger) and `ATS Print View` (clean linear single-column semantic resume), paired with spotless `@media print` CSS hiding interactive UI bars for clean A4/Letter PDF output.
  - Implement a real `Copy Plain-Text ATS` utility assembling clean recruiter-ready plain text copied straight to clipboard with visual confirmation toast.

## Variables
- [CANDIDATE_NAME] — Fictional engine architect full name (default: "Soren Lindqvist"). Invented principal graphics engineer persona
- [ROLE_TITLE] — Headline engineering title (default: "Principal Game Engine & Rendering Architect"). Displayed right beneath candidate name
- [LOCATION] — City and work flexibility (default: "Seattle, WA · Hybrid / Remote"). Geographic header note
- [EMAIL] — Fictional contact email (default: "soren.lindqvist@enginecv.example"). Used for one-click Copy Email
- [SPECIALTY] — Core systems specialization (default: "Vulkan Frame Graphs, Mesh Shaders & Fiber Job Systems"). Highlighted in executive summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/principal-game-engine-engineer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/principal-game-engine-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/principal-game-engine-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
