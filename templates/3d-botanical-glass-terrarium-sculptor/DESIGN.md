---
name: "3D Botanical Glass Terrarium Sculptor"
rounded: "full"
colors:
  archival_linen: "#F4EFE6"
  warm_parchment_plinth: "#E7DEC9"
  frosted_vellum_glass: "#FAF7F1"
  conservatory_emerald: "#1F5E43"
  burnished_brass: "#B67A34"
  sunlit_chartreuse: "#65AA4B"
  dewdrop_mist_teal: "#2E8B8B"
  forest_espresso_ink: "#1E241E"
typography:
  atelier_headings_vessel_titles_keepsake_print_serif: { family: "Fraunces", weights: [500, 600, 700] }
  tactile_studio_controls_species_cards_microclimate_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  humidity_percentages_dew_point_solar_hour_specimen_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh warm-paper WebGL studio stage with 16px edge-safe HUD margins on desktop (12px on mobile). Keep at least 68% of the desktop viewport cleanly unobstructed with the glass terrarium centered optically inside the open stage; 54px top atelier bar, 272px bottom-left strata & microclimate card, and a collapsible 316px tabbed right-side Studio Sculptor drawer."
radius: "12px frosted vellum glass studio cards, 8px tactile specimen palette buttons and inner tabs, 9999px floating camera pills and microclimate status badges."
---

# 3D Botanical Glass Terrarium Sculptor — Design System

## Overview
Build a serene, tactile Three.js 3D geometric glass botanical terrarium sculptor and closed-ecosystem microclimate simulator for [BRAND]. Set on a sunlit warm-paper architectural studio tabletop, the interactive WebGL centerpiece showcases [VESSEL_TITLE] with switchable faceted brass-and-glass vessels, four visible substrate layers (river pebbles, activated charcoal, sphagnum moss, and contoured dark loam), interactive click-to-plant and transform sculpting for procedural 3D fern fronds, velvet moss mounds, weathered driftwood, slate stones, and miniature mushrooms, live mist spritz bursts, humidity condensation droplets and solar-hour lighting transitions, subtle Web Audio mist spritz and conservatory ambience, and offline 2x PNG keepsake render export plus JSON arrangement save/load.

- Audience: Creative developers, interactive 3D designers, botanical artists, calm-web enthusiasts, and portfolio visitors exploring tactile procedural WebGL craft.
- Tone: Serene, tactile, architectural, editorial, botanically precise, calm and unhurried with zero hype or filler.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Linen** `#F4EFE6` — Sunlit warm-paper studio backdrop and keepsake print mat background
- **Warm Parchment Plinth** `#E7DEC9` — Soft drafting tabletop gradient, subtle horizon shadow plane, and recessed control tracks
- **Frosted Vellum Glass** `#FAF7F1` — Translucent glass HUD panels and tabbed studio sculptor drawer (86% opacity with soft warm-bronze border)
- **Conservatory Emerald** `#1F5E43` — Primary hero botanical accent across arching fern fronds, deep moss foliage, and primary studio buttons
- **Burnished Brass** `#B67A34` — Secondary hero accent across soldered geodesic vessel seams, rim rings, active brass indicators, and tactile slider detents
- **Sunlit Chartreuse** `#65AA4B` — Backlit young fern pinnae tips, sunlit cushion moss highlights, and thriving ecosystem balance indicator
- **Dewdrop Mist Teal** `#2E8B8B` — Active mist spritz controls, condensation humidity gauges, and 3D soil placement selection halo
- **Forest Espresso Ink** `#1E241E` — Primary high-contrast typography and archival specimen labels (exceeds WCAG AA contrast on warm paper and vellum glass)

## Typography
- **Atelier headings, vessel titles & keepsake print serif** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Tactile studio controls, species cards & microclimate notes** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Humidity percentages, dew point, solar hour & specimen metrics** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm-paper WebGL studio stage with 16px edge-safe HUD margins on desktop (12px on mobile). Keep at least 68% of the desktop viewport cleanly unobstructed with the glass terrarium centered optically inside the open stage; 54px top atelier bar, 272px bottom-left strata & microclimate card, and a collapsible 316px tabbed right-side Studio Sculptor drawer.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D botanical, mineral, and brass-glass geometry, custom GLSL Fresnel + Voronoi condensation glass shader, runtime-generated HTML5 CanvasTexture PBR maps (rich dark loam humus grain, sphagnum fiber band, weathered driftwood bark grooves, velvet moss micro-fuzz, slate rock striations, soft mist/dust particle sprites), inline SVG botanical prism emblem, and Lucide icons. Zero external images, HDRIs, or remote assets.

## Shapes
- Border radius: 12px frosted vellum glass studio cards, 8px tactile specimen palette buttons and inner tabs, 9999px floating camera pills and microclimate status badges. (token: `full`)

## Components
- Full-Viewport 3D Sunlit Botanical Glass Terrarium Stage (Fixed 100vw x 100dvh full-bleed WebGL stage (z-0) with smooth damped OrbitControls (drag to orbit, scroll zoom clamped 4.2–14.5 units, polar angle clamped above tabletop). Apply a subtle horizontal camera view offset when the right-side desktop drawer is open so the vessel remains optically centered inside the unobstructed left-center canvas. Support keyboard shortcuts: Space to fire Mist Spritz, 1–4 camera views, G toggle Cutaway Glass, Delete/Backspace remove selected specimen, Z undo last edit, H toggle Studio UI.)
- Top Atelier Command & Microclimate Bar (Fixed top bar (54px desktop height, compact 2-row responsive header on 390px mobile that preserves [BRAND], [VESSEL_TITLE], and live Humidity/Solar badge without crowding), flex justify-between items-center, backdrop-blur-md bg-[#FAF7F1]/86 border border-[#B67A34]/25 shadow-sm rounded-xl mx-4 mt-3 px-4 z-20.)
- Bottom-Left Substrate Strata & Microclimate Card (Fixed bottom-4 left-4 w-[274px] hidden md:block bg-[#FAF7F1]/86 backdrop-blur-md border border-[#B67A34]/25 shadow-sm rounded-xl p-3.5 z-20.)
- Bottom-Center Architectural Camera & Vessel Bar (Fixed bottom-4 left-1/2 -translate-x-1/2 hidden md:flex items-center gap-1.5 bg-[#FAF7F1]/86 backdrop-blur-md border border-[#B67A34]/25 shadow-sm rounded-full px-2.5 py-1.5 z-20.)
- Collapsible Right-Side Tabbed Studio Sculptor Drawer (Fixed top-[78px] right-4 bottom-4 w-[316px] flex flex-col bg-[#FAF7F1]/88 backdrop-blur-md border border-[#B67A34]/25 shadow-md rounded-xl overflow-hidden z-20 on desktop; on mobile (<768px), opens smoothly as a slide-up bottom sheet (max-h-[68dvh] inset-x-3 bottom-3) triggered from a dedicated labeled mobile bottom action dock ('Mist', 'Sculpt', 'Cutaway', 'Export' with short text captions + >=44px targets and a horizontally scrollable camera chip row above it, zero horizontal overflow).)
- Procedural Web Audio Conservatory Foley Engine (Toggled from the top atelier bar Audio button plus a soft volume slider inside the Climate tab.)

## Do's and Don'ts
- Don't: No backend, API calls, external CDN scripts, Google Fonts links, remote HDRIs, remote 3D models, stock photography, or external audio files.
- Don't: No calendar years (such as 2024, 2025, 2026, 2027) or calendar dates anywhere in the UI, keepsake print exports, JSON saves, or studio colophons — show Solar Hour (e.g. 10:30 AM) and archival edition numbers only.
- Don't: No real plant brands, botanical gardens, or commercial glassware trademarks or silhouettes.
- Don't: No HalfFloatType/FloatType render targets, PMREMGenerator RoomEnvironment, or MeshPhysicalMaterial transmission passes that can fail or render black screens in headless Chromium WebGL; always enable preserveDrawingBuffer: true on WebGLRenderer.
- Don't: No source maps in dist/, no src/ copied into dist/, and keep total dist/ size well under 20 MB.
- Don't: No clipped drawer controls at 1440x900 desktop, no unlabeled icon-only buttons on 390x844 mobile, no mismatched active preset highlights, and zero horizontal overflow on desktop or mobile.
- Don't: No empty terrarium on initial load, zero console errors or WebGL warnings, and never start Web Audio before a user gesture.
- Don't: No mention of VibeFather anywhere inside the site except the optional [CREDIT] link, and never mention any third-party template library or competitor.

## Motion
- Smooth damped OrbitControls orbiting with gentle spring-eased transitions (0.85s cubic ease-out) across 4 architectural camera views (Atelier 3/4, Canopy Macro, Strata Side, Top Plan).
- Tactile spring pop-in animation (0.38s overshoot ease) whenever a new 3D botanical or hardscape specimen is planted on the loam bed, paired with gentle micro-breeze frond sway when misted.
- Billowing translucent mist spritz particle cloud rising and settling inside the glass dome over 2.6 seconds, dynamically increasing interior condensation dew-droplet intensity on the glass shader.
- Continuous real-time solar arc sweep shifting directional sun shadow angle, sky warmth (dawn mist through golden hour to conservatory dusk), glass specular window highlights, and drifting warm sunlit dust motes.

## Imagery
100% procedural Three.js 3D botanical, mineral, and brass-glass geometry, custom GLSL Fresnel + Voronoi condensation glass shader, runtime-generated HTML5 CanvasTexture PBR maps (rich dark loam humus grain, sphagnum fiber band, weathered driftwood bark grooves, velvet moss micro-fuzz, slate rock striations, soft mist/dust particle sprites), inline SVG botanical prism emblem, and Lucide icons. Zero external images, HDRIs, or remote assets.

## Tone
Serene, tactile, architectural, editorial, botanically precise, calm and unhurried with zero hype or filler.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-botanical-glass-terrarium-sculptor · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
