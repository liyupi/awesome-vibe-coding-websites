---
name: "Warm 35mm Film Burn Wipe Motion"
rounded: "full"
colors:
  espresso_cinema_void: "#0D0A08"
  warm_celluloid_emulsion: "#1A130E"
  nocturnal_midnight_matte: "#0F131B"
  sprocket_strip_charcoal: "#241B15"
  radiant_amber_flare: "#F59E0B"
  molten_crimson_burn: "#DC2626"
  incandescent_halogen_core: "#FFFBEB"
  vintage_parchment_cream: "#F3E6D0"
  moonlight_silver_slate: "#D4DFEE"
  emerald_sync_confirm: "#10B981"
typography:
  cinema_chapter_plate_headlines_act_i_act_ii: { family: "Playfair Display", weights: [600, 700] }
  controls_popover_film_stock_chips_presets: { family: "Inter", weights: [400, 500, 600] }
  35mm_edge_codes_frame_counter_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh dark espresso-black (#0D0A08) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the 35mm perforated cinema frame sits dead-center occupying ~86% width x ~80% height with crisp left and right sprocket strips framing the inner anamorphic picture gate; on 9:16 and 390x844 mobile, the 35mm gate adapts cleanly into a tall vertical cinema strip (narrow subtle left/right sprocket edges, generously scaled stacked 2-line Playfair Display chapter titles with >= 12px edge-code telemetry and >= 72px bottom clearance above the compact capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "16px gentle darkroom bezel radius around the outer 35mm film viewer; 5px authentic rounded-rectangle corners on every 35mm sprocket perforation hole; 999px full-pill corners on the bottom-right floating action capsule and quick-jump phase pills; 16px on the dark espresso Controls/Export popover; 10px on film stock swatches, inputs, and code tabs."
---

# Warm 35mm Film Burn Wipe Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed rich espresso-black (#0D0A08) 60fps deterministic 35mm cinema title wipe motion block featuring authentic perforated sprocket strip framing, animated organic analog film grain, and a radiant procedural Canvas 2D amber-crimson light-leak and chemical film burn sweeping smoothly between two lush editorial title plates ('[PLATE_A_TITLE]' and '[PLATE_B_TITLE]'). At t = 0.00s, Plate A ('ACT I · GOLDEN HOUR') is ALREADY sharply centered, warmly lit, and rich with cinema atmosphere—bold Playfair Display serif typography over warm sepia celluloid emulsion, delicate vignette lighting, crisp 35mm left/right sprocket holes, vintage frame-edge markings, and a glowing ember of warm amber-crimson halation already licking softly along the right film gate edge. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), a radiant additive-blended analog film burn swells diagonally across the frame with organic noise plumes and an incandescent halogen core flash, wiping cleanly into high-contrast nocturnal Plate B ('ACT II · MIDNIGHT REEL') and counter-burning back into Plate A. On initial load, only the live 60fps 35mm cinema stage occupying >= 82% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Filmmakers, creative directors, editorial video producers, fashion/hospitality brands, and launch marketers crafting tactile analog 35mm chapter transitions and cinema reels.
- Tone: Warm, nostalgic, tactile 35mm analog cinema — deep espresso shadow, toasted amber light leaks, vermilion chemical halation, fine organic celluloid grain, and high-craft editorial serif restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Espresso Cinema Void** `#0D0A08` — Full-bleed 100dvh studio surround and deep 35mm darkroom border
- **Warm Celluloid Emulsion** `#1A130E` — Plate A rich dark-sepia cinema frame ground illuminated by soft golden vignette light
- **Nocturnal Midnight Matte** `#0F131B` — Plate B deep indigo-slate nocturnal cinema ground providing vivid contrast across the wipe
- **Sprocket Strip Charcoal** `#241B15` — 35mm perforated vertical film rails, rounded sprocket cutouts, and registration gate rules
- **Radiant Amber Flare** `#F59E0B` — Primary analog light-leak bloom, golden hour warm edge glow, and Controls active highlight
- **Molten Crimson Burn** `#DC2626` — Deep vermilion-crimson chemical film burn tendrils and high-energy optical halation halo
- **Incandescent Halogen Core** `#FFFBEB` — Peak overexposed white-gold core of the sweeping burn flash and crisp Plate A serif ink
- **Vintage Parchment Cream** `#F3E6D0` — Warm editorial subtitle ink, hairline rules, and authentic 35mm edge-code markings
- **Moonlight Silver Slate** `#D4DFEE` — Plate B cool nocturnal serif headline ink and delicate crescent horizon accents
- **Emerald Sync Confirm** `#10B981` — Subtle active playback telemetry dot and Code Drawer copied confirmation indicator

## Typography
- **Cinema Chapter Plate Headlines (ACT I / ACT II)** — Playfair Display (OFL), weights 600/700. Self-host the font files.
- **Controls Popover, Film Stock Chips & Presets** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **35mm Edge Codes, Frame Counter & Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh dark espresso-black (#0D0A08) stage with zero page scroll and zero permanent headers/sidebars/footers. On 1440x900 desktop, the 35mm perforated cinema frame sits dead-center occupying ~86% width x ~80% height with crisp left and right sprocket strips framing the inner anamorphic picture gate; on 9:16 and 390x844 mobile, the 35mm gate adapts cleanly into a tall vertical cinema strip (narrow subtle left/right sprocket edges, generously scaled stacked 2-line Playfair Display chapter titles with >= 12px edge-code telemetry and >= 72px bottom clearance above the compact capsule). Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D analog 35mm film projector frame on espresso-black (#0D0A08): perforated vertical sprocket strips with subtly scrolling frame registration, authentic monospace edge codes ('35MM · ISO 400 · 24A', zero years), multi-layered additive-blend amber/crimson/halogen organic light-leak blooms, delicate hairline scratches and dust specks, deterministic 24fps monochrome-warm organic celluloid grain overlay, and two richly contrasting editorial serif cinema title plates. Zero external stock overlays, photos, or trademarked film stock logos.

## Shapes
- Border radius: 16px gentle darkroom bezel radius around the outer 35mm film viewer; 5px authentic rounded-rectangle corners on every 35mm sprocket perforation hole; 999px full-pill corners on the bottom-right floating action capsule and quick-jump phase pills; 16px on the dark espresso Controls/Export popover; 10px on film stock swatches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Espresso 35mm Cinema Film Burn Stage (Fixed 100vw x 100dvh dark espresso-black (#0D0A08) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 82% focal dominance across 1440x900 desktop and 390x844 portrait mobile (with >= 72px bottom safe clearance above the compact capsule) and zero scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Film Stock, Title & Export Popover (Fixed bottom-16 right-4 z-40 smoked espresso glass panel (bg-[#1A130E]/96 backdrop-blur-2xl border border-[#F3E6D0]/16 rounded-2xl p-4 shadow-2xl) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#120D0A]/96 backdrop-blur-2xl border-l border-[#F3E6D0]/14 with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed espresso-black (#0D0A08) 100dvh stage must center the 35mm film burn cinema gate at >= 82% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on a blank, unlit, or faded-in black screen during t = 0.00s–0.80s: Plate A ('ACT I · GOLDEN HOUR') inside the 35mm sprocket gate MUST already be razor-sharp, warmly lit, textured with organic grain, and kissed by amber edge halation right from frame 0.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never use real film stock brands, camera manufacturers, studios, or trademarked cinema names (no Kodak, Fujifilm, Ilford, Cinestill, Arri, Panavision, IMAX, A24, Premiere, DaVinci, After Effects), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp portrait 35mm framing on 390x844 mobile with >= 12px labels and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second bidirectional cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderFilmBurnFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), with organic 24fps-quantized film grain jitter, subtle micro gate-weave (+/- 0.7px), and procedural chemical light-leak geometry 100% reproducible per frame.
- CRITICAL FRAME-0 PRESENCE (0.00s–0.85s): NEVER open on a dark or unlit frame! At t = 0.00s, editorial Plate A ('ACT I · GOLDEN HOUR') is ALREADY razor-sharp, grandly centered inside the 35mm sprocket-framed cinema gate, warmly lit by a golden tungsten radial wash, paired with fine editorial hairline rules, '[BRAND]' imprint, '[SUB_CAPTION]' ('ANAMORPHIC 35MM · REEL 01'), live 24fps organic film grain, and a rich warm amber-crimson halation ember already kissing the right ~20% border so frame 0 is immediately unmistakable.
- Radiant Amber-Crimson Film Burn Wipe (0.85s–3.35s): Multi-layered procedural light-leak clouds (6 overlapping organic radial & Bezier plasma lobes composited with Canvas 'screen' and 'lighter' additive blending in Molten Crimson Burn #DC2626, Radiant Amber Flare #F59E0B, and Incandescent Halogen Core #FFFBEB) sweep diagonally right-to-left across the 35mm gate, peaking in a luminous warm chemical exposure swell at t = 2.05s that subtly scorches and dissolves Plate A into high-contrast cool nocturnal Plate B ('ACT II · MIDNIGHT REEL') with delicate horizontal chromatic halation streaks.
- Nocturnal Plate B Hold & Reverse Counter-Burn (3.35s–8.00s): Plate B holds crisply from 3.35s–4.85s with cool moonlight silver Playfair Display typography, fine constellation-hairline framing, animated 24fps film grain, and gentle warm edge-leak anticipation on the left border; from 4.85s–7.25s a second organic crimson-amber analog light leak sweeps left-to-right across the gate, revealing Plate A smoothly and settling from 7.25s–8.00s into the exact opening frame at t = 0.00s for an invisible loop.
- Film-stock palette responsiveness & reduced-motion fallback: switching between Amber Tungsten, Crimson Halation, and Sepia Daylight recalculates the light-leak spectral stops and plate toning live; under prefers-reduced-motion: reduce, pause deterministically at the dramatic mid-burn split frame (t = 1.75s, showcasing sharp Playfair serif typography illuminated by a vivid diagonal amber-crimson 35mm light leak inside the sprocket gate) while scrubbing, custom text inputs, and exports remain fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D analog 35mm film projector frame on espresso-black (#0D0A08): perforated vertical sprocket strips with subtly scrolling frame registration, authentic monospace edge codes ('35MM · ISO 400 · 24A', zero years), multi-layered additive-blend amber/crimson/halogen organic light-leak blooms, delicate hairline scratches and dust specks, deterministic 24fps monochrome-warm organic celluloid grain overlay, and two richly contrasting editorial serif cinema title plates. Zero external stock overlays, photos, or trademarked film stock logos.

## Tone
Warm, nostalgic, tactile 35mm analog cinema — deep espresso shadow, toasted amber light leaks, vermilion chemical halation, fine organic celluloid grain, and high-craft editorial serif restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/warm-35mm-film-burn-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
