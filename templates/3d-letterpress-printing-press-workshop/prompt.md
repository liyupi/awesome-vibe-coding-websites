# 3D Letterpress Printing Press Workshop

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A tactile heritage Three.js 3D cast-iron platen letterpress printing press and custom poster embossing workshop for [BRAND] ([WORKSHOP_TAGLINE]). A procedurally modeled black cast-iron flywheel, rotating brass inking disk, sweeping ink rollers, raised type chase, hinged platen bed, walnut pull lever, and embossed cotton-rag paper sheet physically clamp and print the user's custom headline, subhead, wood-type ornament, and ink pigment (Vermilion, Prussian Blue, Carbon Black, or Gold Leaf) onto a high-resolution debossed CanvasTexture. Pulling the interactive lever runs the full choreographed mechanical cycle with procedural Web Audio cast-iron clanks and ink-roller hiss, and exports crisp 2x PNG letterpress poster prints completely offline.

- Audience: Typographers, editorial designers, creative directors, indie makers, and print enthusiasts looking for a tactile 3D poster generator and craft showcase.
- Goal: Deliver an immediately playable, warm sunlit 3D letterpress atelier where users compose bespoke poster prints, pull a physically animated cast-iron press with synthesized mechanical audio, feel genuine debossed relief on cotton paper, and export print-ready 2x PNGs.
- Tone: Heritage printshop craft: warm, tactile, authoritative, and meticulously typographic, balancing physical cast-iron industrial weight with refined warm-paper editorial restraint.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), @types/three (MIT), lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', build.sourcemap: false, and manualChunks splitting three into its own vendor chunk.
  - Import self-hosted Fontsource weights in src/main.tsx for Playfair Display (600, 700, 800, 900 and italic 600), Inter (400, 500, 600), and IBM Plex Mono (400, 500, 600); await document.fonts.ready before initial poster canvas stamping so typography renders crisply on first paint.
  - Centralize all copy, brand identity, curated specimen presets, ink pigments, paper stocks, ornament metadata, and export filename templates inside a single src/content.ts file.
  - Build the offline high-resolution letterpress compositor in src/print/posterCanvas.ts generating (1) a 1200x1600 color+paper-grain CanvasTexture with realistic letterpress deboss highlight/shadow bite and optional wood-grain distress, (2) a matching 1200x1600 bump/heightmap CanvasTexture so raking 3D studio light casts genuine physical relief shadows into the cotton sheet, and (3) a watermark-free 2x PNG download helper.
  - Build the Three.js scene with standard WebGLRenderer (antialias: true, preserveDrawingBuffer: true, ACESFilmicToneMapping, SRGBColorSpace, PCFSoftShadowMap, pixelRatio capped at 2) and explicit three-point warm daylight studio lights + procedural CanvasTexture PBR roughness/bump maps (sand-cast iron, brushed brass, oak workbench grain, cotton-rag fibers); strictly avoid PMREMGenerator, RoomEnvironment, HalfFloatType render targets, external HDRI maps, or fragile post-processing passes.
  - Build a zero-asset procedural Web Audio mechanical foley engine in src/audio.ts synthesizing cast-iron linkage clanks, flywheel mechanical spin, tacky rubber ink-roller hiss, platen compression thud, and subtle brass swatch detent clicks; start AudioContext strictly after first user gesture and provide an always-visible top-bar Sound toggle.

## Variables
- [BRAND] — Press workshop name (default: "Aldine Press Lab"). Fictional letterpress workshop name shown in the header, proof colophon, and page title.
- [WORKSHOP_TAGLINE] — Atelier subtitle (default: "Cast-Iron Platen & Wood-Type Studio"). Compact descriptive line beside the workshop title.
- [DEFAULT_HEADLINE] — Initial poster headline (default: "THE ART OF IMPRESSION"). Default uppercase headline locked into the type chase and stamped on the initial proof.
- [DEFAULT_COLOPHON] — Default colophon stamp (default: "FOLIO IV · HAND-PULLED ON 600 GSM COTTON"). Footer edition line stamped along the bottom of the poster (never include calendar years).
- [EXPORT_PREFIX] — Export PNG filename prefix (default: "aldine-letterpress-poster"). Lowercase hyphenated filename prefix for 2x PNG poster exports.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-letterpress-printing-press-workshop in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-letterpress-printing-press-workshop?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-letterpress-printing-press-workshop · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
