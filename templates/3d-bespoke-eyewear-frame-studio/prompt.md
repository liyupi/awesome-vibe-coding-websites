# 3D Bespoke Eyewear Frame Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Luxury 3D Bespoke Eyewear Atelier & Optical Fit Configurator for [BRAND] showcasing '[FRAME_EDITION]' ('[ATELIER_ORIGIN]', [CURRENCY]). Styled in warm travertine gallery ivory (`#F5F2EC`), espresso leather (`#1C1917`), brushed champagne gold (`#B08D57`), and deep optical ink, the workbench features a hero Three.js WebGL studio plinth where finely beveled procedural eyewear frames rest on a subtle warm limestone slab with soft gallery spotlight shadows. Users switch across 5 genuinely distinct parametric 3D silhouettes (Crown Panto, Bold Architectural Square, Titanium Wire Navigator, Sculpted Oval Acetate, Geometric Octagon), choose from 7 procedural PBR frame finishes (Amber Havana Tortoiseshell, Espresso Horn, Translucent Champagne Crystal revealing an internal metallic temple core, Smoked Olive Acetate, Brushed Raw Titanium, Matte Obsidian, Brushed Rose Gold), configure 7 transmissive optical & sun lenses (Clear Anti-Reflective with subtle cyan-green AR sheen, Warm Amber Gradient, Forest G-15 Polarized, Cobalt Tint, Photochromic Transition toggle, Rose Mirror, Blue-Light Filter), customize millimeter sizing (`Lens 44–56mm`, `Bridge 16–24mm`, `Temple 135–150mm`) watching the 3D frame geometry & synchronized **2D Orthographic Optical Blueprint & Face-Fit Diagram** morph in real time, toggle **Animated Folding Temples** & **Exploded Assembly View** (separating Front Rim, Lenses, 5-Barrel Hinges, Nose Pads, and Wire-Core Temples!), add custom inner-temple engraving (`e.g. M. VANCE · 07/50`), switch 4 studio lighting backdrops (Warm Travertine Daylight, Gallery Charcoal, Sunlit Terracotta, Optical Studio White), and export a **2x 4-Angle Studio Lookbook PNG**, **Dimensioned Optical Spec Card SVG**, **Printable Optician Prescription Sheet PDF**, or **JSON configuration**.

- Audience: Luxury eyewear DTC founders, independent opticians, industrial product designers, and bespoke retail shoppers.
- Goal: Deliver an astonishingly tactile, ultra-high-converting 3D luxury product configurator that radiates craftsmanship and precision optical engineering on frame 1.
- Tone: Quiet Milanese luxury atelier: tactile warmth, serif editorial poise, razor-sharp optical millimeter telemetry.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 13+ modular TypeScript files across src/engine/ (eyewearGeometry.ts building beveled extruded front rims with true keyhole/saddle bridges, curved sculpted lenses, 5-barrel metallic hinges, silicone nose pads on titanium gooseneck arms, ergonomic curved acetate/metal temples with visible internal filigree core wire, pbrMaterials.ts procedural CanvasTexture Havana tortoiseshell, horn striations, brushed titanium micro-grain & custom engraved inner-temple CanvasTexture, scene3d.ts with studio lighting, plinth shadow catcher, damped orbit & camera presets, animated temple folding & exploded view), src/presets/ (editions.ts with 5 curated collector editions), src/store/ (eyewearStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, ConfiguratorRail.tsx, OpticalFitHUD.tsx, SpecOrderSheet.tsx), and src/exporters/ (exportEyewear.ts).
  - In src/engine/pbrMaterials.ts, generate rich multi-octave procedural CanvasTexture maps for Havana Tortoiseshell (warm amber/mahogany/espresso organic mottling), Kyoto Horn striations, and brushed anodized titanium so close-up 3D inspection looks authentically handcrafted.
  - In src/components/OpticalFitHUD.tsx, render a synchronized 2D architectural millimeter optical drawing (`48 □ 21 — 145`) + face-width comparison silhouette (Narrow / Medium / Wide fit indicator + Total Frame Width mm + Estimated Weight in grams computed from acetate/titanium volume!).
  - Implement true offline exports: 2x Studio Lookbook PNG (4 camera angles composited onto an editorial gallery sheet with frame telemetry!), Optical Blueprint SVG, JSON config save/load, and `@media print` Optician Commission Card PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 frame silhouettes, tortoiseshell/crystal/titanium materials, Folded & Exploded animations, Optical Fit view, and exports with zero console errors.

## Variables
- [BRAND] — Optical atelier name (default: "Veloce Ottica"). Invented luxury eyewear brand
- [FRAME_EDITION] — Featured frame model (default: "Crown Panto No. 07"). Default loaded silhouette edition
- [ATELIER_ORIGIN] — Craft origin tagline (default: "Hand-Finished · Sabae / Milan"). Editorial craftsmanship caption
- [CURRENCY] — Commission currency (default: "USD"). Currency for bespoke order summary
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-bespoke-eyewear-frame-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-bespoke-eyewear-frame-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-bespoke-eyewear-frame-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
