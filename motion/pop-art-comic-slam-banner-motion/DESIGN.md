---
name: "Pop Art Comic Slam Banner Motion"
rounded: "none"
colors:
  warm_comic_stock: "#FFFDF5"
  pitch_black_ink: "#111111"
  canary_starburst_yellow: "#FACC15"
  scarlet_action_red: "#EF4444"
  process_cyan_pop: "#06B6D4"
  cobalt_ink_accent: "#2563EB"
  newsprint_cream_shade: "#F3ECD8"
  signal_mint_pop: "#10B981"
typography:
  explosive_comic_starburst_headline_launch_day_speech_bubble_shouts: { family: "Bangers", weights: [400] }
  tilted_ribbon_sub_banner_new_drop_corner_stamp_controls_popover_action_capsule: { family: "Space Grotesk", weights: [500, 600, 700] }
  issue_code_tag_frame_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh warm comic stock (#FFFDF5) canvas framed neatly by a crisp 3px pitch-black comic panel border (#111111) inset 20px from the viewport edges with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, rotating radial speed lines and Ben-Day halftone dot gradients radiate from the exact center behind a commanding layered canary-yellow and scarlet 18-point comic starburst (~760px wide x 450px tall) carrying crisp giant 'LAUNCH DAY!' headline typography (~104px Bangers with 3px black stroke + 6px solid black hard drop shadow) and the tilted Process Cyan 'NEW DROP' ribbon right beneath (~86% visual dominance). The three thick-bordered speech-bubble badges ('60FPS!' upper-left, 'ZERO CODE!' upper-right, 'SHIP NOW!' lower-left) sit cleanly inside the comic frame with generous breathing clearance away from the starburst text and far away from the collapsed bottom-right floating capsule (pinned 16px inset, <= 40px tall). On 9:16 and 390x844 portrait mobile, the comic panel border tightens to 12px inset, the starburst scales proportionally to ~340px wide centered in the middle field, the three speech bubbles sit cleanly above and below the starburst without colliding with text or edges, and >= 76px bottom safe clearance sits above the compact icon-only capsule."
radius: "0px razor-sharp 3px comic panel outer border and corner imprint box; crisp multi-point spiky starburst polygons and comic cloud/oval speech bubbles with pointed pointer tails; 999px full capsule on the bottom-right floating action capsule (with bold 2px black border and hard offset shadow); 12px thick-bordered brutalist-pop corners on the Controls/Export popover."
---

# Pop Art Comic Slam Banner Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm comic stock (#FFFDF5) 60fps deterministic Ben-Day halftone Pop Art comic announcement opener for fictional indie studio [BRAND] ('Boombox Press') framed inside a crisp 3px pitch-black comic-panel border (#111111). Right at t = 0.00s, the punchy Pop Art graphic is ALREADY explosive, sharp, and impeccably aligned—zero blank frame, zero mid-blur—featuring rotating radial halftone speed lines behind a bold canary-yellow (#FACC15) and scarlet (#EF4444) multi-point comic starburst panel carrying hard-shadow offset headline typography ('[HEADLINE_MAIN]', default 'LAUNCH DAY!') paired with a tilted cyan ribbon tag ('[SUB_BANNER]', default 'NEW DROP'), and the opening crisp speech-bubble badge ('60FPS!') already anchored cleanly. Across a seamless 7.0-second deterministic loop exposed via window.__vfSeek(t), successive thick-bordered speech-bubble badges ('60FPS!', 'ZERO CODE!', 'SHIP NOW!' from [BUBBLE_BADGES]) bounce dynamically into balanced corner callout zones with elastic squash-and-stretch spring physics while crisp Ben-Day dots shimmer and radial ink lines rotate smoothly before wrapping invisibly back to t = 0.00s. On initial load, only the live 60fps Pop Art comic stage occupying >= 86% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Indie makers, product marketers, YouTube and social creators, game studios, and playful design teams launching drops with unmistakable vintage Pop Art energy.
- Tone: High-impact mid-century Pop Art comic print — warm cream newsprint stock, bold 3px pitch-black ink outlines, punchy CMYK canary-scarlet-cyan primaries, Ben-Day halftone dots, and snappy spring energy.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Comic Stock** `#FFFDF5` — Full-bleed 100dvh archival newsprint paper canvas with subtle warm Ben-Day texture
- **Pitch Black Ink** `#111111` — Crisp 3px comic panel frame borders, starburst/bubble outlines, hard 6px offset shadows, and bold typography
- **Canary Starburst Yellow** `#FACC15` — Hero central 18-point jagged comic starburst fill, corner stamp accent, and active capsule highlight
- **Scarlet Action Red** `#EF4444` — Secondary offset starburst echo layer, high-energy speech bubble accent, and Ben-Day radial burst dots
- **Process Cyan Pop** `#06B6D4` — Tilted 'NEW DROP' ribbon banner, alternating radial Ben-Day halftone wedge dots, and '60FPS!' bubble highlight
- **Cobalt Ink Accent** `#2563EB` — Secondary comic badge outline contrast and corner print registration mark detail
- **Newsprint Cream Shade** `#F3ECD8` — Subtle alternating warm speed-line rays and soft vintage paper edge margin
- **Signal Mint Pop** `#10B981` — Speech-bubble badge highlight accent ('SHIP NOW!') and Code Drawer copied confirmation

## Typography
- **Explosive Comic Starburst Headline ('LAUNCH DAY!') & Speech Bubble Shouts** — Bangers (OFL), weights 400. Self-host the font files.
- **Tilted Ribbon Sub-Banner ('NEW DROP'), Corner Stamp, Controls Popover & Action Capsule** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Issue Code Tag, Frame Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm comic stock (#FFFDF5) canvas framed neatly by a crisp 3px pitch-black comic panel border (#111111) inset 20px from the viewport edges with zero page scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, rotating radial speed lines and Ben-Day halftone dot gradients radiate from the exact center behind a commanding layered canary-yellow and scarlet 18-point comic starburst (~760px wide x 450px tall) carrying crisp giant 'LAUNCH DAY!' headline typography (~104px Bangers with 3px black stroke + 6px solid black hard drop shadow) and the tilted Process Cyan 'NEW DROP' ribbon right beneath (~86% visual dominance). The three thick-bordered speech-bubble badges ('60FPS!' upper-left, 'ZERO CODE!' upper-right, 'SHIP NOW!' lower-left) sit cleanly inside the comic frame with generous breathing clearance away from the starburst text and far away from the collapsed bottom-right floating capsule (pinned 16px inset, <= 40px tall). On 9:16 and 390x844 portrait mobile, the comic panel border tightens to 12px inset, the starburst scales proportionally to ~340px wide centered in the middle field, the three speech bubbles sit cleanly above and below the starburst without colliding with text or edges, and >= 76px bottom safe clearance sits above the compact icon-only capsule.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D vintage Pop Art comic print artwork on warm newsprint stock (#FFFDF5): 3px pitch-black outer panel frame with corner imprint stamp, 24 rotating radial speed-line wedges layered with authentic diagonal Ben-Day halftone dot matrices, dual-layer canary-yellow and scarlet spiky comic starburst with 6px hard ink shadow, tilted cyan sub-banner ribbon, thick-outlined speech-bubble badges with comic pointer tails and ink-spark bursts, and subtle CMYK misregistration print accents. Zero external clip-art, copyrighted comic art, or stock bitmaps.

## Shapes
- Border radius: 0px razor-sharp 3px comic panel outer border and corner imprint box; crisp multi-point spiky starburst polygons and comic cloud/oval speech bubbles with pointed pointer tails; 999px full capsule on the bottom-right floating action capsule (with bold 2px black border and hard offset shadow); 12px thick-bordered brutalist-pop corners on the Controls/Export popover. (token: `none`)

## Components
- Full-Bleed Warm Comic Stock 60fps Starburst Stage (Fixed 100vw x 100dvh warm comic stock (#FFFDF5) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 86% focal dominance inside 3px pitch-black comic borders across 1440x900 desktop and 390x844 portrait mobile (scaled starburst and non-overlapping speech bubbles with >= 76px bottom clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Comic Copy, Halftone Palette & Export Popover (Fixed bottom-16 right-4 z-40 ink-bordered comic panel (bg-[#FFFDF5] border-2 border-[#111111] shadow-[5px_5px_0_#111111] rounded-2xl p-4 text-[#111111]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#141414]/98 border-l-2 border-[#FACC15]/50 text-[#FFFDF5] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm comic stock (#FFFDF5) 100dvh stage framed by 3px pitch-black comic borders must center the starburst panel and speech bubbles at >= 86% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on empty cream stock or mid-blur typography during t = 0.00s–1.20s: right at t = 0.00s, the crisp 3px black panel frame, rotating radial halftone speed lines, canary-yellow & scarlet comic starburst, razor-sharp 'LAUNCH DAY! · NEW DROP' offset headline, and opening speech-bubble badge MUST already be vividly drawn and unmistakably legible.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real comic publishers, superhero franchises, or copyrighted pop-art paintings, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, crisp balanced mobile proportions at 390x844 with zero speech-bubble clipping and >= 76px bottom safe clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 7.0-second cycle (420 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderPopArtFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t) so every rotating speed-line ray, Ben-Day halftone pulse, starburst micro-tilt, and elastic speech-bubble squash-and-stretch frame is 100% pixel-reproducible.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on empty cream paper or mid-blur scaling! Right at t = 0.00s, the crisp 3px comic panel border, rotating radial Ben-Day halftone speed lines, vibrant canary-yellow & scarlet comic starburst panel, razor-sharp hard-shadow 'LAUNCH DAY!' + 'NEW DROP' headline, and the first speech-bubble badge ('60FPS!') are ALREADY bold, razor-sharp, and completely legible.
- Phase 1 — Starburst Micro-Slam & Staggered Speech-Bubble Pop Cascade (0.00s–2.20s): The central starburst executes a crisp tactile comic punch micro-bounce (scale 1.00 -> 1.045 -> 1.00, zero blur) while 'ZERO CODE!' pops cleanly into the upper-right slot at t = 0.45s and 'SHIP NOW!' pops cleanly into the lower-left slot at t = 0.95s using snappy damped elastic overshoot physics (scaleX/scaleY squash-and-stretch settling crisp within 420ms) accompanied by miniature comic ink-spark lines and optional playful comic-pop Web Audio blips.
- Phase 2 — High-Energy Pop Art Hold & Halftone Beat (2.20s–5.40s): All three speech-bubble badges ('60FPS!', 'ZERO CODE!', 'SHIP NOW!') remain boldly displayed around the 'LAUNCH DAY! · NEW DROP' starburst while the 24 radial speed-line wedges rotate continuously at constant angular velocity (completing an exact 1-wedge periodic step over 7.0s for invisible seam wrap), Ben-Day dots subtly pulse outward on beat, and each badge takes a joyful 1-beat comic wiggle accent.
- Phase 3 — Snap Reset Transition to Frame-0 Parity (5.40s–7.00s): Between 5.60s and 6.60s, the second and third speech bubbles perform a snappy cartoon zip-tuck pulse while the starburst and '60FPS!' badge stay rock-solid and razor-sharp, returning cleanly to exact t = 0.00s alignment at t = 7.00s with zero blank frames. Clicking anywhere on the comic panel triggers an instant elastic slam burst and cycles the 3 drop presets; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 2.80s (full starburst, crisp headline, and all three speech bubbles locked crisply in place) while live editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D vintage Pop Art comic print artwork on warm newsprint stock (#FFFDF5): 3px pitch-black outer panel frame with corner imprint stamp, 24 rotating radial speed-line wedges layered with authentic diagonal Ben-Day halftone dot matrices, dual-layer canary-yellow and scarlet spiky comic starburst with 6px hard ink shadow, tilted cyan sub-banner ribbon, thick-outlined speech-bubble badges with comic pointer tails and ink-spark bursts, and subtle CMYK misregistration print accents. Zero external clip-art, copyrighted comic art, or stock bitmaps.

## Tone
High-impact mid-century Pop Art comic print — warm cream newsprint stock, bold 3px pitch-black ink outlines, punchy CMYK canary-scarlet-cyan primaries, Ben-Day halftone dots, and snappy spring energy.

---
— Prompt by VibeFather · https://vibefather.ai/t/pop-art-comic-slam-banner-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
