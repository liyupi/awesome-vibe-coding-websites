# WebSocket Event Stream Debugger

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss real-time WebSocket & SSE event stream debugger for [BRAND] targeting '[ENDPOINT]' ('[PROTOCOL_TAG]', starter feed '[DEFAULT_SCENARIO]'). Streams deterministic live protocol frames, computes p50/p99 inter-frame jitter, diffs consecutive JSON payloads, and exports NDJSON captures locally.

- Audience: Full-stack engineers, AI streaming developers, fintech market-data teams, and real-time multiplayer systems builders.
- Goal: Give developers a lightning-fast, zero-noise daylight frame workbench that beats cramped browser DevTools network tabs for inspecting streaming payloads, bursts, and reconnect gaps.
- Tone: Daylight Swiss engineering precision — crisp hairlines, monospace timing offsets, immediate signal-over-noise clarity.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Always set base: './' and build.sourcemap: false in vite.config.ts so dist/index.html loads relative ./assets/... scripts and stylesheets (never absolute /assets/...).
  - Import @fontsource/inter (400, 500, 600, 700) and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Preload 24 realistic initial frames on mount so the inspector, JSON diff tree, and p50/p99 jitter chart look rich immediately at load, while letting users stream live frames, trigger 50-frame bursts, simulate socket drops, send custom outbound JSON frames receiving deterministic ACK replies, and download NDJSON offline.

## Variables
- [BRAND] — WebSocket debugger name (default: "SocketLens"). Invented developer stream-inspector brand
- [ENDPOINT] — Simulated WebSocket endpoint URL (default: "wss://edge.socketlens.local/v1/stream"). Fictional endpoint displayed in connection bar
- [PROTOCOL_TAG] — Protocol compliance badge (default: "WEBSOCKET · SSE · JSON-RPC"). Technical protocol pill
- [DEFAULT_SCENARIO] — Default loaded protocol stream preset (default: "LLM Token SSE Stream"). Starter simulation scenario
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/websocket-event-stream-debugger in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/websocket-event-stream-debugger?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/websocket-event-stream-debugger · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
