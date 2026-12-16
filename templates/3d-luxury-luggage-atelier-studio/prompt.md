# 3D Luxury Luggage Atelier Studio

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade Three.js 3D Bespoke Hard-Shell & Leather Luggage Atelier Studio for [BRAND] showcasing '[CASE_EDITION]' ('[ATELIER_STAMP]', [CURRENCY]). Styled like a quiet Parisian/Zurich luxury trunk-maker salon in warm limestone ivory (`#F5F2EC`), espresso calfskin (`#1C1917`), brushed champagne gold (`#B08D57`), and warm suede trays (`#EBE5DA`), it showcases a finely ribbed procedural 3D aluminum & leather suitcase resting on a chamfered stone gallery plinth with crisp metallic reflections and soft studio shadows. Features: (1) 4 Bespoke Travel Silhouettes (`International Carry-On 36L · 55×40×23cm`, `Cabin Plus 44L · 56×45×25cm`, `Check-In Medium 68L · 68×45×27cm`, `Expedition Trunk 96L · 76×42×37cm`) morphing real 3D dimensions, volume liters, and exact tare weight kg; (2) Tactile Material & Hardware Craft — 6 procedural PBR Shell Finishes (Champagne Grooved Alloy, Raw Brushed Silver, Smoked Titanium, Matte Obsidian, Alpine Moss Alloy, Full-Grain Pebbled Saddle Leather), 5 Hand-Stitched Bridle Leather Trim & Corner-Cap colors (Cognac, Espresso, Terracotta, Forest, Onyx), 4 Hardware Metals (Brushed Brass, Satin Titanium, Polished Chrome, Matte Black) for latches, rivets, and spinner-wheel hubs, and 4 Tailored Interior Linings (Sand Alcantara, Herringbone Linen, Deep Burgundy Wool, Slate Twill); (3) **Signature Kinetic 3D Mechanisms** — one-click **`Open Clamshell 180°`** smoothly tilting the suitcase horizontal and swinging the hinged lid open to showcase modular packing cubes, leather tie-down straps, and zipped mesh divider (with toggleable `Packing Kit` options: Minimal, Business Garment, Photographer Padded Insert!), plus **`Extend Handle`** smoothly sliding the dual-bar telescoping aluminum handle upward!; (4) **Live 3D Leather Monogram Hot-Stamping** — type up to 3 initials (`e.g. A.L.V`), pick foil stamp (`Gold Foil`, `Silver Foil`, `Blind Deboss`), and see the exact monogram rendered live onto the hanging 3D leather tag & zoom in with the `Monogram Tag` camera pill!; (5) **Interactive Airline Cabin-Sizer Compliance Checker** — SVG orthographic luggage-to-overhead-bin fit gauge verifying exact Exterior cm/in against 6 generic international cabin standards (`EU Compact`, `Transatlantic Standard`, `US Domestic`, `Regional Commuter`, `Checked Standard`, `Oversize Check`) with green Fit / amber Check-In badges; and (6) True Offline Exports (2x 4-Angle Studio Lookbook PNG — Closed 3/4, Open Interior, Monogram Close-Up, Side Profile — Dimensioned Spec SVG, JSON save/load, and `@media print` Bespoke Trunk Commission Certificate PDF).

- Audience: Luxury luggage DTC founders, bespoke leather artisans, industrial product designers, and discerning frequent travelers.
- Goal: Deliver an astonishingly tactile, ultra-high-converting luxury 3D configurator whose grooved metallic sheen, animated clamshell opening, and live monogram hot-stamping feel truly bespoke.
- Tone: Quiet Parisian-meets-Zurich trunk-maker elegance: metallic precision, warm saddle leather craft, serene typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (luggageModel.ts, cabinSizer.ts verifying exact exterior cm/in dimensions, volume L & tare kg against 6 global aviation cabin standards, materialsPbr.ts procedural corrugated anodized metal bump/normal/albedo maps, pebbled full-grain leather grain, herringbone interior lining & live CanvasTexture 3-letter hot-stamped Monogram Luggage Tag, luggageGeometry.ts constructing two articulated hinged clamshell halves with real horizontal ribbed groove geometry, riveted chamfered corner guards, dual metallic clasp latches, leather top & side handles, animated dual-tube telescoping handle, 4 recessed double-spinner caster assemblies & detailed interior lining + swappable modular packing cubes/garment folder/camera divider, scene3d.ts luxury studio lighting with subtle metallic rim reflections, stone plinth shadow catcher & damped camera presets Hero 3/4, Open Interior, Monogram Tag, Top Handle), src/presets/ (editions.ts with 4 collector trunks), src/store/ (luggageStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, Viewport3D.tsx, ConfiguratorRail.tsx, CabinSizerView.tsx, CommissionCardView.tsx), and src/exporters/ (exportLuggage.ts).
  - Make the 180° Clamshell Opening animation smooth, physically grounded (hinging along the left spine seam without clipping through the plinth!), and genuinely rewarding to open and customize interior packing inserts.
  - Implement full offline exports: 2x 4-Angle Studio Lookbook PNG, Dimensioned Aviation Fit SVG, JSON config save/load, and `@media print` Atelier Commission Certificate PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 luggage sizes, shell/leather finishes, Open Clamshell 180° animation, Extend Handle animation, Live Monogram update, Cabin Sizer view, and exports with zero console errors.

## Variables
- [BRAND] — Luggage atelier brand (default: "Valise Atelier"). Invented luxury travel goods brand
- [CASE_EDITION] — Featured trunk model (default: "Cabin 36L · Champagne Alloy"). Default loaded suitcase edition
- [ATELIER_STAMP] — Craft materiality subtitle (default: "Anodized Alloy & Bridle Leather"). Atelier craft caption
- [CURRENCY] — Commission currency (default: "USD"). Currency code for bespoke order pricing
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-luxury-luggage-atelier-studio in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-luxury-luggage-atelier-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-luggage-atelier-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
