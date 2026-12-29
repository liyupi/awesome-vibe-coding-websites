# Documentary Map Route Tracker FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps 2.5D cartographic route tracker motion studio for [BRAND]. It presents an unobstructed full-viewport procedural topographic map where an animated dashed geodesic corridor glides between [ORIGIN_LABEL], [MIDPOINT_LABEL], and [DESTINATION_LABEL] with radar pulse rings, smooth camera tracking, elevation/distance HUD tags, dual archival parchment and dark tactical blueprint themes, transparent alpha compositing, synthesized Web Audio sonar ticks, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Documentary filmmakers, investigative journalists, motion designers, and educational video creators needing broadcast-ready map animations locally in the browser.
- Goal: Deliver an immediate, visually arresting 60fps cartographic motion stage on load while keeping live customization, transparent export, and code integration cleanly tucked inside a minimal floating bottom chrome pill.
- Tone: Authoritative cartographic editorial, crisp archival print craft paired with calm tactical instrument precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static bundle runs from any subpath with zero source maps.
  - Import @fontsource/fraunces/400.css, @fontsource/fraunces/600.css, @fontsource/fraunces/700.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/jetbrains-mono/400.css, and @fontsource/jetbrains-mono/500.css in src/main.tsx and map them to Tailwind font-serif, font-sans, and font-mono.
  - Place all default variables, corridor presets, waypoint coordinates, topographic vector landmass paths, and HUD telemetry definitions in src/content.ts so swapping variables updates the entire map stage and code export.
  - Implement the deterministic 60fps Canvas 2D renderer as a pure function renderMapFrame(ctx, width, height, dpr, timeSec, config) in src/engine/mapRenderer.ts so live playback, timeline scrubbing, 2x PNG export, and 60fps WebM capture share identical frame-exact output.
  - Expose window.__vfRenderAt = (t: number) => void for deterministic frame verification and honor prefers-reduced-motion by pausing auto-playback at the signature 62% mid-corridor showcase frame while keeping full manual scrub and export working.

## Variables
- [BRAND] — Studio or publication mark (default: "Cartograph Desk"). Fictional editorial bureau or channel desk name shown in the subtle map cartouche.
- [ROUTE_TITLE] — Featured corridor title (default: "Strait of Vellen Cargo Transit"). Headline shown in the floating map cartouche badge.
- [ORIGIN_LABEL] — Origin waypoint label (default: "PORT VELLON"). Short uppercase starting waypoint name on the map.
- [MIDPOINT_LABEL] — Intermediate waypoint label (default: "CAPE OSTRA"). Short uppercase midpoint relay or strait crossing name.
- [DESTINATION_LABEL] — Destination waypoint label (default: "ISLA MAREN"). Short uppercase destination waypoint name.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/documentary-map-route-tracker-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/documentary-map-route-tracker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/documentary-map-route-tracker-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
