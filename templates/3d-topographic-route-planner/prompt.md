# 3D Topographic Route Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A precision Swiss-cartography Three.js 3D topographic terrain and route planning workspace for [BRAND], pre-loaded with [ROUTE_NAME] across [REGION_TITLE] starting at [BASE_ELEVATION_M]. Set in crisp sunlit expedition paper paired with alpine pine, survey vermilion, and glacial blue accents, users orbit a procedural 3D displaced elevation massif rendered with dynamic contour lines, optional slope-steepness overlay, and real-time directional sun-angle shadows (Dawn → Alpine Noon → Golden Hour → Night Contour). Users can switch among 4 procedural mountain massifs, click the 3D terrain to append/undo waypoints draped cleanly onto the mesh, scrub the bottom SVG elevation profile to glide a live 3D beacon along the trail, view live distance/ascent/descent/steepest-grade/estimated-time telemetry, and export a high-DPI 3D route card PNG or valid GPX file offline.

- Audience: Trail runners, alpine hikers, cyclists, outdoor gear brands, mapping startups, and cartography enthusiasts.
- Goal: Deliver an extraordinary, immediately interactive 3D topographic instrument with authentic cartographic craft and genuine offline route-card + GPX utility.
- Tone: Swiss alpine cartography — crisp, authoritative, luminous, tactile, deeply engineered.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets always load reliably.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, and a crisp Canvas2D topographic fallback if WebGL is unavailable — zero console errors.
  - Generate deterministic multi-octave fractal elevation heightfields for 4 distinct regions in src/terrain.ts (Alpine Twin Peaks, Volcanic Caldera Ridge, Coastal Fjord Pass, High Desert Mesa) with sharp procedural contour-line + elevation-tint / slope-heatmap CanvasTextures draped onto high-density PlaneGeometry meshes framed on a clean cutaway geological base plinth.
  - Centralize brand variables, region metadata, curated default multi-waypoint routes, pace presets (Trail Run, Fast Hike, Alpine Trek), and solar presets in src/content.ts.
  - Implement both true offline high-DPI 3D Topographic Route Poster PNG export (combining the 3D terrain snapshot + elevation profile + route metrics header) and valid downloadable .gpx XML export.

## Variables
- [BRAND] — Mapping app brand (default: "CairnTopo"). Invented outdoor cartography brand name
- [ROUTE_NAME] — Default featured trail route (default: "Valora Alpine Traverse"). Pre-loaded multi-waypoint route title
- [REGION_TITLE] — Primary terrain massif name (default: "Valora Massif"). Featured mountain region label
- [BASE_ELEVATION_M] — Valley base elevation label (default: "1,180m"). Base trailhead altitude badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-topographic-route-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-topographic-route-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-topographic-route-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
