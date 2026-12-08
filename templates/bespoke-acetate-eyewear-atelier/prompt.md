# Bespoke Acetate Eyewear Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Tactile Japanese-Italian handcrafted cellulose-acetate eyewear monograph for [BRAND], a fictional optical frame atelier in [ATELIER_CITY]. Opens into a sunlit travertine plaster hero anchored by two sculptural hand-polished tortoiseshell and smoked-champagne acetate frames casting amber caustics on honed stone (./images/eyewear-hero-tortoiseshell-plinth.webp) with calm warm plaster negative space on the left framing Cormorant Garamond display typography, 8mm cured-acetate craft telemetry, and primary actions to the Interactive Optical Fit & Sun-Tint Studio and Fitting Dossier Drawer. Flows through: (1) Signature Interactive Optical Bridge, Lens-Width & Spectral Sun-Tint Fit Studio (#fit-studio) letting wearers choose Silhouette (Crown Panto / Architectural Square / Keyhole Round), Seasoned Acetate Slab (Havana Tortoiseshell / Forest Olive / Smoked Champagne / Obsidian Ink), drag Lens Width (44–52mm) and Keyhole Bridge (20–24mm) sliders, and select Mineral Glass Sun Tint (Clear Anti-Reflective 99% VLT / Bottle Green 15% VLT / Warm Amber Gradient 28% VLT / Smoked Slate 12% VLT) while live-rendering a dual SVG Optical Visualizer showing (a) Front Millimeter Frame Proportion Blueprint with live bridge/lens/total-width mm dimensions and translucent colored lens preview, and (b) Spectral Light Transmission Curve (380nm–780nm UV400 filter profile) alongside frame weight grams and bespoke commission fee saved into a slide-over Fitting Dossier Drawer persisted in localStorage; (2) Three-Plate Optical Collection & Material Archive (#collection) showcasing Mineral Glass Sun Tint Trio (./images/eyewear-sunglass-tint-trio.webp), Seasoned 8mm Cellulose-Acetate Material Slabs (./images/eyewear-acetate-slab-colors.webp), and Solid Gold Five-Barrel Hinge Macro (./images/eyewear-five-barrel-hinge-macro.webp) with exact mm sizing (`47□22-145`) and one-click 'Load Frame in Fit Studio'; (3) Four-Stage Hand-Filing, Riveting & Cedar-Chip Tumbling Protocol (#craft) pairing the Five-Barrel Hinge Macro and Overhead Optical Frame-Maker Workbench (./images/eyewear-sabae-filing-bench.webp) with Stages 01–04 (zero calendar years); and (4) Private Salon Fitting & Prescription Desk (#fitting, [ATELIER_EMAIL]) persisted in localStorage.

- Audience: Independent eyewear collectors, luxury opticians, architectural fashion buyers, and bespoke optical boutiques.
- Goal: Celebrate slow-seasoned cellulose acetate, solid gold five-barrel permanence, and precise millimeter bridge geometry while converting visitors into private salon fittings and custom tinted commissions.
- Tone: Tactile, luminous, sculptural, exacting — Japanese optical craft meets Mediterranean travertine minimalism.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx.
  - Download all 5 generated optical photographs into public/images/ and reference via ./images/<file>.
  - Keep all brand variables, 3 frame silhouettes, 4 acetate slabs, 4 mineral lens tints with SVG spectral transmission curves, 3 collection plates, and 4 frame-making stages centralized in src/content.ts.

## Variables
- [BRAND] — Eyewear atelier name (default: "Miter & Horn"). Fictional handcrafted cellulose-acetate eyewear atelier name
- [ATELIER_CITY] — Optical workshop location (default: "Sabae · Milan"). Fictional Japanese-Italian optical craft cities
- [HERO_HEADLINE] — Hero headline (default: "Eight-millimeter cured cotton acetate pinned with solid gold."). 8-10 word luxury optical craft headline
- [FRAME_BASE] — Starting bespoke frame price (default: "$540"). Starting handcrafted acetate frame price
- [ATELIER_EMAIL] — Private fitting desk email (default: "salon@miterhorn.example"). Fictional optical salon email
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/bespoke-acetate-eyewear-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/bespoke-acetate-eyewear-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/bespoke-acetate-eyewear-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
