# New Year Eve Global Countdown Cinema

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a monumental, evergreen **Three.js 3D New Year Eve Midnight Harbor Skyline & Crystal Ball-Drop Countdown Cinema** ('[HARBOR_NAME]') dedicated to [RECIPIENT_NAME] from [SENDER_NAME] carrying timeless wish '[NEW_YEAR_WISH]'. Palette evokes luminous midnight harbor celebration (`#040814` bay midnight indigo, `#0F182B` sleek observatory HUD, `#F5CE6C` champagne-gold bridge cables & crystal ball glow, `#38BDF8` harbor spotlight cyan, `#F43F5E` midnight countdown crimson pulse, `#F8FAFC` sparkling reflection white), architect 24+ modular TypeScript files: (1) **Illuminated Midnight Harbor Skyline & Rippling Bay Water** — custom animated water surface catching glowing vertical reflections of a monumental **Golden Suspension Bridge**, stepped Art Deco waterfront skyscrapers with lit windows, illuminated harbor yachts gliding softly across the bay, sweeping architectural sky-searchlights, and the centerpiece **Crystal Ball-Drop Tower** topped by a rotating multifaceted glowing crystal sphere; (2) **Interactive 10-Second Dramatic Ball-Drop Countdown & 16 Global Cities** — switch among 16 iconic cities (`Sydney`, `Tokyo`, `Seoul`, `Singapore`, `Dubai`, `Paris`, `London`, `New York`, `Rio`, etc.) displaying their signature local midnight toast greeting (`Happy New Year!`, `Bonne Annee!`, `Akemashite Omedetou!`, etc.) and harbor light palette; press **`Launch 10s Countdown!`** to smoothly drop the radiant crystal ball down the mast in sync with a bold crisp `00:00:10 → 00:00:00` display, erupting at zero into sweeping golden sky beams, shimmering champagne stardust, and floating personalized **New Year Wish Lanterns** rising over the harbor!; (3) **4 Film Cameras & Automated 20s Finale Reel** — `Harbor Skyline Hero`, `Crystal Ball Close-Up`, `Waterfront Yacht POV`, and `Bridge Aerial Sweeper`; (4) **Procedural Orchestral Countdown & Midnight Chime Web Audio** — deep rhythmic countdown heartbeat pulse, soaring cathedral 12-chime midnight toll, triumphant warm brass/string fanfare, and soft bay waves; and (5) **Timeless Evergreen `#gift=` Share Link (ZERO calendar years!), 2x Midnight Keepsake Card PNG & 20s 60fps Countdown `.webm` Film Export**!

- Audience: Global celebrants, event hosts, brands, and creators celebrating New Year's Eve across every timezone.
- Goal: Deliver breathtaking big-screen midnight goosebumps—a gleaming crystal ball descending over a reflective golden harbor bridge, ready to customize and share as a 20s countdown video.
- Tone: Grand celebratory optimism: shimmering midnight bay water, champagne-gold searchlights, crystal brilliance, and heartfelt new beginnings.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cinzel (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cinzel (600, 700), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/harbor/ (globalCities.ts 16 cities with timeless local New Year greetings & harbor accent palettes, harborSkyline.ts illuminated suspension bridge, waterfront skyscrapers, glowing sky searchlights & moving harbor boats, waterReflections.ts rippling midnight bay shader with shimmering light streaks, ballDropTower.ts architectural spire & rotating multifaceted glowing crystal sphere with animated descent + midnight burst beams & rising resolution wish lanterns, harborEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 4 cinema cameras & 20s countdown director reel), src/audio/ (midnightAudio.ts Web Audio countdown pulse, cathedral midnight chimes, celebratory orchestral swell & soft harbor water + MediaStreamDestination), src/store/ (countdownStore.ts with #gift= encode/decode), src/exporters/ (exportCountdown.ts 20s 60fps Countdown WebM + 2x New Year Keepsake PNG), and src/components/ (HarborHeader.tsx, HarborViewport.tsx, CountdownConsole.tsx, WishLanternModal.tsx, ExportModal.tsx).
  - Open immediately in 'Harbor Skyline Hero' framing the illuminated suspension bridge, glowing bay reflections, radiant Crystal Ball poised atop the spire, and a prominent golden 'Launch 10s Countdown!' button.
  - CRITICAL: ZERO four-digit calendar years (never write 2025, 2026, or 2027) anywhere in UI, tower text, or exports; use timeless 'HAPPY NEW YEAR · A BRIGHT NEW CHAPTER'.
  - Include a rich Canvas2D fallback when WebGL2 is unavailable, zero console errors, and zero <a href='./'> links.

## Variables
- [HARBOR_NAME] — Harbor celebration title (default: "Harbor Midnight Gala"). Invented waterfront New Year venue
- [RECIPIENT_NAME] — Wish recipient name (default: "Elena"). Named on the hero New Year wish lantern & card
- [SENDER_NAME] — Greeting signature (default: "Noah & Claire"). Signed on the keepsake New Year card
- [NEW_YEAR_WISH] — Timeless New Year wish (default: "Here is to bold dreams, bright skies, and joyful days ahead."). Evergreen message with zero calendar years
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/new-year-eve-global-countdown-cinema in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/new-year-eve-global-countdown-cinema?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/new-year-eve-global-countdown-cinema · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
