# Aurora Silk Mesh Shader Background FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh real-time WebGL GLSL silk mesh gradient shader motion asset for [BRAND], featuring sculpted diagonal fluid folds, specular satin highlights, crisp film grain, interactive pointer turbulence, 5 curated studio palettes, deterministic 60fps seamless looping via window.__vfRenderAt(t), offline 60fps WebM and 2x PNG export, and copyable Web, HyperFrames, and Remotion snippets.

- Audience: Frontend developers, brand designers, SaaS founders, and video editors seeking a silky 60fps luminous mesh backdrop ready for live hero embeds or high-frame-rate video loops.
- Goal: Deliver a razor-clean, hardware-accelerated diagonal silk shader vivid at t=0 with tactile pointer wakes, instant palette and copy customization, clean watermark-free WebM and 2x PNG export, and zero visual clutter.
- Tone: Luminous-fintech optical elegance—sculpted liquid satin folds, jewel-like cobalt and cyan luminance, editorial restraint, zero generic muddy blur blobs.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/inter (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts for subpath-safe static hosting.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/jetbrains-mono (400, 500), and @fontsource/inter (400, 500, 600) in src/main.tsx.
  - Author the custom periodic GLSL fragment shader in src/shaders/auroraSilk.ts with preserveDrawingBuffer: true on WebGL context creation and a graceful Canvas 2D multi-ribbon fallback when WebGL is unavailable.
  - Centralize default copy and 5 curated palettes in src/content.ts and expose window.__vfRenderAt = (tSeconds: number) => void on mount to render exact deterministic loop timestamps.

## Variables
- [BRAND] — Brand Name (default: "SOVRA"). Short fictional fintech or software brand shown in the toggleable stage overlay.
- [EYEBROW] — Stage Eyebrow Tag (default: "SILK MESH SHADER // 60FPS"). Compact uppercase monospace label floating above the hero headline.
- [HEADLINE] — Stage Display Headline (default: "Liquid light built for live interfaces."). Concise 5–7 word hero headline previewed over the moving silk shader.
- [SUBHEAD] — Stage Micro Caption (default: "Multi-stop GLSL drapery with pointer turbulence and deterministic loop capture."). Single short supporting line kept cleanly legible over the backdrop.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Abyssal Navy `#050916` — Deep shadow trough anchor of the default Luminous Cobalt shader
- Electric Cobalt `#2952FF` — Primary diagonal silk body midtone stop
- Luminous Cyan `#00E5FF` — High-energy satin ridge crest highlight
- Coral Prism `#FF4D8D` — Secondary warm chromatic inflection woven through upper silk folds
- Pearl Mist `#E8F8FF` — Crisp specular silk sheen peak and high-contrast display headline ink
- Ice Slate `#B8CCE0` — Supporting overlay subcaption and monospace telemetry tint

### Typography
- Stage Overlay Display: Plus Jakarta Sans (OFL), weights 500/600/700
- Eyebrow & Code Snippets: JetBrains Mono (OFL), weights 400/500
- Drawer Controls: Inter (OFL), weights 400/500/600

### Layout & motion
- Spacing: Zero-margin 100vw x 100vh full-bleed WebGL canvas with centered overlay container max-width 760px (24px horizontal padding on mobile). Bottom-right floating stage chrome pill pinned 16px from viewport edges.
- Radius: Floating stage pill 9999px, overlay eyebrow hairline pill 9999px, Customize/Export/Code popovers 16px, palette swatches 10px.
- Motion: Seamless periodic 8.0-second loop math inside GLSL using circular phase coordinates (cos(angle), sin(angle)) mapped into 3-octave domain-warped diagonal silk ribbons so frame 0 and frame 480 match identically with vivid diagonal light folds already active at t=0.
- Motion: Finite-difference surface normal estimation inside the fragment shader drives crisp directional satin specular highlights along every fold crest, preventing flat blurry gradient aesthetics.
- Motion: Interactive pointer turbulence uniform (uPointer, uVelocity) applies smooth damped Gaussian swirl and wake displacement around the cursor or touch drag point with exponential decay.
- Motion: Smooth 420ms GPU uniform interpolation whenever switching among the 5 curated palettes so colors melt seamlessly into one another.
- Motion: Respects prefers-reduced-motion by slowing ambient drift to a calm paused hero frame while preserving manual scrubbing, palette switching, and export.
- Imagery: 100% real-time procedural WebGL GLSL fragment shader with fine procedural film grain dithering and an automatic high-DPI Canvas 2D multi-stop silk fallback. Zero external image or video files.

## Pages & Sections
### [BRAND] — Aurora Silk Mesh Shader Background FX (`index.html`)
1. **Full-Bleed WebGL Aurora Silk Stage** — A full-viewport 100vw x 100vh WebGL canvas rendering layered diagonal liquid-silk mesh waves with vivid luminous folds, specular satin highlights, subtle chromatic dispersion along ridge creases, and fine photographic film grain immediately visible at t=0. Centered transparently over the silk sits a clean, toggleable minimalist editorial lockup showing the hairline pill [EYEBROW], bold Plus Jakarta Sans headline [HEADLINE] with tight -0.035em tracking, concise [SUBHEAD], and a subtle tracked [BRAND] micro-signature underneath. No heavy cards, no navbars, no CTA button clutter, and no page footers—toggling Overlay Off in the Customize drawer turns the stage into a 100% pure textless shader backdrop ready for hero backgrounds or video export.
   Layout: Fixed 100vw x 100vh viewport with overflow: hidden; WebGL canvas sized at devicePixelRatio up to 2x; centered pointer-events-none typographic veil spanning max-width 760px with fluid clamp(2.1rem, 5.4vw, 4.5rem) headline sizing so 1440x900 desktop and 390x844 mobile both frame symmetrically.
   Motion: Continuous 60fps periodic GLSL flow with smooth pointer-driven fluid wakes; deterministic window.__vfRenderAt(t) updates uTime directly and renders synchronously for exact frame export.
2. **Five Curated Palettes & Offline Shader Export Pipeline** — Built-in palette bank with 5 signature luminous-fintech colorways smoothly interpolated in shader uniforms: (1) Luminous Cobalt (#050916, #2952FF, #00E5FF, #FF4D8D, #E8F8FF), (2) Solar Copper (#0A0605, #E8381A, #FF991A, #FFE4A0, #6D28D9), (3) Emerald Silk (#04100E, #00A878, #38F2C2, #1D4ED8, #DCFFF5), (4) Obsidian Gold (#07080B, #1E243B, #D6A13C, #FFF0C4, #4F46E5), and (5) Porcelain Iridescent (#F4F7FC, #3B82F6, #06B6D4, #EC4899, #FFFFFF with dark ink auto-contrast #0B1220 for the optional overlay). Offline export composites the crisp WebGL shader (and optional typography overlay if toggled on) onto a clean high-DPI capture canvas for instant 2x PNG download and watermark-free 60fps 8-second WebM recording via MediaRecorder with live progress readout.
   Layout: Palette uniform bank and offscreen compositor run entirely client-side with zero external assets and zero chrome bleed in exported frames.
   Motion: Palette transitions interpolate all five RGB vec3 stops over 420ms ease-out; WebM export steps cleanly across the 8.0-second seamless loop at 60fps.
3. **Floating Studio Chrome Pill & Drawers** — Minimal bottom-right floating glass pill pinned 16px inset and wrapped in a container carrying data-vf-stage-chrome so thumbnail and hover-preview pipelines automatically hide it. Collapsed bar includes Play/Pause button, interactive timeline scrub bar with tabular timestamp (0.0s / 8.0s), quick dot indicator of the active palette, and Customize, Export, and Code toggles. Customize drawer offers inputs for Brand ([BRAND]), Eyebrow ([EYEBROW]), Headline ([HEADLINE]), Subhead ([SUBHEAD]), Overlay visibility switch (On/Off), 5 palette swatch cards, and precision sliders for Flow Speed (0.2x–2.5x), Silk Tension (0.5–2.0), Pointer Turbulence (0%–150%), and Film Grain (0%–100%). Export drawer offers Download 2x PNG and Record 60fps WebM (8s seamless loop) with progress indicator. Code drawer provides live-synced copyable snippets across three tabs: Web (React + WebGL TSX component), HyperFrames (deterministic renderAt(t) HTML/GLSL block), and Remotion (useCurrentFrame WebGL composition).
   Layout: Fixed bottom-4 right-4 z-50 wrapper with data-vf-stage-chrome; single active popover anchored cleanly above the pill within viewport bounds on both desktop and 390px mobile.
   Motion: Popovers reveal with 180ms smooth spring-ease fade and lift; copy button displays instant copied confirmation.

## Assets
- font: Self-hosted via @fontsource/plus-jakarta-sans, @fontsource/jetbrains-mono, and @fontsource/inter (OFL-1.1), bundled locally by Vite.
- icon: Minimal studio control icons imported from lucide-react (ISC).
- image: 100% custom procedural GLSL WebGL fragment shader and Canvas 2D fallback with built-in film grain; zero external images or textures.

## Don'ts
- No permanent navigation bars, top headers, sidebars, feature cards, marketing sections, or footers outside the full-viewport shader stage.
- Never omit data-vf-stage-chrome on the outer bottom-right floating control pill and drawer wrapper.
- Never fake the effect with sluggish CSS blur divs alone; implement a real custom WebGL GLSL fragment shader with smooth diagonal satin ridges, specular lighting, and a clean Canvas 2D fallback.
- Never render a blank or washed-out low-contrast frame at t=0; sculpted luminous folds must span the viewport immediately on first frame.
- No backend, no external API requests, no CDN fonts or scripts, no external textures, no source maps in dist/, and zero console errors on 1440x900 desktop or 390x844 mobile.
- Never mention VibeFather inside the demo UI or generated code snippets, never include calendar years or real brand names, and never copy external shader code.
- Respect prefers-reduced-motion and keep dist/ well under 20 MB.

---
— Prompt by VibeFather · https://vibefather.ai/t/aurora-silk-mesh-shader-background-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
