# 3D Symphony Concert Hall Acoustics

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous, deeply musical **Three.js 3D Vineyard Symphony Concert Hall & Multi-Stem Acoustic Studio** for '[HALL_NAME]' hosting '[ORCHESTRA_NAME]' performing '[PROGRAM_WORK]' under '[CONDUCTOR_NAME]'. Palette celebrates warm golden concert-hall timber and velvet grandeur (`#120D0A` rich walnut shadow, `#211711` warm mahogany HUD, `#D9A15B` honeyed birch acoustic canopies & organ pipes, `#8F1D2C` plush velvet balcony seating, `#FFE7B8` warm stage-stand incandescence, `#5EEAD4` subtle toggleable 3D acoustic soundwave contour). Architect 24+ modular TypeScript files: (1) **Grand Vineyard Concert Hall 3D Architecture** — curving terraced balconies with crimson velvet rows, sculpted floating honey-birch acoustic cloud reflectors overhead, monumental gleaming golden pipe organ array spanning the rear wall, maple orchestra stage with conductor podium, music stands with warm glowing lamps, and stylized glowing geometric section clusters for **Strings**, **Woodwinds**, **Brass**, and **Timpani/Harp**; (2) **Live Multi-Stem Web Audio Symphony Synthesizer** — 3 selectable original classical movements (`Adagio in D Minor`, `Allegro Vivace`, `Nocturne Pastoral`) with real harmonic voices (warm detuned sawtooth/filtered strings, hollow clarinet/flute woodwinds, rich brass swells, resonant pitched timpani) + real-time **Seat Acoustics Filter** changing direct/reverb wet-dry mix and EQ when moving from `Conductor Podium` -> `Front Stalls` -> `Royal Balcony`!; (3) **Interactive 4-Section Stem Mixer & 3D Acoustic Wave Visualizer** — click any orchestra section in 3D or in the bottom mixer to Solo/Mute and watch its stage lights brighten and translucent 3D soundwave rings expand toward the birch acoustic ceiling; (4) **5 Hall Cameras + Tempo (`70–140 BPM`) + Acoustic Rays Toggle**; and (5) **15s Concert Hall Film `.webm` & 2x Program Poster PNG Export**!

- Audience: Music lovers, audio engineers, architectural acoustic designers, and creative developers.
- Goal: Make the first screen glow with golden vineyard-hall timber grandeur, pipe organ pipes, warm stage lights, and animated orchestral pulse.
- Tone: Grand European philharmonic warmth: sculpted honeyed timber, deep velvet crimson, glowing stage lamps, and lush resonant harmonies.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/hall/ (vineyardHall.ts curved timber balconies, crimson velvet seating tiers & warm lighting, acousticCanopy.ts suspended sculptural birch reflectors & golden rear pipe organ facade, orchestraStage.ts maple stage, podium, glowing music stands & 4 interactive instrument sections, soundwaves3D.ts translucent acoustic wave rings & reflection ray lines, hallEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls & 5 seat cameras), src/audio/ (symphonyAudio.ts 3-movement 4-stem classical synthesizer + synthetic hall impulse reverb scaled by seat distance + MediaStreamDestination), src/exporters/ (exportConcert.ts 15s WebM + 2x Program Poster PNG), and src/components/ (HallHeader.tsx, HallViewport.tsx, OrchestraMixerDock.tsx, ProgramModal.tsx).
  - Open immediately in 'Grand Vineyard Hero' overlooking the illuminated golden pipe organ, sculpted birch canopy clouds, velvet seating tiers, and glowing orchestra stage with subtle pulsing light energy.
  - Include an illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [HALL_NAME] — Concert hall name (default: "Aurelia Hall"). Invented symphony concert hall
- [ORCHESTRA_NAME] — Orchestra name (default: "Aurelia Philharmonic"). Invented resident symphony orchestra
- [PROGRAM_WORK] — Featured symphony work (default: "Nocturne & Adagio in D Minor"). Musical program title
- [CONDUCTOR_NAME] — Conductor credit (default: "Maestro Clara Moreau"). Fictional conductor name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-symphony-concert-hall-acoustics in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-symphony-concert-hall-acoustics?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-symphony-concert-hall-acoustics · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
