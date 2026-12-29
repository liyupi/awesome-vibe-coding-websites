# Magnetic Particle Text Morph FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A zero-chrome deep obsidian studio stage rendering 20,000 WebGL2 luminous particles that form crisp customizable headlines, execute fluid vortex morphs across a sequence of words, and repel magnetically around live pointer movement, complete with deterministic 60fps window.__vfRenderAt(t) playback, offline WebM/2x PNG export, and copyable Web, HyperFrames, and Remotion code.

- Audience: Frontend engineers, AI and developer-tool founders, creative technologists, and motion designers looking for a razor-sharp interactive particle title block for production websites or launch videos.
- Goal: Deliver an unmistakably crisp, modern 20,000-particle typographic motion piece that opens fully formed and shimmering at t=0, responds instantaneously to cursor physics, and exports cleanly for web or video workflows.
- Tone: Razor-sharp, engineered, kinetic, dark-mode flagship SaaS precision.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } for clean subpath static hosting without source maps.
  - Import self-hosted @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) directly inside src/main.tsx and await document.fonts.ready before rasterizing glyph targets.
  - Centralize default brand copy, phrase sequences, palette presets, and physics parameters in src/content.ts so every parameter update immediately resamples particle targets and updates the generated code tabs.
  - Sample exactly 20,000 deterministic particle target positions per phrase on an offscreen 2D canvas (stratified edge-weighted sampling so letter silhouettes stay razor-sharp even with dense glow) plus ~6% subtle ambient micro-sparks near glyph bounds; sort targets spatially by Morton/Hilbert or horizontal band order so morph transitions sweep smoothly without chaotic clumping.
  - Render the 20,000 particles in WebGL2 using instanced/point-sprite vertex+fragment shaders with additive soft-core radial discs (gl.BLEND ONE, ONE_MINUS_SRC_ALPHA / additive glow) and preserveDrawingBuffer: true, with an automatic Canvas 2D fallback if WebGL is unavailable.
  - Expose window.__vfRenderAt = (t: number) => void to evaluate exact analytical positions, curl-vortex morph arcs, and diagonal photonic sweep intensity for any timestamp t in the 8.0-second seamless loop and render immediately to the canvas.
  - Provide offline local exports directly from the canvas: crisp 2x resolution PNG download via canvas.toBlob('image/png') and watermark-free 60fps WebM download via canvas.captureStream(60) + MediaRecorder stepping deterministically across one full loop.

## Variables
- [BRAND] — Fictional brand or project mark shown in subtle monospace metadata (default: "VECTRA ENGINE"). Short uppercase studio or engine name.
- [PHRASE_SEQUENCE] — Comma-separated sequence of 2-5 short headline words to morph between (default: "PRECISION, VELOCITY, AUTONOMY, CLARITY"). Keep each word 5-11 uppercase characters for maximum geometric legibility.
- [SUB_CAPTION] — Subtle micro technical subtitle beneath the particle wordmark (default: "20,000 PARTICLE FIELD · MAGNETIC MORPH"). Short technical descriptor rendered cleanly in muted monospace.
- [PRIMARY_GLOW] — Primary luminous electric highlight color (default: "#38BDF8"). High-luminance accent tinting active particle cores and photonic sweeps.
- [SECONDARY_GLOW] — Secondary harmonic depth accent color (default: "#6366F1"). Rich electric indigo or violet tinting trailing morph arcs and edge halos.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/magnetic-particle-text-morph-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/magnetic-particle-text-morph-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/magnetic-particle-text-morph-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
