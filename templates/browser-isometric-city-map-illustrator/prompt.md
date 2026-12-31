# Browser Isometric City Map Illustrator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a tactile, designer-favorite zero-backend browser isometric neighborhood and campus map illustrator with an editorial risograph print studio aesthetic. The app opens immediately onto an interactive 12x12 axonometric SVG drafting stage preloaded with three charming illustrated districts (starting on [DEFAULT_DISTRICT_NAME]), sixteen vector architectural tiles with 4-way rotation, custom numbered map callout pins, five instant editorial print palettes, grid/shadow/pin toggles, undo/redo history, localStorage persistence, and true offline crisp SVG plus 2x and 4K PNG map export.

- Audience: Brand designers, editorial illustrators, real-estate and hospitality teams, campus wayfinding directors, zine makers, and indie developers who need stylized architectural neighborhood maps.
- Goal: Deliver an immediately enchanting, print-worthy isometric map canvas on first load while letting visitors place, rotate, recolor, annotate, and export high-resolution vector and raster illustrated maps with zero sign-up or backend.
- Tone: Tactile, architectural, editorial, playful, and precision-crafted like an independent risograph cartography studio.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build.sourcemap: false so the static output runs cleanly from any subpath without source maps.
  - Import @fontsource/fraunces (weights 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) in src/main.tsx so all fonts are 100% self-hosted with zero external CDN requests.
  - Centralize all brand variables, editorial print palette tokens, 16 isometric tile definitions, 3 preloaded 12x12 district tile maps, default callout pins, and UI labels inside one clean src/content.ts file.
  - Implement pure deterministic 2:1 axonometric projection helpers (gridToIso, isoToGrid, painter sort by col + row) in src/lib/iso.ts and crisp modular SVG architectural tile renderers in src/components/IsoTileArt.tsx.
  - Implement self-contained offline SVG serialization and offscreen HTML5 Canvas 2x (2400x1600) and 4K (3840x2560) PNG rasterization in src/lib/exportMap.ts using only inline SVG styles and code-drawn graphics so canvas export never taints.
  - Implement subtle, zero-file procedural Web Audio tactile clicks (stamp thud, rotation tick, palette chime, erase brush) in src/lib/sound.ts that only initialize after a user gesture and honor a visible top-bar mute toggle.
  - Persist map edits, callout pins, active palette, cartouche metadata, and visual layer toggles to localStorage with safe JSON parsing and per-district reset support.
  - Respect prefers-reduced-motion across all hover lift, canal shimmer, pin bounce, and drawer transitions.

## Variables
- [BRAND] — Studio brand name (default: "IsoAtlas Studio"). Fictional editorial cartography studio name displayed in the top bar and exported map imprint.
- [STUDIO_SUBTITLE] — Studio tagline (default: "Editorial Isometric Map Illustrator"). Short studio subtitle shown beneath the brand mark or inside the export sheet.
- [DEFAULT_DISTRICT_NAME] — Default district title (default: "Waterfront Arts Quarter"). Title of the primary preloaded neighborhood map displayed in the cartouche on initial load.
- [DEFAULT_DISTRICT_TAG] — Cartouche sheet subtitle (default: "ILLUSTRATED DISTRICT · PLATE 01"). Short uppercase editorial plate label displayed above or below the district map title (never include calendar years).
- [SCALE_NOTE] — Map scale bar caption (default: "1 TILE ≈ 50M · AXONOMETRIC 2:1"). Short scale and projection caption printed on the map legend cartouche.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/browser-isometric-city-map-illustrator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/browser-isometric-city-map-illustrator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/browser-isometric-city-map-illustrator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
