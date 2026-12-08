# Contemporary Art Exhibition Deck

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A 12-slide 16:9 interactive curatorial and cultural sponsorship deck for [BRAND] presenting the flagship monograph exhibition '[EXHIBITION_TITLE]' ([VENUE_CITY]). Sunlit white-cube museum Swiss aesthetic: gallery chalk white (#F8F7F4), poured terrazzo mist (#EBE9E3), carbon gallery ink (#121316), and electric international ultramarine (#1B36E8), anchored by 4 original Nano Banana museum photographs downloaded from https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/. 12 restrained museum-grade slides: (01) Exhibition Cover using art-hero-whitecube-sculpture.webp (fluted travertine monolith on right third, crisp Swiss display typography '[EXHIBITION_TITLE]' + [BRAND] on clean sunlit plaster left); (02) Curatorial Statement & Three Spatial Chapters (Weight, Surface, Chromatic Light); (03) Materiality & Tactile Relief Studies featuring art-plaster-relief-macro.webp + conservation light specs (50 lux / 3000K); (04) Chromatic Light Commission featuring art-cobalt-light-installation.webp in full-bleed dramatic framing with concise spatial caption; (05) Interactive Exhibition Floorplan & Spatial Zoning (GENUINELY INTERACTIVE: architectural SVG gallery plan with 5 clickable wings — Entry Atrium, Monolith Hall, Relief Corridor, Ultramarine Alcove, Reading Room — updating wing dimensions m2, featured works count, hourly visitor capacity, daylight control specs, and patron naming opportunity live); (06) Curatorial Process & Print Monograph Dummy featuring art-curatorial-table-maquette.webp + 240-page linen catalog breakdown; (07) Participating Voices & Symposium Program (invented international artists, architects, and essayists); (08) Projected Cultural Reach & Audience Profile (museum attendance, press impressions, student fellowships SVG charts); (09) Exhibition Production Timeline (Loan Agreements -> Crate Fabrication -> Rigging -> Vernissage, using Week/Phase milestones, zero calendar years); (10) Patron & Corporate Sponsorship Tiers (Lead Cultural Patron / Wing Underwriter / Symposium Partner — clean structured comparison matrix); (11) Exhibition Budget & Funding Progress (Curatorial, Conservation, Fabrication, Public Programs SVG donut); (12) Closing Private Preview & Patron Inquiry ([CONTACT_EMAIL]). Full deck controls: keyboard (Left/Right/Space/Home/End), touch swipe, subtle ultramarine bottom progress rail, G slide overview grid, N presenter notes + live timer, F fullscreen, and dedicated @media print 1-slide-per-page PDF stylesheet.

- Audience: Museum curators, contemporary gallery directors, biennial organizers, architecture foundations, and cultural development teams pitching exhibitions and patrons.
- Goal: Deliver an unmistakably prestigious white-cube museum curatorial deck combining architectural photography with an interactive spatial gallery floorplan and clean PDF export.
- Tone: Luminous, authoritative, culturally fluent — Kunsthalle monograph meets Swiss museum architecture.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/syne (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) in src/main.tsx.
  - Download all 4 museum photographs from https://media.vibefather.ai/assets/adb86e14-6a3d-4b21-ab87-278421ab51fb/ into public/images/ and reference via ./images/*.webp — never hotlink.
  - Author @media print CSS in src/index.css with @page { size: 16in 9in; margin: 0; } outputting exactly 1 clean 16:9 slide per page with controls hidden.
  - Centralize all 12 slides, 5 interactive floorplan wing specs, patron tiers, and presenter notes in src/content.ts.

## Variables
- [BRAND] — Museum or foundation name (default: "Kunsthalle Nord"). Fictional contemporary art institution name
- [EXHIBITION_TITLE] — Exhibition title (default: "Light, Stone & Silence"). Concise architectural exhibition title
- [VENUE_CITY] — Gallery city (default: "Basel · Pavilion West"). Exhibition city and wing label
- [CONTACT_EMAIL] — Patron relations email (default: "patrons@kunsthallenord.example"). Fictional development office email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/contemporary-art-exhibition-deck in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/contemporary-art-exhibition-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/contemporary-art-exhibition-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
