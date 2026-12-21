# London Christmas Regent Bus Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a jaw-dropping, cinema-grade **Three.js 3D London Christmas Boulevard & Double-Decker Bus Simulation Studio** ('[ROUTE_TITLE]') featuring glowing bus LED headboard '[BUS_DESTINATION]' from [SENDER_NAME] with keepsake note '[TICKET_NOTE]'. Palette evokes glossy London West-End holiday cinema (`#070B14` Thames twilight navy, `#131B2B` heritage slate HUD, `#D21F2B` iconic London crimson double-decker & phone box, `#F7D174` luminous sweeping golden angel-wing light canopies, `#FFF3D1` warm shopfront & upper-deck window glow, `#8CC8FF` wet-tarmac rain-snow specular sheen), architect 24+ modular TypeScript files: (1) **Curved Georgian Limestone Avenue & 7 Monumental Golden Angel-Wing Light Canopies** — grand curving neoclassical facades with procedural illuminated department-store Christmas display windows, arched upper sashes, frosted rooftop cornices, iconic glowing red British telephone box, black iron lampposts, and 7 sweeping symmetrical **Glowing Golden Angel-Wing & Starlight Overhead Canopies** built from hundreds of instanced warm LED bulbs spanning the entire snowy avenue!; (2) **Hero Animated Red Double-Decker Christmas Bus & Glossy Black Cabs** — detailed two-story sculpted red London bus gliding smoothly along the curved wet-reflective tarmac with warm illuminated upper & lower interiors, silhouetted riders, evergreen bumper wreath, live dynamic Canvas2D glowing LED headboard (`[BUS_DESTINATION]`), bright volumetric headlights, twin red taillights, accompanied by 6 animated black London taxis casting shimmering street reflections through 900+ falling 3D snowflakes; (3) **5 Film-Grade Camera Rigs & Automated 20s Director Reel** — silky transitions across `Angel Canopy Hero Orbit`, `Upper-Deck Front-Row POV` (sitting right at the top front glass window gliding directly UNDER the towering golden angel light canopies!!), `Sidewalk Bus Tracking`, `Red Phone-Box Street View`, and `West-End Aerial Crane`; (4) **Live Conductor & Atmosphere Controls** — switch 3 London Winter Moods (`Twilight Rain-Snow`, `Frosty Midnight`, `Golden Boxing Dusk`), adjust `Bus Speed`, `Snowfall`, `Canopy Shimmer`, press `Ring Bus Bell` (authentic double-ding!), and customize `[BUS_DESTINATION]` / `[SENDER_NAME]` / `[TICKET_NOTE]` live into `#gift=` share links; and (5) **Procedural Big Ben Chimes & London Winter Jazz Audio + 20s 60fps `.webm` Film & Vintage Red Bus Ticket PNG Export**!

- Audience: Travel lovers, holiday film creators, luxury brands, and gift senders wanting an unmistakable London Christmas visual showpiece.
- Goal: Deliver instant goosebumps on first frame—sweeping golden angel wings suspended over a red double-decker bus gliding through snowy London lights, plus an unforgettable Upper-Deck POV ride.
- Tone: Iconic British winter cinema: glowing golden angel canopies, lacquered London crimson, wet-asphalt night reflections, and warm Westminster chimes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/london/ (avenueSpline.ts sweeping curved wet-reflective Georgian road & sidewalks, georgianFacades.ts neoclassical limestone buildings with procedural warm department-store holiday vitrines & red telephone box, angelCanopies.ts 7 luminous sweeping golden angel-wing overhead LED light arches, doubleDeckerBus.ts detailed red two-story Christmas bus with glowing interior, dynamic `[BUS_DESTINATION]` LED headboard, bumper wreath & headlights + animated black London cabs, londonWeather.ts 900+ falling 3D snowflakes & wet bokeh ground reflections, londonEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 5 cinema cameras including Upper-Deck Front-Row POV & automated 20s multi-shot director reel), src/audio/ (londonWinterAudio.ts procedural Web Audio Westminster Big Ben chimes, warm jazz brass/piano, double-ding conductor bell & gentle street snowfall + MediaStreamDestination), src/store/ (londonStore.ts with #gift= encode/decode), src/exporters/ (exportLondonFilm.ts 20s 60fps Cinema WebM + 2x Vintage London Bus Ticket PNG), and src/components/ (LondonHeader.tsx, LondonViewport.tsx, RouteDirectorDock.tsx, DestinationGiftDrawer.tsx, ExportModal.tsx).
  - Open immediately in 'Angel Canopy Hero Orbit' under 'Twilight Rain-Snow' showcasing the glowing golden angel-wing light arches curving over the red double-decker Christmas bus, gleaming wet road reflections, and illuminated `[BUS_DESTINATION]` LED.
  - Include a rich illustrated Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 5 cameras (especially Upper-Deck POV), lighting moods, bus bell, custom LED headboard, #gift= share link, and export modal.

## Variables
- [ROUTE_TITLE] — London holiday line (default: "West End Line 25"). Invented London winter bus route
- [BUS_DESTINATION] — Illuminated LED headboard (default: "MERRY CHRISTMAS · CHARLOTTE"). Glowing destination text on the 3D red double-decker bus
- [SENDER_NAME] — Ticket sender signature (default: "Oliver & Emma"). Signed on the vintage London holiday bus ticket
- [TICKET_NOTE] — Holiday ticket message (default: "Golden angel lights, snowy streets, and bright winter nights."). Printed on the keepsake red bus ticket
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/london-christmas-regent-bus-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/london-christmas-regent-bus-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/london-christmas-regent-bus-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
