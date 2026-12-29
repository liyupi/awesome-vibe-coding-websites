---
name: "Editorial Magazine Cover Flip"
rounded: "none"
colors:
  museum_cream_table: "#F5F0E6"
  archival_cotton_leaf: "#FCF9F2"
  limestone_binding_sand: "#E4DAC8"
  obsidian_editorial_ink: "#1C1917"
  warm_graphite_stone: "#57534E"
  terracotta_clay_plate: "#B85D3B"
  sunlit_ochre_brass: "#C4954E"
  patina_sage_umber: "#5E6E5B"
typography:
  editorial_monograph_headlines_italic_issue_titles_plate_numerals: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  running_headers_plate_captions_controls_popover_capsule_buttons: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  folio_page_numbers_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh warm museum cream (#F5F0E6) gallery stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the open architectural monograph sits centered occupying ~78% width x ~74% height with realistic 12px linen cover lip, stacked 6-sheet gilded page edges on both outer flanks, soft ambient drop shadow on the cream surface, and deep sculptural central gutter shadow: left page displays clean Swiss-editorial margins (top folio '[BRAND]', dramatic 58px–68px Cormorant Garamond theme word + italic issue tag, delicate 1px hairline rule, structured abstract essay excerpt, bottom page number '014'); right page frames a poised procedural geometric architectural plate with generous archival white mat and plate caption ('PLATE I — COURTYARD PROPORTION', page '015'). On 9:16 and 390x844 mobile portrait, the open spread scales cleanly to ~93% width centered vertically with enlarged high-contrast editorial typography scale and generous bottom safe clearance (>= 72px) above the compact collapsed capsule so every title and plate reads crisply with zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "3px subtle archival book-board corners on the linen cover edge and crisp 1px square paper corners on the turning editorial leaves; 999px full capsule on the bottom-right floating action capsule; 14px refined corners on the warm ivory Controls/Export popover; 8px on inputs, spread chips, and palette swatches."
---

# Editorial Magazine Cover Flip — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm museum cream (#F5F0E6) 60fps deterministic editorial lookbook and architectural monograph page-flip motion block for fictional print house [BRAND] ('SOLIS PRESS'). At t = 0.00s, a tactile open linen-bound magazine spread sits centered at gallery scale with soft table shadow, refined spine gutter shading, classic high-contrast Cormorant Garamond serif typography ('[SPREAD_ONE]', default 'ISSUE 01 · FORM'), disciplined editorial caption columns, and a minimalist geometric architectural plate ALREADY crisp, balanced, and unmistakably legible—never blank, closed, or mid-blur. Across a seamless 7.8-second deterministic loop exposed via window.__vfSeek(t), the right page lifts smoothly and turns in realistic 3D perspective with curved fold shading, crest highlight, and spine-cast shadow across three curated monograph spreads ('ISSUE 01 · FORM', 'ISSUE 02 · LIGHT', 'ISSUE 03 · CRAFT') before cycling seamlessly back to spread one. On initial load, only the live 60fps editorial spread stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Architecture practices, luxury creative studios, fashion lookbook directors, editorial designers, and brand filmmakers showcasing print aesthetics in motion.
- Tone: Quiet luxury museum monograph — warm archival cotton paper, poised classic serif typography, sunlit architectural geometry, and unhurried tactile paper physics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Museum Cream Table** `#F5F0E6` — Full-bleed 100dvh warm archival gallery canvas surrounding the centered open monograph
- **Archival Cotton Leaf** `#FCF9F2` — Crisp matte uncoated book paper surface for both left and right open spread pages
- **Limestone Binding Sand** `#E4DAC8` — Subtle recessed book cover board edge, stacked paper block trim, and gentle shadow falloff
- **Obsidian Editorial Ink** `#1C1917` — High-contrast classic Cormorant Garamond serif headlines, folio numerals, and fine 1px typographic rules
- **Warm Graphite Stone** `#57534E` — Poised running headers, plate captions, and delicate editorial paragraph excerpts
- **Terracotta Clay Plate** `#B85D3B` — Signature warm architectural plate accent for ISSUE 01 · FORM and active control highlight
- **Sunlit Ochre Brass** `#C4954E` — Diagonal architectural light-beam plate accent for ISSUE 02 · LIGHT
- **Patina Sage Umber** `#5E6E5B` — Tactile minimalist vessel & joinery plate accent for ISSUE 03 · CRAFT and Code copied confirmation

## Typography
- **Editorial Monograph Headlines, Italic Issue Titles & Plate Numerals** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Running Headers, Plate Captions, Controls Popover & Capsule Buttons** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Folio Page Numbers, Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm museum cream (#F5F0E6) gallery stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, the open architectural monograph sits centered occupying ~78% width x ~74% height with realistic 12px linen cover lip, stacked 6-sheet gilded page edges on both outer flanks, soft ambient drop shadow on the cream surface, and deep sculptural central gutter shadow: left page displays clean Swiss-editorial margins (top folio '[BRAND]', dramatic 58px–68px Cormorant Garamond theme word + italic issue tag, delicate 1px hairline rule, structured abstract essay excerpt, bottom page number '014'); right page frames a poised procedural geometric architectural plate with generous archival white mat and plate caption ('PLATE I — COURTYARD PROPORTION', page '015'). On 9:16 and 390x844 mobile portrait, the open spread scales cleanly to ~93% width centered vertically with enlarged high-contrast editorial typography scale and generous bottom safe clearance (>= 72px) above the compact collapsed capsule so every title and plate reads crisply with zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D warm museum cream (#F5F0E6) gallery spread: archival linen book cover board with layered page-block edge lines, procedural subtle cotton paper grain texture, 3 original minimalist geometric architectural plates (Terracotta Courtyard Arch for FORM, Sunlit Ochre Zenith Atrium for LIGHT, Sage & Cedar Monolith Joinery for CRAFT), curved 32-strip 3D perspective page-flip shading, and dynamic spine/fold lighting. Zero external photos or real magazine logos.

## Shapes
- Border radius: 3px subtle archival book-board corners on the linen cover edge and crisp 1px square paper corners on the turning editorial leaves; 999px full capsule on the bottom-right floating action capsule; 14px refined corners on the warm ivory Controls/Export popover; 8px on inputs, spread chips, and palette swatches. (token: `none`)

## Components
- Full-Bleed Museum-Cream 60fps 3D Magazine Spread Stage (Fixed 100vw x 100dvh warm museum cream (#F5F0E6) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (crisp enlarged editorial scale with >= 72px bottom safe clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Editorial Spreads, Palette & Export Popover (Fixed bottom-16 right-4 z-40 warm archival glass panel (bg-[#FCF9F2]/96 backdrop-blur-2xl border border-[#1C1917]/14 rounded-2xl p-4 shadow-2xl text-[#1C1917]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1A1715]/97 backdrop-blur-2xl border-l border-[#E4DAC8]/18 text-[#F5F0E6] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm museum cream (#F5F0E6) 100dvh stage must center the open editorial magazine spread at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a blank table, closed cover, or mid-blur typography during t = 0.00s–1.10s: at t = 0.00s, the open 'ISSUE 01 · FORM' spread with classic serif display type and its crisp geometric architectural plate MUST already be squarely visible and razor-sharp.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real magazine mastheads, publisher brands, or copyrighted photography (no Kinfolk, Cereal, Monocle, Wallpaper*, Vogue, Architectural Digest) and never display any calendar dates or publication years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp readable editorial layout on 390x844 mobile with >= 72px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.8-second cycle (468 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderMagazineFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every 3D fold angle, curved leaf highlight, and cast page shadow is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.10s): NEVER open on a closed cover, blank spread, or mid-blur page! At t = 0.00s, the open monograph spread ('ISSUE 01 · FORM') rests squarely centered with razor-sharp classic Cormorant Garamond typography, crisp geometric terracotta arch architectural plate, realistic spine valley shading, and subtle gentle paper-corner lift anticipation.
- Turn 1 — ISSUE 01 · FORM to ISSUE 02 · LIGHT (1.10s–2.60s): The right-hand page peels smoothly upward and arches from right to left across the spine over 1.50s (cubic-bezier editorial ease-in-out), projecting 32 vertical mesh strips with perspective vertical arch lift, bright sunlight specular ridge along the page fold crest, soft dark shadow sweeping across the newly unveiled ISSUE 02 · LIGHT golden atrium plate underneath, and realistic reverse-side paper tone displaying the incoming ISSUE 02 left typography leaf before settling flat at t = 2.60s.
- Editorial Rest 2 & Turn 2 — ISSUE 02 · LIGHT to ISSUE 03 · CRAFT (2.60s–5.20s): Poised museum contemplation on ISSUE 02 · LIGHT from 2.60s–3.70s (ensuring mid-cycle captures land on a tack-sharp spread), followed by a smooth 1.50s 3D page turn (3.70s–5.20s) unveiling ISSUE 03 · CRAFT's serene sage-and-umber geometric joinery plate.
- Editorial Rest 3 & Seamless Return Flip (5.20s–7.80s): Poised rest on ISSUE 03 · CRAFT from 5.20s–6.30s, followed by a graceful 1.50s final 3D turn (6.30s–7.80s) returning cleanly to ISSUE 01 · FORM so t = 7.80s matches t = 0.00s identically. Clicking the right or left half of the spread jumps deterministically to the next or previous issue, and Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause cleanly at t = 0.00s (tack-sharp open ISSUE 01 · FORM spread) while spread switching, text edits, scrubbing, and exports stay interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D warm museum cream (#F5F0E6) gallery spread: archival linen book cover board with layered page-block edge lines, procedural subtle cotton paper grain texture, 3 original minimalist geometric architectural plates (Terracotta Courtyard Arch for FORM, Sunlit Ochre Zenith Atrium for LIGHT, Sage & Cedar Monolith Joinery for CRAFT), curved 32-strip 3D perspective page-flip shading, and dynamic spine/fold lighting. Zero external photos or real magazine logos.

## Tone
Quiet luxury museum monograph — warm archival cotton paper, poised classic serif typography, sunlit architectural geometry, and unhurried tactile paper physics.

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-magazine-cover-flip · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
