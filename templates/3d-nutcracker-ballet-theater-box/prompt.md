# 3D Nutcracker Ballet Theater Box

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an exquisite, museum-grade **Three.js 3D Nutcracker Ballet Opera Theater Box** ('[THEATER_NAME]') staged in honor of [GUEST_NAME] by [SENDER_NAME] with playbill note '[PLAYBILL_NOTE]'. Designed like a 19th-century gilded European miniature theater (`#120508` theater blackout burgundy, `#260A11` velvet box panels, `#8E1325` royal crimson velvet curtains, `#E5BA5C` antique gold leaf proscenium, `#FFF5E0` warm tungsten footlights, `#9FD8FF` snowflake limelight frost, `#F4B8D4` sugar-plum pastel), engineer 22+ modular TypeScript files: (1) **Gilded Proscenium Arch, Orchestra Pit & Sweeping Velvet Curtains** — ornate 3D arched theater box with fluted gilded pilasters, golden crown medallion, illuminated footlight bulbs along the stage apron, subtle balcony box silhouettes, and **smoothly animated pleated Crimson Velvet Curtains** with gold tassel tiebacks that sweep gracefully open/closed on act change or user toggle; (2) **3 Choreographed 3D Revolving-Stage Ballet Acts** — `Act I · Toy Soldiers March` (tall painted Nutcracker Prince with articulated arms/plumed shako, 6 synchronized marching wooden toy soldiers around a glowing miniature Christmas tree & gift pile), `Act II · Snowflake Waltz` (graceful articulated 3D prima ballerina executing pirouettes & arabesque arcs surrounded by frosted silver birch wings, floating crystal snowflake prisms & drifting stage snow), `Act III · Sugar Plum Palace` (baroque pastel-and-gold archways, spinning crystal candelabrum, twirling duet & iridescent fairy stardust); (3) **4 Theatrical Cameras & Live Lighting Board** — switch seamlessly across `Royal Box Hero`, `Front Row Stalls`, `Stage Wings Side`, and `Balcony Overhead`; operate `Curtains Open/Close`, `Follow-Spot Gel` (`Warm Limelight`, `Moonlit Frost`, `Rose Fairy`), `Stage Tempo` (`0.5x–1.6x`), `Snow FX`, and `Trigger Curtain Call Bow`; (4) **Procedural Web Audio Opera Orchestra Pit** — lush multi-voice Web Audio synthesizer with shimmering FM Celesta, plucked Pizzicato Strings, warm French Horn pad, Glockenspiel, and crisp Toy Snare playing distinct original holiday waltz/march/fairy suites synced to the active Act!; and (5) **Gilded Collector Playbill Dedication (`#gift=`), 2x Playbill PNG & 20s Stage Performance `.webm` Film Export** — inspect & customize the embossed gilded Opera Playbill (`[THEATER_NAME]`, `Dedicated to [GUEST_NAME]`, `[PLAYBILL_NOTE]`, `[SENDER_NAME]`), copy `#gift=` URL (recipients arrive with closed curtains ready to tap `Raise Curtain`!), and record a 20-second multi-act stage `.webm` video!

- Audience: Families, ballet & classical music lovers, gift senders, and connoisseurs of tactile holiday theater artistry.
- Goal: Evoke the unforgettable hush when crimson opera curtains sweep apart—warm footlights, twirling dancers, sparkling celesta notes, and a front-row keepsake gift.
- Tone: Opulent theatrical nostalgia: deep crimson velvet, burnished gold leaf, luminous stage dust, and delicate crystal celesta melodies.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/playfair-display (600, 700, 700-italic), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 22+ modular TypeScript files across src/stage/ (prosceniumBuilder.ts gilded arch, fluted columns, crown emblem, footlights & orchestra pit rail, velvetCurtains.ts pleated curtain geometry with smooth open/close wave physics & gold tassels, actToySoldiers.ts painted Nutcracker Prince + 6 articulated marching soldiers + lit stage tree, actSnowflakeWaltz.ts articulated pirouetting ballerina + frosted birch wings + rotating crystal snow stars, actSugarPlum.ts crystal candelabrum + pastel gilded palace arches + fairy duet, stageParticles.ts falling theater snow & golden stardust, theaterEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, volumetric follow-spot cones, 4 cameras & curtain-call choreography), src/audio/ (balletOrchestraAudio.ts procedural Web Audio Celesta, Pizzicato Strings, Glockenspiel, Toy Snare & curtain swish foley + MediaStreamDestination), src/store/ (theaterStore.ts with #gift= encode/decode), src/exporters/ (exportBallet.ts 20s Stage Performance WebM + 2x Gilded Playbill PNG), and src/components/ (OperaHeader.tsx, TheaterCanvas.tsx, LightingBoardDock.tsx, PlaybillModal.tsx, ExportModal.tsx).
  - Open immediately in 'Royal Box Hero' with curtains gracefully parted on 'Act II · Waltz of the Snowflakes' (twirling ballerina, sparkling snow crystals, gilded arch & glowing footlights) so first-impression visual splendor is breathtaking.
  - Include a rich Canvas2D illustrated opera-stage fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across all 3 acts, curtain close/open transition, lighting gels, 4 cameras, Playbill dedication & #gift= share state, and export modal.

## Variables
- [THEATER_NAME] — Opera theater title (default: "Royal Winter Opera"). Invented historic holiday theater house
- [GUEST_NAME] — Honored box-seat guest (default: "Clara"). Recipient printed on the gilded playbill
- [SENDER_NAME] — Host signature (default: "Uncle Arthur"). Sender gifting the performance
- [PLAYBILL_NOTE] — Playbill dedication (default: "May every winter evening sparkle with music and wonder."). Dedication shown inside the Collector Playbill
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-nutcracker-ballet-theater-box in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-nutcracker-ballet-theater-box?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-nutcracker-ballet-theater-box · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
