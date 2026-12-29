# Liquid Ink Brush Transition Wipe FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic (`renderAt(t)`) East-Asian calligraphy ink-wash and liquid brush sweep full-frame video transition studio for [BRAND]. Dynamic multi-bristle procedural ink strokes, dry-brush paper-tooth streaks, capillary ink blooms, and splatter micro-droplets sweep dramatically across warm Xuan rice paper (#F5EFE4) revealing Scene B's bold editorial typography ([SCENE_TITLE]) already by t = 0.5s–0.9s, paired with crisp Web Audio swoosh foley, four editable ink pigments (Obsidian / Vermilion / Indigo / Gold), four sweep directions, Scene Wipe vs. Alpha Transparent Matte toggle, alpha-preserving 60fps WebM & 2x PNG export, Web / HyperFrames / Remotion code tabs, and clean 390px mobile responsiveness.

- Audience: Motion designers, title-sequence creators, indie filmmakers, luxury editorial studios, and creative engineers producing organic ink-wash wipe transitions and transparent video mattes.
- Goal: Render a dramatic, high-craft deterministic 60fps calligraphy ink-brush wipe canvas occupying 85%+ of the viewport with genuine multi-bristle physics, immediate mid-sweep visual richness by t = 0.5s–0.9s, alpha-transparent 60fps WebM and 2x PNG export, clean 390px mobile adaptation, and zero external assets.
- Tone: Neo-Chinese editorial poise, organic sumi-e ink weight, warm Xuan rice-paper tactility, bold high-contrast typography, and calligraphic kinetic grace.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/cormorant-garamond (weights 500, 600, 700), @fontsource/plus-jakarta-sans (weights 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500) locally in src/main.tsx and await document.fonts.ready before painting the first canvas frame.
  - Centralize default brand ([BRAND]), Scene A opening chapter ([SCENE_A_TITLE]), Scene B bold display title ([SCENE_TITLE]), subtitle ([SCENE_SUBLINE]), traditional 2-character chop seal glyph ([SEAL_MARK]), default pigment ([INK_PIGMENT]), the four mineral ink pigment palettes (Obsidian, Vermilion, Indigo, Gold), four brush sweep directions, and aspect ratios in src/content.ts.
  - Build a cached offscreen procedural Xuan rice-paper fiber generator and deterministic seeded PRNG in src/engine/inkMath.ts so bristle trajectories, capillary bleed lobes, dry-brush feibai streaks, and flying splatter droplets are 100% reproducible for any t.
  - Build the deterministic 60fps HTML5 Canvas 2D ink transition engine in src/engine/renderInkWipeFx.ts exposing renderAt(ctx, width, height, tSeconds, config), using cached offscreen mask and scene compositing canvases (`source-in` / `destination-out`) so both Full Scene Wipe and genuine Alpha Transition Matte modes render cleanly at 60fps and export true transparent WebM/PNG.
  - Synthesize crisp horsehair calligraphy brush swoosh foley (band-pass filtered swept pink noise + airy paper-friction resonance + subtle wet droplet plip) in src/engine/sound.ts via Web Audio API, muted by default and unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Editorial studio or film house tag (default: "SHANSHUI STUDIO"). Concise fictional monograph or creative studio eyebrow displayed subtly on Scene A.
- [SCENE_A_TITLE] — Opening Scene A chapter title (default: "ACT I · STILL WATER"). Refined opening caption on warm Xuan paper before the ink brush wipes across it.
- [SCENE_TITLE] — Scene B bold reveal headline (default: "SILENT SUMMIT"). Bold editorial display typography unmasked dramatically inside the sweeping calligraphy ink wash.
- [SCENE_SUBLINE] — Scene B editorial monograph subtitle (default: "AUTUMN MONOGRAPH · EDITION IV"). Timeless spaced uppercase subtitle beneath [SCENE_TITLE] with zero calendar years or dates.
- [SEAL_MARK] — Chop seal stamp glyph (default: "墨韵"). Short 1–2 glyph poetic chop mark rendered inside the traditional square vermilion seal stamp.
- [INK_PIGMENT] — Default ink pigment key (default: "obsidian"). One of four curated mineral ink presets: obsidian, vermilion, indigo, or gold.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-ink-brush-transition-wipe-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/liquid-ink-brush-transition-wipe-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/liquid-ink-brush-transition-wipe-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
