---
name: "Hand-Drawn Whiteboard Sketch Motion"
rounded: "full"
colors:
  warm_cream_paper: "#FAF6EE"
  sketch_card_ivory: "#FFFDF9"
  notebook_dot_grid: "#E5DBC7"
  fountain_pen_charcoal: "#1F242C"
  graphite_margin_slate: "#5B6472"
  canary_marker_yellow: "#FDE047"
  coral_highlighter_pink: "#FB7185"
  mint_launch_marker: "#34D399"
  cerulean_pencil_blue: "#38BDF8"
typography:
  hand_lettered_sketch_titles_node_headings_arrow_annotations: { family: "Caveat", weights: [500, 600, 700] }
  sub_notes_preset_pills_popover_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  step_badges_frame_readout_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh warm cream notebook paper (#FAF6EE) stage with zero page scroll and zero permanent top/side/bottom chrome. The hand-drawn banner, 3-node creative pipeline cards, arched connector arrows, and floating doodle stars sit balanced dead-center occupying ~82% width on 1440x900 desktop (generous sketchbook paper margins) and automatically reflow into a clean vertical 3-step top-to-bottom sketched flow with downward curved arrows on 9:16 portrait and 390x844 mobile with zero clipping or overlap. Single collapsed bottom-right warm-paper capsule sits 16px inset from viewport edges (<= 40px tall)."
radius: "Organic hand-sketched slightly uneven rounded-rectangle contours (~18px visual radius) on the 3 pipeline cards via procedural rough Bézier curves; 999px full capsule on the bottom-right floating pill and hand-circled LIVE stamp; 16px on the warm-paper Controls/Export popover; 10px on aspect switches, inputs, and code tabs."
---

# Hand-Drawn Whiteboard Sketch Motion — Design System

## Overview
A pure-stage, zero-chrome full-bleed warm cream notebook paper (#FAF6EE) 60fps deterministic motion block presenting a charming animated whiteboard workflow sketch. Crisp multi-pass organic fountain-ink strokes progressively draw a 3-node creative pipeline ([NODE_1] 'Idea Spark' -> [NODE_2] 'AI Prototype' -> [NODE_3] 'Global Launch') under the hand-lettered banner [HEADLINE] ('How Great Ideas Ship'), enriched with animated curved connector arrows, translucent canary yellow (#FDE047) and soft coral (#FB7185) marker highlighter sweeps, bouncing doodle stars, subtle 12fps hand-drawn line-boil warmth, gesture-gated procedural Web Audio pencil-sketch SFX with mute toggle, and deterministic window.__vfSeek(t) time control. On initial load, only the live looping 60fps sketchbook stage occupying >= 75% dead-center and ONE collapsed bottom-right floating warm-paper capsule (<= 40px tall, carrying data-vf-stage-chrome) appear; Controls/Export popover and slide-over React/Motion, GSAP, and Plain HTML Code drawer open strictly on demand.

- Audience: Creators, educators, indie makers, and startup founders producing warm hand-sketched workflow explainers, course intros, social reels, and editorial product stories.
- Tone: Warm, handmade, editorial, joyful, and studio-clean — tactile cotton notebook paper paired with confident fountain-pen ink linework, sunlit marker washes, and bouncy sketchbook charm.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Warm Cream Paper** `#FAF6EE` — Full-bleed 100dvh tactile cold-press notebook paper stage background
- **Sketch Card Ivory** `#FFFDF9` — Subtle warm paper lift fill inside each hand-sketched pipeline node box and bottom-right capsule
- **Notebook Dot Grid** `#E5DBC7` — Delicate architectural drafting dots, subtle sketchbook margin rule, and hairline popover dividers
- **Fountain Pen Charcoal** `#1F242C` — Primary organic multi-pass ink stroke outlines, curved arrows, hand-lettered headlines, and doodles
- **Graphite Margin Slate** `#5B6472` — Secondary penciled step annotations, sub-notes, and Controls popover labels
- **Canary Marker Yellow** `#FDE047` — Translucent chisel-tip highlighter brush sweep behind Idea Spark and lightbulb glow rays
- **Coral Highlighter Pink** `#FB7185` — Translucent chisel-tip highlighter sweep behind AI Prototype, headline double underline, and active pill accent
- **Mint Launch Marker** `#34D399` — Translucent marker sweep behind Global Launch, margin completion checkmarks, and Code copied confirmation
- **Cerulean Pencil Blue** `#38BDF8` — Playful orbital flight arc accents, bouncing doodle star fills, and active timeline scrub handle

## Typography
- **Hand-Lettered Sketch Titles, Node Headings & Arrow Annotations** — Caveat (OFL), weights 500/600/700. Self-host the font files.
- **Sub-Notes, Preset Pills & Popover Controls** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Step Badges, Frame Readout & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh warm cream notebook paper (#FAF6EE) stage with zero page scroll and zero permanent top/side/bottom chrome. The hand-drawn banner, 3-node creative pipeline cards, arched connector arrows, and floating doodle stars sit balanced dead-center occupying ~82% width on 1440x900 desktop (generous sketchbook paper margins) and automatically reflow into a clean vertical 3-step top-to-bottom sketched flow with downward curved arrows on 9:16 portrait and 390x844 mobile with zero clipping or overlap. Single collapsed bottom-right warm-paper capsule sits 16px inset from viewport edges (<= 40px tall).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D editorial sketchbook illustration on warm cream cotton paper (#FAF6EE): deterministic cold-press paper grain texture, delicate drafting dot grid, subtle warm left margin rule, multi-pass organic rough Bézier ink lines with tapered fountain-pen pressure, translucent multiply-blended chisel-tip highlighter sweeps, custom hand-sketched lightbulb/wireframe/paper-plane-globe doodles, animated gliding pen-nib indicator tip along active strokes, and bouncy 4-point doodle stars. Zero external photographs, zero bitmaps, and zero third-party logos.

## Shapes
- Border radius: Organic hand-sketched slightly uneven rounded-rectangle contours (~18px visual radius) on the 3 pipeline cards via procedural rough Bézier curves; 999px full capsule on the bottom-right floating pill and hand-circled LIVE stamp; 16px on the warm-paper Controls/Export popover; 10px on aspect switches, inputs, and code tabs. (token: `full`)

## Components
- Full-Bleed Warm Paper 60fps Whiteboard Workflow Stage (Fixed 100vw x 100dvh warm cream paper (#FAF6EE) container (overflow-hidden) centering the DPR-scaled HTML5 Canvas at >= 75% focal dominance across 1440x900 desktop and 390x844 mobile (responsive vertical reflow on portrait) with zero scroll and zero permanent chrome.)
- Collapsed Bottom-Right Warm-Paper Action Capsule (Fixed bottom-4 right-4 z-30 wrapper with data-vf-stage-chrome, inline-flex items-center gap-1 h-9 sm:h-10 px-1.5 rounded-full, strictly <= 40px height and zero horizontal overflow on 390x844 mobile.)
- On-Demand Sketchbook Controls & Export Popover (Fixed bottom-16 right-4 z-40 warm cream editorial panel (bg-[#FFFDF9]/96 backdrop-blur-2xl border border-[#1F242C]/15 rounded-2xl p-4 shadow-2xl text-[#1F242C]) wrapped in data-vf-stage-chrome with >= 36px touch targets.)
- On-Demand Multi-Engine Slide-Over Code Drawer (Fixed inset-y-0 right-0 z-40 flex flex-col bg-[#1F242C]/97 backdrop-blur-2xl border-l border-[#E5DBC7]/20 text-[#FAF6EE] with sticky tab switcher header and independently scrollable JetBrains Mono code viewport.)

## Do's and Don'ts
- Don't: NO permanent top header, NO permanent sidebar, NO permanent heavy bottom timeline deck, and NO page footer on initial load; the full-bleed warm cream notebook paper (#FAF6EE) 100dvh stage must center the 3-node hand-drawn workflow diagram at >= 75% focal dominance with only ONE collapsed bottom-right floating capsule (<= 40px tall) tagged with data-vf-stage-chrome.
- Don't: Render ZERO 'VibeFather' or 'Template by VibeFather' strings anywhere in the UI, floating capsule, canvas, popover, or copyable code snippets (omit [CREDIT] visually in this pure motion stage), and never use the phrase 'Vibe Motion' anywhere.
- Don't: Never reference real software brands, AI providers, whiteboard apps, or competitors (no Excalidraw, Miro, Figma, Notion, OpenAI, Anthropic, Apple), and never display any calendar dates or years anywhere.
- Don't: No backend, remote API endpoints, analytics scripts, or external HTTP requests at runtime.
- Don't: Never include external CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg, jsdelivr, or cdnjs links) anywhere in index.html, TypeScript source, or the copyable React/Motion, GSAP, and Plain HTML code tabs.
- Don't: Never use href='./' or bare directory links anywhere; use button elements or href='#' only for interactive actions.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: Never autoplay Web Audio on initial page load; initialize AudioContext strictly after an explicit user click on the Audio Mute/Unmute toggle, with zero external .mp3/.wav files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; the warm cream sketchbook canvas must paint immediately visible on frame 0 with crisp ink strokes already drawing Node 1 and the banner, maintaining zero console errors and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Pure deterministic 60fps seamless 8.0-second storytelling cycle (480 frames, speed-scalable 0.5x–2.0x) computed strictly from elapsed seconds t via renderWhiteboardSketchFrame(ctx, w, h, t, config) and externally seekable via window.__vfSeek(t) so every progressive stroke arc-length, chisel-marker brush width, doodle bounce, and line-boil seed is 100% deterministic.
- Immediate lively opening (0.00s–2.10s): Frame 0 opens cleanly with warm notebook paper, the sketched [HEADLINE] banner already drawn with its double coral ink underline, and Node 1 ([NODE_1] 'Idea Spark') briskly completing its organic dual-pass ink box while a warm canary yellow (#FDE047) chisel-tip highlighter sweeps left-to-right behind the label and a glowing lightbulb doodle sparks to life with radiating ink ticks.
- Stage 2 sketch progression (2.10s–4.20s): Curved ink connector arrow 1->2 sweeps smoothly across with dashed motion ticks and handwritten 'Draft in 30s' annotation; Node 2 ([NODE_2] 'AI Prototype') draws its double-pass card outline, a crisp hand-sketched layered UI wireframe doodle with pulsing cursor glyph, and a translucent soft coral (#FB7185) marker highlighter sweep.
- Stage 3 finale & doodle celebration (4.20s–6.70s): Looped connector arrow 2->3 arcs into Node 3 ([NODE_3] 'Global Launch'), sketching its card contour, launching paper-plane and orbital globe doodle with dotted flight trail, mint marker sweep (#34D399), circled 'LIVE!' stamp with overshoot spring pop, margin checkmarks ticking off sequentially, and 6 bouncing 4-point hand-drawn sparkle stars around the canvas.
- Hand-drawn 12fps line-boil hold & gentle page-wipe loop (6.70s–8.00s): The complete illustrated pipeline breathes with subtle 12fps quantized Mulberry32 line-boil vertex jitter (giving classic hand-animated stop-motion warmth while running at silky 60fps), followed by a crisp diagonal sketchbook eraser-sweep transition (7.35s–8.00s) that resets smoothly into frame 0; under prefers-reduced-motion: reduce, pause deterministically on the complete hero illustration frame (t = 6.20s) with zero line-boil jitter while keeping editing, scrubbing, and exports fully interactive.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D editorial sketchbook illustration on warm cream cotton paper (#FAF6EE): deterministic cold-press paper grain texture, delicate drafting dot grid, subtle warm left margin rule, multi-pass organic rough Bézier ink lines with tapered fountain-pen pressure, translucent multiply-blended chisel-tip highlighter sweeps, custom hand-sketched lightbulb/wireframe/paper-plane-globe doodles, animated gliding pen-nib indicator tip along active strokes, and bouncy 4-point doodle stars. Zero external photographs, zero bitmaps, and zero third-party logos.

## Tone
Warm, handmade, editorial, joyful, and studio-clean — tactile cotton notebook paper paired with confident fountain-pen ink linework, sunlit marker washes, and bouncy sketchbook charm.

---
— Prompt by VibeFather · https://vibefather.ai/t/hand-drawn-whiteboard-sketch-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
