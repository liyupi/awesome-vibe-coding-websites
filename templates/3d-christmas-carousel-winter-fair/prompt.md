# 3D Christmas Carousel Winter Fair

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a luminous, joy-filled **Three.js 3D Victorian Musical Christmas Carousel & Winter Fairground Studio** ('[FAIR_NAME]') issuing a Golden Ride Ticket to [RIDER_NAME] from [SENDER_NAME] with wish '[TICKET_WISH]'. Palette evokes warm illuminated winter fairground nostalgia (`#080B16` winter fairground twilight, `#191322` velvet ticket-booth HUD, `#B91C2E` scalloped canopy crimson, `#F6EBD4` cream tent panels & painted stallions, `#F3C45A` chasing Edison bulbs & twisted brass poles, `#1F5E45` holiday evergreen garlands, `#EBF4FF` fresh plaza snow), architect 24+ modular TypeScript files: (1) **Ornate Two-Tier Victorian Carousel Pavilion & 160+ Chasing Edison Bulbs** — octagonal gilded valance cornice with warm lit holiday frieze panels, scalloped crimson-and-cream pitched roof crowned by a glowing golden star finial, mirrored facet center column reflecting warm fairy light, turned oak platform deck, and 160+ instanced Edison marquee bulbs driven by 4 live chase modes (`Marquee Chase`, `Twinkle`, `Golden Wave`, `Steady Warm`); (2) **12 Sculpted Animated Reindeer, Prancing Stallions & Velvet Sleighs** — recognizable articulated procedural 3D wooden horses (arched neck, flowing mane, painted gilded saddle), antlered holiday reindeer with crimson ribbons, and 2 double-seat crimson sleigh chariots smoothly bobbing in staggered harmonic sine waves along vertical brass poles; (3) **Snowy Fairground Plaza & 4 Magical Cameras (Including `Reindeer Rider POV`!)** — surrounded by frosted pines, a cozy lit Golden Ticket Kiosk, glowing lanterns, and 700+ falling snowflakes; switch smoothly across `Fairground Hero Orbit`, **`Reindeer Rider POV`** (mounted right behind a bobbing gilded reindeer looking out over the spinning snowy fairground!), `Canopy Marquee Close-Up`, and `Starlight Overhead`; (4) **Live Fairground Operator Dock & Procedural Calliope Organ Audio** — adjust `Spin Speed` (`0–2x`), `Light Chase`, `Snowfall`, `Melody` (`Winter Waltz`, `Reindeer Polka`, `Starlight Lullaby`), synthesized in warm authentic **Web Audio Steam-Calliope Organ pipes, brass glockenspiel & sleigh bells**; and (5) **Perforated Golden Ride Ticket (`#gift=`), 2x Ticket PNG & 20s Fairground `.webm` Film Export**!

- Audience: Families, nostalgia enthusiasts, theme-art fans, and holiday gift senders craving pure joy and warm golden illumination.
- Goal: Spark instant childlike wonder—watching 160 warm bulbs chase around a spinning crimson-and-gold carousel in falling snow, then hopping right onto a bobbing reindeer for a ride.
- Tone: Joyful vintage fairground warmth: glowing Edison marquee gold, lacquered crimson velvet, cheerful calliope pipe waltzes, and swirling twilight snow.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/fraunces (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/fair/ (pavilionBuilder.ts scalloped crimson-cream roof, gilded frieze cornice, mirrored central column, oak turntable & brass rails, edisonBulbs.ts 160+ instanced glowing marquee bulbs with 4 animated chase algorithms, carouselSteeds.ts sculpted procedural 3D prancing horses, antlered reindeer & velvet sleigh chariots mounted on brass poles with staggered harmonic bobbing, winterPlaza.ts snowy fairground ground, frosted spruces, ticket kiosk, warm lanterns & 700+ snowflakes, carouselEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 4 cameras including live moving Reindeer Rider POV & 20s automated director reel), src/audio/ (calliopeAudio.ts Web Audio steam-calliope pipe organ with gentle vibrato, glockenspiel & sleigh bells playing 3 original festive melodies + MediaStreamDestination), src/store/ (fairStore.ts with #gift= encode/decode), src/exporters/ (exportFairFilm.ts 20s Fairground WebM + 2x Perforated Golden Ride Ticket PNG), and src/components/ (FairHeader.tsx, CarouselViewport.tsx, OperatorDock.tsx, RideTicketModal.tsx, ExportModal.tsx).
  - Open immediately in 'Fairground Hero Orbit' with the carousel joyfully spinning, 160 Edison bulbs chasing warm gold across the snowy plaza, and an inviting 'Hop On · Reindeer POV' button.
  - Include a rich illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 4 cameras (including Reindeer Rider POV), all 4 light chase patterns, spin speed, Golden Ride Ticket customization & #gift= URL, and export modal.

## Variables
- [FAIR_NAME] — Winter fairground title (default: "Grand Winter Fair"). Invented historic holiday fairground
- [RIDER_NAME] — Golden ticket rider (default: "Sophie"). Guest name printed on the Golden Ride Ticket
- [SENDER_NAME] — Ticket giver signature (default: "Dad & Mom"). Signed on the keepsake carousel ticket
- [TICKET_WISH] — Golden ticket wish (default: "May every season spin with wonder, laughter, and warm lights."). Printed on the perforated Golden Ride Ticket
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-christmas-carousel-winter-fair in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-christmas-carousel-winter-fair?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-christmas-carousel-winter-fair · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
