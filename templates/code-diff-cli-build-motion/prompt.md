# Code Diff & CLI Build Motion

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A standalone atomic 60fps developer motion studio for [BRAND] focused on an animated [CLI_TOOL] terminal run and red-green code diff reveal for [TARGET_FILE], culminating in a live build stream and emerald test-pass burst. Users edit the command, patch lines, layout mode, dark/light phosphor themes, typing cadence, and burst intensity, scrub the deterministic timeline, export real offline 60fps WebM video or 2x transparent PNG frames, and copy HTML+GSAP, Remotion TSX, or React Motion code.

- Audience: Developer-tools founders, open-source maintainers, DevRel engineers, and technical video creators crafting changelog teasers, docs loops, and release films.
- Goal: Render a razor-sharp 60fps code diff and CLI build animation automatically on load while providing effortless patch editing, dark/light theme toggling, offline WebM/PNG capture, and multi-engine code export with zero backend.
- Tone: High-craft phosphor terminal clarity, crisp Swiss diff precision, rhythmic mechanical cadence, zero marketing fluff.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/sora (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false, outDir: 'dist' }.
  - Import @fontsource/sora (500, 600, 700), @fontsource/dm-sans (400, 500, 600, 700), and @fontsource/jetbrains-mono (400, 500, 600, 700) in src/main.tsx and await document.fonts.ready before Canvas 2D monospace glyph layout.
  - Organize the project into 18 clean modular TypeScript and React files: src/content.ts, src/types.ts, src/engine/keystrokeTiming.ts, src/engine/syntaxTokenizer.ts, src/engine/burstParticles.ts, src/engine/diffRenderer.ts, src/engine/presets.ts, src/engine/audioSynth.ts, src/engine/exporter.ts, src/engine/codeSnippets.ts, src/components/StudioHeader.tsx, src/components/CinemaStage.tsx, src/components/TransportBar.tsx, src/components/DiffPatchEditor.tsx, src/components/InspectorPanel.tsx, src/components/CodePanel.tsx, src/components/StatusToast.tsx, and src/components/StudioFooter.tsx.
  - Implement a pure deterministic Canvas 2D compositor renderCodeDiffCliFrame(ctx, width, height, t, state) keyed strictly to normalized progress t in [0, 1], computing seeded variable-cadence keystroke character offsets, syntax-tokenized red/green diff line unfolds, live module compilation bars, and radial geometric pass-burst vectors — ensuring seamless 60fps playback, clean alpha=0 compositing in Alpha mode, and exact parity across live preview, 2x PNG capture, and 60fps WebM export.
  - Store all default variables, diff patch hunks, CLI step logs, theme tokens, and filename prefixes inside src/content.ts so swapping [BRAND], [CLI_TOOL], [TARGET_FILE], [BUILD_COMMAND], or [PASS_SUMMARY] updates the live canvas, controls, and copied code snippets cohesively.

## Variables
- [BRAND] — Developer motion studio brand (default: "PatchPulse"). Short invented studio brand name displayed in the top bar and export file prefix.
- [CLI_TOOL] — Invented command-line tool name (default: "kestrel"). Fictional CLI binary name used in the prompt shell, build logs, and code snippets.
- [TARGET_FILE] — Patched source file path (default: "src/runtime/lockfree-queue.ts"). Relative file path shown in the code diff pane header.
- [BUILD_COMMAND] — Animated terminal command (default: "kestrel test --diff --strict"). Command typed with realistic variable keystroke cadence at the start of the sequence.
- [PASS_SUMMARY] — Final test-suite pass summary (default: "48 passed · 0 failed · 99.4% cov"). Verified summary banner displayed during the emerald test-pass burst.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/code-diff-cli-build-motion in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/code-diff-cli-build-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/code-diff-cli-build-motion · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
