# WebSocket Stream Debugger Workbench

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A daylight Swiss precision developer console for [BRAND] that simulates live bidirectional WebSocket and SSE event streams for [PRIMARY_DOMAIN], combining a multi-format JSON/Binary/Protobuf frame inspector, structural payload diff tree, live SVG latency waterfall with p50/p99 jitter telemetry, burst replay, custom payload emitter, and offline NDJSON export.

- Audience: Realtime systems engineers, backend and protocol developers, DevTools builders, and SRE teams who inspect event-driven sockets, diagnose tail latency, and test payload schemas.
- Goal: Deliver an immediately interactive, pre-populated client-side event stream debugger where engineers can filter frames, inspect wire bytes and decoded schemas, diff state transitions, replay bursts, emit custom payloads, and export clean NDJSON logs with zero backend setup.
- Tone: Daylight Swiss engineering precision: crisp, dense yet breathable, scannable, diagnostic, and completely free of marketing hype.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS v4
- Libraries: lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', plugins: [react(), tailwindcss()], and build: { sourcemap: false }.
  - Import self-hosted Fontsource font weights (Space Grotesk 500/600/700, IBM Plex Sans 400/500/600/700, JetBrains Mono 400/500/600) directly inside src/main.tsx.
  - Define Tailwind CSS v4 @theme tokens, hairline border helpers, tabular-nums monospace classes, and prefers-reduced-motion overrides inside src/index.css.
  - Structure the codebase into 22+ modular TypeScript files: src/content.ts (centralized brand metadata, endpoint defaults, channels, workload templates, emitter presets, keyboard legend), src/types/stream.ts, src/lib/streamSimulator.ts (deterministic initial 24-frame seed, live generator for JSON/Binary/Protobuf frames, SSE & WSS transport modes, burst replay scenarios, jitter/drop fault injection), src/lib/hexEncoder.ts (UTF-8 and binary byte buffer to 16-column hex + ASCII rows), src/lib/protobufDecoder.ts (wire-tag and varint/length-delimited field table encoder/decoder), src/lib/payloadDiff.ts (recursive structural JSON diff engine classifying added/removed/modified/unchanged paths), src/lib/telemetry.ts (p50/p95/p99 percentile latency, jitter variance, throughput KB/s, and multi-phase waterfall timing math), src/lib/exporters.ts (offline NDJSON file downloader and generic replay snippet builder), src/hooks/useStreamEngine.ts (stream playback loop, rate presets, burst replay queue, custom outbound emit + automatic simulated server ACK reply), src/hooks/useFrameFilters.ts (multi-facet direction/format/channel/latency/regex filtering), src/hooks/useKeyboardNav.ts, and modular UI components under src/components/: ConsoleHeader.tsx, TelemetryStrip.tsx, LatencyWaterfallSvg.tsx, FilterRibbon.tsx, FrameLedger.tsx, FrameInspector.tsx, JsonTreeView.tsx, BinaryHexView.tsx, ProtobufTableView.tsx, PayloadDiffPanel.tsx, PayloadEmitter.tsx, and ConsoleFooter.tsx.

## Variables
- [BRAND] — Console brand name (default: "Frameprobe"). Invented product name shown in the console top bar, page title, and exported NDJSON session header.
- [BRAND_SLUG] — Lowercase identifier slug (default: "frameprobe"). Lowercase hyphenated slug used for exported filenames ([BRAND_SLUG]-capture.ndjson) and localStorage state keys.
- [STREAM_ENDPOINT] — Simulated WebSocket/SSE URI (default: "wss://edge.gridpulse.internal/v2/stream"). Fictional internal stream endpoint displayed in the connection bar and replay snippets (simulated locally, never dialed).
- [PRIMARY_DOMAIN] — Simulated event stream workload (default: "Real-Time Order Matching & Risk Engine"). Fictional distributed system whose events populate the JSON, Binary, and Protobuf frames.
- [DEFAULT_CHANNELS] — Default channel topics (default: "orderbook.delta, risk.margin, exec.fill, sys.heartbeat"). Comma-separated topic names rendered in the filter bar, frame ledger, and custom payload emitter.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/websocket-stream-debugger-workbench in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/websocket-stream-debugger-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/websocket-stream-debugger-workbench · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
