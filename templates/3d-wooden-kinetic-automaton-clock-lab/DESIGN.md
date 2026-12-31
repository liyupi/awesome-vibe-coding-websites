---
name: "3D Wooden Kinetic Automaton Clock Lab"
rounded: "full"
colors:
  archival_parchment: "#F4EDE0"
  drafting_vellum: "#ECE1CE"
  walnut_alcove: "#231914"
  deep_oiled_walnut: "#3B2418"
  burnished_horology_brass: "#B8862D"
  prussian_blued_steel: "#1E3A5F"
  espresso_ink: "#1E1712"
  sepia_graphite: "#655648"
  drafting_rule_hairline: "#D5C5AD"
typography:
  artisanal_display_serif_headings_calibre_marks: { family: "Fraunces", weights: [400, 500, 600] }
  primary_tactile_ui_controls_labels_prose: { family: "DM Sans", weights: [400, 500, 600, 700] }
  tooth_counts_gear_ratios_beat_frequencies_tolerances: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Desktop 3D horology bench hero fits cleanly in a single viewport (calc(100vh - 68px), min-h-[760px], max-h-[940px]) pairing the illuminated Walnut Alcove 3D canvas with a 380px Drafting Vellum control rail; subsequent sections center inside max-w-[1360px] with 20px mobile / 44px desktop horizontal padding and crisp 72px–92px vertical spacing so interactive tools and controls stay visible together above the fold."
radius: "Tactile woodworking chamfered edges: 4px on drafting sheets and specification tables, 8px on control bench cards and material chips, 9999px full-pill for compact non-clipping camera view toggles and ratio presets."
---

# 3D Wooden Kinetic Automaton Clock Lab — Design System

## Overview
Build an extraordinary Three.js 3D handcrafted walnut and brushed-brass mechanical gear-train automaton clock physics lab for [BRAND], showcasing [CALIBRE_NAME]. The site presents a full-viewport procedural 3D skeletonized wooden clock featuring mathematically exact meshing involute spur gears, a deadbeat anchor escapement wheel, a swinging weighted brass bob pendulum, a wound mainspring barrel with power reserve indicator, coaxial minute/hour hands, and a Prussian-enamel planetary moonphase dial—all driven by synchronized angular velocity ratios. Visitors toggle Assembled, Exploded Assembly, and X-Ray Gear Train views plus Macro Escapement and Moonphase cameras, tune pendulum length, gear ratio presets, and simulation speed, listen to optional procedural Web Audio warm wooden escapement ticks, analyze a live 2D involute tooth & harmonic oscilloscope workbench, and export high-DPI PNG blueprint cards, printable PDF engineering sheets, and JSON calibration specs locally in the browser.

- Audience: Mechanical engineers, horology enthusiasts, industrial designers, kinetic sculptors, STEM educators, and craftsmanship-focused makers exploring precision wooden gear-train kinematics.
- Tone: Artisanal horological benchcraft paired with rigorous mechanical precision: warm drafting-vellum clarity, exact tooth counts, modules, pitch diameters, and acoustic subtlety free of gimmicks or hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Archival Parchment** `#F4EDE0` — Primary warm drafting-paper canvas across editorial bands and print sheets
- **Drafting Vellum** `#ECE1CE` — Elevated tactile bench inspector panels, blueprint cards, and specification ledgers
- **Walnut Alcove** `#231914` — Warm dark oiled-walnut studio surround behind the brightly illuminated 3D clockwork stage
- **Deep Oiled Walnut** `#3B2418` — Rich hardwood primary structural accent for primary CTAs, headers, and frame details
- **Burnished Horology Brass** `#B8862D` — Primary luminous metallic accent across hero highlights, active sliders, escapement telemetry, and brass gears
- **Prussian Blued Steel** `#1E3A5F` — Strong secondary horological accent used in blued-steel clock hands, moonphase enamel disc, kinematic vector diagrams, and oscilloscope traces
- **Espresso Ink** `#1E1712` — High-contrast primary typography and precision tabular numerals (WCAG AAA on parchment)
- **Sepia Graphite** `#655648` — Secondary engineering annotations, caliper units, and inactive controls (WCAG AA compliant)
- **Drafting Rule Hairline** `#D5C5AD` — 1px copperplate borders, drafting grid hairlines, and gear ledger dividers

## Typography
- **Artisanal display serif headings & calibre marks** — Fraunces (OFL), weights 400/500/600. Self-host the font files.
- **Primary tactile UI controls, labels & prose** — DM Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Tooth counts, gear ratios, beat frequencies & tolerances** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Desktop 3D horology bench hero fits cleanly in a single viewport (calc(100vh - 68px), min-h-[760px], max-h-[940px]) pairing the illuminated Walnut Alcove 3D canvas with a 380px Drafting Vellum control rail; subsequent sections center inside max-w-[1360px] with 20px mobile / 44px desktop horizontal padding and crisp 72px–92px vertical spacing so interactive tools and controls stay visible together above the fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL Three.js involute spur gears, deadbeat anchor escapement, weighted brass pendulum, coiled blued-steel mainspring barrel, planetary moonphase disc, and skeletonized walnut bridge plates with deterministic 512x512 CanvasTexture woodgrain and radial brushed-brass maps; paired with precision 2D SVG involute tooth-profile schematics and a HiDPI Canvas harmonic oscilloscope. Zero external images or HDRIs.

## Shapes
- Border radius: Tactile woodworking chamfered edges: 4px on drafting sheets and specification tables, 8px on control bench cards and material chips, 9999px full-pill for compact non-clipping camera view toggles and ratio presets. (token: `full`)

## Components
- Archival Drafting Navigation Bar (Sticky 68px height full-width bar with max-w-[1440px] inner flex container; on mobile (< 768px) collapses anchor links into a clean toggle drawer while keeping brand mark, audio toggle, and export CTA immediately accessible with >= 44px touch targets.)
- 3D Wooden Kinetic Automaton Clock Lab Hero (Desktop (>= 1024px): full-bleed split bench calc(100vh - 68px) min-h-[760px] max-h-[940px] with flex-1 Walnut Alcove WebGL stage on the left and scrollable 380px Drafting Vellum inspector on the right separated by a 1px #D5C5AD rule. Mobile (390px): 430px-tall full-width WebGL stage with compact top badge and clean wrapping 5-button camera bar (zero horizontal clipping), followed by full-width tabbed Bench Inspector with zero overflow.)
- Interactive 2D Involute Gear Train & Tooth-Profile Explorer (Compact header with 6 assembly pills above a 12-column grid (7 cols SVG dual blueprint canvas on #ECE1CE with fine copperplate gridlines, 5 cols Mechanical Anatomy Dossier). On mobile (< 640px), the two SVG diagrams stack at full card width with legible >= 11px typography and >= 44px tap targets so every annotation remains crisp and readable.)
- Pendulum Harmonic & Deadbeat Escapement Oscilloscope (Compact single-row section title with live beat-rate badge above a balanced 12-column split (7 cols real-time dual-trace canvas oscilloscope with crisp axis ticks and legend, 5 cols Regulation & Thermal Drift card) sized cleanly so the oscilloscope and controls stay visible together at 1440x900.)
- Gear-Ratio Engineering Sheet & Offline Export Studio (Full-width Drafting Vellum ledger card housing the populated 6-stage engineering table (horizontally scrollable cleanly on 390px mobile), followed by a 2-column Export Studio pairing a live miniature blueprint card preview with the three offline export triggers and summary calibration chips.)
- Horology Workshop Footer (Clean 3-column grid inside max-w-[1360px] with 44px vertical padding; stacks gracefully on mobile.)

## Do's and Don'ts
- Don't: No real watchmakers, luxury horology houses, Swiss clock brands, or trademarked caliber numbers anywhere in UI copy, code identifiers, or sample data.
- Don't: No hardcoded calendar years or dates (never display calendar years, founding years, or copyright years anywhere in the UI, clock dials, footer, or exported blueprint cards).
- Don't: No external CDN scripts, stylesheets, Google Fonts links, HDRI/EXR downloads, glTF/GLB model URLs, audio files, or stock photography—everything must bundle locally into dist/.
- Don't: No PMREMGenerator with HalfFloatType targets, no EffectComposer bloom passes, and no MeshPhysicalMaterial transmission shaders that crash or render black under headless/software Chromium; use MeshStandardMaterial, procedural CanvasTexture maps, and calibrated Three.js lights with preserveDrawingBuffer: true.
- Don't: No fake non-meshing gears spinning at random speeds: adjacent involute gears must obey exact center distance C = m * (Z1 + Z2) / 2, opposite rotation directions, and phase-locked angular velocity ratios driven by the pendulum escapement.
- Don't: No empty or zeroed rows in the Gear-Ratio Engineering Sheet: every gear stage row must display real computed tooth counts, module, pitch diameter, center distance, ratio, and angular velocity on initial load.
- Don't: No clipping mobile camera buttons or tiny unreadable (< 11px) SVG blueprint labels at 390px viewport width.
- Don't: No backend, API endpoints, or external form submissions; all exports and certificate previews run 100% offline in the browser.
- Don't: No source maps in production builds (vite build.sourcemap: false) and no bare-directory internal links.
- Don't: No unmuted autoplay audio: Web Audio API wooden escapement ticks remain strictly muted until the visitor clicks the Escapement Tick toggle.
- Don't: No hiding sections at opacity 0 or clip-path inset waiting for IntersectionObserver; all content is visible by default and respects prefers-reduced-motion.
- Don't: No mention of VibeFather or any competing platforms anywhere inside the built site other than the optional [CREDIT] footer variable.

## Motion
- Every involute spur gear rotates with mathematically exact coupled angular velocities driven by discrete deadbeat escapement stepping impulses synced to the weighted brass pendulum's harmonic oscillation.
- Exploded Assembly smoothly interpolates individual plate, arbor, pinion, hand, and moonphase Z-offsets over 800ms cubic ease-in-out—and can also be scrubbed continuously with the Explode slider.
- X-Ray Gear Train smoothly cross-fades front and rear walnut skeleton bridge plate opacity from 1.0 solid hardwood to 0.22 translucent smoked amber while accenting meshing brass teeth.
- Adjusting Pendulum Length physically slides the turned brass pendulum bob up and down the walnut rod in 3D while recalculating period T = 2*pi*sqrt(L/g) and beat frequency in real time.
- Camera presets interpolate smoothly over 850ms cubic easing and immediately yield to manual OrbitControls on drag or wheel; under prefers-reduced-motion, camera jumps snap cleanly and decorative pulses pause.

## Imagery
100% procedural WebGL Three.js involute spur gears, deadbeat anchor escapement, weighted brass pendulum, coiled blued-steel mainspring barrel, planetary moonphase disc, and skeletonized walnut bridge plates with deterministic 512x512 CanvasTexture woodgrain and radial brushed-brass maps; paired with precision 2D SVG involute tooth-profile schematics and a HiDPI Canvas harmonic oscilloscope. Zero external images or HDRIs.

## Tone
Artisanal horological benchcraft paired with rigorous mechanical precision: warm drafting-vellum clarity, exact tooth counts, modules, pitch diameters, and acoustic subtlety free of gimmicks or hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-wooden-kinetic-automaton-clock-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
