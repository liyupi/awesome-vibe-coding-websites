# 3D Rotating Glass Badge Loop FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic 3D refractive glass award emblem loop for [BRAND] ('[CATEGORY]', '[BADGE_TITLE]', '[BADGE_NUMBER]', '[SUBTITLE]', prismatic tint [PRISM_TINT]) exposing renderAt(t) and window.__VF_RENDER_AT__(t). A luminous chamfered crystal medallion is clearly framed from t=0.4s with smooth 3D orbital spin, multi-facet extruded glass rim thickness, sweeping prismatic caustic reflections, subtle orbiting glints, and engraved front/back faces. Includes live editable badge title, number, and labels, Obsidian Dark / Transparent Alpha / Warm Ivory stage toggle, 16:9 / 1:1 / 9:16 aspect switcher, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Brand designers, motion directors, indie product founders, and creative engineers producing luxury award badges, milestone seals, hero glass emblems, and transparent video overlays.
- Goal: Deliver a deterministic 60fps high-DPI 3D-projected Canvas 2D refractive crystal badge motion studio that is already luminous, detailed, and cleanly framed at t=0.4s-0.8s (zero blank frames, zero awkward edge-on disappearance), adapts responsively to 1440px desktop and 390px mobile with zero clipping or pill overlap, exports true-alpha WebM/2x PNG locally, and makes zero external requests.
- Tone: Quiet dark luxury optical crystal: obsidian velvet depth, champagne gold and prismatic sapphire dispersion, haute-horlogerie bevel precision, and serene orbital weightlessness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/cormorant-garamond, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [BADGE_TITLE], [BADGE_NUMBER], [CATEGORY], [SUBTITLE], [PRISM_TINT]), 4 luxury crystal prism presets (Champagne Gold #F6D38B, Ice Diamond #67E8F9, Amethyst Quartz #C4B5FD, Emerald Crystal #34D399), spin modes ('orbital-360', 'hero-sway'), backdrop presets ('dark', 'transparent', 'ivory'), and aspect ratios ('16:9', '1:1', '9:16') in src/content.ts.
  - Build the deterministic 3D-projected HTML5 Canvas 2D refractive glass engine in src/engine/renderGlassBadgeFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependency (ensuring crisp reliable headless rendering and genuine alpha transparency), and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Render true 3D chamfered octagonal crystal slab geometry using explicit 3D vertices, rotation matrices (yaw + pitch + gentle roll), painter's-algorithm depth sorting of back face, 8 extruded refractive side bevel quads (with prismatic Fresnel edge tinting), depth-offset internal engraved crest, front glass face with affine-transformed luxury typography (`ctx.setTransform` mapped cleanly to the 3D face basis), sweeping diagonal chromatic caustic flare, split front/back elliptical orbital hairline rings, and 10 orbiting four-point optical star glints.
  - Synthesize an ultra-subtle crystalline glass harmonic shimmer on each specular peak in src/engine/sound.ts via Web Audio API unlocked strictly after user gesture and muted by default.
  - Build live parameter-synced code snippet generators for Web (Canvas/HTML), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional awarding studio or guild (default: "Aurelia Guild"). Invented design guild or studio name subtly engraved on the badge reverse and lower halo caption.
- [BADGE_TITLE] — Primary engraved award title (default: "GOLDEN PRISM"). Concise 1–3 word uppercase luxury emblem title engraved across the crystal centerpiece.
- [BADGE_NUMBER] — Edition or rank number (default: "NO. 01"). Short ordinal, rank, or edition stamp engraved prominently inside the medallion (strictly NO calendar years).
- [CATEGORY] — Upper micro-category arc (default: "CRAFT HONORS"). Short uppercase honor category engraved above the crystal emblem.
- [SUBTITLE] — Lower hallmark subtitle (default: "DESIGN EXCELLENCE"). Short uppercase distinction line engraved beneath the badge title.
- [PRISM_TINT] — Primary crystal specular hex (default: "#F6D38B"). Primary metallic-crystal specular highlight hue powering edge dispersion, engraving glow, and glints.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-rotating-glass-badge-loop-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-rotating-glass-badge-loop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-rotating-glass-badge-loop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
