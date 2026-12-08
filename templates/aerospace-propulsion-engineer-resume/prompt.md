# Aerospace Propulsion Engineer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive aerospace propulsion engineer dossier and print-ready single-column ATS resume ([CANDIDATE_NAME], '[ROLE_TITLE]', '[LOCATION]', specialty '[SPECIALTY]'). Unites a filterable hot-fire test campaign ledger and interactive SVG chamber-pressure telemetry profile with a spotless `@media print` ATS document and plain-text copy.

- Audience: Launch vehicle VPs of Propulsion, Chief Engineers, aerospace defense R&D directors, and technical recruiters.
- Goal: Present verified hot-fire test heritage, turbopump design authority, and hardware-in-the-loop propulsion proof in both an engaging interactive sheet and a bullet-proof ATS PDF.
- Tone: Swiss aerospace technical specification sheet — daylight technical ivory, razor-sharp graphite typography, tabular bar/kN/Isp telemetry, and clean ink-friendly print fidelity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Build a seamless top mode toggle switching between `Interactive Dossier` (interactive Hot-Fire Chamber Pressure & Thrust Profile SVG + filterable Hardware & Test Campaign Matrix) and `ATS Print View` (single-column semantic document layout) with spotless `@media print` styles hiding interactive chrome.
  - Include a genuine `Copy Plain-Text ATS` utility generating recruiter-ready structured ASCII/UTF-8 plain text copied straight to clipboard with visual confirmation toast.

## Variables
- [CANDIDATE_NAME] — Fictional propulsion engineer name (default: "Elena Marchetti, MS"). Invented lead rocket propulsion engineer persona
- [ROLE_TITLE] — Headline aerospace engineering title (default: "Principal Liquid Rocket Propulsion Engineer"). Displayed beneath candidate name
- [LOCATION] — City and relocation note (default: "Los Angeles, CA · On-Site / Test Stand"). Geographic header note
- [EMAIL] — Fictional contact email (default: "elena.marchetti@propulsioncv.example"). Used for one-click Copy Email
- [SPECIALTY] — Core propulsion engineering focus (default: "LOX/Methalox Staged Combustion, Additive Chambers & Cryo Valves"). Highlighted in executive summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/aerospace-propulsion-engineer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/aerospace-propulsion-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/aerospace-propulsion-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
