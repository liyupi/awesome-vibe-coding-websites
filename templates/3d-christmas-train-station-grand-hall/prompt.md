# 3D Christmas Train Station Grand Hall

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a breathtaking, architecturally monumental **Three.js 3D Beaux-Arts Christmas Railway Concourse & Mechanical Split-Flap Board Studio** ('[STATION_NAME]') flipping its grand departure board to '[BOARD_GREETING]' (`[DEST_LABEL]`) from [SENDER_NAME]. Palette captures sunlit warm limestone, celestial teal-gold vaulting, and gleaming railway brass (`#14110E` warm architectural obsidian, `#221C16` brass-trimmed station HUD, `#DEC9A4` warm Botticino limestone & sunlit marble, `#194D54` vaulted celestial constellation ceiling teal, `#E8BD5B` 4-faced brass clock & gold constellation stars, `#A61E2B` balcony garland bows & Boarding CTA, `#FFF3D6` volumetric winter sunbeam shafts), architect 24+ modular TypeScript files: (1) **Monumental Beaux-Arts Concourse Architecture & Volumetric Sunbeams** — soaring arched barrel vault painted with a procedural Canvas2D teal-and-gold astronomical star chart, 3 huge arched clerestory windows streaming angled translucent golden **Volumetric Sunbeam Shafts** with drifting sunlit dust motes across reflective marble tiles, limestone balustrade balconies draped in lit pine garlands & crimson velvet bows, giant sparkling concourse Christmas spruce, and gently walking backlit commuter silhouettes; (2) **Iconic 4-Faced Brass Central Clock & Live Clacking Mechanical Split-Flap Departure Board** — circular brass-and-marble information booth topped by the legendary 4-faced glowing opal-glass brass clock; plus a wide, razor-sharp **3D Mechanical Split-Flap Departure Board** (dynamically rendered via crisp high-res flipping flap-tile Canvas2D texture!) displaying 5 scenic winter express lines AND flipping row 1 letter-by-letter whenever you click `Flip Greeting Board!` or edit `[BOARD_GREETING]` / `[DEST_LABEL]`, synced 1:1 to hyper-satisfying procedural **Web Audio Split-Flap Mechanical Clack-Clack-Clack** foley!; (3) **4 Architectural Cameras & 3 Concourse Light Moods** — `Grand Concourse Hero`, `Split-Flap Board Macro`, `4-Faced Brass Clock Orbit`, and `Balcony Sunbeam Vista`; toggle `Golden Morning` (default sunlit dust shafts!), `Blue Hour Dusk`, and `Midnight Starlight`; (4) **Warm Concourse Reverb, Split-Flap Clatter, Station Bell & Grand Piano Audio**; and (5) **Shareable `#gift=` Station Arrival Link (auto-flips the board on arrival!!), 2x Vintage Gold-Foil Boarding Pass PNG & 20s Concourse `.webm` Film Export**!

- Audience: Architecture enthusiasts, travelers, nostalgia lovers, and gift senders wanting a grand, unmistakably iconic holiday homecoming scene.
- Goal: Deliver awe-inspiring architectural scale—sunbeams slanting onto the 4-faced brass clock and giant tree, followed by the irresistible mechanical clatter of the Split-Flap board flipping to a loved one's name.
- Tone: Grand Beaux-Arts timelessness: sunlit warm travertine, vaulted celestial teal & gold, gleaming railway brass, crisp mechanical clatter, and emotional homecoming.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }. Split three into a dedicated vendor chunk.
  - Bundle pure-Latin @fontsource/cormorant-garamond (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 24+ modular TypeScript files across src/station/ (concourseArch.ts Beaux-Arts limestone walls, arched clerestory windows, celestial teal-gold vaulted ceiling texture, balconies with lit pine garlands & reflective marble floor, sunbeamsAndTree.ts angled volumetric sunbeam shafts, floating sunlit dust motes, giant lit concourse Christmas spruce & strolling commuter silhouettes, brassCentralClock.ts circular marble info desk & gleaming 4-faced illuminated opal-glass brass clock, splitFlapBoard.ts genuine character-by-character animated split-flap canvas renderer for 6 rows including live editable `[BOARD_GREETING]` & `[DEST_LABEL]`, stationEngine.ts Three.js controller with pixelRatio <= 1.5, OrbitControls, 4 cameras & 20s automated director reel), src/audio/ (stationAudio.ts Web Audio rapid split-flap tile clack foley, echoing brass station chime, soft reverberant concourse grand piano & subtle hall ambience + MediaStreamDestination), src/store/ (stationStore.ts with #gift= encode/decode), src/exporters/ (exportStation.ts 20s Concourse Film WebM + 2x Vintage Boarding Pass PNG), and src/components/ (StationHeader.tsx, ConcourseViewport.tsx, ConcourseDock.tsx, BoardCustomizerDrawer.tsx, ExportModal.tsx).
  - Open immediately in 'Grand Concourse Hero' under 'Golden Morning' framing the sunlit vaulted celestial hall, 4-faced brass clock, giant lit spruce, and visible glowing Split-Flap board.
  - Include a rich Canvas2D illustrated Beaux-Arts station & working split-flap fallback when WebGL2 is unavailable, zero console errors, zero calendar years, and zero <a href='./'> links.

## Variables
- [STATION_NAME] — Grand terminal name (default: "Grand Winter Terminal"). Invented Beaux-Arts railway hall
- [BOARD_GREETING] — Split-flap hero line (default: "MERRY CHRISTMAS MAYA"). Uppercase message flipped onto row 1 of the split-flap board
- [SENDER_NAME] — Boarding pass signature (default: "Elena & Noah"). Signed on the keepsake holiday boarding pass
- [DEST_LABEL] — Express route subtitle (default: "NORTHSTAR EXPRESS · TRACK 25"). Subtitle printed on row 2 & boarding pass
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-christmas-train-station-grand-hall in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-christmas-train-station-grand-hall?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-christmas-train-station-grand-hall · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
