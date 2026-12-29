---
name: "3D Modular Vinyl HiFi Turntable Lab"
rounded: "full"
colors:
  gallery_warm_paper: "#F6F1E7"
  linen_alabaster: "#FBF8F2"
  warm_travertine_sand: "#EAE1D2"
  espresso_walnut: "#231B15"
  smoked_umber: "#6B5E52"
  oiled_walnut_accent: "#6E4226"
  machined_champagne_brass: "#B88A44"
  vacuum_tube_amber: "#D96B27"
typography:
  mid_century_editorial_display: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  configurator_ui_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  rpm_mass_pricing_telemetry: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "Desktop (1440x900) fills the viewport cleanly in a warm architectural gallery grid: 60px linen alabaster top bar, expansive left Three.js 3D turntable showcase (~64% width) with floating gallery camera preset pills top-left and a refined bottom turntable transport & dual analog VU meter dock, paired with a 420px scrollable right-hand finish & hardware configurator rail. Mobile (390x844) stacks a 320px-tall touch-orbitable 3D stage directly above the 33/45 RPM & VU deck dock and tabbed configurator with 16px horizontal padding and zero horizontal overflow."
radius: "Soft mid-century architectural curves: 16px configurator cards and VU dock, 12px material finish tiles and checkout line items, 9999px speed selector and camera pills."
---

# 3D Modular Vinyl HiFi Turntable Lab — Design System

## Overview
Build [BRAND], an interactive Three.js 3D audiophile belt-drive turntable and matching Class-A vacuum-tube phono stage configurator storefront featuring [DECK_MODEL] crafted in [WORKSHOP_CITY] (pricing in [CURRENCY_SYMBOL], delivery: [LEAD_TIME]). Visitors orbit a sculptural, procedurally modeled 3D turntable with a continuously spinning microgroove vinyl platter and exposed drive belt, switch plinth materials (Oiled American Walnut, Bead-Blasted Anodized Silver, Smoked Nordic Ash), customize carbon-fiber/titanium/brass tonearms and solid brass/steel/tungsten counterweights & record clamps, toggle 33.3/45 RPM speed with realistic platter momentum and articulating tonearm cue animation, audition a local Web Audio API warm analog synth vinyl groove with live dual analog VU meters, and open a bespoke studio specification checkout drawer — all running 100% locally with zero external 3D/audio/CDN assets and zero calendar dates.

- Audience: Audiophiles, vinyl collectors, boutique industrial audio workshops, mid-century luxury product brands, and creative engineers building sunlit 3D hardware storefronts.
- Tone: Mid-century quiet luxury and warm-paper architectural craftsmanship: gallery restraint, tactile timber and machined brass warmth, serene editorial serif cadence, calibrated hi-fi authority.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Gallery Warm Paper** `#F6F1E7` — Primary sunlit page canvas and sculptural 3D WebGL stage atmosphere.
- **Linen Alabaster** `#FBF8F2` — Top studio header, right-hand configurator inspector cards, VU meter housing, and spec checkout drawer.
- **Warm Travertine Sand** `#EAE1D2` — Segmented pill tracks, subtle 1px architectural hairlines, swatch wells, and studio pedestal surface.
- **Espresso Walnut** `#231B15` — Primary Cormorant Garamond editorial headings, component names, and high-contrast body copy.
- **Smoked Umber** `#6B5E52` — Secondary acoustic tolerances, material notes, VU scale legends, and inactive controls.
- **Oiled Walnut Accent** `#6E4226` — Active material selection ring, tonal wood highlight, and secondary structured action buttons.
- **Machined Champagne Brass** `#B88A44` — Brass counterweight swatch, 33/45 RPM strobe badge, active tab indicator, and VU needle gold trim.
- **Vacuum Tube Amber** `#D96B27` — Glowing dual vacuum-tube filament cue, live needle-dropped indicator, and primary Commission / Play CTA.

## Typography
- **Mid-Century Editorial Display** — Cormorant Garamond (OFL), weights 500/600/700. Self-host the font files.
- **Configurator UI & Notes** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **RPM, Mass & Pricing Telemetry** — JetBrains Mono (OFL), weights 500/600/700. Self-host the font files.

## Layout
- Spacing system: Desktop (1440x900) fills the viewport cleanly in a warm architectural gallery grid: 60px linen alabaster top bar, expansive left Three.js 3D turntable showcase (~64% width) with floating gallery camera preset pills top-left and a refined bottom turntable transport & dual analog VU meter dock, paired with a 420px scrollable right-hand finish & hardware configurator rail. Mobile (390x844) stacks a 320px-tall touch-orbitable 3D stage directly above the 33/45 RPM & VU deck dock and tabbed configurator with 16px horizontal padding and zero horizontal overflow.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Three.js 3D hardware modeling and sunlit CanvasTexture shaders: chamfered solid walnut/anodized-silver/smoked-ash plinth, machined aluminum platter with 180g concentric microgroove vinyl and printed center label, exposed rubber belt and brass motor pulley, articulated carbon/titanium/brass tonearm with knurled brass counterweight, glowing dual glass vacuum tubes inside the companion phono stage, and crisp warm-paper dual analog VU meters. Zero external 3D models, HDRIs, or remote photographs.

## Shapes
- Border radius: Soft mid-century architectural curves: 16px configurator cards and VU dock, 12px material finish tiles and checkout line items, 9999px speed selector and camera pills. (token: `full`)

## Components
- Top Studio Bar & Acoustic Readout (Full-width 60px flex header with 1px #EAE1D2 hairline divider; simplifies cleanly on 390px mobile to brand, price, mute toggle, and Checkout button.)
- Interactive Three.js 3D Belt-Drive Turntable & Tube-Amp Stage (Left 64% full-height viewport on desktop (>=1024px), crisp 320px-tall full-width WebGL canvas on mobile with touch drag/pinch orbit.)
- Turntable Cue Transport, 33/45 RPM Switch & Dual Analog VU Dock (Linen Alabaster horizontal dock with #EAE1D2 border, balanced left transport controls and right backlit dual VU meters; stacks neatly on mobile.)
- Right-Hand Material & Acoustic Hardware Configurator (420px scrollable right rail on desktop with tactile material cards and active walnut/brass borders; clean full-width tabbed sections on mobile.)
- Slide-Over Studio Spec & Commission Checkout Drawer (460px right-aligned Linen Alabaster slide-over drawer on desktop, full-screen sheet on mobile, JetBrains Mono tabular alignment.)

## Do's and Don'ts
- Don't: Do not load any external .glb, .gltf, .hdr, .mp3/.wav audio files, CDN fonts, or remote image URLs — all 3D geometry, wood/metal/vinyl textures, VU meters, and Web Audio synthesis must be 100% procedural and local.
- Don't: Do not auto-play Web Audio on initial page load; start audio strictly after the visitor clicks Drop Needle / Play or unmutes, and keep a visible mute toggle in the top bar.
- Don't: Do not mention any real turntable, tonearm, phono cartridge, or hi-fi amplifier brands or copy commercial hardware logos.
- Don't: Do not display any calendar years or dates (2024, 2025, 2026, 2027, etc.) anywhere in the interface, vinyl center labels, serial numbers, or checkout drawer.
- Don't: Do not include any backend code, external API calls, CDN references (no fonts.googleapis.com, unpkg, jsdelivr), or source maps (`build.sourcemap: false`, `base: './'`).
- Don't: Do not clip sections with `clip-path: inset(...)` or cause horizontal overflow at 1440x900 desktop or 390x844 mobile; keep console errors at zero.
- Don't: Do not mention VibeFather inside the app UI except for the optional [CREDIT] footer link.

## Motion
- Continuous weighted belt-drive platter rotation smoothly interpolating between 33.3 RPM and 45.0 RPM angular velocity (slowing gracefully to a halt under prefers-reduced-motion).
- Smooth 650ms damped kinematic tonearm pivot swinging the cartridge headshell from its armrest onto the vinyl lead-in groove when Drop Needle is engaged, paired with glowing vacuum-tube filament warm-up.
- 480ms eased OrbitControls camera glides across Gallery 3/4, Tonearm Macro, Tube Phono Stage, and Overhead presets (yielding immediately to user pointer drag).
- Spring-damped 60fps dual analog VU needle deflection driven by real-time Web Audio AnalyserNode RMS signal.
- 240ms cubic-bezier(0.22, 1, 0.36, 1) slide-over transition for the Studio Spec Checkout Drawer.

## Imagery
100% procedural Three.js 3D hardware modeling and sunlit CanvasTexture shaders: chamfered solid walnut/anodized-silver/smoked-ash plinth, machined aluminum platter with 180g concentric microgroove vinyl and printed center label, exposed rubber belt and brass motor pulley, articulated carbon/titanium/brass tonearm with knurled brass counterweight, glowing dual glass vacuum tubes inside the companion phono stage, and crisp warm-paper dual analog VU meters. Zero external 3D models, HDRIs, or remote photographs.

## Tone
Mid-century quiet luxury and warm-paper architectural craftsmanship: gallery restraint, tactile timber and machined brass warmth, serene editorial serif cadence, calibrated hi-fi authority.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-modular-vinyl-hifi-turntable-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
