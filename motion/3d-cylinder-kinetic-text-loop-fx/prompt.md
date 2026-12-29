# 3D Cylinder Kinetic Text Loop FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh studio motion block rendering a tilted, multi-band 3D rotating cylindrical typographic loop for [BRAND] on a stark Swiss architectural grid stage, complete with deterministic 60fps renderAt(t) playback, live phrase/material/tilt customization, offline 60fps WebM and 2x PNG export, optional synthesized Web Audio, and copyable Web, HyperFrames, and Remotion code.

- Audience: Product marketers, motion designers, indie founders, and video editors producing launch films, reels, and hero title sequences.
- Goal: Provide an immediately usable, broadcast-grade 3D kinetic typography VFX asset that looks monumental at t=0 on both 1440x900 desktop and 390x844 mobile and exports cleanly offline.
- Tone: Razor-sharp, architectural, industrial-precision Swiss motion design with zero marketing clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so all assets resolve relatively in static CDN hosting.
  - Import @fontsource/syne/700.css, @fontsource/syne/800.css, @fontsource/space-grotesk/500.css, @fontsource/space-grotesk/700.css, @fontsource/jetbrains-mono/400.css, and @fontsource/jetbrains-mono/600.css inside src/main.tsx and await document.fonts.ready before baking offscreen canvas glyph strips.
  - Centralize all editable defaults ([BRAND], [PRIMARY_PHRASE], [SECONDARY_PHRASE], [MICRO_TAG], [ACCENT_COLOR]) and material theme presets in src/content.ts.
  - Implement the deterministic 3D cylinder math and Canvas 2D projective strip renderer in src/engine/cylinderEngine.ts, exposing renderAt(ctx, width, height, tSeconds, config) and binding window.__vfRenderAt(t) from the stage component.
  - Implement optional Web Audio API synthesis (low-pass rotary resonance and subtle phase-crossing mechanical ticks) in src/engine/audioEngine.ts, staying strictly muted until the user clicks the audio toggle.

## Variables
- [BRAND] — Brand or Studio Name (default: "STRATUM FOUNDRY"). Short uppercase studio or product name used in the top technical ring and generated code exports.
- [PRIMARY_PHRASE] — Primary Center Cylinder Phrase (default: "ZERO LATENCY ENGINE"). Bold 2-4 word hero statement rendered across the largest central 3D typographic band.
- [SECONDARY_PHRASE] — Secondary Counter-Rotating Phrase (default: "BUILT FOR PURE VELOCITY"). Complementary 3-4 word phrase rendered on the lower counter-rotating cylinder band.
- [MICRO_TAG] — Upper Telemetry Ring Copy (default: "STRATUM CORE · SERIES IV · 60FPS MOTION"). Technical monospace descriptor repeated cleanly along the upper micro-ring (no calendar dates).
- [ACCENT_COLOR] — Signal Accent Hex (default: "#FF3B1D"). Primary high-visibility signal color for separator chevrons, active indicators, and rim glow.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Graphite Stage Void `#090A0C` — Primary full-viewport architectural studio background canvas
- Swiss Calibration Grid `#1B1E26` — Razor-thin 48px orthographic background grid lines and registration crosshairs
- Titanium White Ink `#F5F7FA` — High-contrast front-face cylinder display typography and specular rim highlight
- Vermilion Signal `#FF3B1D` — Signature accent for cylinder phrase dividers, optical registration ticks, and active UI indicators
- Recessed Steel `#6B7384` — Back-face inner cylinder wall letters and secondary axis telemetry markers
- Porcelain Alternate Canvas `#F4F3EE` — Light print-studio preset background for instant dark-ink reversal

### Typography
- Hero Cylinder Display: Syne (OFL), weights 700/800
- Secondary Kinetic Band & UI: Space Grotesk (OFL), weights 500/700
- Telemetry Ring & Timecode: JetBrains Mono (OFL), weights 400/600

### Layout & motion
- Spacing: Full-bleed 100vw x 100vh stage with zero outer margins; floating corner control pill pinned 16px from bottom and right viewport edges; collapsible drawer constrained to 340px width on desktop and calc(100vw - 32px) on mobile with 16px internal padding.
- Radius: Sharp architectural 2px corners on grid calibration marks and aspect crop overlays; sleek 9999px capsule radius on the bottom-right control pill and 14px radius on the collapsible floating drawer.
- Motion: Deterministic 6.0-second seamless phase loop where band 1 rotates clockwise by exactly 1 full turn, band 2 (hero) rotates counter-clockwise by 1 full turn, and band 3 rotates clockwise by 1 full turn so t=0 and t=6.0 match seamlessly.
- Motion: True 3D cylindrical projection: slice each offscreen typography ribbon into 120 vertical strips mapped onto (x = R * sin(theta), y = bandY, z = R * cos(theta)), apply X-pitch (-14deg default) and Z-roll (-9deg default) rotation matrices, perspective-divide by (focalLength + z), and paint strictly back-to-front.
- Motion: Procedural specular light sweep modulates front-face strip brightness via pow(max(0, cos(theta - lightAngle)), 6) plus a subtle 1.5px chromatic vermilion edge glint along grazing tangents (|sin(theta)| > 0.88).
- Motion: Smooth sinusoidal vertical breathing (+/- 4px) and live spring-damped transitions when users scrub time or toggle material presets; respects prefers-reduced-motion by holding the crisp t=0 hero angle until Play is clicked.
- Imagery: 100% procedural HTML5 Canvas 2D rendering using baked high-resolution offscreen typographic strips, mathematical 3D perspective strip warping, subtle procedural SVG/Canvas film grain, and Swiss registration crosshairs — zero external image URLs or bitmaps.

## Pages & Sections
### [BRAND] — 3D Cylinder Kinetic Text Loop FX (`index.html`)
1. **Pure Full-Viewport 3D Cylinder Studio Stage** — Fills 100vw x 100vh with zero headers, sidebars, marketing text, or footers. Background renders the Swiss calibration grid (#1B1E26 lines every 48px on #090A0C void) with four crisp corner registration crosshairs (+), subtle radial studio falloff lighting, and optional aspect-ratio safe-frame crop guides when 16:9, 9:16, or 1:1 mode is selected. Centered on stage is the monumental 3-tier rotating 3D typographic cylinder: Band 1 (upper micro-ring in JetBrains Mono 600 repeating '[MICRO_TAG] // '), Band 2 (massive hero display ring in Syne 800 repeating '[PRIMARY_PHRASE]' separated by sharp Vermilion [ACCENT_COLOR] diamond chevrons), and Band 3 (bold counter-rotating secondary ring in Space Grotesk 700 repeating '[SECONDARY_PHRASE]' separated by hollow architectural pill markers). Fine luminous horizontal ring hairlines trace the cylinder rims so the 3D volume reads immediately as a sculpted floating drum. At t=0, '[PRIMARY_PHRASE]' is centered cleanly across the illuminated front face with the specular sheen catching the upper-left curve and dimmed interior back-wall glyphs visible behind it.
   Layout: Fixed full-screen `<canvas>` scaled to `window.devicePixelRatio` (capped at 2x for performance). On 1440x900 desktop, cylinder diameter spans ~68% of viewport width with crisp vertical separation between the 3 tiers. On 390x844 mobile portrait, responsive projection scales cylinder radius to fit 92% of width with adjusted focal distance and balanced vertical spacing so all three bands read with bold high-contrast legibility and zero clipping or overlap.
   Motion: Runs continuously at 60fps on load via requestAnimationFrame advancing deterministic timeline `t` modulo loop duration (default 6.0s, adjustable via speed multiplier 0.25x to 2.5x). Exposes `window.__vfRenderAt = (seconds: number) => void` which pauses auto-play and synchronously renders the exact frame at `seconds` for deterministic capture and QA. Clicking directly on the canvas toggles Play/Pause; dragging horizontally gently scrubs the cylinder phase.
2. **Minimal Floating Bottom-Right Control Pill** — A compact single-row translucent floating capsule pinned 16px from the bottom and right edges inside a wrapper carrying the mandatory attribute `data-vf-stage-chrome`. Contains: Play/Pause icon button, compact interactive timeline scrub range slider with monospace live timecode (`00.00s / 06.00s`), Web Audio mute/unmute toggle button (muted by default), Customize drawer toggle button (Sliders icon), Export trigger button (Download icon), and Code drawer toggle button (Code2 icon). Collapsed by default on initial load so the 3D cylinder owns 98% of the frame.
   Layout: Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0E1015]/85 backdrop-blur-md px-3 py-1.5 shadow-2xl. On 390px mobile screens, compacts the scrubber width cleanly and caps max-width to `calc(100vw - 32px)` with zero horizontal overflow.
   Motion: Subtle 160ms cubic-bezier(0.22, 1, 0.36, 1) hover/active press detents on every icon button; active drawer toggle highlights in [ACCENT_COLOR].
3. **Collapsible Live Customize & Offline Export Drawer** — Opens smoothly upward from the bottom-right [data-vf-stage-chrome] wrapper when Customize or Export is clicked (and stays inside the same `data-vf-stage-chrome` root so thumbnail capture never sees it). Customize panel provides live controlled inputs for Brand (`[BRAND]`), Primary Phrase (`[PRIMARY_PHRASE]`), Secondary Phrase (`[SECONDARY_PHRASE]`), Micro Tag (`[MICRO_TAG]`), Accent Color picker + hex field, 3 instant Material & Stage Presets ('Stark Swiss Signal' dark graphite + vermilion, 'Porcelain Ink Print' warm paper #F4F3EE + obsidian ink, 'Acid Chrome' deep void + electric chartreuse #D8FF3E), numeric sliders for Rotation Speed (0.25x–2.5x), Axial Pitch Tilt (-28deg to +28deg), Roll Angle (-20deg to +20deg), and Aspect Frame selector (`Full Stage`, `16:9`, `9:16`, `1:1`). Export panel provides two real offline browser export actions: 'Export 2x PNG' (renders current exact timestamp `t` onto a 2x resolution offscreen canvas at the selected aspect ratio and downloads `cylinder-kinetic-fx-2x.png`) and 'Export 60fps WebM' (records one exact seamless loop at 60fps using an offscreen canvas + `captureStream(60)` + `MediaRecorder` with VP9/VP8 fallback, live progress bar, and instant download of `cylinder-kinetic-fx-60fps.webm`).
   Layout: Anchored above the bottom-right pill (`w-[340px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl p-4`). Clean 11px uppercase monospace section labels and crisp 32px touch-friendly inputs.
   Motion: 180ms spring-outward reveal (`opacity 0->1, translateY 8px->0`); immediate live re-bake of offscreen text strips on every keystroke with zero flicker.
4. **Collapsible Web, HyperFrames & Remotion Code Drawer** — Opens from the bottom-right [data-vf-stage-chrome] pill when the Code button is clicked, featuring three cleanly formatted syntax-highlighted tabs dynamically populated with the user's current customized text, accent color, material preset, tilt, and speed: (1) 'Web' — standalone self-contained HTML5 + Canvas snippet wiring `renderAt(t)` and `requestAnimationFrame`; (2) 'HyperFrames' — declarative HyperFrames HTML scene composition using `data-start='0' data-duration='6'` and `window.__hfSeek(t)` driving `renderAt(t)`; (3) 'Remotion' — clean TypeScript React composition using `useCurrentFrame()` and `useVideoConfig()` driving `renderAt(frame / fps)` on a typed Canvas ref. Includes a one-click 'Copy Snippet' button with checkmark confirmation toast.
   Layout: Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-2xl border border-white/15 bg-[#0E1015]/95 backdrop-blur-xl overflow-hidden`). Segmented 3-tab header, monospace scrollable code viewport (`12px` JetBrains Mono), and pinned copy footer.
   Motion: Instant tab switching with sliding accent underline indicator and 1.5s 'Copied' badge confirmation.

## Assets
- font: Self-host @fontsource/syne (700, 800), @fontsource/space-grotesk (500, 700), and @fontsource/jetbrains-mono (400, 600) via npm packages bundled locally by Vite. Never reference external font CDNs.
- icon: Use lucide-react (ISC) icons exclusively inside the collapsible bottom-right [data-vf-stage-chrome] control pill and drawers; all stage artwork, cylinder registration crosshairs, and separators are drawn procedurally on HTML5 Canvas.

## Don'ts
- Do not add any persistent top header, navigation bar, sidebar, footer, marketing headline block, or pricing card around the studio canvas.
- Do not omit `data-vf-stage-chrome` on the outer wrapper containing the floating bottom-right control pill and its collapsible Customize, Export, and Code drawers.
- Do not start on a blank, black, or faded-out frame at t=0; the full illuminated 3D typographic cylinder must render crisply on first paint and at window.__vfRenderAt(0).
- Do not include any calendar dates, years, real brand names, competitor names, or external image/font/script CDN URLs.
- Do not auto-play Web Audio on page load; audio context must only start after an explicit user click on the mute/unmute toggle.
- Do not ship source maps or backend API calls; build must output clean static minified assets to dist/ via npm run build with zero console errors at 1440x900 and 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-cylinder-kinetic-text-loop-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
