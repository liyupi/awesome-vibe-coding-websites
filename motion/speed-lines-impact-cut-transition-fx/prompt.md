# Speed Lines Impact Cut Transition FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh tactical esports motion block rendering high-velocity radial kinetic speed lines, a chromatic zoom-punch shockframe, and a two-scene impact cut for [BRAND], engineered with deterministic 60fps renderAt(t) playback, live headline/color/intensity customization, offline 60fps WebM and 2x PNG export, optional synthesized Web Audio impact hits, and copyable Web, HyperFrames, and Remotion code.

- Audience: Esports editors, gaming content creators, trailer directors, and launch marketers crafting fast-cut intro hooks and high-energy scene wipes.
- Goal: Deliver an unmistakable, broadcast-ready anime/esports kinetic impact cut visible in full adrenaline peak right at t=0 on both 1440x900 desktop and 390x844 mobile, with instant offline video/still and code export.
- Tone: High-voltage, razor-sharp, tactical esports kineticism with heavy editorial impact contrast.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/archivo-black (OFL-1.1), @fontsource/chakra-petch (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts for clean static CDN output.
  - Import @fontsource/archivo-black/400.css, @fontsource/chakra-petch/600.css, @fontsource/chakra-petch/700.css, @fontsource/jetbrains-mono/500.css, and @fontsource/jetbrains-mono/700.css in src/main.tsx and await document.fonts.ready before initial render.
  - Store editable default variables ([BRAND], [PRIMARY_HEADLINE], [SECONDARY_HEADLINE], [SUB_BADGE], [ACCENT_COLOR]) and 3 esports palette presets in src/content.ts.
  - Build the 100% deterministic seeded PRNG (mulberry32) radial speedline and 4-beat impact-cut renderer in src/engine/impactCutEngine.ts, exporting renderAt(ctx, width, height, tSeconds, config) and binding window.__vfRenderAt(t).
  - Build optional Web Audio API synthesis (filtered noise riser, 58Hz sub-bass drop, crisp metallic impact snap synced to the cut transition) in src/engine/audioEngine.ts, strictly muted until user gesture.

## Variables
- [BRAND] — Brand or League Name (default: "DRIFTLINE"). Short uppercase tactical name stamped in HUD callouts and generated code snippets.
- [PRIMARY_HEADLINE] — Scene A Impact Headline (default: "BREAK LIMIT"). Punchy 1-3 word display headline locked at the t=0 hero impact peak.
- [SECONDARY_HEADLINE] — Scene B Cut Reveal Headline (default: "ENTER ARENA"). Punchy 1-3 word reveal headline slammed onscreen immediately after the shockframe cut.
- [SUB_BADGE] — Tactical Telemetry Tag (default: "DRIFTLINE · SECTOR 09 · IMPACT CUT"). Compact technical eyebrow descriptor rendered inside the skewed corner HUD bar (no dates).
- [ACCENT_COLOR] — Primary Voltage Accent Hex (default: "#CEFF1A"). High-visibility neon voltage color driving speedline highlights, slash chevrons, and shock rings.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/speed-lines-impact-cut-transition-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Tactical Carbon Obsidian `#07080C` — Primary full-screen studio stage void and deep impact backdrop
- Hyper-Volt Chartreuse `#CEFF1A` — Signature voltage accent for kinetic speed streaks, skewed badge fill, and impact shockwave rings
- Plasma Crimson `#FF2449` — Secondary kinetic chromatic split layer, danger chevrons, and Scene B slash highlight
- Optical Tungsten White `#FAFBFF` — Razor-sharp hero display typography and split-second optical flash shockframes
- Gunmetal Armor Slate `#151924` — Subtle tactical background geometric plates, diagonal hazard bands, and HUD frame accents

### Typography
- Impact Cut Hero Headline: Archivo Black (OFL), weights 400
- Tactical Subheads & UI: Chakra Petch (OFL), weights 600/700
- Telemetry & Timecode: JetBrains Mono (OFL), weights 500/700

### Layout & motion
- Spacing: Full-bleed 100vw x 100vh stage with zero outer margins; tactical viewfinder corner brackets inset 28px on desktop and 16px on mobile; bottom-right floating control pill pinned 16px from viewport edges.
- Radius: Hard-edged 0px–2px chamfered tactical cuts on stage speed badges and HUD bars; 9999px capsule on the minimal floating bottom-right chrome pill and 12px chamfered container on collapsible drawers.
- Motion: Deterministic 4.0-second seamless 4-beat editorial loop anchored on full-adrenaline Hero Impact Peak right at t=0.00s.
- Motion: Beat 1 (0.00s–0.90s): Scene A '[PRIMARY_HEADLINE]' locked center with skewed -7deg kinetic slant, RGB chromatic offset shadow ([ACCENT_COLOR] + #FF2449), pulsing concentric shock-rings, and 160 seeded tapered radial speed lines streaming around a clear central focal ellipse.
- Motion: Beat 2 (0.90s–1.45s): Vortex wind-up — radial streak count and stroke thickness ramp up exponentially, camera FOV zooms in (1.0 -> 1.22x) with deterministic high-frequency micro-recoil jitter, and diagonal tactical shutter blades converge.
- Motion: Beat 3 (1.45s–1.72s): 3-frame optical impact shockframe burst (inverted tungsten #FAFBFF starburst polygon with sharp black ink fracture rays -> hyper-volt [ACCENT_COLOR] inverted silhouette flash -> razor crimson/obsidian cross-slash wipe).
- Motion: Beat 4 (1.72s–4.00s): Scene B '[SECONDARY_HEADLINE]' slams in with critically-damped zoom overshoot (1.45x -> 1.0x), expanding twin shockwave rings, dynamic speedline velocity surge, and a final diagonal whip-blade wipe (3.25s–4.00s) snapping cleanly back into t=0.00s.
- Imagery: 100% procedural HTML5 Canvas 2D vector geometry: seeded tapered radial speed-line wedges, starburst impact polygons, diagonal hazard chevron strips, halftone energy rings, and crisp corner HUD brackets — zero external images or video clips.

## Pages & Sections
### [BRAND] — Speed Lines Impact Cut Transition FX (`index.html`)
1. **Full-Viewport Kinetic Impact Cut Stage** — Spans 100vw x 100vh on pure Tactical Carbon Obsidian (#07080C) with zero headers, sidebars, or marketing text. Renders a multi-layered deterministic 60fps canvas: (1) deep radial vignette + rotating subtle tactical grid rings; (2) 160–240 seeded procedural tapered radial speed lines converging toward the center focal ellipse with varied lengths, strobe pulses, and accent highlights; (3) dynamic skewed kinetic headline lockup alternating between '[PRIMARY_HEADLINE]' (Scene A, visible immediately at t=0 in peak glory) and '[SECONDARY_HEADLINE]' (Scene B, post-impact reveal), styled in Archivo Black with sharp chromatic split echoes, crisp angled underline slash bar, and floating '[SUB_BADGE]' eyebrow plate; (4) tactical corner viewfinder L-brackets with minimal velocity telemetry (`VEL // 100%`, `CUT // A->B`) tucked unobtrusively near the upper corners (never colliding with the bottom-right chrome pill).
   Layout: Full-screen DPR-aware `<canvas>` (`100vw x 100vh`). On 1440x900 desktop, display headline scales to ~128px with generous radial speedline runway framing the central ellipse. On 390x844 mobile portrait, automatically wraps multi-word headlines cleanly onto 2 bold stacked lines (~54px–64px) and adapts the inner clear ellipse radius so radial speed lines frame the type dynamically without cutting through letter legibility.
   Motion: Auto-plays continuously at 60fps via requestAnimationFrame and exposes `window.__vfRenderAt = (seconds: number) => void` for exact deterministic frame rendering. Clicking the stage triggers instant Play/Pause; keyboard Space plays/pauses and Left/Right arrows nudge +/- 1 frame (1/60s). Respects `prefers-reduced-motion` by holding at the razor-sharp t=0 hero impact frame until played.
2. **Minimal Floating Bottom-Right Control Pill** — Pinned 16px from the bottom-right corner inside a single outer wrapper carrying `data-vf-stage-chrome`. Collapsed on initial load into a sleek floating dark tactical pill housing: Play/Pause button, interactive timeline scrub bar with phase-cut tick marker and monospace timecode (`00.00s / 04.00s`), Sound mute/unmute toggle (muted on load), Customize drawer toggle, Export button, and Code drawer toggle.
   Layout: Fixed bottom-4 right-4 z-50 flex items-center gap-1.5 rounded-full border border-white/15 bg-[#0C0E14]/88 backdrop-blur-md px-3 py-1.5 shadow-2xl, constrained cleanly inside `calc(100vw - 32px)` on 390px mobile.
   Motion: Crisp 140ms hover highlight and tactile press scale (`0.96`); live accent pulse dot during active playback.
3. **Collapsible Live Customize & Offline Export Drawer** — Opens above the bottom-right pill within the same `data-vf-stage-chrome` wrapper. Customize controls include live text inputs for `[BRAND]`, `[PRIMARY_HEADLINE]`, `[SECONDARY_HEADLINE]`, and `[SUB_BADGE]`, Accent Color picker, 3 tactical palette presets ('Hyper-Volt' chartreuse + crimson, 'Plasma Overdrive' scarlet + amber, 'Cyber Cobalt' electric cyan + magenta), live sliders for Speed Multiplier (0.25x–2.0x), Line Density (80–260 streaks), Camera Recoil Intensity (0–100%), and Aspect Ratio frame overlay (`Full Stage`, `16:9`, `9:16`, `1:1`). Export section performs real offline local rendering: 'Export 2x PNG' (downloads crisp 2x still at current `t` in chosen aspect ratio) and 'Export 60fps WebM' (renders one complete 4-second impact cut cycle at 60fps via `captureStream(60)` + `MediaRecorder` with live progress indicator and watermark-free `.webm` download).
   Layout: Anchored cleanly above the bottom-right pill (`w-[344px] max-w-[calc(100vw-32px)] max-h-[72vh] overflow-y-auto rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl p-4`).
   Motion: 160ms crisp spring-up drawer transition; parameter edits re-render the canvas instantaneously at current `t` even while paused.
4. **Collapsible Web, HyperFrames & Remotion Code Drawer** — Anchored above the bottom-right pill inside `data-vf-stage-chrome` with three live-templated code tabs reflecting current headlines, palette, speed, and density: (1) 'Web' — standalone Canvas 2D + deterministic `renderAt(t)` runtime; (2) 'HyperFrames' — declarative HyperFrames HTML block (`data-start='0' data-duration='4'`) hooking `window.__hfSeek(t)` into `renderAt(t)`; (3) 'Remotion' — TypeScript React component using `useCurrentFrame()` + `useVideoConfig()` driving `renderAt(frame / fps)`. Includes one-click Copy button with visual feedback.
   Layout: Anchored above the bottom-right pill (`w-[460px] max-w-[calc(100vw-32px)] max-h-[72vh] flex flex-col rounded-xl border border-white/15 bg-[#0C0E14]/95 backdrop-blur-xl overflow-hidden`).
   Motion: Instant tab switch with voltage-accent indicator bar and 1.5s 'Copied' feedback state.

## Assets
- font: Self-host @fontsource/archivo-black (400), @fontsource/chakra-petch (600, 700), and @fontsource/jetbrains-mono (500, 700) via npm packages bundled by Vite. Zero external font CDNs.
- icon: Use lucide-react (ISC) icons inside the bottom-right [data-vf-stage-chrome] control pill and drawers; all radial streaks, starburst shockframes, and HUD reticles are drawn procedurally on HTML5 Canvas.

## Don'ts
- Do not add any persistent top navbars, sidebars, footers, marketing copy, or feature grids around the studio stage.
- Do not omit `data-vf-stage-chrome` from the wrapper around the bottom-right floating pill and its collapsible drawers.
- Do not open on a blank or faded screen at t=0; t=0 must immediately show the iconic high-voltage radial speed-line impact lockup.
- Do not use Math.random() inside the per-frame render function; all streak angles, lengths, and micro-shake impulses must come from deterministic functions of `t` and a fixed PRNG seed.
- Do not include real esports leagues, copyrighted anime assets, calendar dates/years, competitor names, or external CDN URLs.
- Do not auto-play Web Audio without user interaction; never ship source maps or backend routes; guarantee zero console errors at 1440x900 and 390x844.

---
— Prompt by VibeFather · https://vibefather.ai/t/speed-lines-impact-cut-transition-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
