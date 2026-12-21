# 3D Heirloom Christmas Diorama Dome

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an exquisite, museum-grade **Three.js 3D Heirloom Glass Cloche Christmas Diorama Dome & Shake Studio** ('[ATELIER_NAME]') engraved for [RECIPIENT_NAME] from [SENDER_NAME] with brass plaque motto '[PLAQUE_MOTTO]'. Styled like a darkened luxury curio cabinet (`#0B090E` cabinet midnight, `#19141E` dark-velvet HUD panels, `#5C3824` hand-turned walnut pedestal, `#E6BD63` brushed heirloom brass ring & engraved nameplate, `#FFF2CE` warm miniature cottage/lighthouse lamp glow, `#E8F5FF` glistening refractive glass cloche dome), architect 24+ modular TypeScript files: (1) **Tall Refractive Glass Cloche Bell-Jar & Custom Engraved Walnut-Brass Pedestal** — gracefully arched glass bell-jar (`MeshPhysicalMaterial` with clearcoat, subtle Fresnel specular rim & delicate base lip) resting on a turned wooden base featuring 4 switchable Pedestal Finishes (`Dark Walnut`, `Ebonized Oak`, `Nordic Birch`, `Burgundy Lacquer`) and a gleaming curved front brass plaque dynamically textured with `FOR [RECIPIENT_NAME] · [PLAQUE_MOTTO]`; (2) **4 Intricately Sculpted Switchable Miniature Winter Worlds** — `01 · Alpine Starlight Chapel` (steep snowy church spire, stained-glass glowing rose window, frosted pines & glowing streetlamps), `02 · Winter Harbor Lighthouse` (red-and-white stone lighthouse with rotating golden beam cone, icy rocks & cozy keeper cottage), `03 · Midnight Toy Shoppe` (warm arched Victorian bow-window displaying miniature toys beside a lit corner Christmas tree), and `04 · Reindeer Aurora Clearing` (sculpted stag & fawn beside a glowing frozen pond beneath shimmering emerald micro-aurora mist!); (3) **Physical Grab-and-Shake Fluid Vortex Snow & 24K Glitter Engine** — rapid pointer flicks OR pressing `Shake Dome!` tilts the whole cloche realistically on damped spring physics while imparting rotational vortex drag to **1,500 suspended snowflakes & gold-leaf glitter motes** strictly bounded inside the glass cylinder+hemisphere volume before slowly drifting down to settle; (4) **Music-Box Celesta & Delicate Glass-Shake Chime Web Audio** — soft glass swirl shimmer synced to shake turbulence + 3 nostalgic music-box celesta lullabies; and (5) **Shareable Bespoke Dome `#gift=` Link, 2x Collector Box Card PNG & 20s Shake-Reveal `.webm` Export**!

- Audience: Collectors, interior-design lovers, gift senders, and anyone charmed by intricate miniature worlds under glass.
- Goal: Make visitors instantly want to shake the glass dome, switch all 4 miniature worlds, zoom in on the rotating lighthouse beam and chapel stained glass, and engrave one for someone they love.
- Tone: Heirloom curio wonder: glossy gallery glass reflections, warm miniature tungsten glow, turned walnut craft, and soothing snow swirl.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/dome/ (clocheBuilder.ts tall arched refractive glass bell-jar, turned wooden pedestal with 4 wood finishes & dynamic curved engraved brass nameplate, worldChapel.ts snowy alpine chapel + stained glass + pines, worldLighthouse.ts winter lighthouse + rotating volumetric light beam + frozen waves, worldToyShop.ts glowing Victorian bay-window toy shoppe + street tree, worldReindeer.ts sculpted winter stag & fawn + frozen spring + micro-aurora mist, vortexSnow.ts 1,500 bounded fluid-vortex snow & 24K gold-glitter physics inside cloche volume, domeEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, damped shake-tilt kinematics & 3 studio lighting moods), src/audio/ (clocheAudio.ts Web Audio celesta music-box melodies + turbulence-reactive crystal snow-swirl shimmer + MediaStreamDestination), src/store/ (domeStore.ts with #gift= encode/decode), src/exporters/ (exportDome.ts 20s Shake-Reveal WebM + 2x Collector Card PNG), and src/components/ (DomeHeader.tsx, ClocheViewport.tsx, WorldAndShakeDock.tsx, PlaqueDrawer.tsx, ExportModal.tsx).
  - Open immediately on 'Alpine Starlight Chapel' gently swirling with fresh snow & gold flecks inside the gleaming glass cloche above the engraved brass plaque, with prominent 'Shake Dome!' & 4 Miniature World switcher pills.
  - Include a rich Canvas2D illustrated cloche fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [ATELIER_NAME] — Curio atelier brand (default: "Maison Cloche"). Invented luxury glass dome house
- [RECIPIENT_NAME] — Engraved nameplate recipient (default: "Nora"). Engraved on the curved brass pedestal plaque
- [SENDER_NAME] — Gift card signature (default: "Daniel"). Signed on the collector gift card
- [PLAQUE_MOTTO] — Brass plaque engraving (default: "WINTER LIGHT FOREVER"). Short timeless motto engraved on the front brass plaque
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-heirloom-christmas-diorama-dome in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-heirloom-christmas-diorama-dome?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-heirloom-christmas-diorama-dome · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
