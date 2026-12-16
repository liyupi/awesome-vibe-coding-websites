# 3D Home Cinema Acoustics Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an architectural-luxury Three.js 3D Home Cinema & Acoustic Room Planner for [BRAND] preloaded with '[ROOM_NAME]' ('[ARRAY_SPEC]', [CURRENCY]). Framed in warm screening-room obsidian (`#121110`), acoustic walnut timber (`#8A5A36`), brushed brass accents (`#C89B54`), acoustic cyan dispersion cones (`#38BDF8`), and warm gold sightline beams (`#F59E0B`), it merges an ultra-detailed Three.js cutaway screening room with authentic acoustic physics: (1) Parametric 3D Architectural Screening Room — resize Room Length (`4.5–9.0m`), Width (`3.6–6.8m`), Height (`2.5–4.0m`), Screen Diagonal (`110–180 in`, `16:9` vs `2.39:1` Scope), and Seating Rows (`1–2` tiers on illuminated step risers with plush leather recliners); toggle Side/Ceiling Cutaway, 3 Lighting Moods (`Architectural Inspection`, `Pre-Show Warm Brass`, `Reference Cinema Dark`), and 4 Finish Schemes (Smoked Walnut & Charcoal Velvet, Nordic Oak & Slate Wool, Obsidian Acoustic Slat & Terracotta, Concrete Loft & Saddle Leather); (2) 3D Acoustic & Optical Ray Visualization — switch `5.1.2`, `7.1.4`, and `9.2.6` speaker arrays (tower LCR behind/beside screen, dual/quad subwoofers, surround/rear dipole monitors, ceiling height channels) with toggleable **Translucent 3D Speaker Coverage Cones**, **First-Reflection Wall Bounce Rays**, and **SMPTE 36°–45° Horizontal & Vertical Viewing Sightlines** from the sweet-spot reference seat; (3) Real-Time Acoustic Physics Engine — genuine Sabine & Eyring **6-Band RT60 Reverb Time Chart (`125Hz, 250Hz, 500Hz, 1kHz, 2kHz, 4kHz`)** with shaded `0.25–0.40s` target cinema corridor, **Bolt Area Room-Ratio & Axial Standing-Wave Mode Plot (`30–180Hz`)**, and live **Acoustic Treatment Controls** (Wall Absorption Panels %, Corner Bass Traps 0–4, Ceiling Cloud Diffusers, Acoustic Carpet) that visibly populate the 3D walls/corners AND pull the live RT60 curve right into target!; (4) 4 Complete Room Presets (Reference Walnut 7.1.4, Compact Apartment 5.1.2, Estate 9.2.6 Dual-Row Screening Room, Mastering Audio Suite), synchronized 2D Overhead & Side-Elevation Sightline CAD view, itemized AV & Acoustic Millwork BOM, 50-step Undo/Redo, and offline exports (2x Studio PNG, 2D Acoustic Plan SVG, JSON, and `@media print` Integrator Spec PDF).

- Audience: Custom home-cinema AV integrators, residential architects, interior designers, audiophiles, and acoustic consultants.
- Goal: Combine warm luxury architectural craft with unmistakable live 3D acoustic cone/sightline visualizations and genuine RT60 physics.
- Tone: Luxury private screening atelier meets Swiss electro-acoustic engineering: tactile warmth, glowing precision beams, zero tacky neon.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (roomModel.ts, acousticsMath.ts implementing genuine 6-band Sabine/Eyring RT60 using real material absorption coefficients for walnut diffuser, fiberglass absorber, velvet, carpet, drywall, plus axial room modes `f = (c/2)*n/L` & SMPTE horizontal/vertical viewing angles + rear-row riser clearance check, materialsPbr.ts procedural ribbed walnut acoustic slats, dark bouclé velvet & woven cinema carpet CanvasTextures, scene3d.ts Three.js cutaway room, sculpted leather recliners on LED-trimmed step risers, glowing architectural cinema screen artwork, detailed tower/height speakers, translucent additive speaker dispersion cones, glowing reflection rays & camera presets), src/presets/ (rooms.ts with 4 full screening suites), src/store/ (cinemaStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, AcousticBlueprint2D.tsx, AcousticsInspector.tsx, Rt60ModalCharts.tsx, BomSpecView.tsx), and src/exporters/ (exportCinema.ts).
  - Open in warm Pre-Show Architectural Lighting with the front-right wall cleanly cut away, showing glowing architectural cove lighting, walnut acoustic slats, leather seating tiers, illuminated cinema screen, and subtle translucent cyan speaker dispersion cones + amber sightline rays so frame 1 looks extraordinarily rich and legible.
  - Implement full offline exports: 2x Studio Render PNG, 2D Acoustic Plan & Sightline Elevation `.svg`, JSON project save/load, and `@media print` AV & Acoustic Integrator Proposal PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 presets, 5.1.2/7.1.4/9.2.6 switching, Acoustic Treatment toggles updating RT60 live, Cutaway/Lighting moods, and exports with zero console errors.

## Variables
- [BRAND] — Cinema studio brand (default: "Auralis Cinema"). Invented luxury AV architecture brand
- [ROOM_NAME] — Default room title (default: "Walnut Screening Suite"). Initial screening room preset name
- [ARRAY_SPEC] — Speaker configuration badge (default: "7.1.4 Overhead Array"). Active surround channel layout
- [CURRENCY] — AV BOM currency (default: "USD"). Currency code for integrator BOM estimate
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-home-cinema-acoustics-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-home-cinema-acoustics-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-home-cinema-acoustics-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
