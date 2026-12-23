# 3D Skeleton Perpetual Watch Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a museum-grade **Three.js 3D Haute-Horlogerie Skeletonized Perpetual Tourbillon Watch & Exploded Caliber Lab** for '[MAISON_NAME]' showcasing '[WATCH_MODEL]' ('[CALIBER_CODE]') engraved '[ENGRAVING_TEXT]'. Palette evokes Geneva watchmaker luxury (`#0A0B0E` velvet obsidian studio, `#15171E` dark brushed HUD, `#D4A76A` warm 18K rose-gold & brass gearwork, `#C81D4E` synthetic ruby bearings, `#2D5DA1` heat-blued steel screws & hands, `#F3EFE6` crisp ivory serif labels). Architect 24+ modular TypeScript files: (1) **Precision 3D Mechanical Watch & Meshing Gear Train** — sculpted round case with brushed flanks, stepped bezel, fluted crown, curved lugs, sapphire crystal dome, openworked bridges with Geneva stripes texture, **12+ procedurally toothed brass/steel gear wheels rotating at mathematically locked gear ratios**, live rotating **60-second flying tourbillon cage** with oscillating 4Hz balance wheel & spiral hairspring, synthetic ruby jewel bearings, heat-blued Breguet-style hands, moonphase disc, and exhibition sapphire caseback displaying `[ENGRAVING_TEXT]`; (2) **Smooth Z-Axis Exploded Cutaway (`0%–100%`)** — separates crystal, hands, dial ring, upper bridges, gear train, tourbillon assembly, mainplate, and caseback cleanly along the axis with optional callout pins; (3) **4 Precious Case Alloys & 5 Macro Horology Cameras** — `18K Rose Gold`, `Brushed Titanium`, `Platinum & Blued`, `Obsidian Ceramic`; cameras `Dial Hero`, `Tourbillon Macro`, `Exploded Axonometric`, `Caseback Caliber`, `Crown Profile`; (4) **Live Power Reserve, Time Warp (`1x / 60x / 600x`) & 28,800 vph Escapement Web Audio** — click `Wind Crown` to spin the crown and refill the 72h power reserve gauge with audible ratchet clicks; and (5) **15s Caliber Cinema `.webm` & 2x Macro Studio PNG Export**!

- Audience: Luxury brands, 3D industrial designers, watch collectors, and creative developers benchmarking precision WebGL mechanical modeling.
- Goal: Deliver breathtaking metallic PBR reflections and genuinely meshing tourbillon gear geometry right on the first frame.
- Tone: Swiss haute horlogerie: dark velvet luxury, gleaming rose-gold brass gears, crimson rubies, and surgical mechanical precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/horology/ (gearGeometry.ts true involute-toothed extruded gear & spoke generator, tourbillonCage.ts rotating cage + oscillating balance wheel + hairspring + ruby bearings, watchCase.ts case/bezel/lugs/crown/sapphire crystal/strap/caseback engraving, studioEnv.ts procedural PMREM high-contrast watchmaker softbox environment map for gleaming metallic PBR, caliberEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 0-100% exploded Z-stack & 5 macro cameras), src/audio/ (escapementAudio.ts 28,800 vph tick-tock & crown winding ratchet Web Audio), src/exporters/ (exportHorology.ts 15s WebM + 2x Macro PNG), and src/components/ (HorologyHeader.tsx, CaliberViewport.tsx, AssemblyDock.tsx, SpecDrawer.tsx).
  - Use a procedural PMREM studio softbox environment so every gold/steel bevel gleams authentically on load; open in 'Dial Hero' angled slightly in 3/4 macro perspective showing the spinning tourbillon and meshing brass gear train.
  - Include an illustrated Canvas2D fallback if WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [MAISON_NAME] — Watchmaker maison (default: "Maison Valmont"). Invented luxury horology house
- [CALIBER_CODE] — Caliber identifier (default: "CAL. VM-904"). Engraved movement reference number
- [WATCH_MODEL] — Timepiece model name (default: "Tourbillon Squelette"). Collection name on header and spec sheet
- [ENGRAVING_TEXT] — Caseback engraving (default: "GENEVE · 34 JEWELS"). Engraved text rendered on the exhibition rotor/bridge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-skeleton-perpetual-watch-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-skeleton-perpetual-watch-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-skeleton-perpetual-watch-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
