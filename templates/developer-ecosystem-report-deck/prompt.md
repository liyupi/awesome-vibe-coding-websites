# Developer Ecosystem Report Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 10-slide 16:9 Swiss-editorial data-journalism Developer Ecosystem Report presentation deck featuring keyboard/touch/grid navigation, collapsible presenter notes, 4 genuinely interactive inline SVG data-visualization slides (Language Adoption Matrix, AI Workflow Multiplier Explorer, Global Compensation Comparator, Edge Latency Curve), and landscape PDF Print export.

- Audience: CTOs, developer-tool founders, VC research analysts, and engineering organizations sharing annual or quarterly benchmark findings.
- Goal: Deliver an unmistakable Swiss-monograph presentation aesthetic where interactive live SVG charts replace boring static deck slides.
- Tone: Analytical, razor-sharp, authoritative, and editorial—structured like an iconic engineering research publication.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist`. No backend, no server code, no external APIs.
- Setup:
  - npm install

## Variables
- [BRAND] — Research publisher name (default: "ForgeIndex Research"). Invented engineering research & dev-tools organization
- [REPORT_TITLE] — Report deck headline (default: "State of the Developer Ecosystem"). Main cover title of the 16:9 research deck
- [SAMPLE_SIZE] — Survey sample badge (default: "68,400 Engineers · 84 Countries"). Benchmark sample size shown on cover and methodology slide
- [EDITION_LABEL] — Edition kicker (default: "Edition VII · Open Engineering Report"). Timeless edition label (no calendar year)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/developer-ecosystem-report-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/developer-ecosystem-report-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/developer-ecosystem-report-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
