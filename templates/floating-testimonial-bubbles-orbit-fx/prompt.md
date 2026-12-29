# Floating Testimonial Bubbles Orbit FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps frosted-daylight 3D floating testimonial speech-bubbles motion studio where four translucent glass customer praise cards pop in along soft orbital depth arcs around a luminous central brand badge, float with gentle parallax bobbing and sequential highlight glows, trigger synthesized glass-chime Web Audio, support Transparent/Solid backdrop switching, export watermark-free 60fps WebM and 2x PNG locally, and provide Web / HyperFrames / Remotion code snippets.

- Audience: SaaS founders, app growth marketers, product designers, and motion makers building crisp social-proof segments for launch videos and promo reels.
- Goal: Render an airy, high-DPI deterministic 60fps floating review bubbles orbit canvas occupying 85%+ of the viewport with live editing of 4 quotes and brand badge, frame-accurate scrubbing, genuine transparent WebM/PNG export, zero clipping on 390px mobile, and zero external requests.
- Tone: Frosted daylight optical glass with tonal expressive warmth: luminous translucent bubble surfaces, subtle pastel atmospheric blooms, refined depth arcs, and effortless buoyant motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize default brand name, rating badge text, all 4 editable testimonial quotes + author names + role labels + tonal color chips, curated accent presets, backdrop presets, and aspect ratios in src/content.ts.
  - Build a deterministic HTML5 Canvas 2D 2.5D/3D depth renderer in src/engine/renderReviewOrbitFx.ts exposing renderAt(ctx, width, height, tSeconds, config) with back-to-front depth sorting so live 60fps playback, timeline scrubbing, 2x PNG snapshots, and 60fps WebM MediaRecorder captures produce pixel-identical frames.
  - Synthesize airy crystalline glass marimba chimes and gentle bubble-pop harmonics in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Central brand badge name (default: "TideNote"). Fictional product name featured inside the central frosted glass emblem badge.
- [RATING_BADGE] — Central social proof chip (default: "4.9 ★ · 2,400+ Teams"). Short aggregate rating & team count pill displayed inside the central badge (no dates or years).
- [QUOTE_1] — Testimonial bubble 1 quote (default: "Cut our weekly sync wrap-up from an hour to two minutes."). Concise customer praise quote displayed in floating speech-bubble 1.
- [QUOTE_2] — Testimonial bubble 2 quote (default: "Every action item lands clean, tagged, and ready to ship."). Concise customer praise quote displayed in floating speech-bubble 2.
- [QUOTE_3] — Testimonial bubble 3 quote (default: "The calmest tool our design team opens every morning."). Concise customer praise quote displayed in floating speech-bubble 3.
- [ACCENT_COLOR] — Primary tonal accent hex (default: "#3B82F6"). Primary highlight glow hue for the central brand emblem ring, active speech-bubble halo, and orbital pulse arcs.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/floating-testimonial-bubbles-orbit-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/floating-testimonial-bubbles-orbit-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/floating-testimonial-bubbles-orbit-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
