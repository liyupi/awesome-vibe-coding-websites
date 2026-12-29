---
name: "3D New Year Vision Board Atelier"
rounded: "full"
colors:
  sunlit_plaster: "#EFE7D8"
  woven_belgian_linen: "#E3D4BA"
  honeyed_white_oak: "#9E6E44"
  cotton_letterpress: "#FAF6EE"
  deep_espresso_ink: "#231B15"
  walnut_secondary: "#5E4F42"
  venetian_crimson: "#A83232"
  burnished_brass: "#C79A43"
  botanical_sage: "#4B755D"
  terracotta_clay: "#C86741"
  archival_indigo: "#3B536E"
typography:
  atelier_masthead_board_motto_strip_embossed_goal_titles_wallpaper_headlines: { family: "Fraunces", weights: [400, 500, 600, 700] }
  toolbar_controls_card_descriptions_inspector_inputs_modal_settings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  polaroid_captions_progress_ring_percentages_checklist_telemetry_export_dimensions: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 3D studio stage (`h-[100dvh] w-screen overflow-hidden`) where the sunlit 3D board fills ~78% of the canvas cleanly inside subtle outer breathing margins (16px desktop, 10px mobile) while floating frosted-cotton HUD bars stay slim at the top and bottom edges so the board remains unobstructed."
radius: "Tactile stationery geometry: crisp 2px–4px card stock edges on 3D goal cards and polaroids, 14px soft rounded floating glass HUD shells, 8px inspector form fields, and 9999px pill controls for camera views, pillars, and sound."
---

# 3D New Year Vision Board Atelier — Design System

## Overview
Build [BRAND], a warm sunlit Three.js 3D cork-and-linen desk New Year vision board & annual goal atelier where visitors orbit, zoom, pin, drag, tilt, and customize embossed goal cards, bespoke procedural polaroid aspiration prints, brass thumbtacks, crimson/gold wax-seal priority stickers, and live Career/Health/Finance/Craft progress rings, with full localStorage persistence, JSON backup, #wish= URL hash sharing, procedural Web Audio tactile foley, and one-click crisp 4K desktop (16:9) & mobile (9:19.5) PNG wallpaper export.

- Audience: Designers, makers, founders, students, and thoughtful planners who want an inspiring, tactile 3D space to arrange their New Year intentions, track annual pillar progress, share their board with friends, and export print-sharp desktop and phone wallpapers.
- Tone: Warm, sunlit, grounded, artisanal editorial — natural oak, textured linen, cotton letterpress cardstock, spun brass, and quiet craftsmanship without cluttered dashboard bloat or dark neon tropes.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Sunlit Plaster** `#EFE7D8` — Warm studio wall backdrop behind the 3D wooden vision board
- **Woven Belgian Linen** `#E3D4BA` — Primary procedural cork-and-linen pinning board surface
- **Honeyed White Oak** `#9E6E44` — Beveled 3D hardwood board frame, wooden ledge, and warm desk props
- **Cotton Letterpress** `#FAF6EE` — Embossed goal cards, polaroid borders, and floating studio HUD surfaces
- **Deep Espresso Ink** `#231B15` — Primary high-contrast serif headlines, body text, and archival markings
- **Walnut Secondary** `#5E4F42` — Captions, progress labels, metadata, and secondary UI copy (WCAG AA)
- **Venetian Crimson** `#A83232` — Dimensional wax-seal priority stickers, high-focus ribbons, and wax stamp prop
- **Burnished Brass** `#C79A43` — 3D spun-metal thumbtacks, corner brackets, engraved nameplate, and Finance pillar ring
- **Botanical Sage** `#4B755D` — Health pillar progress ring, sage note tint, and masking tape accent
- **Terracotta Clay** `#C86741` — Craft pillar progress ring, sunlit ceramic vessel, and polaroid horizon warmth
- **Archival Indigo** `#3B536E` — Career pillar progress ring, stamped serial badges, and crisp editorial contrast

## Typography
- **Atelier masthead, board motto strip, embossed goal titles, wallpaper headlines** — Fraunces (OFL), weights 400/500/600/700. Self-host the font files.
- **Toolbar controls, card descriptions, inspector inputs, modal settings** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Polaroid captions, progress ring percentages, checklist telemetry, export dimensions** — IBM Plex Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 3D studio stage (`h-[100dvh] w-screen overflow-hidden`) where the sunlit 3D board fills ~78% of the canvas cleanly inside subtle outer breathing margins (16px desktop, 10px mobile) while floating frosted-cotton HUD bars stay slim at the top and bottom edges so the board remains unobstructed.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% bespoke procedural Three.js 3D & HTML5 Canvas artwork: procedural woven Belgian linen & warm natural cork PBR diffuse/bump/roughness textures, honeyed oak grain wood frame, spun-brass thumbtacks & corner brackets, dimensional crimson/gold wax seals, high-DPI canvas-rendered embossed cotton goal cards, 6 original procedurally painted polaroid aspiration illustrations (Coastal Dawn Studio, Alpine Summit Trail, Sunlit Ceramics Shelf, Botanical Reading Nook, Architectural Courtyard, Starlight Campfire), and an offline 4K desktop & mobile wallpaper Canvas compositor. Zero external stock images, remote HDRIs, or third-party assets.

## Shapes
- Border radius: Tactile stationery geometry: crisp 2px–4px card stock edges on 3D goal cards and polaroids, 14px soft rounded floating glass HUD shells, 8px inspector form fields, and 9999px pill controls for camera views, pillars, and sound. (token: `full`)

## Components
- Interactive Three.js 3D Sunlit Oak, Cork & Linen Vision Board Stage (Full-bleed interactive `<canvas>` filling `100vw × 100dvh` with automatic DPR clamping (`Math.min(window.devicePixelRatio, 2)`), crisp resize observer, and smart camera framing at both 1440x900 desktop (entire framed board plus props comfortably visible on initial load) and 390x844 mobile (slightly closer balanced framing plus swipe-friendly orbit/drag mode toggle so touch dragging a card never fights camera orbiting).)
- Top Floating Atelier HUD & Live 4-Pillar Progress Rings (Floating top container (`max-w-[1380px] mx-auto px-3 sm:px-5 pt-3 pointer-events-none`) with `pointer-events-auto` glass pills so clicks between pills pass straight through to the 3D canvas.)
- Contextual Tactile Pin Inspector & Add-Pin Creator Drawer (Warm cotton-paper drawer (`#FAF6EE/96`, 1px `#D7C8B1` border, warm ambient shadow) with clear section dividers, crisp Fraunces headings, IBM Plex Mono numeric badges, and comfortable mobile scroll.)
- Bottom Camera Preset Dock, Board Utilities & Credit Bar (Floating bottom bar (`bottom-3 left-0 right-0 px-3 sm:px-5`) keeping vertical footprint <= 48px on desktop so the 3D wooden desk ledge remains completely visible.)
- Offline 4K Desktop & Mobile Wallpaper Export Studio Modal (Centered warm-paper studio modal (`max-w-4xl`, responsive scroll on mobile) pairing a 7-column live aspect-accurate wallpaper preview frame with a 5-column export controls & specs column.)

## Do's and Don'ts
- Don't: NEVER write hardcoded calendar years or fixed holiday dates (never include 2025, 2026, 2027, 2028, Jan 1, or Dec 31 anywhere in titles, motto banners, cards, polaroid captions, wallpapers, or UI copy); keep all phrasing evergreen ('New Year Vision', 'New Chapter', 'This Year', 'Seasonal Horizon').
- Don't: NEVER mention or imitate real note-taking platforms, pinboard brands, or recognizable commercial hardware silhouettes.
- Don't: NEVER load remote HDRIs, stock photography, Google Fonts CDN, external audio files, or backend APIs; synthesize every PBR texture, polaroid painting, wallpaper PNG, and Web Audio foley sound offline in code.
- Don't: NEVER leave the 3D scene dark, muddy, or clipped on initial load: frame the entire sunlit oak-and-linen vision board cleanly in camera view at both 1440x900 desktop and 390x844 mobile with balanced warm directional lighting and soft shadows.
- Don't: NEVER allow Three.js WebGL context failure or missing extensions to crash the app into a blank screen — include a clean automatic interactive 2D Canvas board fallback if WebGL is unavailable.
- Don't: NEVER ship source maps (`build.sourcemap: false`), broken asset paths (`base: './'`), or console errors.

## Motion
- Smooth damped Three.js camera orbiting, zooming, and 650ms cubic-out eased transitions between camera presets (Atelier Desk, Flat Front, Focus Selected Pin).
- Physical pin-drag feedback: picking up a 3D card smoothly elevates it +0.08 units off the board surface, tilts it slightly along velocity, lifts its brass thumbtack, and snaps cleanly back onto the linen with a damped bounce upon release.
- Subtle living sunlight ambiance: warm directional window-blinds light rays gently drift over the linen surface across a 14-second breathing cycle (respects prefers-reduced-motion).
- Animated SVG stroke-dashoffset circular progress rings in the Career/Health/Finance/Craft HUD whenever milestone checkboxes or sliders update.
- Complete prefers-reduced-motion compliance disabling sunlight sway and snapping camera/UI transitions cleanly.

## Imagery
100% bespoke procedural Three.js 3D & HTML5 Canvas artwork: procedural woven Belgian linen & warm natural cork PBR diffuse/bump/roughness textures, honeyed oak grain wood frame, spun-brass thumbtacks & corner brackets, dimensional crimson/gold wax seals, high-DPI canvas-rendered embossed cotton goal cards, 6 original procedurally painted polaroid aspiration illustrations (Coastal Dawn Studio, Alpine Summit Trail, Sunlit Ceramics Shelf, Botanical Reading Nook, Architectural Courtyard, Starlight Campfire), and an offline 4K desktop & mobile wallpaper Canvas compositor. Zero external stock images, remote HDRIs, or third-party assets.

## Tone
Warm, sunlit, grounded, artisanal editorial — natural oak, textured linen, cotton letterpress cardstock, spun brass, and quiet craftsmanship without cluttered dashboard bloat or dark neon tropes.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-new-year-vision-board-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
