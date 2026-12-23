# 3D Brutalist Art Museum Curator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a meditative, museum-grade **Three.js 3D Poured-Concrete Architectural Art Museum & Interactive Curation Studio** ('[MUSEUM_NAME]') hosting exhibition '[EXHIBITION_TITLE]' ('[GALLERY_WING]', '[CURATOR_CREDIT]'). Palette balances monolithic architectural restraint with warm natural sunlight (`#DCD9D2` sunlit architectural concrete, `#8E8C86` shadow concrete recess, `#1B1C1E` obsidian structural slate & HUD, `#F5C77A` golden skylight sunbeam, `#C85A32` terracotta gallery accent, `#F6F4EF` linen exhibition placard). Architect 24+ modular TypeScript files: (1) **Monolithic Concrete Gallery Architecture** — procedurally textured poured architectural concrete walls with signature formwork seam grids & tie-rod cone holes, dramatic angled overhead concrete roof skylight slot, recessed shallow reflecting water pool with gentle caustic shimmer, polished terrazzo floor, sculptural wooden gallery bench, and central stone plinth; (2) **Real-Time Solar Arc & Volumetric Light Shafts** — interactive `Sun Angle` slider (`Morning` -> `Noon` -> `Golden Hour` -> `Blue Dusk`) driving crisp Three.js directional shadows + translucent volumetric dust-mote sunbeams pouring diagonally through the concrete ceiling slot; (3) **Live Exhibition Curation Studio** — click `Curate Hall` to swap 6 procedural gallery-grade modernist Canvas2D artworks across the main exhibition walls (with real gold/black frames and subtle wall plaques), switch central plinth sculpture (`Travertine Arch`, `Obsidian Monolith`, `Brushed Bronze Torus`, `Refractive Glass Prism`), and tune track spotlight warmth (`2700K–5600K`); (4) **5 Architectural Cameras & Ambient Space Audio** — `Skylight Nave Hero`, `Reflecting Pool Low`, `Sculpture Macro`, `Exhibition Wall`, `Concrete Mezzanine`, plus gentle architectural resonant ambience Web Audio; and (5) **20s 60fps Architectural Light-Tour `.webm` & 2x Exhibition Poster PNG Export**!

- Audience: Architects, gallery curators, spatial designers, and visual storytellers showcasing architectural lighting and exhibition staging.
- Goal: Deliver an awe-inspiring architectural photograph look in live 3D on the very first frame, with tangible sunlight beams slicing across poured concrete.
- Tone: Poetic brutalist serenity: quiet concrete geometry, dramatic diagonal daylight, calm water reflection, and Swiss exhibition typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/cormorant-garamond (500, 600), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/museum/ (concreteTextures.ts procedural Canvas2D formwork-seam & tie-rod concrete normal/roughness/albedo maps + terrazzo floor texture, galleryArchitecture.ts monumental concrete hall, skylight ceiling slot, reflecting pool & bench, artworkGenerator.ts 6 distinct high-res procedural modernist exhibition canvases + wall frames, sculptures.ts 4 swap-able centerpiece sculptures, lightShafts.ts volumetric diagonal sunbeams + dust motes + live directional shadow sun arc, museumEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 cameras & 20s tour reel), src/audio/ (galleryAcoustics.ts subtle resonant ambient room tone & muted chime), src/exporters/ (exportTour.ts 20s 60fps WebM + 2x Exhibition Poster PNG), and src/components/ (MuseumTopBar.tsx, GalleryViewport.tsx, SunCurateDock.tsx, CurateDrawer.tsx).
  - Open immediately in 'Skylight Nave Hero' at dramatic Golden Afternoon sun angle (diagonal golden light shafts slicing across tie-rod concrete walls, reflecting pool, framed modernist canvas, and central Travertine Arch).
  - Include an illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [MUSEUM_NAME] — Museum pavilion name (default: "Pavilion K"). Invented brutalist concrete art museum
- [EXHIBITION_TITLE] — Current exhibition title (default: "LIGHT & MASS"). Title displayed on gallery wall placard and poster export
- [CURATOR_CREDIT] — Curator credit line (default: "Curated by Hana Sato"). Fictional curator attribution
- [GALLERY_WING] — Hall name (default: "West Skylight Nave"). Architectural wing label
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-brutalist-art-museum-curator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-brutalist-art-museum-curator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-brutalist-art-museum-curator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
