---
name: "Browser 3D Device Mockup Scene Studio"
rounded: "full"
colors:
  obsidian_stage_ground: "#06080E"
  frosted_carbon_glass: "#0E131F"
  elevated_slate_surface: "#161D2E"
  titanium_ink: "#F3F6FC"
  steel_mist: "#8E99B2"
  electric_cyan_rim: "#22D3EE"
  cinema_coral_amber: "#F97316"
  studio_violet_glow: "#818CF8"
  render_emerald: "#10B981"
typography:
  display_studio_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_controls_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  numeric_telemetry_sliders_export_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Tight dark-studio desktop workspace grid: 56px top floating glass header bar, main viewport stage filling 100% height minus header with a 344px right frosted-glass inspector rail on desktop (16px internal padding, 12px control stack gaps, 8px pill gaps), followed by a crisp 64px-padded launch recipe showcase strip below the fold."
radius: "Precision machined geometry: 16px outer glass panels and recipe cards, 12px segmented control groups and dropzones, 8px buttons and swatches, 9999px floating viewport HUD pills."
---

# Browser 3D Device Mockup Scene Studio — Design System

## Overview
Build a museum-grade, zero-backend browser Three.js 3D unbranded device mockup and product launch shot studio for [BRAND], featuring the active [PROJECT_NAME] workspace. The application opens directly into a dark-glass interactive WebGL stage displaying three sculpted, completely unbranded procedural 3D devices (a matte-titanium laptop with adjustable lid angle, a minimalist bezel-less smartphone, and a floating sculptural tablet). Users switch between 4 choreographed hero scene presets (Floating Duo, Isometric Grid, Dramatic Low Angle, Orbital Turntable), drag-and-drop any PNG/JPG/WebP screenshot onto individual device screens or choose from 4 razor-sharp built-in procedural UI screen artworks, adjust glossy specular screen reflections, chassis finishes, dual studio rim lights, and mesh-gradient backdrops, switch aspect-ratio framing (16:9, 4:3, 1:1, 9:16), audition subtle Web Audio mechanical shutter and detent foley, and export crisp 2x/4K PNG hero mockups (opaque or transparent) or 60fps orbital turntable WebM videos entirely offline inside the browser.

- Audience: Product designers, SaaS founders, indie makers, design engineers, and launch marketers crafting hero shots, changelog visuals, and turntable showcase videos.
- Tone: Cinematic, architectural, precision-engineered, dark-glass industrial design studio — understated confidence with luminous dual-accent lighting and zero marketing fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Stage Ground** `#06080E` — Primary app canvas, deep cinema vignette, and WebGL backdrop anchor
- **Frosted Carbon Glass** `#0E131F` — Translucent backdrop-blur inspector dock, floating HUD pills, and cards (rgba(14,19,31,0.82) with 1px rgba(255,255,255,0.09) borders)
- **Elevated Slate Surface** `#161D2E` — Interactive control pills, device slot cards, and active segmented tabs
- **Titanium Ink** `#F3F6FC` — Primary headings, labels, numeric readouts, and active control text (WCAG AAA on dark)
- **Steel Mist** `#8E99B2` — Secondary labels, slider units, and helper captions (WCAG AA compliant)
- **Electric Cyan Rim** `#22D3EE` — Primary studio rim light, active preset indicator, focus rings, and interactive sliders
- **Cinema Coral Amber** `#F97316` — Counter-rim accent glow in the 3D hero stage, recording badge, and primary launch CTA highlight
- **Studio Violet Glow** `#818CF8` — Atmospheric mesh-gradient bloom and secondary lighting mood highlight
- **Render Emerald** `#10B981` — Export completion status, active 60fps indicator, and live screen upload confirmation

## Typography
- **Display & Studio Headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Interface Controls & Body** — Plus Jakarta Sans (OFL), weights 400/500/600. Self-host the font files.
- **Numeric Telemetry, Sliders & Export Specs** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: Tight dark-studio desktop workspace grid: 56px top floating glass header bar, main viewport stage filling 100% height minus header with a 344px right frosted-glass inspector rail on desktop (16px internal padding, 12px control stack gaps, 8px pill gaps), followed by a crisp 64px-padded launch recipe showcase strip below the fold.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL 3D hardware models, brushed-metal CanvasTexture PBR roughness/bump maps, mesh-gradient studio backdrops, and 4 razor-sharp 2x high-DPI procedural Canvas2D UI screen artworks (Pulse Analytics, Aether IDE, Solstice Pay, Verve Audio) plus live user PNG/JPG/WebP screenshot mapping. Zero external stock photos, zero HDRI/EXR downloads, zero real hardware brand marks.

## Shapes
- Border radius: Precision machined geometry: 16px outer glass panels and recipe cards, 12px segmented control groups and dropzones, 8px buttons and swatches, 9999px floating viewport HUD pills. (token: `full`)

## Components
- Top Floating Studio Bar (Sticky 56px full-width dark frosted-glass bar (`bg-[#0E131F]/85 backdrop-blur-xl border-b border-white/10`) with three-zone flex distribution. On mobile (< 768px), collapses scene presets into a sleek horizontally scrollable strip directly beneath the header while keeping [BRAND], audio toggle, and Export PNG visible in the top row.)
- Interactive Three.js 3D Cinema Stage & Floating Camera HUD (Left/main fluid column on desktop (`calc(100vw - 344px)` width, `calc(100vh - 56px)` min-height `640px`), stacking cleanly at top (`54vh`, min `400px`) on mobile `390×844`. Background CSS mesh gradient seamlessly matches the WebGL backdrop so transparent/resizing frames never flash white.)
- Frosted-Glass Studio Inspector Dock (4 Tabs: Scene, Screens, Lighting, Export) (Fixed 344px right rail on desktop (`h-[calc(100vh-56px)] overflow-y-auto border-l border-white/10 bg-[#0E131F]/85 backdrop-blur-xl`), turning into a clean full-width tabbed panel below the 3D stage on mobile (`< 1024px`) with `>= 44px` touch targets and zero horizontal overflow.)
- Curated Launch Shot Recipes & Studio Spec Strip (Max-width 1360px centered dark-glass section (`py-12 px-6 border-t border-white/10 bg-[#06080E]`), 4-column desktop grid collapsing to 2 columns on tablet and 1 column on mobile, followed by a 3-column architectural spec strip.)
- Minimal Studio Footer (Full-width subtle border-top dark footer (`py-6 px-6 border-t border-white/10`), flex space-between on desktop and stacked center-aligned on mobile.)

## Do's and Don'ts
- Don't: NEVER include real commercial hardware brand names, logos, trademarked phone notches, distinctive multi-lens camera islands, or branded operating system logos on any 3D device or UI screen artwork.
- Don't: NEVER use PMREMGenerator, RoomEnvironment, HalfFloatType render targets, EffectComposer float buffers, or external .hdr/.exr/.glb/.gltf files — they trigger black screens in headless Chromium and software WebGL.
- Don't: NEVER hardcode any calendar year or date (no 2024, 2025, 2026, 2027, or month/day timestamps) anywhere in UI copy, built-in UI artworks, exported filenames, or footer text.
- Don't: NEVER load external CDN fonts, scripts, stylesheets, or images; keep 100% of assets bundled locally with Vite base: './' and build.sourcemap: false.
- Don't: NEVER initialize Web Audio AudioContext on page load; create and resume strictly inside a user click/gesture handler and keep a visible mute/unmute button in the top bar.
- Don't: NEVER allow uploaded screenshots to taint the canvas or fail export; always decode user files via FileReader data URLs and draw onto an offscreen canvas texture.
- Don't: NEVER leave the initial 3D viewport dark, empty, or requiring user upload before looking compelling — load the 'Floating Duo' scene with crisp 'Pulse Analytics' desktop + mobile artworks and luminous cyan/coral rim lights immediately on mount.
- Don't: NEVER mention VibeFather (except optional [CREDIT] footer link) or any third-party mockup competitor inside the site copy, variable defaults, or built-in artworks.
- Don't: NEVER clip or hide below-the-fold sections using clip-path: inset(0 0 100% 0) or opacity: 0 gated on IntersectionObserver; all content must be visible by default and respect prefers-reduced-motion.

## Motion
- Critically damped cubic/exponential camera & device transform transitions (650ms) whenever switching between Floating Duo, Isometric Grid, Dramatic Low Angle, and Orbital Turntable presets.
- Continuous subtle zero-gravity levitation (2.4px vertical sinusoidal bob + 0.8deg gentle micro-sway) on floating devices, smoothly paused when prefers-reduced-motion is enabled or turntable is paused.
- Glossy diagonal glass reflection highlight that shifts organically across device displays as the user orbits the 3D camera or adjusts the key light azimuth.
- Brief 160ms optical camera shutter flash ring around the framed viewport upon 4K PNG export, paired with a live pulsing coral indicator and circular progress ring during 60fps WebM turntable recording.

## Imagery
100% procedural WebGL 3D hardware models, brushed-metal CanvasTexture PBR roughness/bump maps, mesh-gradient studio backdrops, and 4 razor-sharp 2x high-DPI procedural Canvas2D UI screen artworks (Pulse Analytics, Aether IDE, Solstice Pay, Verve Audio) plus live user PNG/JPG/WebP screenshot mapping. Zero external stock photos, zero HDRI/EXR downloads, zero real hardware brand marks.

## Tone
Cinematic, architectural, precision-engineered, dark-glass industrial design studio — understated confidence with luminous dual-accent lighting and zero marketing fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/browser-3d-device-mockup-scene-studio · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
