# Code & Terminal Demo Motion Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-crisp **10-Block Developer CLI & Code Demo Motion Studio** showcasing command '[CLI_COMMAND]', package '[PKG_NAME]', and benchmark '[LATENCY_MS]'. Features a 3-pane developer video workstation with **10 deterministic 60fps Canvas demo blocks**: (1) **Interactive CLI Install & Progress Bar** (character-by-character typing, spinner frames, emerald checkmarks); (2) **Animated Red/Green Code Diff Morph** (old lines strikethrough & fade, new lines slide into place with syntax highlighting); (3) **Focus-Line Spotlight Zoom** (dims surrounding lines while magnifying active function); (4) **API Request → Streaming JSON Cascade** (HTTP 200 badge + `[LATENCY_MS]` pill + syntax-colored JSON tree); (5) **Architecture Node Data-Flow Diagram** (glowing packet pulses traveling between Client → Edge → Cache → DB); (6) **Split Terminal + Live Output Preview**; (7) **Benchmark Speed Bar Race** (cold start comparison); (8) **Multi-Tab SDK Language Switcher** (`TypeScript / Python / Go / cURL`); (9) **Changelog Version Release Card**; (10) **One-Line Install End-Card** (`[CLI_COMMAND]`). Includes live command/snippet text editor, Syntax Theme presets (`Obsidian Mint / Nord Slate / Tokyo Midnight / Daylight Paper`), Window Chrome toggle (`Classic Dots / Minimal Hairline / Borderless`), `16:9 / 9:16` switch, optional mechanical keyboard Web Audio clicks, **Export 60fps WebM & 2x PNG**, and **HTML+GSAP / Remotion TSX / AI Prompt** copy.

- Audience: Developer-tool founders, DevRel engineers, coding educators, and technical content creators.
- Goal: Produce razor-sharp animated terminal and code launch clips without wrestling with screen-recording blur or After Effects.
- Tone: Surgical developer craft: crisp JetBrains Mono syntax highlighting, dark obsidian glass windows, deterministic frame accuracy.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/motion/ (syntaxTokenizer.ts clean zero-dep TS/JSON/bash highlighter, devBlocks.ts 10 deterministic `renderDevBlockAt(ctx, w, h, t, cfg)` Canvas renderers, codeExport.ts GSAP/Remotion builders), src/audio/ (keyTicks.ts subtle mechanical keystroke sound), src/export/ (demoExporter.ts), and src/components/ (BlockList.tsx, TerminalStage.tsx, DevInspector.tsx).
  - Initialize playhead at `t = 0.72` so syntax-highlighted code, diff lines, or CLI checkmarks are vividly legible in the initial frame.
  - In any copyable code snippet (HTML+GSAP / Remotion TSX / CSS), ALWAYS write clean ESM package imports (e.g. `import gsap from 'gsap'` or `import { useCurrentFrame, interpolate } from 'remotion'`) and NEVER write external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure crisp responsive layout on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [CLI_COMMAND] — Demo CLI command (default: "npx kestrel deploy --prod"). Typed live in terminal animation
- [PKG_NAME] — Demo SDK package (default: "@kestrel/edge"). Shown in import & diff blocks
- [LATENCY_MS] — Demo edge latency (default: "14ms"). Badge shown in API response cascade
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/code-terminal-demo-motion-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/code-terminal-demo-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/code-terminal-demo-motion-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
