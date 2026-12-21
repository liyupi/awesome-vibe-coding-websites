# 3D Christmas Champagne Gala Invite

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a dazzling, Gatsby-meets-winter-couture **Three.js 3D Art Deco Christmas Eve Champagne Ballroom & VIP Gala Invitation Studio** ('[GALA_NAME]') welcoming honored guest [GUEST_NAME] from hosts [HOST_NAME] with dress code '[DRESS_CODE]'. Styled in opulent obsidian, brushed gold, and crystal champagne (`#08070B` lacquered obsidian ballroom, `#15121B` Deco velvet HUD cards, `#E6C26B` burnished 24K Art Deco sunburst gold, `#FBE9B7` sparkling champagne amber, `#F6F2E9` ivory invitation stock, `#1D4D3E` emerald evergreen accent, `#C83E59` couture rose-champagne tint), engineer 22+ modular TypeScript files: (1) **Art Deco Obsidian & Gold Penthouse Ballroom** — geometric sunburst brass-inlaid marble floor, tall arched iron-mullion windows revealing a snowing midnight skyline with subtle twinkling distant lights, monumental tiered **Rotating Crystal Holiday Chandelier** casting warm golden caustics, white-and-gold frosted indoor spruce urns, gilded Art Deco columns, and a spinning vintage brass tabletop phonograph; (2) **Interactive 3D Champagne Cork-Pop & 4-Tier Crystal Coupe Tower** — a sculptural green-and-gold foil champagne bottle poised beside a gleaming 4-tier pyramid of 20 translucent glass coupe goblets (`MeshPhysicalMaterial` / glass Fresnel specular): click the bottle or press `Pop & Pour Toast!` to fire the cork upward on a physics arc with a burst of golden foam mist, tilt the bottle into an animated liquid-gold cascading pour filling tiers 1 through 4 in sequence, spawn 500+ sparkling rising effervescent golden bubbles + slow falling gold-foil confetti, and enable `Clink Glasses` micro-interaction!; (3) **4 Glamorous Cameras & Ballroom Moods** — silky transitions across `Ballroom Hero Orbit`, `Coupe Tower Close-Up`, `Chandelier Vista`, and `Snowy Window Lounge`, plus 3 Luxury Moods (`Midnight Gold`, `Velvet Emerald`, `Champagne Rose`) and `Snowfall Outside` slider; (4) **Procedural 1920s Holiday Swing Phonograph & Toast Foley** — rich Web Audio vintage swing piano comping, warm walking upright bass, gentle brushed ride/snare, crisp realistic **champagne cork pop (`thwop!`)**, fizzy effervescent pour hiss, and resonant crystal glass clink!; and (5) **Embossed Art Deco VIP Gala Invitation (`#gift=`), 2x Invitation PNG & 20s Cork-Pop Toast `.webm` Export** — open an intricately framed geometric Art Deco Gold-Foil VIP Invitation (`[GALA_NAME]`, `Cordially Invites [GUEST_NAME]`, `Hosted by [HOST_NAME]`, `[DRESS_CODE]`, interactive wax-gold `Accept with Delight` RSVP stamp!), customize & copy `#gift=` link, export print-ready 2x Gold-Foil VIP Invitation PNG, or record a 20s 60fps Cork-Pop Toast `.webm` celebration video!

- Audience: Event hosts, luxury brands, couples, party planners, and gift senders wanting a glamorous, high-conversion Art Deco Christmas Eve invitation & celebration piece.
- Goal: Deliver instant 'black-tie winter magic'—gleaming crystal coupe tower, tactile cork pop, sparkling bubbles, warm swing jazz, and a frame-worthy gold-foil VIP invite.
- Tone: Glamorous 1920s winter haute couture: deep lacquered obsidian, geometric sunburst gold, effervescent champagne sparkle, and effortless elegance.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cinzel (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 22+ modular TypeScript files across src/ballroom/ (artDecoHall.ts geometric sunburst floor, tall arched snow-view skyline windows, gilded columns & frosted white-gold Christmas urns, crystalChandelier.ts multi-tier rotating crystal chandelier with warm light points, champagneTower.ts 4-tier pyramid of 20 crystal coupes with animated amber fill levels + gilded champagne bottle + physics cork launch + liquid pour ribbon, galaParticles.ts 500+ effervescent golden bubbles, gold-foil confetti & exterior window snowfall, phonographBuilder.ts spinning brass-horn phonograph, galaEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, raycasted bottle/coupe click & 4 camera views), src/audio/ (swingGalaAudio.ts procedural Web Audio 1920s holiday swing piano/bass/brushes + realistic cork pop, fizz pour & crystal glass clink + MediaStreamDestination), src/store/ (galaStore.ts with #gift= encode/decode), src/exporters/ (exportGala.ts 20s Cork-Pop Toast WebM + 2x Gold-Foil VIP Invitation PNG), and src/components/ (GalaHeader.tsx, BallroomCanvas.tsx, ToastDock.tsx, ArtDecoInviteModal.tsx, ExportModal.tsx).
  - Open immediately in 'Ballroom Hero Orbit' under 'Midnight Gold' showing the sparkling crystal coupe tower gently brimming with golden bubbles beneath the glowing chandelier and snowy arched windows, with a clear inviting 'Pop & Pour Toast!' gold pill.
  - Include a rich illustrated Art Deco Canvas2D fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across cork-pop/pour/clink interactions, all 4 cameras, 3 ballroom moods, VIP Invitation RSVP & customization, #gift= share state, and export modal.

## Variables
- [GALA_NAME] — Holiday gala title (default: "Maison Etoile Gala"). Invented Art Deco Christmas Eve gala title
- [GUEST_NAME] — VIP invited guest (default: "Olivia"). Guest embossed on the gold-foil VIP invitation
- [HOST_NAME] — Gala hosts (default: "Julian & Celine"). Hosts signing the VIP invitation
- [DRESS_CODE] — Evening attire line (default: "Black Tie & Champagne Gold"). Printed on the Art Deco VIP invitation card
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-christmas-champagne-gala-invite in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-christmas-champagne-gala-invite?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-christmas-champagne-gala-invite · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
