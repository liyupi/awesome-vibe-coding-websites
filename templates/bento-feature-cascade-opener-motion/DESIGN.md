---
name: "Bento Feature Cascade Opener Motion"
rounded: "full"
colors:
  obsidian_graphite: "#090B10"
  anodized_slate: "#121622"
  titanium_bevel: "#252C40"
  electric_cobalt: "#2563EB"
  luminous_cyan: "#38BDF8"
  solar_amber: "#F59E0B"
  signal_emerald: "#10B981"
  titanium_mist: "#F3F6FC"
  telemetry_steel: "#8E99B3"
typography:
  keynote_display_tile_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  studio_controls_body: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_counters_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Focused cinema workspace: 56px sticky top instrument bar, spacious centered preview well with 16px studio frame padding (12px on mobile), 64px docked playhead transport strip directly below the canvas, and a clean 368px scrollable right-hand parameter and code inspector."
radius: "Anodized hardware-grade radii: 18px rounded Bento tiles inside the canvas, 12px cinema frame and inspector containers, 8px segmented buttons and inputs, and 999px status pills and playhead thumbs."
---

# Bento Feature Cascade Opener Motion — Design System

## Overview
A standalone atomic 60fps keynote motion studio for [BRAND] dedicated to a staggered Bento feature grid cascade opener showcasing [PRODUCT_NAME]. Users edit tile titles, metrics, visual motifs, stagger choreography, spring physics, and visual themes, scrub the deterministic timeline, switch between 16:9, 9:16, 1:1, and transparent Alpha modes, export real 60fps WebM video or 2x transparent PNG keyframes offline, and copy ready-to-use HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Product marketers, launch video creators, design engineers, and founders producing keynote feature highlight loops and transparent motion overlays.
- Tone: Architectural anodized titanium keynote precision, tactile spring elasticity, vivid cobalt-amber luminance, concise instrument ergonomics.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Obsidian Graphite** `#090B10` — Primary cinema stage surround and studio darkroom canvas base
- **Anodized Slate** `#121622` — Bento tile surface fills, top instrument bar, transport console, and inspector deck
- **Titanium Bevel** `#252C40` — Crisp 1px structural tile borders, grid guides, and slider tracks
- **Electric Cobalt** `#2563EB` — Primary hero tile glow, active stage controls, and flagship keynote highlight
- **Luminous Cyan** `#38BDF8` — Specular anodized rim-sweep light beam, active playhead marker, and radial gauge sweep
- **Solar Amber** `#F59E0B` — Secondary keynote spotlight accent, waveform peak bars, and attention badge
- **Signal Emerald** `#10B981` — Live telemetry status indicator, throughput sparklines, and export confirmation
- **Titanium Mist** `#F3F6FC` — Primary high-contrast display typography and tile headlines
- **Telemetry Steel** `#8E99B3` — Secondary UI captions, frame counters, and monospaced tile labels

## Typography
- **Keynote Display & Tile Headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Studio Controls & Body** — Plus Jakarta Sans (OFL), weights 400/500/600/700. Self-host the font files.
- **Telemetry Counters & Code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Focused cinema workspace: 56px sticky top instrument bar, spacious centered preview well with 16px studio frame padding (12px on mobile), 64px docked playhead transport strip directly below the canvas, and a clean 368px scrollable right-hand parameter and code inspector.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural Canvas 2D geometric artwork: beveled rounded Bento cards with layered specular rim gradients, animated vector micro-diagrams (radial ring meter, acoustic/throughput waveform, mesh topology graph, odometer readout, compute core matrix), ambient studio spotlight glow, and CSS alpha checkerboard — zero stock photos or external bitmaps.

## Shapes
- Border radius: Anodized hardware-grade radii: 18px rounded Bento tiles inside the canvas, 12px cinema frame and inspector containers, 8px segmented buttons and inputs, and 999px status pills and playhead thumbs. (token: `full`)

## Components
- Top Instrument Bar (Sticky 56px bar on #121622 with 1px #252C40 bottom hairline. Crisp single row at 1440px desktop; gracefully wraps into a compact two-row header (brand + export controls on top, horizontally scrollable format pills below) at 390px mobile with zero overflow.)
- Centered 60fps Cinema Stage (Occupies the primary center-left viewport (~68% width on 1440px desktop, full width on 390px mobile) on #090B10 with faint studio spotlight framing and an uncluttered bottom-right resolution pill. Fits 16:9, 9:16, and 1:1 containers without vertical clipping. Clicking the stage toggles play/pause.)
- Timeline Transport & Choreography Strip (Docked directly below the cinema stage on #121622 with 1px #252C40 border, generous spacing, and >= 44px touch targets on 390px mobile.)
- Bento Parameter & Tile Editor Inspector (368px scrollable right inspector on desktop (>= 1024px) styled on #121622 with crisp grouped panels; stacks neatly below the transport bar on 390px mobile using the top 'Controls' / 'Code' tab toggle.)
- Multi-Engine Copyable Code Panel (Deep #090B10 monospace code viewport in JetBrains Mono with engine pills across the top, subtle line numbers, safe horizontal scrolling, and pinned Copy button.)
- Offline WebM/PNG Exporter & Studio Footer (Floating bottom-left status toast positioned cleanly above the 36px #090B10 footer separated by a 1px #252C40 border.)

## Do's and Don'ts
- Don't: No backend, API endpoints, analytics trackers, or external asset requests of any kind.
- Don't: Never include external CDN URLs (no cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript files, or copyable HTML+GSAP / Remotion / React Motion code snippet strings.
- Don't: Never use href='./' or bare directory links anywhere; use href='#' for in-page actions and explicit filenames for file links.
- Don't: No source maps in production builds (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Don't: No real consumer hardware brand names, recognizable phone/laptop hardware silhouettes, trademarked keynote titles, or calendar years/dates anywhere in tiles or UI.
- Don't: Never mention VibeFather inside the studio interface, canvas tiles, or generated code snippets (except the optional [CREDIT] footer link), and never reference external competitors or restricted buzzwords.
- Don't: Never start Web Audio automatically on page load; synthesize all tactile pop and chime sounds purely with the Web Audio API and keep audio muted until explicit user toggle, with zero external audio files.
- Don't: Never hide elements with clip-path: inset(...) paired with IntersectionObserver; the 60fps cinema stage must be immediately visible and active on initial load.
- Don't: No horizontal overflow and zero console errors at both 1440×900 desktop and 390×844 mobile.

## Motion
- Deterministic normalized master clock t in [0, 1] across configurable duration (default 4.0s at 60fps = 240 frames) looping smoothly.
- Phase 1 — Staggered Spring Cascade (t 0.00 to 0.44): The keynote header eyebrow settles first, followed by all Bento feature tiles popping into place along the selected stagger wave (Diagonal Wave, Center Out, Row Cascade, or Hero First) using analytical underdamped spring physics (scale 0.82 -> 1.035 -> 1.00, vertical lift 34px -> 0px, subtle entrance blur-free crisp alpha ramp).
- Phase 2 — Anodized Specular Rim Sweep (t 0.44 to 0.74): A bright luminous diagonal light sheen glides smoothly across the Bento layout, dynamically tracing rounded-corner specular edge highlights in Luminous Cyan and Titanium Mist while each tile's inner Canvas 2D graphic animates (metric odometer count-up to [PRIMARY_METRIC], radial gauge sweep, harmonic bar equalizer rise, node topology pulse, and core matrix glow).
- Phase 3 — Keynote Hero Hold (t 0.74 to 0.88): Full feature composition holds crisp and legible with subtle ambient rim shimmer and steady micro-oscillations.
- Phase 4 — Elastic Loop Fold (t 0.88 to 1.00): When Loop Mode is set to Seamless Cycle, tiles perform a brisk reverse stagger tuck-out so exported 60fps WebM videos loop cleanly without a hard cut; Hold Finale mode keeps tiles locked cleanly to the final frame.
- Prefers-reduced-motion: pauses automatically at hero showcase frame t = 0.56 on initial load so every Bento tile, inner micro-visual, and glowing diagonal rim highlight is immediately legible without involuntary motion, while full manual scrubbing and playback remain accessible.

## Imagery
100% procedural Canvas 2D geometric artwork: beveled rounded Bento cards with layered specular rim gradients, animated vector micro-diagrams (radial ring meter, acoustic/throughput waveform, mesh topology graph, odometer readout, compute core matrix), ambient studio spotlight glow, and CSS alpha checkerboard — zero stock photos or external bitmaps.

## Tone
Architectural anodized titanium keynote precision, tactile spring elasticity, vivid cobalt-amber luminance, concise instrument ergonomics.

---
— Prompt by VibeFather · https://vibefather.ai/t/bento-feature-cascade-opener-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
