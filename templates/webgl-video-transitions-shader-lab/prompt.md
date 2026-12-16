# WebGL Video Transitions Shader Lab

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a masterclass WebGL Video Transitions Shader Lab for [STUDIO_NAME] ('[LAB_SUBTITLE]', '[SHADER_ENGINE]', '[EXPORT_SPEC]'). Styled like an authoritative Swiss optical-engineering & color-grading console (`#0C0D11` matte darkroom slate, `#15171F` shader deck, crisp amber-gold `#F59E0B` & optical cyan `#06B6D4` uniform curves): (1) **Live Dual Procedural Cinema Feeds (`Clip A` & `Clip B`)** — two continuously animating high-DPI Canvas2D textures uploaded smoothly to WebGL2 every frame, selectable from 6 distinct visually rich motion worlds (`Obsidian Architectural Grid`, `Swiss Editorial Poster`, `Sunset Coastal Horizon`, `Chromatic Fluid Silk`, `Kinetic Studio Hardware`, `Vermilion Typography Flash`) so EVERY transition looks extraordinarily crisp and unmistakable; (2) **16 Genuine Real-Time WebGL2 GLSL Transitions** organized into 4 categories (`Optical & Camera`: Anamorphic Whip Pan, Hyper Zoom Tunnel, Circular Iris Aperture, 3D Perspective Cube; `Distortion & Fluid`: Liquid Displacement Wave, Frosted Glass Refraction, Ink Bleed Mask, Page Curl Fold; `Analog & Film`: Analog Film Burn, Horizontal Slit-Scan, VHS Signal Glitch, Halftone Dot Morph; `Geometric & Split`: Chromatic RGB Split, Venetian Shutter Blinds, Radial Clock Sweep, Pixel Mosaic Dissolve) — complete with a live WebGL2 uniform pipeline (and clean Canvas2D fallback if WebGL unavailable); (3) **Interactive Draggable Cubic-Bezier Easing Graph & Uniform Inspector** — drag P1/P2 control handles directly on an SVG curve graph (plus presets `Expo Snap`, `Elastic Overshoot`, `Cinematic Quint`, `Linear`), scrub exact `Progress (0.00 → 1.00)`, and tune `Duration (0.3s–2.0s)`, `Intensity`, `Angle`, and `Chromatic Aberration`; (4) **Multi-Transition Showreel Sequencer & Procedural Whoosh Audio** — either loop the single active transition OR click `Play 6-Cut Showreel` chaining 6 curated transitions back-to-back across all 6 motion worlds, synced with procedural Web Audio transition SFX (`Air Whip Whoosh`, `Analog Film Crackle Burn`, `Digital Glitch Zap`, `Liquid Sweep`); and (5) **Real Offline Export** — genuine `MediaRecorder` `.webm` showreel video (with whoosh audio!), 2x Mid-Transition Still `.png`, AND a live **Copy / Download GLSL Fragment Shader & CSS Easing Code Modal** reflecting the user's exact active transition & Bezier curve!

- Audience: Motion designers, WebGL creative developers, video editors, and interactive agency teams.
- Goal: Create the definitive browser video-transition shader workbench where visitors test 16 hypnotic optical wipes at 60fps, drag the easing curve, hear the whoosh peak, and export both WebM reels and clean GLSL code.
- Tone: Surgical motion-engineering lab: calibrated Bezier splines, crisp optical artifacts, immediate tactile responsiveness.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/webgl/ (clipSources.ts 6 rich animated Canvas2D cinema feeds, transitionShaders.ts complete parameterized GLSL ES 3.0 fragment shaders for all 16 transitions + code-export string builder, transitionEngine.ts WebGL2 dual-texture ping-pong renderer + Canvas2D fallback, bezier.ts accurate cubic-bezier solver), src/audio/ (whooshSynth.ts Web Audio transition whoosh/burn/glitch/liquid SFX synced to transition midpoint with MediaStreamDestination), src/exporters/ (webmExporter.ts), and src/components/ (TopBar.tsx, TransitionCatalog.tsx, ShaderViewport.tsx, BezierEditor.tsx, UniformInspector.tsx, ReelTimeline.tsx, CodeAndExportModal.tsx).
  - Open pre-scrubbed right at the visually arresting mid-transition climax (progress = 0.48 on Liquid Displacement Wave or Anamorphic Whip Pan between bold architectural & vermilion typography feeds) so the very first QA screenshot showcases the unmistakable optical distortion effect!
  - Verify all 16 shader transitions compile cleanly with ZERO WebGL shader errors, test Clip A/B switching, Bezier handle dragging, 6-Cut Showreel playback, GLSL code modal, and WebM export across 1440x900, 1920x1080, and 390x844 mobile in Playwright.

## Variables
- [STUDIO_NAME] — Shader lab name (default: "WipeForge"). Invented transition lab name
- [LAB_SUBTITLE] — Lab descriptor (default: "16 WebGL2 Optical Video Transitions"). Catalog headline
- [SHADER_ENGINE] — Renderer spec badge (default: "GLSL ES 3.0 · 60fps A↔B"). Technical badge
- [EXPORT_SPEC] — Export capabilities (default: "WebM Reel + GLSL Shader Code"). Output format badge
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/webgl-video-transitions-shader-lab in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/webgl-video-transitions-shader-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/webgl-video-transitions-shader-lab · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
