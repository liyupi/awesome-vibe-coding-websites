# Isometric Mobile Screens Cascade FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps frosted-daylight & luminous-fintech motion studio rendering a sleek diagonal isometric wall of 6 floating beveled-glass mobile app UI screens cascading smoothly into staggered 3D depth formation with live procedural micro-animations, a sweeping diagonal optical specular rim light, synthesized Web Audio cascade foley, Transparent/Solid backdrop switching, watermark-free 60fps WebM and 2x PNG local export, and Web / HyperFrames / Remotion code snippets.

- Audience: Mobile app founders, fintech product teams, motion designers, and creative agencies crafting crisp multi-screen app launch trailers and showcase reels.
- Goal: Render a high-DPI, deterministic 60fps diagonal isometric 6-screen mobile UI cascade occupying 85%+ of the viewport with live brand and accent customization, frame-accurate scrubbing, genuine transparent WebM/PNG export, clean 390px mobile scaling, and zero external requests.
- Tone: Frosted daylight optical glass meets luminous fintech precision: layered translucent bevel slabs, radiant mesh light blooms, crisp tabular micro-UI craft, and fluid sweeping rim optics.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before painting the first canvas frame.
  - Centralize default brand name, tagline badge, hero subtitle, headline metric, delta chip, screen card titles, curated fintech accent presets, backdrop presets, and aspect ratios in src/content.ts.
  - Build a deterministic HTML5 Canvas 2D isometric renderer in src/engine/renderIsometricCascadeFx.ts exposing renderAt(ctx, width, height, tSeconds, config) that renders crisp offscreen high-DPI UI textures onto 6 extruded beveled-glass slabs projected cleanly in isometric space with back-to-front depth sorting so live playback, scrubbing, 2x PNG, and 60fps WebM export match pixel for pixel.
  - Synthesize soft tactile cascade drop ticks and an airy harmonic glass swell synced to the sweeping diagonal rim light in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Mobile app brand name (default: "SoraVault"). Fictional mobile app name shown in the floating title lockup and inside the primary card screens.
- [TAGLINE_CHIP] — Eyebrow category badge (default: "Mobile Treasury OS"). Concise 2–3 word pill badge displayed above the brand title.
- [HERO_SUBTITLE] — Supporting launch line (default: "Six live surfaces. One fluid ledger."). Short crisp subtitle rendered beneath the brand lockup.
- [PRIMARY_METRIC] — Hero screen headline figure (default: "$48,920"). Main balance or headline metric animated inside the featured Screen 1 overview card.
- [METRIC_DELTA] — Hero screen delta pill (default: "+6.4% Yield"). Short positive metric badge rendered beside the primary figure (no dates or years).
- [ACCENT_COLOR] — Primary fintech accent hex (default: "#2563EB"). Primary luminous accent hue driving active charts, glass rim reflections, virtual card glow, and highlight pills.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/isometric-mobile-screens-cascade-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/isometric-mobile-screens-cascade-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/isometric-mobile-screens-cascade-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
