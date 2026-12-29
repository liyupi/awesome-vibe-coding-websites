# Terminal JSON & API Trace Inspector

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A pure-stage standalone developer UI component showcasing ONE tactile, museum-grade collapsible JSON payload and API trace tree inspector for [BRAND] centered on a deep obsidian (#05080D) 100dvh console canvas with zero permanent top headers, sidebars, marketing copy, or footers: opens immediately pre-populated with a realistic fictional edge API trace payload for [ENDPOINT_PATH] (trace [TRACE_ID] at [EDGE_REGION]) expanded exactly 2 levels deep, featuring smooth spring-animated nested node height collapse/expand, crisp semantic syntax highlighting (strings, numbers, booleans, nulls, HTTP method and status pills), a live filter and substring highlight input with instant match counter, click-to-copy JSONPath pills revealed on row hover/focus, inline millisecond waterfall span latency bars, optional gesture-gated Web Audio mechanical ticks, and ONE minimal collapsed bottom-right floating corner pill (Controls | Code, 16px inset, <= 40px tall) wrapped in data-vf-stage-chrome opening finish/preset/spring controls and a 1-click Copy TSX drawer.

- Audience: [AUDIENCE] building developer consoles, API payload inspectors, edge observability tools, and high-craft dark-mode technical interfaces in React 19 and Tailwind CSS 4.
- Goal: Present a razor-sharp deep obsidian (#05080D) pure studio stage where developers immediately see a structured, syntax-highlighted 2-level-expanded edge API trace tree with inline millisecond span bars, interact with smooth spring node folding, live filter/highlight matching paths, copy exact JSONPath pills on hover, and grab a 100% isolated Copy TSX React module from the collapsed corner drawer.
- Tone: Surgical, tactile, nocturnal terminal clarity — like a precision hardware logic analyzer distilled into dark sapphire obsidian glass and crisp monospace ink.

## Stack
- Framework: Vite 6 + React 19 + TypeScript
- Styling: Tailwind CSS 4
- Libraries: lucide-react (ISC), @fontsource/jetbrains-mono (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './', @tailwindcss/vite plugin, and build.sourcemap: false so static assets resolve relatively with zero source maps.
  - Import self-hosted @fontsource/jetbrains-mono (400, 500, 600) and @fontsource/ibm-plex-sans (400, 500, 600) in src/main.tsx; never add CDN font links to index.html.
  - Structure the app cleanly into isolated component modules and stage chrome: src/content.ts, src/types/traceTree.ts, src/lib/finishes.ts, src/lib/treeFilter.ts, src/lib/springHeight.ts, src/lib/soundEngine.ts, src/lib/exportTsx.ts, src/hooks/useReducedMotion.ts, src/components/StatusPill.tsx, src/components/SpanBar.tsx, src/components/JsonTreeNode.tsx, src/components/TerminalJsonInspector.tsx, src/components/StageCornerChrome.tsx, src/components/ControlsPopover.tsx, src/components/CodeDrawer.tsx, src/App.tsx, src/main.tsx, and src/index.css.
  - Keep src/components/TerminalJsonInspector.tsx (alongside JsonTreeNode, SpanBar, StatusPill, treeFilter, springHeight, and consolidated in exportTsx.ts) 100% decoupled from demo corner chrome (StageCornerChrome, ControlsPopover, CodeDrawer) so Copy TSX yields a drop-in standalone React 19 + Tailwind CSS 4 module.
  - CRITICAL: Wrap the bottom-right outer corner floating Controls | Code chrome container (pinned fixed bottom-4 right-4 with 16px inset) in a wrapper element carrying the exact HTML attribute data-vf-stage-chrome so thumbnail and preview capture hide corner chrome automatically while keeping it fully interactive in the live demo.
  - Bind all 4 studio console finishes (deep-obsidian, midnight-slate, phosphor-crt, daylight-console) to CSS custom properties via a single [data-finish] attribute on the root wrapper in src/index.css, defaulting strictly to deep-obsidian (#05080D).
  - Build a smooth spring height container in src/lib/springHeight.ts (or requestAnimationFrame spring height interpolator driven by configurable Stiffness and Damping parameters) so expanding or collapsing any nested JSON object or array smoothly animates vertical height, chevron rotation (0deg <-> 90deg), and child opacity without clipping overflow or jumping scroll position; respect prefers-reduced-motion with crisp 90ms transitions.
  - Implement pure recursive tree filtering and JSONPath generation in src/lib/treeFilter.ts: compute canonical JSONPath for every node (e.g. $.routing.edge_pop, $.spans[1].duration_ms), filter branches matching either key name, primitive value, or JSONPath substring, auto-expand ancestors of matching nodes while a query is active, highlight matched text spans in luminous amber, and compute live match counts.
  - Compute proportional inline millisecond waterfall span bars in src/components/SpanBar.tsx from each trace span's startOffsetMs and durationMs relative to totalDurationMs (default 42.8 ms), rendering crisp track + colored bar + right-aligned tabular monospace ms label cleanly aligned across rows.
  - Synthesize subtle gesture-gated Web Audio mechanical key-switch ticks and soft copy confirmation pings in src/lib/soundEngine.ts (zero external audio files, only initialized on first pointer or keyboard gesture, toggleable in Controls).
  - Hide keyboard shortcut hints (.kbd-hint such as '/' and 'Esc') on touch devices via @media (hover: none), (pointer: coarse) in src/index.css.
  - Never include calendar dates, ISO timestamps with years, or copyright years anywhere in the fictional trace payloads or UI — use monotonic duration values (total_ms, offset_ms, ttl_sec, retry_after_sec) instead.

## Variables
- [BRAND] — Console / Platform Name (default: "Kestrel Edge"). Invented edge compute or API platform name shown in the page title and exported TSX header.
- [ENDPOINT_PATH] — Sample API Endpoint Path (default: "/v2/edge/dispatch"). Fictional REST or RPC route displayed in the inspector header strip.
- [TRACE_ID] — Sample Trace Identifier (default: "trc_9f4c82b1e0a7"). Invented alphanumeric request trace ID shown inside the trace header and root payload.
- [EDGE_REGION] — Edge PoP Region Code (default: "sjc-edge-02"). Fictional edge point-of-presence identifier embedded in the default routing node.
- [AUDIENCE] — Target Developer Audience (default: "Backend engineers and developer tools teams"). Target builders described in the brief.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/terminal-json-api-trace-inspector in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/components/terminal-json-api-trace-inspector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/terminal-json-api-trace-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
