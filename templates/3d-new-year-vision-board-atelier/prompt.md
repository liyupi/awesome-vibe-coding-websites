# 3D New Year Vision Board Atelier

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a warm sunlit Three.js 3D cork-and-linen desk New Year vision board & annual goal atelier where visitors orbit, zoom, pin, drag, tilt, and customize embossed goal cards, bespoke procedural polaroid aspiration prints, brass thumbtacks, crimson/gold wax-seal priority stickers, and live Career/Health/Finance/Craft progress rings, with full localStorage persistence, JSON backup, #wish= URL hash sharing, procedural Web Audio tactile foley, and one-click crisp 4K desktop (16:9) & mobile (9:19.5) PNG wallpaper export.

- Audience: Designers, makers, founders, students, and thoughtful planners who want an inspiring, tactile 3D space to arrange their New Year intentions, track annual pillar progress, share their board with friends, and export print-sharp desktop and phone wallpapers.
- Goal: Create an unforgettable sunlit artisan studio workspace that opens directly onto a richly arranged 3D vision board with physical lighting, crisp shadows, intuitive drag-and-pin interactivity across desktop and mobile, and reliable high-resolution 4K offline wallpaper PNG export.
- Tone: Warm, sunlit, grounded, artisanal editorial — natural oak, textured linen, cotton letterpress cardstock, spun brass, and quiet craftsmanship without cluttered dashboard bloat or dark neon tropes.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static builds deploy cleanly under any subpath with zero source maps.
  - Import self-hosted @fontsource/fraunces (400, 500, 600, 700, 400-italic), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx so both the UI and high-DPI Canvas card/polaroid/wallpaper textures render exact bundled typefaces offline.
  - Centralize all default brand variables, pre-populated vision board pins, goal checklists, polaroid artwork presets, pillar metadata, lighting presets, and studio presets in src/content.ts for single-file adaptation.
  - Structure the codebase cleanly into modular files: src/types.ts, src/content.ts, src/utils/storage.ts, src/utils/shareHash.ts, src/audio/foley.ts, src/scene/proceduralTextures.ts, src/scene/polaroidArt.ts, src/scene/cardTexture.ts, src/scene/VisionBoardScene.ts, src/export/wallpaperExporter.ts, src/components/TopAtelierBar.tsx, src/components/PillarRingsHud.tsx, src/components/PinInspectorDrawer.tsx, src/components/AddPinModal.tsx, src/components/WallpaperModal.tsx, and src/components/BottomCameraBar.tsx.
  - Include graceful WebGL fallback detection in VisionBoardScene.ts so if WebGL fails to initialize, an interactive 2D sunlit board canvas automatically renders all draggable pins without throwing console errors; verify npx tsc --noEmit && npm run build cleanly at 1440x900 desktop and 390x844 mobile.

## Variables
- [BRAND] — Atelier studio name (default: "Solstice Desk"). Fictional warm-paper 3D vision board studio brand shown on the brass board nameplate, top bar, and page title.
- [OWNER_NAME] — Default board owner name (default: "Clara Lindholm"). Fictional creator name inscribed on the default vision board.
- [BOARD_MOTTO] — Central board guiding motto (default: "RADIANT DISCIPLINE"). Evergreen uppercase intention pinned at the top center of the linen board (no calendar years).
- [ATELIER_SUBTITLE] — Board edition subtitle (default: "New Year Vision · Sunlit Studio Board"). Evergreen edition line with zero hardcoded calendar years or dates.
- [LIGHTING_MOOD] — Default sunlit lighting preset (default: "Morning Sunbeam"). Initial sunlight preset on load (Morning Sunbeam, Golden Hour, or Candlelit Evening).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-new-year-vision-board-atelier in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-new-year-vision-board-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-new-year-vision-board-atelier · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
