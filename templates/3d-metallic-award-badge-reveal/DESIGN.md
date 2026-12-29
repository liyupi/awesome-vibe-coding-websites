---
name: "3D Metallic Award Badge Reveal"
rounded: "full"
colors:
  obsidian_velvet_stage: "#080706"
  smoked_bronze_pool: "#17130E"
  brushed_champagne_gold: "#E5C585"
  burnished_antique_brass: "#9E783B"
  deep_bronze_crevice: "#4A3516"
  incandescent_caustic_white: "#FFF8E7"
  warm_amber_dust: "#F5B942"
  brushed_platinum_silver: "#D4D8E0"
  rose_copper_sheen: "#E09F87"
  emerald_confirm_dot: "#10B981"
typography:
  engraved_medallion_inscription_craft_award_site_of_the_season: { family: "Cinzel", weights: [600, 700] }
  controls_popover_finish_presets_copy_inputs: { family: "Inter", weights: [400, 500, 600] }
  keynote_edition_mark_frame_counter_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh deep obsidian velvet (#080706) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the sculpted 3D circular metallic medallion sits grandly dead-center at ~62% viewport height accompanied by a subtle keynote horizon hairline, soft floor reflection shadow, and understated engraved keynote caption ('[BRAND] · [EDITION_MARK]') cleanly below so the medallion commands >= 82% visual presence; on 9:16 and 390x844 mobile, the medallion scales generously to ~78% viewport width centered comfortably with crisp >= 12px keynote caption and >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "Perfectly machined circular medallion geometry with precision multi-step beveled rim chamfers; 999px full-pill corners on the bottom-right floating action capsule and quick-pose chips; 16px on the dark obsidian-gold Controls/Export popover; 10px on metallic finish swatches, inputs, and code tabs."
---

# 3D Metallic Award Badge Reveal — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian velvet (#080706) 60fps deterministic prestige award and milestone sting featuring a sculpted brushed champagne-gold 3D metallic medallion ('[AWARD_TITLE] · [AWARD_SUBTITLE]') rotating in silky 3D perspective. At t = 0.00s, the medallion is ALREADY grandly centered (~68% of stage height), richly illuminated, and unmistakably luxury-grade—posed at a heroic slight 3D tilt catching a radiant diagonal anisotropic specular sheen across its beveled reeded edge, precision engraved dual laurel wreaths, raised crest star emblem, and finely stamped classical Cinzel typography ('CRAFT AWARD' / 'SITE OF THE SEASON' / '[BRAND]'), framed by subtle drifting golden dust motes and a warm keynote floor glow. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the medallion glides smoothly through a stately sculptural 3D rotation (revealing genuine multi-slice machined reeded rim thickness, metallic backplate monogram seal on the reverse face, and sweeping anisotropic brushed-metal caustic highlights with crisp diamond rim glints) before settling seamlessly back into t = 0.00s. On initial load, only the live 60fps 3D metallic medallion stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Design studios, luxury digital agencies, SaaS launch marketers, conference producers, and indie makers creating prestige award badges, milestone keynote stingers, and celebratory social clips.
- Tone: Prestige keynote luxury, sculpted tactile horology & fine metalwork — deep obsidian velvet contrasted with brushed champagne gold, burnished antique bronze recesses, and incandescent diamond caustic glints.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Velvet Stage** `#080706` — Full-bleed 100dvh keynote backdrop with warm dark velvet light falloff
- **Smoked Bronze Pool** `#17130E` — Subtle radial spotlight halo and soft elliptical floor shadow beneath the floating medallion
- **Brushed Champagne Gold** `#E5C585` — Primary sculpted metallic medallion face, brushed radial luster, and raised laurel leaf highlights
- **Burnished Antique Brass** `#9E783B` — Mid-tone machined 3D extruded coin rim, beveled ring shoulders, and laurel contour shading
- **Deep Bronze Crevice** `#4A3516` — Precision debossed engraving shadow wells, inner milled border grooves, and dark metal troughs
- **Incandescent Caustic White** `#FFF8E7` — Razor-sharp sweeping anisotropic light reflection band and four-point diamond rim glints
- **Warm Amber Dust** `#F5B942` — Subtle floating parallax golden dust motes, caustic ambient ring, and Controls active highlight
- **Brushed Platinum Silver** `#D4D8E0` — Alternate Brushed Platinum metallic finish preset highlight tone
- **Rose Copper Sheen** `#E09F87` — Alternate Rose Bronze metallic finish preset specular highlight tone
- **Emerald Confirm Dot** `#10B981` — Subtle active playback telemetry dot and Code Drawer copied confirmation indicator

## Typography
- **Engraved Medallion Inscription (CRAFT AWARD / SITE OF THE SEASON)** — Cinzel (OFL), weights 600/700. Self-host the font files.
- **Controls Popover, Finish Presets & Copy Inputs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Keynote Edition Mark, Frame Counter & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep obsidian velvet (#080706) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the sculpted 3D circular metallic medallion sits grandly dead-center at ~62% viewport height accompanied by a subtle keynote horizon hairline, soft floor reflection shadow, and understated engraved keynote caption ('[BRAND] · [EDITION_MARK]') cleanly below so the medallion commands >= 82% visual presence; on 9:16 and 390x844 mobile, the medallion scales generously to ~78% viewport width centered comfortably with crisp >= 12px keynote caption and >= 72px bottom safe clearance above the compact floating capsule. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D 3D sculpted metallic award medallion on deep obsidian velvet (#080706): warm keynote radial spotlight and grounded velvet reflection ellipse, 28-layer extruded coin thickness with machined vertical reeding, radial brushed-metal surface texture, multi-ring stepped chamfer bevels, precision symmetrical vector laurel wreaths with vein highlights, engraved 8-point prestige crest star, debossed/embossed Cinzel medallion typography, reverse guilloché monogram face, sweeping anisotropic specular caustic beams with star glints, and multi-depth bokeh golden dust motes. Zero external images, bitmaps, or real award trademarks.

## Shapes
- Border radius: Perfectly machined circular medallion geometry with precision multi-step beveled rim chamfers; 999px full-pill corners on the bottom-right floating action capsule and quick-pose chips; 16px on the dark obsidian-gold Controls/Export popover; 10px on metallic finish swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Obsidian Velvet 60fps 3D Metallic Medallion Stage (Fixed 100vw x 100dvh deep obsidian velvet (#080706) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 mobile (large crisp centered medallion with >= 12px honoree label and >= 72px bottom clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Metallic Finish, Inscription & Export Popover (Fixed bottom-16 right-4 z-40 dark obsidian-bronze glass panel (bg-[#14110C]/96 backdrop-blur-2xl border border-[#E5C585]/22 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#0E0C09]/96 backdrop-blur-2xl border-l border-[#E5C585]/18 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep obsidian velvet (#080706) 100dvh stage must center the 3D sculpted metallic award medallion at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty dark canvas or unlit silhouette during t = 0.00s–0.80s: the brushed champagne-gold 3D metallic medallion ('CRAFT AWARD · SITE OF THE SEASON') MUST already be grandly centered, sharply engraved, and catching a radiant diagonal caustic sheen right from frame 0.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real design award brands, juries, trophy organizations, or luxury trademarks (no Awwwards, FWA, CSS Design Awards, Webby, Red Dot, Cannes Lions, Oscar, Apple Design Award), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, grand centered medallion framing on 390x844 mobile with >= 12px keynote caption and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second prestige reveal cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderAwardBadgeFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every 3D yaw/pitch angle, machined rim slice, anisotropic caustic sheen band, diamond rim glint, and golden dust mote coordinate is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on an empty velvet backdrop or dark silhouette! At t = 0.00s, the sculpted brushed champagne-gold 3D metallic medallion ('CRAFT AWARD · SITE OF THE SEASON') is ALREADY grandly centered at full scale and full luminance, poised at a stately -14° 3D yaw hero angle catching a sweeping diagonal incandescent caustic reflection across its beveled gold rim, finely engraved symmetrical laurel wreaths, raised 8-point crest star, and razor-sharp embossed Cinzel inscription, surrounded by softly drifting golden dust motes.
- Silky 3D Perspective Showcase Sweep (1.20s–4.80s): The medallion performs a majestic, weighted 360° 3D rotation around its vertical axis with gentle synchronized pitch banking (+/- 7° sinusoidal ease) and subtle vertical levitation (+/- 6px). Across the turn, 28 multi-slice extruded brass-gold rim layers reveal realistic machined coin thickness with rhythmic vertical reeded milling grooves; as the medallion passes 90°–270°, its sculpted reverse monogram seal (concentric guilloché ring + engraved '[BRAND]' crest) gleams vividly before completing the smooth turn back to the front award face.
- Anisotropic Caustic Sweep & Diamond Glint Lock (4.80s–8.00s): Settling gracefully back toward the front hero plane from 4.80s–6.80s, a concentrated anisotropic specular caustic beam sweeps diagonally across the radial brushed-gold grain, igniting two crisp four-point Incandescent Caustic White (#FFF8E7) star glints along the upper-left and lower-right beveled rim peaks and pulsing a delicate golden halo around the medallion; from 6.80s–8.00s the coin glides imperceptibly back to the exact -14° yaw opening pose at t = 0.00s for an invisible seamless loop.
- Metallic finish responsiveness & reduced-motion fallback: switching between Champagne Gold, Brushed Platinum, and Rose Bronze dynamically re-maps the metallic diffuse, bevel, crevice, caustic beam, and dust mote color stops in real time; under prefers-reduced-motion: reduce, pause deterministically at the iconic gleaming hero pose (t = 0.25s, showing crisp front inscription, engraved laurels, and radiant diagonal caustic glint) while scrubbing, finish presets, custom text inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D 3D sculpted metallic award medallion on deep obsidian velvet (#080706): warm keynote radial spotlight and grounded velvet reflection ellipse, 28-layer extruded coin thickness with machined vertical reeding, radial brushed-metal surface texture, multi-ring stepped chamfer bevels, precision symmetrical vector laurel wreaths with vein highlights, engraved 8-point prestige crest star, debossed/embossed Cinzel medallion typography, reverse guilloché monogram face, sweeping anisotropic specular caustic beams with star glints, and multi-depth bokeh golden dust motes. Zero external images, bitmaps, or real award trademarks.

## Tone
Prestige keynote luxury, sculpted tactile horology & fine metalwork — deep obsidian velvet contrasted with brushed champagne gold, burnished antique bronze recesses, and incandescent diamond caustic glints.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-metallic-award-badge-reveal · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
