---
name: "3D Alpine Model Railway Diorama"
rounded: "full"
colors:
  alabaster_map_paper: "#F4EDE1"
  drafting_linen: "#E7DDD0"
  ticket_cardstock: "#FCF9F2"
  cast_iron_ink: "#1E2421"
  granite_muted: "#565E58"
  alpine_express_crimson: "#A8242C"
  spruce_pine_green: "#1F5441"
  throttle_brass: "#C6933A"
  lantern_amber: "#D9822B"
  glacier_slate: "#2C4969"
typography:
  display_headings_workshop_wordmark_station_signboard_and_keepsake_postcard_title: { family: "Fraunces", weights: [500, 600, 700] }
  dispatch_controls_camera_pills_atmosphere_cards_turnout_labels_and_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  live_scale_speed_km_h_boiler_pressure_bar_route_sector_telemetry_and_turnout_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport desktop split studio (100dvh, zero unintended body overflow) with a crisp single-row 56px top dispatch bar, a generous 66% unobstructed 3D diorama stage on the left, and a 34% (420–450px) warm Ticket Cardstock dispatch desk on the right divided by a 1px hairline (#D8CBB8). On viewports below 1024px (including 390x844 mobile), render a crisp single-row 56px top bar, a 350–390px unobstructed 3D diorama stage with generous camera margins, a 1-row camera preset strip directly beneath the canvas (never overlapping the plinth), and the vertical tactile dispatch desk below with 16px outer gutters."
radius: "Tactile vintage railway instrumentation: 12px for dispatch cards and modals, 999px pills for camera and route selectors, 8px chamfered levers and signal indicator wells."
---

# 3D Alpine Model Railway Diorama — Design System

## Overview
Build an enchanting, museum-grade interactive Three.js 3D tabletop Swiss-Alpine model railway diorama and live brass dispatch throttle desk for [BRAND], showcasing the fictional [LINE_NAME] railway. Visitors explore a walnut-plinth miniature mountainside featuring snow-dusted terraced crags, tiered spruce groves, a glacial stream gorge spanned by a multi-arch masonry stone viaduct, a granite tunnel portal, and the illuminated timber village station of [STATION_NAME]. An articulated vintage steam locomotive ([LOCOMOTIVE_NAME]) pulling three coupled passenger coaches glides smoothly along a curved track loop with a switchable passing siding and rising procedural steam puffs. From the warm-paper tactile dispatch desk, visitors command a live brass throttle lever (Forward / Neutral / Reverse and Speed), throw the track turnout and semaphore signal, pull a brass steam whistle, toggle Alpine Dawn / Golden Sun / Starry Lantern Night lighting (complete with glowing train headlamp and warm chalet windows), jump between Viaduct Hero, Conductor Cab POV, Village Station, and Free Orbit cameras, listen to pure Web Audio steam chug and whistle foley, customize the station signboard, and export a high-DPI offline diorama postcard PNG.

- Audience: Designers, creative developers, miniature railway enthusiasts, and curious visitors seeking tactile 3D storytelling and kinetic Web Audio craft.
- Tone: Warm heirloom craftsmanship, nostalgic Swiss alpine travel-poster charm, crisp dispatch-desk precision — playful yet refined.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Alabaster Map Paper** `#F4EDE1` — Warm-paper page background and sunlit miniature railway studio surface
- **Drafting Linen** `#E7DDD0` — Recessed dispatch console wells, schematic track backdrop, and hairline dividers
- **Ticket Cardstock** `#FCF9F2` — Elevated dispatch desk panel, postcard export modal, and high-contrast footer credit strip
- **Cast Iron Ink** `#1E2421` — Primary high-contrast headings, gauge numerals, and locomotive boiler chassis
- **Granite Muted** `#565E58` — Secondary telemetry captions, track legends, and scale indicators (WCAG AA contrast)
- **Alpine Express Crimson** `#A8242C` — Vintage locomotive & coach livery, semaphore signal arm, Whistle CTA, and active hero accent
- **Spruce Pine Green** `#1F5441` — Tiered alpine conifer forest, Clear signal aspect, active route indicator, and secondary hero anchor
- **Throttle Brass** `#C6933A` — Brushed-brass throttle lever, boiler bands, turnout switches, and beveled walnut plinth nameplate
- **Lantern Amber** `#D9822B` — Glowing chalet windows, station platform lanterns, and locomotive headlamp cone in Dawn and Night modes
- **Glacier Slate** `#2C4969` — Shimmering alpine meltwater gorge stream, slate roof accents, and Starry Lantern Night atmosphere

## Typography
- **Display headings, workshop wordmark, station signboard, and keepsake postcard title** — Fraunces (OFL), weights 500/600/700. Self-host the font files.
- **Dispatch controls, camera pills, atmosphere cards, turnout labels, and body copy** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Live scale speed (km/h), boiler pressure (bar), route sector telemetry, and turnout codes** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport desktop split studio (100dvh, zero unintended body overflow) with a crisp single-row 56px top dispatch bar, a generous 66% unobstructed 3D diorama stage on the left, and a 34% (420–450px) warm Ticket Cardstock dispatch desk on the right divided by a 1px hairline (#D8CBB8). On viewports below 1024px (including 390x844 mobile), render a crisp single-row 56px top bar, a 350–390px unobstructed 3D diorama stage with generous camera margins, a 1-row camera preset strip directly beneath the canvas (never overlapping the plinth), and the vertical tactile dispatch desk below with 16px outer gutters.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D tabletop diorama sculpture and CanvasTexture material craft with zero external bitmaps, HDRIs, or 3D file downloads. Generate procedural CanvasTextures in code for beveled walnut plinth wood grain, engraved brass plinth plaque, ashlar granite viaduct masonry and bump, alpine grass/rock/snow terrain transitions, animated glacial meltwater ripples, painted timber chalet walls with warm glowing window grids, enamel station signboard reading [STATION_NAME], and brushed brass dispatch dials.

## Shapes
- Border radius: Tactile vintage railway instrumentation: 12px for dispatch cards and modals, 999px pills for camera and route selectors, 8px chamfered levers and signal indicator wells. (token: `full`)

## Components
- Top Railway Dispatch Header (Fixed 56px bar (#FCF9F2 at 94% opacity with subtle backdrop blur and 1px #D8CBB8 bottom rule), clean flex space-between alignment.)
- Interactive 3D Tabletop Alpine Diorama Stage (Full-bleed responsive WebGL canvas sized via ResizeObserver. Default Viaduct Hero camera is framed with generous ~12% studio breathing room around the entire walnut plinth and mountain silhouette on both 1440x900 desktop and 390x844 portrait mobile, with full smooth OrbitControls (zoom/pan/rotate clamped above tabletop plane) plus real-time Conductor Cab POV riding right behind the locomotive headlamp.)
- Tactile Brass Dispatch Throttle & Turnout Desk (Elevated Ticket Cardstock panel (#FCF9F2) with Drafting Linen sub-modules (#E7DDD0/60), 1px #D8CBB8 rules, generous 16px padding, comfortable >=40px tactile targets, and clean scrollable flow on desktop/mobile without hidden controls.)
- Offline Diorama Postcard Exporter & Footer Credit (Centered ivory modal sheet with subtle dark backdrop dim, live canvas preview, 'Download PNG (1600×1000)' primary spruce-green CTA, and Close button. Footer credit sits in a dedicated padded footer strip at the bottom of the dispatch panel.)

## Do's and Don'ts
- Don't: Do NOT use real railway operator names, locomotive brand trademarks, model-train hobby brand names, or real-world copyrighted train liveries.
- Don't: Do NOT hardcode any calendar years, timetable dates, postmark dates, or copyright years (such as 1924, 2025, 2026, or 2027) anywhere in the UI, plaques, station clock, postcard export, or footer.
- Don't: Do NOT use PMREMGenerator, HalfFloatType/FloatType WebGL render targets, EffectComposer, or MeshPhysicalMaterial.transmission passes that risk black-screen WebGL crashes under software/headless Chromium.
- Don't: Do NOT load external CDNs, Google Fonts links, external HDRIs/EXRs, external 3D GLB/GLTF models, external MP3/WAV audio files, or third-party scripts/images — keep 100% of assets procedural or bundled locally.
- Don't: Do NOT create or resume Web Audio AudioContext before a user gesture; ensure zero browser console errors or autoplay warnings on load.
- Don't: Do NOT duplicate throttle/whistle buttons across two panels, do NOT let any floating chrome overlap the front edge of the 3D walnut plinth, and do NOT wrap the mobile top header into a cluttered multi-row bar.
- Don't: Do NOT include backend APIs, forms that submit externally, analytics, or source maps in the production dist/ build.
- Don't: Do NOT mention VibeFather anywhere in the UI or copy except the optional [CREDIT] slot in the subtle footer credit.

## Motion
- Smooth arc-length spline locomotion of the articulated steam engine and 3 coupled coaches with realistic inertial acceleration and braking driven directly by the brass throttle and reverser lever.
- Speed-coupled rotation of spoked crimson locomotive drive wheels and reciprocating brass connecting rods.
- Continuous pooled procedural steam puffs rising, expanding, drifting gently in alpine breeze, and dissipating from the smokestack — surging dramatically whenever the Brass Whistle is pulled.
- Physical turnout blade pivot and animated semaphore signal arm swing (horizontal Stop to angled Clear) when switching between Main Express Loop and Village Siding.
- Smooth 900ms lighting, fog, sky-dome, starfield, headlamp beam, and chalet-window glow transitions across Golden Sun, Alpine Dawn, and Starry Lantern Night.
- Dynamic Conductor Cab POV camera smoothly tracking forward along the locomotive's spline tangent (looking over the boiler, across the viaduct, and into the mountain tunnel), plus 700ms cubic-eased transitions for Viaduct Hero, Village Station, and Free Orbit presets.
- Subtle procedural UV flow animation on the glacial stream winding under the viaduct arches.
- Respect prefers-reduced-motion by reducing steam particle turnover, disabling camera sway, and snapping atmosphere/camera changes cleanly.

## Imagery
100% procedural Three.js 3D tabletop diorama sculpture and CanvasTexture material craft with zero external bitmaps, HDRIs, or 3D file downloads. Generate procedural CanvasTextures in code for beveled walnut plinth wood grain, engraved brass plinth plaque, ashlar granite viaduct masonry and bump, alpine grass/rock/snow terrain transitions, animated glacial meltwater ripples, painted timber chalet walls with warm glowing window grids, enamel station signboard reading [STATION_NAME], and brushed brass dispatch dials.

## Tone
Warm heirloom craftsmanship, nostalgic Swiss alpine travel-poster charm, crisp dispatch-desk precision — playful yet refined.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-alpine-model-railway-diorama · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
