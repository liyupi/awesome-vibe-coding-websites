# Code Syntax Typing Spotlight FX

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure studio-stage 60fps precision-dark code editor typing and line-spotlight motion studio where a sleek minimal IDE window types customizable syntax-highlighted code behind a glowing cursor beam, smoothly dims surrounding lines to spotlight a key code range with a luminous rim highlight and animated explanatory callout pill, plays synthesized Web Audio mechanical switch keystrokes, supports Transparent/Solid backdrop switching, exports watermark-free 60fps WebM and 2x PNG locally, and provides Web / HyperFrames / Remotion code snippets.

- Audience: Developer-tool founders, API engineers, devrel educators, and product marketers creating polished code launch clips and tutorial openers.
- Goal: Render a razor-sharp, deterministic 60fps dark code typing and spotlight motion canvas occupying 85%+ of the viewport with live code/callout editing, frame-accurate scrubbing, genuine transparent WebM/PNG export, clean 390px mobile adaptation, and zero external requests.
- Tone: Precision dark SaaS minimalism: obsidian depth, calibrated syntax color harmony, surgical hairline borders, luminous cyan-indigo rim optics, and restrained motion craft.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/jetbrains-mono (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/inter (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure base: './' and build.sourcemap: false in vite.config.ts so relative static paths resolve cleanly and zero source maps ship.
  - Import @fontsource/jetbrains-mono (weights 400, 500, 600), @fontsource/plus-jakarta-sans (weights 500, 600, 700), and @fontsource/inter (weights 400, 500, 600) locally in src/main.tsx and await document.fonts.ready before painting the first canvas frame.
  - Centralize default brand, filename, editable TypeScript code snippet, spotlight start/end lines, callout title, callout description, curated accent presets, backdrop presets, and aspect ratios in src/content.ts.
  - Implement a lightweight custom TypeScript/JS tokenizer in src/engine/syntax.ts that classifies keywords, strings, numbers, function calls, properties, comments, and punctuation purely in code without third-party highlighter dependencies.
  - Build a deterministic HTML5 Canvas 2D engine in src/engine/renderCodeSpotlightFx.ts exposing renderAt(ctx, width, height, tSeconds, config) so live 60fps playback, timeline scrubbing, 2x PNG snapshots, and 60fps WebM MediaRecorder captures produce pixel-identical frames.
  - Synthesize realistic low-profile mechanical switch keystroke ticks (with subtle pitch variance seeded deterministically per character index), a soft spotlight lock-in whoosh, and a restrained confirmation chime in src/engine/sound.ts via Web Audio API unlocked strictly after user interaction.
  - Build live parameter-synced code snippet generators for Web (Canvas/JS), HyperFrames, and Remotion (TSX) in src/engine/codeExport.ts.

## Variables
- [BRAND] — Developer product name (default: "KestrelKV"). Fictional SDK/runtime name shown inside the editor status chip and default import line.
- [FILE_NAME] — Code tab filename (default: "stream-guard.ts"). Filename displayed in the minimalist dark editor header tab.
- [SPOTLIGHT_RANGE] — Spotlight line range (default: "5-7"). 1-indexed inclusive line range (e.g. '5-7') illuminated when surrounding lines dim.
- [CALLOUT_TITLE] — Spotlight callout title (default: "Zero-Hop Edge Verify"). Short bold label inside the animated explanatory callout pill.
- [CALLOUT_SUBLINE] — Spotlight callout detail (default: "Sub-5ms cryptographic check + live fanout."). Concise single-line technical explanation rendered beneath the callout title.
- [ACCENT_COLOR] — Primary beam accent hex (default: "#38BDF8"). Luminous accent hex for the glowing cursor beam, spotlight rail, connector arc, and callout pill badge.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/code-syntax-typing-spotlight-fx in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/code-syntax-typing-spotlight-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/code-syntax-typing-spotlight-fx · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
