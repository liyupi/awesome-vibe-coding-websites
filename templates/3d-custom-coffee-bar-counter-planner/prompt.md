# 3D Custom Coffee Bar Counter Planner

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An interactive Three.js 3D specialty coffee shop counter and commercial espresso bar layout configurator for a fictional bespoke hospitality millwork studio ([BRAND]). Visitors orbit a sunlit architectural 3D bar, customize counter footprint, stone/wood/steel materials via procedural PBR textures, dual-group espresso machine finish, grinder/knockbox and curved pastry vitrine placement, and overhead pendant lighting warmth while inspecting a live synchronized 2D blueprint, barista workflow ergonomics, and an itemized commercial quote builder.

- Audience: Specialty coffee founders, hospitality interior architects, commercial millwork fabricators, and cafe equipment consultants planning build-outs.
- Goal: Provide an authoritative, immediately interactive 3D coffee bar planning studio paired with real barista workflow metrics and an itemized specification quote builder that works smoothly on desktop and mobile with zero external assets.
- Tone: Warm architectural studio editorial meets tactile industrial precision: sunlit travertine paper, cast-iron graphite typography, burnished copper drafting accents, and calm mechanical craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so static hosting resolves all paths relatively and emits zero source maps.
  - Import @fontsource/fraunces (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 400, 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500, 600) locally in src/main.tsx.
  - Keep all studio copy, fictional equipment models, material specs, pricing tables, camera presets, and showroom details in a single src/content.ts file.
  - Build a modular Three.js WebGL scene controller in src/scene/CoffeeBarScene.ts using Three.js OrbitControls, RoomEnvironment (via PMREMGenerator for crisp metallic/glass reflections with zero external HDRIs), PCFSoftShadowMap lighting, and smooth lerp transitions for camera presets and equipment swaps.
  - Generate tileable procedural PBR albedo, bump, and roughness textures (Honed Travertine stone veining, Fluted Smoked Walnut slats, Brushed 304 Stainless Steel grain, Warm Mineral Terrazzo aggregate, and Polished Studio Concrete floor) via offscreen HTML5 Canvas in src/scene/proceduralTextures.ts so zero external image or model files are requested.
  - Include a clean @media print specification stylesheet so clicking 'Print Spec Sheet' outputs an architectural commercial quote document with navigation chrome hidden.

## Variables
- [BRAND] — Architectural millwork studio name (default: "CremaForm Studio"). Fictional hospitality millwork and coffee bar architecture brand name.
- [STUDIO_TAGLINE] — Editorial studio positioning line (default: "Bespoke Commercial Espresso Architecture"). Concise architectural descriptor placed in the header subtitle and spec sheet cover.
- [SHOWROOM_CITY] — Fabrication showroom city (default: "Portland, Oregon"). City and region shown for the fabrication workshop and showroom footer.
- [BASE_CURRENCY] — Quote currency code (default: "USD"). Three-letter currency code (USD, EUR, GBP) formatted across itemized commercial quote figures.
- [LEAD_TIME] — Standard fabrication lead time (default: "6–8 Weeks Fabricated"). Short production turnaround badge shown on the quote builder and material dossier.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-custom-coffee-bar-counter-planner in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-custom-coffee-bar-counter-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-coffee-bar-counter-planner · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
