# Morphing KPI Counter Bar Race FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure zero-chrome studio-stage 60fps deterministic data storytelling motion effect for [BRAND] showcasing '[METRIC_TITLE]' (unit format '[KPI_FORMAT]', surging champion series '[LEADER_SERIES]', primary accent [ACCENT_COLOR]) powered by an exported renderAt(ctx, width, height, tSeconds, config) Canvas 2D engine and window.__VF_RENDER_AT__(t). Pairs an oversized rolling odometer hero KPI counter with five horizontal racing bars executing damped spring rank-overtaking swaps, a glowing leader trail, dynamic gridlines, animated milestone callout banners, and a timeless phase progress ruler (zero calendar years or dates). Guarantees exact mathematical consistency between the hero odometer total and the sum of the five bar values at every t. Includes a 16:9 & 9:16 switcher, local watermark-free 60fps WebM and 2x PNG export, editable series labels & palette presets, and live Web / HyperFrames / Remotion code snippets folded inside one bottom-right data-vf-stage-chrome pill and collapsible Studio drawer.

- Audience: SaaS founders, product marketers, finance explainer creators, motion designers, and creative engineers producing high-impact launch reels, investor recaps, and data storytelling clips.
- Goal: Deliver a broadcast-grade 60fps deterministic Canvas 2D racing bar & odometer KPI studio that opens cleanly on its illuminated hero peak showcase frame (t = 5.60s) with crisp, zero-overlap typography, maintains rich visual composition across every frame of the 8-second loop (zero blank frames), enforces exact arithmetic consistency at every timestamp t, scales crisply across 16:9 and 9:16 on both 1440x900 desktop and 390x844 mobile, and makes zero external network requests.
- Tone: Broadcast-grade dark editorial futurism: obsidian telemetry depth, high-contrast tabular numerals, luminous electric-cyan leader trails, razor-sharp hairline gridlines, and confident spring-damped rank choreography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1), @fontsource-variable/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/jetbrains-mono, and @fontsource-variable/inter in src/main.tsx and await document.fonts.ready before initial canvas painting so tabular numerals and headlines measure accurately.
  - Centralize all default variables ([BRAND], [METRIC_TITLE], [KPI_FORMAT], [LEADER_SERIES], [ACCENT_COLOR]), the 5 editable fictional series tracks (starting with [LEADER_SERIES] plus Vektor Cloud, Nordic Mesh, Strata Ops, and Lumen Edge), 4 futuristic editorial accent presets (Electric Cyan #22D3EE, Amber Flare #F59E0B, Emerald Surge #34D399, Violet Telemetry #A78BFA), backdrop modes ('obsidian', 'pitch', 'transparent'), and aspect ratios ('16:9', '9:16') in src/content.ts.
  - Build the deterministic 60fps HTML5 Canvas 2D motion renderer in src/engine/renderBarRaceFx.ts exporting renderAt(ctx, width, height, tSeconds, config) and DURATION_SECONDS = 8.0 with ZERO Math.random() calls and ZERO WebGL dependencies, and mount window.__VF_RENDER_AT__ = (t: number) => void on startup.
  - Compute each series value analytically from smooth piecewise cubic/Hermite trajectories at t so every overtake rank swap uses smooth continuous rank interpolation (smoothstep blending of vertical slot indices with subtle spring overshoot) and compute the hero odometer total strictly as total(t) = sum(values) rounded to two decimals so displayed bar values and the hero KPI counter are 100% mathematically consistent at every frame.
  - Implement crisp vertically-masked rolling odometer digit columns for the hero KPI total so digits transition smoothly across decimal crossings while remaining razor-sharp and fully opaque on settled frames (zero muddy ghosting or clipped currency symbols).
  - Design dedicated responsive geometry layouts inside renderAt() for both 16:9 widescreen (editorial header band + right-aligned milestone callout over full-width racing tracks) and 9:16 vertical reel (stacked centered odometer hero, compact milestone pill, and high-legibility stacked label-above-bar tracks) so 1440x900 desktop and 390x844 mobile both render with generous breathing room and zero text collisions.
  - Build live parameter-synced code generators for Web (standalone HTML5 Canvas script using local/system font fallbacks with ZERO CDN URLs), HyperFrames (deterministic 8.0s loop), and Remotion (60fps TSX composition using useCurrentFrame) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional studio or platform name (default: "KINETIC LEDGER"). Invented company or broadcast telemetry brand shown in the canvas header kicker (never a real brand).
- [METRIC_TITLE] — Hero KPI metric headline (default: "ANNUALIZED RUN RATE"). Concise 2-4 word uppercase metric headline above the rolling odometer counter (no calendar years).
- [KPI_FORMAT] — Hero KPI unit format (default: "$M"). Short display format token such as '$M' (renders $18.42M), '$K', 'M', or 'GW' applied consistently to the hero odometer and every racing bar.
- [LEADER_SERIES] — Surging champion series name (default: "Helix Core"). Fictional top-performing product or segment that overtakes rivals to claim Rank #1 with the glowing leader trail.
- [ACCENT_COLOR] — Primary leader trail & highlight hex (default: "#22D3EE"). Primary luminous accent driving the Rank #1 bar gradient, leader particle trail, milestone pulse, and active phase indicator.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/morphing-kpi-counter-bar-race-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/motion/morphing-kpi-counter-bar-race-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/morphing-kpi-counter-bar-race-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
