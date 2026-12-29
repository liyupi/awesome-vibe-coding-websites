# Interactive 16x9 Agency Proposal Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive high-ticket design and engineering studio client proposal deck for [BRAND] pitched to [CLIENT_NAME]. Combines stark Swiss editorial grid discipline and runway lookbook visual drama (alternating crisp gallery paper and deep noir slides with International Vermilion and Klein Cobalt focal plates) with full presentation controls (keyboard, swipe, G overview grid, N speaker notes + live timer, F fullscreen, clean 1-slide-per-page @media print PDF export), a live interactive Scope & Retainer Tier Configurator slide that dynamically recalculates deliverables and total investment, an interactive aesthetic direction switcher, a clickable 12-week sprint timeline, a scenario ROI payback model, and a one-click proposal sign-off drawer.

- Audience: Founder-led design agencies, digital product studios, brand directors, and technical consultancies presenting six-figure digital transformation proposals to executive stakeholders.
- Goal: Elevate client pitch presentations far above static slide decks by letting decision-makers interactively configure engagement scope, verify sprint cadence, model ROI payback, and execute proposal sign-off live in the browser or export a museum-grade 16:9 PDF.
- Tone: Editorial, assured, architectural, restrained; reads like a curated design monograph combined with an executive commercial brief.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/instrument-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the compiled presentation deck runs cleanly from any static host with zero source maps.
  - Import @fontsource/cormorant-garamond (500, 600, 700, 500-italic), @fontsource/instrument-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: serif ('Cormorant Garamond', Georgia, serif), sans ('Instrument Sans', sans-serif), and mono ('JetBrains Mono', monospace), plus editorial gallery paper, runway noir, vermilion, and cobalt tokens.
  - Centralize all 12 slides' copy, speaker notes, diagnostic radar metrics, aesthetic specimen presets, deliverable domains, 12-week sprint schedule, case metrics, scope tiers, add-ons, team roster, and ROI curves in src/content.ts.
  - Include a dedicated @media print stylesheet in src/index.css with @page { size: landscape; margin: 0; } that hides all interactive chrome/overlays and renders all 12 slides sequentially at exact 16:9 full-page proportions with break-after: page for crisp browser PDF export.

## Variables
- [BRAND] — Studio / Agency Name (default: "Atelier North"). Fictional design & engineering studio name displayed in slide running headers, cover folio, and sign-off receipt.
- [CLIENT_NAME] — Prospective Client Name (default: "Vespera Instruments"). Fictional client organization receiving this commercial proposal deck.
- [PRIMARY_TAGLINE] — Cover Proposal Title (default: "Brand Architecture & Flagship Product Overhaul"). Monumental display headline on Slide 01.
- [ENGAGEMENT_CODE] — Proposal Reference Code (default: "FOLIO-042 // REPOSITION"). Monospace editorial dossier reference shown in the cover index and running folio.
- [CONTACT_EMAIL] — Studio Partner Email (default: "directors@ateliernorth.example"). Fictional partner contact shown on Slide 12 and inside the sign-off drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/interactive-16x9-agency-proposal-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/interactive-16x9-agency-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/interactive-16x9-agency-proposal-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
