# Device Frame Scroll Showcase Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage minimalist 60fps motion block for [BRAND] on a deep pitch obsidian (#040507) 100dvh full-bleed canvas. Dead-center floats a sleek, abstract frameless rounded optical-glass mobile or tablet card viewport (strictly zero commercial phone notches, Dynamic Island pills, camera bumps, or hardware silhouettes) executing a buttery deterministic 60fps spring scroll through invented product highlight cards ([CARD_1_TITLE], [CARD_2_TITLE], [CARD_3_TITLE]) paired with micro-parallax inner layer motion, focal card elevation zoom, and a passing diagonal specular glass sweep beneath a crisp floating stage headline ([STAGE_TITLE]). Powered by a pure deterministic t in [0, 1] HTML5 Canvas 2D renderer with a single compact bottom-right floating translucent pill (collapsed by default) that reveals a floating glass Controls/Export popover (16:9, 9:16, 1:1, Alpha, editable copy/palette/speed/viewport form factor, gesture-gated Web Audio SFX, offline 60fps WebM and 2x PNG export) and a slide-over Code drawer with zero-CDN 1-click copy tabs for HTML+GSAP (HyperFrames), Remotion TSX, and React Motion.

- Audience: Product designers, indie software founders, developer-tool marketers, and video producers crafting dark-mode feature launch clips and polished UI highlight motion overlays.
- Goal: Fill 100dvh cleanly with pitch obsidian (#040507) and auto-play a velvet 60fps frameless optical-glass viewport spring scroll dead-center occupying 75%+ of the canvas on initial load, while keeping all live editing, offline 60fps WebM/2x PNG export, and zero-CDN code snippets tucked inside a single collapsed <= 40px bottom-right translucent pill.
- Tone: Precision obsidian optics, sculptural glass luxury, tactile spring choreography, zero interface clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Use Vite 6 with @vitejs/plugin-react and @tailwindcss/vite in vite.config.ts, setting base: './' and build: { sourcemap: false }.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/plus-jakarta-sans/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css) and wait for document.fonts.ready so Canvas 2D typography renders cleanly on first paint.
  - Organize the project into 17 clean modular TypeScript files: index.html, vite.config.ts, src/main.tsx, src/index.css, src/types.ts, src/content.ts, src/engine/math.ts, src/engine/viewportScene.ts, src/engine/renderer.ts, src/engine/exporter.ts, src/engine/audio.ts, src/engine/codegen.ts, src/components/MotionCanvas.tsx, src/components/FloatingPill.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, and src/App.tsx.
  - Make renderFrame(ctx, width, height, t, state) in src/engine/renderer.ts a pure deterministic function of normalized phase t in [0, 1] so live 60fps animation, manual scrubbing, offline 60fps WebM loop recording, and 2x PNG snapshot exports stay frame-accurate and pixel-identical.
  - Centralize all default highlight cards, telemetry sparkline series, copy strings, and optical accent presets in src/content.ts.

## Variables
- [BRAND] — Product or studio name (default: "Aureon Pulse"). Displayed in the page <title>, subtle glass header wordmark, exported filenames, and generated code comments.
- [STAGE_TITLE] — Showcase headline (default: "Precision Telemetry in Real Time"). Short editorial caption rendered cleanly beside or above the floating optical-glass viewport.
- [CARD_1_TITLE] — Highlight card 1 title (default: "Sub-Millisecond Signal Routing"). First invented feature highlight card inside the spring-scrolling glass viewport.
- [CARD_2_TITLE] — Highlight card 2 title (default: "Adaptive Optical Depth Engine"). Second invented feature highlight card with procedural micro-chart visualization.
- [CARD_3_TITLE] — Highlight card 3 title (default: "Zero-Drift Frame Synthesis"). Third invented feature highlight card with procedural waveform telemetry.
- [ACCENT_PRESET] — Default optical accent preset (default: "Electric Cyan"). One of the 4 built-in dark optical palettes: Electric Cyan, Emerald Flux, Solar Amber, or Violet Prism.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/device-frame-scroll-showcase-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Pitch Obsidian `#040507` — Full-bleed 100dvh motion stage void backdrop with deep zero-glare contrast.
- Smoked Optical Glass `#0C1018` — Frameless rounded viewport slab interior surface with subtle inner luminance gradient.
- Elevated Card Slate `#131926` — Product highlight card surface inside the scrolling viewport with crisp specular top edge.
- Chamfered Glass Rim `#273247` — Precision 1px optical edge bevel around the frameless glass slab and inner highlight cards.
- Crisp Titanium `#F8FAFC` — Primary card headings, metric readouts, and high-contrast stage typography.
- Steel Mist `#8A98B0` — Secondary card descriptions, axis ticks, and restrained control pill labels.
- Electric Cyan `#38BDF8` — Primary optical accent illuminating active focal card borders, live sparklines, and rim specular catches.
- Spectral Indigo `#818CF8` — Secondary ambient volumetric backlight and dual-tone gradient harmonic behind the floating glass viewport.

### Typography
- Viewport Feature Headings & Stage Title: Plus Jakarta Sans (OFL), weights 500/600/700
- Card Body & Floating Glass UI: Inter (OFL), weights 400/500/600
- Live Telemetry Values, Timecode & Code: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh obsidian stage with zero permanent chrome. The centered frameless optical-glass viewport slab and subtle ambient halo command 75% to 86% of the stage area with balanced obsidian perimeter breathing room; inner highlight cards use 18px internal padding and 14px vertical rhythm. Floating translucent control pill anchored 16px from bottom-right viewport edges.
- Radius: 30px continuous rounded optical-glass slab corners (strictly frameless — no thick hardware bezel or screen cutout), 18px inner highlight card radius, 9999px pill radius on the collapsed bottom-right floating control bar, 20px outer radius on the floating dark-glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer.
- Motion: Deterministic 60fps 7.5-second cyclic loop driven strictly by normalized phase t in [0, 1] (adjustable via 0.5x, 1x, 1.5x, and 2x speed multipliers), wrapping smoothly through 3 distinct highlight stop plateaus so t = 1.0 seamlessly returns to t = 0.0 without visual jump.
- Motion: Buttery piecewise spring-damped scroll curve: each 1/3 cycle executes an underdamped critically tuned analytical spring transition (zeta = 0.78, omega = 13.5) to glide cleanly from one highlight card to the next, settling with a silky micro-overshoot and calm dwell window.
- Motion: Micro-parallax depth & focal card zoom: as a highlight card approaches the viewport sweet-spot, it smoothly scales from 0.94 to 1.035, illuminates its 1px rim in #38BDF8, and shifts its internal procedural vector chart and metric chip at 1.28x parallax offset relative to the card body while outgoing cards dim gracefully to 0.56 opacity.
- Motion: Continuous optical glass specular sweep: a tilted luminous glare band sweeps across the chamfered glass surface along a gentle Lissajous curve while subtle floating perspective tilt shifts the slab rim highlight by +-1.2deg in sync with scroll velocity.
- Motion: Respect prefers-reduced-motion: opens paused on the dramatic focal frame (t = 0.36) with the central card zoomed and specular glass rim catching #38BDF8 light, while still permitting manual play, scrubbing, and instant WebM/PNG export.
- Imagery: 100% code-drawn vector optical graphics in HTML5 Canvas 2D: an abstract frameless smoked-glass viewport slab with precision gradient rim lighting, subtle recessed aurora backlight (#38BDF8 / #818CF8), and procedural product highlight cards featuring real-time animated Bezier signal curves, layered concentric depth rings, and harmonic pulse bars. Strictly zero commercial phone hardware silhouettes, zero notches, zero OS chrome, and zero external raster images.

## Pages & Sections
### [BRAND] — Device Frame Scroll Showcase Motion (`index.html`)
1. **Pure Obsidian 60fps Motion Stage** — Fills 100dvh x 100vw cleanly on #040507 Pitch Obsidian (or subtle dark transparency checkerboard strictly for in-browser preview when Alpha mode is selected). Dead-center high-DPI HTML5 Canvas occupies 75%+ of the viewport immediately on load with zero permanent header, zero sidebar, zero bottom timeline bar, and zero footer. Renders: (1) subtle atmospheric radial glow (#38BDF8 + #818CF8 at low optical opacity) breathing softly behind the viewport slab, (2) a sleek, abstract frameless rounded optical-glass viewport slab (switchable between Portrait Glass Card and Wide Tablet Slab inside Controls; strictly zero phone notch, zero Dynamic Island, zero camera bump, zero side buttons, zero OS status icons) outlined by a luminous 1px chamfered rim gradient, (3) an understated top interior glass bar displaying only an invented geometric brand mark + [BRAND] wordmark and a minimal progress dot indicator (3 micro-dots showing active scroll stop), (4) the spring-scrolling stack of 3 seamlessly looping product highlight cards ([CARD_1_TITLE] with animated Bezier latency trace and '0.42 ms' metric pill, [CARD_2_TITLE] with layered parallax concentric optical rings and '120 Hz' badge, and [CARD_3_TITLE] with animated spectral pulse waveform and '99.98%' telemetry pill) plus a clean floating stage micro-caption ([STAGE_TITLE]) integrated harmoniously into the composition, and (5) a diagonal glass specular sheen gliding across the entire slab surface. Clicking the canvas toggles play/pause instantly.
   Layout: Fixed 100dvh full-viewport obsidian stage flex-centered with zero scrollbars and zero horizontal overflow at both 1440x900 desktop and 390x844 mobile. Automatically fits 16:9 (1280x720), 9:16 (720x1280), 1:1 (1080x1080), and Alpha aspect frames cleanly inside the viewport at full devicePixelRatio.
   Motion: Continuous 60fps requestAnimationFrame loop stepping deterministic t in [0, 1], analytical spring scroll stops, focal card zoom, internal chart parallax, chamfered rim specular catch, and Spacebar / stage-click play/pause.
2. **Floating Bottom-Right Control Pill** — One tiny sleek translucent dark-glass pill docked in the bottom-right corner, collapsed by default on initial load so the pitch-obsidian showcase stage stays cinema-pure. Houses exactly four compact high-contrast controls separated by fine #273247 hairlines: Play/Pause icon button, Controls button, Export button, and Code button. Displays a subtle cyan recording fill only while exporting a WebM video loop. Zero VibeFather text or footer attribution anywhere.
   Layout: Fixed bottom-4 right-4 z-30, height strictly 38px (<= 40px), smoked translucent glass rgba(12,16,24,0.78) with backdrop-blur-md, 1px rgba(255,255,255,0.12) border, crisp #F8FAFC icons and labels fitting cleanly on 390px mobile without colliding with the glass viewport.
   Motion: 150ms tactile border luminance brighten on hover, 0.97 scale press detent, smooth 180ms popover activation indicator.
3. **Floating Glass Controls & Export Popover** — Opens cleanly above the bottom-right pill only when the user clicks Controls or Export (collapsed on load; closes via outside click, close icon, or Escape). Houses: (1) Aspect & Alpha switcher ('16:9', '9:16', '1:1', 'Alpha') showing exact pixel resolution (1280x720, 720x1280, 1080x1080) plus Viewport Form switcher ('Portrait Card' vs 'Tablet Slab'), (2) compact deterministic t scrub slider (0.00s to 7.50s) and Speed selector ('0.5x', '1x', '1.5x', '2x'), (3) Live Copy editors for Brand Name, Stage Title, and all 3 Highlight Card titles updating the canvas live, (4) 4 curated Dark Optical Palette swatches ('Electric Cyan' #38BDF8/#818CF8, 'Emerald Flux' #34D399/#22D3EE, 'Solar Amber' #FBBF24/#F97316, 'Violet Prism' #A855F7/#EC4899) initialized to [ACCENT_PRESET] plus Specular Sweep toggle, (5) Gesture-gated Web Audio SFX mute/unmute toggle synthesizing tactile sub-bass spring scroll detents and crystal focus ticks strictly on user opt-in (muted by default), and (6) real offline Export actions: 'Export 60fps WebM' (deterministic single-pass 60fps MediaRecorder VP9/VP8 capture of one complete loop t: 0 -> 1 with live percentage progress and download as <brand-slug>-scroll-showcase.webm) and 'Export 2x PNG' (offscreen 2x high-DPI snapshot at current t preserving true alpha channel in Alpha mode downloading <brand-slug>-scroll-showcase-2x.png).
   Layout: Fixed bottom-16 right-4 z-40, width 340px on desktop and calc(100vw - 32px) max-w-[340px] on 390px mobile, max-height 72dvh with subtle internal scrollbar if needed, dark smoked glass rgba(12,16,24,0.92) + backdrop-blur-xl + 1px rgba(255,255,255,0.12) border.
   Motion: 200ms cubic-bezier(0.16, 1, 0.3, 1) rise-and-fade reveal from the bottom-right pill; live luminous cyan progress fill inside Export 60fps WebM.
4. **Slide-Over Multi-Engine Code Drawer** — Slides out from the right edge only when clicking Code in the floating pill (closed by default). Provides three 1-click copy tabs synchronized live with the user's edited titles, palette, viewport proportion, and speed: (1) 'HTML+GSAP (HyperFrames)' outputting a clean HyperFrames-ready standalone HTML + ES module GSAP timeline script with local 'gsap' import and deterministic window.__hfSeek(t) hook, (2) 'Remotion TSX' outputting a clean Remotion Composition using useCurrentFrame, useVideoConfig, spring, and interpolate for the frameless optical-glass spring scroll, and (3) 'React Motion' outputting a modular React + 'motion/react' component. Includes a crisp 1-click 'Copy Code' button with 1.8s 'Copied' confirmation feedback. Strictly zero external CDN URLs and zero VibeFather strings in every tab.
   Layout: Fixed inset-y-3 right-3 z-50, width 460px on desktop and calc(100vw - 24px) on 390px mobile, dark obsidian glass sheet rgba(10,14,22,0.96) with 1px #273247 border, crisp JetBrains Mono code viewport on #040507 surface, dimmed backdrop click-to-close.
   Motion: 240ms smooth spring slide-in from right edge with gentle backdrop fade and animated active tab indicator.

## Assets
- font: Self-host Plus Jakarta Sans (weights 500, 600, 700), Inter (weights 400, 500, 600), and JetBrains Mono (weights 400, 500) via @fontsource/plus-jakarta-sans, @fontsource/inter, and @fontsource/jetbrains-mono (OFL-1.1). Zero external font CDNs.
- icon: Use lucide-react (ISC license) exclusively for compact floating pill, glass popover, and code drawer UI controls (Play, Pause, SlidersHorizontal, Download, Code2, Volume2, VolumeX, Copy, Check, X, Smartphone, Tablet, Film, Image).
- image: 100% procedural code-drawn optical graphics in src/engine/viewportScene.ts rendered onto HTML5 Canvas 2D — frameless chamfered optical-glass viewport, volumetric halo, Bezier telemetry curves, concentric depth rings, and harmonic pulse bars with zero external image downloads.

## Don'ts
- Strictly NEVER draw commercial phone or tablet hardware silhouettes: no screen notch, no Dynamic Island pill, no front camera punch-hole, no speaker grille, no rear camera bump, no metallic side buttons, no recognizable mobile OS status bar (signal bars, battery icons, clock), and no Apple or Android home indicator bar. The viewport must be a pure abstract frameless rounded optical-glass card.
- Never render a permanent top toolbar, permanent right inspector sidebar, permanent heavy bottom timeline deck, or page footer on load; the initial viewport must open as a pure pitch-obsidian (#040507) 100dvh full-bleed motion stage with only one collapsed <= 40px translucent floating pill in the bottom-right corner.
- Never include VibeFather or 'Template by VibeFather' strings anywhere in the rendered UI, canvas artwork, page footer, or copyable code snippets (omit any footer and do not render [CREDIT] inside the stage).
- Never use the phrase 'Vibe Motion' anywhere in UI text, code comments, titles, or exported snippets; use 'Motion Block' or '60fps Motion'.
- Never include external CDN URLs (no fonts.googleapis.com, unpkg.com, cdn.jsdelivr.net, cdnjs.cloudflare.com) in index.html, TypeScript source, or generated HTML+GSAP / Remotion / React Motion code snippets.
- Never use href='./' or bare directory links anywhere; use href='#' only when an anchor is needed, and button elements for interactive controls.
- Never include calendar dates, calendar years, real company names, or real app screenshots anywhere in the UI or glass viewport cards.
- Never autoplay Web Audio on page load; synthesize subtle tactile scroll detents purely via the Web Audio API strictly after an explicit user click on the SFX unmute toggle, with zero external audio files.
- Never ship source maps (set build.sourcemap: false), keep dist/ under 20 MB, and never hide sections with clip-path + IntersectionObserver.
- Zero backend, zero external API calls, zero horizontal overflow, and zero console errors at both 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/device-frame-scroll-showcase-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
