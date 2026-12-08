# Frontend Design Engineer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Dual-mode interactive online resume and strict ATS-clean printable CV for [CANDIDATE_NAME], a fictional [ROLE_TITLE] based in [LOCATION] ([CANDIDATE_EMAIL]). Grounded in warm gallery paper (#FAF9F6), crisp card white (#FFFFFF), graphite ink (#141518), precision cobalt (#1D4ED8), availability emerald (#059669), and optional dark obsidian reading mode (#111215) with Space Grotesk + DM Sans + JetBrains Mono typography. Follows Resume Track craft standards: (1) Sticky Minimalist Dossier Header with [CANDIDATE_NAME] monogram, section jumps (#experience Experience, #craft-proofs Live Craft, #projects Projects, #skills Skills), Light/Dark toggle, one-click 'Copy Email', and high-visibility primary 'Print / Save ATS PDF' button; (2) Crisp Above-the-Fold Editorial Resume Hero displaying [CANDIDATE_NAME], [ROLE_TITLE], concise 2-sentence engineering craft thesis, live availability badge ('Open to Staff / Principal Design Engineer roles'), contact links, and 4 verified headline metrics (-48% Interaction Latency, 42 Accessible Primitives Shipped, 60fps Zero-Layout-Shift Motion, 1.4M Weekly Active Users); (3) Expandable Career Experience Ledger (3 fictional product companies with relative tenure labels like 'Current · 3 yrs', '2.5 yrs', '2 yrs' — zero dated copyright footers — allowing recruiters to expand/collapse detailed architecture & impact bullets); (4) Signature Web-Only 'Live Craft Proofs' Bench (hidden automatically in @media print!) featuring 3 tiny, genuinely working interactive UI widgets proving real frontend craft on sight: (a) Interactive Spring Easing Visualizer & Ball Detent, (b) Live WCAG AA/AAA Token Contrast Inspector, and (c) Smooth Keyboard-Accessible Command Pill Switcher; (5) Filterable Selected Projects & Technical Writing (filter by Design Systems / Motion / Accessibility / Tooling) + Compact Technical Skills Matrix & Education; (6) Strict ATS-Friendly @media print Stylesheet outputting a spotless 1–2 page high-contrast black-on-white A4/US Letter resume hiding nav, dark mode backgrounds, and interactive widgets, keeping every experience block cleanly unsplit (`break-inside: avoid`). All personal data centralized in src/content.ts for 2-minute editing.

- Audience: Frontend engineers, design engineers, UI architects, and product-minded full-stack developers applying to top product teams.
- Goal: Give technical job seekers a standout interactive web resume that proves craft live to hiring managers while exporting a recruiter-ready, 100% ATS-parseable PDF in one click.
- Tone: Composed, crisp, technical, zero-ego — senior design-engineering craftsmanship.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Centralize ALL resume data (name, role, links, summary, experience, metrics, projects, skills, education) inside src/content.ts so job seekers can customize in two minutes.
  - Include a strict ATS-friendly @media print stylesheet (@page { size: A4; margin: 14mm; }) rendering crisp black ink on pure white, hiding interactive web widgets/nav chrome, expanding all experience bullets automatically, and enforcing break-inside: avoid.

## Variables
- [CANDIDATE_NAME] — Candidate full name (default: "Clara Sato"). Fictional senior frontend design engineer name
- [ROLE_TITLE] — Target role headline (default: "Staff Frontend Design Engineer"). Concise job title displayed at top of resume
- [LOCATION] — City & remote preference (default: "Seattle · Remote / Hybrid"). Candidate city and work preference
- [HEADLINE_METRIC] — Signature impact stat (default: "42 Accessible Primitives · 1.4M WAU"). Short verified craft & scale proof line
- [CANDIDATE_EMAIL] — Contact email (default: "clara@clarasato.example"). Fictional resume email address
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/frontend-design-engineer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/frontend-design-engineer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/frontend-design-engineer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
