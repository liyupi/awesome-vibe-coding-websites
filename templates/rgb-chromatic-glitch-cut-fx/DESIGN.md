---
name: "RGB Chromatic Glitch Cut FX"
rounded: "full"
colors:
  carbon_arena_void: "#06070B"
  armor_graphite: "#12151F"
  tactical_volt: "#C8FF00"
  cyber_crimson: "#FF2A5F"
  optical_cyan: "#00F0FF"
  broadcast_white: "#F8FAFC"
  steel_telemetry: "#8B95A8"
typography:
  tactical_display_headlines: { family: "Chakra Petch", weights: [600, 700] }
  broadcast_banners_badges: { family: "Space Grotesk", weights: [500, 600, 700] }
  telemetry_coordinates_timecode: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-bleed 100vw x 100vh zero-chrome broadcast canvas with crisp 28px corner HUD bracket safe zones; bold central lockups occupy 68%-82% of stage width with aggressive angular rhythm; floating bottom-right control pill sits at 16px inset (bottom-4 right-4)."
radius: "2px chamfered tactical HUD frames and crisp angular diagonal slashes paired with a sleek 9999px frosted obsidian bottom-right control pill."
---

# RGB Chromatic Glitch Cut FX — Design System

## Overview
Build a full-viewport 100vw x 100vh tactical-esports RGB chromatic glitch cut transition stage for [BRAND] powered by a deterministic WebGL2 GLSL fragment shader (plus equivalent Canvas 2D chromatic-split fallback) cutting between high-impact procedural Scene A and Scene B canvases with directional RGB channel separation, horizontal block shear displacement, phosphor scanline flash, optical camera punch, optional Web Audio sub-bass drops, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Esports broadcast motion designers, game trailer editors, developer-tool launchers, and social video creators who want punchy glitch cut transitions without opening heavy desktop compositors.
- Tone: High-voltage tactical esports broadcast engineering: deep carbon obsidian, aggressive electric volt and cyber crimson accents, razor-crisp geometric telemetry, hard-hitting percussive visual transients.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Carbon Arena Void** `#06070B` — Primary tactical stage background and deep broadcast matte
- **Armor Graphite** `#12151F` — Perspective tactical floor grid, HUD framing panels, and subtle geometric facets
- **Tactical Volt** `#C8FF00` — Signature high-voltage neon accent for chevrons, Scene B impact frame, and telemetry bars
- **Cyber Crimson** `#FF2A5F` — Red RGB chromatic split channel, hazard slashes, and high-energy glitch blocks
- **Optical Cyan** `#00F0FF` — Blue/cyan RGB chromatic split channel, radar reticle pulses, and scanline highlights
- **Broadcast White** `#F8FAFC` — Primary razor-sharp display typography and cut overexposure flash
- **Steel Telemetry** `#8B95A8` — Corner broadcast coordinates, frame markers, and secondary tactical readouts (WCAG AA)

## Typography
- **Tactical Display Headlines** — Chakra Petch (OFL), weights 600/700. Self-host the font files.
- **Broadcast Banners & Badges** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Telemetry Coordinates & Timecode** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100vw x 100vh zero-chrome broadcast canvas with crisp 28px corner HUD bracket safe zones; bold central lockups occupy 68%-82% of stage width with aggressive angular rhythm; floating bottom-right control pill sits at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% procedural WebGL2 fragment shader compositing two live code-drawn Canvas 2D tactical broadcast scenes (perspective arena grid, angular radar reticle, spectrum bars, diagonal hazard chevrons, crisp Chakra Petch lockups, CRT phosphor scanlines). Zero external video or image files.

## Shapes
- Border radius: 2px chamfered tactical HUD frames and crisp angular diagonal slashes paired with a sleek 9999px frosted obsidian bottom-right control pill. (token: `full`)

## Components
- Full-Bleed WebGL2 Tactical Broadcast Stage (Fixed full-viewport container (w-screen h-screen overflow-hidden relative bg-[#06070B]) with Retina-scaled canvas (devicePixelRatio capped at 2). Aspect ratio modes (Full / 16:9 / 9:16 / 1:1) center the active broadcast frame cleanly inside a dark carbon matte surround with precision crop ticks.)
- Procedural Dual Broadcast Scenes (Scene A & Scene B) (Auto-scales headline typography cleanly for 1440x900 desktop, 390x844 mobile, and 9:16 vertical export so long custom headlines stay centered and unclipped.)
- WebGL2 RGB Chromatic Split & Block-Shear Shader Engine (Full-screen quad covering 100% of the active frame at native retina resolution with preserveDrawingBuffer: true.)
- Synthesized Web Audio Sub-Bass & Digital Tear Foley (Headless synthesizer toggled via a compact audio icon button inside the bottom-right floating stage pill.)
- Floating Bottom-Right Stage Chrome Pill, Shader Customizer & Export/Code Suite (Fixed bottom-4 right-4 z-50 wrapper with attribute data-vf-stage-chrome="" and max-w-[calc(100vw-32px)], nesting all drawers inside the same chrome wrapper so thumbnails and hover capture remain 100% pure.)

## Do's and Don'ts
- Don't: No backend, API calls, external footage/image URLs, CDN scripts, CDN fonts, or analytics.
- Don't: Never surround the broadcast stage with permanent headers, navbars, sidebars, marketing copy, or footers.
- Don't: Never start t=0 on an empty black frame or flat static text; t=0 must immediately show Scene A's crisp tactical broadcast artwork with active chromatic RGB fringe and displacement accents.
- Don't: Never omit preserveDrawingBuffer: true on the WebGL context, or offline PNG/WebM exports will capture blank frames.
- Don't: Never omit data-vf-stage-chrome on the outer bottom-right floating control pill wrapper and its popovers.
- Don't: Never include real game titles, esports organizations, hardware logos, competitor names, or calendar years/dates anywhere in the UI or code tabs.
- Don't: Never call Math.random() inside the render loop; all glitch slices, offsets, and scanline pulses must be deterministic functions of t.
- Don't: Never ship source maps (build.sourcemap: false) and always set Vite base: './'.

## Motion
- Deterministic 4.8s seamless dual-cut loop via window.__vfRenderAt(t) at 60fps.
- Iconic t=0.0s hero frame: opens directly on a razor-sharp chromatic landing beat of Scene A ([BRAND]) with visible +/-11px directional crimson/cyan RGB fringe and 4 crisp horizontal displacement slices settling smoothly over the first 0.30s so thumbnails immediately showcase the RGB Chromatic Glitch Cut signature.
- 0.00s to 1.45s: Scene A tactical telemetry hold with animated perspective grid scroll, rotating angular reticle, bouncing equalizer bars, subtle phosphor scanlines, and a quick 120ms micro-glitch twitch at 0.85s.
- 1.45s to 2.05s: HARD FORWARD GLITCH CUT (Scene A -> Scene B) — pre-cut signal tear (1.45-1.65s) explodes into peak RGB channel separation (+/-34px), 18 deterministic horizontal block shear strips, brief white/cyan phosphor scanline overexposure flash, and 1.10x optical barrel punch zoom (1.65-1.85s), snapping cleanly into Scene B at 2.05s.
- 2.05s to 3.85s: Scene B ([SCENE_B_HEADLINE]) slams forward with animated volt-and-crimson diagonal speed chevrons, kinetic typography sheen, pulsing status beacons, and a crisp micro-glitch pulse at 3.05s.
- 3.85s to 4.80s: HARD REVERSE GLITCH CUT (Scene B -> Scene A) — chromatic shockwave tear, horizontal slice scramble, and sub-frame flash (4.05-4.45s) snapping straight into Scene A's landing chromatic fringe at 4.80s == 0.00s.
- Respect prefers-reduced-motion by pausing auto-playback at the signature chromatic hero beat (t=0.0s) while keeping Play/Pause, scrubbing, customization, and exports active.

## Imagery
100% procedural WebGL2 fragment shader compositing two live code-drawn Canvas 2D tactical broadcast scenes (perspective arena grid, angular radar reticle, spectrum bars, diagonal hazard chevrons, crisp Chakra Petch lockups, CRT phosphor scanlines). Zero external video or image files.

## Tone
High-voltage tactical esports broadcast engineering: deep carbon obsidian, aggressive electric volt and cyber crimson accents, razor-crisp geometric telemetry, hard-hitting percussive visual transients.

---
— Prompt by VibeFather · https://vibefather.ai/t/rgb-chromatic-glitch-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
