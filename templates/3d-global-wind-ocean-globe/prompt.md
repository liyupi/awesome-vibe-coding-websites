# 3D Global Wind & Ocean Globe

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A breathtaking Three.js 3D interactive Earth wind, jet stream, and ocean current observatory for [BRAND] ([MISSION_LABEL], [OBSERVATORY_CITY]). Staged in deep abyssal marine space illuminated by bioluminescent teal, thermal coral, and solar gold accents, a richly textured procedural 3D Earth globe with custom Fresnel atmospheric rim glow is wrapped in thousands of animated curved flow-streamline particles simulating planetary atmospheric circulation and ocean gyres. Visitors switch among 4 scientific visualization layers (Global Jet Streams, Thermohaline Ocean Currents, Sea-Surface Thermal Anomaly, Storm Systems), scrub atmospheric altitude (1000 hPa Surface → 500 hPa Mid-Troposphere → 250 hPa Jet Stream), click 8 glowing 3D oceanographic/atmospheric telemetry stations pinned to real latitude/longitude coordinates to inspect detailed local readouts and SVG sparklines, toggle day/night terminator solar illumination, and export a high-DPI Planetary Telemetry Snapshot PNG offline.

- Audience: Climate-tech startups, scientific publishers, interactive data journalists, educators, and geospatial software teams.
- Goal: Deliver an awe-inspiring live 3D planetary data visualization that grabs attention immediately on frame 1 while remaining smooth, scientifically legible, and interactive.
- Tone: Scientific precision, oceanic wonder, calm instrument authority, razor-clean typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts so relative assets load cleanly in any subpath.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly in src/main.tsx.
  - Configure WebGLRenderer with antialias: true, preserveDrawingBuffer: true, and a crisp Canvas2D azimuthal globe fallback if WebGL fails — zero console errors.
  - Generate a high-resolution recognizable procedural Earth equirectangular CanvasTexture in src/earthTexture.ts (accurate stylized continental silhouettes, coastal bathymetry rings, subtle lat/lon graticule, and optional thermal SST anomaly overlay) paired with a custom GLSL Fresnel atmospheric glow halo shell and deterministic 3D spherical vector-field flow streamlines (2,500+ animated glowing flow streaks/particles curving naturally around trade winds, westerlies, Gulf Stream, Kuroshio, and Antarctic Circumpolar gyres).
  - Centralize brand variables, 4 climate layers, 4 atmospheric altitude pressure levels (1000 / 850 / 500 / 250 hPa), and 8 interactive ocean/atmosphere telemetry stations with coordinates, wind vectors, SST, pressure, and 12-point trend series in src/content.ts.
  - Implement offline 2x high-DPI Planetary Telemetry Snapshot PNG export combining the live 3D globe canvas capture, active layer legend scale, and selected buoy telemetry readout.

## Variables
- [BRAND] — Observatory platform name (default: "Pelagic Atlas"). Invented climate or oceanography platform name
- [MISSION_LABEL] — Simulation header badge (default: "Global Circulation Observatory"). Short scientific descriptor shown in the top bar
- [OBSERVATORY_CITY] — Research hub city (default: "Reykjavik"). Observatory credit shown on exported telemetry snapshots
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-global-wind-ocean-globe in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-global-wind-ocean-globe?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-global-wind-ocean-globe · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
