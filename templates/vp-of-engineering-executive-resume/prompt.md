# VP of Engineering Executive Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An executive editorial dual-mode web dossier & 1-page ATS print PDF resume for [NAME], [ROLE] in [LOCATION] ([EMAIL], [HANDLE]). Combines an interactive Strategic Lens Filter and clickable Executive Case-Study Drawers with a spotless single-page `@media print` ATS PDF layout.

- Audience: Series B–D startup CEOs, executive search partners, venture board directors, and engineering executives preparing for VP/CTO roles.
- Goal: Communicate calm executive altitude, org-building track record, P&L fluency, and enterprise reliability mastery in 10 seconds — both online and printed to a crisp 1-page board-ready PDF.
- Tone: Executive archival monograph — composed editorial serif authority, quantified org/ARR metrics, zero buzzword fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Include a dedicated `@media print` stylesheet in src/index.css hiding interactive top controls, lens filter pills, and drawers while formatting a crisp single-page Letter/A4 ATS executive resume.

## Variables
- [NAME] — Executive full name (default: "Marcus Lindholm"). Invented executive candidate name
- [ROLE] — Executive title & domain (default: "VP of Engineering · High-Scale B2B Infrastructure"). Primary leadership headline
- [LOCATION] — City and travel/remote note (default: "San Francisco · Global Distributed Orgs"). Candidate location line
- [EMAIL] — Executive contact email (default: "marcus@lindholm.exec"). Used in copy-email action and print masthead
- [HANDLE] — Writing or advisory site handle (default: "lindholm.exec/principles"). Displayed in contact bar
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vp-of-engineering-executive-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vp-of-engineering-executive-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vp-of-engineering-executive-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
