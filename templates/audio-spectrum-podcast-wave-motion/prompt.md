# Audio Spectrum Podcast Wave Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage, zero-chrome full-bleed obsidian (#040507) 60fps deterministic motion block rendering a luminous multi-harmonic acoustic ribbon, a 72-bar concentric radial beat equalizer, seeded specular drift particles, and an integrated minimalist episode caption pill for podcast teasers, creator voiceovers, and audio launch clips. On initial load, only the live looping 60fps motion and one tiny collapsed bottom-right translucent action pill appear; floating glass Controls/Export popover and slide-over multi-engine Code drawer open strictly on demand.

- Audience: Podcast producers, audio creators, independent musicians, founder storytelling teams, and motion developers shipping dark-mode social audiograms and broadcast audio clips.
- Goal: Deliver an immediately mesmerizing full-bleed 60fps acoustic motion canvas that plays seamlessly on load, adapts live copy and aspect ratios (16:9, 9:16, 1:1, Alpha) inside an on-demand glass popover, previews an optional gesture-gated Web Audio synth bed, and exports deterministic 60fps WebM, 2x PNG, and clean zero-CDN code for HyperFrames, Remotion, and React Motion.
- Tone: Studio-grade, atmospheric, hypnotic, minimal, and acoustically precise — pure dark cinema craft with zero visual clutter.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, target: 'es2020' } so dist/ runs cleanly as static files with relative paths.
  - Import self-hosted Fontsource weights in src/main.tsx (@fontsource/space-grotesk/500.css, 600.css, 700.css; @fontsource/inter/400.css, 500.css, 600.css; @fontsource/jetbrains-mono/400.css, 500.css, 600.css) and configure font families in src/index.css via @theme.
  - Organize the codebase cleanly into 18 modular TypeScript/TSX source files: src/main.tsx, src/App.tsx, src/content.ts, src/types/motion.ts, src/engine/prng.ts, src/engine/acoustics.ts, src/engine/canvasRenderer.ts, src/engine/layers/ribbonLayer.ts, src/engine/layers/equalizerLayer.ts, src/engine/layers/particlesLayer.ts, src/engine/layers/captionLayer.ts, src/audio/synthBed.ts, src/export/exporter.ts, src/export/codeGenerators.ts, src/components/MotionStageCanvas.tsx, src/components/FloatingActionPill.tsx, src/components/ControlsPopover.tsx, and src/components/CodeDrawer.tsx.
  - Implement a pure deterministic 60fps frame clock (default 480 frames = 8.0s seamless periodic loop using normalized phase theta = 2 * Math.PI * (frame / totalFrames)) so every wave harmonic, radial equalizer bar, particle orbit, and caption highlight wraps cleanly at frame 0 with 100% parity across live playback, 2x PNG snapshots, Alpha transparency rendering, and 60fps WebM exports.
  - Centralize all default variables ([BRAND], [EPISODE_TAG], [SPEAKER_NAME], [CAPTION_LINE_1], [CAPTION_LINE_2]), 4 obsidian-luminous color palettes, aspect ratio presets (16:9 1920x1080, 9:16 1080x1920, 1:1 1080x1080, Alpha 1920x1080 transparent), and export filename slugs inside src/content.ts.

## Variables
- [BRAND] — Podcast network or audio studio name (default: "NightFreq FM"). Short invented audio studio or show brand displayed in the minimalist episode caption pill and export file prefix.
- [EPISODE_TAG] — Minimal episode index and topic badge (default: "EP 42 · ACOUSTIC SYSTEMS"). Concise uppercase metadata tag beside the brand inside the floating episode caption pill.
- [SPEAKER_NAME] — Host or guest speaker name (default: "Maren Lindholm"). Fictional speaker attribution rendered subtly inside the episode caption pill.
- [CAPTION_LINE_1] — Opening spoken caption phrase (0s–4s) (default: "Good sound design disappears until the room falls quiet."). First rhythmic sentence synced to word-by-word luminous cadence highlight in the first half of the loop.
- [CAPTION_LINE_2] — Peak harmonic caption phrase (4s–8s) (default: "Every harmonic overtone carries the weight of a human pause."). Second rhythmic sentence crossfaded cleanly in the second half of the 8-second loop.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/audio-spectrum-podcast-wave-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/audio-spectrum-podcast-wave-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/audio-spectrum-podcast-wave-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
