# Minimalist Swiss Typography CV

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade International Typographic Style dual-mode online CV & printable ATS resume for [BRAND] ([ROLE_TITLE]), centralized cleanly in src/content.ts so any job seeker can edit their career history in two minutes. Layout obeys a disciplined 12-column Swiss modular grid with visible hairline borders (1px #141414 / #D6D3CB), generous Swiss typographic hierarchy, and a single saturated Signal Red (#E11D2E) structural accent (switchable live to International Ultramarine #1D4ED8, Forest Viridian #047857, or Pure Monochrome #111111): (1) Precision Sticky Utility Bar (hidden in @media print): Swiss monogram index mark + [BRAND], Density Switcher ('Compact 1-Page' vs 'Detailed 2-Page' — dynamically expands or condenses project bullets and speaking/publication entries cleanly), 4 Swiss Accent Swatches, Dark/Paper contrast mode toggle, and prominent 'Print / Save PDF' CTA (`window.print()`); (2) Swiss Masthead & Summary Grid (12-col): Left 8 cols set monumental grotesque name ([BRAND]) + crisp [ROLE_TITLE] + 2-sentence executive summary; Right 4 cols display structured tabular coordinates ([LOCATION], [CONTACT_EMAIL] with one-click copy confirmation, portfolio/github links, availability status dot, and 3 headline career figures in large tabular numerals); (3) Experience Chronology (12-col split: 3-col tenure & city left, 9-col role, invented company, concise scope, and expandable impact metrics right — uses duration strings like '4 yrs · Current' / '3 yrs' rather than hardcoded calendar years); (4) Selected Works & Systems Index: filterable by discipline pills (All / Systems / Editorial / Engineering) with crisp architectural SVG metric diagrams & outcomes; (5) Capabilities Matrix, Education & Recognition Grid: crisp 3-column typographic ledger; (6) Strict ATS-Friendly @media print CSS: hides top utility chrome and filter pills, switches automatically to pure black ink on pure white A4/US Letter margins (`@page { size: A4; margin: 12mm; }`), prevents awkward mid-role page breaks (`break-inside: avoid`), and prints 1 clean page in Compact mode or 2 balanced pages in Detailed mode.

- Audience: Design directors, staff engineers, product architects, brand strategists, and creatives seeking a timeless Swiss-typographic web resume that exports straight to a crisp ATS PDF.
- Goal: Deliver an unmistakably authoritative Swiss International Style online CV that stands out immediately in browser review and prints to museum-grade A4/Letter ATS PDF with one click.
- Tone: Disciplined, architectural, ultra-legible, timeless — Zurich/Basel modernist grid rigor.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/inter (400, 500, 600, 700, 800) and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Centralize all personal data (name, role, coordinates, experience, selected works, capabilities, education, publications) in src/content.ts for 2-minute user editing.
  - Author dedicated @media print CSS in src/index.css formatting pure ink-on-white A4/US Letter sheets (1 page in Compact mode, 2 pages in Detailed mode) with break-inside: avoid and hidden UI chrome.

## Variables
- [BRAND] — Candidate full name (default: "Lukas Weber"). Fictional candidate full name
- [ROLE_TITLE] — Candidate professional title (default: "Principal Systems & Editorial Designer"). Senior professional headline
- [LOCATION] — City and timezone (default: "Zurich · CET (Remote Worldwide)"). Candidate base location
- [CONTACT_EMAIL] — Direct email address (default: "lukas@weber-grid.example"). Fictional contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/minimalist-swiss-typography-cv in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/minimalist-swiss-typography-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/minimalist-swiss-typography-cv · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
