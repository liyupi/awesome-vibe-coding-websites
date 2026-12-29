---
name: "Holographic Product Box Unbox"
rounded: "full"
colors:
  deep_obsidian_stage: "#07080F"
  obsidian_velvet_cradle: "#111322"
  iridescent_prism_cyan: "#38E8FF"
  orchid_prism_magenta: "#E879F9"
  champagne_foil_gold: "#FDE68A"
  prism_indigo_depth: "#818CF8"
  crystalline_pure_white: "#F8FAFC"
  frosted_badge_glass: "#141726"
  muted_silver_telemetry: "#94A3B8"
typography:
  floating_edition_brand_title_collector_emblem: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_inputs_palette_chips_capsule_buttons: { family: "Inter", weights: [400, 500, 600] }
  floating_edition_badge_limited_edition_series_01_serial_stamp_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian (#07080F) pure studio stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the 3D isometric collector box (span ~340px wide, ~320px tall sealed, expanding smoothly vertically to ~510px tall during peak magnetic lid levitation and crystal reveal) sits heroically centered above a soft iridescent caustic floor reflection, framed cleanly by generous obsidian gallery space and a crisp floating frosted-glass edition badge ('Aether Atelier · LIMITED EDITION · SERIES 01') anchored neatly below the reflection (~82% overall vertical visual dominance, zero overlap with the box or bottom-right capsule). On 9:16 and 390x844 portrait mobile, the isometric box scales gracefully to ~250px wide with crisp vertical headroom for the levitating lid and crystal medallion, legible >= 12px floating edition badge text, and >= 76px bottom safe clearance above the compact bottom-right floating capsule (pinned 16px inset, <= 40px tall)."
radius: "Crisp beveled 3D isometric box edges with luminous specular corner highlights; 999px full capsule on the floating frosted-glass 'LIMITED EDITION · SERIES 01' badge, elliptical glowing orbital rings, and bottom-right floating action capsule; 16px crisp dark-glass corners on the Controls/Export popover; 8px on presets, inputs, and code drawer tabs."
---

# Holographic Product Box Unbox — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian (#07080F) 60fps deterministic 3D luxury collector box unboxing motion block featuring an iridescent prismatic foil isometric box with shifting Fresnel rainbow specular edges (#38E8FF, #E879F9, #FDE68A, #818CF8), a glowing magnetic seam, a smoothly levitating magnetic lid, a luminous rotating faceted crystalline award medallion encircled by inclined orbiting light rings, and a crisp floating frosted-glass badge ('[EDITION_BADGE]', default 'LIMITED EDITION · SERIES 01'). At t = 0.00s, the gleaming iridescent isometric collector box, radiant magnetic seam, soft obsidian stage reflection, and floating frosted-glass badge paired with '[BRAND]' (default 'Aether Atelier') are ALREADY centered, luminous, and captivating—never opening on an empty dark canvas. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the magnetic lid lifts effortlessly upward, a faceted crystalline medallion rises out of a soft volumetric prism light beam surrounded by two depth-sorted orbiting light rings and rising micro-sparkles, and then glides smoothly back into the box as the lid magnetically reseals cleanly into frame zero. On initial load, only the live 60fps unboxing stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Product launch directors, luxury e-commerce brands, gaming and digital collectible studios, indie SaaS founders running annual drops, and motion designers.
- Tone: Sculptural luxury product-drop radiance — deep velvet obsidian darkness, razor-clean prismatic silver-rainbow foil bevels, refractive cut-crystal geometry, and floating frosted glass refinement.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Stage** `#07080F` — Full-bleed 100dvh luxury product-drop studio backdrop maximizing iridescent foil contrast
- **Obsidian Velvet Cradle** `#111322` — Dark matte inner collector box cavity and shadowed lower cube planes grounding the luminous crystal
- **Iridescent Prism Cyan** `#38E8FF` — Primary holographic foil Fresnel edge sheen, magnetic seam glow filament, and orbital light ring highlight
- **Orchid Prism Magenta** `#E879F9` — Secondary iridescent diffraction band sweeping across the angled isometric lid and crystalline medallion facets
- **Champagne Foil Gold** `#FDE68A` — Warm specular gold highlight along chamfered collector box corners and diamond glints
- **Prism Indigo Depth** `#818CF8` — Cool violet-indigo holographic shadow stop lending authentic metallic depth to foil faces
- **Crystalline Pure White** `#F8FAFC` — Razor-sharp specular edge flares, central crystal core radiance, and crisp floating badge lettering
- **Frosted Badge Glass** `#141726` — Translucent dark glass fill behind the floating 'LIMITED EDITION · SERIES 01' pill and bottom-right capsule
- **Muted Silver Telemetry** `#94A3B8` — Secondary collector serial caption, box hairline geometric trim, and popover metadata

## Typography
- **Floating Edition Brand Title & Collector Emblem** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover Inputs, Palette Chips & Capsule Buttons** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Floating Edition Badge ('LIMITED EDITION · SERIES 01'), Serial Stamp & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian (#07080F) pure studio stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the 3D isometric collector box (span ~340px wide, ~320px tall sealed, expanding smoothly vertically to ~510px tall during peak magnetic lid levitation and crystal reveal) sits heroically centered above a soft iridescent caustic floor reflection, framed cleanly by generous obsidian gallery space and a crisp floating frosted-glass edition badge ('Aether Atelier · LIMITED EDITION · SERIES 01') anchored neatly below the reflection (~82% overall vertical visual dominance, zero overlap with the box or bottom-right capsule). On 9:16 and 390x844 portrait mobile, the isometric box scales gracefully to ~250px wide with crisp vertical headroom for the levitating lid and crystal medallion, legible >= 12px floating edition badge text, and >= 76px bottom safe clearance above the compact bottom-right floating capsule (pinned 16px inset, <= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D 3D isometric holographic composition on deep obsidian (#07080F): analytical multi-stop prismatic rainbow foil gradients sweeping smoothly with viewing phase across precision-beveled box planes, luminous magnetic seam filament, soft floor caustic reflection, depth-sorted faceted refractive 3D crystal award medallion, dual inclined front/back-interleaved glowing orbital rings, diamond starburst micro-glints, and frosted translucent glass edition badge. Zero external photos, 3D model files, bitmaps, or commercial brand packaging silhouettes.

## Shapes
- Border radius: Crisp beveled 3D isometric box edges with luminous specular corner highlights; 999px full capsule on the floating frosted-glass 'LIMITED EDITION · SERIES 01' badge, elliptical glowing orbital rings, and bottom-right floating action capsule; 16px crisp dark-glass corners on the Controls/Export popover; 8px on presets, inputs, and code drawer tabs. (token: `full`)

## Components
- Full-Bleed Deep Obsidian 3D Holographic Box Stage (Fixed 100vw x 100dvh deep obsidian (#07080F) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (scaled ~250px isometric box with generous vertical headroom for lid + crystal reveal, >= 12px badge text, and >= 76px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Foil Palette, Edition Badge & Export Popover (Fixed bottom-16 right-4 z-40 frosted-obsidian popover (bg-[#141726]/96 backdrop-blur-2xl border border-[#F8FAFC]/16 rounded-2xl p-4 shadow-2xl text-[#F8FAFC]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A0C16]/97 backdrop-blur-2xl border-l border-[#F8FAFC]/14 text-[#F8FAFC] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian (#07080F) 100dvh stage must center the 3D iridescent collector box and floating edition badge at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty dark obsidian canvas or faded-in silhouette during t = 0.00s–1.20s: the gleaming iridescent prismatic foil isometric collector box, glowing magnetic seam, soft floor reflection, and crisp floating 'LIMITED EDITION · SERIES 01' glass badge MUST already be luminous, razor-sharp, and centered at frame 0.
- Don't: NEVER allow the levitating lid, crystalline medallion, or orbiting light rings to clip outside the top viewport edge or collide with the floating edition badge at ANY timestamp t in [0, 8.0) on either 1440x900 desktop or 390x844 mobile.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real luxury brands, tech hardware manufacturers, or commercial packaging silhouettes, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean centered 3D box proportions on 390x844 mobile with >= 12px badge typography and >= 76px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderUnboxFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), pairing smooth cubic-quintic magnetic levitation curves with exact periodic 3D rotation of the faceted crystal medallion and orbiting rings.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.10s): NEVER open on an empty obsidian stage or faded-in silhouette! At t = 0.00s, the gleaming 3D iridescent isometric collector box is ALREADY centered, brightly illuminated with shifting rainbow Fresnel specular foil across its top, left, and right faces, a luminous cyan-magenta magnetic seam glowing crisp around its perimeter, a subtle reflective stage floor halo beneath it, and the frosted-glass 'LIMITED EDITION · SERIES 01' badge locked cleanly in frame.
- Phase 2 — Magnetic Lid Levitation & Prism Light Shaft (1.10s–2.60s): The magnetic seam intensifies briefly as the precision beveled lid smoothly levitates upward along delicate iridescent vertical shimmer filaments, hovering gracefully with a subtle 2-degree harmonic float tilt while a soft volumetric cyan-orchid light column emanates upward from the obsidian inner cradle.
- Phase 3 — Crystalline Award Medallion & Orbiting Light Rings (2.60s–5.60s): A sculpted 3D faceted crystalline award medallion (rotated cleanly across a full 360-degree turn with depth-sorted refractive rainbow glass facets and bright specular edge glints) ascends smoothly into the glowing space between base and hovering lid, encircled by two inclined counter-orbiting prismatic light rings rendered with true front/back depth interleaving and rising diamond dust motes.
- Phase 4 — Graceful Descent & Magnetic Reseal (5.60s–8.00s): The crystalline medallion glides smoothly back into the luminous velvet cradle as the orbiting rings taper into a compact specular spark, and the holographic lid descends gently to snap flush onto the collector box by t = 7.40s with a clean prismatic seam-lock ripple, holding poised through t = 8.00s in exact frame-0 parity. Under prefers-reduced-motion: reduce, pause deterministically at t = 4.10s (peak unboxed reveal with hovering lid, luminous crystal medallion, and orbiting rings) while scrubber, inputs, and exports remain fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D 3D isometric holographic composition on deep obsidian (#07080F): analytical multi-stop prismatic rainbow foil gradients sweeping smoothly with viewing phase across precision-beveled box planes, luminous magnetic seam filament, soft floor caustic reflection, depth-sorted faceted refractive 3D crystal award medallion, dual inclined front/back-interleaved glowing orbital rings, diamond starburst micro-glints, and frosted translucent glass edition badge. Zero external photos, 3D model files, bitmaps, or commercial brand packaging silhouettes.

## Tone
Sculptural luxury product-drop radiance — deep velvet obsidian darkness, razor-clean prismatic silver-rainbow foil bevels, refractive cut-crystal geometry, and floating frosted glass refinement.

---
— Prompt by VibeFather · https://vibefather.ai/t/holographic-product-box-unbox · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
