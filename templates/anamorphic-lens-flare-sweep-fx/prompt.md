# Anamorphic Lens Flare Sweep FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure 100vw x 100vh deterministic 60fps optical motion studio for [BRAND] that renders cinema-grade horizontal cobalt-and-amber anamorphic lens flare streaks, polygonal hexagonal bokeh orbs, concentric chromatic lens ghosts, and an organic light-leak wipe transition, complete with a pure black Screen-blend overlay export mode, offline 60fps WebM and 2x PNG downloads, optional Web Audio shimmer synthesis, and copyable Web, HyperFrames, and Remotion code.

- Audience: Film editors, beauty and luxury brand motion designers, and launch-video producers seeking authentic drop-in anamorphic flare transitions and optical title reveals.
- Goal: Provide a razor-sharp, physically convincing anamorphic flare sweep that opens immediately at an iconic blazing optical frame, adapts cleanly to desktop and mobile viewports, exports transparent-ready Screen-blend WebM/PNG locally, and ships ready-to-paste code for Web, HyperFrames, and Remotion.
- Tone: Alabaster luxury cinema—luminous optical restraint, warm mineral pearl elegance, crisp anamorphic drama, and immaculate editorial spacing.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/playfair-display (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so dist/ deploys cleanly to any static subpath without source maps.
  - Import @fontsource/playfair-display (400, 500, 600, 500-italic), @fontsource/plus-jakarta-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and trigger a crisp re-render once document.fonts.ready resolves.
  - Centralize all editable copy, optical preset palettes, bokeh seeds, and code-generator templates inside src/content.ts.
  - Expose window.__vfRenderAt = (t: number) => void on mount so any timestamp t (seconds) renders deterministically in one synchronous Canvas 2D pass.
  - Configure Tailwind font families: display ('Playfair Display', serif), sans ('Plus Jakarta Sans', sans-serif), and mono ('JetBrains Mono', monospace).

## Variables
- [BRAND] — Editorial brand name (default: "Orelia Atelier"). Fictional luxury beauty house or product brand featured in the editorial preview lockup.
- [HEADLINE_A] — Primary reveal title (default: "LUMEN ALABASTER"). Short uppercase display headline revealed before the light-leak wipe.
- [HEADLINE_B] — Secondary reveal title (default: "PURE RADIANCE"). Short uppercase display headline revealed after the golden-cobalt light-leak wipe.
- [STREAK_COLOR] — Anamorphic streak primary hex (default: "#2B7FFF"). Signature optical cobalt blue hue for the horizontal anamorphic lens diffraction streak.
- [LEAK_COLOR] — Warm light-leak secondary hex (default: "#FF9F38"). Molten amber-gold hue for the organic corner light-leak wash and warm bokeh highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/anamorphic-lens-flare-sweep-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/anamorphic-lens-flare-sweep-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/anamorphic-lens-flare-sweep-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
