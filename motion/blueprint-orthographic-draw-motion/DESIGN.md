---
name: "Blueprint Orthographic Draw Motion"
rounded: "none"
colors:
  cyanotype_prussian_blue: "#0A2540"
  deep_drafting_cobalt: "#071B30"
  technical_chalk_white: "#F0F7FF"
  drafting_grid_hairline: "#3B6C9E"
  luminous_cad_cyan: "#38BDF8"
  pale_blueprint_ice: "#BAE6FD"
  revision_amber_signal: "#FBBF24"
  muted_blueprint_steel: "#7FA8CE"
typography:
  architectural_elevation_heading_cantilever_pavilion_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_popover_labels_presets_action_capsule: { family: "Inter", weights: [400, 500, 600] }
  cad_dimension_readouts_14_400_mm_4_800_mm_scale_1_50_crosshair_coordinates_code_drawer: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh cyanotype Prussian blue (#0A2540) drafting sheet with zero scroll and zero permanent headers, sidebars, or footers. Crisp 1px architectural drafting gridlines (minor 24px, major 120px) and perimeter blueprint margin frame (24px inset with alphanumeric coordinate ticks A–F / 01–08) surround the heroically centered modernist cantilevered pavilion orthographic elevation (~820px wide x 340px tall on 1440x900 desktop, occupying >= 84% visual dominance). Horizontal total-span dimension arrow ('14,400 mm') sits cleanly above the roof cantilever, vertical elevation arrow ('4,800 mm') flanks the right structural bay, and a compact crisp engineering title legend ('[DRAWING_TITLE]', 'SCALE 1:50', '[REVISION_CODE]') anchors cleanly along the bottom-left drafting margin, far clear of the collapsed bottom-right capsule (16px inset, <= 40px tall). On 9:16 and 390x844 portrait mobile, the orthographic pavilion elevation scales cleanly to ~88% viewport width centered vertically with crisp legible >= 11px dimension callouts, simplified perimeter ticks, and >= 76px bottom safe clearance above the compact icon-only capsule."
radius: "0px razor-sharp rectilinear CAD drafting lines, right-angle dimension witness ticks, and engineering title-block border corners; 999px full capsule on the bottom-right floating action capsule; 14px sleek drafting-glass corners on the Controls/Export popover; 6px on presets and input fields."
---

# Blueprint Orthographic Draw Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed cyanotype Prussian blue (#0A2540) 60fps deterministic architectural drafting and CAD orthographic elevation motion block for fictional architecture studio [BRAND] ('Halcyon Drafting'). Right at t = 0.00s, the precision architectural composition is ALREADY unmistakably drawn and crisp—never opening on an empty grid—featuring fine 1px white major/minor drafting gridlines, coordinate border ticks, a sleek modernist cantilevered pavilion orthographic elevation (slender roof canopy, glass curtain-wall mullions, steel pilotis columns, cantilevered terrace slab, subterranean footing datum), and crisp monospace drafting title callouts ('[DRAWING_TITLE]', default 'CANTILEVER PAVILION · SOUTH ELEVATION'). Across a seamless 7.5-second deterministic loop exposed via window.__vfSeek(t), a glowing cyan drafting crosshair (#38BDF8) with live X/Y coordinate readouts sweeps smoothly across key structural axes, animating precision dimension extension arrows ('14,400 mm', '4,800 mm', 'SCALE 1:50' from [SPAN_DIMENSIONS]), diagonal structural section hatching, and technical revision badges ('[REVISION_CODE]', default 'SHEET A-102 · REV C · VERIFIED') before looping cleanly back to t = 0.00s. On initial load, only the live 60fps blueprint drafting stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Architects, industrial and hardware designers, engineering teams, creative developers, and technical founders showcasing precision craftsmanship and structural blueprints.
- Tone: Architectural cyanotype drafting precision — deep Prussian blueprint paper, razor-fine 1px technical white ink lines, luminous cyan CAD crosshair telemetry, and disciplined monospace engineering rigor.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cyanotype Prussian Blue** `#0A2540` — Full-bleed 100dvh authentic cyanotype architectural blueprint sheet canvas
- **Deep Drafting Cobalt** `#071B30` — Subtle recessed blueprint sheet edge vignette and dark drafting popover surface
- **Technical Chalk White** `#F0F7FF` — Primary crisp 1.5px orthographic pavilion structural linework, dimension arrows, and display headings
- **Drafting Grid Hairline** `#3B6C9E` — Crisp 1px major/minor orthographic drafting gridlines and dashed construction axes
- **Luminous CAD Cyan** `#38BDF8` — Glowing drafting crosshair beam, active axis highlight, animated measurement ticks, and active capsule button
- **Pale Blueprint Ice** `#BAE6FD` — Secondary glazed curtain-wall mullions, diagonal hatch fill, and subtle elevation shading lines
- **Revision Amber Signal** `#FBBF24` — Focused technical revision callout node dot and verified datum tag highlight
- **Muted Blueprint Steel** `#7FA8CE` — Coordinate ruler indices (A1–H6), elevation datum ticks, and secondary metadata

## Typography
- **Architectural Elevation Heading ('CANTILEVER PAVILION') & Section Labels** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover Labels, Presets & Action Capsule** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **CAD Dimension Readouts ('14,400 mm', '4,800 mm', 'SCALE 1:50'), Crosshair Coordinates & Code Drawer** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh cyanotype Prussian blue (#0A2540) drafting sheet with zero scroll and zero permanent headers, sidebars, or footers. Crisp 1px architectural drafting gridlines (minor 24px, major 120px) and perimeter blueprint margin frame (24px inset with alphanumeric coordinate ticks A–F / 01–08) surround the heroically centered modernist cantilevered pavilion orthographic elevation (~820px wide x 340px tall on 1440x900 desktop, occupying >= 84% visual dominance). Horizontal total-span dimension arrow ('14,400 mm') sits cleanly above the roof cantilever, vertical elevation arrow ('4,800 mm') flanks the right structural bay, and a compact crisp engineering title legend ('[DRAWING_TITLE]', 'SCALE 1:50', '[REVISION_CODE]') anchors cleanly along the bottom-left drafting margin, far clear of the collapsed bottom-right capsule (16px inset, <= 40px tall). On 9:16 and 390x844 portrait mobile, the orthographic pavilion elevation scales cleanly to ~88% viewport width centered vertically with crisp legible >= 11px dimension callouts, simplified perimeter ticks, and >= 76px bottom safe clearance above the compact icon-only capsule.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D cyanotype Prussian blue (#0A2540) architectural CAD blueprint drawing: half-pixel snapped 1px white major/minor drafting gridlines, coordinate margin frame, detailed modernist cantilevered pavilion orthographic elevation (roof slab profile, steel I-beam fascia, slender pilotis columns, glazed facade mullions, interior stair silhouette, recessed terrace steps, subterranean foundation footings with ground hatch), glowing cyan drafting crosshair with millimeter telemetry, animated architectural dimension arrows, and technical revision callouts. Zero external vector files, photos, or commercial CAD trademarks.

## Shapes
- Border radius: 0px razor-sharp rectilinear CAD drafting lines, right-angle dimension witness ticks, and engineering title-block border corners; 999px full capsule on the bottom-right floating action capsule; 14px sleek drafting-glass corners on the Controls/Export popover; 6px on presets and input fields. (token: `none`)

## Components
- Full-Bleed Cyanotype 60fps CAD Elevation Stage (Fixed 100vw x 100dvh cyanotype Prussian blue (#0A2540) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop and 390x844 portrait mobile (crisp scaled elevation with legible dimension callouts, clean title stamp, and >= 76px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Elevation Specs, Blueprint Palette & Export Popover (Fixed bottom-16 right-4 z-40 deep drafting-cobalt glass panel (bg-[#071B30]/96 backdrop-blur-2xl border border-[#BAE6FD]/22 rounded-2xl p-4 shadow-2xl text-[#F0F7FF]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#061526]/97 backdrop-blur-2xl border-l border-[#BAE6FD]/18 text-[#F0F7FF] with sticky tab switcher header and independently scrollable IBM Plex Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed cyanotype Prussian blue (#0A2540) 100dvh stage must center the modernist pavilion orthographic elevation and drafting callouts at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty blue grid or hidden structural elevation during t = 0.00s–1.20s: right at t = 0.00s, the crisp 1px white drafting gridlines, full modernist pavilion orthographic elevation, glowing cyan crosshair, and clear technical dimensions ('14,400 mm', '4,800 mm', 'SCALE 1:50') MUST already be sharply visible and aligned.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never replicate real famous buildings, real CAD vendor logos, or copyrighted blueprints, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp centered mobile proportions at 390x844 with zero text overlap and >= 76px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.5-second cycle (450 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderBlueprintFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every 1px hairline stroke, crosshair axis intersection, dimension arrow extension, and revision callout node is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on an empty blue grid! Right at t = 0.00s, the crisp 1px white drafting gridlines, blueprint margin frame, full modernist cantilevered pavilion orthographic elevation, primary structural axes, and core engineering title block ('CANTILEVER PAVILION · SOUTH ELEVATION', 'SCALE 1:50') are ALREADY crisply drawn, luminous, and unmistakable.
- Phase 1 — Horizontal Axis Crosshair Sweep & Span Lock (0.00s–2.60s): The glowing cyan CAD crosshair (#38BDF8) with real-time X/Y millimeter readout glides crisply from structural column Grid A across the cantilevered roof beam to Grid E, sequentially snapping luminous cyan snap-nodes onto each structural junction while extending the top '14,400 mm' horizontal dimension line and crisp 45-degree architectural tick marks.
- Phase 2 — Vertical Elevation Sweep & Structural Hatch Reveal (2.60s–5.00s): The cyan drafting crosshair tracks smoothly vertically along the cantilevered right bay from foundation datum (0.00 m) to roof parapet, animating the vertical '4,800 mm' elevation dimension arrow, unveiling subtle 45-degree diagonal glass-curtain and concrete-footing section hatches, and locking in two crisp technical revision callout leaders ('CANTILEVER 3,200 mm', 'SHEET A-102 · REV C · VERIFIED') accented with Revision Amber Signal (#FBBF24) dots.
- Phase 3 — Blueprint Telemetry Hold & Seamless Periodic Wrap (5.00s–7.50s): From 5.00s–6.40s the complete annotated orthographic elevation, dimension lines, and revision tags hold in razor-sharp precision while a subtle cyan scan-pulse glides across the roofline; from 6.40s–7.50s the crosshair sweeps effortlessly back to Grid A and secondary transient highlight glows smoothly reset to exact t = 0.00s parity (never erasing the pavilion elevation) for an imperceptible loop. Clicking the blueprint stage cycles the 3 architectural elevation presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 5.40s (full annotated elevation, all dimension arrows and revision callouts locked) while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D cyanotype Prussian blue (#0A2540) architectural CAD blueprint drawing: half-pixel snapped 1px white major/minor drafting gridlines, coordinate margin frame, detailed modernist cantilevered pavilion orthographic elevation (roof slab profile, steel I-beam fascia, slender pilotis columns, glazed facade mullions, interior stair silhouette, recessed terrace steps, subterranean foundation footings with ground hatch), glowing cyan drafting crosshair with millimeter telemetry, animated architectural dimension arrows, and technical revision callouts. Zero external vector files, photos, or commercial CAD trademarks.

## Tone
Architectural cyanotype drafting precision — deep Prussian blueprint paper, razor-fine 1px technical white ink lines, luminous cyan CAD crosshair telemetry, and disciplined monospace engineering rigor.

---
— Prompt by VibeFather · https://vibefather.ai/t/blueprint-orthographic-draw-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
