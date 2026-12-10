# 3D Bespoke Fragrance Scent Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A velvet-luxury Three.js 3D bespoke fragrance studio for [BRAND] in [CITY], pre-composed with '[EDITION_NAME]' ([BATCH_CODE]). Staged in deep aubergine-obsidian illuminated by warm smoked-amber rim light and botanical rose-copper accents, a sculpted procedural 3D fluted glass perfume flacon with a knurled solid brass cap and shimmering internal perfume liquid sits center-stage surrounded by subtle rising mist motes. Visitors compose their bespoke formula by choosing Top, Heart, and Base botanical notes and intensity weights on an interactive 3-tier Olfactory Pyramid—watching the 3D liquid hue, refraction glow, and a live 5-axis SVG Scent Radar (Woody, Citrus, Floral, Smoky, Fresh) morph smoothly in real time—customize the engraved parchment bottle label live onto the 3D flacon via CanvasTexture, toggle concentration (Eau de Toilette / Eau de Parfum / Extrait 30%) and bottle size (50ml / 100ml) with live luxury gift-box pricing, and export an offline 2x Bespoke Formula Card PNG.

- Audience: Luxury fragrance houses, bespoke cosmetics DTC brands, beauty e-commerce studios, and experiential product designers.
- Goal: Evoke haute-parfumerie sensuality and tactile glass-and-brass material realism while offering genuine interactive customization and shareable offline formula cards.
- Tone: Ceremonial, hushed luxury, botanical precision, warm editorial refinement.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative paths always resolve cleanly.
  - Import @fontsource/cormorant-garamond (500, 600, 700), @fontsource/inter (400, 500), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, PCFSoftShadowMap, ACESFilmicToneMapping, and a crisp Canvas2D glass flacon fallback if WebGL fails — zero console errors.
  - Model a refined procedural 3D fluted glass flacon (heavy thick glass base, vertical architectural fluting, MeshPhysicalMaterial transmission/clearcoat highlights, separate internal tinted perfume liquid volume with meniscus rim, metallic atomizer collar, slender dip tube, and knurled heavy brushed-brass magnetic cap) plus a live crisp parchment front bottle label rendered via CanvasTexture displaying [BRAND], custom [EDITION_NAME], concentration, and [CITY].
  - Centralize brand variables, 4 curated Master Perfumer Preset Formulas, 12 botanical ingredients (4 Top, 4 Heart, 4 Base) with hex tint contributions and 5-axis olfactory vectors, concentration/volume pricing, and gift-box options in src/content.ts.
  - Implement offline 2x high-DPI Bespoke Formula & 3D Flacon Card PNG export combining the captured 3D flacon render, olfactory pyramid notes list, 5-axis radar chart, and custom batch stamp.

## Variables
- [BRAND] — Perfumery maison name (default: "Maison Vesper"). Invented luxury fragrance house name
- [EDITION_NAME] — Default bespoke scent title (default: "Oud & Bergamot"). Custom fragrance name printed live on the 3D glass bottle label
- [BATCH_CODE] — Bottle batch inscription (default: "NO. 07 · EXTRAIT"). Short engraved sub-line on the bottle label
- [CITY] — Atelier city credit (default: "Grasse"). Perfumery atelier city on bottle label and formula card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-bespoke-fragrance-scent-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-bespoke-fragrance-scent-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-fragrance-scent-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
