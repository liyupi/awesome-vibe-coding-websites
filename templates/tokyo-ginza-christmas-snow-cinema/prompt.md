# Tokyo Ginza Christmas Snow Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-refined, jewel-like **Three.js 3D Tokyo Ginza Champagne-Gold Christmas Illumination & Snow Cinema Studio** ('[AVENUE_NAME]') displaying architectural holiday billboard '[BILLBOARD_GREETING]' from [SENDER_NAME] with keepsake note '[POSTCARD_NOTE]'. Palette captures the iconic minimalist elegance of Tokyo Marunouchi/Ginza winter nights (`#060912` crisp Tokyo winter night, `#101726` architectural obsidian glass HUD, `#F6D78B` signature champagne-gold tree illumination LEDs, `#FFECC4` warm glass boutique vitrines, `#F472B6` Sakura Winter Rose alternate illumination, `#93C5FD` Sapphire Crystal alternate & crisp ice reflections, `#F5F8FC` delicate snowdrift white), architect 24+ modular TypeScript files: (1) **Symmetrical Champagne-Gold Illuminated Tree Avenue** — 16 gracefully branched procedural 3D winter zelkova trees lining both sides of a glossy stone boulevard, each draped in dense instanced sparkling **Champagne-Gold Illumination LEDs** (1,800+ instances twinkling with gentle organic wave shimmer!), switchable live across `Champagne Gold` (default!), `Sakura Winter Rose`, and `Sapphire Crystal`; (2) **Architectural Luxury Glass Flagships, Crosswalk & Living Street** — crisp modernist glass-and-limestone boutique towers with procedural warmly lit display vitrines, a monumental glowing architectural billboard dynamically textured with `[BILLBOARD_GREETING]`, glossy snow-kissed white-striped Tokyo crosswalk catching golden reflections, 8 smoothly gliding dark luxury sedans/taxis with clean headlights & crimson LED taillights, strolling winter pedestrians holding translucent umbrellas, and 900+ luminous floating bokeh snowflakes; (3) **5 Serene Cinema Cameras & Automated 20s Director Reel** — `Boulevard Champagne Hero` (symmetrical golden light tunnel!), `Umbrella Stroll POV`, `Crosswalk Low Reflection`, `Flagship Glass Dolly`, and `Ginza Aerial Crane`; (4) **Minimalist Architectural Controls & Personalization (`#gift=`)** — switch 3 Illumination Palettes, adjust `Snowfall`, `Bokeh Glow`, `Street Tempo`, and customize `[BILLBOARD_GREETING]` / `[SENDER_NAME]` / `[POSTCARD_NOTE]` live with `#gift=` share link; and (5) **Procedural Japanese Winter City-Pop Rhodes & Chimes Audio + 20s 60fps `.webm` Film & Minimalist Tokyo Postcard PNG Export**!

- Audience: Aesthetic film lovers, designers, Asian & global holiday audiences, and gift senders seeking ultra-chic modern winter elegance.
- Goal: Deliver an immediate 'walking down Tokyo Marunouchi in December snow' spell—symmetrical tunnels of glowing champagne-gold trees, glossy reflections, and dreamy winter Rhodes chords.
- Tone: Minimalist Japanese winter luxury: shimmering champagne gold, architectural glass purity, serene wet reflections, and warm nocturnal romance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/ginza/ (illuminationTrees.ts 16 branched 3D zelkova trees wrapped in 1,800+ instanced champagne-gold/rose/sapphire LEDs with wave shimmer, glassFlagships.ts minimalist architectural glass boutiques with procedural luxury vitrines & live `[BILLBOARD_GREETING]` glowing sign, boulevardAndCrosswalk.ts reflective wet-stone avenue, crisp white pedestrian scramble crosswalk, illuminated benches & street sculptures, streetLife.ts sleek gliding sedans/taxis with glowing tailbars + strolling umbrella pedestrians + 900+ luminous snowflakes & bokeh orbs, ginzaEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 cinema cameras & 20s automated director reel), src/audio/ (tokyoRhodesAudio.ts procedural Web Audio lush Rhodes major-7th winter progression, crystal bell chimes, soft snow hush & gentle chime feedback + MediaStreamDestination), src/store/ (ginzaStore.ts with #gift= encode/decode), src/exporters/ (exportGinzaFilm.ts 20s 60fps Cinema WebM + 2x Editorial Tokyo Postcard PNG), and src/components/ (GinzaHeader.tsx, GinzaViewport.tsx, IlluminationDock.tsx, BillboardGiftDrawer.tsx, ExportModal.tsx).
  - Open immediately in 'Boulevard Champagne Hero' looking straight down the symmetrical glowing tunnel of champagne-gold LED trees, glossy illuminated crosswalk, sleek sedans, and glowing `[BILLBOARD_GREETING]`.
  - Include a rich Canvas2D illustrated Tokyo illumination fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 cameras, all 3 illumination palettes, custom billboard text, #gift= share link, and export modal.

## Variables
- [AVENUE_NAME] — Tokyo boulevard title (default: "Hikari Dori Ginza"). Invented Tokyo winter illumination avenue
- [BILLBOARD_GREETING] — Architectural billboard (default: "MERRY CHRISTMAS · YUMI"). Glowing luxury billboard rendered along the 3D boulevard
- [SENDER_NAME] — Postcard signature (default: "Haruto"). Signed on the minimalist Tokyo winter postcard
- [POSTCARD_NOTE] — Winter greeting note (default: "May champagne lights and quiet snowfall brighten your winter."). Printed on exported keepsake postcards
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tokyo-ginza-christmas-snow-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/tokyo-ginza-christmas-snow-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tokyo-ginza-christmas-snow-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
