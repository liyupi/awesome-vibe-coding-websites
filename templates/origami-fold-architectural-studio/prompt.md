# Origami Fold Architectural Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A geometric folded-surface architecture and acoustic origami-panel studio website for [BRAND] based at [STUDIO_ADDRESS]. Composed on pure faceted alabaster (#F8F8F6), warm limestone paper (#EEEEEA), soft celadon tint (#D8E2DC), shaded facet slate (#9FB0A6), and obsidian architectural ink (#1A1C1E), the site pairs crisp polygon light-and-shadow planes and mountain/valley crease notation with a live hero folded pavilion elevation, a centerpiece Interactive Canvas/SVG Miura-ori Origami Crease-Fold Angle & Directional Daylight Shadow Simulator (live 5°–78° rigid-folding canopy morphing via slider or direct canvas drag, Solar Azimuth & Elevation directional daylight controls, Miura-ori / Yoshimura Diamond / Waterbomb Acoustic tessellations, Alabaster / Celadon / Dual-Tone finishes, Mountain/Valley crease overlay, live structural stiffness & acoustic NRC telemetry, localStorage persistence, and offline PNG elevation export), 4 architectural pavilion & acoustic ceiling commission cards with custom faceted inline SVG elevations, a 3-part Origami Architectural design grammar section with click-to-copy swatches, and a subtle optional Web Audio paper-crease fold cue toggle.

- Audience: Folded-plate architects, acoustic interior panel studios, computational structural designers, minimalist architectural firms, and frontend engineers mastering directional polygon light-and-shadow geometry.
- Goal: Present a serene, museum-grade Origami Fold Architectural design style specimen where pure mathematical rigid-folding geometry and crisp directional daylight shading transform flat alabaster surfaces into living architectural form.
- Tone: Architectural, mathematically serene, tactile, and understated—grounded in rigid-fold kinematics, acoustic NRC precision, daylight geometry, and Japanese-Swiss architectural restraint with strictly zero calendar years.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: @tailwindcss/vite (MIT), lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build: { sourcemap: false }, and @tailwindcss/vite alongside @vitejs/plugin-react.
  - Import @fontsource/outfit (300, 400, 500, 600), @fontsource/inter (400, 500, 600), and @fontsource/ibm-plex-mono (400, 500) directly in src/main.tsx so every font bundles locally into dist/ with zero external CDN requests.
  - Build crisp faceted architectural surface styling in src/index.css: pure alabaster #F8F8F6 ground, subtle 1px hairline crease borders (#D4DBD7 / #1A1C1E), distinct mountain-fold (solid hairline) vs. valley-fold (fine dashed hairline) crease motif utilities, zero blurry glow shadows, and sharp faceted 0px–2px control geometry.
  - Implement src/components/MiuraOrigamiCanvas.tsx using HTML5 Canvas 2D (or precision projected SVG + Canvas export) to compute true 3D rigid-folding tessellation kinematics for three architectural patterns: (1) Miura-ori Rigid Canopy (analytical parallelogram fold equations contracting X/Y spans and elevating Z ridges smoothly from fold angle 5° to 78°), (2) Yoshimura Diamond Vault (curved triangular-pleat shell arch whose curvature deepens with fold angle), and (3) Waterbomb Acoustic Baffle (faceted hexagonal-star acoustic absorber array). Project every polygon facet in isometric/orthographic architectural perspective, painter-sort by depth, compute exact 3D facet surface normals dotted against the live directional daylight vector (Solar Azimuth 0°–360° and Solar Elevation 15°–80°) for crisp Lambertian alabaster/celadon light-and-shadow shading, project a crisp directional cast shadow onto the floor plane, draw optional color-coded Mountain (solid #1A1C1E) and Valley (dashed #5B7366) crease lines, support direct pointer drag on the canvas to scrub fold angle interactively, and provide an offline Export Elevation PNG button.
  - Implement src/lib/creaseAudio.ts using the Web Audio API to synthesize a delicate, tactile crisp-paper bone-folder crease sound (short high-passed paper-fiber rustle + gentle folded-cardstock snap) on fold preset clicks, tessellation swaps, and PNG exports—strictly initialized after user gesture and controlled by a visible top-bar Crease Audio On/Off switch.
  - Centralize all 4 architectural pavilion & acoustic ceiling commissions (complete with preset fold angle, solar azimuth/elevation, tessellation type, acoustic NRC rating, and structural brief—strictly zero calendar years), Origami design grammar essays, and faceted palette tokens in src/content.ts, persisting simulator state in localStorage.

## Variables
- [BRAND] — Fictional folded-surface architectural studio name (default: "Kamino Fold Architecture"). Fictional architectural practice specializing in folded-plate structures or acoustic origami panels.
- [TAGLINE] — Hero architectural thesis statement (default: "Geometric folded-plate canopies, Miura-ori acoustic ceilings, and daylight-carved architectural surfaces sculpted from planar sheets."). One serene, structural-architectural sentence beneath the headline.
- [STUDIO_ADDRESS] — Fictional architectural studio address (default: "Atelier 3 · Kitahama Paper Wharf · Osaka & Zurich"). Invented studio location address.
- [PRIMARY_CTA] — Primary header and hero button label (default: "Open Fold Simulator"). Smoothly scrolls to the interactive Miura-ori crease-fold daylight simulator.
- [CONTACT_EMAIL] — Fictional architectural studio commission email (default: "commissions@kamino-fold.example"). Use a fictional .example domain.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/origami-fold-architectural-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/origami-fold-architectural-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/origami-fold-architectural-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
