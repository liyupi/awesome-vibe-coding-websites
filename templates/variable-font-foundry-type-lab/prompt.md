# Variable Font Foundry Type Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Swiss Variable Font Foundry & Parametric Bezier Glyph Anatomy Studio for [BRAND] showcasing '[TYPEFACE_NAME]' ('[SPECIMEN_WORD]', '[EDITION_TAG]'). Styled in Zurich archival cotton linen (`#F4F1EA`), carbon foundry ink (`#141413`), and Swiss vermilion (`#D9381E`) with an instant Dark Ink-Reverse switch, the workbench unites four deep typographic tools: (1) Bezier Glyph Anatomy Lab (a real mathematical SVG cubic-Bezier parametric outline engine covering 16+ iconic master glyphs — `A, B, E, G, H, K, M, O, Q, R, S, a, e, g, n, &` — that interpolate cleanly across Weight 100–900, Width 75–125, Optical Size 8–144, Slant -14°–0°, and Stroke Contrast 0–100, displaying live on-curve/off-curve anchor nodes, tangent handles, cap/x-height/ascender/descender/baseline guides, overshoot arcs, vertical stem width calipers in units-per-em, sidebearing boxes, and an animated axis-wave choreography player!), (2) Editorial Specimen Poster Composer (5 editable Swiss poster grids with click-to-edit headlines/deck/colophon, variable axes, tracking, leading, measure, and OpenType `liga`/`tnum`/`smcp`/`zero` switches), (3) Optical Waterfall & Micro-Readability Tester (96pt -> 10pt staircase with CPL measure telemetry and contrast/ink-trap preview), and (4) Interactive Optical Kerning Workbench (inspect and nudge 12 classic kerning pairs like `AV`, `To`, `Wa`, `LT`, `ry`, `Qu` using keyboard arrows with real em-unit delta readouts and live kerning table export). Full offline export of 2x PNG specimen poster, vector glyph blueprint `.svg`, CSS `font-variation-settings` + kerning JSON, and `@media print` A4 Foundry Specimen Sheet.

- Audience: Brand designers, typographers, art directors, design educators, and frontend engineers crafting editorial digital products.
- Goal: Deliver a breathtaking Zurich-monograph typography workbench where geometric Bezier craft, real parametric morphing, and Swiss editorial restraint shine on frame 1.
- Tone: Museum-grade Swiss modernist foundry monograph: architectural precision, tactile paper warmth, razor-sharp hairlines.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/instrument-serif (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (300, 400, 500, 600, 700), @fontsource/instrument-serif (400), @fontsource/inter (300, 400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (bezierGlyphs.ts with genuine multi-master parametric SVG path & control-point interpolation across 16+ characters, axisAnimator.ts for smooth 60fps variable axis breathing/choreography respecting prefers-reduced-motion, kerningEngine.ts), src/presets/ (specimens.ts with 5 curated Swiss editorial posters & 6 named axis instances like Hairline Extended, Display Heavy, Optical Micro, Italic Editorial), src/store/ (foundryStore.ts with 50-step undo/redo & localStorage), src/components/ (TopBar.tsx, AxisControlRail.tsx, GlyphAnatomyCanvas.tsx, PosterComposerView.tsx, WaterfallView.tsx, KerningWorkbenchView.tsx, TelemetryFooter.tsx), and src/exporters/ (exportSpecimen.ts).
  - In src/engine/bezierGlyphs.ts, compute genuine parametric cubic-Bezier contours (`M/L/C/Z`) with exact `(x, y)` on-curve anchors and `(cx1, cy1, cx2, cy2)` off-curve tangent handles for every character so toggling 'Anchors & Handles', 'Outline Wireframe', 'Metric Guides', 'Stem Calipers', and 'Sidebearings' renders authentic font-editor drafting precision with live UPM (1000 units-per-em) measurements.
  - Open directly onto the signature Bezier Glyph Anatomy Lab showcasing a monumental split-glyph study (e.g. giant `Rg` or `Aa` specimen) with vermilion metric hairlines, live cyan/vermilion Bezier tangent handles, stem caliper readout (`118 UPM`), and an adjacent crisp live specimen word banner so frame 1 looks like a Swiss design museum exhibit.
  - Implement full offline exports in src/exporters/exportSpecimen.ts: high-DPI 2x PNG poster/anatomy capture via clean Canvas2D rendering, standalone vector Glyph Blueprint `.svg`, CSS `font-variation-settings` + kerning pairs JSON, and clean `@media print` A4 Foundry Specimen Book.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 studio views, axis scrubbing, ink-reverse dark mode, kerning keyboard nudges, and exports with zero console errors.

## Variables
- [BRAND] — Foundry name (default: "Helvetia Foundry"). Invented Swiss type foundry name
- [TYPEFACE_NAME] — Featured typeface title (default: "Neue Grotesk Var"). Variable typeface display name
- [SPECIMEN_WORD] — Default specimen phrase (default: "KINETIC FORM"). Editable headline in specimen poster
- [EDITION_TAG] — Archival edition line (default: "SPECIMEN NO. 04 · ZURICH"). Monograph header tag (no calendar years)
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/variable-font-foundry-type-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/variable-font-foundry-type-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/variable-font-foundry-type-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
