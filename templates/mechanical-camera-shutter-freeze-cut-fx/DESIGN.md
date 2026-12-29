---
name: "Mechanical Camera Shutter Freeze Cut FX"
rounded: "none"
colors:
  darkroom_obsidian: "#0B0B0D"
  editorial_ivory_paper: "#F3EFE6"
  anodized_titanium_blade: "#272A30"
  machined_edge_silver: "#7D838F"
  tungsten_strobe_flash: "#FFFDF7"
  optical_tally_crimson: "#D92B2B"
typography:
  runway_editorial_display: { family: "Bodoni Moda", weights: [600, 700] }
  minimal_drawer_ui_labels: { family: "Inter", weights: [400, 500, 600] }
  optical_telemetry_sprocket_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100vh optical viewfinder stage; viewfinder crop frame inset 36px on 1440x900 desktop and 18px on 390x844 mobile; bottom-right floating control pill inset 16px."
radius: "Precision 0px–2px architectural corners on viewfinder reticles, contact-sheet frames, and 35mm sprocket holes; 9999px capsule on the bottom-right control pill and 14px radius on collapsible drawers."
---

# Mechanical Camera Shutter Freeze Cut FX — Design System

## Overview
A flagship pure full-viewport 100vw x 100vh runway-lookbook motion block combining an articulated multi-blade mechanical camera iris shutter snap, tungsten strobe exposure flash, optical viewfinder HUD, and silver-halide contact-sheet freeze-frame hold for [BRAND], driven by deterministic 60fps renderAt(t), optional two-stage Web Audio mechanical shutter clicks, live customization, offline 60fps WebM and 2x PNG export, and Web/HyperFrames/Remotion code tabs.

- Audience: Fashion filmmakers, creative directors, luxury brand designers, and video editors crafting tactile mechanical freeze-frame cuts for lookbooks and launch reels.
- Tone: High-fashion darkroom editorial precision—tactile anodized steel, warm tungsten light, silver-halide contrast, and restrained runway poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Darkroom Obsidian** `#0B0B0D` — Primary full-viewport optical viewfinder stage and deep runway shadow backdrop
- **Editorial Ivory Paper** `#F3EFE6` — High-contrast runway serif headlines, freeze-frame highlight stock, and crisp viewfinder markings
- **Anodized Titanium Blade** `#272A30` — Brushed metallic iris shutter leaves with machined edge specular bevels
- **Machined Edge Silver** `#7D838F` — Chamfered leading edges of each overlapping shutter blade and pivot pin highlights
- **Tungsten Strobe Flash** `#FFFDF7` — Split-second exposure strobe bloom immediately following iris closure
- **Optical Tally Crimson** `#D92B2B` — Autofocus lock indicator, recording tally dot, and contact-sheet proof stamp accent

## Typography
- **Runway Editorial Display** — Bodoni Moda (OFL), weights 600/700. Self-host the font files.
- **Minimal Drawer UI & Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Optical Telemetry & Sprocket Codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh optical viewfinder stage; viewfinder crop frame inset 36px on 1440x900 desktop and 18px on 390x844 mobile; bottom-right floating control pill inset 16px.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural HTML5 Canvas 2D luxury editorial art direction: sculpted chiaroscuro spotlight beams, geometric architectural drapery arcs, hard-key prism shadows, articulated multi-blade anodized iris aperture with brushed bevel shading, 35mm contact-sheet sprockets, and deterministic organic silver-halide film grain — zero external stock photographs or real hardware silhouettes.

## Shapes
- Border radius: Precision 0px–2px architectural corners on viewfinder reticles, contact-sheet frames, and 35mm sprocket holes; 9999px capsule on the bottom-right control pill and 14px radius on collapsible drawers. (token: `none`)

## Components
- Pure Full-Viewport Mechanical Shutter & Lookbook Stage (Full-screen DPR-aware `<canvas>` (`100vw x 100vh`). On 1440x900 desktop, editorial serif headlines command ~92px scale centered inside generous darkroom negative space while the circular iris barrel diameter spans the viewport diagonal so closed blades seal edge-to-edge completely. On 390x844 mobile portrait, automatically scales serif typography to ~44px–52px with clean two-line balance, streamlines optical telemetry into a crisp single left-aligned readout (`f/1.8 · 1/2000 · ISO 400`), and guarantees zero overlap with the bottom-right control pill.)
- Minimal Floating Bottom-Right Control Pill (Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/14 bg-[#111216]/88 text-[#F3EFE6] backdrop-blur-md px-3 py-1.5 shadow-2xl, constrained cleanly inside `calc(100vw - 32px)` on 390px mobile.)
- Collapsible Live Customize & Offline Export Drawer (Anchored above the bottom-right pill (`w-[348px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-white/14 bg-[#111216]/96 text-[#F3EFE6] backdrop-blur-xl p-4 shadow-2xl`).)
- Collapsible Web, HyperFrames & Remotion Code Drawer (Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-white/14 bg-[#0D0E12]/97 text-[#F3EFE6] backdrop-blur-xl overflow-hidden shadow-2xl`).)

## Do's and Don'ts
- Don't: Do not add any persistent headers, sidebars, footers, marketing copy blocks, or external image embeds around the viewfinder stage.
- Don't: Do not omit `data-vf-stage-chrome` on the outer wrapper enclosing the floating bottom-right control pill and all collapsible Customize, Export, and Code drawers.
- Don't: Do not open on a dark closed-shutter or empty frame at t=0; t=0 must display the full illuminated editorial Plate A framed cleanly inside the optical viewfinder and subtly visible iris collar.
- Don't: Do not depict any real camera manufacturer logos, trademarked viewfinder brand badges, real model likenesses, recognizable hardware silhouettes, calendar dates/years, or competitor names.
- Don't: Do not use non-deterministic Math.random() per frame; derive film grain patterns and micro-recoil deterministically from `t` so window.__vfRenderAt(t) and 60fps WebM exports stay repeatable.
- Don't: Do not auto-play Web Audio without a user click on the mute/unmute toggle; never emit source maps or backend calls; guarantee zero console errors at 1440x900 and 390x844.

## Motion
- Deterministic 4.5-second seamless editorial freeze-cut cycle anchored on full high-fashion viewfinder visibility right at t=0.00s.
- Phase 1 (0.00s–1.05s): Live Runway Viewfinder — Plate A ('[SCENE_A_TITLE]') glows through dramatic sculpted chiaroscuro light cones and drifting sculptural silk-arch geometry; the brushed 9-blade iris collar subtly frames the outer lens corners at 88% open while the center split-prism focus reticle aligns smoothly and the crimson tally indicator pulses.
- Phase 2 (1.05s–1.24s): Mechanical Iris Shutter Snap — all N articulated blades (default 9, configurable 6–12) whip shut radially along overlapping curved pivot arcs in 190ms using a crisp snap-in curve, casting dynamic inter-blade shadows and metallic glints before sealing into a razor-tight central star vertex.
- Phase 3 (1.24s–1.44s): Tungsten Strobe Flash Bloom — high-key warm #FFFDF7 optical overexposure flash peaks sharply and decays with subtle radial halation.
- Phase 4 (1.44s–2.75s): Silver-Halide Freeze-Frame Hold — crisp high-contrast Plate B ('[SCENE_B_TITLE]') freezes inside a bordered monochrome contact-sheet mount with 35mm film edge sprocket holes, stamped proof index 'FREEZE // 24A', subtle 120ms mechanical camera-slap micro-recoil settling to dead-still, and living deterministic film grain.
- Phase 5 (2.75s–4.50s): Iris Re-Cock & Reopen — overlapping titanium blades smoothly sweep back open (2.75s–3.15s) revealing live Plate A with brief exposure settle and crisp focus-lock confirmation returning seamlessly to t=0.00s.

## Imagery
100% procedural HTML5 Canvas 2D luxury editorial art direction: sculpted chiaroscuro spotlight beams, geometric architectural drapery arcs, hard-key prism shadows, articulated multi-blade anodized iris aperture with brushed bevel shading, 35mm contact-sheet sprockets, and deterministic organic silver-halide film grain — zero external stock photographs or real hardware silhouettes.

## Tone
High-fashion darkroom editorial precision—tactile anodized steel, warm tungsten light, silver-halide contrast, and restrained runway poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-camera-shutter-freeze-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
