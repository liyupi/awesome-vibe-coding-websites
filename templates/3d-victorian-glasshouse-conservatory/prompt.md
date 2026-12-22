# 3D Victorian Glasshouse Conservatory

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous, museum-grade **3D Victorian Glasshouse Conservatory & Botanical Specimen Studio** (`[CONSERVATORY_NAME]`) dedicated to `[RECIPIENT]` with note `[BOTANICAL_NOTE]`. Daylight-first editorial palette: warm greenhouse ivory-limewash (`#F4F1EA`), verdigris wrought-iron sage (`#27493B`), terracotta clay (`#B86342`), sunlit mist gold (`#E6C57A`), deep botanical ink (`#192822`), and translucent glass aqua (`#CFE2DF`). Architect 24+ modular TypeScript files: (1) **Full-Viewport Three.js 3D Ribbed-Glass Victorian Atrium** — gracefully arched white-enamel iron ribs and mullions with translucent glass skylight panes, volumetric diagonal sunbeam shafts, herringbone terracotta tile floor, carved limestone octagonal fountain with animated concentric water ripples, cedar potting bench with brass watering can & clay pots, and rich procedural 3D botanicals (fenestrated Monstera deliciosa leaves, arching Boston & maidenhair ferns, graceful Phalaenopsis white orchids on bamboo stakes, citrus tree with miniature oranges); (2) **Live Climate & Mist Engine** — switch 4 lighting/weather states (`Sunlit Morning`, `Misty Rain`, `Golden Dusk`, `Moonlit Frost`), press `Mist Glasshouse!` to burst fine drifting humidity plumes around the ferns & orchids, adjust `Glass Rain` and `Sunbeam Warmth` sliders, and glide smoothly across 4 cameras (`Atrium Hero`, `Orchid Bench`, `Glass Vault`, `Fountain Macro`); (3) **Interactive Specimen Taxonomy Pins** — click any of 5 botanical specimens to smoothly focus and inspect a crisp editorial herbarium card (Latin name, origin, humidity & light care); (4) **Procedural Rain-on-Glass, Fountain Trickle, Mist Hiss & Distant Birdsong Web Audio + `#gift=` Herbarium Link + 2x Specimen Plate PNG & 20s Film `.webm` Export**.

- Audience: Architects, interior & landscape designers, plant lovers, and creators looking for a serene daylight 3D showpiece.
- Goal: Deliver the hushed warmth, dappled light, and tactile botanical richness of a historic Victorian conservatory.
- Tone: Daylight museum herbarium: airy ivory glass, deep botanical emerald, warm terracotta, and refined serif typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and split three into its own manualChunk.
  - Bundle local OFL @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Architect 24+ TypeScript modules across src/conservatory/ (scene.ts, ironDome.ts, botanicals.ts, fountain.ts, pottingBench.ts, climateFx.ts, proceduralTextures.ts, cameras.ts, specimens.ts), src/audio/ (conservatoryAudio.ts procedural rain/fountain/mist/birdsong + MediaStreamDestination), src/store/ (glasshouseStore.ts with #gift= URL codec), src/exporters/ (exportHerbarium.ts 2x Specimen Plate PNG + 20s WebM), and src/components/ (ConservatoryHeader.tsx, ClimateDock.tsx, SpecimenCard.tsx, DedicationModal.tsx, ExportModal.tsx).
  - Always initialize standard Three.js WebGLRenderer cleanly (never refuse WebGL2 on failIfMajorPerformanceCaveat or software renderer probes); cap pixelRatio to Math.min(window.devicePixelRatio, 1.5).

## Variables
- [CONSERVATORY_NAME] — Conservatory name (default: "Kensington Glasshouse No. 4"). Engraved on header and botanical specimen plate
- [RECIPIENT] — Dedication recipient (default: "Clara"). Recipient on the brass plaque & herbarium plate
- [BOTANICAL_NOTE] — Herbarium note (default: "Quiet light, warm rain, and green leaves in every season."). Note printed on the exported botanical plate
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-victorian-glasshouse-conservatory in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-victorian-glasshouse-conservatory?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-victorian-glasshouse-conservatory · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
