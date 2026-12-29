# Magnetic Spotlight Grid Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh stark architectural spotlight motion stage for [BRAND], where a volumetric flashlight beam glides across a precision crosshair matrix, magnetically attracting intersection nodes and illuminating hidden technical vector blueprints, live coordinate telemetry, and display typography ([HEADLINE]) with deterministic 60fps patrol via window.__vfRenderAt(t), interactive cursor tracking, click shockwaves, offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Developer-tool founders, creative engineers, technical product designers, and motion directors seeking a stark Swiss-technical interactive hero backdrop or 60fps reveal loop.
- Goal: Deliver an unmistakably sharp, vivid-at-t=0 spotlight grid reveal that responds magnetically to pointer motion and clicks while exporting cleanly as a watermark-free 60fps WebM loop, 2x PNG snapshot, or drop-in component.
- Tone: Stark Swiss-technical architectural instrumentation—pitch carbon obsidian, razor hairline geometry, luminous vermilion-and-ice beacons, zero decorative fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for subpath-safe static hosting.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/ibm-plex-mono (400, 500, 600), and @fontsource/inter (400, 500, 600) in src/main.tsx.
  - Build a unified high-DPI HTML5 Canvas 2D engine in src/engine/spotlightGrid.ts that renders both the live 100vw x 100vh stage and the offline 2x PNG / 60fps WebM export from the exact same deterministic renderFrame(ctx, w, h, t, state) function.
  - Centralize default copy, landmark nodes, and 4 palettes in src/content.ts and expose window.__vfRenderAt = (tSeconds: number) => void on mount.

## Variables
- [BRAND] — System Identifier (default: "KORSEN"). Short uppercase fictional engineering or optics lab identifier.
- [HEADLINE] — Illuminated Center Headline (default: "PRECISION IN EVERY VECTOR"). Short uppercase technical display headline revealed dramatically by the beam.
- [SUB_TAG] — Telemetry Badge (default: "SECTOR 04 // MAGNETIC MATRIX"). Compact monospace telemetry label anchored above the focal reticle.
- [STATUS_READOUT] — Active Node Status (default: "LOCKED · 60HZ SYNC"). Concise technical status tag displayed beside active illuminated beacons.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-spotlight-grid-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Carbon Obsidian `#050608` — Primary full-viewport stark architectural canvas
- Hairline Slate `#1C232E` — Baseline crosshair matrix ticks and recessed blueprint outlines
- Titanium White `#F5F7FA` — Full-intensity illuminated headline typography and beam focal core
- Signal Vermilion `#FF521B` — High-visibility magnetic lock beacons, active reticle brackets, and shockwave edge
- Ice Telemetry `#38BDF8` — Secondary optical beam rim, illuminated circuit traces, and coordinate callouts
- Graphite Muted `#6B778C` — Ambient dimly etched typography outside the spotlight beam

### Typography
- Architectural Display Headline: Space Grotesk (OFL), weights 500/600/700
- Grid Coordinates & Telemetry: IBM Plex Mono (OFL), weights 400/500/600
- Drawer UI Labels: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Zero-margin 100vw x 100vh full-bleed stage canvas with 48px crosshair grid pitch on desktop (36px on mobile < 640px). Major structural grid lines every 4 cells. Bottom-right floating chrome pill inset 16px from viewport edges.
- Radius: Sharp architectural geometry on stage (0px–2px precision corners on reticles and coordinate brackets); 9999px floating corner pill; 14px popover drawers.
- Motion: Deterministic 8.0-second seamless patrol path: smooth figure-eight Lissajous sweep across the central focal typography and four surrounding architectural blueprint landmarks, starting right at t=0 illuminating the central focal headline and two signal beacons so frame zero is dramatic and unmistakable.
- Motion: Spring-clamped magnetic grid deflection: every crosshair intersection inside the spotlight radius displaces smoothly up to 11px toward the beam focal point with crisp radial falloff, glowing crosshair arms, and snapping lock brackets around nearby landmark nodes.
- Motion: Interactive pointer handoff: moving the cursor or touching the canvas transfers the spotlight smoothly to pointer coordinates via critically damped spring follow; clicking or tapping emits an expanding 900ms radial shockwave ring that ripples magnetic deflection outward across the matrix.
- Motion: Live coordinate reticle HUD drawn directly onto the canvas next to the spotlight core showing real-time normalized grid coordinates (X / Y) and magnetic field flux percentage.
- Motion: Respects prefers-reduced-motion by parking the spotlight in a poised luminous center-left focal illumination while keeping pointer tracking, click shockwaves, scrubbing, and export active.
- Imagery: 100% procedural high-DPI HTML5 Canvas 2D architectural crosshair matrix, hidden isometric vector schematics, concentric azimuth rings, dynamic radial volumetric beam falloff, and magnetic particle beacons. Zero external images.

## Pages & Sections
### [BRAND] — Magnetic Spotlight Grid Reveal FX (`index.html`)
1. **Full-Bleed Magnetic Crosshair Matrix Stage** — A full-viewport 100vw x 100vh unified high-DPI HTML5 Canvas stage on deep Carbon Obsidian (#050608) with zero top header, zero sidebar, zero marketing text blocks, and zero footer. Across the entire canvas sits a razor-sharp architectural grid of hairline + crosshairs, structural 4x4 major lines, and micro-coordinate border indices. Recessed architectural blueprints—concentric precision radar rings centered on stage, orthogonal vector signal buses, corner registration marks, and six landmark telemetry nodes (e.g. NODE A1, OPTIC B4, FLUX C2, SYNC D7)—remain faintly etched at 14% opacity outside the beam and ignite into luminous Ice Telemetry (#38BDF8), Signal Vermilion (#FF521B), and Titanium White (#F5F7FA) as the volumetric spotlight sweeps over them. Centered on the matrix sits the bold tracked display lockup [SUB_TAG], [HEADLINE], and [BRAND] · [STATUS_READOUT], rendered with subtle etched outlines in shadow and brilliant sharp illumination inside the beam cone, with the beam positioned right across the centerpiece at t=0.
   Layout: Fixed 100vw x 100vh canvas scaled cleanly to devicePixelRatio with overflow: hidden; responsive grid pitch and fluid typography scaling so both 1440x900 desktop and 390x844 mobile maintain crisp hierarchy and clear spotlight framing.
   Motion: Continuous 60fps loop synced to window.__vfRenderAt(t) driving the autonomous patrol spotlight, magnetic crosshair deflection, pulsing landmark beacon rings, subtle signal packets traveling along illuminated blueprint buses, interactive cursor beam tracking, and click/tap shockwave ripples.
2. **Four Stark-Grid Palettes & Unified Canvas Exporter** — Supports four curated stark architectural palettes switchable live: (1) Signal Vermilion (Carbon Obsidian #050608 with #FF521B vermilion & #38BDF8 ice beams), (2) Volt Terminal (#040605 with #B8FF2C acid volt & #00E5A0 emerald beams), (3) Cobalt Blueprint (#040812 with #2E7BFF royal cobalt & #38F6FF cyan beams), and (4) Architectural Ivory (#F5F4F0 light drafting table with #111317 crisp graphite ink, #E03E1A vermilion lock reticle, and warm sunlit reveal beam). Because the entire artwork—including grid, blueprints, typography, magnetic nodes, and beam—is rendered by one deterministic Canvas 2D function, offline Export 2x PNG produces a razor-sharp 2880x1800 image and Export 60fps WebM captures a clean 8-second deterministic loop at 60fps with zero UI chrome.
   Layout: Single unified renderFrame(ctx, w, h, t, config) pipeline powers both live display and offscreen high-DPI exports.
   Motion: Deterministic patrol loop closes seamlessly at t=8.0s; color switches apply cleanly across every grid, node, and beam gradient stop.
3. **Floating Studio Chrome Pill & Drawers** — One minimal bottom-right floating glass control pill inset 16px from the edges and wrapped in an element with data-vf-stage-chrome so thumbnail and video pipelines automatically hide it. Collapsed pill displays Play/Pause, compact interactive timeline scrub bar with tabular timestamp (0.0s / 8.0s), Auto/Pointer mode badge, and Customize, Export, and Code toggles. Customize drawer exposes live inputs for System Identifier ([BRAND]), Headline ([HEADLINE]), Telemetry Badge ([SUB_TAG]), Status ([STATUS_READOUT]), 4 palette selector chips, Beam Radius slider (180px–520px), Magnetic Pull slider (0px–20px), and Patrol Speed slider (0.25x–2.5x). Export drawer provides Download 2x PNG and Record 60fps WebM (8s loop) with live progress bar. Code drawer provides live-parameterized copyable snippets across three tabs: Web (React + Canvas TSX), HyperFrames (deterministic renderAt(t) block), and Remotion (useCurrentFrame canvas composition).
   Layout: Fixed bottom-4 right-4 z-50 wrapper carrying data-vf-stage-chrome; compact single-popover layout never overflowing 390px mobile viewports.
   Motion: Crisp 170ms cubic-bezier(0.22, 1, 0.36, 1) popover reveal and copy confirmation feedback.

## Assets
- font: Self-hosted via @fontsource/space-grotesk, @fontsource/ibm-plex-mono, and @fontsource/inter (OFL-1.1), bundled locally by Vite.
- icon: Minimal UI control icons from lucide-react (ISC).
- image: 100% procedural Canvas 2D crosshair matrix, vector architectural blueprints, volumetric beam shaders, and magnetic beacons; zero external images.

## Don'ts
- No permanent navigation headers, sidebars, marketing paragraphs, card grids, or footers outside the pure 100vw x 100vh spotlight matrix stage.
- Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Never open on an almost-black or empty canvas before mouse hover; at t=0 the autonomous spotlight must dramatically illuminate the central headline, blueprints, and magnetic beacons.
- No real brand names, no third-party spotlight UI kit source code, no calendar dates or years, and no emoji icons.
- No backend, no external API requests, no CDN fonts or scripts, no external images, no source maps in dist/, and zero console errors at 1440x900 desktop or 390x844 mobile.
- Never mention VibeFather inside the demo UI or generated code snippets.
- Respect prefers-reduced-motion and keep dist/ under 20 MB.

---
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-spotlight-grid-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
