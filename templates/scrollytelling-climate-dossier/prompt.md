# Scrollytelling Climate Dossier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive scrollytelling longform data journalism and documentary essay website for [BRAND] presenting [DOSSIER_TITLE], an editorial investigation into global ocean currents, alpine glacier telemetry, and regional clean-grid transitions. Combines a warm newsprint stone broadsheet frontispiece, a 6-chapter sticky vector map and synchronized multi-layer telemetry stage, highlighted editorial pull quotes, an interactive Baseline vs Accelerated Shift split-curtain comparison slider, a filterable regional energy breakdown explorer, a slide-over source methodology drawer with local CSV export, and a local reader dispatch signup.

- Audience: Data journalists, policy researchers, climate scientists, editorial design directors, and engaged readers seeking interactive longform explanatory journalism.
- Goal: Guide readers seamlessly through complex multi-variable earth-system data using scroll-synchronized cartography, tactile before/after comparisons, and transparent methodology notes.
- Tone: Authoritative, calm, museum-grade investigative print journalism—rigorous, legible, deeply structured, and entirely free of sensationalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/newsreader (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so every static asset resolves reliably via relative paths with no source maps emitted.
  - Import @fontsource/newsreader (400, 500, 600, 700, 400-italic, 500-italic), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx and map them in tailwind.config.js to font-serif, font-sans, and font-mono.
  - Never place overflow: hidden or overflow-x: hidden on html, body, #root, or any ancestor wrapping position: sticky containers; use overflow-x: clip only on the outermost page container and align-items: start on scrollytelling grids so the sticky map and telemetry stage stay reliably pinned throughout all 6 chapters on desktop and mobile.
  - Centralize all publication branding, 6 chapter essays, pull quotes, vector map layer definitions, comparative period telemetry arrays, regional energy figures, and methodology notes in one typed src/content.ts module driven by the template variables.
  - Author all world continental outlines, ocean current paths, topographic glacier contours, isotherm bands, and multi-layer telemetry charts locally in clean vector SVG and Canvas React components with zero remote tile servers, GeoJSON fetches, or external APIs.
  - Use exclusively comparative scientific period labels (such as Baseline Period, Phase I through Phase IV, Decade 0 to Decade +4, or relative thermal deltas like +1.4°C) rather than calendar publication dates or copyright years anywhere in the UI.
  - Respect prefers-reduced-motion by disabling continuous current-flow dash animation and switching viewBox camera transitions to crisp instant snaps while preserving full click, drag, filter, and scroll-step functionality.

## Variables
- [BRAND] — Publication masthead name (default: "Meridian Atlas"). Fictional investigative newsroom or data journalism publication title.
- [DOSSIER_TITLE] — Longform essay headline (default: "The Great Thermal Shift"). Main display headline displayed on the broadsheet frontispiece.
- [SUBTITLE] — Editorial deck summary (default: "Tracking deep ocean currents, alpine cryosphere mass, and continental clean-grid acceleration across four comparative telemetry phases."). Two-line editorial sub-headline beneath the title.
- [BYLINE] — Correspondent byline (default: "By Clara Lindholm & Mateo Okafor · Hydrographic & Energy Desk"). Fictional reporters and investigative desk credit.
- [DESK_CITY] — Editorial bureaus (default: "Geneva & Reykjavik Desks"). Fictional newsroom bureau cities displayed in the masthead footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/scrollytelling-climate-dossier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/scrollytelling-climate-dossier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/scrollytelling-climate-dossier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
