# Architectural Competition Concept Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Monolithic 12-slide 16:9 architectural design competition presentation by [FIRM_NAME] submitting [PROJECT_NAME] in [SITE_CITY] for an international museum jury. Grounded in raw travertine limestone (#F2EFE9), board-formed concrete tint (#DCD9D2), deep shadow slate (#17181A), patinated bronze (#9A7242), and technical elevation cyan (#2B5B6C) with Space Grotesk + DM Sans + JetBrains Mono drafting precision. Pairs four zero-text architectural photographs (./images/arch-cover-travertine-museum.webp, ./images/arch-scale-model-studio.webp, ./images/arch-concrete-atrium-light.webp, ./images/arch-material-palette-tray.webp) across 12 uncrowded 16:9 slides: (01) Competition Cover Plate (./images/arch-cover-travertine-museum.webp with calm left sky scrim framing [PROJECT_NAME], [FIRM_NAME], [SITE_CITY], and [GROSS_AREA]); (02) Urban Waterfront Context & Site Strategy (SVG coastal site diagram + circulation axes); (03) Concept Massing & Physical Model Study (./images/arch-scale-model-studio.webp + 3 sculptural massing moves); (04) Architectural Program Distribution (Exhibition 48% / Public Cloister 26% / Archive & Conservation 16% / Learning 10%); (05) Signature Interactive Slide — Solar Orientation & Program Massing FAR Explorer (toggle Massing Scheme: Cantilever Pavilion / Courtyard Cloister / Stepped Terraces, Season: Summer Solstice / Equinox / Winter Solstice, and Solar Hour slider 09:00–17:00 to live-render an SVG cross-section elevation with dynamic angled daylight sun-rays entering the clerestory, plus live Gross Floor Area sqm, FAR ratio, Public Plaza %, and Embodied Carbon kgCO2/m2); (06) Daylight Atrium & Gallery Sequence (./images/arch-concrete-atrium-light.webp + lux-control metrics); (07) Structural Engineering & Cantilever Span Diagram (SVG post-tensioned box-girder schematic); (08) Material & Tectonic Palette (./images/arch-material-palette-tray.webp — Roman Travertine, Low-Carbon Concrete, Patinated Bronze, White Oak, Fluted Glass); (09) Passive Climate & Coastal Resilience Performance; (10) Construction Phasing & Cost Estimate Breakdown (Phase I Substructure → Phase II Shell → Phase III Fit-Out, zero calendar years); (11) Design Principal & Engineering Consultants Roster; (12) Jury Dossier Closing & Studio Desk ([STUDIO_EMAIL]) with Print-to-PDF button. Complete presenter ergonomics: Arrow/Space/Home/End keys, touch swipe, bottom bronze progress line, G overview grid, N speaker notes + live timer, F fullscreen, and @media print 16:9 landscape PDF export.

- Audience: Architecture firms, urban designers, landscape studios, real estate developers, and exhibition designers pitching competition juries.
- Goal: Deliver a museum-grade competition keynote that fuses editorial architectural photography with an interactive daylight-and-massing section explorer juries can test live.
- Tone: Monolithic, lucid, measured, tectonic — international architectural competition monograph.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (400, 500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 4 generated architectural photographs into public/images/ and reference via ./images/<file>.
  - Centralize all 12 slides, solar massing parameters, and jury speaker notes in src/content.ts.
  - Include a dedicated @media print stylesheet rendering all 12 16:9 slides cleanly one per landscape page with presenter chrome hidden.

## Variables
- [FIRM_NAME] — Architecture practice name (default: "Kastner & Sol Architects"). Fictional international architecture studio name
- [PROJECT_NAME] — Competition proposal title (default: "Harbor Pavilion of Contemporary Art"). Fictional cultural building or museum competition title
- [SITE_CITY] — Competition site city (default: "Oslo Waterfront · Parcel 04"). Fictional site location displayed on cover
- [GROSS_AREA] — Gross floor area spec (default: "14,800 m² GFA · FAR 1.42"). Architectural scale summary metric
- [STUDIO_EMAIL] — Competition desk email (default: "competitions@kastnersol.example"). Fictional studio email on closing slide
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/architectural-competition-concept-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/architectural-competition-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/architectural-competition-concept-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
