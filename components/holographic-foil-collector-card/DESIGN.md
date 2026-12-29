---
name: "Holographic Foil Collector Card"
rounded: "full"
colors:
  pure_deep_obsidian: "#07080F"
  anodized_foil_slate: "#0F1220"
  engraved_titanium_reverse: "#131728"
  prism_cyan_caustic: "#38E8FF"
  orchid_diffraction_pink: "#E879F9"
  champagne_foil_gold: "#FDE68A"
  indigo_prism_depth: "#818CF8"
  aurora_emerald_sheen: "#34D399"
  optical_pearl_ink: "#F4F6FB"
  titanium_telemetry_mist: "#94A3B8"
typography:
  card_display_title_geometric_seal_label_pill_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  collector_metadata_controls_popover_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  edition_header_prismatica_edition_01_0042_serial_codes_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage presenting ONE vertical-collector holographic pass plus its compact foil-pattern dock directly below over generous #07080F deep obsidian breathing room. Desktop card dimensions 360px x 504px (classic 5:7 collector pass ratio) centered above a 20px-gapped pill dock (total cluster height ~580px, cleanly framed at ~64% viewport height). Mobile 390x844 scales smoothly to width min(332px, calc(100vw - 32px)) with proportional aspect-[5/7] card, neatly wrapped foil pills below, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "24px beveled holographic collector pass chassis with 1px prismatic Fresnel rim; 14px recessed optical crest and reverse seal medallions; 9999px tactile foil-pattern pills, Flip Pass trigger, and bottom-right corner chrome capsule."
---

# Holographic Foil Collector Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep obsidian solid canvas (#07080F) with zero permanent headers, navbars, hero marketing copy, sidebars, or footers. Presents ONE museum-grade collectible 3D pointer-tilting holographic diffraction pass ('[EDITION_HEADER]', default 'PRISMATICA · EDITION 01 · #0042') featuring live pointer-reactive 3D perspective tilt, multi-layer luminous rainbow prismatic caustic sheen, Fresnel edge specular catchlights, a bespoke faceted geometric SVG prism crest, four interactive foil-pattern pills ('Prism', 'Opal', 'Liquid Chrome', 'Aurora') beneath the pass, and smooth click-to-flip 180-degree 3D rotation revealing an engraved metallic geometric serial seal and optical authenticity strip on the reverse. Subtle gesture-gated crystalline shimmer Web Audio accompanies foil switches, card flips, and tilt crests. Mute toggle, Controls popover (Tilt Sensitivity, Auto-Shimmer Idle Orbit toggle, Hologram Glare Intensity, Reset Angle), and copyable shadcn/Tailwind + React TypeScript Code drawer sit neatly inside ONE collapsed bottom-right floating corner capsule carrying data-vf-stage-chrome on its outer fixed wrapper.

- Audience: Design engineers, creative developers, digital product teams, and membership platform builders crafting high-converting holographic collector cards and optical 3D foil passes in React and Tailwind CSS.
- Tone: Optical holographic precision, sculptural dark obsidian restraint, prismatic metallic sheen, and collectible tactile prestige.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Deep Obsidian** `#07080F` — Uniform 100dvh pure solid studio stage canvas
- **Anodized Foil Slate** `#0F1220` — Collector card dark metallic obsidian base substrate
- **Engraved Titanium Reverse** `#131728` — Reverse pass plate and recessed seal housing surface
- **Prism Cyan Caustic** `#38E8FF` — Primary holographic diffraction caustic highlight beam
- **Orchid Diffraction Pink** `#E879F9` — Mid-angle rainbow prismatic foil interference band
- **Champagne Foil Gold** `#FDE68A` — Warm specular foil catchlight and engraved reverse seal highlight
- **Indigo Prism Depth** `#818CF8` — Deep violet-indigo refraction edge and Fresnel rim tint
- **Aurora Emerald Sheen** `#34D399` — Aurora foil finish secondary spectral interference accent
- **Optical Pearl Ink** `#F4F6FB` — Primary engraved card title, edition eyebrow, and active pill text (>15:1 contrast)
- **Titanium Telemetry Mist** `#94A3B8` — Secondary spec readouts, diffraction metadata, and inactive pill labels (>6.3:1 contrast)

## Typography
- **Card display title, geometric seal label & pill headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Collector metadata, controls popover & drawer UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Edition header ('PRISMATICA · EDITION 01 · #0042'), serial codes & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage presenting ONE vertical-collector holographic pass plus its compact foil-pattern dock directly below over generous #07080F deep obsidian breathing room. Desktop card dimensions 360px x 504px (classic 5:7 collector pass ratio) centered above a 20px-gapped pill dock (total cluster height ~580px, cleanly framed at ~64% viewport height). Mobile 390x844 scales smoothly to width min(332px, calc(100vw - 32px)) with proportional aspect-[5/7] card, neatly wrapped foil pills below, and 0px horizontal overflow. Bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% pure CSS/SVG multi-layer prismatic diffraction optics, bespoke faceted geometric SVG prism crest, engraved circular geometric serial seal SVG, micro-guilloche hairline patterns, and Lucide vector icons — zero external images, textures, or CDN links.

## Shapes
- Border radius: 24px beveled holographic collector pass chassis with 1px prismatic Fresnel rim; 14px recessed optical crest and reverse seal medallions; 9999px tactile foil-pattern pills, Flip Pass trigger, and bottom-right corner chrome capsule. (token: `full`)

## Components
- Deep Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#07080F] flex flex-col items-center justify-center p-4 sm:p-8 overflow-x-hidden relative.)
- 3D Pointer-Tilting Holographic Pass Front Face (w-[332px] sm:w-[360px] aspect-[5/7] rounded-[24px] overflow-hidden relative select-none cursor-pointer border border-white/20 shadow-[0_28px_70px_rgba(0,0,0,0.68)].)
- Engraved Reverse Geometric Serial Seal Face (absolute inset-0 rounded-[24px] overflow-hidden [transform:rotateY(180deg)] [backface-visibility:hidden] p-6 flex flex-col justify-between bg-[#111524] border border-white/15.)
- Interactive Foil-Pattern & Flip Dock (mt-5 flex flex-wrap items-center justify-center gap-1.5 rounded-full bg-[#0E111D]/90 border border-white/12 p-1.5 backdrop-blur-md max-w-[calc(100vw-24px)].)
- Corner Stage Chrome Pill, Controls & Copyable TSX Drawer (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome with fixed bottom-4 right-4 z-30; Controls popover fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]; Code drawer fixed inset-y-0 right-0 w-full max-w-[540px] z-50.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at fixed bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, marketplace header, marketing hero copy, sidebar, or page footer outside the centered Holographic Foil Collector Card and its compact foil dock.
- Don't: Do NOT bleed radial iridescent gradients or ambient glows to the outer viewport edges; keep the outer 100dvh canvas strictly uniform solid #07080F and clip all prismatic foil layers strictly inside the rounded card.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT display any calendar years (e.g. 2024, 2025, 2026) or dates anywhere on the front or reverse of the collector card.
- Don't: Do NOT use real trading card franchises, crypto brands, payment logos, or copyrighted emblems.
- Don't: Do NOT load external images, textures, audio files, or CDN fonts; build all diffraction optics in CSS/SVG and crystalline shimmer audio via gesture-gated Web Audio API with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT allow text mirroring on the flipped reverse face (strictly enforce backface-visibility: hidden on both faces) or horizontal overflow at 390x844 mobile or 1440x900 desktop.
- Don't: Do NOT import demo chrome inside HolographicFoilCard.tsx or the exported Copy TSX snippet.

## Motion
- 3D pointer tilt & caustic parallax: smooth 60fps interpolated rotateX/rotateY tilt (up to +/-14 deg) shifting prismatic diffraction gradients, glare cone, and inner geometric crest parallax synchronously.
- 180-degree collector flip: 680ms cubic-bezier(0.22, 1, 0.36, 1) 3D Y-axis rotation with slight scale lift (1.035) at 90 degrees revealing the engraved metallic reverse serial seal.
- Foil pattern transition: 320ms smooth cross-fade of diffraction spectrum stops, specular glare angle, and subtle glint pulse when switching between Prism, Opal, Liquid Chrome, and Aurora.
- Reduced-motion compliance: under prefers-reduced-motion: reduce, 3D tilt locks flat while foil swatches, hover specular sheen, and instant front/reverse toggle remain fully functional.

## Imagery
100% pure CSS/SVG multi-layer prismatic diffraction optics, bespoke faceted geometric SVG prism crest, engraved circular geometric serial seal SVG, micro-guilloche hairline patterns, and Lucide vector icons — zero external images, textures, or CDN links.

## Tone
Optical holographic precision, sculptural dark obsidian restraint, prismatic metallic sheen, and collectible tactile prestige.

---
— Prompt by VibeFather · https://vibefather.ai/t/holographic-foil-collector-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
