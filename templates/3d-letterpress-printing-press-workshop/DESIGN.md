---
name: "3D Letterpress Printing Press Workshop"
rounded: "full"
colors:
  cotton_rag_linen: "#f3ece0"
  atelier_parchment: "#fbf7ef"
  engraved_rule: "#d8ccba"
  cast_iron_charcoal: "#1b1c1e"
  lead_type_slate: "#57534e"
  vermilion_press_ink: "#c93622"
  prussian_press_blue: "#1c446e"
  burnished_brass: "#b88835"
  aged_walnut: "#6e472b"
typography:
  poster_display_atelier_headings: { family: "Playfair Display", weights: [600, 700, 800, 900] }
  workbench_controls_editorial_labels: { family: "Inter", weights: [400, 500, 600] }
  press_telemetry_editions_colophons: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100dvh studio viewport with zero page scroll on desktop; 54px warm parchment top bar, spacious central-left 3D press studio stage (>= 68% viewport width) framed with generous sunlit studio breathing room, and a crisp 348px right-hand editorial typesetter workbench rail inset 14px from the right edge. Generous 14px-16px card padding and hairline 1px editorial rules."
radius: "Refined printshop geometry: 10px for floating workbench cards and 2D proof modal, 6px for ink/paper swatch tiles and camera pills, 4px for primary tactile buttons and input fields, and 9999px for edition status badges."
---

# 3D Letterpress Printing Press Workshop — Design System

## Overview
A tactile heritage Three.js 3D cast-iron platen letterpress printing press and custom poster embossing workshop for [BRAND] ([WORKSHOP_TAGLINE]). A procedurally modeled black cast-iron flywheel, rotating brass inking disk, sweeping ink rollers, raised type chase, hinged platen bed, walnut pull lever, and embossed cotton-rag paper sheet physically clamp and print the user's custom headline, subhead, wood-type ornament, and ink pigment (Vermilion, Prussian Blue, Carbon Black, or Gold Leaf) onto a high-resolution debossed CanvasTexture. Pulling the interactive lever runs the full choreographed mechanical cycle with procedural Web Audio cast-iron clanks and ink-roller hiss, and exports crisp 2x PNG letterpress poster prints completely offline.

- Audience: Typographers, editorial designers, creative directors, indie makers, and print enthusiasts looking for a tactile 3D poster generator and craft showcase.
- Tone: Heritage printshop craft: warm, tactile, authoritative, and meticulously typographic, balancing physical cast-iron industrial weight with refined warm-paper editorial restraint.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Cotton Rag Linen** `#f3ece0` — Warm sunlit studio seamless backdrop and paper canvas ground
- **Atelier Parchment** `#fbf7ef` — Typesetter workbench panels, header bar, and proof drawer surfaces
- **Engraved Rule** `#d8ccba` — Hairline 1px editorial borders, specimen dividers, and inactive control outlines
- **Cast-Iron Charcoal** `#1b1c1e` — Primary display typography, cast-iron chassis tones, and Carbon Black ink pigment
- **Lead Type Slate** `#57534e` — Secondary workbench labels, mechanical telemetry captions, and helper copy (WCAG AA compliant)
- **Vermilion Press Ink** `#c93622` — Signature vivid primary accent: Pull Impression CTA, default poster ink, active swatch rings, and stamp seals
- **Prussian Press Blue** `#1c446e` — Secondary strong pigment ink option, active camera preset badges, and proof-sheet editorial accents
- **Burnished Brass** `#b88835` — Machined brass ink rollers, rotating inking disk, Gold Leaf metallic ink option, and lever hardware
- **Aged Walnut** `#6e472b` — Turned hardwood lever grip, oak workbench slab, and vintage wood-type furniture accents

## Typography
- **Poster Display & Atelier Headings** — Playfair Display (OFL), weights 600/700/800/900. Self-host the font files.
- **Workbench Controls & Editorial Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Press Telemetry, Editions & Colophons** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100dvh studio viewport with zero page scroll on desktop; 54px warm parchment top bar, spacious central-left 3D press studio stage (>= 68% viewport width) framed with generous sunlit studio breathing room, and a crisp 348px right-hand editorial typesetter workbench rail inset 14px from the right edge. Generous 14px-16px card padding and hairline 1px editorial rules.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL geometry and procedural HTML5 CanvasTexture PBR materials (sand-cast iron pebble bump/roughness, brushed machined brass, grained oak workbench, fibrous deckle-edged cotton paper, raised relief wood-type chase texture, and real-time 1200x1600 debossed poster albedo + bump heightmap) plus crisp Lucide icons and vector canvas wood-type ornaments. Zero external image downloads, zero HDRIs, zero CDNs.

## Shapes
- Border radius: Refined printshop geometry: 10px for floating workbench cards and 2D proof modal, 6px for ink/paper swatch tiles and camera pills, 4px for primary tactile buttons and input fields, and 9999px for edition status badges. (token: `full`)

## Components
- Full-Viewport Three.js 3D Cast-Iron Letterpress Studio (Fixed full-bleed WebGL canvas (`inset-0 w-full h-full`), framed so the cast-iron press sits balanced in the open studio area to the left of the 348px right workbench on 1440x900 desktop, and centered cleanly in the upper 72% stage on 390x844 mobile.)
- Top Atelier Command Bar (Fixed top warm-parchment bar (`h-[54px] px-4 flex items-center justify-between bg-[#fbf7ef]/92 backdrop-blur-md border-b border-[#d8ccba]`). On mobile (< 768px), collapses cleanly to brand mark, impression badge, compact `Pull` CTA, and `PNG` export icon so there is zero wrapping or horizontal overflow.)
- Right Floating Editorial Typesetter Workbench (Desktop: floating right rail (`fixed right-3.5 top-[68px] bottom-[48px] w-[348px] flex flex-col gap-3 overflow-y-auto pointer-events-auto p-4 rounded-[10px]`) with crisp thin warm scrollbars. Mobile (< 768px): presented inside the slide-up `Typeset` drawer activated from the bottom dock, keeping the 3D press unobstructed on load.)
- Enlarged 2D Proof Inspection Sheet Modal (Centered editorial overlay modal (`max-w-[760px] w-[92vw] max-h-[86dvh] bg-[#fbf7ef] border border-[#d8ccba] rounded-[10px] p-5 shadow-2xl`) with soft backdrop dim (`bg-[#1b1c1e]/45 backdrop-blur-sm`) and Escape-key close.)
- Bottom Mechanical Telemetry Strip & Mobile Studio Dock (Fixed bottom bar (`h-[36px]` desktop strip with horizontal padding; `h-[56px]` mobile bottom dock with warm parchment surface and top `#d8ccba` rule).)

## Do's and Don'ts
- Don't: Never include any hardcoded calendar years (including historical years such as 1884, 1892, 1920 or modern years such as 2024, 2025, 2026, 2027) or calendar dates anywhere in the UI, specimen presets, colophons, proof metadata, or exported PNGs — always use edition numbers and folio plates (e.g. FOLIO IV, EDITION #001, PLATE IX).
- Don't: Never mention or depict any real printing press manufacturer, type foundry, ink maker, or paper mill brand names, trademarks, or embossed frame logos; keep all branding strictly tied to [BRAND].
- Don't: Never use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, external HDRI maps, or fragile EffectComposer post-processing pipelines that can fail or render black in headless Chromium; use standard WebGLRenderer, explicit studio lights, and procedural CanvasTexture PBR maps.
- Don't: Never load external CDN scripts, external Google Fonts, external textures, or external audio files (.mp3/.wav); all fonts must be self-hosted via Fontsource and all mechanical foley audio must be synthesized purely via Web Audio API.
- Don't: Never enable production source maps (build.sourcemap must be false) and never copy src/ into dist/.
- Don't: Never taint the export HTMLCanvasElement with cross-origin resources; Export 2x PNG must genuinely trigger a clean offline high-DPI PNG file download in the browser.
- Don't: Never hide the 3D cast-iron letterpress behind opaque welcome modals or marketing hero text on initial load; the sunlit 3D cast-iron press with flywheel, brass ink rollers, hinged platen, and embossed cotton sheet must command the screen immediately at both 1440x900 desktop and 390x844 mobile.
- Don't: Never use clip-path hiding with IntersectionObserver reveals; all studio controls and the WebGL press must render visibly on initial load with zero console errors.
- Don't: Never mention VibeFather anywhere in the app copy except the optional [CREDIT] footer link.

## Motion
- Choreographed 2.2-second mechanical letterpress cycle when pulling the 3D lever, clicking Pull Impression, or pressing Space: lever arc pull -> flywheel inertia spin-up -> twin brass ink rollers sweeping up over the ratcheting brass inking disk and down across the raised type chase -> hinged platen clamping shut against the chase with brief dwell compression -> platen opening smoothly to showcase the freshly debossed cotton sheet.
- Continuous subtle flywheel idle deceleration, brass ink-disk ratchet advance (+18 deg per pull), and damped OrbitControls camera fly-to presets (Atelier 3/4, Platen Close-Up, Flywheel & Rollers, Bench Overview).
- Interactive 3D Raycaster hover highlight on the walnut/brass pull lever and finished proof stack on the oak bench, plus physical press-detent CSS transitions (150ms) on buttons and swatch selectors; honors prefers-reduced-motion with instant cycle states and subtle non-jarring transitions.

## Imagery
100% procedural WebGL geometry and procedural HTML5 CanvasTexture PBR materials (sand-cast iron pebble bump/roughness, brushed machined brass, grained oak workbench, fibrous deckle-edged cotton paper, raised relief wood-type chase texture, and real-time 1200x1600 debossed poster albedo + bump heightmap) plus crisp Lucide icons and vector canvas wood-type ornaments. Zero external image downloads, zero HDRIs, zero CDNs.

## Tone
Heritage printshop craft: warm, tactile, authoritative, and meticulously typographic, balancing physical cast-iron industrial weight with refined warm-paper editorial restraint.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-letterpress-printing-press-workshop · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
