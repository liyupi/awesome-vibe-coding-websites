# Magnetic Cursor Hover Image List

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a standalone, zero-chrome Magnetic Cursor Hover Image List UI component for [BRAND] centered on a warm bone-white architectural studio canvas (#F4F1EB). Five stark black-hairline editorial index rows display an ordinal number, high-contrast serif title, geometric sans discipline tag, and directional arrow. Hovering smoothly glides a floating portrait preview card tracked to the cursor with 60fps spring inertia and horizontal velocity tilt, cross-sliding between five bespoke modernist SVG gallery posters—with a poised idle auto-preview resting cleanly on row 2 at initial load and a minimal bottom-right Controls & Code pill.

- Audience: Design engineers, editorial art directors, portfolio builders, and frontend developers seeking a reusable magnetic cursor-following gallery index component.
- Goal: Showcase a museum-grade editorial hover-preview index component on a pure zero-chrome studio stage with fluid spring physics, bespoke code-drawn poster art, mobile inline expansion, and copyable TSX source.
- Tone: Architectural monograph — restrained, razor-sharp hairlines, tactile gallery paper warmth, confident modernist pigment accents.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build: { sourcemap: false } in vite.config.ts so dist/ loads cleanly as static files from any subpath.
  - Import @fontsource/cormorant-garamond (500, 600, 500-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Centralize all 5 project entries (ordinal index, title, discipline, medium, location, dimensions, palette, and poster key) in src/content.ts so swapping [BRAND], [ARCHIVE_LABEL], and [PRIMARY_ROW_TITLE] updates every row consistently.
  - Create bespoke code-drawn modernist exhibition posters as crisp inline SVG components in src/components/GalleryPosters.tsx using layered architectural geometry, Swiss grid crosshairs, and an inline SVG feTurbulence fine-grain filter—zero external images.
  - Build the reusable component in src/components/MagneticImageList.tsx with a dedicated requestAnimationFrame spring-damped physics loop computing smooth cursor tracking and horizontal velocity tilt.
  - Provide optional soft paper-tick Web Audio API feedback in src/audio.ts (starts only after user gesture, toggleable in Controls) and a clean copyable TSX source string in src/codeSnippet.ts.

## Variables
- [BRAND] — Fictional editorial archive name (default: "Vespera Archive"). Shown in the HTML <title> and the subtle 10px rail index header above row 01.
- [ARCHIVE_LABEL] — Compact index rail label (default: "SELECTED WORKS / 01–05"). Monospace catalog label pinned at the top edge of the 5-row index.
- [PRIMARY_ROW_TITLE] — Featured second-row project title (default: "Solstice Ceramic Vessel"). Title of row 02, which starts pre-highlighted in the poised idle preview state.
- [ACCENT_NAME] — Poster pigment direction label (default: "Vermilion & Cobalt Pigment"). Color theme descriptor shown inside the Controls popover.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-cursor-hover-image-list in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/magnetic-cursor-hover-image-list?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-cursor-hover-image-list · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
