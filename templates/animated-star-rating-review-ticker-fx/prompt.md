# Animated Star Rating Review Ticker FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 60fps social-proof star rating slam and animated frosted-glass review ticker motion studio for [BRAND]. Features five faceted metallic gold stars dropping sequentially with spring bounce and pentatonic Web Audio chimes, a rolling tabular score odometer locking onto [RATING_SCORE] / 5.0 with [REVIEW_COUNT], a floating frosted-glass featured quote card, a continuous seamless review ticker ribbon, transparent/solid backdrop toggle, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code export.

- Audience: Performance marketers, SaaS founders, video editors, and creative developers producing high-conversion 60fps social-proof clips, ad overlays, and app launch reels.
- Goal: Present a warm, luminous, conversion-ready 60fps star-rating burst and glass review ticker occupying 85%+ of the viewport on load, with instant live text/score editing and alpha-ready WebM, PNG, and code exports.
- Tone: Warm humanist SaaS, tactile frosted glass, luminous metallic gold, poised, and trustworthy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure Vite with base: './' and build.sourcemap: false so all static assets bundle cleanly with relative paths and no exposed source maps.
  - Import @fontsource/fraunces (500, 600, 700), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before painting Canvas 2D typography.
  - Centralize all default copy, variable bindings ([BRAND], [RATING_SCORE], [REVIEW_COUNT], [FEATURED_QUOTE], [REVIEW_AUTHOR], [AUTHOR_ROLE]), ticker review items, theme presets, and code export templates inside src/content.ts.
  - Implement the deterministic 60fps Canvas 2D renderer in src/engine/ratingRenderer.ts exporting renderAt(ctx, width, height, elapsedSec, state) with a seeded Mulberry32 PRNG for golden glint sparkles (zero Math.random() inside the render loop).
  - Implement browser-native export helpers in src/engine/exporter.ts for deterministic 60fps WebM video capture (offscreen canvas + captureStream(60) + MediaRecorder with vp9/vp8 fallback) and crisp 2x high-DPI PNG still download preserving alpha transparency when Transparent Backdrop mode is active.
  - Implement an ascending pentatonic Web Audio chime synthesizer in src/engine/chimeAudio.ts playing delicate warm bell harmonics synced to each star impact and a gentle lock-in chord when the odometer settles — strictly initialized on explicit user click.
  - Expose window.__MOTION_STUDIO__ with renderAt(tNorm), setPlaying(bool), and getState() for deterministic scrubbing and automated frame verification.

## Variables
- [BRAND] — Fictional product or workspace name (default: "Loomleaf"). Original invented product name displayed in the subtle glass verification tag and code export header
- [RATING_SCORE] — Target star rating score out of 5.0 (default: "4.9"). Decimal rating between 3.5 and 5.0 rendered by the rolling odometer and fractional 5th star fill
- [REVIEW_COUNT] — Verified review tally label (default: "2,840 verified reviews"). Concise count label beside the rating score (no platform names or calendar dates)
- [FEATURED_QUOTE] — Hero customer quote inside frosted glass card (default: "Cut our client handoff time in half on week one. Every workflow feels calm and deliberate."). 1–2 punchy sentences displayed inside the featured floating glass card
- [REVIEW_AUTHOR] — Fictional customer name (default: "Nadia Halstead"). Invented reviewer name paired with a procedural monogram avatar
- [AUTHOR_ROLE] — Reviewer title and fictional studio (default: "Operations Lead · Cinder Loom"). Short role and fictional company displayed under the reviewer name
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/animated-star-rating-review-ticker-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/animated-star-rating-review-ticker-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/animated-star-rating-review-ticker-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
