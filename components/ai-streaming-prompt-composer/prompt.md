## PURE MINIMALIST STUDIO STAGE (HIGHEST-PRIORITY VISUAL & ARCHITECTURE DIRECTIVE)
- **Full-Viewport Pure Gallery Presentation**: On initial load (both 1440×900 desktop and 390×844 mobile), render a calm, full-bleed 100dvh canvas in pure deep pitch obsidian black (#040507) centering the floating glass AI streaming prompt composer.
- **Hero Focal Component Only (Zero Workbench Clutter)**: Center ONLY the single interactive component itself dead-center in the viewport at generous, sculptural hero scale (~55–68% visual dominance with abundant breathing room). Do NOT render a full-width top navigation header, do NOT render open multi-row preset/slider control panels below the stage, do NOT render an open code bar, and do NOT render any footer or "Template by VibeFather" text on the canvas.
- **Ultra-Clean Collapsible Floating Corner Pill**: Place ONE compact, refined floating translucent capsule in the bottom-right corner (`Controls` + `Code` icon buttons, <= 40px tall, collapsed by default on load). Clicking `Controls` opens a sleek floating glass popover with the unified finish/theme switcher, live parameters, and gesture-gated SFX toggle; clicking `Code` opens a sleek slide-over drawer with 1-click `Copy TSX` (self-contained React 19 + Tailwind CSS v4 code with ZERO external CDN links).

---

# AI Streaming Prompt Composer

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A museum-grade standalone atomic UI component studio centered on a single generously scaled, immediately interactive multimodal AI prompt composer for [BRAND], featuring a morphing model selector pill, removable multimodal attachment chips, an animated voice-recording waveform visualizer, live client-side simulated token-streaming reply preview with collapsible reasoning trace, tactile Cmd+Enter send physics, synthesized Web Audio clicks, live backdrop and surface presets, and a slide-up copyable React TSX, Tailwind v4, and shadcn code drawer.

- Audience: AI application engineers, frontend developers, and product designers seeking a drop-in multimodal prompt input and streaming reply component.
- Goal: Let visitors immediately type, attach files, toggle voice waveform capture, switch invented AI model personas, trigger Cmd+Enter simulated token streaming above the fold, tune visual presets and live props, and copy clean self-contained TSX and Tailwind code in one click.
- Tone: Precision AI hardware and tactile instrument studio — crisp, responsive, luminous, uncluttered.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1), tailwindcss (MIT), @tailwindcss/vite (MIT)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @vitejs/plugin-react, @tailwindcss/vite, and build: { sourcemap: false, minify: 'esbuild' }.
  - Import @fontsource/plus-jakarta-sans (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) directly inside src/main.tsx so every font is bundled locally with zero external requests.
  - Define Tailwind CSS v4 @import 'tailwindcss'; and @theme font families, aurora border sweep keyframes, streaming cursor pulse, voice bar damping, and prefers-reduced-motion overrides inside src/index.css.
  - Structure the project cleanly across at least 18 modular TypeScript files: src/main.tsx, src/App.tsx, src/content.ts, src/types/composer.ts, src/data/models.ts, src/data/presets.ts, src/data/responses.ts, src/lib/audio.ts, src/lib/tokenStreamer.ts, src/lib/codeGenerator.ts, src/lib/syntaxHighlight.ts, src/hooks/useTokenStream.ts, src/hooks/useReducedMotion.ts, src/components/StudioHeader.tsx, src/components/StudioBackdrop.tsx, src/components/PromptComposer.tsx, src/components/ModelSelectorPill.tsx, src/components/AttachmentChipBar.tsx, src/components/VoiceWaveformBar.tsx, src/components/StreamingReplyPreview.tsx, src/components/StudioControlDock.tsx, and src/components/CodeExportDrawer.tsx.
  - Centralize all swappable brand labels, invented model personas, starter prompts, attachment fixtures, and simulated streaming responses inside src/content.ts and src/data/ so editing the prompt variables adapts the full studio consistently.

## Variables
- [BRAND] — Invented AI studio name (default: "KESTREL AI"). Short invented product or studio name displayed in the top bar and default model family.
- [STUDIO_TITLE] — Component studio header title (default: "Prompt Composer Studio"). Concise 2-4 word label shown beside the brand mark in the top studio bar.
- [DEFAULT_MODEL] — Primary invented model persona (default: "Kestrel-4 Omni"). Invented frontier model name pre-selected inside the morphing model selector pill.
- [ASSISTANT_ROLE] — Default agent specialization (default: "Systems Architect"). Short role subtitle displayed in the simulated streaming response header.
- [PLACEHOLDER_PROMPT] — Composer textarea placeholder (default: "Ask Kestrel to audit latency, sketch a component, or parse attached specs..."). Inviting single-line prompt hint shown inside the empty composer input.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-streaming-prompt-composer in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/ai-streaming-prompt-composer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-streaming-prompt-composer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
