# 3D Neon Cyberpunk Tokyo Rain Drive

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an electrifying, hypnotic **Three.js 3D Endless Rain-Night Neon Tokyo Elevated Expressway Driving Cinema** ('[LOOP_NAME]') flashing overhead highway gantry '[GANTRY_SIGN]' (`[DRIVER_TAG]`) tuned to '[RADIO_STATION]'. Palette evokes iconic wet-neon Tokyo midnight cinema (`#05060E` rain-night void, `#0E1122` cockpit instrument slate, `#00E5FF` wet-asphalt electric cyan, `#FF2A85` highway tailbar & billboard magenta, `#FFB020` sodium overpass amber, `#E9F5FF` crisp raindrop highlight), architect 24+ modular TypeScript files: (1) **Endless Wet-Asphalt Elevated Expressway & Neon Megastructure Canyon** — seamlessly looping procedural multi-lane elevated highway with reflective rain-slicked tarmac, overhead steel highway gantries displaying live glowing matrix `[GANTRY_SIGN]`, dense illuminated skyscraper canyons with procedural neon signage facades on both sides, passing traffic light-trails in adjacent lanes, and 1,000+ slanted falling raindrop streaks; (2) **Sculpted Retro-Futuristic Wedge Coupe + Playable Steering/Turbo + Cockpit POV with Windshield Wipers** — detailed low-slung wedge sports coupe with glowing crimson full-width LED tailbar, glowing turbine rims, and wet tire spray; steer smoothly across 4 lanes (`A/D`, `←/→`, or on-screen controls) and trigger **`Turbo Boost (Space)`** (widens FOV, intensifies cyan exhaust flare & speed lines!); switch seamlessly across 4 cameras: `Low Chase Cam` (default cinematic hero!), **`Cockpit Dashboard POV`** (inside the coupe with glowing live digital km/h & RPM HUD + **animated rhythmic Windshield Wipers** sweeping rain across the glass!), `Side Rolling-Shot`, and `Helicopter Aerial`; (3) **3 Neon Rain Colorways & Rainstorm Controls** — `Cyber Magenta/Cyan`, `Amber Blade Rain`, and `Emerald Ghost` + live `Rain Intensity` & `Cruise Speed` (`80–260 km/h`) sliders; (4) **3-Channel Procedural Outrun Synthwave FM Radio & Rain-on-Glass Foley** — genuine multi-track Web Audio synthwave synthesizer (`Midnight Wangan`, `Shibuya Rain Lo-Fi`, `Turbo Overdrive`) layered over soothing rain-on-windshield patter & subtle engine purr; and (5) **Shareable `#gift=` Neon Gantry Link, 2x Retro Night-Drive Poster PNG & 20s 60fps Cinema `.webm` Export**!

- Audience: Synthwave & cyberpunk fans, 3D graphics lovers, streamers, and creative coders seeking an iconic playable night-drive vibe.
- Goal: Hook visitors in 1 second with glistening rain-slick neon highway reflections, pulsing synthwave bass, playable lane weave/turbo, and windshield-wiper Cockpit POV.
- Tone: Hypnotic neon nocturnal rush: glossy wet asphalt, electric cyan & magenta bokeh, warm cabin dashboard glow, and rhythmic synthwave drive.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/drive/ (highwayLoop.ts seamless endless wet-asphalt elevated expressway chunks, glowing lane dividers, overhead steel gantries with dynamic `[GANTRY_SIGN]` canvas LED matrix & passing traffic cars, neonSkyline.ts endless procedural rain-night megastructures with glowing architectural window & vertical billboard textures, wedgeCoupe.ts sculpted retro-futuristic sports coupe with glowing tailbar, rotating wheels, turbo flame & interior cockpit dashboard + animated windshield wipers for Cockpit POV, rainFx.ts 1,000+ slanted falling rain streaks & wet road reflection streaks, driveEngine.ts Three.js controller with pixelRatio <= 1.5, smooth lane steering, Turbo FOV punch, 4 cameras & 20s cinema director mode), src/audio/ (synthwaveRadioAudio.ts 3 distinct procedural Web Audio Outrun/Lo-Fi/Turbo channels + rain-on-glass noise filter + turbo whoosh + MediaStreamDestination), src/store/ (driveStore.ts with #gift= encode/decode), src/exporters/ (exportDriveFilm.ts 20s 60fps Night-Drive WebM + 2x Retro Poster PNG), and src/components/ (DriveHeader.tsx, HighwayViewport.tsx, CockpitWiperOverlay.tsx, RadioAndDriveDock.tsx, GantryCustomizerDrawer.tsx, ExportModal.tsx).
  - Open immediately in 'Low Chase Cam' cruising smoothly at 142 km/h down the glistening wet neon expressway with falling rain, glowing overhead `[GANTRY_SIGN]`, and clear `Steer ←/→ · Space Turbo · Cockpit POV` controls.
  - Include a rich Canvas2D synthwave perspective rain-highway fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [LOOP_NAME] — Expressway title (default: "Wangan Zero"). Invented Tokyo midnight expressway loop
- [GANTRY_SIGN] — Overhead neon highway sign (default: "MIDNIGHT DRIVE · REN"). Glowing text rendered on passing overhead gantries
- [DRIVER_TAG] — Cockpit telemetry tag (default: "SECTOR 09 · WET"). Short status label on HUD and poster
- [RADIO_STATION] — Synthwave FM label (default: "88.9 WANGAN FM"). Radio dial station name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-neon-cyberpunk-tokyo-rain-drive in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-neon-cyberpunk-tokyo-rain-drive?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-neon-cyberpunk-tokyo-rain-drive · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
