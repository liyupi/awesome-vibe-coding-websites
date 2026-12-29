---
name: "AI Chat & Agent UI Kit"
rounded: "full"
colors:
  porcelain_workspace: "#F8FAFC"
  obsidian_terminal: "#090D14"
  graphite_text: "#0F172A"
  agent_emerald: "#10B981"
  reasoning_violet: "#6366F1"
  diff_rose: "#F43F5E"
typography:
  display: { family: "Inter", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "24px two-column grid spacing, 20px message card padding."
radius: "16px component cards, 12px composer & code blocks, 999px model/citation chips."
---

# AI Chat & Agent UI Kit — Design System

## Overview
Build a razor-sharp **10-Component AI Chat & Agent Interface Studio** for '[KIT_NAME]' featuring live interactive flows for '[AGENT_NAME]' (sample task '[SAMPLE_PROMPT]'). Top studio bar offers Light/Dark mode switch, `Replay All Streams` button, Speed selector (`1x / 2x / Instant`), and Category filter (`All 10 / Streaming / Agent Tools / Composer / Citations`). Displays **10 high-craft interactive AI primitives** in a clean 2-column workbench: (1) **Token-Streaming Markdown & Code Block** (click Replay to watch realistic smooth token streaming with syntax-highlighted code & copy button); (2) **Collapsible Tool-Call Execution Trace** (3 live animated steps: `search_docs` → `query_metrics` → `run_tests` with millisecond latency badges and expandable JSON payloads); (3) **Chain-of-Thought Reasoning Accordion** (animated pulse thinking header expanding into crisp numbered thought trace); (4) **Multi-Modal Prompt Composer** (live typing, `@mention` slash-command popup, attachment pills, Reasoning Effort selector, Submit button); (5) **Inline Citation Hover Cards** (`[1]` `[2]` `[3]` interactive chips revealing rich source snippets); (6) **Code Diff Review & Approval Card** (unified red/green diff lines with clickable `Accept Patch` / `Reject` state transition); (7) **Generative UI Inline Chart Card** (AI reply embedding a live interactive KPI mini-chart); (8) **Conversation Branch Switcher** (`< 2 / 3 >` toggle comparing alternate model responses); (9) **Context Window Token Meter** (stacked segmented bar showing System / Files / History / Output usage with hover breakdown); (10) **Voice & Live Dictation Input Pill** (animated listening bars + live mock transcription). Each card opens a clean `Copy TSX` & `Copy AI Prompt` modal.

- Audience: AI product founders, LLM app engineers, and design engineers building copilots and coding agents.
- Tone: Calm, ultra-legible AI workspace design: crisp hairline frames, quiet monochrome ground, emerald/indigo semantic status dots.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Porcelain Workspace** `#F8FAFC` — Light mode AI workspace canvas
- **Obsidian Terminal** `#090D14` — Dark mode AI workspace canvas
- **Graphite Text** `#0F172A` — Primary markdown prose and headers
- **Agent Emerald** `#10B981` — Tool-call success, diff additions, and active status
- **Reasoning Violet** `#6366F1` — Thinking trace pill and citation chips
- **Diff Rose** `#F43F5E` — Code diff removal lines

## Typography
- **Display** — Inter (OFL), weights 600/700. Self-host the font files.
- **Body** — Inter (OFL), weights 400/500. Self-host the font files.
- **Mono** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Layout
- Spacing system: 24px two-column grid spacing, 20px message card padding.
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: Pure crisp code blocks, semantic badges, diff gutters, and micro-charts; zero external images.

## Shapes
- Border radius: 16px component cards, 12px composer & code blocks, 999px model/citation chips. (token: `full`)

## Components
- AI Studio Header Bar (Sticky studio top bar)
- 10 Interactive AI & Agent Primitives (2-column spacious gallery)
- TSX & Prompt Inspector Modal (Centered modal)

## Do's and Don'ts
- Don't: Never include external CDN links (no unpkg, jsdelivr, cdnjs, or Google Fonts URLs) even inside display-only code snippets.
- Don't: Never use real company, OS, or commercial hardware brand names or calendar years.
- Don't: Never emit <a href='./'> or broken relative routes; keep every interactive state self-contained.
- Don't: Zero real LLM vendor trademark logos or real API keys; use clean invented model labels like 'Pro-4.5' or 'Fast-Mini'.

## Motion
- Smooth token stream reveal and subtle breathing pulse on active tool-call steps
- Crisp height disclosure on reasoning trace and JSON payload accordions

## Imagery
Pure crisp code blocks, semantic badges, diff gutters, and micro-charts; zero external images.

## Tone
Calm, ultra-legible AI workspace design: crisp hairline frames, quiet monochrome ground, emerald/indigo semantic status dots.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-chat-agent-ui-kit · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
