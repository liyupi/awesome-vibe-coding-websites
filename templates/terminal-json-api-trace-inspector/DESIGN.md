---
name: "Terminal JSON & API Trace Inspector"
rounded: "full"
colors:
  deep_obsidian_canvas: "#05080D"
  console_chassis_surface: "#0B1018"
  console_strip_surface: "#0F1622"
  hairline_console_border: "#1E293B"
  frost_primary_ink: "#E2E8F0"
  slate_muted_ink: "#8B9BB4"
  emerald_string_200_ok: "#34D399"
  electric_amber_number_match: "#FBBF24"
  ice_cyan_boolean_method: "#38BDF8"
  signal_coral_slow_span: "#FB7185"
  phosphor_crt_finish: "#040B07"
  daylight_console_finish: "#F8FAFC"
typography:
  json_tree_keys_values_jsonpath_pills_span_bars_code_drawer: { family: "JetBrains Mono", weights: [400, 500, 600] }
  filter_placeholder_status_badges_controls_popover_labels: { family: "IBM Plex Sans", weights: [400, 500, 600] }
spacing: "Full-bleed 100dvh centered flexbox studio stage positioning ONE crisp developer-grade JSON & API trace inspector window dead-center over pure #05080D obsidian negative space. On 1440×900 desktop, the inspector spans clamp(660px, 60vw, 860px) with a 48px compact trace header bar (method pill, endpoint path, HTTP status badge, trace ID, total ms badge), a 44px live filter & expand/collapse utility strip, a structured monospace tree viewport (max-height 520px with subtle custom scrollbar and 28px comfortable row height, 20px indent per level), and a 34px micro-status footer showing visible node count, active path preview, and keyboard hints. On 390×844 mobile, the inspector spans calc(100vw - 24px) with gracefully compact latency labels and strictly 0px horizontal overflow. Outer bottom-right corner chrome pill sits fixed at 16px inset (bottom-4 right-4)."
radius: "16px precision architectural radius for the main terminal inspector chassis; 8px for the live filter input and inline copy-JSONPath pills; 6px for HTTP method, status, and cache badges; 9999px full pill for the bottom-right collapsed Controls | Code corner trigger and inline latency bar tracks; 18px for the floating Controls popover; 16px left radius for the slide-over Code drawer."
---

# Terminal JSON & API Trace Inspector — Design System

## Overview
A pure-stage standalone developer UI component showcasing ONE tactile, museum-grade collapsible JSON payload and API trace tree inspector for [BRAND] centered on a deep obsidian (#05080D) 100dvh console canvas with zero permanent top headers, sidebars, marketing copy, or footers: opens immediately pre-populated with a realistic fictional edge API trace payload for [ENDPOINT_PATH] (trace [TRACE_ID] at [EDGE_REGION]) expanded exactly 2 levels deep, featuring smooth spring-animated nested node height collapse/expand, crisp semantic syntax highlighting (strings, numbers, booleans, nulls, HTTP method and status pills), a live filter and substring highlight input with instant match counter, click-to-copy JSONPath pills revealed on row hover/focus, inline millisecond waterfall span latency bars, optional gesture-gated Web Audio mechanical ticks, and ONE minimal collapsed bottom-right floating corner pill (Controls | Code, 16px inset, <= 40px tall) wrapped in data-vf-stage-chrome opening finish/preset/spring controls and a 1-click Copy TSX drawer.

- Audience: [AUDIENCE] building developer consoles, API payload inspectors, edge observability tools, and high-craft dark-mode technical interfaces in React 19 and Tailwind CSS 4.
- Tone: Surgical, tactile, nocturnal terminal clarity — like a precision hardware logic analyzer distilled into dark sapphire obsidian glass and crisp monospace ink.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Obsidian Canvas** `#05080D` — Default full-bleed 100dvh pure console studio background with zero clutter
- **Console Chassis Surface** `#0B1018` — Main elevated terminal inspector shell with precision 1px luminous edge and subtle top inner specular sheen
- **Console Strip Surface** `#0F1622` — Inspector header strip, live filter bar, and subtle row hover highlight band
- **Hairline Console Border** `#1E293B` — Crisp 1px structural borders, tree indentation guide lines, and pill dividers
- **Frost Primary Ink** `#E2E8F0` — JSON property keys, endpoint path, primary labels, and drawer titles (>14:1 contrast on #0B1018)
- **Slate Muted Ink** `#8B9BB4` — Punctuation brackets, collapsed item count summaries, line metadata, and null markers (>6.2:1 WCAG AA contrast)
- **Emerald String & 200 OK** `#34D399` — JSON string literals, HTTP 200 OK status badge glow, fast latency bars (<10ms), and copied JSONPath confirmation
- **Electric Amber Number & Match** `#FBBF24` — JSON numeric literals, millisecond figures, medium-latency span bars, and live filter highlight marker tint
- **Ice Cyan Boolean & Method** `#38BDF8` — JSON boolean literals, POST HTTP method pill, active focus border ring, and hover JSONPath copy pill accent
- **Signal Coral Slow Span** `#FB7185` — High-latency bottleneck span bars (>18ms) and 429/warning HTTP status badge variant in alternate presets
- **Phosphor CRT Finish** `#040B07` — Alternate nocturnal phosphor-green console canvas paired with #09150F shell and #4ADE80 monochrome terminal accents
- **Daylight Console Finish** `#F8FAFC` — Alternate crisp light-mode engineering canvas paired with #FFFFFF chassis, #0F172A ink, and #059669/#D97706/#0284C7 syntax tokens

## Typography
- **JSON Tree Keys, Values, JSONPath Pills, Span Bars & Code Drawer** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.
- **Filter Placeholder, Status Badges & Controls Popover Labels** — IBM Plex Sans (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-bleed 100dvh centered flexbox studio stage positioning ONE crisp developer-grade JSON & API trace inspector window dead-center over pure #05080D obsidian negative space. On 1440×900 desktop, the inspector spans clamp(660px, 60vw, 860px) with a 48px compact trace header bar (method pill, endpoint path, HTTP status badge, trace ID, total ms badge), a 44px live filter & expand/collapse utility strip, a structured monospace tree viewport (max-height 520px with subtle custom scrollbar and 28px comfortable row height, 20px indent per level), and a 34px micro-status footer showing visible node count, active path preview, and keyboard hints. On 390×844 mobile, the inspector spans calc(100vw - 24px) with gracefully compact latency labels and strictly 0px horizontal overflow. Outer bottom-right corner chrome pill sits fixed at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered terminal surfaces, subtle 1px hairline tree guides, inline SVG/CSS waterfall span bars, semantic syntax tokens, and crisp Lucide vector icons — zero raster bitmaps, zero external image URLs.

## Shapes
- Border radius: 16px precision architectural radius for the main terminal inspector chassis; 8px for the live filter input and inline copy-JSONPath pills; 6px for HTTP method, status, and cache badges; 9999px full pill for the bottom-right collapsed Controls | Code corner trigger and inline latency bar tracks; 18px for the floating Controls popover; 16px left radius for the slide-over Code drawer. (token: `full`)

## Components
- Pure Obsidian Console Stage & Centered API Trace Header (Full-bleed 100dvh centered flexbox canvas with generous #05080D breathing room around the clamp(660px, 60vw, 860px) chassis (calc(100vw - 24px) on 390×844 mobile, strictly 0px horizontal overflow). Header strip uses flex items-center justify-between gap-3 px-4 h-12 bg-[#0F1622] border-b border-[#1E293B] rounded-t-[16px].)
- Live Filter Input, Highlight Counter & Tree Depth Toolbar (44px utility row (px-4 border-b border-[#1E293B] bg-[#0B1018] flex items-center gap-2.5) with flexible filter input (min-w-0 flex-1) and crisp icon+label micro-buttons that wrap or compact gracefully at 390px without overflowing.)
- Collapsible Spring JSON Tree with Hover JSONPath Pills & Inline ms Span Bars (Scrollable monospace tree viewport (px-3 py-3 max-h-[500px] overflow-y-auto font-mono text-[13px] leading-[1.6]) with 20px left indentation guides per nesting level, consistent 28px row rhythm, and right-aligned flex slot for hover JSONPath pill + inline 96px ms span waterfall bar. Bottom 34px micro-status bar (px-4 border-t border-[#1E293B] bg-[#0F1622]/70 text-[11px]) shows current hovered/copied JSONPath, total payload byte size ('1.42 KB'), and touch-hidden keyboard hints.)
- Bottom-Right Collapsed Corner Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30 inline-flex h-[36px] items-center rounded-full border border-[#1E293B] bg-[#0B1018]/92 backdrop-blur-xl shadow-[0_12px_32px_rgba(0,0,0,0.45)].)
- Floating Controls Popover & Copy TSX Code Drawer (Controls popover: fixed bottom-[62px] right-4 z-40 w-[308px] max-w-[calc(100vw-24px)] rounded-[18px] p-4 border border-[#1E293B] bg-[#0B1018]/96 backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.6)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#1E293B] bg-[#080C12]/98 backdrop-blur-2xl over a subtle scrim; both dismiss cleanly via Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the HTML attribute data-vf-stage-chrome on the bottom-right floating Controls | Code corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent full-width top navbar, studio header, sidebar, open multi-row control deck, marketing text, or footer anywhere on the live stage.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar dates, ISO timestamps containing years (e.g. 2024/2025/2026), or copyright years anywhere in the UI or fictional JSON payloads; use monotonic milliseconds (offset_ms, duration_ms, ttl_sec) instead.
- Don't: Do NOT use real cloud providers, real API vendors, real domain names, trademarks, or recognizable commercial hardware silhouettes.
- Don't: Do NOT load external CDN fonts, stylesheets, scripts, analytics, or remote audio files; self-host all fonts with Fontsource and bundle with Vite base: './' and build.sourcemap: false.
- Don't: Do NOT initialize Web Audio before the first user pointer or keyboard gesture, and never ship .mp3 or .wav files.
- Don't: Do NOT show keyboard shortcut keycaps (.kbd-hint) on touch devices — hide them under @media (hover: none), (pointer: coarse).
- Don't: Do NOT allow horizontal overflow at 390×844 mobile or 1440×900 desktop, and never hide the pre-expanded JSON tree behind scroll or IntersectionObserver opacity-0 gating.
- Don't: Do NOT import corner demo chrome (StageCornerChrome, ControlsPopover, CodeDrawer) inside the standalone TerminalJsonInspector component or exported Copy TSX code.
- Don't: Do NOT include any backend code, network API calls, source maps, or restricted third-party UI library source.

## Motion
- Spring-animated nested tree height folding: clicking any object or array node smoothly animates its child subtree height via a Hooke's-law spring solver (default stiffness 340, damping 28), rotating the disclosure chevron 90deg and fading child rows in cleanly with zero abrupt reflow.
- Hover JSONPath pill slide-in: hovering or keyboard-focusing any tree row reveals a crisp right-aligned monospace pill displaying its exact JSONPath (e.g. $.spans[1].duration_ms) with 120ms opacity/translate reveal; clicking copies the path and swaps to an emerald checkmark badge for 1600ms.
- Live filter highlight & auto-expand: typing in the filter input instantaneously isolates or highlights matching keys, values, and paths in glowing amber (#FBBF24/25 bg + #FEF08A ink), automatically springing open ancestor branches containing matches.
- Inline millisecond span bar telemetry: trace span rows render proportional offset-and-duration waterfall bars (total 42.8ms scale) with subtle width settle transitions when switching trace presets.
- Gesture-gated Web Audio mechanical ticks: strictly initialized after first user pointer/keyboard gesture, playing a crisp sub-12ms dark mechanical tick on node expand/collapse and a clean dual-tone confirmation chirp on JSONPath copy (toggleable in Controls).
- Reduced-motion compliance: under prefers-reduced-motion: reduce, spring height interpolation and pill reveals resolve cleanly in 90ms direct opacity/height transitions.

## Imagery
100% precision code-rendered terminal surfaces, subtle 1px hairline tree guides, inline SVG/CSS waterfall span bars, semantic syntax tokens, and crisp Lucide vector icons — zero raster bitmaps, zero external image URLs.

## Tone
Surgical, tactile, nocturnal terminal clarity — like a precision hardware logic analyzer distilled into dark sapphire obsidian glass and crisp monospace ink.

---
— Prompt by VibeFather · https://vibefather.ai/t/terminal-json-api-trace-inspector · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
