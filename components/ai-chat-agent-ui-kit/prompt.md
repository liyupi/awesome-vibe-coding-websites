# AI Chat & Agent UI Kit

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build a razor-sharp **10-Component AI Chat & Agent Interface Studio** for '[KIT_NAME]' featuring live interactive flows for '[AGENT_NAME]' (sample task '[SAMPLE_PROMPT]'). Top studio bar offers Light/Dark mode switch, `Replay All Streams` button, Speed selector (`1x / 2x / Instant`), and Category filter (`All 10 / Streaming / Agent Tools / Composer / Citations`). Displays **10 high-craft interactive AI primitives** in a clean 2-column workbench: (1) **Token-Streaming Markdown & Code Block** (click Replay to watch realistic smooth token streaming with syntax-highlighted code & copy button); (2) **Collapsible Tool-Call Execution Trace** (3 live animated steps: `search_docs` → `query_metrics` → `run_tests` with millisecond latency badges and expandable JSON payloads); (3) **Chain-of-Thought Reasoning Accordion** (animated pulse thinking header expanding into crisp numbered thought trace); (4) **Multi-Modal Prompt Composer** (live typing, `@mention` slash-command popup, attachment pills, Reasoning Effort selector, Submit button); (5) **Inline Citation Hover Cards** (`[1]` `[2]` `[3]` interactive chips revealing rich source snippets); (6) **Code Diff Review & Approval Card** (unified red/green diff lines with clickable `Accept Patch` / `Reject` state transition); (7) **Generative UI Inline Chart Card** (AI reply embedding a live interactive KPI mini-chart); (8) **Conversation Branch Switcher** (`< 2 / 3 >` toggle comparing alternate model responses); (9) **Context Window Token Meter** (stacked segmented bar showing System / Files / History / Output usage with hover breakdown); (10) **Voice & Live Dictation Input Pill** (animated listening bars + live mock transcription). Each card opens a clean `Copy TSX` & `Copy AI Prompt` modal.

- Audience: AI product founders, LLM app engineers, and design engineers building copilots and coding agents.
- Goal: Provide 10 immediately testable AI-native interface components solving streaming, tool traces, reasoning, citations, and diffs.
- Tone: Calm, ultra-legible AI workspace design: crisp hairline frames, quiet monochrome ground, emerald/indigo semantic status dots.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL), @fontsource/jetbrains-mono (OFL)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Self-host all @fontsource font packages imported in src/main.tsx; zero external font or CDN requests.
  - Architect 18+ modular files across src/components/ai/ (10 interactive AI UI primitives with realistic streaming timer & state transitions), src/data/ (aiSnippets.ts TSX & prompt exports), and src/components/ (AgentStudioBar.tsx, CodeDrawer.tsx).
  - Ensure initial render shows complete, legible populated states (not empty blank streaming boxes) while clicking Replay animates the streaming effect cleanly.
  - In any copyable code snippet UI, always show clean npm/ESM imports (e.g. `import ... from 'react'`) and NEVER include external CDN URLs (no jsdelivr, unpkg, cdnjs, or fonts.googleapis strings anywhere in source).
  - Zero console errors, zero calendar years, zero trademarked brand names, and zero <a href='./'> links. Ensure clean responsive alignment on both 1440x900 desktop and 390x844 mobile viewports.

## Variables
- [KIT_NAME] — AI UI kit name (default: "AgentUI"). Invented component library name
- [AGENT_NAME] — Demo assistant name (default: "Lumen Agent"). Assistant name inside chat bubbles
- [SAMPLE_PROMPT] — Sample user message (default: "Refactor our caching middleware for edge nodes"). Prompt shown inside demo conversation
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/ai-chat-agent-ui-kit in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/ai-chat-agent-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/ai-chat-agent-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
