# Prismatic Iris Lens Wipe Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps optical motion studio for [BRAND] dedicated to a chromatic diagonal iris lens wipe transitioning cleanly between two live customizable scenes. Users edit Scene A and Scene B copy, refraction angle, RGB dispersion spread, iris blade geometry, spectrum presets, and stage aspect/alpha modes, scrub the deterministic timeline, export real 60fps WebM video or 2x transparent PNG keyframes offline, and copy ready-to-use HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Video editors, motion artists, creative developers, and launch teams needing a reusable optical scene transition with real video/PNG export and clean code.
- Goal: Showcase a luminous 60fps prismatic lens wipe immediately on load and give creators fast tactile control, real offline video/image capture, and multi-engine code export with zero backend.
- Tone: Precision cinema optics, luminous midnight studio glass, sculptural geometric clarity, concise instrument labeling.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/outfit (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/ibm-plex-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base set to './', the @tailwindcss/vite plugin, @vitejs/plugin-react, and build.sourcemap set to false.
  - Import @fontsource/outfit (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600) in src/main.tsx and await document.fonts.ready before initial canvas text measurement.
  - Structure the project into at least 14 modular TypeScript files across src/content.ts, src/types.ts, src/engine/ (easing.ts, scenes.ts, opticalRenderer.ts, audioSynth.ts, exporter.ts, codeSnippets.ts, presets.ts), and src/components/ (StudioHeader.tsx, CinemaStage.tsx, TransportBar.tsx, InspectorPanel.tsx, CodePanel.tsx, StatusToast.tsx, StudioFooter.tsx).
  - Implement a deterministic pure optical compositor renderIrisWipeFrame(ctx, width, height, t, state) driven by normalized progress t in [0, 1] using reusable offscreen HTMLCanvasElement scene buffers for Scene A and Scene B plus RGB spectral-offset refraction passes, polygonal iris aperture masks, and diagonal additive light blades — guaranteeing crisp 60fps playback, zero WebGL context-loss issues, clean alpha transparency in Alpha mode, and identical output for live preview, 2x PNG snapshot, and 60fps WebM recording.
  - Centralize all default brand copy, scene strings, spectrum presets, and filename prefixes in src/content.ts so swapping [BRAND], [SCENE_A_TITLE], [SCENE_A_SUBTITLE], [SCENE_B_TITLE], and [SCENE_B_SUBTITLE] updates the live canvas, UI labels, and copied code snippets automatically.

## Variables
- [BRAND] — Optical studio brand name (default: "PrismGate"). Short invented brand name displayed in the studio header and used as the exported file prefix.
- [SCENE_A_TITLE] — Outgoing Scene A headline (default: "AFTER DARK"). Bold display title shown in the first scene prior to the optical wipe.
- [SCENE_A_SUBTITLE] — Outgoing Scene A subtitle (default: "OPTICAL STUDY · REEL 01"). Short monospaced label paired with Scene A; avoid calendar years or dates.
- [SCENE_B_TITLE] — Incoming Scene B headline (default: "PURE SPECTRUM"). Bold display title revealed as the prismatic iris blade sweeps across the frame.
- [SCENE_B_SUBTITLE] — Incoming Scene B subtitle (default: "CHROMATIC PASS · REEL 02"). Short monospaced label paired with Scene B; avoid calendar years or dates.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/prismatic-iris-lens-wipe-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Midnight Void `#070812` — Main studio surround background and Scene A obsidian atmosphere
- Optic Slate `#111322` — Header bar, control deck, transport console, and code panel surface
- Glass Hairline `#232742` — Crisp 1px studio borders, aperture tick marks, and slider tracks
- Spectral Cyan `#00E5FF` — Primary chromatic dispersion channel, active aspect pills, and refraction core
- Ultraviolet Magenta `#FF2E93` — Secondary prismatic fringe, Scene B luminous rim light, and active playhead marker
- Amber Caustic `#FFB830` — Warm specular flare edge along the diagonal refraction blade and bokeh sparks
- Lumen Ink `#F4F6FF` — Primary high-contrast UI text and Scene A/B display typography
- Dim Telemetry `#949CB8` — Secondary labels, lens focal/aperture readouts, and shortcut keys

### Typography
- Cinema Display: Outfit (OFL), weights 600/700/800
- Studio UI: Plus Jakarta Sans (OFL), weights 400/500/600/700
- Optical Telemetry & Code: IBM Plex Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Balanced darkroom cinema layout: 56px top instrument bar, spacious centered optical preview stage framed by 16px studio padding (12px on mobile), compact docked transport bar underneath, and a tidy 364px right parameter/code inspector.
- Radius: Precision glass radii: 12px for cinema bezel and floating panels, 8px for segmented switchers and buttons, 999px for f-stop/telemetry badges and slider thumbs.
- Motion: Deterministic normalized clock t in [0, 1] over configurable duration (default 3.2s at 60fps = 192 frames) looping smoothly.
- Motion: Phase 1 (t 0.00 to 0.16): Scene A ([SCENE_A_TITLE] / [SCENE_A_SUBTITLE]) holds cleanly with subtle deep-midnight radial aura drift and fine viewfinder calibration arcs.
- Motion: Phase 2 (t 0.16 to 0.50): Forward Prismatic Iris Wipe — a rotatable polygonal iris aperture opens from the optical center while a tilted diagonal refraction light blade sweeps across the viewport. Three offset RGB spectral bands (Spectral Cyan, Amber Caustic, Ultraviolet Magenta) disperse along the blade edge with anamorphic light streaks and soft bokeh glints, revealing Scene B ([SCENE_B_TITLE] / [SCENE_B_SUBTITLE]).
- Motion: Phase 3 (t 0.50 to 0.68): Scene B peak hold with subtle prism shimmer across the optical frame and gentle depth parallax.
- Motion: Phase 4 (t 0.68 to 0.96): Reverse Optical Return — the iris contracts and the chromatic blade sweeps across the opposing vector back to Scene A, settling seamlessly by t = 1.00.
- Motion: Prefers-reduced-motion: automatically pauses at dramatic mid-wipe frame t = 0.34 on initial load so both scenes and the glowing prismatic refraction blade are clearly showcased without motion discomfort, while full manual scrubbing and play remain available.
- Imagery: 100% procedural Canvas 2D offscreen scene synthesis, optical radial gradients, polygonal aperture blade geometry, chromatic RGB edge dispersion, anamorphic specular light flares, and CSS alpha checkerboard — zero stock images or external bitmaps.

## Pages & Sections
### [BRAND] — Prismatic Iris Lens Wipe Studio (`index.html`)
1. **Top Optical Instrument Bar** — Left: inline SVG polygonal iris aperture emblem + [BRAND] wordmark + subtle mono lens readout 'OPTICAL WIPE · 60FPS'. Center: segmented canvas format switcher ('16:9', '9:16', '1:1', 'Alpha') showing live export resolution (1280×720, 720×1280, 1080×1080). Right: immediately visible procedural Web Audio SFX mute/unmute toggle (synthesized optical glass sweep + harmonic chime, muted until clicked), 'PNG 2x' frame capture button, luminous cyan-to-magenta 'Export WebM' primary button with progress state, and 'Code' drawer tab shortcut.
   Layout: Sticky 56px bar on #111322 with 1px #232742 bottom hairline and subtle translucent glass sheen. Single crisp row on 1440px desktop; wraps gracefully into a compact 2-tier header (brand + export actions on top, scrollable aspect pills beneath) on 390px mobile with zero horizontal overflow.
   Motion: Tactile 120ms hover border brightening and press detent; animated spectral progress bar fills smoothly inside the Export WebM button during capture.
2. **Centered 60fps Cinema Stage** — Primary hero focal point: a razor-sharp high-DPI HTML5 Canvas continuously compositing Scene A ([SCENE_A_TITLE], [SCENE_A_SUBTITLE]) and Scene B ([SCENE_B_TITLE], [SCENE_B_SUBTITLE]) through the live Prismatic Iris Lens Wipe. Scene A renders a moody obsidian-indigo radial studio atmosphere with fine geometric grid lines and optical viewfinder ticks; Scene B renders a rich deep-ultraviolet luminous gradient with crisp architectural typography and prism corner markers. Between them sweeps the bright refracting blade with visible cyan/amber/magenta chromatic edge splitting, polygonal iris ring geometry, and soft bokeh highlights. In 'Alpha' mode, the background clears to transparent alpha=0 over a subtle dark checkerboard so users preview an overlay-ready optical transition matte for compositing.
   Layout: Occupies the main center-left stage well (~68% width on 1440px desktop, full width on 390px mobile) on #070812 with fine darkroom vignette framing. Preserves exact 16:9, 9:16, or 1:1 proportions inside the viewport without clipping. Clicking the stage toggles playback.
   Motion: 60fps locked requestAnimationFrame playback driven purely by t in [0, 1], with instant zero-latency scrubbing and reduced-motion pause at t = 0.34 displaying the split refraction blade across both scenes.
3. **Playhead Transport & Optical Phase Bar** — Play/Pause button, Step Back (-1f) and Step Forward (+1f) frame controls, Restart button, interactive scrubbable timeline slider with labeled optical phase markers ('SCENE A', 'WIPE A→B', 'SCENE B', 'RETURN'), glowing cyan-magenta playhead thumb, live monospace frame & lens telemetry ('F 065 / 192 · 1.08s · f/1.4'), Loop toggle, and Speed pills ('0.5×', '1×', '1.5×'). Keyboard shortcuts: Space (play/pause), Left/Right arrows (frame step), R (reset), M (mute/unmute SFX).
   Layout: Clean #111322 control strip anchored directly below the Cinema Stage with 1px #232742 border and >= 44px touch target controls on mobile.
   Motion: Continuous 60fps playhead indicator sync; dragging scrubs the optical refraction blade interactively frame by frame across the canvas.
4. **Optical Parameter & Scene Deck** — Right-hand tabbed dock ('Controls' | 'Code'). Under 'Controls': (1) Spectrum Theme Presets ('Prismatic Neon', 'Anamorphic Cobalt', 'Solar Flare', 'Emerald Dichroic') updating refraction blade colors and scene light accents instantly; (2) Wipe Mode selector ('Blade + Iris', 'Diagonal Blade', 'Polygonal Iris'); (3) Scene A & Scene B copy inputs for [SCENE_A_TITLE], [SCENE_A_SUBTITLE], [SCENE_B_TITLE], and [SCENE_B_SUBTITLE] plus a quick 'Swap Scenes' button; (4) Optical Tuning sliders: Wipe Angle (-60° to +60°, default 28°), Chromatic Spread (0px to 48px, default 22px), Iris Blades (6 / 8 / 10 / 12), Flare Intensity (0% to 100%), Duration (1.6s to 5.0s, default 3.2s), Easing Curve ('Optical Quint' / 'Cinematic Expo' / 'Prism Spring' / 'Linear'), and Custom Primary Spectrum Color picker; (5) Reset Studio button.
   Layout: 364px scrollable right inspector on desktop (>= 1024px) styled on #111322 with crisp grouped collapsible/clean fieldsets; stacks smoothly below the transport bar on 390px mobile via the 'Controls' / 'Code' segmented switcher.
   Motion: Real-time reactive canvas updates on every slider drag; changing spectrum presets or wipe mode triggers a smooth replay sweep from t = 0.14 so users watch the optical pass immediately.
5. **Multi-Engine Copyable Code Drawer** — Clean tabbed developer panel inside the 'Code' tab offering three dynamically generated, self-contained implementations reflecting all current studio parameters: 'HTML + GSAP' (clean HTML/CSS layers + ES module gsap timeline importing from local 'gsap' package), 'Remotion TSX' (deterministic React component importing useCurrentFrame, interpolate, AbsoluteFill from 'remotion' with synchronized clip-path and RGB refraction layers), and 'React Motion' (component importing motion from 'motion/react' with spring/cubic optical wipe transforms). Features one-click 'Copy Code' button with visual confirmation and clean TypeScript token coloring with zero external CDN URLs.
   Layout: Deep #070812 monospace code surface in IBM Plex Mono with engine selector pills at top, line numbering, overflow-x safety, and sticky copy action.
   Motion: Smooth 150ms segmented tab highlight glide and copy confirmation badge swap.
6. **Offline Video/PNG Exporter & Studio Footer** — Zero-backend browser exports wired to the header controls: (1) 'Export WebM' performs a deterministic single pass from t = 0 to t = 1 at 60fps via canvas.captureStream(60) and MediaRecorder (testing video/webm;codecs=vp9, video/webm;codecs=vp8, then video/webm with clean error feedback if unsupported), displays live frame/percent progress, and downloads '[brand-slug]-iris-wipe.webm'; (2) 'PNG 2x' renders the exact scrubbed frame t onto a 2x high-DPI offscreen canvas (with true alpha transparency when Alpha mode or transparent matte toggle is enabled) and downloads '[brand-slug]-iris-wipe-2x.png'. Minimal 36px footer strip lists keyboard shortcuts ('Space Play · ←/→ Step · R Reset · M Audio'), a clean href='#' quick-reset anchor, and optional [CREDIT] attribution.
   Layout: Non-blocking floating status toast bottom-left above a 36px #070812 footer separated by a 1px #232742 hairline.
   Motion: Subtle slide-up toast confirmation upon WebM/PNG completion with automatic dismiss.

## Assets
- font: Self-hosted OFL fonts installed via @fontsource/outfit (600, 700, 800), @fontsource/plus-jakarta-sans (400, 500, 600, 700), and @fontsource/ibm-plex-mono (400, 500, 600); zero external font CDNs.
- icon: Studio icons imported from lucide-react (ISC license) paired with a custom inline SVG polygonal iris aperture emblem for [BRAND].
- image: All Scene A/B backdrops, chromatic RGB dispersion bands, diagonal refraction light blades, polygonal iris masks, bokeh flares, and alpha checkerboards are generated procedurally in Canvas 2D and CSS; zero external image files.

## Don'ts
- Do not add any backend, server endpoints, analytics, external API calls, or remote media URLs.
- Do not include any external CDN URL strings (including cdn.jsdelivr.net, unpkg.com, cdnjs.cloudflare.com, or fonts.googleapis.com) anywhere in index.html, TypeScript files, or inside the copyable HTML+GSAP / Remotion / React Motion code snippet strings.
- Do not use href='./' or bare directory links anywhere; use href='#' for in-page actions or explicit file names for links.
- Do not emit source maps in production (set build.sourcemap: false in vite.config.ts) and keep dist/ well under 20 MB.
- Do not include calendar years, dates, real brand names, camera manufacturer silhouettes, trademarked lens graphics, or third-party watermarks.
- Do not mention VibeFather inside the studio UI, canvas artwork, or copied code snippets (except the optional [CREDIT] footer link), and never use the phrase 'Vibe Motion' or reference competing tools.
- Do not auto-play Web Audio on page load; synthesize optical SFX purely via the Web Audio API only after explicit user click/unmute, with zero external audio files.
- Do not hide elements with clip-path: inset(...) behind an IntersectionObserver; the cinema stage must appear immediately on load at full visibility.
- Do not allow horizontal overflow or console errors at 390×844 mobile or 1440×900 desktop.

---
— Prompt by VibeFather · https://vibefather.ai/t/prismatic-iris-lens-wipe-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
