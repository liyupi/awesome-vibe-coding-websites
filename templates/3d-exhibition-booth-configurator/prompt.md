# 3D Exhibition Booth Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A parametric Three.js 3D exhibition booth and trade-show stand designer for [BRAND] showcasing a modular booth for [EXHIBITOR_NAME] ('[WALL_TAGLINE]') in [CITY]. Set inside an architectural daylight exhibition hall accented with international cobalt, signal coral, and warm natural oak louvers, users switch booth footprints (3x3m Inline, 6x3m Linear, 6x6m Island, 4x4m Corner), toggle 7 modular 3D booth components (Backlit Brand Wall, Reception Demo Counter, Hanging Overhead Rig, Twin 4K Demo Kiosks, Lounge Seating Pod, Illuminated Product Plinth, Architectural Timber Louver Wall), edit the exhibitor headline & tagline live directly onto the glowing 3D tension fabric wall, swap floor finishes and brand accent colors, toggle Hall Ambient vs Dramatic Spotlight lighting + meter dimensions & visitor sightlines, review live itemized build/rental budget + electrical kW load, and export a 2400x1350 3D + 2D top-down floorplan & BOM PNG offline.

- Audience: Event marketers, B2B SaaS and hardware startups planning trade shows, exhibition fabrication studios, and spatial architects.
- Goal: Deliver an immediately legible, high-craft 3D exhibition planning studio with real spatial math, instant budget/kW transparency, and genuinely usable offline spec-sheet export.
- Tone: Architectural precision, Swiss exhibition clarity, warm tactile materials, executive-ready.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative asset URLs work cleanly in any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Initialize WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D floorplan fallback if WebGL fails — zero console errors.
  - Render the backlit tension-fabric brand wall graphics and hanging rig signage via live dynamic CanvasTexture updated in real time from [EXHIBITOR_NAME], [WALL_TAGLINE], and chosen brand accent color.
  - Centralize brand variables, footprint presets (3x3m, 6x3m, 6x6m, 4x4m), modular component pricing & kW electrical ratings, floor material presets, and camera angles in src/content.ts.
  - Implement offline 2400x1350 PNG spec-sheet export combining the captured 3D booth perspective, a crisp vector-drawn 2D top-down floor layout with meter grid & aisle clearance arrows, electrical kW summary, and itemized BOM table.

## Variables
- [BRAND] — Booth studio platform name (default: "Standform"). Invented exhibition configurator platform name
- [EXHIBITOR_NAME] — Exhibitor brand headline on 3D wall (default: "VERIDIAN LABS"). Bold brand mark rendered live on the 3D backlit wall
- [WALL_TAGLINE] — Booth wall subtitle (default: "Next-Gen Spatial Robotics · Booth 412"). Short secondary copy rendered on the 3D lightbox wall
- [CITY] — Exhibition fabrication city (default: "Frankfurt"). City credit on exported floorplan spec sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-exhibition-booth-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-exhibition-booth-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-exhibition-booth-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
