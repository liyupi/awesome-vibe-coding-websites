# Principal Product Designer Resume

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A dual-mode interactive editorial resume & 1-page ATS print CV for [FULL_NAME] ([ROLE_TITLE], [LOCATION_TAG], [EMAIL_HANDLE], '[IMPACT_HEADLINE]'). Combines Visual Editorial Mode (interactive case-study metrics drawer + live design-system token inspector) with a one-click Clean ATS Print Mode.

- Audience: Design VPs, founding teams, executive recruiters, and product leaders evaluating Principal and Staff Product Designers.
- Goal: Demonstrate unmistakable typographic craft and measurable business impact on screen while guaranteeing an effortless, ATS-clean 1-page PDF export.
- Tone: Warm editorial design monograph — confident restraint, crisp hierarchy, zero portfolio bloat.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Include a dedicated @media print stylesheet in src/index.css that hides interactive toolbars/drawers and prints the resume cleanly on 1 single Letter/A4 page in crisp high-contrast monochrome ATS format regardless of which on-screen mode is active.

## Variables
- [FULL_NAME] — Designer full name (default: "Hannah Lindholm"). Fictional designer name
- [ROLE_TITLE] — Target seniority & role (default: "Principal Product Designer · Design Systems"). Headline role line
- [LOCATION_TAG] — City & work preference (default: "Copenhagen / Remote EU & US"). Displayed in contact bar
- [EMAIL_HANDLE] — Contact email address (default: "hannah@lindholmdesign.studio"). Used in copy-email action
- [IMPACT_HEADLINE] — Signature impact summary (default: "Scaled unified product OS across 14 squads · $18M ARR lift"). Hero positioning proof
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/principal-product-designer-resume in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/principal-product-designer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/principal-product-designer-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
