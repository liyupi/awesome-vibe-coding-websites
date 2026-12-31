# 3D Satellite Constellation Tracker

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An aerospace-grade Three.js 3D low-Earth-orbit satellite constellation mission control center and optical inter-satellite link simulator for [BRAND] ([CONSTELLATION_CODE]). A full-viewport procedural 3D Earth globe with day/night illumination, night city lights, cloud deck, and Fresnel atmosphere is orbited by a 96-satellite Walker-Delta constellation with articulated solar wings, glowing laser mesh beams, optical photon pulses, and 8 steerable ground-station visibility cones. Users tune altitude (450-1,200 km), inclination, plane count, and time-warp to inspect real-time global latency heatmaps, shortest-path optical routing, link-budget dB telemetry, pass schedules, and offline CSV/JSON telemetry exports.

- Audience: Aerospace systems enthusiasts, orbital network architects, creative technologists, and technical teams evaluating real-time 3D geospatial telemetry interfaces.
- Goal: Deliver an immediate, high-craft 3D mission-control cockpit where every orbital slider, camera preset, raycasted spacecraft selection, optical route, and telemetry export is driven by live deterministic orbital math at 60fps.
- Tone: Precision aerospace instrumentation: calm, authoritative, data-dense yet visually uncluttered, combining crisp technical terminology with cinematic orbital light.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks splitting three into its own vendor chunk.
  - Import self-hosted Fontsource weights in src/main.tsx for Space Grotesk (500, 600, 700), Inter (400, 500, 600), and JetBrains Mono (400, 500, 600); never reference Google Fonts or any external CDN.
  - Keep all copy, brand strings, ground-station catalog, orbital preset scenarios, and export filename templates in one centralized src/content.ts file so changing variables rewrites all labels cleanly.
  - Implement deterministic Keplerian Walker-Delta orbital propagation, ground-station elevation/azimuth math, free-space path loss (FSPL), optical link budget, and Dijkstra shortest-path laser ISL routing in dedicated TypeScript modules under src/sim/.
  - Implement the Three.js scene with standard WebGLRenderer (antialias: true, preserveDrawingBuffer: true, ACESFilmicToneMapping, SRGBColorSpace, pixelRatio capped at 2) and direct DirectionalLight + HemisphereLight + custom GLSL shaders + procedural CanvasTexture atlases; strictly avoid PMREMGenerator, RoomEnvironment, HalfFloatType render targets, or fragile post-processing passes that can fail in headless Chromium.
  - Synthesize optional subtle mission-control UI clicks and satellite-lock lock-on chirps purely with Web Audio API (no external audio files), gated behind first user interaction with an explicit Mute/Sound toggle in the top command bar.

## Variables
- [BRAND] — Mission command name (default: "AetherOrbit Command"). Fictional aerospace operator name displayed in the top bar, page title, and exported reports.
- [CONSTELLATION_CODE] — Constellation identifier (default: "AETHER-LEO-96"). Short uppercase mission shell code shown in telemetry headers and CSV/JSON metadata.
- [MISSION_SUBTITLE] — Mission desk subtitle (default: "Optical Inter-Satellite Constellation Mission Control"). Compact subtitle beneath or beside the command title.
- [DEFAULT_ROUTE] — Default optical route (default: "Reykjavik North Gate to Hokkaido Coastal Node"). Initial active ground-to-ground optical laser route highlighted on load.
- [EXPORT_PREFIX] — Telemetry export filename prefix (default: "aetherorbit-telemetry"). Lowercase hyphenated prefix used when downloading CSV and JSON mission telemetry.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-satellite-constellation-tracker in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-orbital-satellite-constellation-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-orbital-satellite-constellation-tracker · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
