# Travel Year Flight Globe Wrapped Map

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
An editorial, luxury-dark full-viewport Three.js 3D Travel Year flight-arc globe and footprint wrapped studio for [BRAND]. Visitors toggle or sequence visited destinations across 30 accurately georeferenced world cities spanning 6 continents to weave glowing champagne-gold geodesic flight arcs with animated aircraft beacons across an illuminated obsidian-slate Earth with atmospheric Fresnel halo and golden night-city light clusters. Automatically computes real great-circle kilometers/miles flown, Earth-circumference multiples, continents explored, longest haul leg, and a dynamic traveler persona badge, complete with stateful #wrapped= shareable links, procedural Web Audio warm aviation sonar chimes (zero external audio files, mute toggle), 4 director camera modes, offline 60fps WebM orbit video capture, crisp 2x PNG boarding-pass travel postcard export, clean 390px mobile drawer controls, and centralized single-file content in src/content.ts.

- Audience: Frequent travelers, designers, creative founders, digital nomads, and storytellers creating an interactive 3D year-in-flight recap globe, shareable travel link, or collectible boarding-pass postcard.
- Goal: Open immediately on frame one into a luminous, slowly rotating 3D obsidian-slate Earth already crisscrossed by a glowing nine-city six-continent champagne-gold flight-arc journey with live aircraft beacons, pulsing city markers, and crisp wrapped telemetry, letting visitors click cities directly on the globe or in the Route Atlas, personalize traveler details, copy #wrapped= links, toggle warm sonar audio, and export 60fps WebM orbit videos or 2x PNG boarding-pass postcards completely offline.
- Tone: Editorial nocturnal cartography, warm luxury aviation instrument craft, quiet obsidian and champagne-gold sophistication — tactile, legible, and celebratory without cartoonish clutter or generic neon glow.

## Stack
- Framework: React 18 + Vite 5 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and build.rollupOptions.output.manualChunks separating three into a dedicated vendor chunk.
  - Import self-hosted Fontsource packages in src/main.tsx for Cormorant Garamond (500, 600, 700), Plus Jakarta Sans (400, 500, 600, 700), and JetBrains Mono (400, 500, 600); never reference external font CDNs.
  - Structure the 3D globe cleanly into modular TypeScript files under src/scene/: GlobeEngine.ts (WebGLRenderer, EffectComposer, RenderPass, UnrealBloomPass, resize & animation loop), EarthSphere.ts (2048x1024 procedural Canvas2D landmass/bathymetry/night-city-lights/graticule Earth texture generator + PBR displacement/roughness maps + custom GLSL Fresnel atmospheric rim halo shader), FlightArcsLayer.ts (great-circle spherical interpolation, elevated glowing champagne-gold geodesic tubes, tapered animated aircraft beacons with contrails, interactive 3D raycast city markers, and crisp floating IATA code badges), StarfieldBackdrop.ts (subtle celestial starfield & subtle orbital rings), and CameraDirector.ts (damped pointer orbit + zoom + 4 smooth camera presets including Route Flythrough).
  - Place the 30 pre-indexed world cities (accurate lat/lon, 3-letter code, city, country, continent across all 6 inhabited continents) in src/data/worldAtlas.ts, geodesic math & traveler persona classifier in src/utils/geodesic.ts, #wrapped= URL hash encoder/decoder in src/utils/wrappedUrl.ts, procedural Web Audio aviation sonar synthesizer in src/audio/MeridianAudio.ts, offline 60fps WebM orbit recorder and 2x PNG boarding-pass travel postcard canvas composer in src/utils/exporter.ts, and all editable copy, brand labels, presets, persona tiers, and variable defaults in src/content.ts.
  - Initialize WebGLRenderer with antialias: true, powerPreference: 'high-performance', preserveDrawingBuffer: true (ensuring 2x PNG boarding-pass snapshots and 60fps MediaRecorder WebM streams always capture clean non-blank frames), ACESFilmicToneMapping with toneMappingExposure: 1.15, and pixelRatio capped at Math.min(window.devicePixelRatio, 2).
  - Tune UnrealBloomPass conservatively (strength ~0.68, radius ~0.52, threshold ~0.36) so champagne-gold geodesic flight arcs, moving aircraft sparks, night-city constellations, and the warm atmospheric limb glow richly while continental edges and floating callouts stay razor-sharp.

## Variables
- [BRAND] — Travel globe studio brand name (default: "MeridianLog"). Displayed in the top glass header crest, colophon, and exported 2x PNG boarding-pass travel postcard.
- [EDITION_LABEL] — Evergreen seasonal edition label (default: "Travel Year Wrapped"). Evergreen annual edition badge with zero hardcoded calendar years.
- [TRAVELER_NAME] — Default traveler display name (default: "Elena Vance"). Shown on the floating boarding-pass summary card, encoded in #wrapped= links, and printed on exported 2x PNG postcards.
- [TRAVELER_SUBTITLE] — Default traveler role or caption (default: "Design Director · Six-Continent Field Log"). Short editorial subtitle appearing beneath the traveler name on the boarding pass and exported postcard.
- [HOME_HUB_CODE] — Default origin hub three-letter city code (default: "SFO"). One of the 30 pre-indexed world city codes (e.g., SFO, LHR, HND, NYC) marking the traveler's home departure beacon.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/travel-year-flight-globe-wrapped-map in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/travel-year-flight-globe-wrapped-map?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/travel-year-flight-globe-wrapped-map · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
