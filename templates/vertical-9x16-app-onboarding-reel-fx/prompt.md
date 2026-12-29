# Vertical 9x16 App Onboarding Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic vertical 9:16 social-ready app launch & onboarding promo reel studio for [BRAND] exposing renderAt(t) and window.__VF_RENDER_AT__(t). Set on a luminous frosted-daylight glass stage with playful pastel blooms, a sleek minimal geometric mobile screen and bold kinetic headline are already crisp and vibrant by t=0.4s as the reel cycles seamlessly through 3 crisp vector mobile UI feature scenes with animated pointer tap ripples, elastic spring transitions, and gesture-unlocked Web Audio tap pops. Includes editable app name/hooks/CTA/palette, 9:16 / 1:1 / 16:9 framing, Transparent/Solid backdrop toggle, watermark-free 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs.

- Audience: Indie mobile app developers, product marketers, startup founders, and UI motion designers producing crisp vertical short-form app promos and social launch clips.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D vertical app onboarding reel studio whose framed mobile screen and kinetic headline are crisp by t=0.4s-0.8s, adapting cleanly across both 1440px desktop and 390px mobile with zero overflow, zero overlapping pills, local WebM/2x PNG export, and zero external requests.
- Tone: Frosted daylight optical glass with joyful playful clarity: airy porcelain light, translucent floating cards, tactile pastel accents, buoyant elastic motion.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono directly in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [HOOK_1], [HOOK_2], [HOOK_3], [CTA_LABEL], [ACCENT_COLOR]), the 3 procedural mobile UI feature scene labels and metrics, curated playful daylight palette presets, backdrop presets ('daylight', 'dark', 'transparent'), aspect ratios ('9:16', '1:1', '16:9'), and copy inside src/content.ts.
  - Build the deterministic HTML5 Canvas 2D motion renderer in src/engine/renderOnboardingReelFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls, and register window.__VF_RENDER_AT__ = (t: number) => void on mount so automated verification or scrubbers can render any exact second cleanly.
  - Synthesize gentle crystalline glass tap pops and buoyant ascending scene-transition chimes in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction and muted by default.
  - Build live parameter-synced code snippet generators for Web (Canvas/HTML), HyperFrames (deterministic 9.0s timeline), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — App name (default: "BloomStep"). Fictional mobile app name shown in the floating brand pill and launch-ready finale card.
- [HOOK_1] — Scene 1 kinetic headline (default: "One tap locks your focus"). Bold short hook headline displayed during Scene 1 (Tap & Lock Rituals).
- [HOOK_2] — Scene 2 kinetic headline (default: "Watch small wins compound"). Bold short hook headline displayed during Scene 2 (Live Rhythm Insights).
- [HOOK_3] — Scene 3 kinetic headline (default: "Ready in seconds, every day"). Bold short hook headline displayed during Scene 3 (Launch & Share Finale).
- [CTA_LABEL] — Finale CTA button copy (default: "Start Free Flow"). Primary button text tapped by the animated pointer in Scene 3.
- [ACCENT_COLOR] — Primary playful accent hex (default: "#2563EB"). Primary accent hue driving active highlights, pointer tap ripples, chart gradient, and CTA fill.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/vertical-9x16-app-onboarding-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/vertical-9x16-app-onboarding-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/vertical-9x16-app-onboarding-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
