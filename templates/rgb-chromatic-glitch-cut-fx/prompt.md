# RGB Chromatic Glitch Cut FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a full-viewport 100vw x 100vh tactical-esports RGB chromatic glitch cut transition stage for [BRAND] powered by a deterministic WebGL2 GLSL fragment shader (plus equivalent Canvas 2D chromatic-split fallback) cutting between high-impact procedural Scene A and Scene B canvases with directional RGB channel separation, horizontal block shear displacement, phosphor scanline flash, optical camera punch, optional Web Audio sub-bass drops, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: Esports broadcast motion designers, game trailer editors, developer-tool launchers, and social video creators who want punchy glitch cut transitions without opening heavy desktop compositors.
- Goal: Deliver an electrifying, cinema-grade RGB chromatic glitch cut stage that opens visibly mid-chromatic-fringe on Scene A at t=0, cycles cleanly through hard forward and reverse glitch cuts at deterministic 60fps via window.__vfRenderAt(t), supports live Scene A/B copy, intensity, chromatic spread, palette, and aspect editing, and exports watermark-free 60fps WebM video, 2x PNG frames, and copyable code.
- Tone: High-voltage tactical esports broadcast engineering: deep carbon obsidian, aggressive electric volt and cyber crimson accents, razor-crisp geometric telemetry, hard-hitting percussive visual transients.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/chakra-petch (OFL), @fontsource/space-grotesk (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static bundles work cleanly from any relative path without source maps.
  - Import @fontsource/chakra-petch (600, 700), @fontsource/space-grotesk (500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx and wait for document.fonts.ready before initial draw.
  - Centralize default Scene A and Scene B headlines, tactical subtitles, palette presets, and shader defaults derived from [BRAND], [SCENE_A_TAG], [SCENE_B_HEADLINE], [SCENE_B_TAG], and [ACCENT_COLOR] in src/content.ts.
  - Render crisp procedural high-DPI Scene A and Scene B graphics onto two offscreen HTML5 canvases in src/engine/scenes.ts, then composite them in src/engine/glitchShader.ts via a custom WebGL2 (with WebGL1-compatible precision) GLSL fragment shader configured with preserveDrawingBuffer: true.
  - Include a deterministic HTML5 Canvas 2D chromatic-split and horizontal block-shear fallback renderer in src/engine/fallback2d.ts engaged automatically if WebGL context creation is unavailable, ensuring zero blank frames everywhere.
  - Expose window.__vfRenderAt = (t: number) => void and window.__vfDuration = 4.8 on window using purely deterministic analytical curves and hash noise (zero Math.random()).
  - Implement offline 2x PNG and 60fps WebM export in src/engine/exporter.ts reading cleanly from the rendered WebGL/fallback canvas via MediaRecorder (video/webm;codecs=vp9 with vp8/webm fallback) with zero chrome or watermarks.
  - Synthesize punchy Web Audio API sub-bass drops (95Hz to 32Hz), filtered digital static rips, and bitcrushed glitch clicks in src/engine/audio.ts, muted by default until user gesture.

## Variables
- [BRAND] — Scene A hero title / brand (default: "Valkyrie Zero"). Fictional tactical title displayed prominently in Scene A.
- [SCENE_A_TAG] — Scene A broadcast subtitle (default: "PROTOCOL OVERDRIVE // 240HZ ENGINE"). Crisp tactical subhead stamped beneath Scene A's main lockup.
- [SCENE_B_HEADLINE] — Scene B reveal headline (default: "NEXT-GEN ARENA"). Bold 2-word punch headline slammed into view after the glitch cut.
- [SCENE_B_TAG] — Scene B reveal subtitle (default: "ZERO INPUT LAG · LIVE MATCH ENGINE"). Concise technical banner displayed beneath Scene B's headline.
- [ACCENT_COLOR] — Primary tactical neon hex (default: "#C8FF00"). Signature neon accent driving tactical chevrons, radar sweeps, and Scene B energy.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/rgb-chromatic-glitch-cut-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/rgb-chromatic-glitch-cut-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/rgb-chromatic-glitch-cut-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
