---
name: "3D Electric Hydrofoil Surfboard Launch"
rounded: "full"
colors:
  frosted_daylight_alabaster: "#F2F4F7"
  pure_studio_glass: "#FFFFFF"
  anodized_silver_mist: "#E4E8EE"
  carbon_graphite_ink: "#111418"
  technical_titanium_slate: "#535C68"
  signal_aviation_orange: "#F04E23"
  pelagic_caustic_teal: "#0B7490"
  stark_grid_rule: "#CDD4DE"
typography:
  industrial_product_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_configurator_labels: { family: "Inter", weights: [400, 500, 600] }
  speed_range_wing_telemetry_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Max-width 1380px centered stark-grid product sheet with 20px mobile / 40px desktop gutters, razor 1px #CDD4DE architectural dividers between modules, and immediate above-the-fold 3D hydrofoil configurator framing at 1440x900."
radius: "Precision hardware geometry: 4px corner radius on configurator cards, telemetry gauges, and spec frames; 6px on frosted glass HUD badges and buttons; 9999px strictly for compact stage camera pills and live status indicators."
---

# 3D Electric Hydrofoil Surfboard Launch — Design System

## Overview
Build a flagship Three.js 3D interactive electric hydrofoil surfboard product launch and custom build configurator for [BRAND] featuring the [CRAFT_MODEL]. Perched over stylized animated caustic water waves, the interactive 3D carbon hydrofoil board lets buyers switch board volume (95L Explorer, 75L All-Water, 58L Pro Carve), carbon weave colorway (Raw 3K Carbon Twill, Salt Alabaster, Signal Oxide), hydrofoil wing span (Cruiser 1600, Carving 1200, Speed 880), battery pack range, and Static Float vs. Foil Flight height—driving live speed/range telemetry gauges, a synchronized hydrodynamic cutaway explorer, a playable wireless throttle controller simulator, and a custom build reservation checkout drawer.

- Audience: Performance watersports enthusiasts, coastal boat owners, yacht tender buyers, and composite hardware connoisseurs researching custom electric hydrofoil craft.
- Tone: Precision marine engineering, crisp daylight clarity, tactile industrial confidence, and concrete hydrodynamic numbers without hype.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Frosted Daylight Alabaster** `#F2F4F7` — Primary daylight canvas, product launch sheet, and crisp negative space
- **Pure Studio Glass** `#FFFFFF` — Translucent frosted HUD telemetry overlays (with backdrop blur) and specification cards
- **Anodized Silver Mist** `#E4E8EE` — Secondary engineering panels, segmented switch tracks, and blueprint frames
- **Carbon Graphite Ink** `#111418` — Primary typography, dark propulsion showcase band, and carbon weave contrast
- **Technical Titanium Slate** `#535C68` — Secondary body copy, hydrodynamic axis ticks, and unit descriptions
- **Signal Aviation Orange** `#F04E23` — Primary industrial CTA, active speed/wing telemetry highlight, and high-visibility trim accent
- **Pelagic Caustic Teal** `#0B7490` — Water caustic reflections, battery range telemetry gauge, and hydrodynamic lift curve accent
- **Stark Grid Rule** `#CDD4DE` — Crisp 1px structural borders framing grids, spec tables, and frosted HUD edges

## Typography
- **Industrial Product Display Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Body Copy & Configurator Labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Speed, Range, Wing Telemetry & Pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Max-width 1380px centered stark-grid product sheet with 20px mobile / 40px desktop gutters, razor 1px #CDD4DE architectural dividers between modules, and immediate above-the-fold 3D hydrofoil configurator framing at 1440x900.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% code-drawn industrial visuals: real-time Three.js 3D carbon electric hydrofoil craft over procedural caustic water waves with CanvasTexture 3K carbon-weave PBR maps, precision inline SVG hydrodynamic profile cutaway and lift-drag polar charts, code-drawn wireless OLED throttle controller simulator, and Lucide icons. Zero external bitmaps.

## Shapes
- Border radius: Precision hardware geometry: 4px corner radius on configurator cards, telemetry gauges, and spec frames; 6px on frosted glass HUD badges and buttons; 9999px strictly for compact stage camera pills and live status indicators. (token: `full`)

## Components
- Stark-Grid Industrial Navigation Bar (Sticky 66px top bar on #F2F4F7/90 with frosted backdrop blur and 1px bottom #CDD4DE border inside max-w-[1380px] container.)
- Hero Interactive 3D Hydrofoil Configurator & Live Telemetry HUD (12-column stark-grid framed studio split (7 cols 3D WebGL viewport + 5 cols configuration rail separated by 1px #CDD4DE hairline borders) directly below header; stacks cleanly on <1024px with zero horizontal overflow.)
- Interactive Hydrodynamic Cutaway & Wing Lift-Polar Explorer (7/5 stark-grid bordered split on #FFFFFF/#F2F4F7 cards collapsing cleanly to single column on 390px mobile.)
- Dark Carbon Propulsion Band & Interactive Hand-Throttle Simulator (Full-bleed #111418 contrast band with max-w-[1380px] inner 5/7 split; 2x2 engineering grid on desktop stacking to 1 column on mobile.)
- Board Volume Comparison Matrix & Sea-Trial Rider Reports (Scroll-safe responsive specification table (clean card layout or compact non-overflowing table on 390px mobile) above a 3-column hairline-framed rider report grid.)
- Technical FAQ Accordion, Reservation Checkout Drawer & Footer (5/7 FAQ split on #F2F4F7; 480px right-aligned slide-over checkout drawer (100% width on mobile) with Escape close; compact 3-column industrial footer.)

## Do's and Don'ts
- Don't: Do not include any real electric hydrofoil, surfboard, marine craft, or aerospace manufacturer names, logos, or trademarked model codes; use only fictional [BRAND] and [CRAFT_MODEL].
- Don't: Do not display any calendar years, release dates, copyright years, or dated sea-trial entries anywhere on the frontend UI.
- Don't: Do not load any external CDN fonts, scripts, HDRIs, water textures, stock photos, or external 3D models; everything must run 100% locally with zero outbound network requests.
- Don't: Do not leave any section hidden behind scroll-triggered opacity:0 or clip-path traps; all content must remain visible by default and respect prefers-reduced-motion.
- Don't: Do not ship source maps or include backend API requests; build static files to dist/ using Vite base: './' with zero console errors at 1440x900 desktop and 390x844 mobile.
- Don't: Do not allow horizontal overflow at 390px mobile or 1440px desktop; ensure every telemetry gauge strip, spec matrix, SVG diagram, and drawer adapts cleanly.
- Don't: Do not mention VibeFather in site copy except the optional [CREDIT] footer link, and never mention any competitor names.

## Motion
- Continuous animated Three.js caustic water wave deformation and realistic buoyant bobbing in Static Float mode, transitioning smoothly (650ms cubic ease-out) into elevated Foil Flight height with spinning ducted impeller.
- Smooth Three.js camera preset interpolation (600ms) including a dedicated Submerged Foil angle looking beneath the translucent water surface at the swept carbon wing.
- Live SVG telemetry gauge arc fills and tabular-nums counter transitions (240ms) whenever board volume, wing span, or battery capacity changes.
- Instant responsive state updates on the wireless throttle simulator OLED screen; graceful static water and instant transitions under prefers-reduced-motion.

## Imagery
100% code-drawn industrial visuals: real-time Three.js 3D carbon electric hydrofoil craft over procedural caustic water waves with CanvasTexture 3K carbon-weave PBR maps, precision inline SVG hydrodynamic profile cutaway and lift-drag polar charts, code-drawn wireless OLED throttle controller simulator, and Lucide icons. Zero external bitmaps.

## Tone
Precision marine engineering, crisp daylight clarity, tactile industrial confidence, and concrete hydrodynamic numbers without hype.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-electric-hydrofoil-surfboard-launch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
