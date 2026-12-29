# 3D Limited Sneaker Customizer Drop Store

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A high-conversion 3D interactive limited-edition athletic footwear customizer and flagship drop storefront for [BRAND] featuring [MODEL_NAME], an original sculpted runner silhouette with zero real-world brand trademarks. Centers on an interactive raycastable Three.js 3D turntable sneaker where shoppers click five sculpted panels (Midsole Cushion, Upper Mesh, Heel Cage, Lace Loops, Outsole Tread) to customize colors and procedural PBR materials live, switch three studio lighting rigs, inspect dynamic weight and energy-return telemetry, load runway lookbook presets, pick US/EU/CM sizes, and complete a local limited-drop reservation in an ultra-responsive slide-over checkout drawer.

- Audience: Footwear collectors, streetwear enthusiasts, industrial design fans, and e-commerce shoppers evaluating bespoke limited-run technical sneakers.
- Goal: Turn product exploration into tactile creative ownership through instant 3D panel customization and scarcity-driven drop conversion.
- Tone: Sharp, kinetic, gallery-grade technical streetwear—confident condensed runway headlines paired with authentic biomechanical engineering telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so every static asset resolves reliably via relative paths without emitting source maps.
  - Import @fontsource/barlow-condensed (600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx and map them in tailwind.config.js to font-display, font-sans, and font-mono.
  - Build the original sculpted performance runner entirely from procedural Three.js geometry (ExtrudeGeometry curved rocker midsole, anatomical layered upper shell, exoskeleton heel cage, articulated lace loops and tube laces, geometric blade outsole lugs) with Raycaster click/hover selection per zone and ZERO recognizable commercial sneaker logos or silhouettes.
  - Generate procedural HTML5 CanvasTexture bump and roughness maps locally in src/three/textures.ts for Matte Micro-Suede, Engineered Breathable Knit, Woven Carbon Plate, and Ripstop Tactical Mesh, and synthesize studio reflections via three/examples/jsm/environments/RoomEnvironment.js and PMREMGenerator with zero external HDRI or texture URLs.
  - Centralize all brand identity, model copy, 5 customizable zones, color swatches, PBR material specs with weight/stiffness deltas, 4 curated runway presets, biomechanics hotspots, size availability, and drop pass details in one typed src/content.ts module driven by the template variables.
  - Use only relative drop countdown timers (e.g., 03:42:18 remaining) and batch edition codes (EDITION 01 · 142 / 500 PAIRS) rather than calendar dates or copyright years anywhere in the UI.
  - Respect prefers-reduced-motion by disabling continuous turntable idle spin and snapping camera angle transitions cleanly while keeping pointer-drag orbit, 3D raycast clicking, lighting switches, and drawer controls fully interactive.

## Variables
- [BRAND] — Footwear design lab name (default: "Kinetix Lab"). Fictional technical footwear studio displayed in the header, hero, and drop pass.
- [MODEL_NAME] — Limited sneaker silhouette (default: "Kinetix Velo-01"). Original sculpted sneaker model name used across customizer headings and specs.
- [DROP_LABEL] — Limited drop edition badge (default: "DROP 01 · ARCHIVE STUDIO EDITION"). Uppercase drop series indicator displayed above the configurator.
- [BASE_PRICE] — Base retail price (default: "$280"). Starting price for a bespoke pair before optional carbon material upgrades.
- [STUDIO_ADDRESS] — Lab workshop address (default: "204 Mercer Prototype Hall, Brooklyn, NY"). Fictional footwear workshop street address displayed in the obsidian footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-limited-sneaker-customizer-drop-store in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-limited-sneaker-customizer-drop-store?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-limited-sneaker-customizer-drop-store · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
