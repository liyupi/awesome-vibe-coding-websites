# Realtime Collaborative Spreadsheet SaaS

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A commercial B2B SaaS landing page for [BRAND], a real-time multiplayer spreadsheet and automated financial modeling workspace headquartered in [CITY]. The hero embeds a genuinely editable live financial grid with real formula recalculation, inline SVG sparklines, scenario presets, and simulated collaborator cursors, followed by a filterable workbook template gallery, an interactive cell-lineage diagram, and a transparent seat-based pricing calculator.

- Audience: Finance leads, RevOps analysts, startup founders, and operations teams replacing brittle legacy spreadsheets with live, multiplayer financial models.
- Goal: Prove calculation speed and multiplayer clarity within five seconds by letting visitors edit live numbers in the hero spreadsheet, test prebuilt business models, and start a free workspace trial.
- Tone: Calm, crystalline, analytical, and trustworthy—daylight-lit software clarity with Swiss financial precision and zero marketing clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static subpath deployment works cleanly with zero source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Store all brand labels, initial workbook models, template gallery specs, lineage graphs, pricing tiers, and FAQ items in src/content.ts so changing variables updates the entire landing page cleanly.
  - Build the live spreadsheet calculation engine, scenario presets, inline SVG sparklines, and cell-lineage SVG diagram purely in TypeScript and React with zero external chart CDNs or backend APIs.

## Variables
- [BRAND] — Product brand name (default: "GridPulse"). Fictional multiplayer spreadsheet and BI workspace name.
- [TAGLINE] — Hero value proposition headline (default: "Live financial models your whole team can edit together"). Concise 8–10 word hero headline displayed above the interactive spreadsheet.
- [CITY] — Company HQ city (default: "Boston, MA"). City displayed in the calm editorial footer.
- [PRIMARY_CTA] — Primary signup button label (default: "Open Free Workspace"). Main action button text in the navigation bar, hero, and pricing cards.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/realtime-collaborative-spreadsheet-saas in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/realtime-collaborative-spreadsheet-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/realtime-collaborative-spreadsheet-saas · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
