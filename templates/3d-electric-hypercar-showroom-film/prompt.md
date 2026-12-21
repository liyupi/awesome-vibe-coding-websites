# 3D Electric Hypercar Showroom Film

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a flagship, agency-caliber **Three.js 3D Electric Hypercar Launch Showroom & Commercial Film Studio** for '[MARQUE_NAME] [MODEL_CODE]' highlighting '[HERO_STAT]' and '[OWNER_PLAQUE]'. Styled like a private Milan/Munich design-center reveal (`#06070A` studio obsidian, `#12151C` carbon-glass configurator HUD, `#E8EDF5` brushed titanium typography, `#E11D48` pulsing rear LED tailbar & caliper crimson, `#F59E0B` warm tungsten softbox rim, `#38BDF8` ice-white front DRL signature), architect 24+ modular TypeScript files: (1) **Sculpted 3D Electric Hypercar with Animated Dihedral Doors & Active Aero** — sleek low-slung procedural 3D hypercar body (`ExtrudeGeometry`/curved lofted fenders, sculpted glass teardrop canopy, visible minimalist illuminated cockpit steering yoke & HUD inside, vented rear diffuser, 4 detailed deep-dish forged alloy wheels with perforated brake discs & colored calipers), smooth **Animated Opening Dihedral Scissor Doors**, **Deploying Active Rear Wing**, and animated sweeping **Front DRL & Rear Full-Width Crimson LED Lightbars**; (2) **Architectural Linear-Softbox Turntable Studio** — glossy wet-slate rotating circular turntable surrounded by dramatic overhead linear LED lightbars, procedural studio PMREM environment reflections so clearcoat lacquer gleams realistically, and 3 Lighting Rigs (`Tungsten Drama`, `Ice Architectural`, `Cyber Sunset`); (3) **Real-Time Bespoke Configurator** — 6 Metallic Clearcoat Paints (`Liquid Silver`, `Obsidian Carbon`, `Crimson Corsa`, `Glacier White`, `British Emerald`, `Solar Copper`), 3 Forged Rim Styles, 4 Caliper Accents, `Scissor Doors`, `Active Wing`, `LED Welcome Sweep`, and `Turntable Spin`; (4) **5 Commercial Film Cameras & Automated 20s 6-Cut Launch Director Reel** — `Turntable Hero`, `Low Splitter Sweep`, `Cockpit HUD POV`, `Tailbar Macro`, and `Overhead Silhouette`; and (5) **Procedural Futuristic EV Torque-Sweep & Cinema Sub-Bass Audio + Shareable `#gift=` Spec Link, 2x Collector Spec Poster PNG & 20s 60fps Commercial `.webm` Export**!

- Audience: Automotive enthusiasts, 3D product designers, creative agencies, and brands showcasing flagship industrial hardware.
- Goal: Deliver an immediate 'Wait, this is a live interactive Three.js showroom?!' reaction—opening scissor doors, gleaming clearcoat reflections, sweeping LEDs, and one-click 20s commercial export.
- Tone: Razor-sharp automotive luxury: monolithic obsidian studio lighting, metallic clearcoat precision, futuristic acoustic torque, and understated confidence.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/showroom/ (carBodyBuilder.ts sculpted aerodynamic hypercar chassis, curved fenders, glass canopy, visible lit cockpit yoke, animated dihedral scissor doors & deploying active rear aero wing, wheelsAndLights.ts 3 forged rim styles, brake discs/calipers & animated sweeping DRL/tailbar LED shaders, studioHall.ts rotating brushed-slate turntable, overhead linear studio lightbars, procedural PMREM clearcoat environment & 3 lighting rigs, showroomEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 commercial ad cameras & 20s automated 6-cut film director), src/audio/ (evShowroomAudio.ts Web Audio futuristic electric torque sweep, hydraulic scissor-door actuator, LED welcome chime & deep commercial sub-bass pad + MediaStreamDestination), src/store/ (carStore.ts with #gift= spec share codec), src/exporters/ (exportCommercial.ts 20s 60fps Launch Ad WebM + 2x Spec Sheet Poster PNG), and src/components/ (ShowroomHeader.tsx, CarViewport.tsx, SpecConfiguratorRail.tsx, FilmDirectorDock.tsx, ExportModal.tsx).
  - Open immediately in 'Turntable Hero' under 'Tungsten Drama' showcasing the gleaming 'Liquid Silver' hypercar rotating slowly with glowing DRL/tailbar signatures and crisp `[MARQUE_NAME] [MODEL_CODE]` & `[HERO_STAT]` overlay.
  - Include a rich illustrated Canvas2D hypercar studio fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [MARQUE_NAME] — Hypercar marque name (default: "Aurelia"). Original invented electric hypercar brand
- [MODEL_CODE] — Model designation (default: "GT-01"). Model badge displayed in header & spec poster
- [HERO_STAT] — Headline performance stat (default: "1.9s · 0–100 KM/H"). Displayed subtly on showroom HUD & spec poster
- [OWNER_PLAQUE] — Commission plaque line (default: "Bespoke Atelier · Chassis 01"). Custom engraving on exported spec sheet
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-electric-hypercar-showroom-film in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-electric-hypercar-showroom-film?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-electric-hypercar-showroom-film · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
