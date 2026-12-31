---
name: "3D Cafe Racer Electric Moto Studio"
rounded: "full"
colors:
  obsidian_studio_void: "#07080B"
  anodized_slate_glass: "#11141B"
  machined_graphite_hairline: "#1E2430"
  porcelain_chalk: "#F3F1EC"
  brushed_titanium: "#9BA3B4"
  anodized_billet_gold: "#D4A553"
  high_voltage_teal: "#38D4C7"
  thermal_brake_ember: "#E85D3F"
typography:
  display_headings_and_model_designation: { family: "Syne", weights: [600, 700, 800] }
  body_copy_ui_controls_and_specification_prose: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  engineering_telemetry_rpm_torque_figures_and_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Viewport-anchored architectural layout: 56px slim top atelier bar, full-bleed interactive 3D canvas (100vw × 100vh on desktop with a 372px collapsible right configurator dock inset by 16px margins and 16px bottom-left telemetry HUD; on mobile < 768px, clean vertical stack with a 52vh interactive 3D viewport on top, compact live telemetry strip below, and tabbed configurator sheet occupying the remaining flow with 16px padding and >= 44px touch targets)."
radius: "Precision machined geometry: 14px outer dock cards, 10px control groups and swatches, 6px technical badges and sliders, 999px camera preset pills."
---

# 3D Cafe Racer Electric Moto Studio — Design System

## Overview
Build a museum-grade, full-viewport Three.js 3D bespoke minimalist cafe-racer electric motorcycle configurator and powertrain X-Ray cutaway studio for [BRAND] showcasing the [MODEL_CODE] flagship. Every 3D chassis strut, inverted front fork, spoked wheel, LED halo optic, sculpted leather saddle, and internal battery-to-motor powertrain component is generated procedurally in Three.js with physically tuned PBR lighting, real-time customization, live SVG torque-vs-RPM dyno curves, a city/highway range simulator, subtle procedural Web Audio electric turbine acoustics, and offline itemized build-sheet PNG and print PDF export.

- Audience: Bespoke electric vehicle collectors, industrial designers, automotive visualization engineers, and studio founders commissioning flagship interactive 3D product configurators.
- Tone: Architectural, precision-machined, restrained European industrial luxury — crisp engineering telemetry paired with calm dark-room gallery drama, zero hype cliches.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Studio Void** `#07080B` — Primary full-bleed viewport background and WebGL studio cyclorama base
- **Anodized Slate Glass** `#11141B` — Translucent configurator dock, telemetry drawer, and floating studio HUD surfaces
- **Machined Graphite Hairline** `#1E2430` — 1px precision panel borders, chart gridlines, and subtle keyline dividers
- **Porcelain Chalk** `#F3F1EC` — Primary display headlines, active option labels, and high-contrast metric values
- **Brushed Titanium** `#9BA3B4` — Secondary labels, engineering units, chart axes, and specification descriptions
- **Anodized Billet Gold** `#D4A553` — Signature metallic accent echoing the inverted gold forks, active tabs, power curve, and primary CTA
- **High-Voltage Teal** `#38D4C7` — X-Ray powertrain busbar glow, live battery cell telemetry, and flat electric torque curve
- **Thermal Brake Ember** `#E85D3F` — High-throttle dyno redline accent, caliper highlight, and peak regeneration indicator

## Typography
- **Display headings and model designation** — Syne (OFL), weights 600/700/800. Self-host the font files.
- **Body copy, UI controls, and specification prose** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Engineering telemetry, RPM/torque figures, and pricing** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Viewport-anchored architectural layout: 56px slim top atelier bar, full-bleed interactive 3D canvas (100vw × 100vh on desktop with a 372px collapsible right configurator dock inset by 16px margins and 16px bottom-left telemetry HUD; on mobile < 768px, clean vertical stack with a 52vh interactive 3D viewport on top, compact live telemetry strip below, and tabbed configurator sheet occupying the remaining flow with 16px padding and >= 44px touch targets).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural museum-grade Three.js 3D architectural motorcycle sculpture and offscreen canvas PBR maps on a dark gallery turntable — zero photographic bitmaps or external 3D downloads. The motorcycle must have authentic, unmistakable cafe-racer proportions (wheelbase ~1.44 units, front and rear 17-inch radial wire-spoke wheels with profiled rubber tires and 36 crossed spokes each, low horizontal bone-line connecting sculpted teardrop tank and solo tail cowl, lowered clip-on handlebars beneath the top triple clamp, steeply raked inverted anodized gold USD front forks with dual radial brake calipers and drilled stainless discs, triangulated CNC billet aluminum tubular trellis frame with machined gussets, central ribbed aluminum battery monocoque housing visible cylindrical 4680-style cell stacks, high-voltage braided copper/teal busbars, finned inverter module, concentric rear axial-flux motor drum with visible copper stator coils, carbon toothed drive belt and billet rear sprocket, cantilevered billet rear swingarm with exposed helical coil-over mono-shock, round billet LED halo headlamp with volumetric beam cone, and sculpted tuck-and-roll ribbed leather cafe saddle with visible twin contrast stitching).

## Shapes
- Border radius: Precision machined geometry: 14px outer dock cards, 10px control groups and swatches, 6px technical badges and sliders, 999px camera preset pills. (token: `full`)

## Components
- Atelier Top Navigation & Camera Preset Bar (Fixed top flex bar (h-14, px-4 lg:px-6, bg-[#07080B]/80 backdrop-blur-md border-b border-[#1E2430], z-30) with zero horizontal overflow at 1440px and 390px.)
- Interactive Three.js 3D Cafe Racer Stage & X-Ray Cutaway Engine (Desktop: fixed full-viewport stage (inset-0) with camera target slightly offset left when the right 372px dock is open so the entire motorcycle sits centered and fully unoccluded in the open left ~72% canvas area. Mobile (< 768px): dedicated 52vh (min-h-[340px]) touch-friendly 3D stage at the top with pinch/drag OrbitControls and crisp framing of the full side-three-quarter silhouette.)
- Bottom-Left Live Telemetry HUD & Interactive Throttle Dyno Control (Desktop: floating bottom-left glass bar (left-5 bottom-5, max-w-[680px], grid/flex compact layout, pointer-events-auto, bg-[#11141B]/82 backdrop-blur-md border border-[#1E2430] rounded-[14px] px-4 py-3). Mobile: full-width responsive 3-column compact stat grid + full-width throttle slider row.)
- Right Atelier Configurator Dock — Tab 1: Finish & Trim (Right floating dock panel (w-[372px], top-[72px] bottom-5 right-5 on desktop, rounded-[14px], bg-[#11141B]/86 backdrop-blur-xl border border-[#1E2430], flex-col with pinned 4-tab segmented header and pinned total-price footer bar; full-width stacked panel on mobile).)
- Right Atelier Configurator Dock — Tab 2: Powertrain & X-Ray Cutaway (Clean stacked cards inside the scrollable dock body with precision mono telemetry badges and crisp 1px #1E2430 dividers.)
- Right Atelier Configurator Dock — Tab 3: Dyno Curve & Range Simulator (Two cleanly structured engineering cards stacked inside the dock body: top SVG dyno chart (aspect 16:10, crisp vector text, zero clipping) + bottom range physics control grid with live calculated headline readout.)

## Do's and Don'ts
- Don't: No real motorcycle manufacturers, model names, trademarks, or recognizable commercial motorcycle frame/tank silhouettes anywhere in code, copy, or 3D decals.
- Don't: No hardcoded calendar years, model-year labels (such as 2024, 2025, 2026, 2027), or publication dates anywhere on the frontend or build sheet.
- Don't: No external CDN scripts, Google Fonts links, external HDRI/EXR environment maps, external GLTF/GLB models, external audio MP3/WAV files, or third-party stock images.
- Don't: No PMREMGenerator + HalfFloatType / FloatType render targets or fragile post-processing shader chains that risk rendering a black canvas under headless Chromium WebGL (SwiftShader/ANGLE); always use calibrated multi-point lights plus safe 8-bit UnsignedByte procedural CanvasTexture reflection maps.
- Don't: No backend, API calls, external form submissions, analytics, or authentication — every interaction, audio synthesis, dyno model, range simulator, and PNG/PDF export must work 100% offline in static dist/.
- Don't: No source maps in production build (build.sourcemap: false) and keep total dist/ size under 20 MB with Vite base: './'.
- Don't: No auto-playing Web Audio on page load before user gesture; audio starts muted and cleanly unlocks only when the user enables Turbine Audio or triggers sound interactively, with a persistent top-bar mute/unmute toggle.
- Don't: No hiding content permanently with clip-path or zero-opacity scroll observers; initial desktop (1440×900) and mobile (390×844) loads must render the fully lit 3D motorcycle and crisp UI immediately with zero console errors or horizontal overflow.
- Don't: No mentioning VibeFather (except the optional [CREDIT] footer link) or any competitor product names anywhere in copy, code comments, or generated exports.

## Motion
- Smooth damped OrbitControls (enableDamping: true, dampingFactor: 0.06) plus cubic-ease-in-out camera tweening (750ms) whenever the user clicks a camera preset (Hero 3/4, Side Profile, Powertrain X-Ray, Front Halo, Cockpit, Rear Drive).
- Continuous X-Ray cutaway cross-fade smoothly interpolating bodywork shell opacity (1.0 down to 0.14 ghost glass), fresnel rim intensity, and internal battery/stator lighting intensity without abrupt mesh popping.
- Real-time rotational animation on front and rear spoked wheels, drilled floating brake rotors, belt drive pulleys, and animated glowing current-pulse beads traveling along the high-voltage copper busbars from battery modules through inverter to axial-flux motor, scaled dynamically by the live Throttle Dyno slider (0–100%).
- Subtle optional slow studio turntable rotation (0.12 rad/s, paused automatically while dragging OrbitControls and disabled under prefers-reduced-motion).
- Tactile micro-interactions on finish swatches, tab pills, and throttle pedal with crisp 180ms cubic-bezier(0.22, 1, 0.36, 1) border/glow detents and optional subtle Web Audio mechanical tick feedback.

## Imagery
100% procedural museum-grade Three.js 3D architectural motorcycle sculpture and offscreen canvas PBR maps on a dark gallery turntable — zero photographic bitmaps or external 3D downloads. The motorcycle must have authentic, unmistakable cafe-racer proportions (wheelbase ~1.44 units, front and rear 17-inch radial wire-spoke wheels with profiled rubber tires and 36 crossed spokes each, low horizontal bone-line connecting sculpted teardrop tank and solo tail cowl, lowered clip-on handlebars beneath the top triple clamp, steeply raked inverted anodized gold USD front forks with dual radial brake calipers and drilled stainless discs, triangulated CNC billet aluminum tubular trellis frame with machined gussets, central ribbed aluminum battery monocoque housing visible cylindrical 4680-style cell stacks, high-voltage braided copper/teal busbars, finned inverter module, concentric rear axial-flux motor drum with visible copper stator coils, carbon toothed drive belt and billet rear sprocket, cantilevered billet rear swingarm with exposed helical coil-over mono-shock, round billet LED halo headlamp with volumetric beam cone, and sculpted tuck-and-roll ribbed leather cafe saddle with visible twin contrast stitching).

## Tone
Architectural, precision-machined, restrained European industrial luxury — crisp engineering telemetry paired with calm dark-room gallery drama, zero hype cliches.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-cafe-racer-electric-moto-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
