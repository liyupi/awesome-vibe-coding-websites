# Ink Stamp Verified Seal Drop FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic tactile ink-seal impact motion overlay for [BRAND] ('[STAMP_LABEL]', '[SUBTITLE]', '[SERIAL_CODE]', ink hue [INK_COLOR]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A bold double-ruled geometric ink seal slams decisively onto a tactile warm-paper or dark-charcoal canvas with damped camera shake, crisp procedural halftone letterpress ink grain, and radial micro-splatter droplets clearly landed by t=0.75s with punchy synthesized Web Audio thud sound. Includes live stamp label/subtitle/hue editing, Warm Paper / Transparent Alpha / Dark Archival stage toggle, 16:9 / 1:1 / 9:16 switcher, watermark-free local 60fps WebM & 2x PNG export, and Web / HyperFrames / Remotion code tabs inside a bottom-right data-vf-stage-chrome pill.

- Audience: Editorial video editors, product reviewers, brand designers, indie founders, and creative engineers who need punchy, authentic rubber-ink verification stamps as transparent 60fps video overlays or crisp PNG assets.
- Goal: Deliver a deterministic 60fps high-DPI Canvas 2D ink-stamp impact studio that is already bold and legible on approach and cleanly landed with crisp halftone ink texture by t=0.75s (zero blank intro frames), stays crisp and centered with zero clipping or pill overlap on 1440x900 desktop and 390x844 mobile, exports genuine-alpha 60fps WebM and 2x PNG locally, and makes zero external network requests.
- Tone: Tactile Swiss-brutalist archival editorial: heavy cotton rag warmth, saturated vermilion press ink, razor-sharp double-rule geometry, honest letterpress grain, and decisive mechanical punch.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/space-grotesk, @fontsource-variable/inter, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize all default variables ([BRAND], [STAMP_LABEL], [SUBTITLE], [SERIAL_CODE], [INK_COLOR]), 4 tactile press-ink presets (Vermilion Seal #C8281E, Cobalt Archive #1D4ED8, Forest Stamp #15803D, Carbon Press #1A1918), stamp silhouette modes ('double-frame', 'notched-seal'), backdrop presets ('paper', 'transparent', 'dark'), and aspect ratios ('16:9', '1:1', '9:16') in src/content.ts.
  - Build the pure deterministic HTML5 Canvas 2D ink-stamp impact engine in src/engine/renderInkStampFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependencies (using a seeded hash PRNG for deterministic cotton paper fibers, offscreen letterpress halftone distress mask, and 26 radial ink micro-spatter droplets), and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Composite the distressed ink texture onto an offscreen stamp canvas using 'destination-out' seeded stipple & halftone dot perforations so genuine paper fibers (in Warm Paper/Dark mode) or genuine transparent alpha (in Transparent mode) show cleanly through every ink stroke and letterform.
  - Synthesize a punchy physical rubber-stamp thud (low-frequency sine pitch drop + short filtered noise paper slap) purely via Web Audio API in src/engine/sound.ts, strictly muted by default and unlocked only after an explicit user click.
  - Build live parameter-synced code generators for Web (standalone Canvas/HTML using local/system fonts, zero CDN URLs), HyperFrames (deterministic 5.0s loop), and Remotion (60fps TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional editorial authority or studio (default: "MERIDIAN PRESS"). Invented press, lab, or studio name printed along the top micro-band of the rubber stamp seal.
- [STAMP_LABEL] — Primary bold stamp headline (default: "VERIFIED"). Short 1-2 word uppercase impact headline pressed boldly across the center of the geometric seal.
- [SUBTITLE] — Lower verification subtitle (default: "AUDIT PASSED · TIER A"). Concise uppercase tracked monospace sub-caption inside the lower rule band of the seal.
- [SERIAL_CODE] — Fictional archival reference stamp (default: "REF-8402"). Short invented reference code stamped along the bottom edge (strictly NO calendar years).
- [INK_COLOR] — Primary press ink hex (default: "#C8281E"). Saturated letterpress ink color used for the double-ruled badge, distressed lettering, and micro-spatter.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Warm Archival Cotton `#F4EFE4` — Default warm-paper editorial studio canvas layered with subtle procedural cotton fiber grain
- Dossier Specimen Card `#FBF8F1` — Subtle inner archival specimen sheet framing the stamped seal with blind-ruled registration guides
- Vermilion Press Ink `#C8281E` — Default [INK_COLOR] powering the bold geometric seal frame, headline lettering, halftone stippling, and impact spatter
- Cobalt Archive Ink `#1D4ED8` — Alternative institutional blue press ink preset inside the Studio customization swatches
- Brutalist Graphite Ink `#1A1917` — Crisp registration crosshairs, dossier specimen metadata rules, and high-contrast floating control pill surface
- Archival Charcoal Stage `#121210` — Optional dark editorial backdrop preset contrasting bright vermilion or bone-white ink impressions
- Aged Rule Taupe `#C7BDA8` — Hairline editorial layout grid lines, corner registration marks, and dotted landing target guides
- Muted Proof Slate `#6B6559` — Subtle archival sheet corner indices, inspection ticks, and Studio helper copy

### Typography
- Bold Impact Stamp Wordmark & Geometric Seal Header: Space Grotesk Variable (OFL), weights 600/700
- Studio Drawer Controls & Helper Labels: Inter Variable (OFL), weights 400/500/600
- Stamp Subtitle, Authority Band, Serial Reference, Timecode & Code Export: JetBrains Mono Variable (OFL), weights 500/600/700

### Layout & motion
- Spacing: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The canvas adapts proportionally across `16:9`, `1:1`, and `9:16` with >= 72px clearance above the bottom-right control pill on both 1440x900 desktop and 390x844 mobile. Inside `renderAt()`, the geometric ink seal is optically centered and dynamically scaled (`sealWidth = min(width * 0.72, height * 0.96)`, rotated `-7.5deg`) so even during peak impact scale and camera shake its entire notched double-ruled border and radial ink splatter stay cleanly inside safe margins with zero clipped corners.
- Radius: Sharp brutalist 4px outer stamp frame with crisp 2px inner double rule and optional notched corner cutouts, 9999px dark archival floating control pill, 16px frosted graphite Studio drawer.
- Motion: Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 5.0-second loop mirrored on window.__VF_RENDER_AT__(t). Initial live load starts smoothly at t = 0.75s so the bold geometric vermilion ink seal is immediately seen cleanly landed at full crispness with rich halftone grain and radial ink spatter (ZERO blank or empty initial frames!). When prefers-reduced-motion is active, hold statically at t = 0.85s.
- Motion: Phase 1 (t = 0.00s to 0.46s — Overhead Slam Descent): The archival cotton specimen frame and crisp brutalist registration crosshair target are already brightly composed from t = 0.00s while the bold geometric stamp plunges straight down toward the paper (`scale` easing sharply with cubic acceleration from 1.95 -> 1.03, `opacity` 0.65 -> 1.0, soft dynamic drop shadow shrinking tightly toward the surface) so by t = 0.40s the seal is already massive, vivid, centered, and unmistakably descending.
- Motion: Phase 2 (t = 0.46s to 0.75s — Tactile Impact & Damped Camera Shake): At t = 0.48s the stamp hits the paper dead-on (`scale` snaps 1.03 -> 0.95 -> 1.00 damped overshoot), driving a crisp exponential damped two-axis camera shake (`amplitude = 8.5px * exp(-11 * dt) * sin(58 * dt)` settling cleanly to 0px by t = 0.74s), a deterministic burst of 26 halftone ink micro-spatter droplets radiating outward from the corners, a faint expanding dry-pressure shock halo, and a punchy Web Audio rubber-stamp thud when unmuted.
- Motion: Phase 3 (t = 0.75s to 4.25s — Crisp Landed Archival Hold): The double-ruled geometric ink seal sits razor-sharp and 100% legible at rest, revealing subtle deterministic letterpress halftone distress perforations, crisp inner star/diamond punchmarks, and gentle ink-absorption contrast settling while corner registration indices remain crisp and balanced.
- Motion: Phase 4 (t = 4.25s to 5.00s — Tactile Sheet Advance Reset): A clean archival editorial slip-wipe glides across the specimen sheet (in Warm Paper / Dark mode) or dissolves cleanly with a diagonal halftone mask (in Transparent mode), seamlessly transitioning back into the descending seal at t = 5.00s === 0.00s with zero dark or blank flash.
- Imagery: 100% procedural high-DPI HTML5 Canvas 2D tactile letterpress & archival artwork: warm cotton paper fiber grain, brutalist corner registration crosshairs, double-ruled geometric verification seal with notched corner accents, procedural halftone dot & letterpress stipple distress mask, 26 deterministic radial ink micro-spatter droplets, and dynamic impact drop shadow. Zero external images.

## Pages & Sections
### [STAMP_LABEL] — Ink Stamp Verified Seal Drop FX (`index.html`)
1. **Full-Viewport Tactile Ink Stamp Impact Stage** — Fills 100vw x 100dvh with a tactile Warm Archival Cotton stage (#F4EFE4 layered with subtle deterministic paper grain and crisp brutalist registration corner ticks; switchable to Transparent Alpha checkerboard preview where the paper sheet disappears so ONLY the distressed ink seal and ink droplets export with genuine alpha transparency, or Archival Charcoal #121210). Renders the deterministic 60fps high-DPI Canvas 2D ink-stamp impact studio featuring: (1) Subtle editorial specimen sheet backing (hidden cleanly in Transparent mode) with hairline double rules, corner registration marks, and faint dotted landing target reticle; (2) Bold double-ruled geometric verification seal rotated at `-7.5deg` with heavy 6px outer rule, 2px inner inset rule, notched brutalist corner chevrons, top tracked micro-band `[BRAND]`, massive ultra-crisp `[STAMP_LABEL]` centerpiece (dynamically auto-fitted via `ctx.measureText` so edited text never overflows the frame!), twin horizontal diamond dividers, tracked monospace `[SUBTITLE]`, and bottom `[SERIAL_CODE]` badge; (3) Authentic procedural halftone & letterpress ink distress texture perforated deterministically through the ink layer so real paper grain or true alpha shines through; and (4) Crisp damped two-axis camera shake and 26 deterministic micro ink-spatter droplets blooming at `t = 0.48s` so the seal is unmistakably landed and crystal clear by `t = 0.75s`. Adapts seamlessly across 16:9, 1:1, and 9:16 on both 1440x900 desktop and 390x844 mobile with zero clipping or pill overlap. Clicking the canvas toggles Play/Pause (or replays impact cleanly). Registers `window.__VF_RENDER_AT__(t)` on mount.
   Layout: Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Zero horizontal scrollbars, zero cropped seal corners, and zero overlapping pills on 1440x900 desktop and 390x844 mobile.
   Motion: 60fps requestAnimationFrame loop advancing `t = (t + dt * speed) % 5.0` starting cleanly at `t = 0.75s` (freshly landed hero frame); triggers a punchy Web Audio rubber-stamp thud and paper snap at each `t = 0.48s` strike when unmuted after user gesture.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Enclosed inside ONE bottom-right container carrying the mandatory `data-vf-stage-chrome` attribute so automated thumbnails and hover previews capture the pure archival paper stamp stage cleanly while live visitors get instant customization. Collapsed default state shows one high-contrast dark graphite floating pill (`#1A1917/92` with crisp warm ivory icons) containing: Play/Pause button, compact timeline scrubber with tabular monospace timecode (`00.7s / 05.0s`), Backdrop cycle toggle (`Paper` / `Transparent` / `Charcoal`), Web Audio thud mute/unmute button, and `Studio` drawer button. Expanding the Studio drawer opens a sleek graphite popover upward from bottom-right (`max-h-[70vh] overflow-y-auto` and `w-[min(360px,calc(100vw-24px))]` on 390px mobile) with 3 focused tabs: (1) `Customize` — live text inputs for Stamp Label (`[STAMP_LABEL]`), Subtitle (`[SUBTITLE]`), Authority/Brand (`[BRAND]`), and Serial Code (`[SERIAL_CODE]`), 4 tactile ink swatches (`Vermilion #C8281E`, `Cobalt #1D4ED8`, `Forest #15803D`, `Carbon #1A1918`), Seal Frame style (`Double Frame` / `Notched Seal`), Halftone Distress slider (`Subtle` / `Medium` / `Heavy`), Aspect Ratio (`16:9` / `1:1` / `9:16`), Stage Backdrop (`Warm Paper` / `Transparent Alpha` / `Archival Dark`), Speed (`0.75x` / `1x` / `1.25x`), and Reset button; (2) `Export` — watermark-free `Export 60fps WebM` (full deterministic 0.0s–5.0s loop via `canvas.captureStream(60)` + `MediaRecorder` with live progress bar and genuine alpha channel in Transparent mode) and `Export 2x PNG` (instant high-DPI 2x PNG snapshot preserving transparency); and (3) `Code` — live parameter-synced `Web`, `HyperFrames`, and `Remotion` code tabs with one-click `Copy` button and copied confirmation (clean self-contained code with zero external CDN URLs). Subtle optional `[CREDIT]` link (`'Template by VibeFather'` -> `https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx`) sits strictly inside the expanded Studio drawer footer.
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp border, compact non-wrapping controls, and strict 0px horizontal overflow.
   Motion: 200ms cubic-bezier(0.22, 1, 0.36, 1) upward popover reveal; crisp tactile mechanical press scale on buttons.

## Assets
- font: Self-hosted via @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled directly into dist/.
- icon: Minimal bottom-right control pill and Studio drawer icons imported from lucide-react (ISC license).
- image: 100% procedural high-DPI HTML5 Canvas 2D warm cotton paper fiber grain, brutalist registration crosshairs, double-ruled geometric ink seal, deterministic halftone letterpress distress mask, and radial micro-spatter droplets (zero external images).

## Don'ts
- Do NOT render a blank, empty, or invisible frame between t = 0.40s and t = 0.85s or at the loop reset; the geometric ink seal must descend visibly by t = 0.40s, strike at t = 0.48s with damped shake, and sit cleanly landed and 100% legible by t = 0.75s.
- Do NOT rely on external grunge PNG textures or WebGL; synthesize the cotton paper grain, halftone letterpress distress mask, and ink spatter droplets purely in deterministic HTML5 Canvas 2D so Transparent Alpha WebM and 2x PNG exports work reliably offline.
- Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Do NOT allow rotated stamp corners, edited long labels, or spatter rings to clip outside the canvas or collide with the bottom-right control pill on 1440x900 desktop or 390x844 mobile.
- Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Do NOT display any calendar years (no 2024/2025/2026/2027), postmark dates, or copyright years anywhere on the stamp seal or archival dossier; use neutral serial codes like `REF-8402` or `SPEC-319`.
- Do NOT mention any real government agencies, postal carriers, certification bodies, or competitor names anywhere in copy, code, or comments.
- Do NOT autoplay Web Audio before an explicit user gesture; default to muted with a clear mute/unmute toggle.
- Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or embed CDN URLs (no fonts.googleapis, unpkg.com, jsdelivr.net, or cdnjs) even inside copyable Web/HyperFrames/Remotion code strings.

---
— Prompt by VibeFather · https://vibefather.ai/t/ink-stamp-verified-seal-drop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
