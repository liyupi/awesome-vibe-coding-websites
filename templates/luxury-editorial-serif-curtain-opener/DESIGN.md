---
name: "Luxury Editorial Serif Curtain Opener"
rounded: "none"
colors:
  obsidian_velvet: "#0B0A09"
  smoked_charcoal: "#141210"
  burnished_hairline: "#2B2621"
  warm_alabaster_ivory: "#F5EFE6"
  champagne_gold: "#D8B979"
  gilded_specular: "#F7E3B5"
  antique_bronze: "#9E8250"
  stone_taupe: "#9B9185"
  quiet_emerald: "#34D399"
typography:
  masked_editorial_display_serif_headline: { family: "Cormorant Garamond", weights: [300, 400, 500, 600] }
  tracked_sub_caption_atelier_tag_popover_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  folio_numerals_timeline_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh pure deep obsidian-charcoal (#0B0A09) cinema stage with zero page scroll and zero permanent headers, sidebars, timelines, or footers. The champagne-gold horizon rule spans ~68% of canvas width on 16:9 desktop (and ~84% on 9:16 mobile) with regal editorial symmetry around dead-center, keeping >= 10% quiet gallery margin on all sides. The single collapsed bottom-right floating action capsule sits 16px inset from viewport edges (height <= 40px); the on-demand popover uses 16px internal padding and 12px section gaps."
radius: "999px full capsule on the collapsed bottom-right floating action pill and segmented preset chips; 16px refined corner radius on the floating dark-glass Controls/Export popover; 10px on aspect-ratio switches, text inputs, and Code drawer tabs; razor-sharp 0px square geometry on the canvas curtain rule and architectural corner folio brackets."
---

# Luxury Editorial Serif Curtain Opener — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep obsidian-charcoal (#0B0A09) 60fps deterministic motion block presenting a cinema-grade luxury editorial serif title opener: a sweeping champagne-gold hairline curtain rule parts a razor-sharp horizon mask from which a high-contrast Cormorant Garamond display serif headline ([HEADLINE_LINE_1] and [HEADLINE_LINE_2]), refined sub-caption ([SUB_CAPTION]), and monograph chapter tag ([MONOGRAPH_TAG] / [BRAND]) emerge amid softly drifting warm bokeh particles. On initial load, only the live full-bleed 60fps motion stage and ONE collapsed bottom-right translucent dark-glass floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and multi-engine slide-over Code drawer open strictly on demand.

- Audience: Creative directors, fashion and luxury brand teams, architectural studios, editorial filmmakers, and motion designers creating quiet-luxury title cards and monograph chapter openers.
- Tone: Quiet luxury, sculptural, architectural, high-contrast editorial, and unhurried — deep obsidian velvet ground with warm champagne-gold precision and museum monograph poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Velvet** `#0B0A09` — Full-bleed 100dvh cinema stage ground and deep theatrical surround
- **Smoked Charcoal** `#141210` — Subtle warm studio vignette core, dark-glass floating action capsule, and on-demand popover substrate
- **Burnished Hairline** `#2B2621` — 1px translucent dark-glass border, architectural registration ticks, and subtle input divider hairlines
- **Warm Alabaster Ivory** `#F5EFE6` — High-contrast Cormorant Garamond display serif headline and primary light-on-dark popover typography
- **Champagne Gold** `#D8B979` — Signature sweeping curtain hairline rule, active editorial accent, monograph divider diamond, and active pill highlight
- **Gilded Specular** `#F7E3B5` — Luminous pinpoint flare at the advancing hairline tips, soft specular sheen sweep, and foreground bokeh highlight cores
- **Antique Bronze** `#9E8250` — Secondary architectural frame ticks, ambient bokeh outer halo, and refined hover ring accents
- **Stone Taupe** `#9B9185` — Editorial sub-caption, tracked monograph chapter folio metadata, and secondary UI labels
- **Quiet Emerald** `#34D399` — Instant code-copied confirmation state in the slide-over Code drawer

## Typography
- **Masked Editorial Display Serif Headline** — Cormorant Garamond (OFL), weights 300/400/500/600. Self-host the font files.
- **Tracked Sub-Caption, Atelier Tag & Popover Controls** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Folio Numerals, Timeline Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh pure deep obsidian-charcoal (#0B0A09) cinema stage with zero page scroll and zero permanent headers, sidebars, timelines, or footers. The champagne-gold horizon rule spans ~68% of canvas width on 16:9 desktop (and ~84% on 9:16 mobile) with regal editorial symmetry around dead-center, keeping >= 10% quiet gallery margin on all sides. The single collapsed bottom-right floating action capsule sits 16px inset from viewport edges (height <= 40px); the on-demand popover uses 16px internal padding and 12px section gaps.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D cinema rendering: deep obsidian-charcoal (#0B0A09) studio backdrop with subtle warm radial studio falloff, seeded micro film-grain luster, 36 multi-depth warm bokeh particles with radial glow falloff, sweeping gilded specular hairline with feathered glow pass, razor-sharp horizon-masked Cormorant Garamond serif typography, and architectural hairline corner registration brackets. Zero external photographs, zero bitmaps, and zero commercial logos.

## Shapes
- Border radius: 999px full capsule on the collapsed bottom-right floating action pill and segmented preset chips; 16px refined corner radius on the floating dark-glass Controls/Export popover; 10px on aspect-ratio switches, text inputs, and Code drawer tabs; razor-sharp 0px square geometry on the canvas curtain rule and architectural corner folio brackets. (token: `none`)

## Components
- Full-Bleed Obsidian 60fps Luxury Serif Curtain Stage (Fixed 100vw x 100dvh deep obsidian-charcoal (#0B0A09) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas across 1440x900 desktop and 390x844 mobile with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px tall with zero horizontal overflow at 390x844 mobile.)
- On-Demand Dark-Glass Controls & Export Popover (Fixed bottom-16 right-4 z-40 dark smoked-charcoal glass panel (bg-[#141210]/94 backdrop-blur-2xl border border-[#2B2621] rounded-2xl p-4 shadow-2xl) with high-contrast ivory/gold labels and >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#110F0D]/96 backdrop-blur-2xl border-l border-[#2B2621] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top toolbar, NO permanent left/right sidebar, NO heavy bottom timeline deck, and NO page footer on initial load; only the full-bleed deep obsidian-charcoal (#0B0A09) 60fps cinema stage and ONE collapsed bottom-right translucent floating action capsule (<= 40px tall, tagged with data-vf-stage-chrome) may be visible on load.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' text anywhere in the UI, canvas, floating capsule, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: No backend, remote API calls, analytics scripts, or external runtime network requests.
- Don't: Never include external CDN URLs (no Google Fonts, jsDelivr, unpkg, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable HyperFrames, Remotion, and Web React Motion code snippets.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive triggers.
- Don't: No source maps in production builds (build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never reference real luxury brands, publications, or studios (no Vogue, Kinfolk, Aesop, Cartier, Monocle, Hermès, Chanel, Prada, Architectural Digest, Apple, Linear, Figma), never show real calendar dates or years anywhere, and never draw commercial device or OS window chrome.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Atelier Chime SFX toggle, with zero external .mp3/.wav files.
- Don't: Never hide visible stage elements with clip-path: inset(...) paired with IntersectionObserver; the full-bleed obsidian motion canvas must paint immediately visible with crisp serif typography on load, zero console errors, and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Deterministic 60fps seamless loop driven strictly by normalized time t in [0, 1] (default 360 frames = 6.0s base cycle, speed-scalable 0.5x–2.0x) with smooth periodic wrap at frame 0; on initial live mount, begin playback smoothly at t = 0.20 (right as the serif headline blooms majestically above the champagne-gold curtain rule) so first-paint viewers see rich editorial typography immediately rather than an empty void, while manual scrubbing and WebM export always run cleanly from t = 0.00 to 1.00.
- Phase 1 — Champagne-Gold Hairline Sweep (t in [0.00, 0.16]): a razor-sharp 1.5px champagne-gold (#D8B979) horizontal curtain rule expands symmetrically outward from dead-center along easeOutQuint, led by twin warm gilded specular glints (#F7E3B5) and a delicate center diamond ornament that anchors the composition.
- Phase 2 — Dual-Horizon Masked Serif Curtain Reveal (t in [0.08, 0.34]): using exact Canvas 2D ctx.clip() rectangular horizon masks directly above and below the champagne-gold rule, [HEADLINE_LINE_1] and [HEADLINE_LINE_2] glide smoothly upward out of the gold horizon with subtle tracking settle (+0.07em to +0.015em) and optical opacity bloom, while [SUB_CAPTION], [BRAND], and [MONOGRAPH_TAG] emerge symmetrically below/above with staggered 40ms cadence.
- Phase 3 — Regal Poise Hold & Specular Sweep (t in [0.34, 0.76]): the complete luxury title card holds with poised museum stillness while a silky diagonal gilded light reflection traverses the champagne-gold rule and gently catches the serif stroke edges; 36 seeded multi-depth warm champagne and bronze bokeh dust motes drift along slow periodic Lissajous vectors that loop seamlessly without jumps.
- Phase 4 — Curtain Tuck & Seamless Close (t in [0.76, 0.96]): the display serif headline and sub-caption glide gently back behind their opposite horizon masks as the champagne-gold rule contracts gracefully to a vanishing warm point light at center, resting cleanly through [0.96, 1.00].
- Under prefers-reduced-motion: reduce, pause gracefully on the signature hero poise frame (t = 0.50, full champagne-gold rule, razor-sharp display serif headline, sub-caption, monograph tag, and static warm bokeh) while keeping scrubbing, live editing, preset/palette switching, and WebM/PNG/Code export fully functional.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D cinema rendering: deep obsidian-charcoal (#0B0A09) studio backdrop with subtle warm radial studio falloff, seeded micro film-grain luster, 36 multi-depth warm bokeh particles with radial glow falloff, sweeping gilded specular hairline with feathered glow pass, razor-sharp horizon-masked Cormorant Garamond serif typography, and architectural hairline corner registration brackets. Zero external photographs, zero bitmaps, and zero commercial logos.

## Tone
Quiet luxury, sculptural, architectural, high-contrast editorial, and unhurried — deep obsidian velvet ground with warm champagne-gold precision and museum monograph poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/luxury-editorial-serif-curtain-opener · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
