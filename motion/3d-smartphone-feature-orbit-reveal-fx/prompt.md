# 3D Smartphone Feature Orbit Reveal FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome studio-stage 60fps deterministic 3D product orbit reveal motion effect for [BRAND] featuring [PRODUCT_NAME] (kinetic headline '[CAPTION_TITLE]', subtitle '[TAGLINE]', luminous accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). An unbranded architectural titanium-glass smartphone slab rotates through a dramatic studio rim-light and specular glass sweep while three depth-sorted frosted glass feature callout cards detach smoothly in parallax depth with precision hairline leader tethers. Opens directly on the hero peak frame (t = 1.80s) with razor-sharp typography, consistent feature callout values, and zero blank intro frames. Supports 16:9 widescreen and 9:16 vertical reel layouts, Obsidian / Graphite / Transparent Alpha backdrops, live editing of all text and feature metrics, watermark-free local 60fps MediaRecorder WebM and 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a collapsed bottom-right data-vf-stage-chrome floating pill and drawer.

- Audience: Product marketers, motion designers, startup founders, app creators, and creative engineers producing high-craft hardware or mobile app launch reels for 16:9 keynotes and 9:16 social feeds.
- Goal: Deliver a rock-solid 60fps deterministic Canvas 2D projective 3D hardware orbit reveal studio that opens immediately on a luminous, complete hero peak composition (zero blank frames, consistent KPI values across every timestamp t), adapts cleanly across 16:9 and 9:16 on both 1440x900 desktop and 390x844 mobile without overlap or clipping, exports crisp 60fps WebM and 2x PNG locally, and makes zero external network requests.
- Tone: Cinematic industrial design showcase: deep studio obsidian contrast, brushed champagne-titanium precision, refractive frosted glass parallax depth, crisp glacier-cyan optical highlights, and disciplined Swiss technical typography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial high-DPI canvas painting.
  - Centralize all editable defaults ([BRAND], [PRODUCT_NAME], [CAPTION_TITLE], [TAGLINE], [ACCENT_COLOR]), the three fixed-consistency feature callout specs (120 Hz Fluid Optics / Edge-to-edge micro-luminance, 0.4 ms Neural Core / Zero-latency spatial compute, 48 hr Solid-State Cell / Ceramic thermal architecture), 4 cinematic color presets (Glacier Titanium #38BDF8 / #E8C99B, Cobalt Prism #60A5FA / #A78BFA, Solar Amber #F59E0B / #FDE68A, Emerald Optics #34D399 / #6EE7B7), backdrop modes ('dark', 'graphite', 'transparent'), and aspect ratios ('16:9', '9:16') in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D projective 3D motion engine in src/engine/renderPhoneOrbitFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependencies, and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Implement true 3D projective math in Canvas 2D for an unbranded architectural rounded-rectangle titanium-glass slab: multi-slice extruded chamfered metallic titanium side bands with moving directional rim-light sheen, recessed matte-obsidian display glass with subtle single centered micro-dot sensor (NO recognizable commercial camera islands or wide pill notches), animated luminescent harmonic waveform + spatial orbital ring UI inside the screen showing [PRODUCT_NAME], sweeping diagonal specular glass reflection, soft floor ambient glow, and three depth-sorted frosted-glass feature callout cards with crisp hairline leader tethers and glowing edge anchor dots.
  - Compute responsive layout coordinates inside renderAt() for both 16:9 landscape and 9:16 vertical reel modes with dynamic text fitting (ctx.measureText) so the kinetic headline lockup, orbiting 3D slab, and all three floating glass feature cards stay sharply legible, well-separated, and strictly free of overlap or edge clipping on 1440x900 desktop and 390x844 mobile (preserving >= 76px vertical clearance above the bottom-right control pill).
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional hardware studio name (default: "AETHER LABS"). Invented hardware brand shown as the tracked uppercase kicker above the kinetic headline.
- [PRODUCT_NAME] — Fictional smartphone model name (default: "VORTEX ONE"). Unbranded product model name displayed subtly inside the glowing slab screen UI.
- [CAPTION_TITLE] — Kinetic hero caption headline (default: "SCULPTED IN TITANIUM"). Short 2-4 word display headline framed cleanly on the studio stage.
- [TAGLINE] — Supporting launch subtitle (default: "PRECISION GLASS ARCHITECTURE"). Concise tracked uppercase subtitle beneath the kinetic caption headline (strictly NO calendar years).
- [ACCENT_COLOR] — Primary specular optical glow hex (default: "#38BDF8"). Luminous accent color driving the screen aurora wave, leader tether anchor dots, and glass card border highlights.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-smartphone-feature-orbit-reveal-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/3d-smartphone-feature-orbit-reveal-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-smartphone-feature-orbit-reveal-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
