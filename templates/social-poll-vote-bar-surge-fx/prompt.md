# Social Poll Vote Bar Surge FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps frosted-daylight & tonal-expressive short-form video poll overlay motion studio occupying 85%+ of the viewport, featuring a translucent frosted-glass poll card with specular rim lighting, bold question prompt, three rounded tactile option bars, a choreographed tap ripple selection, surging elastic percentage bar fills, rolling tabular vote counter, celebratory winner checkmark particle burst, synthesized Web Audio pop and surge chimes, Transparent/Solid backdrop presets, watermark-free 60fps WebM and 2x PNG local export, and live Web / HyperFrames / Remotion code snippets.

- Audience: Short-form video editors, content creators, podcast producers, product marketers, and course educators adding crisp transparent poll overlays to videos.
- Goal: Deliver a tactile, ultra-legible, transparent-ready 60fps frosted poll surge studio whose card, tap ripple, surging percentage bars, and winner checkmark burst look sharp right at t=0.8s–1.5s, adapt cleanly across 16:9, 9:16, and 1:1 on both 1440x900 desktop and 390x844 mobile, export local 60fps WebM and 2x PNG with real alpha, and output live Web / HyperFrames / Remotion code.
- Tone: Airy sunlit frosted glass meets playful tonal-expressive energy: luminous translucent layers, crisp electric iris and coral accents, bouncy spring timing, and effortless legibility.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 600, 700, 800), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 600, 700) locally in src/main.tsx and await document.fonts.ready before initial canvas render.
  - Centralize default brand badge, poll question, three editable poll options (Kinetic Typography 62%, 3D Glass Product Loop 24%, Editorial Analog Film 14%), winning index, total vote count, expressive tonal accent swatches, and backdrop presets in a single src/content.ts file.
  - Build a deterministic HTML5 Canvas 2D renderer in src/engine/renderPollSurgeFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, timeline scrubbing, 2x PNG export, and 60fps WebM capture stay 100% frame-identical with zero Math.random() calls (compute particle burst angles and distances deterministically from index).
  - Synthesize playful Web Audio API foley (crisp tactile bubble-pop tap at selection, smooth upward tonal pitch shimmer during bar surge, and bright two-note marimba checkmark lock chime) in src/engine/sound.ts, unlocked strictly on user gesture.
  - Implement live parameter-synced code generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Creator or channel badge (default: "PULSE STUDIO"). Fictional creator studio, podcast, or channel name displayed inside the live poll header pill (never a real social network name).
- [POLL_QUESTION] — Poll question headline (default: "Which visual style wins your next launch film?"). Concise 1–2 line poll question displayed prominently at the top of the frosted poll card.
- [TOTAL_VOTES] — Total votes figure (default: "12840"). Integer vote count that rolls smoothly from 0 up to the formatted tally in the card footer (no dates or timestamps).
- [ACCENT_COLOR] — Winning bar accent hex (default: "#5B4CFF"). Vibrant expressive tonal fill color for the winning vote bar gradient, live pulse pill, and tap ripple.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/social-poll-vote-bar-surge-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/social-poll-vote-bar-surge-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/social-poll-vote-bar-surge-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
