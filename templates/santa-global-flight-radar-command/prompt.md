# Santa Global Flight Radar Command

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an extraordinary, retro-aerospace **Three.js 3D Santa Global Flight Radar & North Pole Mission Control** ('[COMMAND_NAME]') with a scheduled Golden Priority Stop for [RECIPIENT_NAME] in [CUSTOM_CITY] carrying manifest item '[GIFT_MANIFEST]'. Styled like a crisp NASA-meets-Nordic holiday tracking center (`#040A12` deep orbital void, `#0B1826` tactical radar console glass, `#34F5A4` radar sweep phosphor emerald, `#F43F5E` sleigh transponder crimson, `#FBBF24` priority gold city beacon & starlight contrail, `#93C5FD` atmospheric Fresnel limb blue, `#EDF6FF` clean instrument typography), architect 22+ modular TypeScript files: (1) **3D Illuminated Night-Earth Globe & Atmospheric Rim** — procedural high-res Canvas2D equirectangular night-earth texture with recognizable continental landmasses, glowing golden urban light clusters, shimmering Arctic snow cap, subtle latitude/longitude graticule, custom GLSL atmospheric Fresnel halo, polar aurora ring over the North Pole, and 20 interactive glowing city beacons + the recipient's pulsing **Golden Priority Stop Beacon (`[CUSTOM_CITY] · FOR [RECIPIENT_NAME]`)**; (2) **Animated 3D Supersonic Sleigh, Reindeer Trail & Gift Drops** — sculpted miniature glowing sleigh + luminous Rudolph crimson nose beacon cruising along elevated great-circle spline curves between all 20 cities, trailing sparkling starlight particles, pulsing delivery shockwave rings on city flyovers, and 4 silky cameras (`Global Orbit`, `Sleigh Chase Cam`, `Polar Command`, `Focus Priority Stop`); (3) **Tactical Mission Control HUD & Live CRT Radar Scope** — real-time Canvas2D sweeping emerald radar scope plotting nearby airspace blips, live rolling `Gifts Delivered` counter (`2,418,920,410+`), `Sleigh Velocity (Mach)`, `Altitude (ft)`, `Next Waypoint ETA`, `Reindeer Carrot Reserve`, and clickable Flight Manifest log; (4) **Viral 'Schedule My City / Priority Stop' Customizer (`#gift=`)** — enter ANY recipient name, choose from 30+ global cities (or custom city name + lat/lng), enter their secret gift manifest & Santa dispatch note, click `Lock Priority Waypoint` to immediately reroute/highlight their pulsing Golden Beacon on the 3D globe and copy a shareable `#gift=` Mission Link!; and (5) **Procedural Aerospace Radio-Chime & Sleigh-Bell Audio + Official Flight Certificate PNG & 20s Sleigh Intercept `.webm` Export** — crisp Web Audio radar ping, soft VHF chime telemetry, sleigh-bell flyby shimmer, plus 2x Official North Pole Flight Clearance Certificate PNG & 20s 60fps Sleigh Intercept Video!

- Audience: Families, children, holiday party hosts, remote global teams, and fans of interactive 3D globes and tactile aerospace telemetry UI.
- Goal: Deliver instant 'mission control' delight—watching Santa's sleigh streak across a glowing 3D night Earth and seeing YOUR loved one's own city light up as a priority golden stop.
- Tone: Crisp aerospace precision infused with warm Christmas magic: phosphor radar emerald, golden city lights, crimson Rudolph transponder, and joyful wonder.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 22+ modular TypeScript files across src/data/ (worldCities.ts 20 route waypoints + 30+ selectable recipient cities with accurate lat/lng, local holiday greetings & weather), src/globe/ (earthTextureGen.ts high-detail procedural Canvas2D continents, city-light clusters & polar ice map, atmosphereShader.ts GLSL Fresnel rim glow & polar aurora crown, flightArcs.ts great-circle 3D spline paths, city beacons & gift-drop ripple rings, sleighBuilder.ts illuminated miniature sleigh + Rudolph crimson beacon + glowing particle contrail, radarGlobeEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, raycasted city beacon selection & 4 camera modes), src/audio/ (radarAudio.ts Web Audio sonar ping, VHF radio chime, priority-stop fanfare & sleigh-bell sweep + MediaStreamDestination), src/store/ (flightStore.ts with #gift= encode/decode), src/exporters/ (exportRadar.ts 20s Sleigh Intercept WebM + 2x Official Flight Certificate PNG), and src/components/ (CommandHeader.tsx, GlobeCanvas.tsx, TelemetrySidebar.tsx, CrtRadarScope.tsx, PriorityStopModal.tsx, ExportModal.tsx).
  - Open immediately in 'Global Orbit' framing the glowing Night-Earth globe with active emerald/gold flight arcs, Santa's sleigh actively flying with sparkling contrail, live telemetry counters ticking, and the pulsing Golden Priority Stop beacon visible.
  - Include a rich Canvas2D polar-projection globe fallback when WebGL2 is unavailable, zero console errors, zero calendar years/date stamps, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 cameras, clicking city beacons, scheduling a custom recipient city stop, #gift= share state, and PNG/WebM export modal.

## Variables
- [COMMAND_NAME] — Flight command callsign (default: "Northstar Flight Command"). Invented polar mission control center name
- [RECIPIENT_NAME] — Priority stop recipient (default: "Leo"). Child or friend listed on Santa's priority beacon
- [CUSTOM_CITY] — Priority stop city (default: "Toronto"). City highlighted with the pulsing Golden Beacon
- [GIFT_MANIFEST] — Cargo manifest item (default: "Wooden Astronomy Telescope & Cocoa Kit"). Special gift listed on the flight clearance certificate
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/santa-global-flight-radar-command in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/santa-global-flight-radar-command?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/santa-global-flight-radar-command · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
