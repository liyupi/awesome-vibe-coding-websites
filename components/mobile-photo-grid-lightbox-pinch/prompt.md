# Mobile Photo Grid Lightbox Pinch

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone Mobile 2x2 Editorial Photo Grid with Shared-Element Zoom Lightbox component centered on a zero-chrome obsidian studio stage (#090A0E). Featuring four original high-craft geometric architectural vector art prints for [BRAND], tapping any plate smoothly expands via FLIP shared-element geometry into a dark immersive lightbox supporting double-tap and two-finger pinch zoom, bounded pan drag, horizontal swipe navigation, and elastic pull-down dismissal back into the grid tile.

- Audience: Design engineers, creative developers, and mobile product teams crafting tactile image viewers, editorial galleries, and portfolio lightboxes.
- Goal: Provide a production-ready, zero-dependency pointer-gesture photo grid and shared-element lightbox primitive with razor-sharp vector plates, fluid zoom/pan/swipe/dismiss physics, and a corner Controls and Code inspector.
- Tone: Quiet, museum-curated dark editorial minimalism with architectural precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/instrument-sans (OFL-1.1), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so all assets resolve relatively in static hosting with zero source maps.
  - Import '@fontsource-variable/instrument-sans', '@fontsource-variable/cormorant-garamond', and '@fontsource-variable/jetbrains-mono' in src/main.tsx and bind them in tailwind.config.ts as sans, serif, and mono font families.
  - Build four bespoke, richly detailed architectural light SVG art components in src/components/ArchitecturalPlates.tsx using pure SVG geometry, layered linear/radial gradients, dramatic shadow geometry, and optional SVG feTurbulence subtle paper grain so plates stay razor-sharp at 3x zoom.
  - Implement FLIP shared-element bounds measurement and multi-pointer gesture math (two-finger pinch distance/centroid, double-tap focal zoom, rubber-band pan clamping, horizontal swipe momentum, and elastic pull-down dismiss) cleanly inside src/components/PhotoGridLightbox.tsx.
  - Centralize all series copy, print titles, architectural notes, and lens specifications in src/content.ts with zero dates or years.

## Variables
- [BRAND] — Editorial studio or publisher imprint (default: "Monolith Press"). Short invented editorial gallery, studio, or architectural imprint.
- [SERIES_TITLE] — Editorial photo series title (default: "Concrete Light Studies"). Concise 2-4 word exhibition or monograph series name.
- [COLLECTION_CODE] — Compact index code badge (default: "FOLIO 09 · 04 PLATES"). Short editorial plate catalog identifier with zero dates or years.
- [INTERACTION_HINT] — Compact interaction hint under the grid (default: "Tap plate to expand · Pinch or double-tap to zoom"). Concise single-line gesture cue displayed inside the gallery card footer.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-photo-grid-lightbox-pinch in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/mobile-photo-grid-lightbox-pinch?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/mobile-photo-grid-lightbox-pinch · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
