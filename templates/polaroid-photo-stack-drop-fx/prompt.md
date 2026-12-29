# Polaroid Photo Stack Drop FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic (`renderAt(t)`) tactile instant-photo stack drop and scatter motion studio for [BRAND], crafted for vlogs, recaps, and lookbooks. Five crisp warm-white-bordered procedural vector photo frames drop onto a woven warm linen table (#EAE2D3) with elevation-coupled cast shadows, angular inertia overshoot, cursive handwritten caption ink reveals, and soft Web Audio cardstock slap foley—with 3–4 prints already cleanly landed and composed by t = 0.5s–0.9s (zero blank initial frames), live editable captions and table tint, clean 1440px desktop and 390px mobile responsiveness, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: Video creators, vloggers, lookbook art directors, motion designers, and creative developers producing warm tactile photo-drop intros and editorial recap overlays.
- Goal: Render a rich, zero-blank-frame, deterministic 60fps instant-photo stack drop canvas occupying 85%+ of the viewport with genuine physical shadow convergence, editable captions and table tints, offline 60fps WebM and 2x PNG export, and zero external assets.
- Tone: Warm archival linen, tactile cardstock weight, nostalgic editorial collage craft, sunlit calmness, and crisp analog film charm.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/caveat (OFL), @fontsource/fraunces (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/caveat (weights 500, 600), @fontsource/fraunces (weights 500, 600), @fontsource/plus-jakarta-sans (weights 500, 600, 700), and @fontsource/jetbrains-mono (weights 400, 500) locally in src/main.tsx and await document.fonts.ready before painting the first canvas frame.
  - Centralize default brand ([BRAND]), series subtitle ([SERIES_SUBTITLE]), all five editable photo captions ([CAPTION_ONE], 'Harbor Espresso', [CAPTION_THREE], 'Terracotta Roofs', [CAPTION_FIVE]), table tint presets, scatter layout presets, and aspect ratios in src/content.ts.
  - Build five bespoke procedural mid-century editorial vector illustration renderers in src/engine/vectorScenes.ts drawn purely with HTML5 Canvas 2D paths, gradients, and deterministic analog grain (coastal ferry lighthouse, overhead cafe espresso, cedar mountain trail, Mediterranean terracotta arches, and golden-hour sailboat cove).
  - Build the deterministic 60fps Canvas 2D motion engine in src/engine/renderPhotoStackFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live playback, scrubbing, 2x PNG snapshots, and 60fps WebM captures are 100% pixel-identical.
  - Synthesize soft cardstock slap Web Audio foley (band-pass filtered noise transient + muted low-mid table thump with deterministic per-card tonal pitch nuance) in src/engine/sound.ts, muted by default and unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Editorial journal or vlog title (default: "Sunlit Journal"). Fictional editorial title stamped subtly in the upper-left corner of the linen table stage.
- [SERIES_SUBTITLE] — Short lookbook or recap subtitle (default: "Coastal Field Notes"). Concise 2–4 word series label with zero calendar dates or years.
- [CAPTION_ONE] — First instant-print handwritten caption (default: "Morning Ferry"). Handwritten caption revealed on the lower paper chin of Print 1.
- [CAPTION_THREE] — Third instant-print handwritten caption (default: "Cedar Trail"). Handwritten caption revealed on the lower paper chin of Print 3.
- [CAPTION_FIVE] — Hero fifth instant-print caption (default: "Golden Hour"). Handwritten caption revealed on the hero top instant print.
- [TABLE_TINT] — Default linen table background hex (default: "#EAE2D3"). Warm table backdrop hex (e.g. #EAE2D3 Warm Linen, #DFD6C5 Oat Canvas, #2D231C Walnut Desk).
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/polaroid-photo-stack-drop-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/polaroid-photo-stack-drop-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/polaroid-photo-stack-drop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
