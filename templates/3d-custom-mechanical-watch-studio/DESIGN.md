---
name: "3D Custom Mechanical Watch Studio"
rounded: "full"
colors:
  velvet_obsidian: "#07080B"
  machined_graphite: "#111318"
  milled_steel_hairline: "#262A34"
  warm_champagne_gold: "#D6B26E"
  burnished_rose_alloy: "#C88A6B"
  ivory_enamel_ink: "#F4F0E8"
  instrument_slate: "#949AA8"
  midnight_sunburst_navy: "#13223B"
  smoked_horology_emerald: "#164236"
typography:
  editorial_maison_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  body_copy_configurator_ui: { family: "Inter", weights: [400, 500, 600] }
  caliber_specs_pricing_reference_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 3D studio hero above the fold (`min-h-[820px] lg:h-[calc(100vh-64px)]`) pairing a 62% interactive WebGL viewport with a 38% precision configurator rail; editorial storefront sections below align to a 1280px max-width container with 96px vertical rhythm and clean mobile vertical stacking at 390px."
radius: "Refined industrial precision: 4px on configurator buttons, swatches, and spec tables; 8px on editorial cards and commission drawer containers; 999px only on circular alloy/dial swatch discs and floating camera pills."
---

# 3D Custom Mechanical Watch Studio — Design System

## Overview
A dark editorial and industrial Three.js 3D bespoke mechanical wristwatch configurator and horology storefront for [BRAND], featuring a real-time procedural PBR timepiece ([MODEL_NAME], Caliber [CALIBER]) with 4Hz sweeping seconds hand, customizable case alloys, procedural dial textures, bezel profiles, straps, live 3D exhibition caseback engraving, optional synthesized Web Audio escapement tick, interactive movement blueprint, and persistent bespoke commission drawer.

- Audience: Independent watchmakers, bespoke hardware ateliers, luxury e-commerce brands, and collectors exploring real-time 3D product customization.
- Tone: Velvet obsidian luxury meets industrial precision engineering — quiet, tactile, editorial, and mechanically authentic.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Velvet Obsidian** `#07080B` — Primary dark studio canvas and editorial storefront background
- **Machined Graphite** `#111318` — Configurator control rail, caliber dossier panels, and commission drawer surface
- **Milled Steel Hairline** `#262A34` — 1px architectural dividers, swatch rings, and specification table rules
- **Warm Champagne Gold** `#D6B26E` — Signature editorial highlight, active swatch border, watch balance wheel brass, and primary CTA
- **Burnished Rose Alloy** `#C88A6B` — Secondary warm metallic accent for 18K rose gold swatches and blueprint highlights
- **Ivory Enamel Ink** `#F4F0E8` — High-contrast serif display headings, watch dial markings, and primary body text
- **Instrument Slate** `#949AA8` — Secondary editorial descriptions, millimeter specifications, and form captions
- **Midnight Sunburst Navy** `#13223B` — Default hero mechanical dial lacquer finish providing luminous contrast under gold indices
- **Smoked Horology Emerald** `#164236` — Alternate smoked dial finish and confirmed bespoke reservation badge

## Typography
- **Editorial Maison Headings** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Configurator UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Caliber Specs, Pricing & Reference Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 3D studio hero above the fold (`min-h-[820px] lg:h-[calc(100vh-64px)]`) pairing a 62% interactive WebGL viewport with a 38% precision configurator rail; editorial storefront sections below align to a 1280px max-width container with 96px vertical rhythm and clean mobile vertical stacking at 390px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original procedural Three.js PBR 3D mechanical wristwatch (sculpted 40mm lugged case, swappable bezel meshes, curved sapphire dome, procedural 1024px sunburst/guilloche/smoked dial CanvasTextures, applied baton indices, power-reserve arc, sapphire exhibition caseback with visible 3D rotor, gear train, blued screws, ruby jewels, and dynamic engraved rim ring) plus bespoke SVG technical movement blueprints and metallurgy surface diagrams. Zero external image or 3D model URLs.

## Shapes
- Border radius: Refined industrial precision: 4px on configurator buttons, swatches, and spec tables; 8px on editorial cards and commission drawer containers; 999px only on circular alloy/dial swatch discs and floating camera pills. (token: `full`)

## Components
- Sticky Minimal Maison Header (Full-width sticky top bar with 1280px inner container; collapses navigation links cleanly on 390px mobile while keeping [BRAND], Audio toggle, and Commission button accessible at >= 44px touch targets.)
- Interactive Three.js 3D Mechanical Watch Studio (Desktop 1440×900: 12-column edge-to-edge split (7.5 cols 3D WebGL stage + 4.5 cols independently scrollable precision configurator panel with sticky price/CTA bar). Mobile 390×844: crisp 420px tall interactive 3D canvas with camera presets cleanly stacked above the full-width configurator controls with zero horizontal overflow.)
- Caliber [CALIBER] Interactive Movement Blueprint & Specs (1280px max-width 2-column asymmetric split with generous 48px gutter and 1px milled-steel border dividers.)
- Metallurgy & Dial Craft Showcase (3-column equal grid on desktop, single-column stack on mobile, framed in `#111318` cards with `#262A34` hairlines.)
- The Bespoke Atelier Process & Maison Footer (4-column numbered timeline strip separated by thin horizontal rules, followed by a clean 3-column architectural footer.)
- Persistent Bespoke Commission Drawer & Spec Card Export (Fixed slide-over panel (`max-w-[440px] w-full h-full`) with backdrop blur, internal scrolling, and high-contrast tabular itemized pricing.)

## Do's and Don'ts
- Don't: STRICT ZERO REAL WATCH BRANDS OR PATENTED SILHOUETTES: Never mention or imitate Rolex, Omega, Patek Philippe, Audemars Piguet, Cartier, IWC, TAG Heuer, Jaeger-LeCoultre, or Apple Watch anywhere in copy, code, dial text, or case geometry. Build an original, balanced modern-classic lugged horology case for [BRAND].
- Don't: STRICT ZERO CALENDAR YEARS OR DATES: Never display establishment years (e.g. 'Est. 1924'), collection years (e.g. '2025/2026'), or a calendar date window on the watch dial or footer. Use a 72H power-reserve sector arc and 6 o'clock small-seconds subdial instead.
- Don't: STRICT ZERO EXTERNAL NETWORK REQUESTS: Never fetch external HDRI files, GLTF/GLB models, texture URLs, audio files, or CDN fonts. Use Three.js RoomEnvironment via PMREMGenerator and procedural CanvasTextures 100% locally.
- Don't: Never start Web Audio automatically before user interaction; default the 4Hz mechanical escapement tick to muted and synthesize it strictly via Web Audio API oscillators/noise filters upon explicit click.
- Don't: No backend checkout or server APIs, no source maps in dist/, and keep total dist/ bundle cleanly well under 20 MB.
- Don't: Ensure clean 1440×900 desktop and 390×844 mobile layouts with zero horizontal overflow, graceful WebGL disposal on unmount, and zero console errors.
- Don't: Never mention VibeFather inside the watch dial or page copy except the discreet optional [CREDIT] link in the footer, and never mention any competitor names.

## Motion
- Real-time 60fps Three.js loop animating the central seconds hand with authentic 4Hz (8 beats/sec) micro-stepping sweep, accurate hour/minute hands, 6 o'clock small-seconds subdial, oscillating balance wheel in the exhibition caseback, and gentle inertia-damped tungsten winding rotor rotation.
- Smooth 650ms cubic-out camera target and position interpolation whenever the visitor clicks a camera preset (`Dial Front`, `Crown Profile`, `Exhibition Back`, `Macro Escapement`) or clicks `Preview Engraving`.
- Instant zero-hitch PBR material and geometry swaps when changing Case Alloy, Dial Finish, Bezel Architecture, Strap Material, or typing live Caseback Engraving text.
- Under prefers-reduced-motion, disable idle turntable drift and snap camera presets crisply while preserving full interactive drag-to-orbit and live time hands.

## Imagery
100% original procedural Three.js PBR 3D mechanical wristwatch (sculpted 40mm lugged case, swappable bezel meshes, curved sapphire dome, procedural 1024px sunburst/guilloche/smoked dial CanvasTextures, applied baton indices, power-reserve arc, sapphire exhibition caseback with visible 3D rotor, gear train, blued screws, ruby jewels, and dynamic engraved rim ring) plus bespoke SVG technical movement blueprints and metallurgy surface diagrams. Zero external image or 3D model URLs.

## Tone
Velvet obsidian luxury meets industrial precision engineering — quiet, tactile, editorial, and mechanically authentic.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-custom-mechanical-watch-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
