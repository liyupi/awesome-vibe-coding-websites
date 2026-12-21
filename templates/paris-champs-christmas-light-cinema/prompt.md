# Paris Champs Christmas Light Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a cinema-grade, deeply romantic **Three.js 3D Snowy Paris Christmas Illumination Boulevard & Film Studio** ('[AVENUE_NAME]') displaying glowing grand banner '[AVENUE_GREETING]' from [SENDER_NAME] with keepsake note '[CARD_WISH]'. Palette evokes classic Parisian winter romance (`#080A14` Seine twilight navy, `#161826` Haussmann slate HUD, `#C81E3A` iconic Champs crimson illumination, `#F6D27C` warm champagne limestone & gold cascade LEDs, `#FFF4DC` bistro & patisserie window glow, `#8FC4FF` wet cobblestone reflection frost), architect 24+ modular TypeScript files: (1) **Grand Symmetrical Haussmann Boulevard & Monumental Floodlit Triumphal Arch** — ornate neoclassical limestone facades with mansard roofs, wrought-iron balconies, glowing patisserie & boutique holiday display vitrines, red velvet café awnings, vintage Wallace-inspired streetlamps, and a monumental sculpted floodlit limestone Triumphal Arch anchoring the vanishing point; (2) **18 Illuminated Crimson-and-Gold Tree Canopies & Living Street** — 1,800+ instanced sparkling LED cascade lights wrapped across 18 winter trees (`Crimson & Gold`, `Champagne Lumiere`, `Midnight Sapphire`), glossy wet-cobblestone boulevard carrying 8 animated vintage European sedans with warm golden headlights & ruby taillights reflecting off the road, strolling Parisian pedestrians, glowing overhead `[AVENUE_GREETING]` arch banner, and 900+ falling 3D snowflakes; (3) **5 Film-Grade Camera Rigs & Automated 20s Director Reel** — `Boulevard Triumphal Hero`, `Bistro Terrace POV` (peeking past warm glowing café candle tables straight down the snowy lit avenue!), `Classic Sedan Cruise`, `Patisserie Vitrine Dolly`, and `Haussmann Aerial Drone`; (4) **Procedural French Holiday Musette Accordion & Chanson Piano Web Audio** + live `Snowfall`, `Canopy Sparkle`, `Traffic Tempo`, and `#gift=` personalized banner; and (5) **20s 60fps Parisian Winter Cinema `.webm` & 2x Vintage Paris Postcard PNG Export**!

- Audience: Travel romantics, film creators, luxury brands, and gift senders wanting a breathtaking snowy Parisian Christmas cinema experience.
- Goal: Transport viewers straight onto snowy Paris cobblestones looking down a glowing ruby-and-gold tree tunnel toward the illuminated triumphal arch.
- Tone: Parisian haute-couture winter romance: warm limestone glow, velvety crimson lights, wet cobblestone reflections, and nostalgic accordion chords.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/paris/ (haussmannAvenue.ts limestone facades, mansard roofs, café awnings, patisserie vitrines & wet cobblestone boulevard, triumphalArch.ts monumental floodlit limestone triumphal arch with carved frieze reliefs, champsTrees.ts 18 trees with 1,800+ instanced LED lights across 3 palettes, parisTraffic.ts vintage sedans with headlight/taillight reflections + strolling winter pedestrians + 900+ snowflakes + live `[AVENUE_GREETING]` banner, parisEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 cinema cameras & 20s automated director reel), src/audio/ (chansonAudio.ts Web Audio French musette accordion, warm chanson piano & distant bells + MediaStreamDestination), src/store/ (parisStore.ts with #gift= encode/decode), src/exporters/ (exportParisFilm.ts 20s 60fps Cinema WebM + 2x Parisian Postcard PNG), and src/components/ (ParisHeader.tsx, ParisViewport.tsx, DirectorDock.tsx, BannerGiftDrawer.tsx, ExportModal.tsx).
  - Open immediately in 'Boulevard Triumphal Hero' under 'Crimson & Gold' framing the luminous symmetrical tree canopy leading straight to the glowing Triumphal Arch.
  - Include a rich illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [AVENUE_NAME] — Parisian avenue title (default: "Avenue Lumiere"). Invented Parisian winter boulevard
- [AVENUE_GREETING] — Illuminated street banner (default: "JOYEUX NOEL · CAMILLE"). Glowing banner rendered above the Parisian boulevard
- [SENDER_NAME] — Postcard signature (default: "Lucas & Claire"). Signed on the keepsake Paris holiday postcard
- [CARD_WISH] — Holiday postcard wish (default: "Golden boulevards, quiet snow, and unforgettable winter evenings."). Printed on exported postcards
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/paris-champs-christmas-light-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/paris-champs-christmas-light-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/paris-champs-christmas-light-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
