# 3D Packaging Mockup Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Commercial-grade parametric 3D packaging modeling and technical print dieline studio for [BRAND], a fictional packaging design workstation for D2C brands and print studios. Opens immediately above the fold at 1440x900 into a refined Dieter Rams x Swiss CAD workstation: a crisp 56px top bar (geometric folded-box SVG mark + [BRAND] wordmark, 3D Studio / 2D Dieline / Split View mode switcher, instant Export Studio PNG & Export Print Dieline SVG buttons, and Production Spec Sheet Drawer button with saved SKU count), an expansive central WebGL Three.js 3D studio stage occupying 65%+ of the canvas with floating bottom control dock (smooth 0%-100% Hinged Fold/Open articulation scrubber, 4 camera preset pills Hero 3/4 / Front / Top Flat-Lay / Detail, 4 lighting rig switches Alabaster Softbox / Architectural Sun / Obsidian Rim / CAD Wireframe, Auto-Turntable toggle, and live mm dimensions badge), and a structured right-hand Parametric Inspector Rail (1. Structure selector: Tuck-End Retail Carton / Rigid Magnetic Gift Box / Corrugated E-Commerce Mailer / Frosted Dropper Bottle & Carton + live Width/Depth/Height mm sliders; 2. Procedural PBR Substrate & Foil selector: Soft-Touch Charcoal, Cotton Rag Ivory, Natural Kraft, Mineral Sage, Cobalt Board + Brushed Brass, Rose Copper, Silver Chrome, or Blind Deboss metallic foil masks; 3. Live Brand Artwork Painter: editable Brand Title [SAMPLE_BRAND], Product Subtitle [SAMPLE_PRODUCT], Net Volume, 4 Swiss/editorial label layouts, accent color, and local FileReader logo upload repainting 1024x1024 3D face textures live; 4. Live Tiered Print Run Quote estimator for 250 / 1,000 / 5,000 / 10,000 units with Save Spec to Production Sheet persisted in localStorage). Switching to 2D Dieline or Split View reveals a live mathematically synchronized parametric SVG blueprint with solid cyan cut lines, dashed vermilion crease lines, 3mm bleed frame, glue-flap hatching, mm dimension callouts, and flat blank cm2 area — matching the exact downloaded vector .svg file. Below the main workstation sits a tight, practical 3-column Print Engineering & Production Tolerance reference strip and clean minimalist footer (zero years/dates, zero filler marketing fluff).

- Audience: Packaging designers, D2C skincare/coffee/hardware founders, creative agencies, print shops, and SaaS makers building interactive 3D product tools.
- Goal: Deliver an immediately usable, client-side 3D packaging mockup and technical dieline studio whose procedural Three.js kinematics, PBR foil realism, and working PNG/SVG exports feel like a flagship paid design tool.
- Tone: Exact, tactile, architectural, utilitarian-luxury — Swiss industrial drafting meets high-craft packaging studio.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Use Three.js OrbitControls and RoomEnvironment from three/examples/jsm/ (bundled cleanly, zero external HDRI or GLTF network fetches).
  - Enable preserveDrawingBuffer: true on WebGLRenderer so Export Studio PNG reliably outputs high-res crisp renders (including optional transparent background export mode).
  - Organize modularly: src/content.ts (brand defaults, presets, material definitions, pricing tiers), src/three/materials.ts (procedural CanvasTexture paperboard micro-grain bump/roughness + metallic foil stamping + live brand label painting), src/three/structures.ts (4 articulated parametric Three.js packaging structures with real hinged THREE.Group folding kinematics and LatheGeometry dropper bottle), src/dieline/generateDielineSvg.ts (parametric mm 2D SVG cut/crease/bleed blueprint generator shared by preview and .svg file export), and src/components/ (StudioViewport, DielinePreview, InspectorRail, SpecSheetDrawer).

## Variables
- [BRAND] — Studio application name (default: "Foldform"). Fictional 3D packaging modeling and dieline software name
- [SAMPLE_BRAND] — Default mockup package brand (default: "SOLSTICE LAB"). Fictional consumer brand printed live onto the 3D packaging box
- [SAMPLE_PRODUCT] — Default mockup product line (default: "Botanical Barrier Serum"). Fictional product subtitle painted live onto the 3D box and bottle label
- [SAMPLE_VOLUME] — Default net volume / spec line (default: "50 ML · 1.7 FL OZ"). Metric and imperial volume or edition line on the 3D package
- [STUDIO_EMAIL] — Production engineering desk email (default: "dieline@foldform.example"). Fictional packaging studio engineering contact email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-packaging-mockup-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-packaging-mockup-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-packaging-mockup-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
