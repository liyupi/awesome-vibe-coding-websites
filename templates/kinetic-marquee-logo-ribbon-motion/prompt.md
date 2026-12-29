# Kinetic Marquee Logo Ribbon Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage minimalist 60fps motion block for [BRAND] on a crisp studio white (#FFFFFF) 100dvh full-bleed canvas. It showcases a velvet-smooth dual-track counter-flowing kinetic brand-glyph marquee ribbon displaying invented abstract geometric studio marks ([MARQUEE_MARKS_TOP] on the upper track and [MARQUEE_MARKS_BOTTOM] on the lower track) beneath a refined micro-caption ([EYEBROW_LABEL]), complete with optical frosted edge fade masks, subtle harmonic velocity skew, and a passing diagonal specular sheen. Built around a deterministic t in [0, 1] HTML5 Canvas 2D engine with a single compact bottom-right floating translucent pill (collapsed by default) that reveals a glass Controls/Export popover (16:9, 9:16, 1:1, Alpha, live copy/palette/speed, gesture-gated Web Audio SFX, offline 60fps WebM and 2x PNG export) and a slide-over Code drawer with zero-CDN 1-click copy tabs for HTML+GSAP (HyperFrames), Remotion TSX, and React Motion.

- Audience: Design engineers, motion designers, startup founders, and video creators producing hero partner ribbons, launch trailers, and crisp alpha-channel motion overlays.
- Goal: Fill 100dvh cleanly with pure studio white (#FFFFFF) and auto-play a velvet 60fps dual-track kinetic brand-glyph marquee dead-center occupying 75%+ of the canvas on initial load, while tucking live customization, offline 60fps WebM/2x PNG export, and zero-CDN code generation behind one tiny collapsed bottom-right translucent pill.
- Tone: Swiss optical minimalism, crisp architectural precision, effortless velvet kinetic polish, zero dashboard clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Use Vite 6 with @vitejs/plugin-react and @tailwindcss/vite in vite.config.ts, setting base: './' and build: { sourcemap: false }.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css) and await document.fonts.ready before initial Canvas 2D measurement so canvas typography renders crisply without fallback flicker.
  - Structure the project cleanly into 17 modular TypeScript files: index.html, vite.config.ts, src/main.tsx, src/index.css, src/types.ts, src/content.ts, src/engine/math.ts, src/engine/glyphs.ts, src/engine/renderer.ts, src/engine/exporter.ts, src/engine/audio.ts, src/engine/codegen.ts, src/components/MotionCanvas.tsx, src/components/FloatingPill.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, and src/App.tsx.
  - Make renderFrame(ctx, width, height, t, state) in src/engine/renderer.ts a pure deterministic function of normalized loop phase t in [0, 1] so live 60fps preview, manual scrubber seeks, offline 60fps WebM single-pass capture, and 2x PNG snapshot exports produce pixel-identical frames.
  - Keep every editable string, default preset, palette definition, and procedural glyph assignment centralized in src/content.ts.

## Variables
- [BRAND] — Studio or product name (default: "Kestrel Labs"). Used in the page <title>, downloaded filenames, and exported code snippet comments.
- [EYEBROW_LABEL] — Ribbon micro-caption (default: "CRAFTED FOR VELOCITY TEAMS"). Short uppercase tracking label rendered delicately above the dual marquee tracks.
- [MARQUEE_MARKS_TOP] — Top track studio names (comma-separated) (default: "NORDRIC, HELIOGRID, VECTRAFLOW, SOLSTICE, MONOLITHIC, KINETIKA"). 6 invented studio or platform names paired with original procedural geometric emblems.
- [MARQUEE_MARKS_BOTTOM] — Bottom track studio names (comma-separated) (default: "AETHERIC, QUARRY, FORMWORK, PARALLAXA, LUMENIS, VERDANT"). 6 invented studio or platform names scrolling counter-direction on the lower track.
- [ACCENT_PRESET] — Default specular palette preset (default: "Cobalt Prism"). One of the 4 built-in studio light palettes: Cobalt Prism, Signal Vermilion, Emerald Quartz, or Obsidian Mono.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/kinetic-marquee-logo-ribbon-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Studio Pure White `#FFFFFF` — Full-bleed 100dvh motion stage background and left/right optical frosted edge fade mask anchor.
- Ceramic Tile Surface `#F8FAFC` — Sculpted marquee emblem pill fill and subtle resting architectural card surface.
- Hairline Silver `#E2E8F0` — Crisp 1px tile borders, Swiss perimeter registration hairlines, and glass pill dividers.
- Precision Graphite `#0B0F19` — Primary geometric glyph ink, marquee wordmark typography, and active pill button contrast.
- Muted Slate `#64748B` — Micro-eyebrow caption, secondary telemetry readouts, and inactive control icons.
- Cobalt Prism `#1D4ED8` — Primary studio accent highlight for geometric glyph cores, active badge states, and export button focus.
- Cyan Specular Glint `#0EA5E9` — Diagonal passing optical light sheen band and rim reflection catching tile edges across the marquee.
- Signal Vermilion `#E11D48` — Alternate warm Swiss accent preset available in the Controls popover and live palette switcher.

### Typography
- Marquee Wordmarks & Display Labels: Space Grotesk (OFL), weights 500/600/700
- Floating Controls & Drawer UI: Inter (OFL), weights 400/500/600
- Timecode, Dimensions & Code Drawer: JetBrains Mono (OFL), weights 400/500

### Layout & motion
- Spacing: Full-bleed 100dvh viewport with zero outer chrome. Centered motion composition occupies 75% to 88% of viewport width and height with generous studio white breathing room; dual marquee tracks separated by a 20px vertical gutter, glyph tiles spaced by 24px horizontal gaps (scaling proportionally for 9:16 and 1:1 frames). Floating control pill anchored 16px from bottom-right viewport edges.
- Radius: 16px sculpted glyph tile corners, 9999px pill radius on the collapsed bottom-right floating control bar and micro-eyebrow capsule, 20px outer radius on the floating glass Controls/Export popover, and 16px left-edge radius on the slide-over Code drawer.
- Motion: Deterministic 60fps loop driven purely by normalized phase t in [0, 1] over a default 6.0-second cycle (adjustable via 0.5x, 1x, 1.5x, and 2x speed multipliers) with exact integer track wrap so frame t = 1.0 matches t = 0.0 seamlessly with zero jump.
- Motion: Dual-track counter-flow: upper track glides smoothly leftward by exactly one full modular sequence width per loop while the lower track glides rightward by one full sequence width with a 0.35 phase offset for rich woven visual rhythm.
- Motion: Harmonic velocity skew curve: horizontal drift velocity carries a subtle sinusoidal surge v(t) = 1 + 0.22 * sin(2 * PI * t), coupling tile horizontal shear skewX (-3.8deg to +3.8deg proportional to instantaneous acceleration) for tactile elastic inertia without losing legibility.
- Motion: Diagonal specular light sweep: a 22deg luminous optical sheen (#0EA5E9 + #FFFFFF soft gradient band) sweeps across both ribbons twice per loop, transiently brightening tile 1px borders, boosting geometric glyph accent opacity, and casting a crisp micro-highlight across each emblem it crosses.
- Motion: Optical frosted edge fade masks: smooth multi-stop horizontal feather masks on both left and right ends (18% width each) dissolve entering and exiting glyph cards seamlessly into pure #FFFFFF (or pure alpha 0 in Alpha mode) using Canvas destination-in masking on an offscreen ribbon layer.
- Motion: Respect prefers-reduced-motion: automatically starts paused on an iconic balanced composition frame (t = 0.28) where the specular sheen illuminates the central emblems while allowing manual play, scrub, and export.
- Imagery: 100% procedural code-drawn vector geometry inside HTML5 Canvas 2D. Twelve completely original abstract geometric studio emblems (aperture diamond, dual-orbit rings, stepped prism chevron, split meridian disc, modular bracket knot, tri-facet hexagon, concentric wave gate, offset grid quartet, kinetic ribbon arc, radial compass star, chamfered monolith, and twin-tangent lens) rendered with crisp sub-pixel precision. Zero raster stock photography and zero real company logos.

## Pages & Sections
### [BRAND] — Kinetic Marquee Logo Ribbon Motion (`index.html`)
1. **Pure Full-Bleed 60fps Motion Stage** — Fills 100dvh x 100vw cleanly on #FFFFFF (or subtle optical transparency checkerboard strictly for in-browser preview when Alpha mode is selected). Dead-center high-DPI HTML5 Canvas occupies 75%+ of the viewport immediately on load with zero permanent header, zero sidebar, zero bottom timeline bar, and zero footer. Renders: (1) subtle architectural perimeter corner tick hairlines in #E2E8F0 framing the active aspect ratio (16:9 default on desktop, cleanly fitted without clipping on 390x844 mobile), (2) refined top eyebrow micro-capsule showing [EYEBROW_LABEL] flanked by two subtle 1px horizontal rules and a pulsing Cobalt Prism status dot, (3) dual-track counter-flowing kinetic brand-glyph marquee displaying the 6 upper tiles ([MARQUEE_MARKS_TOP]) and 6 lower tiles ([MARQUEE_MARKS_BOTTOM]) where each sculpted #F8FAFC ceramic tile houses a unique procedural geometric vector glyph on the left and bold Space Grotesk tracking-tight wordmark on the right, (4) an offscreen-composited multi-stop optical frosted edge fade mask cleanly melting ribbon ends into pure #FFFFFF (or true alpha 0 in Alpha mode), and (5) a sweeping diagonal specular light beam catching tile rims and glyph accents as it travels across the ribbon. Clicking anywhere on the canvas toggles play/pause smoothly.
   Layout: Fixed 100dvh full-viewport stage flex-centered with zero scrollbars and zero overflow at both 1440x900 desktop and 390x844 mobile. When switching between 16:9 (1280x720), 9:16 (720x1280), 1:1 (1080x1080), and Alpha, the canvas stage smoothly fits inside the viewport with crisp Aspect-locked framing and full retina DPR clarity.
   Motion: Continuous 60fps requestAnimationFrame loop stepping deterministic t in [0, 1], synchronized velocity skew, counter-flowing dual tracks, specular sheen pass, and instant Spacebar or stage-click play/pause.
2. **Floating Bottom-Right Control Pill** — One tiny sleek translucent floating pill docked in the bottom-right corner, collapsed by default on initial load so the white motion stage stays pure and distraction-free. Contains exactly four compact crisp actions separated by hairline dividers: Play/Pause icon button, Controls button, Export button, and Code button. Displays subtle active highlight dot on the open panel button and an inline percentage indicator only while recording a WebM export. Contains zero VibeFather text or attribution links.
   Layout: Fixed bottom-4 right-4 z-30, height strictly 38px (<= 40px), frosted translucent surface rgba(255,255,255,0.82) with backdrop-blur-md, 1px #E2E8F0 border, soft ambient elevation shadow, compact horizontal flex row that fits effortlessly on 390px mobile without crowding the centered motion ribbon.
   Motion: 150ms tactile hover tint, subtle 0.97 scale press detent, and smooth 180ms spring opacity/scale transition when toggling popovers.
3. **Floating Glass Controls & Export Popover** — Opens cleanly above the bottom-right pill only when the user clicks Controls or Export (starts closed on load, closes via outside click, close icon, or Escape). Organized with a crisp segmented header switching between Customize and Export views (or compact stacked sections): (1) Aspect & Frame switcher pills ('16:9', '9:16', '1:1', 'Alpha') showing exact output dimensions (1280x720, 720x1280, 1080x1080), (2) compact deterministic t scrubber slider (0.00s to 6.00s) and Speed pills ('0.5x', '1x', '1.5x', '2x'), (3) Live Copy editors for Eyebrow Label, Top Track Marks, and Bottom Track Marks updating the live Canvas immediately, (4) 4 curated Studio Palette swatches ('Cobalt Prism' #1D4ED8/#0EA5E9, 'Signal Vermilion' #E11D48/#FB7185, 'Emerald Quartz' #059669/#10B981, 'Obsidian Mono' #0B0F19/#64748B) initialized to [ACCENT_PRESET] plus Skew Intensity toggle ('Subtle', 'Dynamic', 'Flat'), (5) Gesture-gated Procedural SFX mute/unmute toggle synthesizing delicate glass-sheen sweeps and mechanical detent clicks via Web Audio API strictly after user opt-in, and (6) real offline Export buttons: 'Export 60fps WebM' (deterministic single-pass MediaRecorder VP9/VP8 capture of one complete t: 0 -> 1 loop with live progress bar and automatic download as <brand-slug>-marquee.webm) and 'Export 2x PNG' (offscreen 2x DPR render at current t with transparent background preserved in Alpha mode downloading <brand-slug>-marquee-2x.png).
   Layout: Fixed bottom-16 right-4 z-40, width 340px on desktop and calc(100vw - 32px) max-w-[340px] on 390px mobile, max-height 72dvh with internal clean scroll if needed, frosted white glass rgba(255,255,255,0.92) + backdrop-blur-xl + 1px #E2E8F0 border and refined shadow.
   Motion: Crisp 200ms cubic-bezier(0.16, 1, 0.3, 1) entrance upward by 8px from the pill anchor; smooth animated progress fill inside Export 60fps WebM.
4. **Slide-Over Multi-Engine Code Drawer** — Opens from the right edge only when clicking Code in the floating pill (starts closed on load). Features three 1-click copy tabs dynamically reflecting the user's current copy, palette, aspect ratio, and speed: (1) 'HTML+GSAP (HyperFrames)' generating a clean self-contained HyperFrames-compatible HTML + module ES script importing local 'gsap' with deterministic progress scrubber hook window.__hfSeek(t), (2) 'Remotion TSX' generating a clean Remotion Composition component using useCurrentFrame, useVideoConfig, and interpolate to render the exact dual-track marquee and specular sweep deterministically, and (3) 'React Motion' generating a drop-in React + 'motion/react' component with modular props. Includes a high-contrast 'Copy Code' button with 1.8s 'Copied' confirmation badge and a subtle zero-CDN note. Every generated snippet contains zero external CDN URLs and zero VibeFather references.
   Layout: Fixed inset-y-3 right-3 z-50, width 460px on desktop and calc(100vw - 24px) on 390px mobile, frosted light glass sheet rgba(255,255,255,0.96) with crisp #0B0F19 monospace code well (#0F172A dark code surface with clean syntax indentation), subtle dimmed backdrop click-to-close.
   Motion: Smooth 240ms spring slide-in from the right edge with backdrop fade; instant tab underline slide.

## Assets
- font: Self-host Space Grotesk (weights 500, 600, 700), Inter (weights 400, 500, 600), and JetBrains Mono (weights 400, 500) via @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono (OFL-1.1). Zero external font CDNs.
- icon: Use lucide-react (ISC license) exclusively for compact floating pill, popover, and code drawer UI icons (Play, Pause, SlidersHorizontal, Download, Code2, Volume2, VolumeX, Copy, Check, X, Sparkles, Film, Image).
- image: 100% code-drawn vector geometry in src/engine/glyphs.ts rendered directly onto HTML5 Canvas 2D — twelve original abstract geometric studio emblems with zero raster downloads, zero trademarks, and zero external image requests.

## Don'ts
- Never render a permanent top toolbar, permanent right inspector sidebar, permanent heavy bottom timeline deck, or page footer on load; the viewport must open as a pure studio white (#FFFFFF) 100dvh full-bleed motion stage with only one collapsed <= 40px translucent floating pill in the bottom-right corner.
- Never include VibeFather or 'Template by VibeFather' strings anywhere in the rendered UI, canvas artwork, page footer, or copyable code snippets (omit any footer and do not render [CREDIT] inside the stage).
- Never use the phrase 'Vibe Motion' anywhere in visible UI copy, code comments, titles, or exported snippets; use 'Motion Block' or '60fps Motion'.
- Never draw or reference real company logos, trademarked brand marks, real client names, or Simple Icons brand silhouettes; every emblem must be an original abstract geometric vector drawn procedurally in src/engine/glyphs.ts.
- Never include external CDN URLs (no fonts.googleapis.com, unpkg.com, cdn.jsdelivr.net, cdnjs.cloudflare.com) in index.html, source code, or generated HTML+GSAP / Remotion / React Motion snippets.
- Never use href='./' or bare directory links anywhere; use href='#' only if an anchor element is needed, and button elements for all interactive controls.
- Never include calendar dates or calendar years anywhere in the UI, marquee tiles, or exported code.
- Never autoplay Web Audio on page load; create and resume AudioContext strictly after an explicit user click on the SFX unmute toggle, using zero external .mp3 or .wav files.
- Never ship source maps (set build.sourcemap: false), keep dist/ well under 20 MB, and never hide visible elements with clip-path + IntersectionObserver.
- Zero backend, zero remote API calls, zero horizontal overflow, and zero console errors at both 1440x900 desktop and 390x844 mobile.

---
— Prompt by VibeFather · https://vibefather.ai/t/kinetic-marquee-logo-ribbon-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
