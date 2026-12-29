# App Feature Bullet Pop Showcase FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic mobile app feature callout motion graphics studio for [BRAND] ('[HEADLINE]') exposing renderAt(t) and window.__VF_RENDER_AT__(t). On a luminous frosted-daylight glass canvas, an angled minimalist frosted-glass mobile showcase frame is already crisp and centered by t=0.4s-0.5s while four kinetic feature callout badges ([BULLET_1], [BULLET_2], [BULLET_3], [BULLET_4]) with spring-drawn emerald checkmarks pop smoothly around it in a seamless 6.0-second loop. Includes live editable headline and bullets, 16:9 and 9:16 aspect switcher, Frosted Daylight / Deep Slate / Transparent Alpha backdrop toggle, watermark-free 60fps WebM & 2x PNG local export, and Web / HyperFrames / Remotion code tabs inside a compact bottom-right data-vf-stage-chrome control pill.

- Audience: Mobile product founders, indie app makers, product marketers, and motion engineers creating crisp product-launch callout videos, changelog promos, and transparent overlay clips.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D app feature showcase motion studio whose angled glass viewport and hero headline are already crisp and luminous by t=0.4s-0.8s (zero blank frames), cleanly responsive across 1440px desktop and 390px mobile with zero clipped text or overlapping pills, genuine alpha WebM/2x PNG export, and zero external requests.
- Tone: Frosted daylight architectural glass with minimal Scandinavian clarity: luminous porcelain light, crisp translucent elevation slabs, precision emerald checkmarks, and buoyant spring choreography.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/plus-jakarta-sans, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [HEADLINE], [BULLET_1], [BULLET_2], [BULLET_3], [BULLET_4]), accent swatches (Cobalt Glass #2563EB, Mint Signal #10B981, Iris Bloom #6366F1, Coral Pop #F43F5E), backdrop presets ('daylight', 'dark', 'transparent'), aspect ratios ('16:9', '9:16'), and procedural mobile preview metrics (strictly zero calendar dates or years) inside src/content.ts.
  - Build the deterministic HTML5 Canvas 2D motion renderer in src/engine/renderFeatureShowcaseFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls, and register window.__VF_RENDER_AT__ = (t: number) => void on mount so automated verification or scrubbers can paint any exact second deterministically.
  - Auto-select responsive default aspect framing ('16:9' when window.innerWidth >= 768, '9:16' when < 768 until explicitly switched by the user) and compute all badge positions, font sizes, and safe padding dynamically from canvas (width, height) using ctx.measureText so ZERO labels clip or collide on 1440x900 desktop or 390x844 mobile.
  - Synthesize soft glassy spring pop clicks and subtle checkmark chimes in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction and muted by default.
  - Build live parameter-synced code snippet generators for Web (Canvas/HTML), HyperFrames (deterministic 6.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional mobile app name (default: "Clearline"). Short invented app name rendered in the floating eyebrow badge and inside the glass viewport header.
- [HEADLINE] — Hero launch headline (default: "Ship calmer mobile flows"). Concise 3–5 word hero showcase title displayed cleanly above the angled glass viewport.
- [BULLET_1] — Feature callout badge 1 (default: "Offline-first instant sync"). Top-left (or first) kinetic frosted callout pill with animated checkmark.
- [BULLET_2] — Feature callout badge 2 (default: "Zero-latency gesture nav"). Top-right (or second) kinetic frosted callout pill with animated checkmark.
- [BULLET_3] — Feature callout badge 3 (default: "Adaptive glass typography"). Bottom-left (or third) kinetic frosted callout pill with animated checkmark.
- [BULLET_4] — Feature callout badge 4 (default: "One-tap privacy lock"). Bottom-right (or fourth) kinetic frosted callout pill with animated checkmark.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Frosted Daylight Mist `#F3F6FB` — Default bright minimal studio stage backdrop with subtle translucent ambient light blooms
- Optical Frost Surface `#FFFFFF` — Angled frosted-glass mobile viewport slab, floating feature callout badges, and Studio control surfaces
- Glass Rim Hairline `#D9E2F1` — Crisp specular 1px glass edge stroke, dashed connector stems, and subtle inner UI card borders
- Daylight Cobalt Accent `#2563EB` — Default primary accent driving brand eyebrow badge, active progress sparkline, connector pins, and active highlight sweeps
- Emerald Spring Check `#10B981` — Animated spring-drawn checkmark circles inside every popped feature callout badge and verified status dots
- Iris Daylight Aura `#6366F1` — Restrained secondary ambient bloom tint and subtle inner mobile chart gradient stop
- Deep Slate Headline `#0F172A` — High-contrast hero headline typography, feature badge copy, and primary inner viewport numerals
- Cool Graphite Meta `#526077` — Muted secondary micro-captions, timecode readouts, and drawer labels
- Deep Studio Slate `#0B1120` — Optional dark optical glass stage preset for high-contrast dark-mode promo exports

### Typography
- Hero Showcase Headline, Brand Pill & Inner Viewport Title: Plus Jakarta Sans Variable (OFL), weights 600/700/800
- Feature Callout Badges, Inner App Cards & Studio Controls: Inter Variable (OFL), weights 400/500/600
- Metric Chips, Timeline Scrubber Timecode & Code Export Tabs: JetBrains Mono Variable (OFL), weights 500/600

### Layout & motion
- Spacing: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). In 16:9 mode on desktop (1440x900), the crisp showcase composition spans 86%+ of the stage cleanly centered with generous perimeter padding so the top headline, angled central glass viewport, and 4 flanking callout badges never collide or clip. In 9:16 vertical mode and on 390x844 mobile, the layout cleanly stacks the brand pill + headline above the centered angled glass viewport and neatly places the 4 staggered callout badges with >= 14px horizontal safe margin and >= 72px bottom clearance above the floating control pill.
- Radius: 32px minimal architectural frosted-glass mobile viewport slab (pure flat geometric glass plate with extruded edge bevel and zero hardware notch or side buttons), 18px floating feature callout badges with circular 9999px emerald checkmark seals, 9999px brand pill and bottom-right corner control bar, 16px Studio popover drawer.
- Motion: Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 1.60s (all 4 kinetic badges snapped crisply into orbit around the glowing angled glass viewport for immediate full-craft framing). Crucially, t = 0.0s–0.5s ALREADY renders the hero headline, brand pill, and angled frosted-glass mobile viewport crisp, centered, and luminous at full visual clarity (zero blank intro frame or empty loop seam!), while Badge 1 pops cleanly at t = 0.15s–0.45s, Badge 2 at t = 0.40s–0.72s, Badge 3 at t = 0.70s–1.02s, and Badge 4 at t = 1.00s–1.32s so t = 0.4s–0.8s is always bold, lively, and unmistakable. When prefers-reduced-motion is active, hold statically at t = 2.40s.
- Motion: Continuous seamless breathing orbit: throughout 0.0s–6.0s, the angled frosted-glass mobile viewport floats smoothly on a gentle sinusoidal wave (`sin(2 * PI * t / 6.0)`) with a subtle -6.5deg architectural perspective tilt, extruded translucent glass side edge, soft grounded contact shadow, and a diagonal white specular glass sheen sweeping periodically across the face.
- Motion: Kinetic feature callout pop choreography: each of the 4 frosted callout badges springs outward from its viewport anchor pin with calibrated elastic overshoot (`scale 0.72 -> 1.04 -> 1.0`, crisp radial connector pin dot), immediately followed by a smooth 220ms emerald SVG-style stroke-path draw of its checkmark icon and a delicate emerald halo ring.
- Motion: Synchronized highlight wave (t = 1.8s to 5.2s): a luminous cobalt accent border shimmer and micro-elevation float glides sequentially across Badges 1 -> 2 -> 3 -> 4 in sync with the animated progress ring and sparkline pulse inside the glass mobile UI, then eases seamlessly back into t = 6.0s = 0.0s with zero jarring jump or blank frame.
- Imagery: 100% procedural high-DPI HTML5 Canvas 2D frosted-daylight glass motion art: soft minimal porcelain-cobalt ambient light blooms, extruded angled translucent frosted-glass mobile showcase plate (pure architectural geometry — zero smartphone camera cutouts, notches, dynamic islands, or OS status bars), crisp inner vector mobile app dashboard UI (flow card, smooth area sparkline, active toggle row, progress ring), 4 translucent glass callout badges with spring-drawn emerald checkmarks and fine anchor leader lines. Zero external images.

## Pages & Sections
### [BRAND] — App Feature Bullet Pop Showcase FX (`index.html`)
1. **Full-Viewport Frosted Glass App Showcase Motion Stage** — Fills 100vw x 100dvh with a crisp minimal Frosted Daylight canvas (#F3F6FB softly illuminated by airy cobalt and iris atmospheric glows; switchable to Deep Studio Slate #0B1120 or Transparent Alpha checkerboard preview with genuine alpha transparency preserved in exported WebM and 2x PNG). Renders the deterministic 60fps HTML5 Canvas 2D showcase at full devicePixelRatio featuring: (1) Clean top brand eyebrow pill (`[BRAND]`) + bold editorial headline (`[HEADLINE]`) with calibrated line-height and zero clipping; (2) Angled minimalist frosted-glass mobile showcase slab centered in the stage, displaying an extruded translucent glass rim, sweeping diagonal specular highlight, soft layered shadow, and live vector app preview inside (active task flow card, animated glowing spline metric curve, crisp live toggle pills, zero dates/years/OS clocks); and (3) Four translucent frosted-glass feature callout badges (`[BULLET_1]`, `[BULLET_2]`, `[BULLET_3]`, `[BULLET_4]`) popping smoothly with spring overshoot, animated emerald checkmark stroke draws, and subtle glowing anchor stems connecting each badge cleanly to the viewport. In 16:9 widescreen mode, badges flank the angled viewport cleanly (2 left, 2 right) with zero overlap; in 9:16 vertical mode and on 390x844 mobile, badges stack cleanly in a balanced 2x2 or crisp vertical cadence below the angled glass viewport with generous safe margins and zero text truncation. Clicking the canvas toggles Play/Pause. Registers `window.__VF_RENDER_AT__(t)` on mount for deterministic frame verification.
   Layout: Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Strict 0px horizontal overflow and zero overlapping pills at both 1440x900 desktop and 390x844 mobile.
   Motion: 60fps requestAnimationFrame timeline advancing `t = (t + dt * speed) % 6.0` starting smoothly at `t = 1.60s` on live load while guaranteeing `t = 0.4s-0.8s` already shows the crisp angled viewport, headline, and popping callout badges; fires subtle Web Audio spring pop chimes at each badge pop when unmuted after user gesture.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Enclosed inside ONE bottom-right wrapper carrying the mandatory `data-vf-stage-chrome` attribute so automated thumbnails and hover videos capture the pure motion stage cleanly while interactive users keep complete studio controls. Collapsed default state presents one airy frosted-glass floating pill bar containing: Play/Pause toggle, compact timeline scrubber with tabular monospace timecode (`01.6s / 06.0s`), quick `16:9` / `9:16` aspect toggle, Backdrop cycle button (`Daylight` / `Slate Dark` / `Transparent`), Web Audio mute/unmute toggle, and `Studio` drawer button. Expanding the Studio drawer opens a sleek frosted popover upward from bottom-right (capped at `max-h-[70vh] overflow-y-auto` and `min(360px, calc(100vw - 24px))` on 390px mobile) with 3 crisp tabs: (1) `Customize` — live text inputs for `[BRAND]`, `[HEADLINE]`, `[BULLET_1]`, `[BULLET_2]`, `[BULLET_3]`, `[BULLET_4]`, 4 curated accent swatches (`#2563EB`, `#10B981`, `#6366F1`, `#F43F5E`), Aspect switcher (`16:9` / `9:16`), Backdrop selector (`Frosted Daylight` / `Deep Slate` / `Transparent Alpha`), Playback Speed (`0.75x` / `1x` / `1.25x`), and Reset button; (2) `Export` — watermark-free `Export 60fps WebM` (full deterministic 0.0s–6.0s loop via `canvas.captureStream(60)` + `MediaRecorder` with live progress bar and genuine alpha channel in Transparent mode) and `Export 2x PNG` (instant high-DPI 2x PNG snapshot preserving alpha); and (3) `Code` — live parameter-synced `Web`, `HyperFrames`, and `Remotion` code tabs with one-click `Copy` button and confirmation state. Subtle optional `[CREDIT]` link (`'Template by VibeFather'` -> `https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx`) is tucked strictly inside the expanded Studio drawer footer.
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp frosted border, non-wrapping compact controls, and strict 0px horizontal overflow.
   Motion: 200ms cubic-bezier(0.22, 1, 0.36, 1) upward popover reveal; gentle tactile press feedback on pill buttons.

## Assets
- font: Self-hosted via @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/inter (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled into dist/.
- icon: Minimal corner control pill and Studio drawer icons imported from lucide-react (ISC license).
- image: 100% procedural high-DPI HTML5 Canvas 2D frosted-glass artwork: extruded angled geometric glass viewport, vector mobile preview UI, 4 floating callout badges, spring-drawn checkmarks, and specular glints (zero external images).

## Don'ts
- Do NOT render a blank, empty, or faded-out frame at t = 0.0s or t = 0.4s-0.8s; keep the hero headline, brand pill, and angled frosted-glass viewport crisp, luminous, and centered across the entire loop with early callout badge pops visible by t = 0.4s-0.8s.
- Do NOT draw recognizable commercial smartphone hardware silhouettes, camera notches, dynamic islands, hardware buttons, or real mobile OS status bars/clocks.
- Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Do NOT allow clipped headlines, truncated feature badges, overlapping callout pills, or corner pill overlap on EITHER 1440x900 desktop OR 390x844 mobile.
- Do NOT add permanent sidebars, outer top navbars, marketing paragraphs, or visible page footers outside the full-viewport motion stage.
- Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Do NOT mention any real app brands, app stores, phone makers, or competitor names anywhere in copy, code, or comments.
- Do NOT display any calendar years, release dates, or wall-clock dates anywhere in the viewport UI or studio controls.
- Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), or make any external CDN/network requests.

---
— Prompt by VibeFather · https://vibefather.ai/t/app-feature-bullet-pop-showcase-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
