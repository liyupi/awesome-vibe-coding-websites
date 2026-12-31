---
name: "Film Burn Halftone Transition FX"
rounded: "full"
colors:
  darkroom_void: "#070606"
  noir_indigo_plate_a: "#0B101B"
  archival_ivory_plate_b: "#F3ECE1"
  sepia_print_ink: "#16110E"
  tungsten_amber_burn: "#F59E0B"
  halation_crimson: "#E11D48"
  filament_gold_core: "#FDE68A"
  optical_silver_ivory: "#F8FAFC"
  sprocket_charcoal: "#191514"
typography:
  editorial_showcase_plate_display_headlines_scene_a_scene_b: { family: "Cormorant Garamond Variable", weights: [600, 700] }
  editorial_kickers_scene_subtitles_curve_badges_studio_drawer_ui: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  35mm_sprocket_edge_stamp_frame_counter_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "Full-viewport locked zero-scroll darkroom stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Centers the high-DPI 16:9 or 9:16 35mm cinema aperture cleanly with >= 72px clearance above the bottom-right floating control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, reserve clean 5.5% outer sprocket rails on left/right (4.5% on narrow 9:16), keep Plate A and Plate B display headlines and optical artwork strictly centered inside the inner 76% safe title area with auto-fitted `ctx.measureText` typography so long custom titles never clip or touch sprocket holes."
radius: "10px subtle 35mm optical aperture frame corner radius, 4px rounded film sprocket perforations, 9999px frosted darkroom control pill, 16px collapsible Studio popover drawer."
---

# Film Burn Halftone Transition FX — Design System

## Overview
A pure zero-chrome darkroom studio-stage 60fps deterministic analog cinema transition effect for [BRAND] bridging two customizable editorial showcase plates ('[PLATE_A_TITLE]' and '[PLATE_B_TITLE]', film-gate edge stamp '[STOCK_CODE]', primary burn flare accent [BURN_ACCENT]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Combines organic 35mm amber-crimson-tungsten light-leak film burns, a crisp procedural angled halftone dot-matrix dissolve seam, subtle 35mm sprocket perforation rails with deterministic gate micro-jitter, and fine silver-halide film grain—plus a genuine Transparent Alpha-Key Overlay mode for NLE video editors. Includes 16:9 & 9:16 toggle, scrubbable transition curve presets, local watermark-free 60fps WebM & 2x PNG export, and live Web / HyperFrames / Remotion code folded inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: Video editors, creative directors, motion designers, independent filmmakers, and SaaS launch video producers needing authentic 35mm film burn and halftone dissolve transitions or transparent alpha-key overlays.
- Tone: Tactile 35mm analog editorial cinema: warm tungsten-amber optical halation, deep crimson emulsion bleed, razor-crisp Swiss halftone print geometry, architectural darkroom precision, and gallery-grade typographic contrast.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Darkroom Void** `#070606` — Full-viewport zero-chrome minimalist studio stage backdrop framing the 35mm cinema aperture
- **Noir Indigo Plate A** `#0B101B` — Deep cool midnight canvas for Scene A showcase plate, creating dramatic temperature contrast against the warm burn
- **Archival Ivory Plate B** `#F3ECE1` — Warm tactile editorial paper canvas for Scene B showcase plate revealed across the halftone dissolve seam
- **Sepia Print Ink** `#16110E` — High-contrast headline typography, geometric optical rings, and crisp editorial rules on Plate B
- **Tungsten Amber Burn** `#F59E0B` — Default [BURN_ACCENT] powering the luminous 35mm light leak mid-flare and active transition progress highlight
- **Halation Crimson** `#E11D48` — Organic deep-red optical emulsion bleed along the outer edge of the 35mm film burn and sprocket glow
- **Filament Gold Core** `#FDE68A` — Delicate bright specular highlight ribbon nestled tightly along the halftone dissolve wave crest
- **Optical Silver Ivory** `#F8FAFC` — Crisp Scene A display headline, viewfinder telemetry indices, and darkroom pill labels
- **Sprocket Charcoal** `#191514` — Outer 35mm film gate border rail and frosted bottom-right floating control pill surface

## Typography
- **Editorial Showcase Plate Display Headlines (Scene A & Scene B)** — Cormorant Garamond Variable (OFL), weights 600/700. Self-host the font files.
- **Editorial Kickers, Scene Subtitles, Curve Badges & Studio Drawer UI** — Space Grotesk Variable (OFL), weights 500/600/700. Self-host the font files.
- **35mm Sprocket Edge Stamp, Frame Counter, Timecode & Code Export** — JetBrains Mono Variable (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Full-viewport locked zero-scroll darkroom stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Centers the high-DPI 16:9 or 9:16 35mm cinema aperture cleanly with >= 72px clearance above the bottom-right floating control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, reserve clean 5.5% outer sprocket rails on left/right (4.5% on narrow 9:16), keep Plate A and Plate B display headlines and optical artwork strictly centered inside the inner 76% safe title area with auto-fitted `ctx.measureText` typography so long custom titles never clip or touch sprocket holes.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural high-DPI HTML5 Canvas 2D analog cinema graphics: dual contrasting editorial showcase plates with precision optical lens rings and typographic grids, offscreen masked angled halftone dot-matrix dissolve seam, multi-lobe feathered 35mm amber-crimson-tungsten light leak flares, 35mm sprocket perforation rails with edge codes, subtle deterministic gate micro-jitter, and seeded silver-halide film grain. Zero external images or video files.

## Shapes
- Border radius: 10px subtle 35mm optical aperture frame corner radius, 4px rounded film sprocket perforations, 9999px frosted darkroom control pill, 16px collapsible Studio popover drawer. (token: `full`)

## Components
- Full-Viewport 35mm Film Burn & Halftone Stage (Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Preserves exact 16:9 or 9:16 cinema aperture geometry with >= 72px clearance above the floating bottom-right control pill, zero horizontal scrollbars, zero clipped sprocket markings, and zero text overlap on both 1440x900 desktop and 390x844 mobile.)
- Corner Floating Playhead Pill & Collapsible Studio Drawer (Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp 1px warm-zinc hairline border, non-wrapping compact controls, and strict 0px horizontal overflow.)

## Do's and Don'ts
- Don't: Do NOT blow out or wash out Scene A or Scene B headlines into unreadable solid white/orange glare during the film burn; keep all light-leak flares feathered along the dissolve seam and sprocket edges so typography retains crisp high contrast at every timestamp t.
- Don't: Do NOT overlap Scene A text and Scene B text translucently on top of each other during the dissolve; always composite Scene A and Scene B cleanly through the sharp offscreen halftone dot-matrix mask so each pixel crisply belongs to one plate or the other.
- Don't: Do NOT render a blank, solid-black, or static burn-free frame at any timestamp t in [0.0, 6.0]; open cleanly at the dramatic mid-dissolve hero peak frame t = 2.40s and keep living subtle edge halation and halftone accents active even during brief plate holds.
- Don't: Do NOT display any calendar years (no 2023/2024/2025/2026/2027), production dates, or copyright years anywhere on the film edge codes, plates, or default inputs; use timeless stock notations like '35MM · TUNGSTEN 400'.
- Don't: Do NOT mention any real film stock brands, camera manufacturers, NLE video editor trademarks, or competitor names anywhere in copy, code, or comments.
- Don't: Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport darkroom stage.
- Don't: Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right playhead pill and collapsible Studio drawer wrapper, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the expanded Studio drawer footer.
- Don't: Do NOT omit `window.__VF_RENDER_AT__(t)` or exported `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Don't: Do NOT allow sprocket rails, edge codes, or long custom plate titles to clip or collide with the bottom-right floating control pill on 1440x900 desktop or 390x844 mobile (in both 16:9 and 9:16).
- Don't: Do NOT rely on WebGL or external video/image files that break transparent alpha export; keep the renderer 100% pure Canvas 2D so Alpha-Key WebM and 2x PNG exports preserve true transparency.
- Don't: Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed any CDN URLs (no fonts.googleapis, fonts.gstatic, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

## Motion
- Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts crisply at the signature hero peak frame t = 2.40s (and locks cleanly at t = 2.40s when prefers-reduced-motion is active), showcasing a dramatic diagonal halftone dot-matrix wave and feathered 35mm amber-crimson light leak ribbon simultaneously bridging Midnight Plate A and Warm Ivory Plate B with full headline legibility.
- Phase 1 (t = 0.00s to 1.25s — Scene A Noir Plate & Warm Edge Halation): Displays crisp Midnight Indigo Plate A ('[PLATE_A_TITLE]', tracked 'SCENE 01 · OPENING REEL' kicker, subtle concentric optical aperture rings, and [BRAND] corner stamp) accented by a living warm amber-crimson 35mm edge light leak glowing gently along the right sprocket rail and crisp corner halftone texture dots.
- Phase 2 (t = 1.25s to 3.15s — Forward A -> B Halftone Dissolve & 35mm Film Burn): Driven by the active scrubbable transition curve (default smooth S-curve easing), an angled 32-degree halftone dot-matrix wave sweeps smoothly from bottom-right to top-left across 1.90s, progressively revealing Warm Archival Ivory Plate B ('[PLATE_B_TITLE]') through crisp circular halftone dots while multi-lobe tungsten-amber (#F59E0B) and crimson (#E11D48) light-leak flares bloom organically along the moving seam with subtle ±1.8px deterministic sprocket gate micro-jitter.
- Phase 3 (t = 3.15s to 4.25s — Scene B Ivory Plate & Residual Emulsion Glow): Settles cleanly onto Warm Archival Ivory Plate B ('[PLATE_B_TITLE]', tracked 'SCENE 02 · FEATURE CUT' kicker, deep sepia architectural prism rings) with lingering amber-crimson halation breathing softly along the left sprocket edge and fine deterministic analog grain.
- Phase 4 (t = 4.25s to 6.00s — Seamless Reverse B -> A Film Burn Sweep): Executes a smooth reverse diagonal halftone dot-matrix and amber-crimson light leak burn returning cleanly to Midnight Plate A at t = 6.00s === 0.00s with zero dark cutout or empty flash frame.

## Imagery
100% procedural high-DPI HTML5 Canvas 2D analog cinema graphics: dual contrasting editorial showcase plates with precision optical lens rings and typographic grids, offscreen masked angled halftone dot-matrix dissolve seam, multi-lobe feathered 35mm amber-crimson-tungsten light leak flares, 35mm sprocket perforation rails with edge codes, subtle deterministic gate micro-jitter, and seeded silver-halide film grain. Zero external images or video files.

## Tone
Tactile 35mm analog editorial cinema: warm tungsten-amber optical halation, deep crimson emulsion bleed, razor-crisp Swiss halftone print geometry, architectural darkroom precision, and gallery-grade typographic contrast.

---
— Prompt by VibeFather · https://vibefather.ai/t/film-burn-halftone-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
