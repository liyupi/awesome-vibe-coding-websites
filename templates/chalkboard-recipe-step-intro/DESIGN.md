---
name: "Chalkboard Recipe Step Intro"
rounded: "full"
colors:
  matte_slate_blackboard: "#1B211E"
  deep_chalkboard_edge: "#121715"
  dusty_chalk_white: "#F4F2EA"
  butter_pastel_chalk: "#FDE68A"
  coral_pastel_chalk: "#FCA5A5"
  sage_chalk_leaf: "#A7C4B5"
  muted_slate_dust: "#94A39C"
  chalk_mint_confirm: "#34D399"
typography:
  expressive_hand_lettered_chalk_title_step_card_headings_daily_craft_pour_over: { family: "Caveat", weights: [500, 600, 700] }
  crisp_recipe_step_sub_captions_controls_popover_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  brew_ratio_badges_frame_counter_slide_over_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 100vw x 100dvh matte slate blackboard (#1B211E) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, a charming hand-sketched botanical chalk wreath border frames ~88% width x ~84% height of the slate; the upper half showcases a sketchy pour-over dripper icon with curling steam wisps beside the bold Dusty Chalk White + Butter Pastel title lockup ('DAILY CRAFT · POUR OVER'), while the lower half cleanly displays three balanced hand-sketched recipe cards ('01 Grind', '02 Bloom', '03 Pour') in a horizontal 3-column row connected by playful curved dashed chalk arrows. On 9:16 and 390x844 mobile portrait, the chalkboard re-proportions naturally into a cozy vertical café menu board (~92% width x ~80% height, >= 72px bottom safe clearance above the compact capsule) stacking the chalk title header above the 3 compact recipe step cards linked by gentle downward curved arrows with >= 13px step details and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "14px organically hand-sketched slightly uneven double chalk-line card corners on the 3 recipe step cards; 999px full capsule on the bottom-right floating action capsule; 14px matte slate corners on the Controls/Export popover; 8px on inputs, presets, and palette swatches."
---

# Chalkboard Recipe Step Intro — Design System

## Overview
A pure-stage, zero-chrome full-bleed matte slate blackboard (#1B211E) 60fps deterministic café & culinary creator tutorial opener for fictional coffee atelier [BRAND] ('Alder Roastery'). Right at t = 0.00s, the warm hand-crafted chalkboard layout is ALREADY richly illustrated, balanced, and unmistakable—never blank slate—featuring a delicate hand-sketched leafy chalk wreath frame, dusty chalk-white (#F4F2EA) headline lockup ('[TITLE_MAIN] · [SUB_METHOD]', default 'DAILY CRAFT · POUR OVER') with butter-pastel (#FDE68A) chalk banners, curling hand-drawn steam wisps above a chalk pour-over carafe doodle, and three clear framed recipe step cards ('[STEP_1]', '[STEP_2]', '[STEP_3]', defaults 'Grind', 'Bloom', 'Pour') linked by curved chalk step arrows. Across a seamless 8.0-second deterministic loop exposed via window.__vfSeek(t), each recipe card illuminates sequentially with textured chalk highlights, brisk hand-drawn coral (#FCA5A5) and butter (#FDE68A) checkmarks sketch smoothly inside each step's chalk box, curved arrows pulse forward along the recipe flow, and gentle chalk steam wisps drift continuously upward. On initial load, only the live 60fps chalkboard tutorial stage occupying >= 84% focal dominance and ONE collapsed bottom-right floating capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Coffee roasters, culinary YouTubers, cozy café owners, recipe filmmakers, and hands-on craft educators opening step-by-step video tutorials.
- Tone: Cozy artisan café warmth — matte slate blackboard dust, tactile pastel butter and coral chalk strokes, playful hand-drawn botanical doodles, and clear instructional rhythm.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Matte Slate Blackboard** `#1B211E` — Full-bleed 100dvh authentic green-slate classroom & café blackboard surface with subtle wiped chalk dust
- **Deep Chalkboard Edge** `#121715` — Soft outer vignette depth and recessed recipe step card backing contrast
- **Dusty Chalk White** `#F4F2EA` — Primary hand-lettered headline, sketch card borders, pour-over dripper doodle, and curling steam wisps
- **Butter Pastel Chalk** `#FDE68A` — Warm butter-yellow chalk highlights, active recipe step glow, botanical berry dots, and method accents
- **Coral Pastel Chalk** `#FCA5A5` — Playful coral chalk animated checkmarks, step numbers ('01', '02', '03'), and hand-sketched ribbon flourishes
- **Sage Chalk Leaf** `#A7C4B5` — Hand-drawn botanical chalk wreath leaves framing the board corners and curved connecting step arrows
- **Muted Slate Dust** `#94A39C` — Subtle recipe gram/ratio micro-captions, eraser smudge haze, and delicate chalk guideline dots
- **Chalk Mint Confirm** `#34D399` — Active capsule state highlight and Code Drawer copied check confirmation

## Typography
- **Expressive Hand-Lettered Chalk Title & Step Card Headings ('DAILY CRAFT · POUR OVER')** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Crisp Recipe Step Sub-Captions, Controls Popover & Capsule Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Brew Ratio Badges, Frame Counter & Slide-Over Code Drawer** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh matte slate blackboard (#1B211E) stage with zero scroll and zero permanent headers, sidebars, or footers. On 1440x900 desktop, a charming hand-sketched botanical chalk wreath border frames ~88% width x ~84% height of the slate; the upper half showcases a sketchy pour-over dripper icon with curling steam wisps beside the bold Dusty Chalk White + Butter Pastel title lockup ('DAILY CRAFT · POUR OVER'), while the lower half cleanly displays three balanced hand-sketched recipe cards ('01 Grind', '02 Bloom', '03 Pour') in a horizontal 3-column row connected by playful curved dashed chalk arrows. On 9:16 and 390x844 mobile portrait, the chalkboard re-proportions naturally into a cozy vertical café menu board (~92% width x ~80% height, >= 72px bottom safe clearance above the compact capsule) stacking the chalk title header above the 3 compact recipe step cards linked by gentle downward curved arrows with >= 13px step details and zero horizontal overflow. Single collapsed bottom-right floating capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D matte slate blackboard (#1B211E) with authentic dry-chalk wiped dust texture, hand-sketched sage & dusty-white botanical wreath border, sketchy pour-over carafe icon with rising steam curls, 3 hand-drawn recipe step cards with pastel checkmarks and curved connecting arrows, and expressive Caveat chalk typography. Zero external chalkboard photos, brush PNGs, or trademarks.

## Shapes
- Border radius: 14px organically hand-sketched slightly uneven double chalk-line card corners on the 3 recipe step cards; 999px full capsule on the bottom-right floating action capsule; 14px matte slate corners on the Controls/Export popover; 8px on inputs, presets, and palette swatches. (token: `full`)

## Components
- Full-Bleed Matte Slate Chalkboard Recipe Stage (Fixed 100vw x 100dvh matte slate blackboard (#1B211E) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 84% focal dominance across 1440x900 desktop (3-column horizontal step flow) and 390x844 portrait mobile (vertical café menu stack with >= 13px captions and >= 72px bottom safe clearance above the compact capsule) and zero page scroll.)
- Collapsed Bottom-Right Floating Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and compact icon-only layout on 390x844 mobile with zero horizontal overflow.)
- On-Demand Recipe Steps, Chalk Palette & Export Popover (Fixed bottom-16 right-4 z-40 matte slate glass panel (bg-[#161C19]/96 backdrop-blur-2xl border border-[#F4F2EA]/18 rounded-2xl p-4 shadow-2xl text-[#F4F2EA]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#121715]/97 backdrop-blur-2xl border-l border-[#F4F2EA]/16 text-[#F4F2EA] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed matte slate blackboard (#1B211E) 100dvh stage must center the chalk wreath, title, and 3 recipe step cards at >= 84% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: NEVER open on an empty blank blackboard or hidden step cards during t = 0.00s–1.20s: right from t = 0.00s, the hand-sketched chalk wreath frame, bold 'DAILY CRAFT · POUR OVER' chalk headline, curling steam wisps, and all 3 recipe step cards ('Grind', 'Bloom', 'Pour') with curved arrows MUST already be richly visible and crisp.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real coffee chains, café brands, or recipe outlets, and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; guarantee zero console errors, cozy vertical café menu framing on 390x844 mobile with >= 13px step captions and >= 72px bottom clearance above the compact capsule, and zero horizontal overflow.

## Motion
- Pure deterministic 60fps seamless 8.0-second cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderChalkboardFrame(ctx, w, h, t, config) and externally controllable via window.__vfSeek(t), mathematically periodic so t = 0.00s and t = 8.00s match identically with subtle 12fps-feel chalk line boil quantized cleanly over the 60fps steam and arrow flow.
- CRITICAL FRAME-0 PRESENCE (0.00s–1.20s): NEVER open on an empty slate or blank step cards! Right at t = 0.00s, the complete hand-sketched botanical chalk wreath frame, bold 'DAILY CRAFT · POUR OVER' chalk headline, curling coffee steam wisps, all three illustrated recipe step cards ('01 Grind', '02 Bloom', '03 Pour') with step 1 already freshly highlighted in Butter Pastel (#FDE68A), and connecting curved chalk arrows are ALREADY warmly drawn and completely legible.
- Sequential Step-by-Step Chalk Checkmark & Arrow Cycle (0.40s–6.40s): Step 1 ('Grind') draws a snappy animated coral-chalk checkmark (#FCA5A5) at 0.50s–1.20s as the curved chalk arrow arcs energetically toward Step 2; Step 2 ('Bloom') illuminates in Butter Pastel and sketches its chalk checkmark at 2.40s–3.10s with arrow pulse to Step 3; Step 3 ('Pour') illuminates and sketches its final triumphant double-ring chalk checkmark at 4.50s–5.30s accompanied by gentle celebratory chalk star sparkles.
- Continuous Coffee Steam Wisps & Wreath Sway (0.00s–8.00s): Three layered dry-chalk coffee steam curls rise smoothly from the sketched pour-over carafe using exact periodic sine harmonics while corner chalk wreath leaves gently breathe.
- Celebration Hold & Seamless Reset (6.40s–8.00s): All 3 checked steps glow warmly together from 5.30s–6.90s before softly dusting back into the poised Frame-0 active-Step-1 state by t = 8.00s (never erasing the cards or titles). Clicking the stage jumps immediately to the next recipe step; Spacebar toggles Play/Pause. Under prefers-reduced-motion: reduce, pause deterministically at t = 5.60s (all 3 recipe steps cleanly checked with steam wisps and crisp botanical wreath) while live text editing, scrubbing, and exports stay active.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D matte slate blackboard (#1B211E) with authentic dry-chalk wiped dust texture, hand-sketched sage & dusty-white botanical wreath border, sketchy pour-over carafe icon with rising steam curls, 3 hand-drawn recipe step cards with pastel checkmarks and curved connecting arrows, and expressive Caveat chalk typography. Zero external chalkboard photos, brush PNGs, or trademarks.

## Tone
Cozy artisan café warmth — matte slate blackboard dust, tactile pastel butter and coral chalk strokes, playful hand-drawn botanical doodles, and clear instructional rhythm.

---
— Prompt by VibeFather · https://vibefather.ai/t/chalkboard-recipe-step-intro · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
