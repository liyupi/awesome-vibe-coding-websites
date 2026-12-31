---
name: "3D Boutique Perfume Bottle Atelier"
rounded: "none"
colors:
  velvet_obsidian: "#110E0D"
  smoked_walnut: "#1C1614"
  warm_mahogany_halo: "#2F211B"
  alabaster_ivory: "#F4EDE2"
  muted_linen: "#B3A697"
  burnished_champagne_gold: "#D8B16E"
  amber_elixir: "#C96D24"
  damask_rose_quartz: "#C65D6D"
  vetiver_moss: "#6B8E5B"
typography:
  editorial_display_monogram_serif: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  atelier_ui_editorial_body_sans: { family: "DM Sans", weights: [400, 500, 600] }
  batch_codes_formulas_metrics_mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Disciplined 8px spatial grid. Header height 60px; primary split stage occupies calc(100vh - 60px) (min-height 740px on desktop) with 58% left 3D crystal studio viewport and 42% (max 560px) right editorial composer column separated by a 1px hairline gold-tinted border (rgba(216,177,110,0.16)). Below-the-fold editorial craft ledger uses max-w-[1360px] mx-auto px-6 lg:px-10 py-14 with 24px card gaps."
radius: "Architectural bevel restraint: 2px sharp chamfered radius on bespoke formula plaques and buttons, 12px subtle softness on floating studio glass pills and composer cards, 9999px full pill on note badges and camera angle selectors."
---

# 3D Boutique Perfume Bottle Atelier — Design System

## Overview
An interactive 3D haute-parfumerie crystal flacon configurator and bespoke scent composition atelier for [BRAND] in [CITY]. Features a real-time procedural Three.js cut-crystal perfume bottle with animated liquid meniscus, swappable sculptural caps, live gold-foil plaque engraving directly on the 3D vessel, a Top/Heart/Base botanical pyramid blender with live sillage radar, synthesized Web Audio atomizer mist foley, offline 2x PNG keepsake card export, and a luxury coffret gift checkout drawer.

- Audience: Luxury fragrance collectors, bespoke gift buyers, boutique perfumery houses, and digital design studios seeking a tactile spatial commerce flagship.
- Tone: Poised, tactile, architectural haute-parfumerie editorial — restrained Parisian salon warmth with crisp craft precision and zero marketing hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Velvet Obsidian** `#110E0D` — Primary studio backdrop and deep salon surface behind the illuminated 3D crystal stage.
- **Smoked Walnut** `#1C1614` — Elevated glass-frosted composer cards, drawer panels, and architectural pedestal tone.
- **Warm Mahogany Halo** `#2F211B` — Subtle radial studio glow behind the crystal flacon and soft divider borders.
- **Alabaster Ivory** `#F4EDE2` — Primary display headings, refined UI labels, and high-contrast editorial body ink.
- **Muted Linen** `#B3A697` — Secondary metadata, olfactory captions, slider readouts, and tabular notes.
- **Burnished Champagne Gold** `#D8B16E` — Primary luxury accent for active controls, 3D foil engraving, specular rims, and primary CTAs.
- **Amber Elixir** `#C96D24` — Warm resinous signature liquid tint, hero caustic highlight, and radar fill accent.
- **Damask Rose Quartz** `#C65D6D` — Secondary jewel accent for floral heart notes, rose elixir blend state, and wax seal highlight.
- **Vetiver Moss** `#6B8E5B` — Botanical base note indicator and vetiver elixir tint.

## Typography
- **Editorial Display & Monogram Serif** — Cormorant Garamond (OFL), weights 400/500/600. Self-host the font files.
- **Atelier UI & Editorial Body Sans** — DM Sans (OFL), weights 400/500/600. Self-host the font files.
- **Batch Codes, Formulas & Metrics Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Disciplined 8px spatial grid. Header height 60px; primary split stage occupies calc(100vh - 60px) (min-height 740px on desktop) with 58% left 3D crystal studio viewport and 42% (max 560px) right editorial composer column separated by a 1px hairline gold-tinted border (rgba(216,177,110,0.16)). Below-the-fold editorial craft ledger uses max-w-[1360px] mx-auto px-6 lg:px-10 py-14 with 24px card gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js geometry, custom CanvasTexture PBR maps (anisotropic brushed brass, honed travertine marble veins, knurled collar bump, studio lightbox equirectangular reflection map, live 1024x640 embossed gold-foil bottle plaque), crisp inline SVG botanical radar & projection charts, and offscreen 2D Canvas 2x PNG keepsake card export. Zero external images, zero stock photography, zero remote HDRIs.

## Shapes
- Border radius: Architectural bevel restraint: 2px sharp chamfered radius on bespoke formula plaques and buttons, 12px subtle softness on floating studio glass pills and composer cards, 9999px full pill on note badges and camera angle selectors. (token: `none`)

## Components
- Editorial Atelier Top Bar (Sticky full-width 60px top bar with translucent obsidian backdrop (rgba(17,14,13,0.88), backdrop-filter blur 16px) and 1px bottom hairline rgba(216,177,110,0.18). On mobile (<768px), collapses presets into the Scent tab and keeps Brand, Sound toggle, Export icon button, and Reserve CTA cleanly aligned without horizontal overflow.)
- Interactive 3D Crystal Flacon Studio Stage (Left 58% column on desktop (min-height 740px, height calc(100vh - 60px)); full-width 56vh (min 420px) hero stage at top on mobile (<1024px) with touch orbit drag and compact bottom dock.)
- Bespoke Atelier Composer Console (Right 42% (max-w-[560px]) independently scrollable dark-walnut glass panel on desktop (`border-l border-[#D8B16E]/15 bg-[#161110]/95`); seamlessly stacks below the 3D stage on mobile with sticky segmented tab navigation and >=44px touch targets.)
- Bespoke Olfactory Dossier & Atelier Craft Ledger (Centered editorial grid (`max-w-[1360px] mx-auto px-6 lg:px-10 py-14`) on Velvet Obsidian `#110E0D` with hairline gold dividers, 12-column dossier banner over a 3-column craft grid (`grid-cols-1 md:grid-cols-3 gap-6`).)
- Offline 2x PNG Keepsake Formula Card Modal (Centered frosted obsidian dialog (`max-w-[540px] w-full mx-4`) with live rendered canvas preview thumbnail, resolution badge ('1600 × 2000 px · 2x Archival PNG'), and dual action footer.)
- Luxury Gift Coffret & Atelier Commission Drawer (Right-aligned slide-over drawer (`max-w-[460px] w-full h-full bg-[#171210] border-l border-[#D8B16E]/20`) with sticky summary header, scrollable customization list, and sticky total + CTA footer.)

## Do's and Don'ts
- Don't: Do not use any real perfume house names, fashion brand names, trademarks, or recognizable patented commercial bottle silhouettes anywhere in copy, geometry, metadata, or variable defaults.
- Don't: Do not include any hardcoded four-digit calendar years, copyright years, or specific release dates anywhere in the UI, plaque text, batch codes, footer, or exported PNG card.
- Don't: Do not load external CDN scripts, Google Fonts links, remote HDRI/EXR environment maps, external GLTF/GLB files, or stock photography URLs.
- Don't: Do not use Three.js PMREMGenerator, HalfFloatType render targets, RoomEnvironment, EffectComposer, or MeshPhysicalMaterial transmission > 0 passes that can trigger black-screen crashes under software WebGL or headless Chromium.
- Don't: Do not omit preserveDrawingBuffer: true on WebGLRenderer; the 2x PNG keepsake exporter depends on reading the live WebGL canvas reliably without blank captures.
- Don't: Do not auto-play Web Audio before a user interaction, and always expose a visible Sound mute/unmute toggle in the top bar.
- Don't: Do not hide content sections behind opacity: 0 or clip-path IntersectionObserver reveals; all editorial sections must be visible by default.
- Don't: Do not include backend code, external API calls, form network submissions, source maps in production dist/, or broken directory links.
- Don't: Do not mention VibeFather inside the site copy or defaults except for the optional [CREDIT] footer link, and never mention any third-party template competitors.

## Motion
- Continuous 60fps Three.js idle animation: gentle turntable rotation (0.14 rad/s when enabled), live capillary wave undulation on the liquid meniscus vertex mesh responding smoothly to orbit drag velocity, slow upward drift of micro-bubbles inside the perfume liquid, and subtle pulsing golden caustic light beneath the crystal base.
- Sculptural Cap Swap Transition (650ms cubic-bezier(0.22, 1, 0.36, 1)): previous cap smoothly lifts 0.75 units upward and fades/scales out while the newly selected cap descends onto the machined brass collar with a subtle magnetic seat bounce and synthesized metallic click.
- Atomizer Mist Spritz Sequence (2200ms): cap smoothly glides up and offset aside, atomizer nozzle depresses 0.06 units, liquid meniscus ripples with an impulse wave, 140 luminous accord-tinted mist particles billow outward with air drag and soft alpha fade, paired with Web Audio bandpass-filtered spritz hiss.
- Camera Preset Dolly Interpolation (720ms exponential damping): smooth spherical camera orbit and target lerp between Hero 3/4, Plaque Macro closeup, Cap & Collar detail, and Backlit Liquid Low Angle.
- Respect prefers-reduced-motion: pause automatic turntable rotation and ambient meniscus waves when enabled, applying crisp instant camera and cap state changes.

## Imagery
100% procedural WebGL Three.js geometry, custom CanvasTexture PBR maps (anisotropic brushed brass, honed travertine marble veins, knurled collar bump, studio lightbox equirectangular reflection map, live 1024x640 embossed gold-foil bottle plaque), crisp inline SVG botanical radar & projection charts, and offscreen 2D Canvas 2x PNG keepsake card export. Zero external images, zero stock photography, zero remote HDRIs.

## Tone
Poised, tactile, architectural haute-parfumerie editorial — restrained Parisian salon warmth with crisp craft precision and zero marketing hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-boutique-perfume-bottle-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
