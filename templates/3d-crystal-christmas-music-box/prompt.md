# 3D Crystal Christmas Music Box

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a dazzling, jewel-like **Three.js 3D Crystal & Clockwork Brass Christmas Music Box** by [ATELIER_NAME] engraved for [RECIPIENT_NAME] from [SENDER_NAME] ('[ENGRAVING_LINE]'). Styled like a Swiss horological jewelry showcase (`#090C14` midnight sapphire velvet, `#121724` dark anodized bezel panels, `#E6C27A` polished champagne brass, `#A8D4FF` cut-crystal prismatic refraction highlights, `#F5F2EB` warm ivory serif copy, `#C43A4A` velvet ribbon accent), engineer an unforgettable mechanical audio-visual instrument: (1) **Detailed Procedural Three.js 3D Music Box Assembly** — beveled transparent crystal housing (`MeshPhysicalMaterial` transmission/clearcoat/prismatic rim) with an interactive **Hinged Crystal Lid** (Open / Half-Open / Closed acoustic resonance!), engraved inner brass plaque displaying `For [RECIPIENT_NAME] — [ENGRAVING_LINE]`, spinning 3D gilded-porcelain **Winter Carousel** (sculpted prancing reindeer, crystal snowflake & miniature pine circling atop a mirror plinth), visible **18-Tooth Steel Comb & Pinned Brass Drum** where tiny brass pins pass under individual comb teeth causing each plucked tooth to physically vibrate & emit a rising golden light spark, meshing brass escapement gears + spinning air-brake fly governor, and an interactive **Turnable Brass Winding Key** on the side; (2) **Winding Physics + True 1:1 Synchronized Web Audio Chime Engine** — click/drag the brass key (or click `Wind Key`) to wind mainspring tension (`0% → 100%`) with crisp mechanical ratchet clicks; when playing, the drum rotates smoothly, plucking a shimmering FM/harmonic Web Audio **Swiss Music Box Chime** (bright metallic tine attack + warm mahogany box resonance, subtly muffled when lid closes!), driving 5 curated holiday melodies (`Silent Starlight`, `Sugar Plum Waltz`, `Alpine Sleigh Chime`, `Solstice Lullaby`, `Cathedral Bells`) + toggleable `Auto-Wind` loop; (3) **Interactive Pin-Roll Melody Composer** — open a sleek floating 16-step × 12-note pentatonic/major **Brass Cylinder Pin Editor** where senders click to place/remove brass pins on the drum and immediately see & hear their personal melody plucked in 3D!; (4) **4 Crystal Editions, Camera Presets & `#gift=` Share Link** — switch between `Sapphire & Champagne Brass`, `Ruby Velvet & Antique Gold`, `Glacier Frost & Silver`, and `Emerald & Rose Brass`; swap camera views (`Hero Showcase`, `Comb & Pins Macro`, `Carousel Close-Up`, `Top Engraving`); customize recipient/sender/engraving & copy a `#gift=` URL encoding custom melody + plaque; and (5) **Genuine Offline 60fps Synced-Audio WebM Film & 2x Keepsake PNG Export** — capture a 15-second cinematic orbit `.webm` with real Web Audio chimes + 2x high-DPI keepsake card PNG.

- Audience: Gift senders, design enthusiasts, musicians, and anyone seeking a mesmerizing interactive 3D Christmas keepsake with real musical soul.
- Goal: Create instant jaw-dropping wonder on the first frame—sparkling crystal, glowing brass clockwork, spinning carousel—then hook visitors with tactile key-winding, live tine plucking, and custom melody gifting.
- Tone: Horological jewelry luxury: luminous crystal caustics, brushed brass precision, intimate velvet darkness, and crystalline chime purity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into its own vendor chunk.
  - Bundle pure-Latin @fontsource/cinzel (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 18+ modular TypeScript files across src/scene/ (crystalBoxBuilder.ts procedural Three.js beveled crystal enclosure, hinged lid & brass plaque canvas texture, clockworkBuilder.ts 18-tooth steel comb with per-tine bend animation, pinned brass cylinder mesh, meshing toothed brass gears, air-brake governor & side winding key, carouselBuilder.ts sculpted 3D reindeer/snowflake/pine turntable + rising sparkle light notes + ambient falling snow/stardust, musicBoxController.ts Three.js PMREM environment lighting, OrbitControls, smooth camera presets, raycasted key/lid interaction & 60fps physics loop), src/audio/ (chimeSynth.ts metallic tine FM + body-resonance filter reacting to lid angle + mechanical ratchet click + 5 holiday pin-roll scores + MediaStreamDestination), src/store/ (boxStore.ts with #gift= URL base64url state & custom pin-roll persistence), src/exporters/ (exportMedia.ts 60fps WebM with audio + 2x Keepsake PNG), and src/components/ (TopBar.tsx, StageViewport.tsx, TransportAndWindDeck.tsx, PinRollComposer.tsx, GiftEngravingDrawer.tsx, ExportModal.tsx).
  - Open with the crystal lid gracefully angled open, spring pre-wound to 85%, brass drum & reindeer carousel softly rotating with sparkling golden note motes drifting upward, and the engraved '[ENGRAVING_LINE]' brass plaque clearly legible in warm studio rim lighting.
  - Provide a clean Canvas2D fallback if WebGL2 is disabled, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across winding key, switching melodies, toggling lid open/close, editing pin-roll notes, changing crystal editions, camera presets, #gift= share, and export modal.

## Variables
- [ATELIER_NAME] — Music box house name (default: "Maison Carillon"). Invented clockwork music box atelier
- [RECIPIENT_NAME] — Engraved recipient name (default: "Elise"). Name etched onto the inner brass plaque
- [SENDER_NAME] — Gift sender name (default: "Clara"). Sender signature beneath the plaque
- [ENGRAVING_LINE] — Engraved holiday wish (default: "Winter Light & Endless Music"). Short poetic line etched in brass
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-crystal-christmas-music-box in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-crystal-christmas-music-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-crystal-christmas-music-box · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
