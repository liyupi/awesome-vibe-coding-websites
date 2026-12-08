# Botanical Conservatory Proposal Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 interactive architectural & botanical glasshouse proposal deck anchored by four photorealistic architectural plates, keyboard/touch/grid navigation, collapsible presenter speaker notes, an interactive Biome Microclimate Zone Explorer slide, an interactive SVG Seasonal Daylight & Structural Truss slide, and full-deck PDF Print mode.

- Audience: Civic cultural boards, philanthropic trustees, museum directors, and architectural competition juries evaluating a sustainable botanical conservatory proposal.
- Goal: Present a commanding, tactile, interactive 16:9 presentation experience directly in the browser with museum-grade photography and zero static PowerPoint clutter.
- Tone: Architectural, measured, poetic yet structurally rigorous—grounded in timber engineering, passive daylighting, and living ecology.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Architecture practice name (default: "Solstice & Timber"). Invented architecture & landscape design studio
- [PROJECT_TITLE] — Conservatory project title (default: "Verdant Hall Civic Conservatory"). Name of the proposed botanical glasshouse
- [CITY] — Civic site location (default: "Vancouver, British Columbia"). City and region of the botanical site
- [LEAD_ARCHITECT] — Principal architect (default: "Claire Vance, Principal Architect"). Invented lead architect name and title
- [TOTAL_BUDGET] — Capital budget headline (default: "$38.4M"). Proposed phased construction budget
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/botanical-conservatory-proposal-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/botanical-conservatory-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/botanical-conservatory-proposal-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
