---
name: "AI Agent Tool Trace Timeline Card"
rounded: "full"
colors:
  deep_studio_obsidian: "#070A10"
  bento_terminal_surface: "#0C1018"
  recessed_console_well: "#080B11"
  structural_hairline_slate: "#1C2332"
  terminal_frost_primary: "#F1F5F9"
  console_slate_muted: "#8592A6"
  telemetry_sky_cyan: "#38BDF8"
  schema_iris_violet: "#A78BFA"
  query_amber_gold: "#F59E0B"
  patch_verify_emerald: "#10B981"
typography:
  card_header_status_task_prompt_summary_controls_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  category_chips_step_subtitles_json_tabs_chrome_buttons: { family: "Inter", weights: [400, 500, 600] }
  tool_identifiers_proportional_latency_token_pills_json_payloads_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport 100dvh centered flexbox studio stage positioning ONE structured AI agent tool trace timeline card dead-center on uniform #070A10 with generous deep obsidian gallery breathing room on all four sides. At 1440x900 desktop, the centered trace card occupies realistic reusable developer-UI dimensions: width 680px (max-w-[680px]), compact 58px header bar, 50px 3-cell bento telemetry strip, five 50px tool-call rows with a dedicated 176px waterfall track column, and one cleanly expanded syntax-highlighted JSON payload panel (~164px height, total resting card height ~560px) so the entire card fits comfortably inside 900px height with zero page clipping. At 390x844 mobile, the card fits cleanly within calc(100vw - 24px), wrapping the waterfall track below the tool name on compact rows and enabling internal horizontal scrolling inside the JSON code block with strictly 0px outer horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4)."
radius: "20px main bento-terminal trace card container, 12px recessed JSON payload inspector pane, 9999px Replay Trace button, status/latency/token pills, and proportional waterfall bars, 6px category micro-badges, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer."
---

# AI Agent Tool Trace Timeline Card — Design System

## Overview
A Pure Studio Stage standalone UI component for [BRAND] centered on a uniform pure deep obsidian solid canvas (#070A10) with zero permanent headers, navbars, marketing paragraphs, sidebars, or footers. Displays an ultra-clean developer AI agent execution trace card featuring: (1) a compact bento telemetry header with trace ID ([TRACE_ID]), agent handle ([AGENT_HANDLE]), task prompt preview ([TASK_PROMPT]), live cumulative latency pill (784ms), live token counter pill (2,480 tok), pass status badge (5 / 5 passed), and a prominent 'Replay Trace' button; (2) 5 collapsible tool-call timeline steps (parse_intent 48ms, inspect_schema 114ms, query_metrics 186ms, synthesize_patch 312ms, verify_types 124ms) aligned on a vertical status spine with proportional timing waterfall bars (48ms–312ms across the 784ms span) and live per-step latency & token pills; (3) expandable syntax-highlighted JSON Input/Output payload inspector with Copy JSON button (opening with synthesize_patch expanded by default on load for immediate visual richness); (4) 60fps requestAnimationFrame step-by-step 'Replay Trace' playback animating every waterfall bar, status node, and live counter cleanly; and (5) subtle gesture-gated Web Audio telemetry ticks with Mute, Controls popover, and copyable shadcn/Tailwind React TypeScript Code drawer inside a bottom-right corner pill tagged with data-vf-stage-chrome.

- Audience: AI engineers, frontend developers, and developer-tools product designers building transparent agent run logs, tool-call inspectors, and LLM observability UIs.
- Tone: Razor-sharp dark bento-terminal engineering craft — disciplined, scannable, luminous, and zero visual fluff.
- Scope: Apply this design system to an existing project (colors, typography, surfaces, spacing, shapes and motion); for a greenfield build, use prompt.md.

## Colors
- **Deep Studio Obsidian** `#070A10` — Full-bleed 100dvh uniform solid studio backdrop canvas with zero gradients or grid patterns
- **Bento Terminal Surface** `#0C1018` — Primary centered AI agent trace card container surface with subtle top-edge inner reflection
- **Recessed Console Well** `#080B11` — Bento telemetry metric strip background, waterfall track bed, and expanded JSON inspector pane
- **Structural Hairline Slate** `#1C2332` — Crisp 1px card border, bento cell dividers, timeline spine, and corner chrome capsule border
- **Terminal Frost Primary** `#F1F5F9` — High-contrast tool step names, primary telemetry numerals, and active Replay button text
- **Console Slate Muted** `#8592A6` — Task prompt subline, step summaries, scale tick labels, and inactive tab copy
- **Telemetry Sky Cyan** `#38BDF8` — parse_intent waterfall bar, JSON property keys, active replay cursor pulse, and focus ring
- **Schema Iris Violet** `#A78BFA` — inspect_schema waterfall bar, READ badge tint, and JSON boolean/null highlight token
- **Query Amber Gold** `#F59E0B` — query_metrics waterfall bar, EXEC badge tint, and numeric JSON literal highlight token
- **Patch Verify Emerald** `#10B981` — synthesize_patch & verify_types waterfall bars, passed status checkmarks, and JSON string highlight

## Typography
- **Card header status, task prompt summary & Controls headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Category chips, step subtitles, JSON tabs & chrome buttons** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Tool identifiers, proportional latency/token pills, JSON payloads & TSX code** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Layout
- Spacing system: Full-viewport 100dvh centered flexbox studio stage positioning ONE structured AI agent tool trace timeline card dead-center on uniform #070A10 with generous deep obsidian gallery breathing room on all four sides. At 1440x900 desktop, the centered trace card occupies realistic reusable developer-UI dimensions: width 680px (max-w-[680px]), compact 58px header bar, 50px 3-cell bento telemetry strip, five 50px tool-call rows with a dedicated 176px waterfall track column, and one cleanly expanded syntax-highlighted JSON payload panel (~164px height, total resting card height ~560px) so the entire card fits comfortably inside 900px height with zero page clipping. At 390x844 mobile, the card fits cleanly within calc(100vw - 24px), wrapping the waterfall track below the tool name on compact rows and enabling internal horizontal scrolling inside the JSON code block with strictly 0px outer horizontal overflow. Outer bottom-right corner chrome pins strictly at 16px inset (bottom-4 right-4).
- Responsive discipline: Maintain balanced whitespace, clean 12-column desktop alignment and zero horizontal overflow on 390px mobile viewports.

## Elevation and Depth
- Hierarchy: Separate canvas, raised panels and interactive overlays using tonal surface contrast, crisp 1px hairline borders and restrained ambient shadows rather than heavy drop-shadows.
- Imagery & atmosphere: 100% precision code-rendered dark bento-terminal UI geometry, proportional SVG/CSS timing waterfall bars with subtle scale grid ticks, custom syntax-highlighted JSON token viewer, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Shapes
- Border radius: 20px main bento-terminal trace card container, 12px recessed JSON payload inspector pane, 9999px Replay Trace button, status/latency/token pills, and proportional waterfall bars, 6px category micro-badges, 9999px bottom-right corner chrome pill, 16px Controls popover, 14px left radius on Code drawer. (token: `full`)

## Components
- Pure Deep Obsidian Studio Stage (min-h-[100dvh] w-full bg-[#070A10] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative.)
- Bento Telemetry Header & Replay Trigger (Card wrapper: w-full max-w-[680px] rounded-[20px] border border-[#1C2332] bg-[#0C1018] shadow-[0_28px_70px_-20px_rgba(0,0,0,0.85),inset_0_1px_0_rgba(255,255,255,0.05)] overflow-hidden. Telemetry strip: grid grid-cols-3 border-y border-[#1C2332] divide-x divide-[#1C2332] bg-[#080B11].)
- Collapsible 5-Step Tool Trace Waterfall Timeline (Divide-y divide-[#151B28] with a compact ruler header row above the 5 timeline rows; on desktop each row aligns tool info + 176px proportional waterfall track + tabular latency/token pills cleanly; on 390px mobile the waterfall bar stacks neatly beneath the tool title with 0px overflow.)
- Expandable Syntax-Highlighted JSON Input/Output Inspector (Px-4 pb-4 pt-1 inside the expanded row; recessed code pane with compact header bar and overflow-x-auto monospace pre block (text-[12px] leading-[1.6] font-mono).)
- Corner Stage Chrome Pill (data-vf-stage-chrome) (Outer wrapper carries data-vf-stage-chrome and pins fixed bottom-4 right-4 z-30.)
- Floating Controls Popover & Copyable TSX Code Drawer (Controls popover: fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#1C2332] bg-[#0C1018] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.85)]. Code drawer: fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#1C2332] bg-[#06090F] text-[#F1F5F9]; both close on Escape or outside click.)

## Do's and Don'ts
- Don't: Do NOT omit the exact HTML attribute data-vf-stage-chrome on the outer fixed bottom-right floating corner chrome wrapper (pinned at 16px inset via bottom-4 right-4).
- Don't: Do NOT render any permanent top navbar, page heading, marketing paragraph, sidebar, open toolbar, or page footer anywhere on the studio stage.
- Don't: Do NOT add background gradients, spotlights, grid patterns, or ambient radial glows across the default #070A10 deep obsidian studio canvas; keep the outer studio backdrop strictly uniform pure solid #070A10.
- Don't: Do NOT render any 'VibeFather' or 'Template by VibeFather' credit text, badge, or link anywhere in the live UI — omit [CREDIT] rendering on this pure-stage standalone component.
- Don't: Do NOT include any calendar years or ISO dates anywhere in visible UI copy or inside the JSON input/output payloads — use relative offsets like '+348ms' instead.
- Don't: Do NOT use real AI vendor names, observability product trademarks, or third-party logos anywhere in the UI or payloads.
- Don't: Do NOT mismatch waterfall durations or token totals: the 5 tool calls must sum to 784ms (48 + 114 + 186 + 312 + 124) and 2,480 tokens (180 + 420 + 540 + 960 + 380).
- Don't: Do NOT include external CDN URLs, Google Fonts links, third-party script URLs, or external audio files anywhere in HTML, CSS, JS, or inside the Code drawer's exported TSX string.
- Don't: Do NOT initialize or play Web Audio before the first direct user pointer or keyboard gesture.
- Don't: Do NOT allow horizontal overflow at 390x844 mobile or 1440x900 desktop, and never gate initial visibility behind scroll or IntersectionObserver opacity-0.

## Motion
- 60fps Replay Trace waterfall playback: clicking 'Replay Trace' sweeps each of the 5 tool-call waterfall bars sequentially left-to-right at 60fps with a luminous leading scan edge while advancing live cumulative latency (0ms -> 784ms) and token counters (0 -> 2,480 tok) in real time.
- Timeline status node transitions: during replay, each step node morphs cleanly from queued hollow dot -> animated cyan running pulse ring -> crisp emerald check lock-in.
- Smooth accordion JSON drawer reveal: clicking any tool row expands or collapses its recessed syntax-highlighted JSON Input/Output pane smoothly over 220ms cubic-bezier(0.22, 1, 0.36, 1) with rotating chevron indicator.
- Crisp Input/Output JSON tab glide: switching between Input and Output payload views crossfades tokenized syntax cleanly over 140ms with instant one-click Copy JSON confirmation.
- User-gesture Web Audio telemetry ticks: subtle crisp terminal micro-tick on each replayed step lock-in and soft consonant dual-tone completion chime on 5/5 pass, honoring mute and prefers-reduced-motion.

## Imagery
100% precision code-rendered dark bento-terminal UI geometry, proportional SVG/CSS timing waterfall bars with subtle scale grid ticks, custom syntax-highlighted JSON token viewer, and Lucide vector icons (zero photographs, zero third-party logos, zero external network assets).

## Tone
Razor-sharp dark bento-terminal engineering craft — disciplined, scannable, luminous, and zero visual fluff.

---
— Prompt by VibeFather · https://vibefather.ai/t/ai-agent-tool-trace-timeline-card · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
