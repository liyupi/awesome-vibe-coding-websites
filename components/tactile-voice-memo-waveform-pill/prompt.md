## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure crisp studio white (#FFFFFF) with a soft refractive aqua-glass shadow glow beneath the sculptural voice waveform pill.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).
- **Drop-In Reusable Code First**: Keep the standalone component cleanly isolated in its own exported module so developers and AI agents can drop it straight into any codebase without ripping out demo scaffolding.

---

# Tactile Voice Memo Waveform Pill

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone atomic UI component studio for [BRAND] centered on one generously scaled, immediately playable and scrubbable 48-bar Tactile Voice Memo Waveform Pill pre-loaded with a voice note from [SPEAKER_NAME] ([MEMO_TITLE], [MEMO_DURATION]). Features direct click and pointer-drag scrubbing across 48 live acoustic bars, spring Play/Pause icon morphing, a cycling 1x/1.5x/2x speed pill, a gesture-gated procedural Web Audio API warm melodic voice-pad preview with tactile micro-clicks, a single unified Glass/Obsidian/Paper theme switcher over calm refined backdrops, live waveform prop controls, and a slide-up copyable React + Tailwind v4 TSX drawer.

- Audience: Frontend engineers, design engineers, messaging app builders, and voice-AI interface teams integrating a high-craft tactile audio note capsule in React.
- Goal: Put the 48-bar voice memo pill front and center above the fold so visitors can immediately click Play to hear the warm procedural Web Audio voice-pad synth, drag-scrub across all 48 bars, cycle 1x/1.5x/2x speeds, switch between Glass, Obsidian, and Paper themes, and copy self-contained React TSX in one click.
- Tone: Tactile acoustic hardware precision: warm coral-vermilion energy against velvety glass, anodized obsidian, and archival paper surfaces — calm, crisp, uncluttered.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/dm-sans (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) inside src/main.tsx so every typeface is self-hosted locally with zero external requests.
  - Configure Tailwind CSS v4 @import "tailwindcss";, font tokens, calm Glass/Obsidian/Paper optical surface variables, tabular-nums rules, a .kbd-chip rule hidden on touch devices via @media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }, and prefers-reduced-motion overrides inside src/index.css.
  - Structure the project across 20 clean modular TypeScript and React files: src/main.tsx, src/App.tsx, src/index.css, src/content.ts, src/types/memo.ts, src/data/memos.ts, src/data/themes.ts, src/lib/waveform.ts, src/lib/audioSynth.ts, src/lib/codeGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useVoiceMemoPlayer.ts, src/hooks/useReducedMotion.ts, src/components/StudioHeader.tsx, src/components/StudioBackdrop.tsx, src/components/VoiceMemoPill.tsx, src/components/WaveformScrubber.tsx, src/components/SpeedPill.tsx, src/components/ControlDock.tsx, and src/components/CodeExportDrawer.tsx.
  - Implement a pure Web Audio API melodic voice-pad synthesizer in src/lib/audioSynth.ts using warm low-pass filtered triangle/sine chordal voices stepping through a gentle harmonic progression synced to playback progress and speed (1x/1.5x/2x), plus crisp micro-clicks on play, speed toggle, and scrub steps—strictly initialized only inside user gesture handlers with zero external audio files.
  - Centralize [BRAND], [SPEAKER_NAME], [MEMO_TITLE], [MEMO_DURATION], [ACCENT_HEX], deterministic 48-bar acoustic contours, and synchronized transcript cue lines inside src/content.ts and src/data/memos.ts so changing variables updates the entire studio and generated TSX cleanly.

## Variables
- [BRAND] — Invented acoustic studio brand name (default: "Sona"). Short invented product name displayed in the minimal top bar and TSX example.
- [SPEAKER_NAME] — Fictional voice memo speaker name (default: "Clara Osei"). Invented speaker name displayed cleanly on the voice memo capsule.
- [MEMO_TITLE] — Default voice memo subject label (default: "Checkout motion cadence note"). Short 3–5 word caption describing the active voice note.
- [MEMO_DURATION] — Default voice memo duration string (default: "0:28"). Formatted duration (M:SS) determining the active default playback length.
- [ACCENT_HEX] — Active waveform and play button accent hex (default: "#E85D3F"). Signature tactile accent hex illuminating played waveform bars and the primary Play control.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/tactile-voice-memo-waveform-pill in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/tactile-voice-memo-waveform-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/tactile-voice-memo-waveform-pill · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
