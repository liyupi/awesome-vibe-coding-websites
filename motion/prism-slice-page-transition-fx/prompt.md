# Prism Slice Page Transition FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh stark architectural studio canvas demonstrating a multi-blade chromatic prism curtain wipe with staggered glass bevel refraction and RGB spectral edge dispersion slicing cleanly between two high-contrast procedural Swiss grid scenes (Light Porcelain and Carbon Void), complete with click-to-cut and drag-to-scrub interaction, deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Frontend developers, design engineers, creative agencies, and video editors building ultra-sharp page route transitions or commercial motion scene cuts.
- Goal: Open directly in an unmistakable mid-slice chromatic prism split right at t=0 so the optical dispersion and staggered blade craftsmanship are immediately clear, interactive, and ready to export to video or code.
- Tone: Surgical Swiss modernist engineering—crisp 1px grids, stark black-and-white contrast, precise optical chromatic edges, and zero decorative fluff.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/space-grotesk (600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before locking offscreen scene renders.
  - Centralize all default copy, variable definitions, blade geometry modes (Diagonal, Vertical, Chevron), and Swiss accent palettes in src/content.ts.
  - Implement an offscreen dual-scene optical compositor in src/engine/prismEngine.ts: render Scene A (Stark Porcelain #F6F6F4 Swiss grid poster + geometric compass/elevation diagram) and Scene B (Carbon Void #090A0D obsidian Swiss grid + luminous isometric prism blueprint) cleanly to native HiDPI offscreen canvases, then composite them onto the main stage through N staggered prism blade clip polygons with per-blade horizontal glass refraction offset, specular glass bevel sheen, and crisp multi-pass Cyan (#00E5FF) / Magenta (#FF1F7A) / Vermilion (#FF3B1F) RGB edge dispersion along every active blade seam.
  - Expose window.__vfRenderAt = (t: number) => void for a seamless 6.0s deterministic loop that starts at t=0 ALREADY mid-transition (phase ~0.46 of the Scene A -> Scene B prism wipe) so the signature chromatic multi-blade cut is immediately visible on load, finishes into Scene B, holds briefly, slices back Scene B -> Scene A, holds briefly, and seamlessly re-enters the mid-wipe state at t=6.0s.
  - Implement offline export in src/utils/exportMedia.ts for instant 2x PNG snapshot downloads and deterministic 60fps 6.0s WebM recordings (360 frames via canvas.captureStream(60) + MediaRecorder) with zero [data-vf-stage-chrome] UI captured.

## Variables
- [BRAND] — Studio or system name (default: "KADENCE ARCH"). Compact uppercase Swiss index brand shown in both scene grids and exported code snippets.
- [SCENE_A_TITLE] — Scene A headline (Light) (default: "STRUCTURAL CLARITY"). Bold 2-word architectural display headline on the Stark Porcelain scene.
- [SCENE_B_TITLE] — Scene B headline (Dark) (default: "KINETIC PRECISION"). Bold 2-word architectural display headline on the Carbon Void scene.
- [GRID_STAMP] — Technical grid label (default: "GRID 12-COL // IOR 1.52"). Monospace engineering label stamped along the Swiss margin line.
- [BLADE_MODE] — Default blade geometry (default: "Diagonal"). Default optical blade orientation among Diagonal, Vertical, and Chevron.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/prism-slice-page-transition-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Stark Porcelain `#F6F6F4` — Scene A crisp Swiss architectural light background
- Carbon Void `#090A0D` — Scene B high-contrast obsidian architectural background and floating chrome shell
- Signal Vermilion `#FF3B1F` — Swiss signal accent markers, scene geometric anchors, and active timeline scrub fill
- Prism Cyan `#00E5FF` — Optical left-edge RGB chromatic dispersion seam and Scene B isometric highlight
- Prism Magenta `#FF1F7A` — Optical right-edge RGB chromatic dispersion fringe along active glass blades
- Architectural Hairline `#7A7E87` — Structural 12-column hairline grid marks and subtle engineering telemetry

### Typography
- Architectural poster headlines: Space Grotesk (OFL), weights 600/700
- Scene descriptors and drawer UI: Inter (OFL), weights 400/500/600
- Swiss grid coordinates, timecode, and code tabs: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100vw x 100dvh viewport (overflow: hidden) structured on a crisp 12-column Swiss hairline grid (48px outer frame inset desktop, 20px mobile); bottom-right corner chrome pill inset 16px.
- Radius: 0px razor-sharp optical glass blades and Swiss graphic containers inside the stage; 9999px sleek dark glass pill for collapsed bottom-right chrome; 14px crisp panel for Customize and Code drawers.
- Motion: Immediate peak mid-slice state at t=0: 7 staggered diagonal prism glass blades are actively sweeping across the center of the viewport right at frame zero, revealing Carbon Void Scene B behind Stark Porcelain Scene A with gleaming glass bevel refraction and vivid Cyan/Magenta RGB dispersion edges—never blank or static.
- Motion: Deterministic 6.0s seamless loop via window.__vfRenderAt(t): 0.0s-1.2s completes the A -> B prism cut with staggered cubic-bezier blade deceleration; 1.2s-2.5s crisp hold on Scene B with subtle parallax shimmer on its isometric prism blueprint; 2.5s-4.1s reverse B -> A multi-blade prism wipe with inverted refraction direction; 4.1s-5.1s crisp hold on Scene A; 5.1s-6.0s launches the next A -> B cut to match t=0 seamlessly.
- Motion: Live interactive controls: clicking anywhere on the canvas triggers an immediate smooth prism cut to the opposite scene; dragging horizontally scrubs the blade progress directly in real time (0% to 100%) with dynamic velocity-boosted RGB dispersion; pointer tilt shifts specular bevel reflections across active glass edges.
- Motion: Prefers-reduced-motion holds the signature balanced 50% diagonal prism split showcasing both scenes and crisp optical seams cleanly without continuous motion.
- Imagery: 100% procedural high-DPI Swiss architectural scenes and optical glass prism compositing drawn via Canvas 2D offscreen buffers in src/engine/prismEngine.ts: Scene A features a 12-column porcelain architectural grid, monumental Space Grotesk headline, Signal Vermilion modular compass & golden-ratio elevation rings, and technical coordinate callouts; Scene B features an obsidian 12-column grid, glowing alabaster headline, cyan/vermilion isometric prism wireframe blueprint, and refraction index readout. Zero external photos or textures.

## Pages & Sections
### [BRAND] — Prism Slice Page Transition FX (`index.html`)
1. **Pure Full-Viewport Prism Optical Transition Stage** — A zero-chrome 100vw x 100dvh canvas displaying two crisp, editorial-grade procedural Swiss scenes sliced dynamically by 7 staggered optical prism blades. Scene A (Stark Porcelain #F6F6F4) presents [BRAND] ('KADENCE ARCH'), monumental headline [SCENE_A_TITLE] ('STRUCTURAL CLARITY'), index badge '01 / LIGHT PHASE', a Signal Vermilion geometric compass & architectural modular diagram, and [GRID_STAMP] ('GRID 12-COL // IOR 1.52'). Scene B (Carbon Void #090A0D) presents the inverted dark phase with monumental headline [SCENE_B_TITLE] ('KINETIC PRECISION'), index badge '02 / DARK PHASE', and a glowing cyan-and-vermilion isometric prism wireframe blueprint. Right at t=0, the 7 diagonal blades are actively mid-cut across the screen center with razor-sharp RGB chromatic dispersion fringes and refracted glass bevel sheen.
   Layout: Fixed 100vw x 100dvh container (overflow: hidden) hosting a DPR-aware Canvas 2D compositor. Responsive Swiss typography and diagram placement adapt cleanly from 1440x900 dual-column desktop grids to stacked 390x844 mobile layouts without overlapping or clipping.
   Motion: 60fps staggered blade wipe (cubic-bezier(0.76, 0, 0.24, 1)) with per-blade refractive X-shift (+/-22px), optical specular sheen gradient, and RGB channel edge split along every blade seam. Click triggers an instant scene swap cut; horizontal drag interactively scrubs the prism curtain; window.__vfRenderAt(t) renders any exact timestamp t in [0, 6.0].
2. **Floating Bottom-Right Stage Chrome Pill** — A sleek high-contrast Carbon Void (#090A0D/90, backdrop-blur-md, 1px hairline border) floating pill pinned 16px from the bottom-right corner and carrying data-vf-stage-chrome. Houses Play/Pause toggle (Space shortcut), interactive scrub bar with Signal Vermilion (#FF3B1F) fill and tabular timecode ('00.0s / 06.0s'), quick 'Cut' trigger button, Customize drawer toggle, Export popover ('WebM 60fps' & 'PNG 2x'), and Code drawer toggle.
   Layout: Compact single-row pill (height 42px) pinned fixed bottom-4 right-4 z-50, gracefully condensing labels on 390px mobile screens with zero horizontal overflow.
   Motion: Crisp 180ms hover/press transitions; scrubbing updates blade positions and chromatic dispersion instantaneously.
3. **Customize Drawer & Offline Media Exporter** — Floating dark architectural drawer anchored above the corner pill (tagged data-vf-stage-chrome): live inputs for Brand ([BRAND]), Scene A Headline ([SCENE_A_TITLE]), Scene B Headline ([SCENE_B_TITLE]), and Grid Stamp ([GRID_STAMP]); Blade Geometry segmented toggle ('Diagonal', 'Vertical', 'Chevron'); 3 Swiss Accent Presets ('Stark Vermilion' #FF3B1F, 'Optical Cobalt' #2563EB, 'Acid Signal' #C6FF00); sliders for Blade Count (5-12), RGB Dispersion (0-100%), Refraction Shift, and Speed (0.4x-2.2x); and Reset button. Offline Export buttons download a crisp 2x PNG still or record a deterministic 60fps 6.0s WebM video with zero corner chrome visible.
   Layout: Floating 320px dark glass panel (calc(100vw - 32px) mobile) anchored bottom-16 right-4 with tight 12px grid rhythm and sharp focus states.
   Motion: 200ms vertical reveal; every edit re-renders offscreen scene buffers and updates the optical stage instantaneously.
4. **Web / HyperFrames / Remotion Code Drawer** — Triggered via the Code button in the bottom-right pill (tagged data-vf-stage-chrome): crisp dark code sheet with three copyable tabs—'Web (React Transition)', 'HyperFrames', and 'Remotion'—reflecting the user's current copy, blade count, angle mode, dispersion strength, and accent palette, with one-click Copy confirmation and zero CDN links.
   Layout: Frosted dark sheet (max-width 640px, max-height 76dvh) with tab pills, JetBrains Mono code viewer, and Esc key dismissal.
   Motion: 200ms fade-and-rise drawer transition.

## Assets
- image: 100% procedural HiDPI Swiss architectural scenes (Scene A Light & Scene B Dark), geometric elevation diagrams, isometric prism wireframes, and multi-blade RGB optical compositing drawn in src/engine/prismEngine.ts. Zero external images.
- icon: Minimal UI icons (Play, Pause, SlidersHorizontal, Download, Code2, Copy, Check, RotateCcw, X, Scissors) imported from lucide-react (ISC license).
- font: Self-hosted via @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx.

## Don'ts
- Do NOT surround the pure 100vw x 100vh transition stage with any permanent top navbar, sidebar, marketing prose, or footer.
- Do NOT start on a static single scene or blank frame at t=0: frame zero must open right inside the iconic mid-slice chromatic prism wipe showing both scenes and RGB dispersion seams.
- Do NOT omit data-vf-stage-chrome on the bottom-right floating control pill wrapper and any opened Customize/Export/Code drawer.
- Do NOT load external fonts, scripts, images, or CDN URLs—and never embed CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside the copyable Web/HyperFrames/Remotion code snippets.
- Do NOT reference real architecture firms, software brands, camera brands, competitor names, or calendar dates/years anywhere in copy or code.
- Do NOT emit source maps (sourcemap: false), leak src/ into dist/, make external network requests, or emit console errors at 1440x900 or 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/prism-slice-page-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
