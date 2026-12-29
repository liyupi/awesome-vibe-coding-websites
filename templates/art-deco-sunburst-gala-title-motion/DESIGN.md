---
name: "Art Deco Sunburst Gala Title Motion"
rounded: "none"
colors:
  obsidian_emerald_void: "#0B1211"
  deep_malachite_velvet: "#12211E"
  champagne_gold: "#D8B25C"
  burnished_antique_brass: "#A68236"
  specular_brass_highlight: "#FFF1C2"
  ivory_gala_ink: "#FAF3E0"
  muted_bronze_gold: "#8A7344"
  emerald_sync_confirm: "#10B981"
typography:
  regal_wide_tracked_art_deco_gala_display_serif: { family: "Cinzel", weights: [500, 600, 700] }
  controls_popover_inputs_palettes_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  frame_counter_slide_over_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian-emerald (#0B1211) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the stepped double champagne-gold Art Deco architectural frame occupies ~86% width x ~80% height centered symmetrically: intricate stepped ziggurat corners anchor all four edges, the slowly rotating 24-ray geometric sunburst radiates smoothly from dead center behind a soft velvety obsidian-emerald contrast medallion, and wide-tracked Cinzel lettering ('GRAND PREMIERE · ACT I') sits poised at optical center with generous air above and below. On 9:16 and 390x844 portrait mobile, the gala card refits cleanly into a regal vertical theater playbill frame (~90% width x ~76% height, >= 72px bottom safe clearance above the compact capsule) stacking 'GRAND' / 'PREMIERE' over an ornate golden diamond rule and '· ACT I ·' with >= 12px house captions and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "0px crisp architectural stepped right-angles and 45-degree diamond bevels on all Art Deco double borders, corner ziggurats, and sunburst fan geometry (zero soft rounded corners inside the historic ornament); 999px full-pill corners on the bottom-right floating action capsule; 14px crisp corners on the dark obsidian Controls/Export popover; 8px on palette chips, inputs, and code drawer tabs."
---

# Art Deco Sunburst Gala Title Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian-emerald (#0B1211) 60fps deterministic Art Deco film festival & gala title card framed by stepped double champagne-gold borders (#D8B25C), corner ziggurat chevrons, and a slowly rotating geometric golden sunburst fan behind regal wide-tracked Cinzel serif lettering ('[TITLE_MAIN]' paired with '[ACT_LABEL]', default 'GRAND PREMIERE · ACT I'). At t = 0.00s, the entire opulent black-and-gold gala composition is ALREADY illuminated, grandly balanced, and razor-sharp—with double-stepped architectural brass borders, radiating sunburst symmetry rays softened behind a deep obsidian-emerald contrast medallion, crisp gilded ivory serif display lettering, fine geometric diamond dividers, and drifting golden dust motes. Over a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the 24-ray geometric Art Deco sunburst rotates seamlessly by one exact symmetry interval (15 degrees) while luminous specular brass light beams sweep diagonally across the borders and letterforms and golden dust motes float serenely through the frame. On initial load, only the live 60fps Art Deco gala stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Film festival organizers, luxury hospitality brands, award show producers, theater directors, and editorial filmmakers crafting opulent Art Deco title cards.
- Tone: Opulent Jazz-Age cinema prestige — deep obsidian-emerald velvet, architectural stepped champagne-gold geometry, burnished brass specular light beams, regal engraved serif poise, and hushed theatrical glamour.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Emerald Void** `#0B1211` — Full-bleed 100dvh velvet obsidian-emerald gala ground and center contrast medallion
- **Deep Malachite Velvet** `#12211E` — Rich radial inner glow illuminating the geometric sunburst fan from the center
- **Champagne Gold** `#D8B25C` — Signature stepped double Art Deco borders, corner ziggurat chevrons, and primary sunburst fan geometry
- **Burnished Antique Brass** `#A68236` — Secondary recessed border hairlines, alternating deep sunburst rays, and engraved ornament depth
- **Specular Brass Highlight** `#FFF1C2` — Luminous sweeping diagonal brass light beams, diamond keystone glints, and bright floating dust motes
- **Ivory Gala Ink** `#FAF3E0` — Regal wide-tracked Cinzel serif headline ink delivering crisp museum-grade legibility
- **Muted Bronze Gold** `#8A7344` — Subtle architectural inner ticks, lower house crest caption, and fine geometric filigree
- **Emerald Sync Confirm** `#10B981` — Subtle live playback indicator dot and Code Drawer copied check confirmation

## Typography
- **Regal Wide-Tracked Art Deco Gala Display Serif** — Cinzel (OFL), weights 500/600/700. Self-host the font files.
- **Controls Popover Inputs, Palettes & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Frame Counter & Slide-Over Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian-emerald (#0B1211) stage with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the stepped double champagne-gold Art Deco architectural frame occupies ~86% width x ~80% height centered symmetrically: intricate stepped ziggurat corners anchor all four edges, the slowly rotating 24-ray geometric sunburst radiates smoothly from dead center behind a soft velvety obsidian-emerald contrast medallion, and wide-tracked Cinzel lettering ('GRAND PREMIERE · ACT I') sits poised at optical center with generous air above and below. On 9:16 and 390x844 portrait mobile, the gala card refits cleanly into a regal vertical theater playbill frame (~90% width x ~76% height, >= 72px bottom safe clearance above the compact capsule) stacking 'GRAND' / 'PREMIERE' over an ornate golden diamond rule and '· ACT I ·' with >= 12px house captions and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D Art Deco black-and-gold gala title card on deep obsidian-emerald (#0B1211): architectural stepped double champagne-gold (#D8B25C) borders with ziggurat corner flourishes, rotating 24-ray geometric Deco sunburst fan with stepped fan arcs, luminous diagonal specular brass highlight beams, 42 floating golden dust motes, and regal wide-tracked Cinzel serif typography. Zero external gold textures, photos, or trademarked festival marks.

## Shapes
- Border radius: 0px crisp architectural stepped right-angles and 45-degree diamond bevels on all Art Deco double borders, corner ziggurats, and sunburst fan geometry (zero soft rounded corners inside the historic ornament); 999px full-pill corners on the bottom-right floating action capsule; 14px crisp corners on the dark obsidian Controls/Export popover; 8px on palette chips, inputs, and code drawer tabs. (token: `none`)

## Components
- Full-Bleed Obsidian-Emerald Art Deco Sunburst Stage (Fixed 100vw x 100dvh deep obsidian-emerald (#0B1211) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (regal vertical Deco playbill card with stacked serif display type, >= 12px captions, and >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Gala Palette, Serif Title & Export Popover (Fixed bottom-16 right-4 z-40 obsidian-gold glass panel (bg-[#0E1715]/96 backdrop-blur-2xl border border-[#D8B25C]/24 rounded-2xl p-4 shadow-2xl text-[#FAF3E0]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0A100F]/97 backdrop-blur-2xl border-l border-[#D8B25C]/20 text-[#FAF3E0] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian-emerald (#0B1211) 100dvh stage must center the Art Deco gala title card at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an unlit dark canvas or slow fade-from-black frame during t = 0.00s–0.80s: the stepped double champagne-gold borders, geometric sunburst fan, floating dust motes, and regal 'GRAND PREMIERE · ACT I' serif lettering MUST already be bright, crisp, and fully composed right at frame 0.
- Don't: NEVER allow rotating sunburst rays or specular light beams to wash out or lower contrast on the central Cinzel serif lettering on either 1440x900 desktop or 390x844 mobile—preserve the subtle dark obsidian-emerald contrast medallion cleanly behind the typography.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real film festivals, award academies, historic theaters, or luxury fashion brands, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, regal vertical Deco playbill framing on 390x844 mobile with >= 12px captions and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderArtDecoFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), engineered with exact 24-fold rotational symmetry so t = 0.00s and t = 8.00s align seamlessly with zero jump.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.90s): NEVER open on a dark fade-in! At t = 0.00s, the stepped double champagne-gold Art Deco borders (#D8B25C), corner ziggurat chevrons, softly glowing geometric sunburst fan, floating golden dust motes, and crisp wide-tracked Cinzel serif title ('GRAND PREMIERE · ACT I') are ALREADY richly illuminated, balanced, and unmistakable.
- Continuous Geometric Sunburst Fan Rotation (0.00s–8.00s): Dual counter-layered Art Deco sunburst geometry (24 alternating tapered Champagne Gold and Burnished Antique Brass rays plus stepped concentric Deco chevron arcs) rotates smoothly at exact constant angular velocity (15 degrees per 8.0s loop) behind a gentle obsidian-emerald contrast medallion so typography remains effortless to read at every angle.
- Luminous Specular Brass Light Beams (1.10s–3.70s & 4.70s–7.30s): Two angled golden specular highlight sweeps (#FFF1C2 additive linear glare clipped strictly to the gold border strokes, corner keystones, and headline bevel sheen) glide diagonally across the card—first sweeping lower-left to upper-right with a warm crest diamond flare at t = 2.40s, then returning with a gentle counter-shimmer peaking at t = 6.00s.
- Floating Golden Dust Motes & Reduced-Motion Fallback: 42 deterministic seeded golden dust particles of varied depth (soft bokeh specks + tiny crisp 4-point brass glints) drift gently upward with periodic horizontal sway across the obsidian-emerald depth. Under prefers-reduced-motion: reduce, pause deterministically at t = 2.35s (peak golden crest shimmer illuminating the stepped border and serif title) while scrubber, custom inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D Art Deco black-and-gold gala title card on deep obsidian-emerald (#0B1211): architectural stepped double champagne-gold (#D8B25C) borders with ziggurat corner flourishes, rotating 24-ray geometric Deco sunburst fan with stepped fan arcs, luminous diagonal specular brass highlight beams, 42 floating golden dust motes, and regal wide-tracked Cinzel serif typography. Zero external gold textures, photos, or trademarked festival marks.

## Tone
Opulent Jazz-Age cinema prestige — deep obsidian-emerald velvet, architectural stepped champagne-gold geometry, burnished brass specular light beams, regal engraved serif poise, and hushed theatrical glamour.

---
— Prompt by VibeFather · https://vibefather.ai/t/art-deco-sunburst-gala-title-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
