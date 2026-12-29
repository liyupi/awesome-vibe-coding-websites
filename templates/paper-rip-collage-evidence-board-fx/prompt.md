# Paper Rip Collage Evidence Board FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage 60fps mixed-media torn-paper transition and pinned evidence board motion studio for [BRAND]. It animates a procedural jagged paper rip peeling back to reveal a tactile investigative collage anchored by [HEADLINE], three pinned vector exhibit cards ([CLUE_ONE], [CLUE_TWO], [CLUE_THREE]), brass thumbtacks, and animated catenary yarn threads under a smooth editorial dolly-zoom camera, complete with selectable paper stocks, transparent alpha compositing, synthesized Web Audio paper-tear foley, real 60fps WebM & 2x PNG export, and copyable Web / HyperFrames / Remotion code.

- Audience: Investigative video essayists, documentary editors, motion designers, and creative storytellers seeking broadcast-grade mixed-media collage effects locally in the browser.
- Goal: Present an unmistakable, richly textured 60fps torn-paper collage animation occupying the full viewport on load, with every customization, export, and code tool folded cleanly into a minimal floating bottom dock.
- Tone: Tactile archival journalism, crisp broadsheet print typography, warm physical paper craft, and purposeful investigative suspense.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so the static build runs from any relative directory with zero source maps.
  - Import @fontsource/playfair-display/700.css, @fontsource/playfair-display/900.css, @fontsource/inter/400.css, @fontsource/inter/500.css, @fontsource/inter/600.css, @fontsource/ibm-plex-mono/400.css, @fontsource/ibm-plex-mono/500.css, and @fontsource/ibm-plex-mono/700.css in src/main.tsx and map them to Tailwind font-serif, font-sans, and font-mono.
  - Centralize all default variables, dossier presets, torn-edge deterministic seeds, exhibit card schematics, and clipping copy in src/content.ts so swapping variables updates the entire collage and generated code snippets.
  - Build the deterministic 60fps Canvas 2D renderer as a pure function renderCollageFrame(ctx, width, height, dpr, timeSec, config) in src/engine/collageRenderer.ts with pre-baked offscreen paper-fiber and halftone pattern caches so live playback, scrubbing, 2x PNG snapshots, and 60fps WebM exports render frame-identically.
  - Expose window.__vfRenderAt = (t: number) => void for deterministic frame verification and honor prefers-reduced-motion by pausing auto-playback at the signature 4.80s full-board showcase frame while keeping scrub, customization, and export active.

## Variables
- [BRAND] — Editorial desk or publication name (default: "Chronicle Bureau"). Fictional investigative desk printed across the clipped newspaper masthead.
- [HEADLINE] — Center clipping headline (default: "THE VANISHING HARBOR LEDGER"). Bold uppercase broadsheet headline on the central torn-paper clipping.
- [CLUE_ONE] — First exhibit node label (default: "DOCKYARD MANIFEST #19"). Short uppercase caption beneath the first instant-film exhibit frame.
- [CLUE_TWO] — Second exhibit node label (default: "SIGNAL TOWER LOG 4B"). Short uppercase caption beneath the second instant-film exhibit frame.
- [CLUE_THREE] — Third exhibit node label (default: "CUSTOMS SEAL ARCHIVE"). Short uppercase caption beneath the third instant-film exhibit frame.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/paper-rip-collage-evidence-board-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/paper-rip-collage-evidence-board-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/paper-rip-collage-evidence-board-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
