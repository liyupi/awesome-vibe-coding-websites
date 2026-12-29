---
name: "3D Kinetic Milestone Burst Motion"
rounded: "full"
colors:
  pitch_obsidian: "#040507"
  anodized_carbon: "#0C0F16"
  machined_titanium: "#1C2331"
  brushed_champagne_gold: "#F5C76A"
  molten_amber_core: "#D98A2B"
  volumetric_electric_cyan: "#38E8FF"
  specular_platinum: "#F8FAFC"
  brushed_slate_mist: "#8E9BB2"
typography:
  3d_brushed_metallic_counter_display_unit: { family: "Outfit", weights: [500, 600, 700, 800] }
  floating_controls_popover_ui: { family: "Inter", weights: [400, 500, 600] }
  odometer_micro_ticks_presets_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "Full-bleed 100vw x 100dvh pitch obsidian stage with zero page scroll and zero permanent top/side/bottom chrome; the 3D brushed-metallic odometer monument, volumetric light beams, and bokeh field occupy >= 75% focal dominance dead-center with balanced safe margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating action pill sits 16px inset from bottom and right edges; Controls popover uses 16px internal padding and 12px row spacing."
radius: "22px machined chamfer radius on the outer 3D odometer chassis, 14px vertical drum window rounding on each mechanical digit slot, 999px full capsule on the floating action pill and milestone brand badge, 16px on the floating dark-glass Controls popover, and 10px on preset pills and code tabs."
---

# 3D Kinetic Milestone Burst Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep pitch obsidian (#040507) 60fps deterministic motion block showcasing a celebratory 3D brushed-metallic milestone counter (100K Builders default, plus $1M ARR and 50K Stars editable presets) with elastic perspective odometer digit flips, volumetric diagonal gold-cyan light shafts, specular metal sheen sweep, and floating luminous bokeh burst particles driven by a pure t in [0, 1] Canvas 2D engine. On initial load, only the live looping 60fps motion stage occupying 75%+ dead-center and ONE collapsed bottom-right translucent floating corner pill (<= 40px tall) appear; Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Startup founders, indie hackers, developer-tool teams, open-source maintainers, and motion engineers creating dark-cinema milestone celebration clips for product launches and social feeds.
- Tone: Cinematic, sculptural, precision-machined, celebratory, and restrained — dark anodized metal and volumetric gold-cyan lighting with zero visual noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian** `#040507` — Full-bleed 100dvh viewport surround and opaque dark-cinema motion stage backdrop
- **Anodized Carbon** `#0C0F16` — 3D beveled odometer plinth substrate, collapsed floating action pill, and dark-glass popover surface
- **Machined Titanium** `#1C2331` — Brushed metallic drum housing walls, precision chamfer dividers, and 1px translucent glass rims
- **Brushed Champagne Gold** `#F5C76A` — Primary volumetric diagonal light shaft tint, 3D metallic numeral face gradient, and celebration burst sparks
- **Molten Amber Core** `#D98A2B` — Warm specular shadow stop inside metallic numeral bevels and deep bokeh glow halos
- **Volumetric Electric Cyan** `#38E8FF` — Counter-angled volumetric light shaft accent, shockwave energy rim, and active UI control highlight
- **Specular Platinum** `#F8FAFC` — Hot brushed-metal glint edge, crisp high-contrast metallic numeral highlight, and primary popover typography
- **Brushed Slate Mist** `#8E9BB2` — Engraved subtitle typography, category micro-tag, and secondary popover labels

## Typography
- **3D Brushed Metallic Counter & Display Unit** — Outfit (OFL), weights 500/600/700/800. Self-host the font files.
- **Floating Controls & Popover UI** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Odometer Micro-Ticks, Presets & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pitch obsidian stage with zero page scroll and zero permanent top/side/bottom chrome; the 3D brushed-metallic odometer monument, volumetric light beams, and bokeh field occupy >= 75% focal dominance dead-center with balanced safe margins (minimum 6% inset on desktop 1440x900 and 5% on mobile 390x844). Bottom-right floating action pill sits 16px inset from bottom and right edges; Controls popover uses 16px internal padding and 12px row spacing.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D 3D metallic shaders-in-2D, cylindrical odometer geometry, anisotropic brushed-grain micro-lines, additive volumetric diagonal light shafts, and depth-blurred luminous bokeh particles on pure deep pitch obsidian (#040507). Zero bitmaps, zero external images, zero commercial trophies or hardware silhouettes.

## Shapes
- Border radius: 22px machined chamfer radius on the outer 3D odometer chassis, 14px vertical drum window rounding on each mechanical digit slot, 999px full capsule on the floating action pill and milestone brand badge, 16px on the floating dark-glass Controls popover, and 10px on preset pills and code tabs. (token: `full`)

## Components
- Full-Bleed Pitch Obsidian 60fps Motion Stage (Fixed 100vw x 100dvh container (overflow-hidden, bg-[#040507]) centering the DPR-scaled HTML5 Canvas at >= 75% focal viewport dominance across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Pill (Fixed bottom-4 right-4 z-30 inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full; strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Dark-Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40 dark frosted glass panel (bg-[#0C0F16]/90 backdrop-blur-2xl border border-white/12 rounded-2xl p-4) with clean segmented controls and accessible >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0D14]/95 backdrop-blur-2xl border-l border-white/12 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent right inspector sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the pure deep pitch obsidian (#040507) 100dvh motion stage must center the 3D metallic milestone monument at >= 75% focal dominance with only ONE collapsed bottom-right translucent pill (<= 40px tall).
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating pill, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no jsDelivr, unpkg, cdnjs, or Google Fonts links) anywhere in index.html, TypeScript source, or the copyable HTML+GSAP (HyperFrames), Remotion TSX, and React Motion code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real software brands, developer platforms, payment processors, or social networks (no Stripe, GitHub, Vercel, Linear, Apple, Figma, Product Hunt, OpenAI, X), never draw recognizable commercial hardware silhouettes or trophy IP, and never display real calendar dates or years anywhere.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Milestone SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) plus IntersectionObserver; the full-bleed obsidian motion canvas must paint immediately visible on load with zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps periodic loop driven strictly by normalized time t in [0, 1] (default 360 frames = 6.0s base cycle, speed-scalable 0.5x–2.0x) with seamless wrap from t = 1.0 back to t = 0.0.
- Staggered elastic metallic odometer flip (t = 0.12 to 0.50): each character drum rolls smoothly through intermediate digits with cylindrical 3D foreshortening (vertical scale cos(angle), brushed top/bottom rim shadow roll, and perspective specular shift) before snapping cleanly into its target character with damped spring overshoot (cubic-bezier elastic settle).
- Volumetric milestone climax burst (t = 0.48 to 0.64): final digit lock triggers an expanding gold-cyan optical shockwave halo behind the chassis, intensifies diagonal 32-degree volumetric gold (#F5C76A) and electric cyan (#38E8FF) light shafts, sweeps a crisp diagonal specular glint across every metallic drum bevel, and launches 64 Mulberry32-seeded luminous bokeh particles outward with depth-of-field radial falloff.
- Golden-peak living hold (t = 0.64 to 0.88) maintains subtle 3D gyroscopic breathing, slow buoyant bokeh drift, and a gentle secondary brushed-metal light kiss before gracefully resetting for seamless loop continuity (t = 0.88 to 1.00).
- Under prefers-reduced-motion: reduce, park deterministically at the iconic climax hero frame (t = 0.66, all target metallic digits locked cleanly under volumetric gold-cyan light shafts and bokeh halo) while keeping Play/Pause, preset switching, manual scrubbing, and WebM/PNG exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D 3D metallic shaders-in-2D, cylindrical odometer geometry, anisotropic brushed-grain micro-lines, additive volumetric diagonal light shafts, and depth-blurred luminous bokeh particles on pure deep pitch obsidian (#040507). Zero bitmaps, zero external images, zero commercial trophies or hardware silhouettes.

## Tone
Cinematic, sculptural, precision-machined, celebratory, and restrained — dark anodized metal and volumetric gold-cyan lighting with zero visual noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-kinetic-milestone-burst-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
