# Mechanical Film Camera Shot Log App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build [BRAND], a tactile zero-bezel mobile-first PWA analog photography shot logbook for [PHOTOGRAPHER] that tracks loaded 35mm and 120 film rolls across mechanical bodies such as [PRIMARY_BODY], logs frame-by-frame aperture, shutter speed, focal length, EV compensation, lighting tags, and [HOME_LAB] push-pull processing instructions, and exports printable high-DPI contact sheets as PNG offline.

- Audience: Analog 35mm and medium-format photographers, darkroom hobbyists, and indie creative toolmakers seeking a tactile hardware-inspired PWA they can customize and run offline.
- Goal: Let photographers record exposure settings in under three seconds per frame with mechanical precision, organize active and finished film rolls with zero backend, inspect frame proofs under a virtual loupe, and export printable contact sheets cleanly in the browser.
- Tone: Tactile, precise, darkroom-calm, instrument-grade, and warmly analog without retro kitsch.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/barlow-condensed (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve under any subpath with no source maps.
  - Import @fontsource/barlow-condensed (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and map them to Tailwind fontFamily tokens display, sans, and mono.
  - Centralize all default rolls, camera bodies, synthetic film stocks, initial logged frames, lighting tags, and brand copy in src/content.ts so changing variables updates the entire app cleanly.
  - Encapsulate all localStorage persistence and mock offline export metadata inside src/storageAdapter.ts under a namespace derived from [BRAND].
  - Implement synthesized mechanical dial detents, cloth shutter release, advance ratchet, and keeper-mark sounds in src/soundEngine.ts using Web Audio API only (lazy-created after first user gesture, zero external audio files).
  - Implement offline high-DPI Canvas 2D contact-sheet PNG rendering in src/contactSheetExporter.ts using only code-drawn vector geometry and bundled fonts so canvas export never taints.
  - Use React hash routing (window.location.hash for '#/', '#/rolls', '#/contact-sheet', '#/stocks') so every view works cleanly from static index.html and defaults to the Log Shot deck on load.

## Variables
- [BRAND] — App Name (default: "Shutterleaf"). Engraved wordmark shown in the rail header, top bar, and contact-sheet proof header
- [PHOTOGRAPHER] — Photographer Name (default: "Nadia Okafor"). Owner name stamped on active roll headers and downloadable contact-sheet margins
- [PRIMARY_BODY] — Primary Camera Body (default: "Kestrel M4 Rangefinder"). Invented mechanical camera body pre-loaded in Slot A (never use a real manufacturer name)
- [HOME_LAB] — Preferred Film Lab (default: "Northpier Darkroom Co-op"). Darkroom or processing lab name printed on push-pull tickets and contact sheets
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mechanical-film-camera-shot-log-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/mechanical-film-camera-shot-log-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mechanical-film-camera-shot-log-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
