# Minimal Lower Third Name Banner FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps deterministic broadcast and documentary lower-third name/role overlay studio for [SPEAKER_NAME] ([SPEAKER_ROLE] at [BRAND], kicker '[SHOW_TAG]', location '[LOCATION_TAG]', Swiss accent [ACCENT_HEX]) exposing renderAt(ctx, width, height, tSeconds, config) and window.__VF_RENDER_AT__(t). A precision vertical accent pillar and 1px hairline datum rule draw cleanly with staggered baseline-masked kinetic speaker name and role fully legible by t=0.7s (and already boldly framed from t=0.4s onward). Includes live editable speaker/role/studio/kicker/accent, instant Alpha Checkerboard / Studio Matte / Archival Paper preview toggle, banner layout switcher (Editorial Card / Clean Hairline / Centered Lower), watermark-free 60fps WebM & 2x PNG local export with genuine alpha channel, and Web / HyperFrames / Remotion code tabs inside a single bottom-right data-vf-stage-chrome pill.

- Audience: Documentary filmmakers, video essay creators, broadcast motion editors, conference organizers, and design studios needing razor-sharp transparent lower-third graphics.
- Goal: Deliver a deterministic 60fps high-DPI HTML5 Canvas 2D Swiss-editorial lower-third overlay studio that is bold, refined, and completely legible by t=0.7s (with crisp unmistakable progress already visible at t=0.4s and zero dead blank frames across loop boundaries), adapts gracefully across 1440px desktop and 390px mobile with zero cropped badges or overlapping pills, exports genuine alpha WebM & 2x PNG locally, and makes zero external requests.
- Tone: Swiss International editorial documentary: architectural hairline precision, vermilion accent restraint, gallery-grade typographic hierarchy, and silent mechanical composure.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/newsreader (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false, target: 'es2020' }.
  - Import @fontsource-variable/inter, @fontsource-variable/newsreader, and @fontsource-variable/jetbrains-mono in src/main.tsx and await document.fonts.ready before initial canvas painting.
  - Centralize default variables ([BRAND], [SPEAKER_NAME], [SPEAKER_ROLE], [SHOW_TAG], [LOCATION_TAG], [ACCENT_HEX]), 4 Swiss editorial accent swatches (Swiss Vermilion #E5482E, Editorial Cobalt #2563EB, Forest Signal #10B981, Archival Ochre #D97706), banner style variants ('editorial-plate', 'minimal-hairline', 'centered-doc'), backdrop modes ('studio-matte', 'alpha-checker', 'archival-paper'), and safe-guide visibility flag in src/content.ts.
  - Build the deterministic high-DPI HTML5 Canvas 2D lower-third broadcast engine in src/engine/renderLowerThirdFx.ts exporting renderAt(ctx, width, height, tSeconds, config) with ZERO Math.random() calls and ZERO WebGL dependency, and register window.__VF_RENDER_AT__ = (t: number) => void on mount.
  - Render a museum-grade Swiss broadcast composition on a crisp 16:9 canvas stage: in 'studio-matte' and 'archival-paper' modes, render subtle architectural broadcast frame margins (delicate 1px safe-frame corner crosshairs, subtle documentary viewfinder lighting vignette, and quiet upper-left mono cue tag 'CH-A · 60FPS · LOWER THIRD') framing a generously proportioned lower-third banner plate optically anchored across the lower-third focal zone; in 'alpha-checker' mode, render the transparent checkerboard in CSS behind the canvas while the canvas itself clears strictly with ctx.clearRect(0, 0, width, height) and draws ONLY the crisp lower-third graphic so both 2x PNG and 60fps WebM exports preserve 100% genuine transparent alpha edges.
  - Use exact Canvas 2D clip-rect typographic masks (`ctx.save(); ctx.beginPath(); ctx.rect(...); ctx.clip()`) so [SPEAKER_NAME], [SPEAKER_ROLE], [BRAND], [SHOW_TAG], and [LOCATION_TAG] emerge cleanly out of razor-sharp architectural baseline masks with cubic-out deceleration and zero subpixel wobble.
  - Synthesize an ultra-subtle Swiss mechanical shutter/ruler tick at the hairline lock-in moment in src/engine/sound.ts via Web Audio API unlocked strictly after user gesture and muted by default.
  - Build live parameter-synced code generators for Web (HTML5 Canvas), HyperFrames (deterministic 6.0s overlay), and Remotion (60fps transparent TSX composition) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Fictional studio or affiliation (default: "Atelier Nord"). Invented design practice, research institute, or publication paired beside the speaker role.
- [SPEAKER_NAME] — Interviewee or speaker name (default: "Clara Lindholm"). Primary display name revealed in bold Swiss grotesque typography on the lower-third plate.
- [SPEAKER_ROLE] — Speaker role or title (default: "Principal Architect"). Concise 2-4 word role displayed immediately beneath the speaker name.
- [SHOW_TAG] — Editorial chapter or series kicker (default: "MONOGRAPH · CH 01"). Short uppercase documentary chapter stamp rendered above the name rule (strictly NO calendar years).
- [LOCATION_TAG] — City or desk index tag (default: "ZÜRICH"). Concise uppercase location or bureau identifier set in monospace on the right index column.
- [ACCENT_HEX] — Swiss hairline accent hex (default: "#E5482E"). Primary vertical anchor pillar, horizontal datum hairline, and active chapter square color.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/minimal-lower-third-name-banner-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Documentary Studio Matte `#0E1015` — Default dark broadcast stage backdrop showcasing crisp Swiss typographic contrast and hairline clarity
- Lower-Third Slate Plate `#171A22` — Elevated dark graphite architectural backing panel behind the speaker name, role, and right index column
- Swiss Grid Hairline `#2B313F` — Razor-sharp 1px structural border, vertical column divider, and subtle broadcast safe-area corner brackets
- Swiss Signal Vermilion `#E5482E` — Default [ACCENT_HEX] powering the 4px vertical anchor bar, animated datum hairline sweep, and chapter square
- Editorial Cobalt Blue `#2563EB` — Secondary Swiss accent swatch and subtle broadcast monitor telemetry highlight
- Archival Chalk White `#F8FAFC` — High-contrast speaker name display lettering and crisp bottom-right floating control icons
- Subtitle Graphite Silver `#A1A9B8` — Speaker role subtitle, studio affiliation, monospace city index, and tabular timecode readout
- Warm Archival Paper `#F4F1EA` — Optional light documentary print-editorial stage preset alongside Studio Matte and Transparent Alpha Checkerboard
- Swiss Ink Charcoal `#14161B` — High-contrast primary speaker typography and border accents when Archival Paper backdrop is active

### Typography
- Primary Speaker Name Display & Control Pill UI: Inter Variable (OFL), weights 400/500/600/700
- Editorial Italic Role & Studio Affiliation Accent: Newsreader Variable (OFL), weights 400/500
- Editorial Chapter Kicker, City Index, Safe-Frame Telemetry & Code Tabs: JetBrains Mono Variable (OFL), weights 500/600

### Layout & motion
- Spacing: Full-viewport locked zero-scroll studio canvas (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). The 16:9 broadcast overlay stage scales cleanly to fill the available safe viewport (`max-w-[1280px] w-full aspect-video max-h-[calc(100dvh-108px)]`), positioning the generously sized Swiss lower-third banner cleanly within title-safe margins with dynamic responsive typography (`clamp`-equivalent proportional canvas scaling) so speaker name, role, studio, and right index column never clip, wrap awkwardly, or collide with the bottom-right control pill on either 1440x900 desktop or 390x844 mobile.
- Radius: 2px crisp Swiss architectural plate corners (intentional razor-sharp editorial precision), 0px precision hairline rules and accent square, 9999px bottom-right frosted control pill, 16px upward Studio popover drawer.
- Motion: Deterministic 60fps renderAt(ctx, width, height, tSeconds, config) seamless 6.0-second broadcast lower-third cycle mirrored on window.__VF_RENDER_AT__(t). Live page opens immediately at t = 0.78s (peak crisp locked presentation state) so initial first paint is razor sharp, balanced, and unmistakably legible. Across t = 0.0s..0.70s the Swiss entry choreography unfolds swiftly: the vermilion 4px vertical anchor bar snaps full-height (`t = 0.0s..0.24s`), the backing plate and 1px horizontal datum rule sweep cleanly left-to-right (`t = 0.08s..0.44s`), the bold speaker name `[SPEAKER_NAME]` rises cleanly through its baseline clip mask (`t = 0.14s..0.54s`, already >82% legible by `t = 0.40s`), and the staggered role/affiliation (`[SPEAKER_ROLE] · [BRAND]`), chapter kicker (`[SHOW_TAG]`), and right city index (`[LOCATION_TAG]`) settle cleanly into 100% locked sharpness by `t = 0.70s`. When prefers-reduced-motion is active, hold statically at t = 0.78s.
- Motion: Serene editorial hold (`t = 0.70s..4.85s`): a razor-subtle specular light glissando glides smoothly once along the 1px horizontal datum rule (`t = 1.6s..2.6s`) while a delicate 1.5px vermilion micro-progress line traces the plate's lower baseline edge from 0% to 100%.
- Motion: Precision reverse retract & anchor seam (`t = 4.85s..6.0s`): speaker typography slides smoothly down into baseline masks (`t = 4.85s..5.35s`) and the hairline folds back into the glowing vermilion anchor bar (`t = 5.35s..5.72s`), which remains gently luminous across the loop boundary (`t = 5.72s..6.0s` seamlessly leading into `t = 0.0s`) so there is NEVER a dead blank frame at the loop seam.
- Imagery: 100% procedural high-DPI HTML5 Canvas 2D Swiss editorial broadcast motion graphics: architectural slate lower-third card, 4px vermilion anchor pillar, 1px hairline datum sweep with traveling optical sheen, baseline-clipped Neo-Grotesque + Newsreader + JetBrains Mono typography, right-side structured index column, subtle broadcast title-safe corner ticks (visible only in non-transparent preview modes), and crisp CSS alpha checkerboard in Transparent mode. Zero external images.

## Pages & Sections
### [SPEAKER_NAME] — Minimal Lower Third Name Banner FX (`index.html`)
1. **Full-Viewport Swiss Broadcast Lower-Third Canvas Stage** — Fills 100vw x 100dvh with a Documentary Studio Matte canvas (#0E1015 with ultra-subtle architectural grid dots and delicate title-safe corner crosshairs; switchable with one click to Transparent Alpha Checkerboard preview where the HTML5 canvas clears to true rgba(0,0,0,0) and strips framing chrome for clean NLE alpha exports, or Warm Archival Paper #F4F1EA with dark charcoal ink). Renders the deterministic 60fps high-DPI HTML5 Canvas 2D Swiss Lower-Third Banner prominently in the broadcast lower-third focal zone featuring: (1) Precision 4px vertical Swiss accent bar (`[ACCENT_HEX]`) anchored cleanly to the left edge with crisp top registration tick; (2) Architectural dark graphite backing plate (`#171A22`, or pure crisp hairline variant without plate fill in `Minimal Hairline` mode) separated internally by a razor-sharp 1px horizontal datum hairline that draws cleanly across; (3) Upper mono chapter kicker (`[SHOW_TAG]` with tiny 6px vermilion index square); (4) Bold baseline-masked `[SPEAKER_NAME]` paired with staggered Newsreader-accented `[SPEAKER_ROLE]` and `[BRAND]` affiliation line, 100% crisp and readable by t=0.7s; (5) Structured right-hand Swiss vertical divider and mono index column showing `[LOCATION_TAG]` and `01 / 60FPS` cue; and (6) Delicate lower baseline progress hairline. Clicking the canvas toggles Play/Pause. Registers `window.__VF_RENDER_AT__(t)` on mount.
   Layout: Fixed full-viewport centered stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`). Maintains crisp 16:9 broadcast canvas proportions with safe margins, zero horizontal overflow, and >= 72px vertical clearance above the corner control pill on both 1440x900 desktop and 390x844 mobile.
   Motion: 60fps requestAnimationFrame timeline advancing `t = (t + dt * speed) % 6.0` starting smoothly at `t = 0.78s` (fully revealed locked Swiss banner state); emits a subtle Web Audio mechanical precision tick at lock-in when unmuted after user gesture.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Enclosed inside ONE bottom-right container carrying the mandatory `data-vf-stage-chrome` attribute so automated thumbnails and hover videos capture the pure Swiss broadcast lower-third stage cleanly while editors enjoy full live controls. Collapsed default state presents one sleek frosted floating pill bar containing: Play/Pause button, compact timeline scrubber with tabular monospace timecode (`00.8s / 06.0s`), dedicated one-click Alpha Checkerboard / Matte / Paper backdrop toggle button, Web Audio subtle tick mute/unmute button, and `Studio` drawer button. Expanding `Studio` opens a sleek frosted popover upward (`max-h-[70vh] overflow-y-auto`, `min(360px, calc(100vw - 24px))` on mobile) with 3 focused tabs: (1) `Customize` — live text inputs for Speaker Name (`[SPEAKER_NAME]`), Role (`[SPEAKER_ROLE]`), Organization/Brand (`[BRAND]`), Chapter Kicker (`[SHOW_TAG]`), and Location (`[LOCATION_TAG]`), 4 Swiss editorial accent swatches (`Vermilion #E5482E`, `Cobalt #2563EB`, `Forest #10B981`, `Ochre #D97706`), Banner Style switcher (`Editorial Plate` / `Minimal Hairline` / `Centered Doc`), Backdrop mode (`Studio Matte` / `Alpha Checker` / `Archival Paper`), Playback Speed (`0.75x` / `1x` / `1.25x`), and Reset; (2) `Export` — watermark-free `Export 60fps WebM` (full deterministic 0.0s–6.0s loop via `canvas.captureStream(60)` + `MediaRecorder` with live progress indicator and true alpha channel in Alpha Checker mode) and `Export 2x PNG` (instant high-DPI 2x transparent PNG snapshot); and (3) `Code` — live parameter-synced `Web`, `HyperFrames`, and `Remotion` code tabs with one-click `Copy` feedback. Subtle optional `[CREDIT]` link (`'Template by VibeFather'` -> `https://vibefather.ai/t/minimal-lower-third-name-banner-fx`) sits strictly inside the expanded Studio drawer footer.
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390x844 mobile with crisp hairline border, compact non-wrapping controls, and zero overlap with the broadcast stage.
   Motion: 200ms cubic-bezier(0.22, 1, 0.36, 1) upward drawer reveal; crisp micro press feedback on pill controls.

## Assets
- font: Self-hosted via @fontsource-variable/inter (OFL-1.1), @fontsource-variable/newsreader (OFL-1.1), and @fontsource-variable/jetbrains-mono (OFL-1.1) bundled directly into dist/.
- icon: Minimal floating pill and Studio drawer icons imported from lucide-react (ISC license).
- image: 100% procedural high-DPI HTML5 Canvas 2D Swiss-editorial lower-third plate, precision vertical accent pillar, animated 1px hairline datum rule, baseline-masked kinetic typography, and broadcast safe-area guides (zero external images).

## Don'ts
- Do NOT delay legibility past t = 0.7s or show an empty black canvas on initial load or loop boundaries; start initial live playback at t = 0.78s, ensure the vertical bar, datum rule, and speaker name are already strongly visible by t = 0.40s and 100% legible by t = 0.70s, and keep the luminous accent anchor visible across the loop seam.
- Do NOT render a tiny, barely legible micro-caption tucked into a dark void; give the Swiss lower-third banner commanding editorial proportion within the 16:9 title-safe broadcast zone.
- Do NOT bake checkerboard squares onto the exported canvas pixels in Alpha Checker mode; render the checkerboard via CSS behind the canvas while clearing the canvas to true transparent alpha so exported 60fps WebM and 2x PNG files have genuine transparent backgrounds.
- Do NOT omit `window.__VF_RENDER_AT__(t)` or `renderAt(ctx, width, height, tSeconds, config)`, and never call non-deterministic `Math.random()` inside `renderAt(t)`.
- Do NOT rely on WebGL contexts that can fail or drop alpha transparency in headless Chromium; build purely on high-DPI HTML5 Canvas 2D.
- Do NOT add permanent sidebars, top navbars, marketing copy blocks, or visible page footers outside the full-viewport motion stage.
- Do NOT omit the `data-vf-stage-chrome` attribute on the bottom-right control pill wrapper and its collapsible Studio drawer, and keep `[CREDIT]` ('Template by VibeFather') strictly inside the Studio drawer footer.
- Do NOT display any calendar years (no 2024/2025/2026/2027), broadcast dates, or copyright years anywhere on the lower-third or controls; use chapter stamps like `MONOGRAPH · CH 01`.
- Do NOT mention any real broadcast networks, TV channels, streaming services, or competitor names anywhere in copy, code, or comments.
- Do NOT autoplay Web Audio before a user gesture; default to muted with a clear mute/unmute toggle.
- Do NOT emit source maps (`build.sourcemap: false`), break relative paths (`base: './'`), make external network requests, or allow cropped text or overlapping pills on 1440x900 desktop or 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/minimal-lower-third-name-banner-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
