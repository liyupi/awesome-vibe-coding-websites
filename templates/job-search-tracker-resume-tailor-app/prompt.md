# Job Search Tracker Resume Tailor App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A practical, daily-utility job-search CRM and live ATS resume tailoring studio for [BRAND] ([CANDIDATE_NAME]). Opens immediately above the fold at 1440x900 into a rich, pre-populated career workspace (never empty on load): (1) Precision 56px Top Navigation Bar (hidden in @media print): briefcase-check emblem + [BRAND], 3 primary mode tabs ('Pipeline Kanban' / 'JD Keyword Tailor' / 'Printable ATS CV'), live Pipeline KPI pill ('8 Active · 3 Interviews · 84% Avg Match'), '+ Add Role' modal button, and 'Print Tailored PDF' CTA (`window.print()`); (2) Pipeline Kanban View: 4 columns (Wishlist / Applied / Interview / Offer) pre-seeded with 8 realistic fictional applications (e.g. Senior Frontend Engineer @ NordGrid, Staff Product Engineer @ VervePay, Design Systems Lead @ Loomcraft, Platform Architect @ Kestrel Cloud — zero real employers, zero calendar years) showing salary range, live ATS Match % badge, next action tag, one-click stage move buttons, and click-to-open Role Detail Drawer (full JD text, Interview Prep checklist items, custom notes, and 'Tailor Resume for This Role' shortcut); (3) Live JD Keyword Match Analyzer & Bullet Tailor View: split-screen workspace where Left panel shows the active role's pasted/editable Job Description (with instant custom paste textarea!) and Right panel runs real client-side keyword extraction comparing JD terms against [CANDIDATE_NAME]'s master resume bullets — displaying an animated SVG Match Score Ring (0-100%), green Matched Keyword chips, amber Missing Keyword chips, and interactive checkboxes to toggle/pin role-relevant experience bullets directly into the tailored CV; (4) Printable ATS Resume Preview View: renders [CANDIDATE_NAME]'s dynamically tailored resume reflecting all pinned bullets & highlighted skills, backed by strict @media print A4/US Letter pure ink-on-white CSS so clicking 'Print / Save PDF' outputs a clean 1-page ATS resume. All applications, prep checklists, custom JDs, and bullet selections persist cleanly in localStorage.

- Audience: Active job seekers, software engineers, product managers, and career coaches managing multiple applications and tailoring ATS resumes per role.
- Goal: Deliver an indispensable, zero-backend job-search workspace where Kanban tracking, live JD keyword gap analysis, and printable tailored ATS CVs work together seamlessly.
- Tone: Focused, empowering, structured, crystal-clear — calm career momentum.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Implement src/lib/atsMatcher.ts extracting domain/technical keywords from any pasted Job Description and computing real-time match %, matched pills, and missing gap skills against the candidate's active resume bullets.
  - Author strict @media print CSS in src/index.css hiding navigation chrome, Kanban board, and drawers so printing outputs only the clean white 1-page ATS tailored resume.
  - Centralize starter applications, candidate master CV data, and prep checklists in src/content.ts; persist all user edits in localStorage.

## Variables
- [BRAND] — Job-search workspace name (default: "RolePilot"). Fictional job tracker & resume tailor app name
- [CANDIDATE_NAME] — Default job-seeker name (default: "Maya Alvarez"). Fictional candidate full name
- [TARGET_ROLE] — Target job title (default: "Senior Product Engineer"). Target role headline
- [CANDIDATE_EMAIL] — Candidate resume email (default: "maya@alvarez-dev.example"). Fictional email shown on tailored CV
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/job-search-tracker-resume-tailor-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/job-search-tracker-resume-tailor-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/job-search-tracker-resume-tailor-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
