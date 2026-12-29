# 3D Modular Camper Cabin Configurator

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a high-conversion 3D architectural modular micro-cabin and off-grid backyard studio configurator storefront for [BRAND]. The centerpiece is an interactive Three.js 3D cabin perched on a stylized alpine clearing platform where buyers switch footprint size (Studio 24, Loft 38, Sauna Wing 52), exterior cladding (Charred Cedar, Brushed Aluminum, Natural Larch), panoramic glazing, rooftop solar array, interior timber lining, and Daylight vs. Dusk Warm Interior lighting—live-updating CAD floor-area telemetry, a synchronized 2D architectural blueprint, an itemized price calculator, and a slide-over build reservation drawer.

- Audience: Design-conscious homeowners, remote founders, hospitality landowners, and off-grid retreat buyers looking for turnkey architectural backyard studios and alpine micro-cabins.
- Goal: Let prospective buyers explore architectural proportions, materials, and off-grid packages in interactive 3D, verify spatial dimensions via live blueprints, and reserve a production build slot.
- Tone: Architectural, calm, tactile, and engineering-led: Nordic studio restraint paired with concrete structural specifications and transparent pricing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so all static files resolve cleanly from relative subpaths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx.
  - Configure tailwind.config.js fontFamily tokens: display ('Space Grotesk'), sans ('Plus Jakarta Sans'), mono ('JetBrains Mono'), plus custom architectural color tokens matching the palette.
  - Centralize all brand strings, cabin modules, cladding pricing, floorplan zone coordinates, wall cross-section specs, owner field reports, and FAQs in src/content.ts so swapping variables updates the entire site cleanly.
  - Build all 3D geometry and PBR wood/metal CanvasTextures procedurally inside src/components/CabinScene3D.tsx using Three.js with ResizeObserver, capped pixelRatio <= 2, pointer drag orbit, and full GPU resource disposal on unmount.
  - Enforce overflow-x: clip on body and responsive wrapping on every grid and telemetry strip so both 1440px desktop and 390px mobile maintain zero horizontal overflow.

## Variables
- [BRAND] — Cabin studio brand name (default: "NordTimber Cabins"). Fictional architectural prefab cabin maker displayed in header, title, reservation drawer, and footer.
- [PRODUCT_LINE] — Modular cabin collection name (default: "Kallio Series"). Short architectural collection name shown above the hero heading and in blueprint title blocks.
- [HERO_HEADLINE] — Primary hero headline (default: "Precision timber shelter for off-grid ground."). Concise 5–8 word architectural headline above the 3D configurator.
- [STUDIO_LOCATION] — Fabrication workshop city (default: "Bozeman, Montana"). Fictional workshop base shown in studio footer and fabrication process notes.
- [PRIMARY_CTA] — Primary reservation button label (default: "Reserve Build Slot"). Action label that opens the itemized slide-over reservation drawer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-modular-camper-cabin-configurator in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-modular-camper-cabin-configurator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-camper-cabin-configurator · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
