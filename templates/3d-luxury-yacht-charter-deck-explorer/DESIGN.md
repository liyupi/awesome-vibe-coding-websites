---
name: "3D Luxury Yacht Charter Deck Explorer"
rounded: "full"
colors:
  riviera_porcelain_mist: "#F6F7F9"
  aegean_cerulean_sea: "#0B6E99"
  shallow_turquoise_reef: "#22B8CF"
  sunlit_teak_gold: "#C4924A"
  golden_hour_apricot: "#F08A4B"
  abyssal_navy_ink: "#0F1E2E"
  frosted_glass_veil: "#FFFFFF"
  limestone_slate: "#55677B"
typography:
  runway_editorial_display_serif: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  navigation_cards_charter_configurator_sans: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  naval_dimensions_coordinates_rates_mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed edge-to-edge 3D catamaran explorer hero (92vh desktop, min-height 680px; 78vh min-height 560px mobile) transitioning seamlessly into spacious 1280px max-width editorial sections with generous 96px–128px desktop vertical cadence, 48px–64px mobile vertical rhythm, and 24px–32px frosted card padding."
radius: "9999px frosted floating control pills, hotspot pins, and primary CTA buttons; 20px–24px translucent frosted-daylight glass dossier cards and booking ledger; 12px blueprint room tags and configurator selector tiles."
---

# 3D Luxury Yacht Charter Deck Explorer — Design System

## Overview
A sunlit frosted-daylight, runway-lookbook luxury yacht charter flagship website anchored by an interactive procedural Three.js 3D sailing catamaran floating on an animated GLSL Mediterranean ocean with Noon/Sunset lighting modes, 4 clickable 3D deck hotspots with smooth camera fly-tos (Flybridge, Master Suite, Aft Lounge, Tender Garage), interactive SVG multi-level architectural deck-plan blueprints, a 7-night Mediterranean route chart, an onboard atelier showcase, and an interactive weekly charter configurator.

- Audience: Luxury yacht charter houses, private marine concierges, bespoke travel ateliers, and naval design studios presenting a flagship multi-hull vessel online.
- Tone: Sunlit Riviera editorial restraint: crisp porcelain airiness, luminous Aegean cerulean water, warm honey-teak and champagne brass accents, refined serif typography, and calm, confident hospitality.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Riviera Porcelain Mist** `#F6F7F9` — Primary frosted-daylight editorial page ground keeping airy gallery breathing room
- **Aegean Cerulean Sea** `#0B6E99` — Deep sunlit Mediterranean ocean shader troughs, nautical route trajectories, and signature brand anchor color
- **Shallow Turquoise Reef** `#22B8CF` — Sunlit ocean scatter glow, active 3D hotspot halo rings, and interactive SVG deck-plan room highlights
- **Sunlit Teak Gold** `#C4924A` — Warm nautical teak deck planking, champagne brass fittings, and editorial accent hairline rules
- **Golden Hour Apricot** `#F08A4B` — Sunset sky dome horizon glow, warm directional sunset light, and lighting mode toggle accent
- **Abyssal Navy Ink** `#0F1E2E` — Sculpted editorial Cormorant Garamond headings, dark hull boot-stripe, blueprint linework, and primary CTA buttons
- **Frosted Glass Veil** `#FFFFFF` — Translucent frosted glass HUD panels (78%–86% opacity with backdrop blur), crisp yacht fiberglass hulls, and billowing sails
- **Limestone Slate** `#55677B` — Refined editorial prose, naval architecture metadata captions, and secondary coordinate labels

## Typography
- **Runway Editorial Display Serif** — Cormorant Garamond (OFL), weights 400/500/600/700. Self-host the font files.
- **Navigation, Cards & Charter Configurator Sans** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Naval Dimensions, Coordinates & Rates Mono** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed edge-to-edge 3D catamaran explorer hero (92vh desktop, min-height 680px; 78vh min-height 560px mobile) transitioning seamlessly into spacious 1280px max-width editorial sections with generous 96px–128px desktop vertical cadence, 48px–64px mobile vertical rhythm, and 24px–32px frosted card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% original browser-local graphics: sculpted procedural Three.js multi-hull sailing catamaran with custom CanvasTexture teak deck planking and woven foredeck trampoline netting, procedural PMREM sky-sea reflections, custom GLSL cerulean ocean and sky-dome shaders, crisp architectural inline SVG side-elevation and three-level deck blueprints, and an animated SVG Mediterranean coastal route atlas. Zero external images, HDRIs, or 3D file downloads.

## Shapes
- Border radius: 9999px frosted floating control pills, hotspot pins, and primary CTA buttons; 20px–24px translucent frosted-daylight glass dossier cards and booking ledger; 12px blueprint room tags and configurator selector tiles. (token: `full`)

## Components
- Floating Frosted Editorial Navigation Bar (Fixed full-width top bar (`h-16 px-4 sm:px-8 flex items-center justify-between z-40`), keeping generous clarity over the sunlit 3D ocean hero.)
- Full-Bleed 3D Catamaran Explorer Hero (Full-width hero stage (`relative w-full h-[92vh] min-h-[680px] pt-16 overflow-hidden` desktop; `h-[78vh] min-h-[580px]` mobile) with floating frosted overlays positioned strictly at perimeter corners so the centered 3D catamaran remains unobstructed at 1440x900 and 390x844.)
- Naval Architecture Lookbook & Profile Elevation (Centered 1280px container (`py-20 sm:py-28 px-5 sm:px-8`), 12-column asymmetric top header over full-width architectural elevation frame and responsive `grid-cols-2 lg:grid-cols-3` metric cards.)
- Interactive Architectural Deck-Plan Blueprint Studio (Centered 1280px split studio (`grid-cols-1 lg:grid-cols-12 gap-8 items-start`), 7 columns for the interactive SVG deck blueprint on a crisp architectural drafting card and 5 columns for the frosted room dossier and quick zone selector list.)
- Curated Mediterranean 7-Night Voyages & Coastal Atlas (Centered 1280px section (`py-20 sm:py-28 px-5 sm:px-8`) with route selector pill bar above an asymmetric `grid-cols-1 lg:grid-cols-12 gap-8` chart-and-journal layout.)
- Onboard Atelier — Culinary, Crew & Watersports Vault (Centered 1280px section with editorial section heading above a spacious `grid-cols-1 md:grid-cols-3 gap-6` frosted card trio with teak-gold top accent hairlines.)

## Do's and Don'ts
- Don't: Do not include any backend, external API requests, CDN fonts, CDN scripts, or external image, HDRI, GLTF, or audio file downloads.
- Don't: Do not mention, imitate, or display any real catamaran shipyard, yacht manufacturer, marine broker, or hospitality brand names.
- Don't: Do not display any calendar dates, copyright years, or dated sailing calendars anywhere on the site; use seasonal tiers ('Peak Summer', 'Golden Shoulder', 'Quiet Spring') and day indices ('Day 01'–'Day 07') exclusively.
- Don't: Do not leave the 3D hero viewport empty, pitch-black, or visually flat; render a richly detailed sculpted twin-hull catamaran over bright sunlit cerulean GLSL waves immediately on load with proper lighting and clean WebGL fallback.
- Don't: Do not hijack vertical page scrolling with OrbitControls wheel zoom; keep wheel zoom disabled by default and provide clean '+' / '-' / 'Reset' camera controls alongside drag-to-orbit.
- Don't: Do not hide entire sections with clip-path or zero opacity waiting for IntersectionObserver so every editorial band below the hero is guaranteed crisp and visible.
- Don't: Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Don't: Do not allow horizontal overflow, overlapping 3D hotspot pills, or unreadable tiny overlays on 390x844 mobile or 1440x900 desktop.
- Don't: Do not auto-play Web Audio before an explicit user click gesture; keep ocean ambient audio muted by default.

## Motion
- Continuous 60fps Three.js GLSL Mediterranean ocean wave simulation with coupled gentle buoyant pitch, heave, and roll on the sculpted catamaran hull group and soft cloth-wave undulation along the carbon-battened mainsail and foresail jib (pauses wave oscillation gracefully under prefers-reduced-motion).
- Smooth 850ms cubic-out damped camera fly-to transitions whenever a guest clicks any of the 4 3D deck hotspots (Flybridge, Master Suite, Aft Lounge, Tender Garage) or selects 'View in 3D' from the 2D deck-plan blueprint; clicking Tender Garage also animates the stern hydraulic beach-club platform smoothly down toward the water.
- 900ms continuous environmental crossfade between Mediterranean Noon (bright zenith skylight, turquoise reefs, crisp white reflections) and Golden Hour Sunset (low amber solar disc, apricot-to-indigo sky dome, warm sunlit wave specular path, and illuminated amber saloon/flybridge architectural strip lights).
- Subtle 260ms frosted-glass transitions on deck-plan layer switching, animated SVG stroke-dashoffset route path drawing when switching Mediterranean 7-night voyages, and tactile micro-press feedback across configurator toggles.

## Imagery
100% original browser-local graphics: sculpted procedural Three.js multi-hull sailing catamaran with custom CanvasTexture teak deck planking and woven foredeck trampoline netting, procedural PMREM sky-sea reflections, custom GLSL cerulean ocean and sky-dome shaders, crisp architectural inline SVG side-elevation and three-level deck blueprints, and an animated SVG Mediterranean coastal route atlas. Zero external images, HDRIs, or 3D file downloads.

## Tone
Sunlit Riviera editorial restraint: crisp porcelain airiness, luminous Aegean cerulean water, warm honey-teak and champagne brass accents, refined serif typography, and calm, confident hospitality.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-luxury-yacht-charter-deck-explorer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
