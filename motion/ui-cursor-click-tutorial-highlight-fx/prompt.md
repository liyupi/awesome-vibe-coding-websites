# UI Cursor Click Tutorial Highlight FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps software tutorial cursor click ripple, magnified spotlight ring, and frosted glass keyboard shortcut HUD overlay studio with Calm Daylight Workspace, Obsidian Dark, and Transparent Alpha modes, Web Audio mechanical click/keystroke foley, local 60fps WebM and 2x PNG export, and live Web / HyperFrames / Remotion code generation.

- Audience: Product marketers, developer advocates, technical educators, and software makers producing tutorial videos and launch demos.
- Goal: Present a crisp, unmistakable 60fps cursor click and shortcut keycap HUD motion piece occupying 85%+ of the viewport with zero clutter, live customization, and instant transparent-ready WebM/PNG and code export.
- Tone: Calm, optical, minimal, Swiss-clean software tutorial polish with crisp electric cobalt accents and tactile glass depth.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so static assets resolve relatively and zero source maps ship.
  - Import @fontsource/plus-jakarta-sans (weights 500, 600, 700), @fontsource/inter (weights 400, 500, 600), and @fontsource/jetbrains-mono (weights 500, 600) locally in src/main.tsx and await document.fonts.ready before first canvas draw.
  - Keep all default workspace labels, 3-beat shortcut choreography steps, themes, and cursor accent swatches in a single src/content.ts file.
  - Implement a pure deterministic canvas renderer in src/engine/renderCursorFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps animation, scrubbing, transparent 2x PNG snapshots, and 60fps WebM MediaRecorder export are pixel-identical.
  - Synthesize subtle mechanical keycap press and optical mouse-click foley in src/engine/sound.ts via Web Audio API unlocked strictly on user gesture.
  - Implement parameter-synced snippet generators for Web (Canvas/JS), HyperFrames, and Remotion in src/engine/codeExport.ts.

## Variables
- [BRAND] — Workspace mock title (default: "Kestrel Notes"). Fictional workspace app name displayed inside the optional clean tutorial UI mock.
- [SHORTCUT_1] — First keyboard shortcut (default: "Cmd + K"). Keycap combo shown during Beat 1, separated by '+' (e.g. Cmd + K).
- [ACTION_1] — First click action label (default: "Open Command Bar"). Short tutorial callout label paired with Beat 1 click ripple.
- [SHORTCUT_2] — Second keyboard shortcut (default: "Shift + P"). Keycap combo shown during Beat 2, separated by '+'.
- [ACTION_2] — Second click action label (default: "Publish Workspace"). Short tutorial callout label paired with Beat 2 click ripple.
- [SHORTCUT_3] — Third keyboard shortcut (default: "Alt + E"). Keycap combo shown during Beat 3, separated by '+'.
- [ACTION_3] — Third click action label (default: "Export Vector Pack"). Short tutorial callout label paired with Beat 3 click ripple.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ui-cursor-click-tutorial-highlight-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Calm Alabaster Stage `#F3F5F8` — Default daylight studio backdrop with crisp optical neutrality
- Optical Glass White `#FFFFFF` — Workspace mock card surface and frosted keycap top face
- Electric Cobalt `#2563EB` — Primary accent for concentric click shockwaves, cursor spotlight ring, and active target focus
- Optical Cyan Halo `#06B6D4` — Secondary accent for velocity Bezier ribbon trail and specular glass shimmer
- Graphite Ink `#111827` — High-contrast cursor core fill, keycap legend text, and primary mock labels
- Slate Steel `#64748B` — Secondary workspace metadata, subtle crosshair coordinates, and inactive chrome labels
- Obsidian Studio `#0D1117` — Alternate dark mode stage background for dark-app tutorial recording

### Typography
- Callout & Mock Display: Plus Jakarta Sans (OFL), weights 500/600/700
- Workspace UI Sans: Inter (OFL), weights 400/500/600
- Keycap & Telemetry Mono: JetBrains Mono (OFL), weights 500/600

### Layout & motion
- Spacing: Full-viewport 100vw x 100dvh studio canvas with zero page scroll; motion frame occupies 85%+ of viewport cleanly (16:9 widescreen default with optional 1:1 and 9:16 switches) with >= 24px desktop safe inset and >= 12px mobile inset so zero elements crop on 1440x900 or 390x844.
- Radius: 22px outer workspace canvas card, 14px interactive mock tiles, 12px tactile sculpted keycaps, 18px frosted shortcut HUD capsule, 9999px spotlight rings and floating studio pill, 16px collapsible drawer.
- Motion: Deterministic 60fps renderAt(t) timeline over a 9.0s seamless 3-beat choreography loop (paused on an active Beat 1 click ripple + depressed keycap frame at t = 1.45s when prefers-reduced-motion is active).
- Motion: Elastic precision cursor glides along cubic Bezier splines between 3 interactive targets, banking smoothly up to +/-12 deg with velocity and trailing a tapering cobalt-to-cyan Bezier motion ribbon.
- Motion: On each beat impact, cursor squishes elastically (scale 1.0 -> 0.82 -> 1.04 -> 1.0 over 260ms) while emitting 3 staggered concentric electric cobalt shockwave rings and a soft circular optical spotlight halo.
- Motion: Frosted glass keycap HUD renders sculpted 3D bevel keycaps parsed from [SHORTCUT_1..3] that physically depress 3px downward with an electric cobalt underglow synced to each beat.
- Motion: Interactive stage click spawns an extra transient ripple burst at the pointer coordinates without disrupting timeline determinism.
- Imagery: 100% code-drawn high-DPI HTML5 Canvas optical studio graphic: crisp vector cursor silhouette with subtle drop shadow, translucent glass keycaps with top specular highlight lines, smooth anti-aliased Bezier trail ribbons, and minimalist clean workspace mock controls. Zero external images.

## Pages & Sections
### [BRAND] — UI Cursor Click Tutorial Highlight FX (`index.html`)
1. **Full-Viewport Deterministic Cursor & Keycap Canvas Stage** — Fills 100vw x 100dvh with a uniform studio backdrop (Calm Alabaster #F3F5F8 default, Obsidian Studio #0D1117 dark preset, or clean architectural checkerboard preview when Transparent Alpha mode is active; exported WebM and PNG honor genuine alpha transparency). Centered and filling 85%+ of the viewport is the live high-DPI HTML5 Canvas stage. When 'UI Mock Layer' is enabled (default on), a clean minimalist original workspace card for [BRAND] renders subtle interactive targets (a command search bar, a primary Publish Workspace button, and an Export Vector chip — zero real OS traffic lights, zero dates/years, zero real brand logos) that respond with subtle hover elevation and press detents as the cursor arrives. When 'UI Mock Layer' is switched off (or in Transparent Overlay mode), only the precision cursor, velocity trail, spotlight halo, concentric electric cobalt click ripples, floating callout pill ([ACTION_1..3]), and frosted glass floating keyboard shortcut HUD ([SHORTCUT_1..3]) render cleanly over pure alpha. Opens immediately mid-motion around t = 1.2s so Beat 1's cobalt click ripple, spotlight ring, and sculpted 'Cmd + K' glass keycap pill are immediately unmistakable on load. Clicking anywhere on the stage fires an optional interactive ripple burst.
   Layout: Fixed full-viewport centered flex stage (`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 sm:p-6`). Canvas dynamically sizes to 16:9 (default), 1:1, or 9:16 within viewport bounds at full devicePixelRatio so nothing ever clips or causes horizontal scroll at 1440x900 or 390x844.
   Motion: 60fps requestAnimationFrame loop advancing t = (t + dt * speed) % 9.0, firing synchronized Web Audio mechanical keystroke and optical click cues on each beat when audio is unmuted.
2. **Corner Floating Control Pill & Collapsible Studio Drawer** — Enclosed in a single bottom-right wrapper carrying the required `data-vf-stage-chrome` attribute. Collapsed by default into one crisp floating glass pill containing: Play/Pause toggle, compact timeline scrubber with live monospace timecode (e.g. 01.4s / 09.0s), Web Audio foley mute/unmute button, Backdrop cycle button (Daylight / Dark / Transparent Alpha), and 'Studio' drawer toggle. Expanded drawer opens cleanly upward from bottom-right with internal scroll cap for 390x844 mobile and 3 tabs: (1) Customize — edit Workspace Name ([BRAND]), 3 Shortcut Combos ([SHORTCUT_1..3]) and 3 Action Labels ([ACTION_1..3]), toggle UI Mock Context Layer on/off, toggle Spotlight Ring on/off, choose Aspect Ratio (16:9 / 1:1 / 9:16), Backdrop preset (Daylight / Obsidian / Transparent), Trail & Ripple Color swatches (#2563EB Electric Cobalt, #7C3AED Prism Violet, #059669 Emerald, #EA580C Signal Coral), Playback Speed (0.75x / 1x / 1.25x), and Reset defaults. (2) Export — 'Export 60fps WebM' (deterministic 9.0s loop recording via canvas.captureStream(60) + MediaRecorder with live progress bar and genuine alpha support in Transparent mode, watermark-free) and 'Export 2x PNG' (2x high-DPI frame snapshot preserving alpha). (3) Code — parameter-synced Web (Canvas/JS), HyperFrames, and Remotion (TSX) code snippets with one-click Copy button. Subtle [CREDIT] link ('Template by VibeFather' -> https://vibefather.ai) sits strictly inside the expanded drawer footer.
   Layout: Pinned `fixed bottom-4 right-4 z-30` on desktop and `fixed bottom-3 right-3 left-3 sm:left-auto z-30` on 390px mobile with clean glass border and zero clipping.
   Motion: Smooth 220ms cubic-bezier(0.22, 1, 0.36, 1) drawer expand/collapse; crisp tactile button press scale (0.96).

## Assets
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono (OFL).
- icon: Minimal studio control icons imported from lucide-react (ISC).
- image: All cursor artwork, Bezier velocity trails, spotlight halos, click shockwaves, workspace mock cards, and frosted 3D keycaps drawn purely in code via HTML5 Canvas 2D API with zero external assets.

## Don'ts
- Do not include any backend, external API calls, CDN fonts, CDN scripts, or external audio/image assets.
- Do not reference or display real operating system brand names, real software logos, or recognizable commercial laptop/window hardware frames.
- Do not display any calendar dates, years, or dated timestamps anywhere in the UI or mock workspace.
- Do not surround the studio stage with permanent sidebars, marketing headers, documentation walls, or page footers.
- Do not omit the `data-vf-stage-chrome` attribute on the bottom-right corner chrome wrapper.
- Do not place the VibeFather credit directly on the open canvas stage; place [CREDIT] only inside the expanded Studio drawer footer.
- Do not ship source maps (`build.sourcemap: false`) or break relative paths (`base: './'`).
- Do not allow horizontal overflow, cropped canvas edges, or clipped controls on 390x844 mobile or 1440x900 desktop.
- Do not auto-play Web Audio before a user gesture; keep sound muted by default with an obvious mute/unmute toggle.

---
— Prompt by VibeFather · https://vibefather.ai/t/ui-cursor-click-tutorial-highlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
