---
name: "Noir Venetian Blind Title Opener"
rounded: "none"
colors:
  deep_velvet_black: "#060607"
  darkroom_charcoal: "#121215"
  ivory_silver_highlight: "#F1EFEA"
  silver_halide_mist: "#B8B5AE"
  pewter_penumbra: "#52525B"
  solitary_noir_crimson: "#DC2626"
  warm_tungsten_rim: "#E7E2D8"
typography:
  stark_main_cinema_title_shadowline: { family: "Playfair Display", weights: [400, 500, 600, 700] }
  tracked_chapter_subtitle_chapter_iv_the_archive_studio_imprint_controls_popover_capsule: { family: "Inter", weights: [400, 500, 600] }
  archival_reel_stamp_reel_01_35mm_print_frame_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh deep velvet black (#060607) cinema stage framed with subtle 1px silver-pewter widescreen crop hairlines (zero scroll, zero permanent headers, sidebars, or footers). On 1440x900 desktop, 7 crisp diagonal volumetric Venetian-blind light shafts angled at -26 degrees sweep dramatically from upper-left toward lower-right across the full stage, brilliantly illuminating the heroically centered Playfair Display title 'SHADOWLINE' (88px–98px Playfair Display 600, crisp 0.16em tracking, stark #F1EFEA ivory-silver) above a refined 160px hairline rule centered on ONE surgical 8px Solitary Noir Crimson dot (#DC2626), followed by tracked uppercase 'CHAPTER IV · THE ARCHIVE' (15px Inter 500, 0.34em tracking) and quiet lower-left '[CASE_STAMP]' far clear of the collapsed bottom-right capsule (~86% visual dominance). On 9:16 and 390x844 portrait mobile, the diagonal Venetian light shafts scale crisply across the full portrait frame, 'SHADOWLINE' sizes cleanly to ~42px with balanced tracking so zero characters clip, the crimson dot and chapter subtitle remain crisp and centered, and >= 76px bottom safe clearance sits above the compact icon-only capsule (16px inset, <= 40px tall)."
radius: "0px crisp cinema letterbox hairlines and razor-cut diagonal light-shaft slat geometry; 999px solitary circular crimson dot (#DC2626), floating dust motes, and bottom-right floating action capsule; 14px sleek darkroom-charcoal glass corners on the Controls/Export popover; 8px on presets and input fields."
---

# Noir Venetian Blind Title Opener — Design System

## Overview
A pure-stage, zero-chrome full-bleed deep velvet black (#060607) 60fps deterministic classic silver-halide film noir title sequence for fictional cinema house [BRAND] ('Vespera Pictures'). Right at t = 0.00s, the high-contrast chiaroscuro composition is ALREADY dramatic, sharply illuminated, and unmistakable—never opening on pitch darkness or hidden typography—featuring crisp diagonal volumetric Venetian-blind light shafts slicing cleanly across stark ivory-silver Playfair Display serif lettering ('[TITLE_MAIN]', default 'SHADOWLINE') paired with a tracked uppercase subtitle ('[CHAPTER_SUB]', default 'CHAPTER IV · THE ARCHIVE'), punctuated by ONE solitary crimson dot (#DC2626) and luminous atmospheric dust motes drifting lazily through the illuminated air. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), the Venetian shutter slats pivot smoothly in silky chiaroscuro rhythm (widening and narrowing the volumetric light bands with soft silver penumbra gradients while ALWAYS keeping the title clearly readable) as dust motes catch specular glints inside the shafts and subtle 35mm silver-halide micro-grain shimmers before looping seamlessly back to t = 0.00s. On initial load, only the live 60fps film noir stage occupying >= 86% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Documentary filmmakers, podcast producers, mystery and thriller creators, editorial art directors, and creative studios crafting prestige monochrome title sequences.
- Tone: Prestige classic film noir chiaroscuro — deep velvet shadow, razor-cut diagonal Venetian silver-halide light beams, stark editorial ivory serif lettering, one surgical crimson focal accent, and unhurried cinematic poise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Velvet Black** `#060607` — Full-bleed 100dvh classic film noir chiaroscuro darkroom backdrop
- **Darkroom Charcoal** `#121215` — Shadowed slat troughs, subtle widescreen matte tone, and bottom-right action capsule fill
- **Ivory Silver Highlight** `#F1EFEA` — Stark primary Playfair Display 'SHADOWLINE' lettering and peak Venetian light-beam core
- **Silver Halide Mist** `#B8B5AE` — Soft volumetric diagonal light-shaft wash, chapter subtitle typography, and fine specular dust motes
- **Pewter Penumbra** `#52525B` — Subtle feathered shadow edge of pivoting Venetian slats, letterbox hairlines, and reel code metadata
- **Solitary Noir Crimson** `#DC2626` — Single surgical focal crimson accent dot punctuating the chapter divider and active capsule indicator
- **Warm Tungsten Rim** `#E7E2D8` — Delicate micro-halation glow where diagonal light shafts cross the serif letterforms

## Typography
- **Stark Main Cinema Title ('SHADOWLINE')** — Playfair Display (OFL), weights 400/500/600/700. Self-host the font files.
- **Tracked Chapter Subtitle ('CHAPTER IV · THE ARCHIVE'), Studio Imprint, Controls Popover & Capsule** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Archival Reel Stamp ('REEL 01 · 35MM PRINT'), Frame Timecode & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh deep velvet black (#060607) cinema stage framed with subtle 1px silver-pewter widescreen crop hairlines (zero scroll, zero permanent headers, sidebars, or footers). On 1440x900 desktop, 7 crisp diagonal volumetric Venetian-blind light shafts angled at -26 degrees sweep dramatically from upper-left toward lower-right across the full stage, brilliantly illuminating the heroically centered Playfair Display title 'SHADOWLINE' (88px–98px Playfair Display 600, crisp 0.16em tracking, stark #F1EFEA ivory-silver) above a refined 160px hairline rule centered on ONE surgical 8px Solitary Noir Crimson dot (#DC2626), followed by tracked uppercase 'CHAPTER IV · THE ARCHIVE' (15px Inter 500, 0.34em tracking) and quiet lower-left '[CASE_STAMP]' far clear of the collapsed bottom-right capsule (~86% visual dominance). On 9:16 and 390x844 portrait mobile, the diagonal Venetian light shafts scale crisply across the full portrait frame, 'SHADOWLINE' sizes cleanly to ~42px with balanced tracking so zero characters clip, the crimson dot and chapter subtitle remain crisp and centered, and >= 76px bottom safe clearance sits above the compact icon-only capsule (16px inset, <= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D silver-halide classic film noir chiaroscuro composition on deep velvet black (#060607): diagonal volumetric Venetian-blind light shafts with soft feathered penumbra edges and warm-silver beam falloff, stark high-contrast Playfair Display serif lettering with subtle chiaroscuro shadow-bar modulation, solitary crimson dot focal accent (#DC2626), 44 beam-masked atmospheric dust motes that catch light only inside open shafts, subtle widescreen composition hairlines, and deterministic 35mm silver-halide micro-grain. Zero external photographs, stock bokeh overlays, or copyrighted film titles.

## Shapes
- Border radius: 0px crisp cinema letterbox hairlines and razor-cut diagonal light-shaft slat geometry; 999px solitary circular crimson dot (#DC2626), floating dust motes, and bottom-right floating action capsule; 14px sleek darkroom-charcoal glass corners on the Controls/Export popover; 8px on presets and input fields. (token: `none`)

## Components
- Full-Bleed Velvet Black 60fps Venetian Chiaroscuro Stage (Fixed 100vw x 100dvh deep velvet black (#060607) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 86% focal dominance across 1440x900 desktop and 390x844 portrait mobile (gracefully sized serif title with zero edge clipping, crisp crimson dot, diagonal Venetian shafts, and >= 76px bottom safe clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Noir Title, Shutter Angle & Export Popover (Fixed bottom-16 right-4 z-40 darkroom-charcoal glass panel (bg-[#121215]/96 backdrop-blur-2xl border border-[#F1EFEA]/16 rounded-2xl p-4 shadow-2xl text-[#F1EFEA]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#080809]/97 backdrop-blur-2xl border-l border-[#F1EFEA]/14 text-[#F1EFEA] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed deep velvet black (#060607) 100dvh stage must center the diagonal Venetian-blind light shafts, 'SHADOWLINE' serif lettering, and crimson accent dot at >= 86% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on pitch-black emptiness or dark unreadable shadows during t = 0.00s–1.20s: right at t = 0.00s, the crisp diagonal volumetric Venetian-blind light shafts MUST already illuminate the stark ivory-silver 'SHADOWLINE' serif lettering, solitary crimson dot (#DC2626), 'CHAPTER IV · THE ARCHIVE' subtitle, and drifting dust motes cleanly.
- Don't: Never allow the Venetian shutter slats to close below 50% aperture at any timestamp in the 8.0-second cycle so the title and chapter subtitle stay dramatically readable across every frame.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real film titles, detective franchises, studio logos, or real actor names, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp centered mobile typography at 390x844 with zero edge clipping and >= 76px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderNoirFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) using smooth closed-form cosine chiaroscuro waves so slat pivot angle, beam intensity, subtle serif tracking breath, and illuminated dust motes wrap with zero jump.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on pitch-black emptiness or dark illegible lettering! Right at t = 0.00s, the 7 diagonal volumetric Venetian-blind light shafts are ALREADY open at dramatic 62% aperture casting bright silver-halide beams directly across the stark ivory-silver 'SHADOWLINE' serif title, the solitary crimson dot (#DC2626), and 'CHAPTER IV · THE ARCHIVE' while 44 fine atmospheric dust motes sparkle lazily inside the beams.
- Phase 1 — Silky Chiaroscuro Opening Swell (0.00s–3.20s): The Venetian shutter slats slowly pivot open from 62% to 84% aperture with a subtle 14px diagonal shadow pan gliding lazily across the background plane; ivory-silver highlights bloom softly across the Playfair Display serif stems, the solitary crimson dot pulses once with quiet cinematic intensity, and the optional moody upright-bass pluck Web Audio note resonates softly.
- Phase 2 — Atmospheric Dust Drift & Slat Equilibrium (3.20s–5.60s): The chiaroscuro beams linger at lush silver-halide contrast while 44 fine dust motes drift slowly upward and diagonally—brightening smoothly as they enter each illuminated light shaft and dimming softly when crossing shadowed slat gaps—accompanied by subtle deterministic 35mm film-grain texture.
- Phase 3 — Graceful Chiaroscuro Return to Frame-0 Parity (5.60s–8.00s): The Venetian slats pivot gently back from 84% to exact 62% frame-0 aperture (never closing below 50% so 'SHADOWLINE' and 'CHAPTER IV · THE ARCHIVE' stay sharply lit and unmistakably legible at every single frame) for an imperceptible 8.0-second loop. Clicking the cinema stage gently shifts the shutter phase and cycles the 3 noir chapter presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 3.20s (lush 84% Venetian light shafts, illuminated serif title, crimson dot, and suspended dust motes) while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D silver-halide classic film noir chiaroscuro composition on deep velvet black (#060607): diagonal volumetric Venetian-blind light shafts with soft feathered penumbra edges and warm-silver beam falloff, stark high-contrast Playfair Display serif lettering with subtle chiaroscuro shadow-bar modulation, solitary crimson dot focal accent (#DC2626), 44 beam-masked atmospheric dust motes that catch light only inside open shafts, subtle widescreen composition hairlines, and deterministic 35mm silver-halide micro-grain. Zero external photographs, stock bokeh overlays, or copyrighted film titles.

## Tone
Prestige classic film noir chiaroscuro — deep velvet shadow, razor-cut diagonal Venetian silver-halide light beams, stark editorial ivory serif lettering, one surgical crimson focal accent, and unhurried cinematic poise.

---
— Prompt by VibeFather · https://vibefather.ai/t/noir-venetian-blind-title-opener · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
