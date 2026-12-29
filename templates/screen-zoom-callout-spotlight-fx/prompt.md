# Screen Zoom Callout Spotlight FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a full-viewport 100vw x 100vh cinema-grade 60fps screen-recording zoom callout spotlight motion stage for [BRAND] with procedural Canvas 2D SaaS UI art, critically damped spring camera pan/zoom, Bezier cursor glide with click ripple rings, radial backdrop dimming, floating glass callout pill, subtle Web Audio foley, offline 60fps WebM and 2x PNG export, and copyable Web / HyperFrames / Remotion code inside a bottom-right [data-vf-stage-chrome] floating control pill.

- Audience: SaaS founders, product marketers, developer advocates, and video editors producing crisp product launch reels, feature walkthroughs, and social video clips.
- Goal: Deliver an immediately captivating, zero-chrome motion stage that opens on its signature zoomed spotlight callout state at t=0, loops seamlessly at deterministic 60fps, lets users customize copy, target region, palette, speed, and aspect ratio live, and exports clean watermark-free WebM video, 2x PNG frames, and framework-ready code.
- Tone: Precision luminous fintech cinematography: deep obsidian studio lighting, razor-sharp UI geometry, silky physical spring easing, restrained specular highlights, zero visual clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false } so static assets load cleanly from any subpath with no source maps.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700, 800), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly in src/main.tsx and wait for document.fonts.ready before re-rendering canvas text.
  - Centralize all default copy, highlight target definitions, palette presets, and variable values from [BRAND], [CALLOUT_TITLE], [CALLOUT_DETAIL], [HIGHLIGHT_METRIC], and [ACCENT_COLOR] inside src/content.ts so rewriting defaults updates every canvas frame and generated code snippet automatically.
  - Implement a pure deterministic canvas renderer renderScene(ctx, width, height, t, config) in src/engine/renderer.ts with zero Math.random() calls and zero reliance on frame delta accumulation, and expose window.__vfRenderAt = (t: number) => void and window.__vfDuration = 6.0 on window for frame-accurate capture.
  - Implement offline 2x PNG and 60fps WebM export in src/engine/exporter.ts using an offscreen high-DPI canvas driven by the exact same renderScene function and MediaRecorder with video/webm;codecs=vp9 (fallback to vp8 / video/webm) so exported media never includes UI chrome or watermarks.
  - Implement pure Web Audio API tactile foley synthesis (soft mechanical switch click, airy camera push whoosh, confirmation harmonic ping) in src/engine/audio.ts, strictly muted until user gesture and toggled from the floating stage pill.

## Variables
- [BRAND] — Product brand name (default: "Kestrel Pay"). Fictional SaaS product displayed in the procedurally rendered app workspace.
- [CALLOUT_TITLE] — Spotlight callout headline (default: "Instant FX Routing"). Short 2-4 word feature title shown in the floating callout pill.
- [CALLOUT_DETAIL] — Spotlight callout subtitle (default: "Zero-fee treasury settlement in 140ms"). Concise 5-8 word feature description inside the floating callout pill.
- [HIGHLIGHT_METRIC] — Featured card metric (default: "$142,800"). Primary numeric figure highlighted inside the zoomed UI target card.
- [ACCENT_COLOR] — Primary luminous accent hex (default: "#10B981"). Hex color driving the spotlight rim, click ripple rings, toggle glow, and chart curve.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/screen-zoom-callout-spotlight-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/screen-zoom-callout-spotlight-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/screen-zoom-callout-spotlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
