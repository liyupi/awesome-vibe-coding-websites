# Velocity Skew Gallery Reel FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure full-viewport 100vw x 100vh runway lookbook studio canvas presenting an inertia-driven horizontal editorial gallery strip of six 100% procedural high-fashion art plates that dynamically skew with drag/scroll velocity, glide with inner-plate parallax, and rebound via spring physics into sharp center spotlight focus, paired with a deterministic 60fps timeline, offline WebM/PNG export, and copyable Web/HyperFrames/Remotion code inside a compact corner pill.

- Audience: Creative directors, fashion and luxury web studios, editorial designers, and video editors seeking a tactile velocity-skew lookbook reel usable both on interactive websites and in campaign motion exports.
- Goal: Deliver an unmistakably high-fashion, silky-smooth editorial gallery motion visible mid-glide with active velocity skew right at t=0, with effortless drag/wheel interactivity and zero-watermark 60fps WebM/PNG export.
- Tone: Refined Paris/Milan runway editorial poise—tactile paper warmth, razor-sharp serif typography, disciplined architectural geometry, and zero cheesy clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/cormorant-garamond (OFL-1.1), @fontsource/space-grotesk (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build: { sourcemap: false } in vite.config.ts.
  - Import @fontsource/cormorant-garamond (400, 500, 600, 700), @fontsource/space-grotesk (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) in src/main.tsx and await document.fonts.ready before locking final canvas renders.
  - Centralize default brand variables, the 3 editorial studio themes (Alabaster Runway, Noir Salon, Editorial Slate), and the 6 procedural lookbook plate metadata definitions in src/content.ts.
  - Build a deterministic HiDPI HTML5 Canvas 2D rendering engine in src/engine/reelEngine.ts that draws all 6 seamless-wrapping editorial plates, their procedural high-fashion graphic compositions (layered silk bezier folds, sculptural studio lighting monoliths, halftone architectural arcs, fine analog grain, and plate captions), velocity-coupled skew transform, inner-plate parallax, spotlight scale/contrast focus, and minimal canvas masthead/progress scale.
  - Support two seamless modes: (a) deterministic 6.0s choreographed loop via window.__vfRenderAt(t) featuring rhythmic acceleration glides and crisp center-spotlight spring locks, and (b) live interactive inertia mode activated automatically on pointer drag, mouse wheel, or plate click (blending back smoothly when playback resumes).
  - Implement offline export in src/utils/exportMedia.ts: 2x PNG renders the current frame at 2x resolution and downloads cleanly; 60fps WebM steps deterministically across all 360 frames of the 6.0s loop via canvas.captureStream(60) + MediaRecorder with zero [data-vf-stage-chrome] controls in the output.

## Variables
- [BRAND] — Editorial house name (default: "MAISON VERO"). Refined uppercase studio or fashion house title rendered subtly in the stage masthead and exported code.
- [COLLECTION] — Lookbook series title (default: "SILHOUETTE STUDY NO. 04"). Concise editorial subtitle displayed across the upper canvas axis.
- [EDITION_STAMP] — Archive index caption (default: "ARCHIVE REEL // 06 PLATES"). Compact monospace reference stamp integrated at the bottom-left studio hairline.
- [THEME_PRESET] — Studio canvas theme (default: "Alabaster Runway"). Default palette among Alabaster Runway, Noir Salon, and Editorial Slate.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/velocity-skew-gallery-reel-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/velocity-skew-gallery-reel-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/velocity-skew-gallery-reel-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
