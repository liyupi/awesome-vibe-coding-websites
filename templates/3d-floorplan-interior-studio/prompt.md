# 3D Floorplan & Interior Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An architectural-grade dual-mode 2D CAD Floorplan & Three.js 3D Interior Walkthrough Studio for [BRAND] showcasing '[PROJECT_TITLE]' ([UNIT_SYSTEM], [CURRENCY]). Framed in warm architectural drafting paper, charcoal ink, brushed bronze, and sunlit timber accents, it lets users switch seamlessly between Split View (2D Plan + 3D Cutaway side-by-side on desktop), Full 3D Walkthrough, and Full 2D Blueprint Drafting. Users drag, snap, rotate, duplicate, and delete 24 procedural furniture & fixture items (sofas, dining tables, kitchen islands, beds, desks, shelving, rugs, indoor trees, pendant lamps, doors, windows), adjust wall/floor finishes across 4 curated material schemes (Nordic Oak, Milan Travertine, Kyoto Hinoki, Raw Concrete), scrub solar hour (07:00–20:00) to see real cast directional shadows sweep across the room, inspect live floor area and itemized BOM budget, and export crisp offline 2D SVG blueprints, 3D PNG renders, JSON project files, and printable spec sheets.

- Audience: Interior designers, residential architects, homeowners planning renovations, furniture retailers, and proptech product teams.
- Goal: Deliver a genuine CAD-meets-3D spatial workbench that feels like an architectural monograph tool on frame 1 while packing deep real-time editing, simulation, and export utility.
- Tone: Architectural clarity, calm drafting-table precision, warm tactile materiality, zero SaaS fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets work in any subpath.
  - Bundle @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Build a clean shared state engine (src/engine/floorplan.ts) supporting walls, rooms, openings, 24 furniture/fixture catalog definitions with exact width/depth/height/cost metadata, collision-aware snap grid (0.1m), multi-step Undo/Redo (50 steps), Metric/Imperial unit conversion, and localStorage persistence across 4 architectural room presets (Nordic Loft, Kyoto Timber Flat, Milan Courtyard Apartment, Open Studio Office).
  - Build a high-craft Three.js procedural 3D architectural renderer (src/engine/scene3d.ts) with extruded walls with cut window/door frames, procedural canvas PBR floor textures (herringbone oak, honed travertine, hinoki planks, troweled concrete), detailed multi-part procedural furniture meshes (cushioned sofas, slatted chairs, kitchen islands, pendant lights, leafy fiddle-leaf fig plants, woven rugs), dynamic directional sun light linked to solar hour/azimuth with PCFSoftShadowMap, smooth damped camera transitions between Isometric Cutaway, Eye-Level Interior, and Top Elevation views, and click-to-select syncing with 2D.
  - Build an interactive 2D SVG/Canvas architectural blueprint editor (src/components/Blueprint2D.tsx) with crisp architectural line weights, door swing arcs, window mullions, live millimeter/foot exterior dimension chains, drag/snap/rotate handles, zoom/pan, and toggleable grid.
  - Include true offline exports: (1) crisp standalone 2D architectural blueprint .svg download, (2) high-DPI Three.js 3D studio render .png download (preserveDrawingBuffer or on-demand render frame), (3) JSON project save/load, and (4) clean @media print architectural specification + BOM sheet.
  - Centralize [BRAND], [PROJECT_TITLE], [UNIT_SYSTEM], [CURRENCY], room presets, catalog items, and material palettes in src/content.ts. Respect prefers-reduced-motion and ensure zero console errors or horizontal overflow at 1440x900 and 390x844.

## Variables
- [BRAND] — Studio brand name (default: "Planform"). Invented architectural studio tool name
- [PROJECT_TITLE] — Default project name (default: "Nordic Sunlit Loft"). Initial loaded residential floorplan title
- [UNIT_SYSTEM] — Default unit label (default: "Metric (m / m²)"). Primary dimension system label
- [CURRENCY] — BOM currency code (default: "USD"). Currency for live interior material & furniture estimator
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-floorplan-interior-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-floorplan-interior-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-floorplan-interior-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
