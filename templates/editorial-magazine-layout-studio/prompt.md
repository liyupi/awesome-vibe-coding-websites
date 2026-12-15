# Editorial Magazine Layout Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-caliber Swiss Editorial Print Magazine & Typesetting Studio for [BRAND] ('[ISSUE_TITLE]', '[ISSUE_NUM]', published in [CITY]). Styled like an architectural bookmaker's light table (warm gallery linen desk surround, crisp 1px registration marks, archival cotton paper spreads, deep carbon ink, vermilion editorial accents), it centers on an interactive Two-Page Open Magazine Spread Canvas displaying 6 complete editable spreads (01 Cover & Spine, 02 Contents & Masthead, 03 Feature Essay with Drop Cap & Pull-Quote, 04 Full-Bleed Procedural Halftone/Geometric Art & Essay Spread, 05 Data & Index Ledger, 06 Colophon & Print Spec). Users click directly into headlines, deck copy, captions, and pull-quotes to edit live; toggle Baseline Grid, Column Guides (6/8/12 col), Margin/Trim/Bleed Crop Marks, and Spine Shadow; switch per-spread layout compositions (Asymmetric Split, Full-Bleed Plate, 3-Column Swiss Essay, Pull-Quote Centerpiece); adjust modular typography scale, leading, tracking, and 4 archival paper & ink editions (Swiss Gallery White, Warm Newsprint Cream, Archival Charcoal, Terracotta Monograph); inspect live Typesetting Telemetry (characters-per-line measure check, ink coverage %, word count, read time); and export crisp multi-spread `@media print` PDF booklets, 2x high-DPI spread PNGs, or JSON layout definitions.

- Audience: Editorial designers, independent magazine publishers, creative directors, brand teams producing lookbooks, and typography enthusiasts.
- Goal: Showcase museum-level Swiss typographic discipline and tactile print craft while providing a genuinely useful interactive spread editor and print-ready exporter.
- Tone: Basel/Zurich print monograph prestige, surgical typographic precision, tactile paper and ink restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Bundle @fontsource/cormorant-garamond (400, 500, 600, 700, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Create 6 richly authored, cohesive editorial spreads in src/content.ts around the theme of architectural light, material acoustics, and industrial design craft (zero lorem ipsum, zero calendar dates — use issue numbers like '[ISSUE_NUM]' and folio numbers '01–12' only).
  - Render procedural print-grade editorial art plates inside the spreads using crisp Canvas2D/SVG compositions (architectural Bauhaus geometry, duotone stipple/halftone architectural shadow studies, acoustic wave grids, and botanical typographic engravings) that automatically adapt to the selected archival paper & ink colorway.
  - Implement live interactive spread controls: click-to-edit copy fields in the inspector (or inline), per-spread layout variant switcher (3 distinct editorial grids per spread), Typography Rhythm sliders (Display Scale, Body Size pt, Leading ratio, Column Gutter mm, Drop Cap toggle), Grid Overlay toggles (Baseline 8pt, 6/8/12 Columns, Print Trim & Bleed Marks, Spine Shadow), Undo/Redo, and localStorage persistence.
  - Implement true offline exports: (1) high-DPI 2x Canvas2D spread renderer exporting crisp .png of the active two-page spread, (2) dedicated @media print stylesheet rendering all 6 spreads cleanly one-spread-per-landscape-page with chrome hidden for direct Save-to-PDF, and (3) JSON issue save/load.
  - Respect prefers-reduced-motion and guarantee zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Publication title (default: "Folio Press"). Invented independent magazine or press title
- [ISSUE_TITLE] — Issue theme headline (default: "Spatial Craft"). Editorial theme for the loaded issue
- [ISSUE_NUM] — Issue number label (default: "NO. 09"). Non-date issue marker (no calendar dates)
- [CITY] — Publishing city (default: "Zurich"). City printed on masthead and colophon
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/editorial-magazine-layout-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/editorial-magazine-layout-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/editorial-magazine-layout-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
