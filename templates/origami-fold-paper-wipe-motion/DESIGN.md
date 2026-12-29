---
name: "Origami Fold Paper Wipe Motion"
rounded: "none"
colors:
  pure_alabaster_paper: "#F8F8F6"
  sunlit_ridge_white: "#FFFFFF"
  soft_celadon_shadow: "#D8E2DC"
  deep_celadon_valley: "#B7C8BE"
  warm_parchment_crease: "#E8EAE5"
  charcoal_architectural_ink: "#1A1C1E"
  graphite_drafting_slate: "#5C646B"
  architectural_sage_confirm: "#2F7D6D"
typography:
  stark_geometric_architectural_title_lockups_scene_a_scene_b: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  controls_popover_inputs_palette_switchers_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  elevation_plate_ticks_fold_angle_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh pure alabaster cardstock (#F8F8F6) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, crisp sculpted Miura-ori origami polygon wings frame the left, right, and diagonal corners of an architectural aperture (~88% width x ~82% height), casting soft multi-plane celadon polygon shadows (#D8E2DC) inward toward the calm alabaster center where the stark Space Grotesk title lockup ('FOLDED SPACE · PAVILION 04') sits razor-sharp with fine hairline drafting crosshairs and corner fold-angle coordinates. During the fold wipe, an articulated 6-column x 4-row Miura-ori accordion curtain sweeps cleanly across the entire aperture with dynamic normal-lit facet shading. On 9:16 and 390x844 mobile portrait, the origami aperture refits cleanly into a vertical gallery poster composition (~92% width x ~78% height, >= 72px bottom safe clearance above the compact capsule) with bold crisp stacked uppercase headlines and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px razor-sharp crisp paper creases and exact polygonal origami vertices across the entire architectural stage (zero soft rounded corners inside the paper geometry); 999px full capsule on the bottom-right floating action capsule; 14px crisp corners on the alabaster Controls/Export popover; 8px on inputs, presets, and palette chips."
---

# Origami Fold Paper Wipe Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed pure alabaster cardstock (#F8F8F6) 60fps deterministic architectural Miura-ori origami paper-fold wipe transition for fictional architectural studio [BRAND] ('Atelier Ori'). Right at t = 0.00s, the sculptural composition is ALREADY crisp, dimensional, and unmistakable—never empty paper—featuring symmetrically hinged Miura-ori triangular and parallelogram paper planes casting soft celadon polygon shadows (#D8E2DC) across the alabaster stage to frame a stark geometric title lockup ('[SCENE_A_TITLE] · [SCENE_A_SUB]', default 'FOLDED SPACE · PAVILION 04') set in Charcoal Ink (#1A1C1E) with architectural hairline registration ticks. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the hinged Miura-ori facets articulate smoothly across the frame with physically inspired directional Lambertian shading (sunlit #FFFFFF ridges against celadon #D8E2DC and slate #C1CEC7 valley shadows) to fold-wipe cleanly from Scene A into Scene B ('[SCENE_B_TITLE] · [SCENE_B_SUB]', default 'ARCHITECTURAL LIGHT · FORM & SHADOW') and smoothly fold back to exact t = 0.00s geometry. On initial load, only the live 60fps origami architectural stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Architects, industrial design studios, museum exhibition curators, minimalist brand directors, and motion designers crafting tactile geometric paper-fold transitions.
- Tone: Architectural origami precision — sunlit pure alabaster paper, soft celadon polygon shadows, mathematical Miura-ori fold kinematics, crisp charcoal Swiss-geometric typography, and serene gallery restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pure Alabaster Paper** `#F8F8F6` — Full-bleed 100dvh matte architectural cardstock stage and lit flat origami facet face
- **Sunlit Ridge White** `#FFFFFF` — Upward-tilted origami mountain facet highlights catching raking gallery daylight
- **Soft Celadon Shadow** `#D8E2DC` — Signature cool celadon polygon shadows cast beneath lifted triangular paper wings and valley folds
- **Deep Celadon Valley** `#B7C8BE` — Steepest hinged paper underside shading during active mid-wipe accordion articulation
- **Warm Parchment Crease** `#E8EAE5` — Subtle recessed crease bevels, resting framing facets, and architectural elevation registration frame
- **Charcoal Architectural Ink** `#1A1C1E` — Stark geometric Space Grotesk title lockups ('FOLDED SPACE · PAVILION 04' & 'ARCHITECTURAL LIGHT')
- **Graphite Drafting Slate** `#5C646B` — Fine mountain/valley dashed crease hairlines, coordinate ticks, and subtle studio plate numbers
- **Architectural Sage Confirm** `#2F7D6D` — Active floating capsule highlight, live indicator dot, and Code Drawer copied confirmation

## Typography
- **Stark Geometric Architectural Title Lockups (Scene A & Scene B)** — Space Grotesk (OFL), weights 400/500/600/700. Self-host the font files.
- **Controls Popover Inputs, Palette Switchers & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Elevation Plate Ticks, Fold Angle Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pure alabaster cardstock (#F8F8F6) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, crisp sculpted Miura-ori origami polygon wings frame the left, right, and diagonal corners of an architectural aperture (~88% width x ~82% height), casting soft multi-plane celadon polygon shadows (#D8E2DC) inward toward the calm alabaster center where the stark Space Grotesk title lockup ('FOLDED SPACE · PAVILION 04') sits razor-sharp with fine hairline drafting crosshairs and corner fold-angle coordinates. During the fold wipe, an articulated 6-column x 4-row Miura-ori accordion curtain sweeps cleanly across the entire aperture with dynamic normal-lit facet shading. On 9:16 and 390x844 mobile portrait, the origami aperture refits cleanly into a vertical gallery poster composition (~92% width x ~78% height, >= 72px bottom safe clearance above the compact capsule) with bold crisp stacked uppercase headlines and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D matte alabaster cardstock grain (#F8F8F6), true 3D-projected Miura-ori triangular & parallelogram facet meshes with Lambertian directional lighting, soft layered celadon polygon cast shadows (#D8E2DC / #B7C8BE), crisp 1px mountain/valley crease hairlines, and architectural drafting registration ticks. Zero external paper textures, photos, or trademarks.

## Shapes
- Border radius: 0px razor-sharp crisp paper creases and exact polygonal origami vertices across the entire architectural stage (zero soft rounded corners inside the paper geometry); 999px full capsule on the bottom-right floating action capsule; 14px crisp corners on the alabaster Controls/Export popover; 8px on inputs, presets, and palette chips. (token: `none`)

## Components
- Full-Bleed Alabaster Miura-ori Origami Stage (Fixed 100vw x 100dvh pure alabaster cardstock (#F8F8F6) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop and 390x844 portrait mobile (clean stacked architectural poster framing with >= 12px elevation captions and >= 72px bottom safe clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Origami Scene, Paper Palette & Export Popover (Fixed bottom-16 right-4 z-40 alabaster architectural glass panel (bg-[#F8F8F6]/96 backdrop-blur-2xl border border-[#1A1C1E]/14 rounded-2xl p-4 shadow-2xl text-[#1A1C1E]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#16191B]/97 backdrop-blur-2xl border-l border-[#D8E2DC]/20 text-[#F8F8F6] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed pure alabaster (#F8F8F6) 100dvh stage must center the sculptural Miura-ori origami aperture and title lockup at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on empty flat alabaster paper or hidden text during t = 0.00s–1.20s: right at t = 0.00s, sculpted Miura-ori triangular facets with soft celadon polygon shadows (#D8E2DC) and the stark 'FOLDED SPACE · PAVILION 04' lockup MUST already be razor-sharp, dimensional, and unmistakable.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real architecture firms, museums, or paper brands, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, clean vertical architectural poster framing on 390x844 mobile with >= 12px elevation captions and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderOrigamiFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), mathematically guaranteed to return identically to t = 0.00s geometry at t = 8.00s.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.40s): NEVER open on flat blank paper! At t = 0.00s, sculpted Miura-ori triangular origami facets ALREADY frame the alabaster stage in crisp dimensional relief with sunlit #FFFFFF ridges, soft celadon polygon shadows (#D8E2DC), fine drafting valley/mountain crease lines, and the razor-sharp charcoal title lockup 'FOLDED SPACE · PAVILION 04'. Subtle breathing daylight shifts gently across the stationary facet normals from 0.00s–1.40s.
- Forward Hinged Miura-ori Fold Wipe (1.40s–3.40s): A staggered diagonal wave of hinged triangular and parallelogram paper facets unfolds across the aperture from left to right (eased with crisp architectural cubic-bezier kinematics), casting dynamic real-time directional celadon drop shadows and Lambertian shaded facets that smoothly clip-mask Scene A out and reveal Scene B ('ARCHITECTURAL LIGHT · FORM & SHADOW') behind the trailing crease edge.
- Scene B Architectural Hold (3.40s–5.40s): Scene B ('ARCHITECTURAL LIGHT · FORM & SHADOW') rests crisply centered framed by mirrored celadon-shaded origami wings in crisp open relief, with subtle elevation-angle light shimmer grazing the paper folds.
- Reverse Fold Wipe & Seamless Wrap (5.40s–8.00s): From 5.40s–7.40s the hinged Miura-ori facets smoothly fold back from right to left to uncover Scene A ('FOLDED SPACE · PAVILION 04'), settling gracefully between 7.40s–8.00s to exact t = 0.00s coordinates. Clicking the stage triggers an immediate smooth wipe advance; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 0.45s (crisp sculptural origami framing around 'FOLDED SPACE · PAVILION 04') while scrubber, text inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D matte alabaster cardstock grain (#F8F8F6), true 3D-projected Miura-ori triangular & parallelogram facet meshes with Lambertian directional lighting, soft layered celadon polygon cast shadows (#D8E2DC / #B7C8BE), crisp 1px mountain/valley crease hairlines, and architectural drafting registration ticks. Zero external paper textures, photos, or trademarks.

## Tone
Architectural origami precision — sunlit pure alabaster paper, soft celadon polygon shadows, mathematical Miura-ori fold kinematics, crisp charcoal Swiss-geometric typography, and serene gallery restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/origami-fold-paper-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
