# Countdown 3-2-1 Cinema Leader FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic modern monochrome cinema countdown opener for [BRAND] (finale '[FINALE_HEADLINE]', subtitle '[SUBTITLE]', leader stamp '[REEL_CODE]', accent [ACCENT_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). Crisp precision optical crosshairs, dual concentric calibration rings, a clockwise sweeping 360-degree radar arc, subtle deterministic silver-halide grain, and oversized tabular 3-2-1 numerals are clearly visible from t=0.3s, culminating in an energetic dual-blade mechanical shutter reveal into the customizable editorial finale headline with optional Web Audio 1000Hz studio sync beeps. Includes live editing, Obsidian Dark / Transparent Alpha / Negative Paper stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Film editors, product launch directors, keynote speakers, live stream producers, and creative engineers needing a razor-sharp monochrome 3-2-1 cinema countdown opener and transparent video overlay.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D modern cinema countdown studio where the crosshair frame, radar sweep, and oversized numeral 3 are already luminous, crisp, and centered from t=0.3s-0.85s (zero blank frames), scales cleanly on 1440x900 desktop and 390x844 mobile with zero clipping or pill overlap, exports true-alpha 60fps WebM and 2x PNG locally, and makes zero external network requests.
- Tone: Razor-sharp monochrome editorial cinema: silver-halide obsidian depth, architectural Swiss viewfinder crosshairs, monumental high-contrast typography, mechanical shutter precision, and crisp studio discipline.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/cormorant-garamond (OFL-1.1), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/cormorant-garamond, @fontsource-variable/space-grotesk, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [FINALE_HEADLINE], [SUBTITLE], [REEL_CODE], [ACCENT_COLOR]), 4 monochrome-editorial accent presets (Silver White #F4F4F0, Tally Red #EF4444, Tungsten Amber #F59E0B, Ice Silver #CBD5E1), shutter style modes ('iris-blades', 'split-gate'), backdrop modes ('dark', 'transparent', 'paper'), and aspect ratios ('16:9', '1:1', '9:16') in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D cinema countdown engine in src/engine/renderCinemaLeaderFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependencies (using a seeded frame-hashed PRNG for subtle deterministic silver-halide film grain and tiny dust specks), and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Scale the dual concentric calibration rings (`outerR = min(width, height) * 0.30`), outer viewfinder L-brackets (`inset >= 5.5%`), sweeping radar conic wedge, oversized centered 3-2-1 numerals, and auto-fitted finale editorial headline (`ctx.measureText` dynamic fit) cleanly so every corner index and shutter blade stays razor-sharp with zero clipping or pill overlap on both 1440x900 desktop and 390x844 mobile.
  - Synthesize crisp classic 1000Hz studio sync beeps (55ms smooth enveloped sine pulses on countdown ticks 3, 2, 1 plus a punchy dual-harmonic mechanical shutter snap & reveal tone at t = 3.00s) purely via Web Audio API in src/engine/sound.ts, strictly muted by default and unlocked only after an explicit user click.
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 5.5s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional cinema studio or producer (default: "MONOLITH STUDIO"). Invented studio or production house name shown in the top-left viewfinder telemetry and finale kicker.
- [FINALE_HEADLINE] — Post-shutter finale headline (default: "NOW STREAMING"). Bold 1-3 word editorial headline revealed dynamically after the 3-2-1 shutter snap.
- [SUBTITLE] — Editorial finale subtitle (default: "FEATURE PRESENTATION · REEL A"). Concise tracked uppercase subtitle beneath the finale headline (strictly NO calendar years).
- [REEL_CODE] — Viewfinder reel & rate stamp (default: "REEL 01 · 60FPS"). Short technical cinema leader designation in the top-right viewfinder corner.
- [ACCENT_COLOR] — Primary radar & cue highlight hex (default: "#F4F4F0"). Monochrome silver-white or cinema tally accent driving the radar sweep hand, cue flash ring, and shutter edge glint.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/countdown-3-2-1-cinema-leader-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/countdown-3-2-1-cinema-leader-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/countdown-3-2-1-cinema-leader-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
