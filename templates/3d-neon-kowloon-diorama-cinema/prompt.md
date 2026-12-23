# 3D Neon Kowloon Diorama Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a cinema-grade, deeply atmospheric **Three.js 3D Rain-Soaked Nocturnal Neon Kowloon Cityscape Diorama & Film Studio** ('[DISTRICT_NAME]') featuring customizable overhanging hero neon sign '[HERO_NEON_SIGN]', gliding tram route '[TRAM_ROUTE]', and film credit '[CINEMA_CREDIT]'. Palette evokes iconic nocturnal neon cinema (`#06080F` monsoon night sky, `#121521` dark wet slate HUD, `#FF2A6D` neon crimson tube glow, `#00F0B5` iconic Hong Kong jade-emerald neon, `#FFB800` warm noodle-stall tungsten & tram amber, `#05D9E8` wet-asphalt electric cyan bounce). Architect 24+ modular TypeScript files: (1) **Dense Architectural Tenement Canyon & 28+ Procedural Glowing Neon Signs** — stepped multi-story urban facades with recessed balconies, glowing apartment windows, metal AC cages, striped street awnings, glowing street-food stall with rising translucent steam plumes, and 28+ double-sided overhanging vertical/horizontal metal-framed neon signboards rendered with crisp high-contrast Canvas2D neon tube textures (including the live-editable `[HERO_NEON_SIGN]` centerpiece with realistic tube flicker!); (2) **Wet Mirror Street, Gliding Double-Decker Tram & Monsoon Rain** — rain-slicked reflective asphalt lane mirroring crimson/jade neon streaks, animated vintage double-decker illuminated tram with glowing destination board `[TRAM_ROUTE]` gliding down central tracks, 1,000+ instanced slanted rain streaks, and expanding puddle ripple rings; (3) **5 Cinema Cameras & 3 Color-Grade Palettes** — `Neon Alley Canyon`, `Tram Upper Deck POV`, `Wet Asphalt Low`, `Diorama Plinth View`, `Rooftop Rain Drone`; grades `Midnight Jade & Crimson`, `Amber Typhoon`, `Electric Cyan`; (4) **Procedural Rain, Distant Tram Bell & Nocturnal Lo-Fi Pad Web Audio** + live `Rain`, `Fog`, `Neon Flicker`, and `Edit Neon Sign` controls; and (5) **20s 60fps Nocturnal Neon Film `.webm` & 2x Cinema Poster PNG Export**!

- Audience: Filmmakers, 3D environment artists, cyberpunk/cinematic aesthetics fans, and visual storytellers.
- Goal: Hit viewers with an unforgettable rain-soaked canopy of glowing crimson, jade, and amber overhanging neon signs reflecting off wet asphalt on frame 1.
- Tone: Poetic nocturnal neon cinema: lush rain reflections, buzzing neon tubes, rising street steam, and meditative night ambiance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular files across src/kowloon/ (tenementBlocks.ts stepped high-rises with lit window textures, AC cages & street stalls, neonSignFactory.ts 28+ glowing Canvas2D overhanging neon signboards + live editable `[HERO_NEON_SIGN]` + realistic tube flicker, tramAndStreet.ts double-decker lit tram + wet mirror-reflection asphalt road + puddle ripples, rainAndSteam.ts 1,000+ instanced slanted raindrops + rising stall steam + alley fog, dioramaEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 cinema cameras, 3 color grades & 20s director reel), src/audio/ (nightRainAudio.ts filtered pink-noise steady rain, distant metallic tram ding & nocturnal synth chords + MediaStreamDestination), src/exporters/ (exportNeonFilm.ts 20s 60fps WebM + 2x Poster PNG), and src/components/ (CinemaHeader.tsx, NeonViewport.tsx, DirectorControls.tsx, NeonSignDrawer.tsx).
  - Open immediately in 'Neon Alley Canyon' under 'Midnight Jade & Crimson' framing layered glowing crimson/jade/amber overhanging signs, gliding lit tram, and wet neon asphalt reflections.
  - Include an illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [DISTRICT_NAME] — Nocturnal district title (default: "Jade Alley 19"). Invented neon cityscape title
- [HERO_NEON_SIGN] — Centerpiece neon sign (default: "金龍夜茶 · JADE TEA"). Custom text rendered on the glowing centerpiece sign
- [TRAM_ROUTE] — Tram destination marquee (default: "04 · HARBOR LOOP"). Glowing destination text on the double-decker tram
- [CINEMA_CREDIT] — Film studio credit (default: "Atelier Neon"). Credit line printed on exported cinema posters
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-neon-kowloon-diorama-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-neon-kowloon-diorama-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-neon-kowloon-diorama-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
