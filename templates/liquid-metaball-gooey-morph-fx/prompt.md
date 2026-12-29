# Liquid Metaball Gooey Morph FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh obsidian studio stage rendering interactive 3D signed-distance-field liquid metaball spheres with specular studio softbox reflections, magnetic pointer attraction, smooth droplet fusion, crisp fintech typography lockup, and three switchable metallic finishes (Volt, Chrome, Obsidian), paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Frontend engineers, creative technologists, fintech product teams, and motion designers looking for a tactile liquid-metal shader hero or video stinger with zero external HDRIs or stock assets.
- Goal: Present a museum-grade metallic metaball morph visible in peak specular fusion right at t=0 that feels magnetically alive on the web and exports cleanly to 60fps WebM, 2x PNG, and code.
- Tone: High-voltage, sculptural, surgical fintech craft—liquid precision with crisp specular highlights and zero gimmicky blur.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/syne (600, 700, 800), @fontsource/space-grotesk (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before locking overlay typography.
  - Centralize all default copy, variable definitions, and the 3 material uniform presets (Volt, Chrome, Obsidian) in src/content.ts.
  - Implement a WebGL2 GLSL 3D SDF raymarching metaball engine in src/engine/metaballGl.ts using polynomial smooth-minimum smin(a, b, k) over 9 periodic orbital spheres plus 1 magnetic pointer sphere, analytical central-difference normals, 3 procedural studio softbox area-light reflections, Fresnel rim glow, subtle dark reflective floor bounce, and preserveDrawingBuffer: true—plus an automatic high-craft Canvas 2D specular metaball fallback if WebGL2 is unavailable.
  - Composite the WebGL2 metaball render and crisp high-DPI vector typography/hairline telemetry onto a unified 2D export/stage canvas (or layered synchronized draw pass) driven by deterministic renderAt(t) for t in [0, 6.0], exposing window.__vfRenderAt = (t: number) => void.
  - Implement offline export in src/utils/exportMedia.ts supporting instant crisp 2x PNG download and deterministic 60fps WebM full-loop (360 frames) recording via canvas.captureStream(60) + MediaRecorder with zero [data-vf-stage-chrome] UI visible.

## Variables
- [BRAND] — Brand name (default: "VOLTICE LABS"). Compact uppercase brand mark stamped above the kinetic headline and inside exported code snippets.
- [HEADLINE] — Center stage headline (default: "LIQUID CAPITAL"). Short 2-word architectural display title anchored cleanly across the studio stage.
- [SUBLINE] — Subheadline descriptor (default: "AUTONOMOUS TREASURY FLOW"). Tight tracked caption rendered beneath the display title.
- [METRIC_STAMP] — Micro telemetry stamp (default: "SDF SURFACE // 60 FPS"). Small monospace studio corner spec inside the canvas composition.
- [MATERIAL] — Default liquid material (default: "Volt"). Active default preset among Volt, Chrome, and Obsidian.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/liquid-metaball-gooey-morph-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Abyssal Ink `#06080A` — Pure obsidian studio stage canvas background
- Graphite Glass `#11151B` — Floating corner pill shell, drawer background, and deep metaball core tone
- Electric Volt `#D4FF00` — Primary acid-volt Fresnel rim highlight, specular energy edge, and active pill indicator
- Liquid Silver `#E6EDF5` — Razor-sharp studio softbox reflections and crisp display typography
- Emerald Current `#00E599` — Secondary iridescent subsurface rim sheen and hover pulse accent
- Slate Muted `#7D8896` — Subtle hairline framing ticks and compact control labels

### Typography
- Display title lockup: Syne (OFL), weights 600/700/800
- Subline and drawer UI: Space Grotesk (OFL), weights 400/500/600/700
- Timecode, shader metrics, and code drawer: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Full-bleed 100vw x 100dvh viewport (overflow: hidden) with generous studio margin framing the centered 3D metaball sculpture (spanning ~56% of viewport height on desktop and ~72% width on mobile); bottom-right floating pill inset 16px from viewport edges.
- Radius: 9999px sleek floating bottom-right control pill; 14px frosted Graphite Glass card for Customize and Code drawers with 1px rgba(230,237,245,0.12) border.
- Motion: Immediate peak-sculpture state at t=0: 9 raymarched liquid spheres are already mid-fusion at center stage with taut molten necks, razor-sharp studio strip reflections, and glowing Electric Volt (#D4FF00) Fresnel edges alongside the crisp display title—never empty or faded out.
- Motion: Deterministic 6.0s periodic loop via window.__vfRenderAt(t): spheres follow exact integer-harmonic Lissajous and orbital orbits (sin/cos multiples of 2*PI*t/6) so droplets continuously orbit, stretch viscous necks, fuse into sculptural forms, and split cleanly back to t=0 with zero seam.
- Motion: Interactive live magnetism: pointer movement attracts a dedicated magnetic satellite sphere with spring-damped velocity (forming elastic gooey bridges when passing near the central cluster); click triggers a damped radial burst impulse that momentarily separates outer droplets before elastic coalescence; drag shifts the procedural studio softbox reflection angle.
- Motion: Prefers-reduced-motion holds a crisp sculpted mid-fusion frame at t=0.4s while keeping interactive material presets, customization, and offline export active.
- Imagery: 100% procedural WebGL2 GLSL 3D signed-distance-field raymarching (with automatic Canvas 2D specular fallback) rendering smooth-minimum liquid metal spheres, mathematical 3-light studio softbox reflections, chromatic Fresnel rim lighting, and crisp canvas-composited Syne/Space Grotesk typography plus subtle corner crosshair ticks. Zero external HDRIs, textures, or photos.

## Pages & Sections
### [BRAND] — Liquid Metaball Gooey Morph FX (`index.html`)
1. **Pure Full-Viewport Liquid Metaball Stage** — A zero-chrome 100vw x 100dvh Abyssal Ink (#06080A) studio stage centered on a sculptural 3D raymarched liquid-metal metaball cluster. Right at t=0, gleaming liquid obsidian-chrome spheres edged with Electric Volt (#D4FF00) and Emerald Current (#00E599) specular rims are actively bridging and fusing at center stage. Framed crisply with a clean, high-contrast editorial typography lockup rendered directly into the unified stage composition: upper hairline tag [BRAND] ('VOLTICE LABS'), bold wide-set Syne 800 headline [HEADLINE] ('LIQUID CAPITAL') with subtle dark-halo contrast separation, tracked subline [SUBLINE] ('AUTONOMOUS TREASURY FLOW'), and a whisper-thin top-left studio mark carrying [METRIC_STAMP] ('SDF SURFACE // 60 FPS').
   Layout: Full-viewport fixed container (100vw x 100dvh, overflow: hidden) with DPR-capped (max 2x) WebGL2 shader canvas composited seamlessly with a 2D vector typography/HUD pass so both desktop (1440x900) and mobile (390x844) maintain balanced negative space and sharp legibility.
   Motion: 60fps deterministic harmonic orbital physics driven by window.__vfRenderAt(t) over a 6.0s loop, augmented live by pointer magnetic droplet attraction, click split-rebound shock impulse, and drag light-rig rotation.
2. **Floating Bottom-Right Stage Chrome Pill** — A compact Graphite Glass (#11151B/88, backdrop-blur-md) floating pill pinned 16px from the bottom-right corner and wrapped in an element carrying data-vf-stage-chrome. Contains Play/Pause button (Space shortcut), sleek Electric Volt (#D4FF00) timeline scrub bar with tabular timecode ('00.0s / 06.0s'), quick Material Preset dots (Volt / Chrome / Obsidian), Customize toggle, Export menu ('WebM 60fps' & 'PNG 2x'), and Code drawer toggle.
   Layout: Single compact horizontal pill (height 42px) pinned fixed bottom-4 right-4 z-50; gracefully compacts on 390px mobile screens with zero horizontal overflow.
   Motion: Tactile 180ms hover/press micro-detents; switching material presets smoothly interpolates shader reflection uniforms over 320ms.
3. **Customize Drawer & Offline Export Engine** — Expandable glass drawer anchored above the corner pill (tagged data-vf-stage-chrome): live text inputs for Brand ([BRAND]), Headline ([HEADLINE]), Subline ([SUBLINE]), and Micro Stamp ([METRIC_STAMP]); 3 rich Material Preset cards ('Volt' #D4FF00/#00E599 on dark graphite, 'Chrome' liquid mirror #E6EDF5/#60A5FA, 'Obsidian' glossy black mirror with amber #FFB800 rim); sliders for Viscosity / Smoothness (smin k 0.25-0.95), Orbit Speed (0.4x-2.2x), and Sphere Count (5-10); Show/Hide Typography Lockup switch; and Reset button. Offline export buttons generate a watermark-free 2x PNG snapshot or a deterministic 60fps 6-second WebM video locally in the browser with live frame counter progress.
   Layout: Floating 320px dark glass panel (calc(100vw - 32px) on mobile) anchored bottom-16 right-4 with clean spacing and crisp contrast.
   Motion: 200ms vertical spring reveal; every uniform change updates the GLSL shader instantaneously at 60fps.
4. **Web / HyperFrames / Remotion Code Drawer** — Collapsible code sheet triggered from the corner pill (tagged data-vf-stage-chrome) with three copyable tabs—'Web (React + GLSL)', 'HyperFrames', and 'Remotion'—dynamically reflecting the active material preset colors, viscosity, speed, and custom copy, complete with one-click copy feedback. Zero external CDN URLs appear anywhere in the snippets.
   Layout: Clean frosted dark drawer (max-width 640px, max-height 76dvh) with tab pills, JetBrains Mono code viewer, and keyboard Esc dismissal.
   Motion: Crisp 200ms slide-and-fade entrance.

## Assets
- image: 100% procedural WebGL2 GLSL 3D SDF metaball shader (with automatic Canvas 2D specular fallback) and vector typography compositing in src/engine/metaballGl.ts. Zero external images or HDRIs.
- icon: Minimal vector icons (Play, Pause, SlidersHorizontal, Download, Code2, Copy, Check, RotateCcw, X, Droplets) from lucide-react (ISC license).
- font: Self-hosted via @fontsource/syne (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), and @fontsource/jetbrains-mono (OFL-1.1) imported in src/main.tsx.

## Don'ts
- Do NOT add permanent page headers, navbars, feature cards, marketing paragraphs, or footers around the pure 100vw x 100vh studio canvas.
- Do NOT start on a blank or faded frame at t=0: the sculpted liquid metaballs and sharp specular highlights must be fully formed and visible from frame zero.
- Do NOT forget data-vf-stage-chrome on the bottom-right pill wrapper and on every opened Customize/Export/Code drawer.
- Do NOT load external HDRIs, textures, CDN fonts, or scripts—and never embed CDN URLs (fonts.googleapis.com, fonts.gstatic.com, unpkg.com, jsdelivr.net, cdnjs.cloudflare.com) inside copyable code tabs.
- Do NOT reference real fintech, crypto, or hardware brands, competitor names, or calendar dates/years anywhere in copy or code.
- Do NOT output source maps (sourcemap: false), leak src/ into dist/, trigger external network requests, or produce console errors on desktop or mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/liquid-metaball-gooey-morph-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
