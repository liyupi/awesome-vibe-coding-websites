---
name: "Interactive Color Mesh Shader Card"
rounded: "full"
colors:
  pitch_obsidian: "#040507"
  electric_sapphire: "#3B82F6"
  ultraviolet_orchid: "#A855F7"
  molten_coral: "#F97316"
  luminous_cyan: "#22D3EE"
  glass_surface_slate: "#0D1017"
  specular_rim_white: "#F8FAFC"
  muted_telemetry_mist: "#94A3B8"
  emerald_confirm: "#10B981"
  solar_amber_glow: "#F59E0B"
typography:
  card_surface_title_card_label_popover_headings_code_drawer_title: { family: "Space Grotesk", weights: [500, 600, 700] }
  floating_pill_buttons_palette_preset_labels_slider_titles: { family: "Inter", weights: [400, 500, 600] }
  surface_framerate_readout_shader_tag_seed_counter_01_live_numeric_slider_readouts_tsx_glsl_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh pure deep pitch obsidian studio stage (#040507): zero top navbar, zero permanent side/bottom preset bars, and zero footer. The single sculptural shader card sits dead-center commanding ~58% focal dominance (w-[min(780px,calc(100vw-40px))] aspect-[16/10] max-h-[64dvh] on 1440x900 desktop; w-[calc(100vw-32px)] max-w-[358px] aspect-[4/5] max-h-[62dvh] on 390x844 mobile) with abundant pitch obsidian breathing room around all four edges, while one compact <= 40px floating translucent Controls + Code pill sits quietly at bottom-4 right-4 sm:bottom-5 sm:right-5."
radius: "Sculptural shader card 28px (rounded-[28px]) with precision 1px optical specular bevel border, corner seed-cycle micro-trigger 9999px capsule, bottom-right floating Controls + Code pill 9999px full capsule, floating glass Controls popover 20px, slide-over Code drawer 24px."
---

# Interactive Color Mesh Shader Card — Design System

## Overview
A pure minimalist dark studio stage for [BRAND] rendered on a full-bleed 100dvh pitch obsidian (#040507) canvas centering a single sculptural 60fps interactive Canvas/WebGL iridescent liquid-silk mesh gradient card at heroic scale (~58% focal dominance). The card reacts fluidly to pointer velocity advection, expanding click/tap chromatic ripples, and spring-damped 3D specular rim tilt, showcasing an ultra-clean surface typographic readout ([CARD_LABEL] · [SHADER_TAG]) and an unobtrusive clickable corner seed-cycle micro-trigger right on the card. Zero top navbar, zero permanent open control/preset panels, zero open code bar, and zero footer—only one compact floating translucent pill in the bottom-right corner (Controls + Code, <= 40px tall, collapsed by default) opening a glass Controls popover (one unified 4-palette switcher, shader/tilt sliders, gesture-gated Web Audio SFX toggle) and a slide-over 1-click Copy TSX drawer backed by a cleanly isolated standalone React 19 + Tailwind CSS 4 component.

- Audience: Creative developers, design engineers, and product teams crafting interactive WebGL/Canvas shader cards, optical hero surfaces, and tactile generative UI elements in React.
- Tone: Gallery-grade optical minimalism: pitch obsidian void, lustrous liquid-silk chromatics, razor-sharp hairline specular lighting, and zero interface noise.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Pitch Obsidian** `#040507` — Full-bleed 100dvh minimalist dark studio canvas surrounding the sculptural shader card with deep infinite contrast
- **Electric Sapphire** `#3B82F6` — Primary iridescent silk lobe and default [ACCENT_HEX] accent for active popover presets, slider fills, and Copy TSX CTA
- **Ultraviolet Orchid** `#A855F7` — Secondary iridescent silk refraction lobe producing deep chromatic folds across the liquid mesh
- **Molten Coral** `#F97316` — Warm complementary silk highlight lobe creating luminous prismatic tension during pointer swirl
- **Luminous Cyan** `#22D3EE` — High-energy caustic click-ripple dispersion crest and subtle corner sheen highlight
- **Glass Surface Slate** `#0D1017` — Translucent dark glass fill for the collapsed bottom-right pill, floating Controls popover, and slide-over Code drawer
- **Specular Rim White** `#F8FAFC` — High-contrast primary surface readout ([CARD_LABEL] · [SHADER_TAG]) and dynamic pointer-tracked optical card rim highlight
- **Muted Telemetry Mist** `#94A3B8` — Quiet seed index readout, slider captions, and monospace code drawer metadata
- **Emerald Confirm** `#10B981` — Active Harmonic SFX status LED and 1-click Copied TSX confirmation badge
- **Solar Amber Glow** `#F59E0B` — Solar Obsidian preset anchor color and subtle seed-cycle burst shimmer

## Typography
- **Card surface title ([CARD_LABEL]), popover headings & code drawer title** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Floating pill buttons, palette preset labels & slider titles** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Surface framerate readout ([SHADER_TAG]), seed counter (#01), live numeric slider readouts & TSX/GLSL code viewer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh pure deep pitch obsidian studio stage (#040507): zero top navbar, zero permanent side/bottom preset bars, and zero footer. The single sculptural shader card sits dead-center commanding ~58% focal dominance (w-[min(780px,calc(100vw-40px))] aspect-[16/10] max-h-[64dvh] on 1440x900 desktop; w-[calc(100vw-32px)] max-w-[358px] aspect-[4/5] max-h-[62dvh] on 390x844 mobile) with abundant pitch obsidian breathing room around all four edges, while one compact <= 40px floating translucent Controls + Code pill sits quietly at bottom-4 right-4 sm:bottom-5 sm:right-5.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% real-time procedural WebGL GLSL fragment shader and high-DPI 2D Canvas fluid mesh rendering paired with dynamic CSS 3D specular rim lighting and Lucide vector icons. Zero raster photographs, stock textures, or external media downloads.

## Shapes
- Border radius: Sculptural shader card 28px (rounded-[28px]) with precision 1px optical specular bevel border, corner seed-cycle micro-trigger 9999px capsule, bottom-right floating Controls + Code pill 9999px full capsule, floating glass Controls popover 20px, slide-over Code drawer 24px. (token: `full`)

## Components
- Pitch Obsidian Stage & Heroic 60fps Liquid-Silk Shader Card (Full-bleed h-dvh w-full bg-[#040507] flex items-center justify-center p-4 sm:p-8 overflow-hidden relative. Card scales cleanly to w-[min(780px,calc(100vw-40px))] aspect-[16/10] max-h-[64dvh] on 1440x900 desktop and w-full max-w-[358px] aspect-[4/5] max-h-[62dvh] on 390x844 mobile with zero overflow or clipping.)
- Collapsed Bottom-Right Floating Pill (Controls + Code) (Fixed bottom-right z-40 inline-flex items-center h-[38px] px-1.5 rounded-full bg-[#0D1017]/80 backdrop-blur-xl border border-white/12 shadow-2xl; clears the centered shader card cleanly on both 1440x900 desktop and 390x844 mobile.)
- Floating Glass Controls Popover (Fixed bottom-16 right-4 sm:right-5 z-50 w-[min(316px,calc(100vw-32px))] rounded-[20px] p-4 bg-[#0D1017]/90 backdrop-blur-2xl border border-white/12 shadow-2xl; clean compact vertical spacing fitting effortlessly on 390x844 mobile without clipping.)
- Slide-Over Copyable React TSX & GLSL Code Drawer (Fixed overlay slide-over drawer with soft obsidian scrim, sticky tab header + Copy TSX button, and independently horizontally scrollable JetBrains Mono `<pre>` code block; dismisses via Escape, scrim click, or close button.)

## Do's and Don'ts
- Don't: NEVER render a full-width top navigation bar, permanent open preset/control panel, open code bar, or page footer on the pitch obsidian stage; initial load MUST show ONLY the pure #040507 canvas, the dead-center sculptural ~58% focal-scale shader card, and the single collapsed bottom-right Controls + Code pill (<= 40px tall).
- Don't: NEVER allow the shader card to render blank or flat black if WebGL is unavailable; ALWAYS pair the 60fps WebGL GLSL fragment shader with an automatic, visually faithful high-DPI 2D Canvas fluid mesh fallback.
- Don't: NEVER duplicate palette or theme switchers across the card and popover; keep ONE unified 4-preset palette switcher strictly inside the collapsed floating Controls popover, while the card corner holds only the subtle Seed-Cycle micro-trigger.
- Don't: NEVER display 'VibeFather' or 'Template by VibeFather' anywhere in the live demo UI, card surface label, floating pill, Controls popover, or generated Copy TSX snippets.
- Don't: NEVER include external CDN URLs (cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, esm.sh, fonts.googleapis.com, fonts.gstatic.com) anywhere in index.html, TypeScript, CSS, comments, or copyable TSX/GLSL code strings.
- Don't: NEVER show desktop keyboard shortcut chips or hints on touch/coarse-pointer devices; hide all .kbd-chip elements cleanly using both hidden sm:inline-flex and @media (hover: none), (pointer: coarse).
- Don't: NEVER use href='./' or bare directory links; use semantic <button type='button'> elements or href='#' with event.preventDefault().
- Don't: NEVER autoplay Web Audio on page load or fetch external audio files; synthesize optional harmonic click chimes purely via the Web Audio API strictly after an explicit user click on the SFX toggle.
- Don't: NEVER use real company names, SaaS shader brand names, or calendar dates/years, never emit production source maps (build.sourcemap: false), never hide content behind clip-path + IntersectionObserver, and ensure zero console errors and 0px horizontal overflow at both 1440x900 desktop and 390x844 mobile.

## Motion
- Real-time 60fps WebGL GLSL fragment shader (with automatic high-DPI 2D Canvas fluid fallback) continuously advects five iridescent liquid-silk chromatic lobes with organic sine-domain warping and subtle 2.5% optical grain to eliminate gradient banding.
- Pointer motion over the card injects smoothed directional velocity into the shader field, physically swirling and elongating the liquid-silk folds along the cursor trajectory before relaxing fluidly when the pointer pauses.
- Clicking or tapping anywhere on the card launches an expanding concentric chromatic caustic ripple from the exact normalized pointer coordinate (supporting up to 4 overlapping live ripples simultaneously).
- Smooth spring-damped 3D perspective tilt (up to +/-10deg configurable via the Tilt Depth slider) rotates the card subtly toward the pointer while sweeping a sharp radial specular glint along its 1px optical bevel border.
- Clicking the corner Seed-Cycle micro-trigger smoothly cross-fades the shader's harmonic phase seed (01 through 08) over 420ms while triggering an origin ripple from the corner and incrementing the crisp mono seed badge.
- Gesture-gated Web Audio API harmonic synthesizer (muted by default; toggled inside the Controls popover) plays whisper-soft glassy pentatonic chimes pitched gently to pointer click X/Y coordinates and a soft crystalline shimmer on seed cycle, using zero external audio files.
- Full prefers-reduced-motion compliance reduces autonomous shader flow to a calm slow-breathing glow, disables 3D perspective tilt, and keeps ripples crisp and gentle.

## Imagery
100% real-time procedural WebGL GLSL fragment shader and high-DPI 2D Canvas fluid mesh rendering paired with dynamic CSS 3D specular rim lighting and Lucide vector icons. Zero raster photographs, stock textures, or external media downloads.

## Tone
Gallery-grade optical minimalism: pitch obsidian void, lustrous liquid-silk chromatics, razor-sharp hairline specular lighting, and zero interface noise.

---
— Prompt by VibeFather · https://vibefather.ai/t/interactive-color-mesh-shader-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
